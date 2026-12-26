---
title: "没有泄漏，为什么还会 OOM？Android 内存占用优化与 OOM 治理实战"
description: "LeakCanary 没报警，内存为何还在涨？拆解 dumpsys meminfo 指标陷阱、Bitmap 采样三板斧、内存抖动消除、有界缓存与 OOM 三类分型，构建内存占用治理闭环。"
pubDate: "2026-12-07"
tags: ['Android', '性能优化']
heroImage: "/images/没有泄漏-为什么还会-OOM-Android-内存占用优化与-OOM-治理实战/01.png"
---

> 本文同步自掘金首发：[juejin.cn/post/7716471660845105215](https://juejin.cn/post/7716471660845105215)

> 本文是「Android 应用性能优化」系列第五篇。上一篇[《你的 Activity 关了，为什么还活着？Android 内存泄漏从发现、定位到线上治理》](https://juejin.cn/post/7706743522149646371)把「**不该活着的对象为什么没被回收**」（内存泄漏）查清楚了；这一篇接着解决内存战场的另一半：**即便代码里一处泄漏都没有，所有对象都活得合情合理，为什么 App 内存依然一路走高、频繁卡顿，甚至直接触发 OOM 或被系统后台强杀？**
>
> 读完本文你将掌握一套完整的内存占用与 OOM 治理闭环：**彻底看懂 `dumpsys meminfo` 的记账体系与指标陷阱 → 用三板斧把头号大户 Bitmap 的内存砍掉 90%+ → 识别并消除引发频繁 GC 卡顿的内存抖动（Memory Churn），重点覆盖 Kotlin 集合链、字符串格式化与 Compose 重组/绘制热路径上的隐式分配 → 用按字节计费的有界缓存 + `onTrimMemory` 守住内存水位 → 精准鉴别并排查线上三大类 `OutOfMemoryError`。**
>
> **环境说明**：文中所有实测数据均来自配套演示工程 `MemoryDemo` 在**小米 13 Pro（骁龙 8 Gen 2，Android 16 / API 36）** 真机上的实测，详见文末「附：演示工程与测量环境」。

***

## 一、问题提出：LeakCanary 一片全绿，为什么还是崩在了 OOM？

很多团队在接入 LeakCanary 修完页面泄漏后，以为内存问题就此高枕无忧了，直到线上监控平台依然源源不断地报出 `java.lang.OutOfMemoryError`。

这里必须先厘清一个核心认知：**内存占用高 ≠ 内存泄漏。**

*   **内存泄漏（Memory Leak）**：对象生命周期已经结束，本该被回收，却被错误的强引用链拽住。
*   **内存占用失控（Memory Bloat & Churn）**：对象在业务逻辑上**确实还在使用**——比如列表里直接加载了 4000×3000 的未采样原图、全局缓存没有设置容量上限只进不出、或者在渲染热路径上每秒创建上万个临时对象。因为引用关系符合代码逻辑，LeakCanary 不会报出任何一条警告，但它们照样能把堆内存顶穿。

先看我们在配套工程 `MemoryDemo` 中复现的一个真实 OOM 现场：向一个未设上限的全局缓存 `BigCache` 连续写入 `1 MB`（`1,000,000 B`）的数据块，当塞到第 **264 块**后，再申请下一块时进程直接崩溃：

```text
java.lang.OutOfMemoryError: Failed to allocate a 1000016 byte allocation
  with 661744 free bytes and 646KB until OOM,
  target footprint 268435456, growth limit 268435456
```

![持续向无界缓存写入数据块直至触发 Java OOM](/images/没有泄漏-为什么还会-OOM-Android-内存占用优化与-OOM-治理实战/01.png)

仔细读这段 ART 虚拟机抛出的异常信息，里面藏着三个关键数字：

*   `growth limit 268435456`：当前应用进程的 **Java 堆增长上限为 256 MiB**（`268,435,456 B`）。
*   `with 661744 free bytes and 646KB until OOM`：此时 264 个数据块加上应用自身对象已经吃掉了 **255.3 MiB**，距离 256 MiB 的天花板只剩 **646 KB**。
*   `Failed to allocate a 1000016 byte allocation`：此时再申请约 1 MB（数组本体 1,000,000 B + 16 B 对象头），哪怕触发全力 GC 也腾不出空间（因为 264 个块全被 `BigCache` 强引用持有，没有任何垃圾可回收），虚拟机只能抛出 `OutOfMemoryError`。

要治好这类"没有泄漏却把内存吃光"的顽疾，不能靠猜，必须按四步工程流程推进：**看清系统账本 → 严控大图开销 → 消除高频抖动 → 建立缓存预算与 OOM 分型治理**。

***

## 二、第一步：看清内存账本——深度拆解 `dumpsys meminfo` 指标体系

做内存优化的第一步，永远是搞清楚系统是怎么给你的进程"记账"的。在终端执行：

```bash
adb shell dumpsys meminfo com.example.memorydemo
```

命令输出分为上下两大核心面板。理解这两个面板以及它们与代码内 API 的对应关系，是排查一切内存占用问题的基本功。

### 2.1 上半部分：按内存区域划分的物理与堆明细表

```text
                   Pss  Private  Private  SwapPss      Rss     Heap     Heap     Heap
                 Total    Dirty    Clean    Dirty    Total     Size    Alloc     Free
                ------   ------   ------   ------   ------   ------   ------   ------
  Native Heap     5090     3916     1148     5784     6036    31332    23283     4132
  Dalvik Heap     7217     1780     5304       14     8884    11297     2824     8473
 Dalvik Other    12143     2344      908      748    21140
        Stack      884      876        8       40      892
      Gfx dev     1204     1204        0        0     1208
    Other dev       37        8       28        0      564
     .so mmap     6399      184     3676       19    41808
    .jar mmap     9497        0     4888        0    51632
    .dex mmap     6651     6580       20      124     7740
    .art mmap     9437     7544     1392       31    19664
   EGL mtrack    41104    41104        0        0    41104
    GL mtrack     2772     2772        0        0     2772
      Unknown      505      252      224      261     1280
        TOTAL   110715    68568    17800     7021   214536    42629    26107    12605
```

首先看懂表头的五列核心维度（单位均为 `KB`）：

1.  **`Rss Total`（Resident Set Size，实际驻留物理内存）**：当前进程在物理 RAM 中驻留的所有内存页总和。由于它把多个进程共享的系统库（如 `framework.jar`、`libc.so`）**整份**都算在了当前进程头上（你看 `.jar mmap` 的 RSS 高达 `51632 KB`），如果把手机上所有进程的 RSS 加起来会远超手机真实内存。
2.  **`Pss Total`（Proportional Set Size，按比例分摊物理内存）**：把共享内存页按使用它的进程数量均摊后，加上当前进程独占的私有页。**`TOTAL PSS` 是评估单个 App 进程真实物理内存成本的黄金指标**，也是系统后台根据内存水位评估进程开销的核心参考。
3.  **`Private Dirty`（私有脏页）**：由当前进程独占、且已被修改过的内存页。这部分内存既不能和别的进程共享，又不能直接对应磁盘文件丢弃，是进程真正"自己吃掉、退不出给别人"的硬开销。
4.  **`Heap Size / Heap Alloc / Heap Free`**：仅出现在 `Native Heap` 和 `Dalvik Heap` 行末尾，反映的是内存分配器（`scudo`/`jemalloc` 与 ART 堆分配器）视角下的总池子大小、已分配对象字节数和空闲字节数。

### 2.2 下半部分：`App Summary` 汇总面板与最易踩的"同名陷阱"

紧接着明细表下方的是 `App Summary`：

```text
 App Summary
                       Pss(KB)                        Rss(KB)
                        ------                         ------
           Java Heap:    10716                          28548
         Native Heap:     3916                           6036
                Code:    15656                         126328
               Stack:      876                            892
            Graphics:    45080                          45084
       Private Other:    10124
              System:    24347
             Unknown:                                    7648
           TOTAL PSS:   110715            TOTAL RSS:   214536
```

**工程师最常踩的指标陷阱：为什么明细表里 `Dalvik Heap Alloc` 只有 `2824 KB`，而 `App Summary` 里的 `Java Heap` 却写着 `10716 KB`？**

翻开 AOSP `android.os.Debug.MemoryInfo` 的源码就能看到真相：

```java
// AOSP: frameworks/base/core/java/android/os/Debug.java
public int getSummaryJavaHeap() {
    return dalvikPrivateDirty + getOtherPrivate(OTHER_ART);
}
```

原来，`App Summary` 里的 `Java Heap (10716 KB)` 统计的是**物理私有页归因**：它等于 `Dalvik Heap` 的 `Private Dirty (1780 KB)` + `.art mmap` 的 `Private Dirty + Private Clean (7544 + 1392 = 8936 KB)`！其中包含了大量 ART 启动镜像与类元数据映射页。

因此，在线上监控和日常排查中，必须严格区分以下指标口径，**绝不能混用**：

| 指标名称                    | 获取方式                                                                                              | 真实物理/逻辑含义                                       | 正确用途                                                                |
| ----------------------- | ------------------------------------------------------------------------------------------------- | ----------------------------------------------- | ------------------------------------------------------------------- |
| **Java 堆已分配空间**         | `Runtime.getRuntime().let { it.totalMemory() - it.freeMemory() }` 或 meminfo 的 `Dalvik Heap Alloc` | 当前 ART 堆上存活对象 + 尚未被 GC 回收的垃圾对象总字节数              | 除以 `Runtime.maxMemory()`（即 `growth limit`），**用于监控距离 Java OOM 还有多远** |
| **Summary `Java Heap`** | `dumpsys meminfo` 的 `App Summary -> Java Heap`                                                    | `Dalvik Private Dirty` + `.art mmap` 私有页        | 评估 Java 运行时占用的物理 RAM 成本（**不可除以 `maxMemory` 算 OOM 风险**）              |
| **Native 堆已分配空间**       | `Debug.getNativeHeapAllocatedSize()` 或 meminfo 的 `Native Heap Alloc`                              | C/C++ 层分配器已分配的字节数（含 Android 8.0+ 的普通 Bitmap 像素） | 监控 Native 侧对象与软件 Bitmap 内存增长                                        |
| **`Graphics` 图形内存**     | `dumpsys meminfo` 的 `App Summary -> Graphics`（含 `Gfx dev` + `EGL mtrack` + `GL mtrack`）           | GPU 纹理、Hardware Bitmap、Surface 帧缓冲（Gralloc 缓冲区） | 监控列表大图、硬件加速纹理、多窗口/SurfaceView 显存占用                                  |
| **`Code` 代码映射内存**       | `dumpsys meminfo` 的 `App Summary -> Code`（`.so` / `.dex` / `.oat` / `.jar` 私有页）                   | 加载进内存的代码、DEX 字节码与动态库占用的物理页                      | 评估包体积膨胀、多 DEX 加载与过多 Native SO 库带来的常驻内存底噪                            |

### 2.3 两步诊断法：拿到内存高企问题先看哪？

有了上面的账本结构，任何页面内存偏高，只需两步即可锁定方向：

1.  **第一步看 `App Summary` 找大头**：
    *   如果是 **`Graphics` + `Native Heap`** 暴涨（如上表中 `Graphics` 高达 `45080 KB ≈ 44 MiB`）→ 90% 是 **Bitmap 大图、纹理缓存或视频/相机帧缓冲**未受控。
    *   如果是 **`Dalvik Heap Alloc`** 持续逼近 `growth limit` → 查 **Java 大集合、无界数据缓存或内存泄漏**。
    *   如果是 **不涨反卡、CPU 伴随周期性毛刺** → 查 **内存抖动（Memory Churn）**。
2.  **第二步对症下刀**：下面我们就针对这三大高频元凶逐一实战。

***

## 三、第二步：砍掉头号内存大户——Bitmap 内存治理三板斧

在绝大多数业务 App（电商、社交、资讯、音视频）中，**图片（Bitmap）都是当之无愧的内存头号杀手**。一张随手拍摄的手机照片（4000 × 3000 分辨率），在磁盘上压缩成 JPEG 可能只有 **1.5 MB**，但一旦解码进内存，它的体积会瞬间膨胀 **30 倍**！

### 3.1 Bitmap 的像素到底存在哪？（演进史与排查盲区）

Android 历史上对 Bitmap 像素数组的存放位置做过两次重大调整：

| Android 版本区间                          | Bitmap 对象壳             | 像素字节数组（Pixel Buffer）存放位置                               | OOM 表现与排查要点                                                                                                                            |
| ------------------------------------- | ---------------------- | ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| **Android 2.3 (API 10) 及更早**          | Dalvik Heap            | **Native Heap**（需手动 `recycle()`）                       | GC 不自动联动回收，忘记 `recycle()` 极易耗尽物理内存                                                                                                     |
| **Android 3.0 \~ 7.1 (API 11 \~ 25)** | Dalvik / ART Java Heap | **Java Heap**（`byte[]` 直接占 Java 堆）                     | 几张大图就会直接撑爆 256MB 的 `growth limit`，频繁抛出传统 Java OOM                                                                                      |
| **Android 8.0 (API 26) 至今**           | ART Java Heap（极小）      | **Native Heap**（或 `Config.HARDWARE` 的显存 GraphicBuffer） | 像素不再挤占 Java `maxMemory` 上限（通过 `NativeAllocationRegistry` 在 Java `Bitmap` 对象被 GC 时自动释放 Native 像素），但**如果只盯 Java Heap 会完全漏掉几百 MB 的图片占用！** |

> **关键结论**：在 Android 8.0+ 设备上排查图片内存，绝不能只看 `Runtime.totalMemory()`（Java 堆里只有几百字节的壳）；必须看 `bitmap.allocationByteCount`、`Native Heap` 以及 `Graphics`（当开启默认的 `Bitmap.Config.HARDWARE` 硬解码纹理时，像素直接驻留在 `EGL mtrack` / GraphicBuffer 中）。

### 3.2 Bitmap 内存计算公式与三大省内存手段

一张普通软件 Bitmap 解码后占用的像素内存，取决于**宽、高、以及每个像素占用的字节数（`Bitmap.Config`）**：

$\text{Bitmap 像素内存 (Bytes)} = \text{Width} \times \text{Height} \times \text{BytesPerPixel}$

常见的 `Bitmap.Config` 单像素开销如下：

*   **`ARGB_8888`（默认）**：每个像素占 **4 字节**（R、G、B、Alpha 各 8 位）。画质最高，内存也最贵。
*   **`RGB_565`**：每个像素占 **2 字节**（R 占 5 位、G 占 6 位、B 占 5 位，**不支持透明通道**）。对于不透明的商品封面、风景背景图，直接**节省 50% 内存**（注：含细腻色彩渐变或暗部过渡的图像需实机验视是否有色带）。
*   **`ALPHA_8`**：每个像素占 **1 字节**（仅存透明度），适合纯色图标遮罩与阴影蒙版。

而比切换色彩格式威力大得多的是**按目标控件尺寸采样解码（Downsampling）**。如果屏幕上只是一个 `250dp × 180dp`（约 `1000 × 750 px`）的列表卡片，却把 `4000 × 3000` 的原图全尺寸解码进内存，宽高各浪费 4 倍，**面积与内存就整整浪费了 $4 \times 4 = 16$ 倍！**

#### 标准采样解码实现代码（`inJustDecodeBounds` + `inSampleSize`）

```kotlin
fun decodeSampledBitmapFromAsset(
    assets: AssetManager,
    fileName: String,
    reqWidth: Int,
    reqHeight: Int,
    preferredConfig: Bitmap.Config = Bitmap.Config.ARGB_8888
): Bitmap {
    // 第一步：inJustDecodeBounds = true，只解析图片宽高头信息，不分配像素内存（耗时与内存近乎为 0）
    val boundsOptions = BitmapFactory.Options().apply {
        inJustDecodeBounds = true
        inScaled = false
    }
    assets.open(fileName).use { stream ->
        BitmapFactory.decodeStream(stream, null, boundsOptions)
    }

    // 第二步：根据原图宽高（outWidth / outHeight）与目标控件宽高，计算 2 的幂次采样率 inSampleSize
    val sampleSize = calculateInSampleSize(
        rawWidth = boundsOptions.outWidth,
        rawHeight = boundsOptions.outHeight,
        reqWidth = reqWidth,
        reqHeight = reqHeight
    )

    // 第三步：按计算出的 inSampleSize 真正解码像素
    val decodeOptions = BitmapFactory.Options().apply {
        inJustDecodeBounds = false
        inScaled = false
        inSampleSize = sampleSize
        inPreferredConfig = preferredConfig
    }
    return assets.open(fileName).use { stream ->
        checkNotNull(BitmapFactory.decodeStream(stream, null, decodeOptions))
    }
}

private fun calculateInSampleSize(
    rawWidth: Int,
    rawHeight: Int,
    reqWidth: Int,
    reqHeight: Int
): Int {
    var inSampleSize = 1
    if (rawHeight > reqHeight || rawWidth > reqWidth) {
        val halfHeight = rawHeight / 2
        val halfWidth = rawWidth / 2
        // 保证采样后的宽高依然不小于目标控件所需的宽高
        while ((halfHeight / inSampleSize) >= reqHeight && (halfWidth / inSampleSize) >= reqWidth) {
            inSampleSize *= 2
        }
    }
    return inSampleSize
}
```

### 3.3 真机实测对比：一张图从 45.8 MiB 降到 2.86 MiB

我们在配套工程 `MemoryDemo` 的 `BitmapActivity` 中，对同一张 `4000 × 3000` 的高清图片分别执行「原尺寸 `ARGB_8888`」、「原尺寸 `RGB_565`」与「`inSampleSize = 4` 采样到 `1000 × 750`」三种真实解码方案，实测数据如下：

![同一张 4000×3000 图片三种解码策略的像素内存对比](/images/没有泄漏-为什么还会-OOM-Android-内存占用优化与-OOM-治理实战/02.png)

![加载 4000×3000 原尺寸 ARGB\_8888 时的真机界面](/images/没有泄漏-为什么还会-OOM-Android-内存占用优化与-OOM-治理实战/03.png)

| 解码策略                                 | 解码后实际分辨率      | 实际 `Bitmap.Config`  | `allocationByteCount`（字节） | 折算体积（MiB）     | 相比原图节省比例             |
| ------------------------------------ | ------------- | ------------------- | ------------------------- | ------------- | -------------------- |
| **方案 1：原尺寸直出**                       | `4000 × 3000` | `ARGB_8888`（4 B/px） | **48,000,000 B**          | **45.78 MiB** | 基线（100%）             |
| **方案 2：切换色彩格式**                      | `4000 × 3000` | `RGB_565`（2 B/px）   | **24,000,000 B**          | **22.89 MiB** | **-50.0%（省一半）**      |
| **方案 3：按控件尺寸采样（`inSampleSize = 4`）** | `1000 × 750`  | `ARGB_8888`（4 B/px） | **3,000,000 B**           | **2.86 MiB**  | **-93.75%（省 16 倍！）** |

实测结果干净利落：

*   从上面的真机截图可以直观看到，当加载 `4000 × 3000` 的 `ARGB_8888` 原图时，Java Heap 只用了 **3 MB**，而 **Native Heap 瞬间飙升到了 68 MB**（其中这张 Bitmap 自己就占了 `48,000,000 B ≈ 45.78 MiB`）！
*   仅仅加上 `inSampleSize = 4` 按显示尺寸采样，单张图的像素内存就从 **45.78 MiB 骤降到 2.86 MiB，立省 93.75%**；如果列表同时展示 9 张宫格图，就能直接省下 **386 MiB** 的物理内存！

> **进阶第三斧：`inBitmap` 像素内存池复用**
> 除了「降分辨率（`inSampleSize`）」和「换格式（`RGB_565`）」，在长列表高速滑动或帧序列播放场景下，还可以通过 `BitmapFactory.Options.inMutable = true` + `options.inBitmap = reusableBitmap` 复用刚刚滑出屏幕的 Bitmap 像素缓冲区（只要旧 Bitmap 的 `allocationByteCount` 大于等于新解码图片的 `byteCount` 即可复用）。在使用 Glide / Coil 等现代图片加载框架时，务必确保：
>
> 1.  绝不给 `ImageView` / `AsyncImage` 指定 `Target.SIZE_ORIGINAL`（除非是全屏超高清长图查看器，那类场景应使用 `BitmapRegionDecoder` 分块解码）；
> 2.  统一收敛全应用的 `ImageLoader` / `Glide` 单例，共享同一个 `BitmapPool` 与 `MemoryCache`，切忌每个业务模块自己 `new ImageLoader()`。

***

## 四、第三步：消除隐形卡顿杀手——内存抖动（Memory Churn）与对象复用

有些页面既没有内存泄漏，也没有加载大图，`TOTAL PSS` 看起来很正常，但用户在滑动列表、拖拽控件或播放动效时却觉得**莫名其妙地掉帧卡顿**。打开 Profiler 一看，内存曲线像锯齿一样剧烈上下跳动——这就是典型的**内存抖动（Memory Churn）**。

### 4.1 什么是内存抖动？为什么没泄漏也会卡？

内存抖动是指：**在极短的时间窗口（尤其是每帧执行一次的渲染热路径或高频循环）内，高频创建大量短命临时对象，随即又立刻抛弃，导致新生代堆空间迅速填满并频繁触发 GC。**

虽然 ART 虚拟机的并发拷贝垃圾回收器（Concurrent Copying GC）已经把大部分标记与转移工作放到了后台线程，但频繁 GC 依然会从三个方面拖慢主线程：

1.  **分配与清零开销**：每次分配对象或数组，分配器都需要寻址并将整块内存按字节清零（Zero-initialization）。
2.  **GC 根扫描暂停（Pause）与读屏障（Read Barrier）开销**：GC 启动与结束阶段仍需短暂挂起线程（Stop-The-World Pause），且并发阶段开启的读屏障会增加主线程每一次对象字段读取的指令开销。
3.  **CPU 核心与内存带宽争抢**：高频运转的后台 GC 线程会与主线程、`RenderThread` 争抢大核时间片与 L3 缓存带宽，直接导致原本只需 12ms 的帧被拉长到 20ms+，造成肉眼可见的掉帧（Jank）。

### 4.2 代码对比与真机量化实测

我们在 `MemoryDemo` 的 `ChurnActivity` 中对比两条完成完全相同计算逻辑的代码路径，并通过 Android 系统提供的 `Debug.getRuntimeStats()` 接口精确采集执行前后的累计分配字节数（`art.gc.bytes-allocated`）与 GC 触发次数（`art.gc.gc-count`）。实验采用 **2 轮预热 + 7 轮有效测量、两条路径交替执行** 的方式，尽量避免 JIT 编译顺序与后台 GC 对单轮结果的干扰；每轮循环 **100 万次**，最终取 7 轮中位数。

```kotlin
// 路径 A（抖动分配）：在热循环内部每次新建临时 ByteArray(64)，用完即弃
var sum = 0L
for (i in 0 until N) {
    val buffer = ByteArray(64)                  // 每次迭代都在堆上分配
    for (j in buffer.indices) buffer[j] = (i + j).toByte()
    for (v in buffer) sum += v
}

// 路径 B（对象复用）：将缓冲区提升到循环外部复用，循环体内零新增分配
var sum = 0L
val reusableBuffer = ByteArray(64)              // 仅在循环外分配 1 次
for (i in 0 until N) {
    for (j in reusableBuffer.indices) reusableBuffer[j] = (i + j).toByte()
    for (v in reusableBuffer) sum += v
}
```

在小米 13 Pro 真机上执行 **100 万次** 循环压测，结果如下：

![100 万次循环下分配与复用路径的分配量、GC 次数与耗时对比](/images/没有泄漏-为什么还会-OOM-Android-内存占用优化与-OOM-治理实战/04.png)

| 执行模式                               | 每轮新增分配（中位）               | GC 次数增量（中位 / 7 轮分布）    | 单轮耗时（中位）      |
| ---------------------------------- | ------------------------ | ---------------------- | ------------- |
| **路径 A：循环内每次 `new ByteArray(64)`** | **约 80.15 MB**           | **4 次（6 轮 3–5，1 轮 0）** | **198.16 ms** |
| **路径 B：循环外复用 `reusableBuffer`**    | **0 B（7 轮中 2 轮各 64 KB）** | **0 次（0–1 次）**         | **175.90 ms** |

这里有两个容易被误读的点：

1.  **64 字节的数组，实际每次分配约 80 字节**：64 B 是 payload，ART 还要加上对象头与对齐填充。100 万次就是约 80 MB 新增分配，而不是 64 MB。这个数字才是 GC 真正看到的压力。
2.  **复用路径不是「绝对零 GC」**：7 轮里有 2 轮各出现 1 次 GC，进程内还有其他分配来源，不能把这 1 次 GC 归因于复用路径本身；单轮耗时中位数也只差约 11%。这组微基准是 CPU 密集的循环，不是真实帧路径，所以不适合用单一倍数去概括。

那为什么还要在意这 80 MB？因为真实渲染热路径的预算是 **16.6 ms/帧（60Hz）或 8.3 ms/帧（120Hz）**，不是 198 ms 的循环。一帧里只要多出几次分配、触发一次 GC 暂停，或者让分配器和 GC 线程抢占主线程 / `RenderThread` 的 CPU 与内存带宽，原本 12 ms 的帧就可能被拉到 20 ms 以上。**微基准测到的是「分配量」，线上感受到的是「掉帧」。**

> 补充验证：即使关闭 JIT 逃逸消除干扰，在 100 万次多轮基准中，每次分配路径单轮依然会产生约 80 MB 的真实堆分配，多数轮次触发 3–5 次 GC；复用路径的新增分配接近 0，但不能据此宣称所有场景都零 GC。

试想一下：如果一段类似路径 A 的代码被写在了自定义 View 的 `onDraw(Canvas)`、Compose 的重组/绘制修饰符、或者音视频帧数据回调里，哪怕一帧只多触发一次 GC 暂停，60Hz 和 120Hz 的丝滑体验就会瞬间崩塌。

### 4.3 Kotlin 热路径：最易踩的五种写法

Kotlin 的链式集合、字符串模板、`data class` 和 Flow 操作符写起来短，但放在每帧或每条 item 都执行的位置上，就会稳定地制造短命对象。Code Review 时优先看下面五种：

| 场景                         | 典型写法                                            | 分配来源                                     | 改法                                                                      |
| -------------------------- | ----------------------------------------------- | ---------------------------------------- | ----------------------------------------------------------------------- |
| 列表绑定里的集合链                  | `items.map { }.filter { }.sortedBy { }`         | 每个操作符各建一个 `ArrayList`，外加迭代器和 lambda      | 变换收敛到数据层只做一次，结果存进 UI model                                              |
| 逐条格式化时间                    | 每条消息都 `SimpleDateFormat(...).format(Date(...))` | 格式化器、`Date`、拼接后的字符串                      | 格式化器提成复用常量，时间文本预计算                                                      |
| `HashMap<Int, T>` 与 `Pair` | 用 `HashMap<Int, Int>` 计数、调用 `enum.values()`     | `Integer.valueOf()` 装箱；`values()` 每次复制数组 | 改用 `SparseIntArray` 或 `androidx.collection` 的 `IntIntMap`；枚举用 `entries` |
| 手势、动画里 copy 状态             | `state = state.copy(offset = ...)`              | 每帧一个新的状态对象                               | 高频字段拆成 `mutableFloatStateOf`，结束后再合并回状态                                  |
| 帧数据流                       | `flow.map { it.copyOf() }`                      | 每帧复制整块缓冲（1080p RGBA 一帧约 8 MB）            | 用 `conflate()` 只保留最新帧；复用缓冲区需配合双缓冲                                       |

其中第一种最常见。下面两种写法做的是同一件事，区别只在于变换发生在哪一层：

```kotlin
// 反例：每次绑定都新建三个 List 和一个 String
fun bind(item: Feed) {
    val tags = item.tags.map { it.trim() }.filter { it.isNotEmpty() }.sortedBy { it.length }
    titleView.text = tags.joinToString(" / ")
}

// 改造：数据层算好一次，UI 层只读
fun Feed.toUiModel() = FeedUiModel(
    title = title,
    tagsText = tags.map { it.trim() }.filter { it.isNotEmpty() }.sortedBy { it.length }
        .joinToString(" / "),
)
```

装箱则是无声的：`HashMap<Int, Int>` 的每次读写都会经过 `Integer.valueOf()`，换成基本类型容器即可消除。

```kotlin
// 反例：每次读写都装箱、拆箱
val counts = HashMap<Int, Int>()

// 改造：基本类型容器，零装箱
val counts = SparseIntArray()      // 或 androidx.collection 的 IntIntMap()
```

另外两点：`asSequence()` 会为每个操作符引入额外的迭代器对象，小集合上往往更慢，不是消除分配的万能药；`copy()` 本身很轻，问题出在它被放进每秒执行 60–120 次的回调里。

### 4.4 Compose 热路径：重组、布局、绘制三层

Compose 编译器能跳过参数稳定的 Composable，但不会替你消除亲手创建的对象。抖动也不只发生在重组阶段：`drawBehind`、`Canvas`、`graphicsLayer` 的 lambda 同样每帧执行。

| 场景                    | 典型写法                                                                                 | 分配来源                        | 改法                                                         |
| --------------------- | ------------------------------------------------------------------------------------ | --------------------------- | ---------------------------------------------------------- |
| Composable 体内做集合变换    | `val visible = items.filter { ... }.map { it.toUiModel() }`                          | 每次重组新建 List 和一批 UI model    | `remember(items, query) { ... }`                           |
| Modifier 链里创建昂贵对象     | `Modifier.background(Brush.horizontalGradient(...)).clip(RoundedCornerShape(24.dp))` | 每次重组重建 `Brush`、`Shape` 和整条链 | `Brush`、`Shape` 用 `remember`，长链一并缓存                        |
| 绘制 lambda 里 new 对象    | `Canvas { val path = Path(); val paint = Paint() }`                                  | 每帧分配 native-backed 对象       | 提到 `remember`，每帧只 `reset()`；依赖尺寸时用 `drawWithCache`         |
| item 内格式化字符串          | `Text(SimpleDateFormat("HH:mm").format(Date(msg.ts)))`                               | 滚动时每个 item 重复格式化            | 数据层生成 UI model，item 只读字段                                   |
| 在 composition 阶段读滚动状态 | `Modifier.offset(y = listState.firstVisibleItemScrollOffset.dp)`                     | 每帧重组，把上面几种分配按帧放大            | 改用 `Modifier.offset { }` 或 `graphicsLayer { }` 的 lambda 版本 |

两条通用原则可以覆盖大部分情况。第一，派生数据和昂贵对象一律 `remember`：

```kotlin
val visible = remember(items, query) {
    items.filter { it.title.contains(query) }.map { it.toUiModel() }
}
val brush = remember { Brush.horizontalGradient(listOf(Color.Red, Color.Magenta)) }
```

`remember(items, query)` 只在 key 变化时重算；如果 `items` 每次重组都是新实例，`remember` 就会失效，所以上游列表本身要稳定。

第二，绘制对象在 `remember` 里创建，每帧只改参数：

```kotlin
val path = remember { Path() }
val paint = remember { Paint().apply { style = Paint.Style.STROKE; strokeWidth = 4f } }

Canvas(Modifier.fillMaxSize()) {
    path.reset()
    path.moveTo(0f, 0f)
    path.lineTo(size.width, size.height)
    drawPath(path, paint)
}
```

`Modifier.padding(8.dp)` 这类轻量写法不必逐个 `remember`，优先处理 `Brush`、`Path`、`TextStyle` 这类昂贵对象即可。

View 体系的两条老规则在这里同样适用：自定义 View 的 `onDraw` 里不要 new `Paint` / `Path` / `RectF`；流式 I/O 不要每次 `ByteArray(4096)`，用 `ThreadLocal` 缓冲或对象池复用。

改完之后按下表验证，不要只看单次循环耗时：

| 想验证什么   | 工具                                                       | 看什么                                |
| ------- | -------------------------------------------------------- | ---------------------------------- |
| 重组次数与范围 | Layout Inspector → Recomposition Counts                  | 滚动、输入时哪个 Composable 在反复重组          |
| 分配来源    | Android Studio Profiler → Record Java/Kotlin Allocations | 热路径上哪个类或数组在持续分配                    |
| GC 压力   | `Debug.getRuntimeStats()` 或 Perfetto                     | `bytes-allocated`、`gc-count` 的前后差值 |
| 掉帧      | Macrobenchmark `FrameTimingMetric` 或 Perfetto            | P90 / P99 帧耗时、卡顿比例                 |

分配量决定 GC 频率，GC 频率决定掉帧概率，帧时间分布才是用户真正感受到的结果。

***

## 五、第四步：管住缓存与兜底——有界缓存、`onTrimMemory` 与 OOM 全景排查

解决了单个大图（纵向高度）和高频临时分配（横向密度）之后，最后一块拼图是**长生命周期缓存的容量管控与线上 OOM 诊断**。

### 5.1 给缓存装上硬限额：按实际字节计费，拒绝无界 `HashMap`

回到文章开头的那个 OOM 案例：为什么 `BigCache` 会把 256 MiB 的堆内存吃干抹净？因为直接用 `MutableList` 或 `HashMap` 当缓存，属于「**只管塞、不管退**」的无界容器。

在生产环境中，**任何内存缓存都必须设定明确的字节容量预算（Byte Budget）**，并在超出预算时自动按 LRU（最近最少使用）或 FIFO 策略淘汰旧条目。使用 Android 官方 `androidx.collection.LruCache` 时，有一个必须遵守的铁律：**必须重写 `sizeOf(key, value)` 按实际占用的字节数计费，而不能按默认的"条目个数"计费！**

```kotlin
// 正确写法：按实际字节数（Byte）设定上限并计费的 LruCache
class BoundedPayloadCache(maxBytes: Int) {
    private val cache = object : LruCache<String, ByteArray>(maxBytes) {
        // 关键：返回每个条目实际占用的字节大小（若默认返回 1，则 maxSize 只是条目数而非字节数！）
        override fun sizeOf(key: String, value: ByteArray): Int {
            return value.size
        }
    }

    fun put(key: String, data: ByteArray) {
        cache.put(key, data)
    }

    fun get(key: String): ByteArray? = cache.get(key)

    fun evictAll() = cache.evictAll()
}
```

> 同理，如果是缓存 `Bitmap` 的 `LruCache`，`sizeOf` 必须返回 `bitmap.allocationByteCount`。

我们在 `MemoryDemo` 中用完全相同的 **64 个 1 MiB 数据块（共 64 MiB）** 连续写入，对比「无界缓存」与「设定 16 MiB 预算的有界缓存」：

![无界缓存与 16 MiB 有界缓存的驻留体积和淘汰次数对比](/images/没有泄漏-为什么还会-OOM-Android-内存占用优化与-OOM-治理实战/05.png)

| 策略                       | 累计写入数据量 | 触发自动淘汰条目数 | 最终驻留条目数  | 最终驻留缓存体积         |
| ------------------------ | ------- | --------- | -------- | ---------------- |
| **无界缓存（Unbounded）**      | 64 MiB  | 0         | 64 条     | **64 MiB**（线性膨胀） |
| **16 MiB 有界缓存（Bounded）** | 64 MiB  | **48 条**  | **16 条** | **严格锁定在 16 MiB** |

上表是「只写入 64 块」的对照实验。为了观察无界缓存真正的上限，我们又单独做了一组持续写入实验：无界缓存在第 **264 块** 时触达 256 MiB 的 `growth limit`，下一次分配直接抛出 `OutOfMemoryError`；同样输入下有界缓存始终停在 16 MiB 水位，不会随写入量线性增长。

### 5.2 配合系统生命周期主动松绑：`onTrimMemory` 的现代正确姿势

有了容量上限还不够。当用户按 Home 键把你的 App 切到后台时，如果你的 App 还死死抱着几十 MB 的图片缓存和页面预加载数据不撒手，一旦系统物理内存吃紧，内核的 **`lmkd`（Low Memory Killer Daemon）** 就会优先挑选占内存大的后台进程直接杀掉（导致用户切回来时被迫重新冷启动）。

为此，Android 提供了 `ComponentCallbacks2.onTrimMemory(level: Int)` 回调。但请特别注意：**从 Android 14（API 34）与 Android 15（API 35）开始，官方对 `onTrimMemory` 做了重大精简！**

| 回调常量                                                                    | 现代 Android（API 34+）支持状态                  | 触发时机与工程应对策略                                                                                                    |
| ----------------------------------------------------------------------- | ---------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| **`TRIM_MEMORY_UI_HIDDEN`**                                             | **仍会派发，建议接**                             | 用户按 Home 键或切走应用，**App 所有 UI 界面均已不可见**。此时应释放与当前界面强相关的图片内存缓存、大图预览缓冲与可重建视图资源。注意：UI 不可见不等于系统已经内存吃紧，它只是一个「适合松手」的信号。 |
| **`TRIM_MEMORY_BACKGROUND`**                                            | **仍会派发，建议接**                             | 应用已进入后台 LRU 缓存列表。此时应清空所有非必要的内存缓存（如二级列表数据缓存、预取池），把进程瘦身到最小体积以保活。不同厂商/机型的投递时机并不完全一致，不能把它当成即时保证。                   |
| `TRIM_MEMORY_RUNNING_MODERATE / LOW / CRITICAL` 及 `MODERATE / COMPLETE` | **API 34 起不再派发，API 35 正式 `@Deprecated`** | 早期系统用于通知前台/后台渐进式内存压力，现已由系统底层统一接管不再向应用层派发。新代码无需再写冗长的 7 级 `when` 分支。                                             |

**现代 Android 标准接入代码**：

```kotlin
class App : Application() {
    override fun onTrimMemory(level: Int) {
        super.onTrimMemory(level)
        when (level) {
            ComponentCallbacks2.TRIM_MEMORY_UI_HIDDEN,
            ComponentCallbacks2.TRIM_MEMORY_BACKGROUND -> {
                // 界面退到后台不可见时，主动清空可随时从磁盘/网络重建的大内存缓存
                BigCache.clear()
                imageMemoryCache.evictAll()
            }
        }
    }
}
```

在 `MemoryDemo` 中实测：缓存满载后将应用切至后台，系统派发 `onTrimMemory(TRIM_MEMORY_UI_HIDDEN)`，`BoundedPayloadCache` 的驻留 payload 从 **16,777,216 B 降到 0 B**；但紧接着读取 `Runtime used` 仍是 **19,603,072 B**（前后完全一致），本次复测的 `gc_confirmed = false`。

![onTrimMemory 清空缓存后，业务缓存计数归零但 Runtime used 不立即下降](/images/没有泄漏-为什么还会-OOM-Android-内存占用优化与-OOM-治理实战/06.png)

这正是测量时最容易误判的地方：`clear()` / `evictAll()` 只是断开强引用，对象要等下一次 GC 才会从已分配堆中划除；PSS/RSS 还要由分配器通过 `madvise(MADV_DONTNEED)` 异步归还。线上验证时要同时记录「业务缓存计数」和「GC 后的堆水位」，不能把 `clear()` 当成即时释放，也不能拿清理前的峰值去和清理后的瞬时读数做因果对照。

> **测量口径提醒**：`Runtime used = totalMemory() - freeMemory()` 包含尚未被 GC 回收的垃圾对象；`PSS/RSS` 是物理页口径；「业务缓存 payload 字节数」是代码自己维护的逻辑计数。三者不能混用，更不能把 `clear()` 后的瞬时读数直接当成已经归还给系统。

***

### 5.3 线上三大类 `OutOfMemoryError` 精细化鉴别与排查实战

当线上崩溃平台捕获得到一条 `java.lang.OutOfMemoryError` 时，很多开发者的第一反应是："怎么可能？崩溃时的上报日志里明明写着 Java Heap 只用了 80MB，离 512MB 的 `maxMemory` 还差得远呢！"

这是因为：**在 Android（ART 虚拟机）中，并非只有 Java 堆满了才会抛 `OutOfMemoryError`！线程创建失败、文件描述符（FD）耗尽，最终往上层抛出的全都是 `OutOfMemoryError`。**

拿到线上 OOM 堆栈，第一步必须先看 `Throwable.message` 的"长相"，按下面这张表精准分型：

| OOM 类型                 | 典型异常报错信息（`e.message`）                                                                                              | 真正耗尽的系统资源                                                                 | 线上采集指标与根因排查方向                                                                                                                                                                                                                                                         |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **① Java 堆空间耗尽型（最常见）** | `Failed to allocate a N byte allocation with X free bytes and Y until OOM, target footprint ..., growth limit ...` | **ART Java Heap（达到 `growth limit`）**                                      | 1. 若申请的 `N` 极大（如几千万字节）：检查是否一次性读取超大文件到 `ByteArray`、大 JSON 反序列化或旧系统大图解码。<br>2. 若 `free bytes` 极小而 `target footprint == growth limit`：堆已被填满，结合第四篇排查泄漏或本篇排查无界缓存。                                                                                                          |
| **② 线程创建失败型 OOM**      | `pthread_create (1040KB stack) failed: Try again` 或 `pthread_create failed: Out of memory`                         | **进程线程数上限（`/proc/sys/kernel/threads-max` / `RLIMIT_NPROC`）或虚拟地址空间**       | 此时 Java 堆往往只用了不到 20%！在崩溃回调中读取 `/proc/self/status` 的 **`Threads:`** 行并遍历 `Thread.getAllStackTraces()`。<br>**常见元凶**：业务代码里滥用 `Executors.newCachedThreadPool()`（无线程上限）、每次请求都 `new Thread().start()`、或创建了大量未调用 `quitSafely()` 的 `HandlerThread`。                           |
| **③ 文件描述符（FD）耗尽型**     | `Too many open files`（底层系统调用返回 `EMFILE, errno = 24`，连带导致创建 Socket、打开文件、建 Pipe/Window 全面崩溃）                         | **单进程 FD 句柄上限（`/proc/self/limits` 中的 `Max open files`，通常为 1024 或 32768）** | 在崩溃时遍历读取 `/proc/self/fd/` 目录下的符号链接（`Os.readlink`）并按目标类型聚合计数：<br>• 大量 `anon_inode:[eventpoll]` / `pipe` → `HandlerThread` / `Looper` 泄漏；<br>• 大量 `socket:[...]` → OkHttpClient 被重复创建或连接未关闭；<br>• 大量 `/data/...` 文件路径 → `FileInputStream` / 数据库 `Cursor` 未 `use {}` 关闭。 |

> **工程落地建议**：在线上 APM 的 `UncaughtExceptionHandler` 捕获到 `OutOfMemoryError` 时，除了记录常规堆栈，务必采集并附带上报以下 4 项轻量级现场指纹（耗时 < 5ms，不依赖重型 Heap Dump 就能定性 80% 的问题）：
>
> 1.  **Java 堆水位**：`Runtime.totalMemory()`、`freeMemory()`、`maxMemory()`；
> 2.  **Native 堆水位**：`Debug.getNativeHeapAllocatedSize()`；
> 3.  **线程总数与 Top 线程名聚合**：读取 `/proc/self/status` 中的 `Threads:` 及 `VmPeak` / `VmSize`；
> 4.  **FD 打开总数**：`File("/proc/self/fd").list()?.size`（超过上限的 80% 时输出 Top 5 句柄类型）。

***

## 六、总结

### 速查表：5 条内存占用与 OOM 治理黄金法则

```text
✅ 1. 先看清账本，别混用指标口径
      看进程总物理内存成本用 TOTAL PSS；看距离 Java OOM 还有多远用 (totalMemory - freeMemory) / maxMemory；
      切记：dumpsys meminfo 的 App Summary -> Java Heap 包含了 .art 私有映射页，不等于 Dalvik Heap Alloc！

✅ 2. Bitmap 优化三板斧：降尺寸 → 换格式 → 池复用
      按控件实际宽高计算 inSampleSize 采样解码（4000×3000 采样 4 倍可直省 93.75% 内存）；
      不透明图片可评估 RGB_565（省 50%）；列表复用开启 inBitmap。记住 Android 8.0+ 像素在 Native Heap / Graphics。

✅ 3. 严禁在渲染与高频热路径上制造「内存抖动（Memory Churn）」
      onDraw / onBindViewHolder / 高频循环内严禁反复 new 对象或临时数组（实测复用可把每轮新增分配从约 80 MB 降到 0、GC 从 3–5 次降到 0–1 次；不要把它简化成“零 GC / 快 N 倍”的绝对结论）；
      高频键值集合用 androidx.collection（IntObjectMap 等）或 SparseArray 替代 HashMap<Int, T>，消灭自动装箱。

✅ 4. 所有的缓存都必须「有上限 + 会瘦身」
      用 LruCache 必须重写 sizeOf() 按实际字节数（Byte）计费；
      在 Application 中监听 onTrimMemory(TRIM_MEMORY_UI_HIDDEN / BACKGROUND)，退后台时主动清空大缓存防 LMK 强杀。

✅ 5. 线上 OOM 先按异常指纹分三类，再精准下刀
      看清是「Java 堆达到 growth limit」、「pthread_create 线程数爆表」还是「Too many open files (FD 耗尽)」，
      配合线程数与 FD 统计指纹，一抓一个准。
```

### 与第四篇合璧：Android 内存治理全景图

把第四篇《内存泄漏治理》与本篇《内存占用与 OOM 优化》放在一起，你就拥有了一套完整的 Android 内存工程治理体系：

```text
                        ┌── 不该活的对象还活着（内存泄漏） ──→ 第四篇：GC Root 最短强引用链 + 生命周期对齐 + CI 门禁
Android 内存治理全景 ───┤
                        └── 该活的对象占太多/太勤（内存占用） ──→ 第五篇：Bitmap 采样 + 消除抖动 + 有界缓存 + OOM 分型
```

*   **先治泄漏，再优占用**：如果水池底部的塞子没塞紧（存在泄漏），往里做再精细的缓存预算也迟早会被漏光；
*   **既看峰值，也看频率**：控制大图与有界缓存决定了应用会不会因为**峰值超标**而 OOM；消除热路径的内存抖动决定了应用会不会因为**频繁 GC** 而掉帧卡顿。

### 下篇预告

细心的读者一定注意到了，在 2.1 节的 `dumpsys meminfo` 汇总表里，除了 `Java Heap`、`Native Heap` 和 `Graphics`，还有一个常驻大户：**`Code`（代码与资源映射，占了 15.6 MB PSS / 126 MB RSS）**。

你的代码、DEX 字节码、第三方 `.so` 动态库以及未压缩资源，不仅决定了用户下载安装时的 **APK / AAB 包体积**，在运行时更会通过 `mmap` 直接转化为常驻内存开销。下一篇，我们就进入本系列第六篇——**《APK / AAB 包体大小全链路瘦身实战》**，把安装包里装的每一寸脂肪看清楚、减下来。

***

## 附：演示工程与测量环境

1.  **配套演示工程**：`MemoryDemo`，包含三大核心实测模块：
    *   `BitmapActivity`：对比 `4000 × 3000` 高清图在 `ARGB_8888`、`RGB_565` 与 `inSampleSize = 4` 采样解码下的 `allocationByteCount`、Native Heap 与 PSS 变化。
    *   `ChurnActivity`：100 万次循环、2 轮预热 + 7 轮交替测量，对比「每次创建 `ByteArray(64)`」与「循环外复用缓冲区」的每轮新增分配（`art.gc.bytes-allocated`）、GC 次数（`art.gc.gc-count`）与单轮耗时，取 7 轮中位数。
    *   `OomActivity` & `BigCache`：演示无界缓存触发 `growth limit` OOM、按字节计费的有界缓存自动淘汰，以及退至后台时响应 `onTrimMemory(TRIM_MEMORY_UI_HIDDEN)` 自动释放缓存。
2.  **测试设备与工具链版本**：
    *   **测试真机**：小米 13 Pro（`2210132C / nuwa`），骁龙 8 Gen 2，Android 16 / API 36。
    *   **构建与依赖版本**：JDK `17.0.0.1`、Gradle `8.7`、AGP `8.5.2`、Kotlin `2.0.21`、`minSdk 26` / `targetSdk 34`。
    *   **原始数据**：`MemoryDemo/results/review-retest/20261028-171754-device/article-summary.json`（含 bitmap / churn / cache / trim 四组记录）。
3.  **官方参考资料**：
    *   [Manage your app's memory | Android Developers](https://developer.android.com/topic/performance/memory)
    *   [Loading Large Bitmaps Efficiently | Android Developers](https://developer.android.com/topic/performance/graphics/load-bitmap)
    *   [Manage Bitmap Memory | Android Developers](https://developer.android.com/topic/performance/graphics/manage-memory)
    *   [ComponentCallbacks2 & onTrimMemory API Reference](https://developer.android.com/reference/android/content/ComponentCallbacks2)
    *   [Debug.MemoryInfo & RuntimeStats API Reference](https://developer.android.com/reference/android/os/Debug)
