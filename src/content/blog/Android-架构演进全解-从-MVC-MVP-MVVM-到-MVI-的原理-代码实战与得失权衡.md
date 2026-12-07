---
title: "Android 架构演进全解：从 MVC、MVP、MVVM 到 MVI 的原理、代码实战与得失权衡"
description: "同一业务、六种实现的可运行 Demo。穿透 MVC→MVP→MVVM→MVI：每一代解决了上一代的什么痛点，又付出了什么代价。含转屏丢数据、幽灵状态、粘性 Toast 的实机录屏。"
pubDate: "2026-11-29"
tags: ['架构', 'Android', 'Kotlin']
heroImage: "/images/Android-架构演进全解-从-MVC-MVP-MVVM-到-MVI-的原理-代码实战与得失权衡/01.png"
---

> 本文同步自掘金首发：[juejin.cn/post/7713119725756432411](https://juejin.cn/post/7713119725756432411)

> **导读**：在 Android 开发的十余年演进史中，客户端架构经历了从 **MVC → MVP → MVVM → MVI** 的四次重大迭代。很多开发者在学习这四个模式时，往往停留在“M 是什么、V 是什么、P/VM/I 是什么”的名词背诵上，却忽略了架构演进最核心的驱动力：**为什么上一代架构活不下去了？下一代架构究竟改动了哪根神经，才解决了上一代的痛点？又引入了什么新的代价？**
>
> 本文将采用**同一个经典业务场景**贯穿始终，用可横向对照的 Kotlin 代码完整实现这四种模式，配合架构图与时序图，带你彻底穿透概念迷雾，掌握 Android 架构演进的底层逻辑与工程选型之道。
>
> **配套工程**：本文所有代码都有可运行版本 —— [`ArchEvolutionDemo`](https://github.com/shuhui-sh/ArchEvolutionDemo)（[工程说明](https://github.com/shuhui-sh/ArchEvolutionDemo/blob/main/README.md)）。同一个业务、六种实现、可直接转屏对比，建议边读边跑。

***

## 目录

*   [一、架构演进的本质：我们在对抗什么？](#一架构演进的本质我们在对抗什么)
*   [二、统一业务场景定义（Model 层基石）](#二统一业务场景定义model-层基石)
*   [三、第一阶段：MVC（Model - View - Controller）](#三第一阶段mvcmodel---view---controller)
    *   [3.1 Android 中的尴尬现实：为什么 Activity 会沦为“上帝类”？](#31-android-中的尴尬现实为什么-activity-会沦为上帝类)
    *   [3.2 代码实战：MVC 实现用户查询](#32-代码实战mvc-实现用户查询)
    *   [3.3 MVC 的得与失：为什么它走到了尽头？](#33-mvc-的得与失为什么它走到了尽头)
*   [四、第二阶段：MVP（Model - View - Presenter）](#四第二阶段mvpmodel---view---presenter)
    *   [4.1 演进动机：如何把业务逻辑从 Activity 中彻底剥离？](#41-演进动机如何把业务逻辑从-activity-中彻底剥离)
    *   [4.2 代码实战：MVP 实现用户查询](#42-代码实战mvp-实现用户查询)
    *   [4.3 MVP 的得与失：接口爆炸与命令式 UI 之痛](#43-mvp-的得与失接口爆炸与命令式-ui-之痛)
*   [五、第三阶段：MVVM（Model - View - ViewModel）](#五第三阶段mvvmmodel---view---viewmodel)
    *   [5.1 演进动机：如何摆脱接口爆炸，从“命令式”走向“数据驱动”？](#51-演进动机如何摆脱接口爆炸从命令式走向数据驱动)
    *   [5.2 代码实战：MVVM 实现用户查询](#52-代码实战mvvm-实现用户查询)
    *   [5.3 MVVM 的得与失：散装状态分裂与粘性事件暗礁](#53-mvvm-的得与失散装状态分裂与粘性事件暗礁)
*   [六、第四阶段：MVI（Model - View - Intent）](#六第四阶段mvimodel---view---intent)
    *   [6.1 演进动机：如何用单向数据流（UDF）与状态机终结散装状态？](#61-演进动机如何用单向数据流udf与状态机终结散装状态)
    *   [6.2 代码实战：MVI 实现用户查询（Compose + XML 双视角）](#62-代码实战mvi-实现用户查询compose--xml-双视角)
    *   [6.3 MVI 的得与失：局部刷新痛点与模板代码代价](#63-mvi-的得与失局部刷新痛点与模板代码代价)
*   [七、四大架构演进脉络与全景对比](#七四大架构演进脉络与全景对比)
    *   [7.1 演进时间线与核心驱动力](#71-演进时间线与核心驱动力)
    *   [7.2 四大架构全方位横向对比表](#72-四大架构全方位横向对比表)
    *   [7.3 同一个点击事件在四种架构下的数据流向对比](#73-同一个点击事件在四种架构下的数据流向对比)
*   [八、工程实战选型建议：教条与务实的平衡](#八工程实战选型建议教条与务实的平衡)

***

## 一、架构演进的本质：我们在对抗什么？

在深入具体模式之前，我们需要先达成一个共识：**好架构不是为了炫技，而是为了以最低的维护成本对抗软件复杂度。** 在 Android 客户端开发中，任何架构模式都在试图解决以下三大永恒难题：

1.  **上帝类（God Activity / Fragment）**：
    Android 系统的 `Activity` 和 `Fragment` 天生承担了系统生命周期回调、Window 挂载、控件树渲染、权限申请等繁重职责。如果不加架构约束，把网络请求、数据库读写、数据格式转换、业务校验全部塞进 `Activity`，一个页面动辄三五千行代码，最终会演变成无人敢动的“屎山”。
2.  **异步生命周期与内存泄漏**：
    移动设备存在两类常见的页面重建场景：一是屏幕旋转、深色模式切换、语言/字体变更等**配置变更（Configuration Changes）**，二是应用退到后台后因内存不足被系统回收导致的**进程销毁重建（Process Death）**。当后台线程的网络请求刚刚返回，而前台 `Activity` 已经销毁或重建时，如何保证**不崩溃（NullPointerException / IllegalStateException）、不泄漏（持有旧 Activity 引用）、不丢数据**？
3.  **UI 状态一致性（State Consistency）**：
    当一个复杂页面包含几十个 UI 控件、多个并发异步请求时，如何确保界面上的 `Loading` 动画、空态占位图、错误重试按钮、业务列表数据之间**不会出现前后矛盾的“幽灵状态”**（例如：明明数据已经加载出来，屏幕中央却还挂着“网络错误请重试”的提示）？

> **一句话总结演进主线**：
> **MVC → MVP → MVVM → MVI** 的演进，本质上就是围绕 **“职责解耦” → “响应式数据驱动” → “单向数据流与状态收敛”** 这三个阶梯不断进化的历史。

***

## 二、统一业务场景定义（Model 层基石）

为了直观且公平地对比四种架构，我们定义一个统一的业务场景，并在四种模式中复用相同的底层数据模型（Repository）：

### 业务需求说明

页面提供“用户信息查询”与“点赞升级”两个核心交互，并配套三个便于直观对比架构差异的辅助能力：

1.  用户点击 **「加载用户」**（请求 `ID = "1001"`）或 **「加载失败用例」**（请求不存在的 `ID = "9999"`）按钮，界面显示加载进度条（`ProgressBar`），同时禁用按钮防止重复点击；
2.  异步请求 `UserRepository` 获取用户数据（耗时 1 秒）：
    *   **成功时**：隐藏进度条，恢复按钮，将用户姓名、等级以及**加载时间戳**（`加载于 HH:mm:ss`，用于转屏后一眼验证数据是否存活）格式化后展示在界面上；
    *   **失败时**：隐藏进度条，恢复按钮，弹出 `Toast` 提示错误原因，并在界面显示错误状态；
3.  用户点击 **「点赞 +1 级」** 按钮，将当前用户的等级 `+1` 并刷新界面展示；若尚未加载用户，则弹 `Toast` 提示；
4.  页面底部附带一条实时的 **「状态流日志」**（`FlowLogger` / `FlowLogPanel`），把每一步点击、回调与状态变化直接打印在屏幕上，方便横向对比不同架构下的数据流向。

![配套工程六种架构入口](/images/Android-架构演进全解-从-MVC-MVP-MVVM-到-MVI-的原理-代码实战与得失权衡/01.png)

### 公共数据层代码（Model 层底座）

> 可运行代码：[`User.kt`](https://github.com/shuhui-sh/ArchEvolutionDemo/blob/main/app/src/main/java/com/example/archdemo/common/User.kt) / [`UserRepository.kt`](https://github.com/shuhui-sh/ArchEvolutionDemo/blob/main/app/src/main/java/com/example/archdemo/common/UserRepository.kt)

```kotlin
// 1. 业务实体类：四种架构共用
data class User(
    val id: String,
    val name: String,
    val level: Int
)

// 2. 数据仓库层（模拟网络/数据库异步数据源；声明为 open 以便单元测试继承出 FakeUserRepository）
open class UserRepository(private val delayMillis: Long = 1_000L) {

    // 传统回调风格接口（供 MVC / MVP 演示使用）
    open fun fetchUserCallback(
        userId: String,
        onSuccess: (User) -> Unit,
        onError: (String) -> Unit
    ) {
        Thread {
            try {
                Thread.sleep(delayMillis)
                if (userId == SUCCESS_ID) {
                    onSuccess(successUser())
                } else {
                    onError(notFoundMessage(userId))
                }
            } catch (e: InterruptedException) {
                Thread.currentThread().interrupt()
            }
        }.start()
    }

    // 现代协程挂起接口（供 MVVM / MVI / 务实派演示使用）
    open suspend fun fetchUserSuspend(userId: String): Result<User> {
        delay(delayMillis)
        return if (userId == SUCCESS_ID) {
            Result.success(successUser())
        } else {
            Result.failure(IllegalArgumentException(notFoundMessage(userId)))
        }
    }

    protected fun successUser() = User(id = SUCCESS_ID, name = "架构师小明", level = 99)

    protected fun notFoundMessage(userId: String) = "未找到该用户 (ID: $userId)"

    companion object {
        const val SUCCESS_ID = "1001"
        const val FAIL_ID = "9999"
    }
}
```

> *注：协程并非 MVVM/MVI 专属（MVP 同样可以引入协程），这里按各架构盛行时代的典型技术栈搭配（回调 vs 协程），以还原真实的演进体验。*

下面，我们依次看四种架构如何围绕这个 `UserRepository` 构建上层代码。

***

## 三、第一阶段：MVC（Model - View - Controller）

### 3.1 Android 中的尴尬现实：为什么 Activity 会沦为“上帝类”？

在经典软件工程定义中，MVC 将应用划分为三个角色：

*   **Model（模型）**：负责业务数据结构、数据持久化与网络请求（如 `UserRepository`）。
*   **View（视图）**：负责界面元素的绘制与展示（如 `layout.xml` 与 `View` 控件）。
*   **Controller（控制器）**：负责接收用户的交互输入，处理业务调度，通知 Model 更新数据并驱动 View 刷新。

```mermaid
graph LR
    View[View 视图层<br/>layout.xml / 控件] -->|1. 用户触发点击事件| Controller[Controller 控制器<br/>Activity / Fragment]
    Controller -->|2. 调用数据接口| Model[Model 数据层<br/>UserRepository]
    Model -->|3. 数据返回通知| Controller
    Controller -->|4. 直接操作控件更新| View
```

**为什么经典 MVC 在 Android 中水土不服？**
在 Android 的设计中，XML 布局文件（`layout.xml`）仅仅是一份静态的 UI 描述文件，缺乏独立的数据监听和逻辑表达能力。想要操作任何一个控件（如 `binding.progressBar.visibility = View.VISIBLE` 或 `binding.tvUserInfo.text = ...`），都必须通过 `Activity` 或 `Fragment` 持有的控件引用来完成。

结果就是：**`Activity` 既要充当 Controller（设置 `OnClickListener`、发起网络请求、处理业务分支），又要充当 View（绑定视图、修改控件属性、弹 `Toast`）。** View 层与 Controller 层在 `Activity` 中彻底粘连在了一起，被开发者戏称为 **“Model - Activity 模式”**。

### 3.2 代码实战：MVC 实现用户查询

> 可运行代码：[`ArchEvolutionDemo/app/src/main/java/com/example/archdemo/mvc/MvcUserActivity.kt`](https://github.com/shuhui-sh/ArchEvolutionDemo/blob/main/app/src/main/java/com/example/archdemo/mvc/MvcUserActivity.kt)

```kotlin
class MvcUserActivity : AppCompatActivity() {

    // Activity 直接持有 Model
    private val repository = UserRepository()

    // 业务状态直接躺在 Activity 字段里 —— 转屏即丢
    private var currentUser: User? = null
    private var loadedAt: String? = null

    private lateinit var binding: ActivityUserBinding
    private lateinit var logger: FlowLogger

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityUserBinding.inflate(layoutInflater)
        setContentView(binding.root)
        logger = FlowLogger(binding.tvFlowLog)

        binding.tvScreenTitle.text = "① MVC —— Activity 既当 View 又当 Controller"
        binding.tvHint.text = "转屏后 currentUser 会丢：数据活在 Activity 字段里"
        binding.debugPanel.visibility = View.GONE
        binding.tvError.visibility = View.GONE
        binding.tvUserInfo.text = "请点击按钮加载"

        // 每次 onCreate 都执行：转屏时可以从这行日志看到状态被清零
        logger.log("[Note]", "onCreate 重新执行，currentUser = $currentUser")

        binding.btnLoad.setOnClickListener {
            logger.log("[View]", "用户点击『加载用户』")
            loadUserData(UserRepository.SUCCESS_ID)
        }
        binding.btnLoadFail.setOnClickListener {
            logger.log("[View]", "用户点击『加载失败用例』")
            loadUserData(UserRepository.FAIL_ID)
        }
        binding.btnLike.setOnClickListener { onLikeClicked() }
    }

    private fun loadUserData(userId: String) {
        // ===== View 职责：改界面 =====
        binding.progressBar.visibility = View.VISIBLE
        setButtonsEnabled(false)
        binding.tvError.visibility = View.GONE

        // ===== Controller 职责：调数据层 =====
        logger.log("[Controller]", "repository.fetchUserCallback($userId)")
        repository.fetchUserCallback(
            userId = userId,
            onSuccess = { user ->
                // 隐患：匿名回调隐式持有外部 Activity 强引用，在后台线程返回前旧 Activity 无法被 GC 回收
                runOnUiThread {
                    // 线程切换、销毁判断，全得自己写（仅能防崩溃，无法消除请求期间的内存泄漏）
                    if (isDestroyed || isFinishing) return@runOnUiThread
                    currentUser = user
                    loadedAt = stamp()

                    // ===== 又回到 View 职责 =====
                    binding.progressBar.visibility = View.GONE
                    setButtonsEnabled(true)
                    binding.tvUserInfo.text = format(user)
                    logger.log("[View]", "tvUserInfo.text = 拼装好的文案")
                }
            },
            onError = { message ->
                runOnUiThread {
                    if (isDestroyed || isFinishing) return@runOnUiThread
                    binding.progressBar.visibility = View.GONE
                    setButtonsEnabled(true)
                    binding.tvUserInfo.text = "加载失败"
                    Toast.makeText(this, message, Toast.LENGTH_SHORT).show()
                    logger.log("[View]", "Toast + 错误文案，也全在 Activity 里")
                }
            }
        )
    }

    private fun onLikeClicked() {
        val user = currentUser
        if (user == null) {
            Toast.makeText(this, "请先加载用户数据", Toast.LENGTH_SHORT).show()
            logger.log("[View]", "未加载就点赞 → 直接 Toast")
            return
        }
        // 业务计算（+1）和 UI 刷新（改 TextView）粘在一起
        val updated = user.copy(level = user.level + 1)
        currentUser = updated
        binding.tvUserInfo.text = format(updated)
        logger.log("[Activity]", "等级 +1 并直接改 TextView（业务与 UI 混杂）")
    }

    private fun format(user: User): String =
        "姓名：${user.name} | 等级：Lv.${user.level}（加载于 ${loadedAt ?: "-"}）"

    private fun setButtonsEnabled(enabled: Boolean) {
        binding.btnLoad.isEnabled = enabled
        binding.btnLoadFail.isEnabled = enabled
        binding.btnLike.isEnabled = enabled
    }
}
```

#### 运行效果演示（加载 → 点赞 → 转屏数据丢失）

观察下方 Demo 录屏：点击 **「加载用户」** 与 **「点赞 +1 级」** 后，界面展示了 `Lv.100` 和加载时间戳；**一旦旋转屏幕，`Activity` 重建，原本存在字段里的 `currentUser` 瞬间蒸发**，页面退回初始态，日志重新打出 `onCreate 重新执行，currentUser = null`：

![MVC 加载点赞与转屏数据丢失演示](/images/Android-架构演进全解-从-MVC-MVP-MVVM-到-MVI-的原理-代码实战与得失权衡/02.png)

### 3.3 MVC 的得与失：为什么它走到了尽头？

*   **优点**：
    *   **零额外分层成本**：没有接口契约、没有中间类，代码直来直去，写小型 Demo 或纯静态展示页非常快。
*   **致命缺点**：
    1.  **职责严重失衡（God Activity）**：`Activity` 既是裁判又是运动员。随着业务膨胀，网络回调、JSON 解析、状态判断、动画控制全部堆砌在同一个类里，可维护性呈指数级下降。
    2.  **单元测试几乎为零**：所有业务逻辑（如等级 `+1` 计算、展示文案拼装）都死死绑在 `AppCompatActivity` 的私有方法里，强依赖 Android SDK 环境（`TextView`、`Toast`、`runOnUiThread`），无法脱离真机或模拟器在纯 JVM 上运行高速单元测试。
    3.  **内存泄漏与崩溃高发**：异步线程的匿名回调隐式持有外部 `Activity` 的强引用；屏幕一旦旋转，旧 `Activity` 在请求返回前无法被 GC 回收（请求越长，泄漏窗口越大）。同时新重建的 `Activity` 丢失了 `currentUser` 数据，用户看到界面被清空。

***

## 四、第二阶段：MVP（Model - View - Presenter）

### 4.1 演进动机：如何把业务逻辑从 Activity 中彻底剥离？

为了把 `Activity` 从泥潭里拉出来，Android 社区引入了 **MVP（Model - View - Presenter）** 模式。

MVP 对 MVC 做了两刀精准的外科手术：

1.  **明确将 `Activity` 降级为纯粹的 `View`（Passive View）**：`Activity` 只允许做最“愚蠢”的 UI 渲染动作（显示/隐藏控件、设置文本、弹 Toast），严禁在 `Activity` 中出现任何业务计算或数据拼装逻辑。
2.  **引入中间人 `Presenter`（主持者）并面向接口编程**：彻底切断 View 与 Model 的直接联系。`Presenter` 是一个**不导入任何 `android.*` 包的纯 Java/Kotlin 类**，它一方面调用 `Model` 获取数据，另一方面通过抽象的 `Contract.View` 接口**命令** `Activity` 更新界面。

```mermaid
sequenceDiagram
    actor User as 用户
    participant View as View 层<br/>(MvpUserActivity)
    participant Presenter as Presenter 层<br/>(UserPresenter)
    participant Model as Model 层<br/>(UserRepository)

    User->>View: 1. 点击「加载用户」按钮
    View->>Presenter: 2. presenter.loadUser(1001)
    Presenter->>View: 3. view.clearErrorState() / showLoading()
    Presenter->>Model: 4. fetchUserCallback(1001)
    Model-->>Presenter: 5. onSuccess(User)
    Note over Presenter: 6. 处理业务逻辑：<br/>拼装展示文案、保存当前用户状态
    Presenter->>View: 7. view.hideLoading()
    Presenter->>View: 8. view.renderUserInfo(formattedText)
```

### 4.2 代码实战：MVP 实现用户查询

> 可运行代码：[`ArchEvolutionDemo/app/src/main/java/com/example/archdemo/mvp/`](https://github.com/shuhui-sh/ArchEvolutionDemo/tree/main/app/src/main/java/com/example/archdemo/mvp)（`UserContract` / `UserPresenter` / `MvpUserActivity`）

#### 第一步：定义契约接口 `UserContract`

MVP 的标志性特征是先写一个 `Contract` 契约接口，把 View 能做的 UI 动作和 Presenter 能处理的业务入口全部罗列清楚（留意 `View` 里的 `clearErrorState()` 和 `log()`——连清错误条、打一条屏幕日志都必须占用一个接口方法）：

```kotlin
interface UserContract {

    interface View {
        fun showLoading()
        fun hideLoading()
        fun renderUserInfo(text: String)
        fun showErrorState()
        fun clearErrorState()
        fun showToast(message: String)

        /** 把日志打到屏幕上。连"调试日志"都要占一个接口方法 —— 这就是契约的成本 */
        fun log(tag: String, message: String)
    }

    interface Presenter {
        fun loadUser(userId: String)
        fun onLikeClicked()

        /** Activity 销毁时解绑引用，避免内存泄漏 */
        fun onDetach()
    }
}
```

#### 第二步：实现 `UserPresenter`（纯 Kotlin 类，零 Android 依赖）

```kotlin
class UserPresenter(
    private var view: UserContract.View?,
    private val repository: UserRepository = UserRepository()
) : UserContract.Presenter {

    private var currentUser: User? = null
    private var loadedAt: String? = null

    override fun loadUser(userId: String) {
        // 命令式：先手动把上次的错误态清掉（忘了写 = 幽灵状态不消失）
        view?.clearErrorState()
        view?.showLoading()
        view?.log("[Presenter]", "repository.fetchUserCallback($userId)")

        repository.fetchUserCallback(
            userId = userId,
            onSuccess = { user ->
                currentUser = user
                loadedAt = stamp()

                // 成功分支：三条命令，一条都不能少
                view?.hideLoading()
                view?.renderUserInfo(format(user))
                view?.log("[Presenter]", "fetch 成功 → 命令 View 渲染")
            },
            onError = { message ->
                // 失败分支：同样三条命令，必须和成功分支对齐
                view?.hideLoading()
                view?.showErrorState()
                view?.showToast(message)
                view?.log("[Presenter]", "fetch 失败 → 命令 View 显示错误")
            }
        )
    }

    override fun onLikeClicked() {
        val user = currentUser
        if (user == null) {
            view?.showToast("请先加载用户数据")
            return
        }
        val updated = user.copy(level = user.level + 1)
        currentUser = updated
        view?.renderUserInfo(format(updated))
        view?.log("[Presenter]", "等级 +1（业务在 Presenter 里，Activity 不知道）")
    }

    private fun format(user: User): String =
        "姓名：${user.name} | 等级：Lv.${user.level}（加载于 ${loadedAt ?: "-"}）"

    override fun onDetach() {
        view = null
    }
}
```

#### 第三步：实现 `MvpUserActivity`（只做提线木偶）

```kotlin
class MvpUserActivity : AppCompatActivity(), UserContract.View {

    private lateinit var presenter: UserContract.Presenter
    private lateinit var binding: ActivityUserBinding
    private lateinit var logger: FlowLogger

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityUserBinding.inflate(layoutInflater)
        setContentView(binding.root)
        logger = FlowLogger(binding.tvFlowLog)

        binding.tvScreenTitle.text = "② MVP —— Activity 只做提线木偶"
        binding.tvHint.text = "转屏后 Presenter 会重建，currentUser 同样丢失"
        binding.debugPanel.visibility = View.GONE
        binding.tvError.visibility = View.GONE
        binding.tvUserInfo.text = "请点击按钮加载"

        // 注入自己作为 View 实现
        presenter = UserPresenter(view = this)

        // Activity 只转发事件，不做任何判断
        binding.btnLoad.setOnClickListener { presenter.loadUser(UserRepository.SUCCESS_ID) }
        binding.btnLoadFail.setOnClickListener { presenter.loadUser(UserRepository.FAIL_ID) }
        binding.btnLike.setOnClickListener { presenter.onLikeClicked() }

        log("[View]", "onCreate 重新执行：新建了一个 Presenter，上一份数据已丢失")
    }

    // ================== 以下全是无脑的 UI 渲染 ==================

    override fun showLoading() = runOnUiThread {
        binding.progressBar.visibility = View.VISIBLE
        setButtonsEnabled(false)
    }

    override fun hideLoading() = runOnUiThread {
        binding.progressBar.visibility = View.GONE
        setButtonsEnabled(true)
    }

    override fun renderUserInfo(text: String) = runOnUiThread {
        binding.tvUserInfo.text = text
    }

    override fun showErrorState() = runOnUiThread {
        binding.tvUserInfo.text = "加载失败"
        binding.tvError.visibility = View.VISIBLE
    }

    override fun clearErrorState() = runOnUiThread {
        binding.tvError.visibility = View.GONE
    }

    override fun showToast(message: String) = runOnUiThread {
        Toast.makeText(this, message, Toast.LENGTH_SHORT).show()
    }

    override fun log(tag: String, message: String) = runOnUiThread {
        logger.log(tag, message)
    }

    private fun setButtonsEnabled(enabled: Boolean) {
        binding.btnLoad.isEnabled = enabled
        binding.btnLoadFail.isEnabled = enabled
        binding.btnLike.isEnabled = enabled
    }

    override fun onDestroy() {
        super.onDestroy()
        // 必须在这里切断引用，否则 Presenter 会一直攥着已销毁的 Activity
        presenter.onDetach()
    }
}
```

#### 运行效果截图（Presenter 命令流 vs 转屏后依然丢数据）

从下方运行截图可以看到：点击加载与点赞后，底部日志清晰印证了「业务全在 `[Presenter]` 里执行，再逐条命令 View 渲染」；但旋转屏幕后，由于 `Presenter` 是在 `Activity.onCreate()` 里重新 `new` 出来的，`currentUser` 依然逃不过丢失的命运：

|                                                                                                                                                                                  MVP 加载并点赞后（`[Presenter]` 逐条命令 View）                                                                                                                                                                                  |                                                                                                                                                                                     转屏后（重建 `Presenter`，数据同样丢失）                                                                                                                                                                                     |
| :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| ![MVP 加载与点赞效果](/images/Android-架构演进全解-从-MVC-MVP-MVVM-到-MVI-的原理-代码实战与得失权衡/03.png) | ![MVP 转屏数据丢失](/images/Android-架构演进全解-从-MVC-MVP-MVVM-到-MVI-的原理-代码实战与得失权衡/04.png) |

### 4.3 MVP 的得与失：接口爆炸与命令式 UI 之痛

**优点：**

*   **关注点彻底分离**：`Activity` 变得非常清爽，只负责控件操作；所有业务逻辑都集中在 `Presenter` 中。
*   **极佳的单元测试能力**：因为 `UserPresenter` 只依赖 `UserContract.View` 接口，不依赖任何 Android 类，只需手写一个记录调用序列的假 View（`RecordingView`），配合 `FakeUserRepository`，就能在纯 JVM 上毫秒级验证命令顺序（完整代码见 [`UserPresenterTest.kt`](https://github.com/shuhui-sh/ArchEvolutionDemo/blob/main/app/src/test/java/com/example/archdemo/mvp/UserPresenterTest.kt)）。

```kotlin
private class RecordingView : UserContract.View {
    val calls = mutableListOf<String>()
    var renderedText: String? = null

    override fun showLoading() { calls += "showLoading" }
    override fun hideLoading() { calls += "hideLoading" }
    override fun renderUserInfo(text: String) {
        calls += "renderUserInfo"
        renderedText = text
    }
    override fun showErrorState() { calls += "showErrorState" }
    override fun clearErrorState() { calls += "clearErrorState" }
    override fun showToast(message: String) { calls += "showToast" }
    override fun log(tag: String, message: String) { calls += "log" }
}

@Test
fun `加载成功：Presenter 按正确顺序命令 View`() {
    val view = RecordingView()
    val presenter = UserPresenter(
        view = view,
        repository = FakeUserRepository(Result.success(User("1001", "架构师小明", 99)))
    )

    presenter.loadUser("1001")

    assertEquals(
        listOf("clearErrorState", "showLoading", "hideLoading", "renderUserInfo"),
        view.calls.filter { it != "log" }
    )
    assertTrue(view.renderedText!!.startsWith("姓名：架构师小明 | 等级：Lv.99"))
}
```

**缺点（催生 MVVM 的三大痛点）：**

1.  **接口爆炸（Contract Hell）**：
    每增加一个细小的 UI 变化（比如“改一下按钮颜色”、“显示/隐藏右上角小红点”），都必须同时修改三个地方：在 `Contract.View` 加接口声明 → 在 `Activity` 实现该方法 → 在 `Presenter` 调用该方法。你看上面的 `UserContract.View`，仅仅是为了演示清错误态和打印一条屏幕日志，就被迫多出 `clearErrorState()` 和 `log()` 两个方法；在复杂业务页面中，`Contract.View` 往往膨胀到四五十个方法，维护苦不堪言。
2.  **命令式 UI 操纵极易漏掉状态重置**：
    请注意看 `UserPresenter` 的代码：每次请求开始要手动调 `view?.clearErrorState()` 和 `view?.showLoading()`，在成功分支要记得调 `view?.hideLoading()`，在失败分支也要记得调 `view?.hideLoading()`。当业务分支有七八个时，只要有一个 `if-else` 分支程序员忘了写 `hideLoading()`，线上就会出现界面永远卡死在转圈的 Bug！这就是**命令式驱动 UI**（Imperative UI）的天然缺陷。
3.  **手动管理生命周期与配置变更丢数据**：
    每个 Presenter 都要写 `onAttach` / `onDetach`，每个回调都要写 `view?.xxx()`；即便手写了 `view = null`，后台线程回调与主线程 `onDestroy` 之间仍存在竞态窗口（如 `view` 的跨线程可见性，以及 `runOnUiThread` 排队滞后导致任务在销毁后才执行）。而且当手机屏幕旋转导致 `Activity` 重建时，`Presenter` 也会随之重新 `new` 出来，之前加载好的 `currentUser` 瞬间丢失。

***

## 五、第三阶段：MVVM（Model - View - ViewModel）

### 5.1 演进动机：如何摆脱接口爆炸，从“命令式”走向“数据驱动”？

2017 年 Google 正式推出 **Android Jetpack 架构组件（Architecture Components）**，包含自带生命周期感知能力的 `ViewModel` 与 `LiveData`，Android 开发自此全面进入 **MVVM（Model - View - ViewModel）** 时代。后来，Kotlin 协程库（`kotlinx.coroutines`，注意它并不属于 Jetpack）提供的数据流 `StateFlow` 逐渐取代 `LiveData`，成为 MVVM 与 MVI 更常用的状态载体。

MVVM 相比 MVP 最核心的思维跃迁是什么？
**它把“Presenter 拿着大喇叭命令 View 干活”，变成了“ViewModel 只管修改自己的数据，View 像订阅报纸一样观察数据变化并自动刷新”。**

```mermaid
graph LR
    View[View 视图层<br/>Activity / Fragment / XML] -->|1. 调用业务方法| VM[ViewModel 视图模型<br/>持有 LiveData / Flow]
    VM -->|2. 协程调用| Model[Model 数据层<br/>UserRepository]
    Model -->|3. 返回结果 Result| VM
    VM -.->|4. 数据变更自动推送<br/>Observer 观察者模式| View
```

*   **彻底消灭 `Contract.View` 接口**：`ViewModel` **完全不知道 `View` 的存在**，不持有任何 `View` 接口引用。
*   **生命周期安全与状态留存**：Jetpack 的 `ViewModel` 存储在 `ViewModelStore` 中，生命周期比 `Activity` 更长。屏幕旋转等配置变更导致 `Activity` 重建时，`ViewModel` 实例原封不动地保留下来，页面自动恢复旋转前的数据，且 `viewModelScope` 会在页面真正退出时自动取消协程，告别手动 `onDetach` 解绑。（注：`ViewModel` 仅跨越配置变更存活；若 App 在后台因内存不足被系统杀死进程，`ViewModel` 同样会被销毁，此时需配合 `SavedStateHandle` 或本地持久化恢复状态。）

### 5.2 代码实战：MVVM 实现用户查询

> 可运行代码：[`ArchEvolutionDemo/app/src/main/java/com/example/archdemo/mvvm/`](https://github.com/shuhui-sh/ArchEvolutionDemo/tree/main/app/src/main/java/com/example/archdemo/mvvm)（`UserViewModel` / `MvvmUserActivity`，一次性事件包装见 [`Event.kt`](https://github.com/shuhui-sh/ArchEvolutionDemo/blob/main/app/src/main/java/com/example/archdemo/common/Event.kt)）

#### 第一步：编写 `UserViewModel`（无需定义任何 View 接口，内置两个痛点演示开关）

```kotlin
// 社区为 LiveData 粘性事件发明的一次性包装补丁（EventWrapper 思路）
class Event<out T>(private val content: T) {
    private var handled = false
    fun getContentIfNotHandled(): T? {
        if (handled) return null
        handled = true
        return content
    }
}

class UserViewModel(
    private val repository: UserRepository = UserRepository()
) : ViewModel() {

    private var currentUser: User? = null
    private var loadedAt: String? = null

    // ===== 散装状态：多份独立的 LiveData =====
    private val _isLoading = MutableLiveData(false)
    val isLoading: LiveData<Boolean> = _isLoading

    private val _userInfoText = MutableLiveData("请点击按钮加载")
    val userInfoText: LiveData<String> = _userInfoText

    private val _isError = MutableLiveData(false)
    val isError: LiveData<Boolean> = _isError

    // ===== 故障演示开关（用于在 Demo 中亲手复现 5.3 的两大痛点）=====
    /** 打开后，成功分支故意不重置 isError → 制造「数据出来了，错误条还挂着」的幽灵状态 */
    var simulateGhostState = false

    /** true：用原生 LiveData（粘性，转屏重放）；false：用 Event 包装（社区补丁） */
    var stickyToast = true

    private val _stickyToast = MutableLiveData<String?>()
    val stickyToastMessage: LiveData<String?> = _stickyToast

    private val _onceToast = MutableLiveData<Event<String>?>()
    val onceToastEvent: LiveData<Event<String>?> = _onceToast

    fun loadUser(userId: String) {
        viewModelScope.launch {
            _isLoading.value = true
            _userInfoText.value = "正在拼命加载中..."
            // 注意：这里刻意不动 _isError。
            // 只有在成功分支里重置它 —— 一旦漏写，就是幽灵状态。
            val result = repository.fetchUserSuspend(userId)
            _isLoading.value = false

            result.onSuccess { user ->
                currentUser = user
                loadedAt = stamp()
                _userInfoText.value = format(user)
                if (!simulateGhostState) {
                    _isError.value = false
                }
            }.onFailure { e ->
                _isError.value = true
                _userInfoText.value = "加载失败"
                emitToast(e.message ?: "未知错误")
            }
        }
    }

    fun onLikeClicked() {
        val user = currentUser
        if (user == null) {
            emitToast("请先加载用户数据")
            return
        }
        val updated = user.copy(level = user.level + 1)
        currentUser = updated
        _userInfoText.value = format(updated)
    }

    private fun format(user: User): String =
        "姓名：${user.name} | 等级：Lv.${user.level}（加载于 ${loadedAt ?: "-"}）"

    private fun emitToast(message: String) {
        if (stickyToast) {
            _stickyToast.value = message
        } else {
            _onceToast.value = Event(message)
        }
    }
}
```

#### 第二步：编写 `MvvmUserActivity`（订阅数据流，数据驱动 UI）

*(注：在 MVVM 中，你既可以在代码中通过 `observe` 绑定 UI，也可以使用 XML `DataBinding` 在布局中通过 `android:text="@{viewModel.userInfoText}"` 自动绑定)*

```kotlin
class MvvmUserActivity : AppCompatActivity() {

    // Jetpack 托管：转屏时 ViewModel 不重建，数据自动保留
    private val viewModel: UserViewModel by viewModels()

    private lateinit var binding: ActivityUserBinding
    private lateinit var logger: FlowLogger

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityUserBinding.inflate(layoutInflater)
        setContentView(binding.root)
        logger = FlowLogger(binding.tvFlowLog)

        binding.tvScreenTitle.text = "③ MVVM —— 数据驱动 + 散装 LiveData"
        binding.tvHint.text = "转屏：数据还在 ✓；失败后转屏，Toast 会再弹一次"
        binding.debugPanel.visibility = View.VISIBLE

        // ===== 1. 绑定输入：View 调 ViewModel 的方法 =====
        binding.btnLoad.setOnClickListener {
            logger.log("[View]", "onClick → viewModel.loadUser(1001)")
            viewModel.loadUser(UserRepository.SUCCESS_ID)
        }
        binding.btnLoadFail.setOnClickListener {
            logger.log("[View]", "onClick → viewModel.loadUser(9999)")
            viewModel.loadUser(UserRepository.FAIL_ID)
        }
        binding.btnLike.setOnClickListener {
            logger.log("[View]", "onClick → viewModel.onLikeClicked()")
            viewModel.onLikeClicked()
        }

        binding.swGhost.isChecked = viewModel.simulateGhostState
        binding.swGhost.setOnCheckedChangeListener { _, checked ->
            viewModel.simulateGhostState = checked
            logger.log("[View]", "幽灵状态开关 = $checked")
        }
        binding.swSticky.isChecked = viewModel.stickyToast
        binding.swSticky.setOnCheckedChangeListener { _, checked ->
            viewModel.stickyToast = checked
            logger.log("[View]", "粘性 Toast 开关 = $checked")
        }

        // ===== 2. 订阅输出：数据是什么，UI 就自动变成什么 =====
        viewModel.isLoading.observe(this) { loading ->
            binding.progressBar.isVisible = loading
            setButtonsEnabled(!loading)
            logger.log("[Observe]", "isLoading = $loading")
        }
        viewModel.userInfoText.observe(this) { text ->
            binding.tvUserInfo.text = text
            logger.log("[Observe]", "userInfoText = $text")
        }
        viewModel.isError.observe(this) { error ->
            binding.tvError.isVisible = error
            logger.log("[Observe]", "isError = $error")
        }
        viewModel.stickyToastMessage.observe(this) { message ->
            if (!message.isNullOrEmpty()) {
                Toast.makeText(this, message, Toast.LENGTH_SHORT).show()
                logger.log("[Observe]", "stickyToast = $message（粘性：新观察者会收到最后一条）")
            }
        }
        viewModel.onceToastEvent.observe(this) { event ->
            event?.getContentIfNotHandled()?.let { message ->
                Toast.makeText(this, message, Toast.LENGTH_SHORT).show()
                logger.log("[Observe]", "onceToast = $message（Event 包装：只消费一次）")
            }
        }

        logger.log("[Note]", "onCreate 重新执行，但 ViewModel 没重建 → 数据还在")
    }

    private fun setButtonsEnabled(enabled: Boolean) {
        binding.btnLoad.isEnabled = enabled
        binding.btnLoadFail.isEnabled = enabled
        binding.btnLike.isEnabled = enabled
    }
}
```

#### 运行效果截图（转屏数据存活）

加载用户后旋转屏幕，得益于 Jetpack `ViewModel` 跨越配置变更存活，**姓名、等级与加载时间戳原封不动地保留了下来**，告别了 MVC / MVP 转屏就丢数据的尴尬：

![MVVM 转屏数据保留](/images/Android-架构演进全解-从-MVC-MVP-MVVM-到-MVI-的原理-代码实战与得失权衡/05.png)

### 5.3 MVVM 的得与失：散装状态分裂与粘性事件暗礁

**优点：**

*   **解耦彻底且告别接口模板**：没有了烦人的 `Contract` 接口，加一个字段只需加一个 `LiveData`/`Flow` 并在 View 中观察即可。
*   **响应式数据驱动**：只要 `_isLoading.value` 变成 `false`，所有依赖加载态的控件（如 `progressBar` 隐藏、三个按钮恢复可点击）都会一次性自动同步，不会像 MVP 那样漏调方法。
*   **原生生命周期保护**：屏幕旋转数据不丢失，后台不刷新 UI，销毁自动释放。

**缺点（当业务复杂度上升时，催生 MVI 的三大痛点）：**

**① 状态分裂（State Fragmentation）与“幽灵状态”**

在上面的小例子中，我们已经有 4 个 `LiveData`。而在真实的大型业务页面中，一个 `ViewModel` 往往会定义 **15 \~ 30 个散装的 `MutableLiveData`**（如 `_isLoading`、`_isError`、`_isEmpty`、`_userList`、`_bannerData`、`_filterType`……）。

```kotlin
// 典型散装 MVVM 的灾难现场：当多个异步任务交错返回时，极易漏改某个状态变量
_isLoading.value = false
_userInfoText.value = format(user)
// 糟了！上次请求失败时把 _isError 设为了 true，这次成功时忘了重置回 false！
// 结果：界面成功展示了用户信息，下面还挂着一条“网络异常，请重试”的错误条！
```

在 Demo 中打开 **「模拟幽灵状态」** 开关，先点失败、再点加载用户，就能亲眼看到这种非法状态在屏幕上活生生出现：

![MVVM 散装状态导致的幽灵状态现场](/images/Android-架构演进全解-从-MVC-MVP-MVVM-到-MVI-的原理-代码实战与得失权衡/06.png)

因为状态分散在几十个独立的变量里，缺乏**单一可信源（Single Source of Truth）**，状态之间的互斥与组合关系全靠程序员人脑记忆，极易产生非法的“幽灵状态”。

**② 多入口与双向绑定的状态溯源困境**

View 层可以随意调用 ViewModel 的几十个公开方法，如果再配合 XML `DataBinding` 的双向绑定（`@={}`），当线上某个状态值不对时，你根本分不清到底是哪个方法、哪个回调、还是哪个 XML 控件修改了这个值。

**③ `LiveData` 粘性事件（Sticky Event）引发的副作用重放灾难**

在上面的代码中，默认开启了原生 `LiveData` 通道 `_stickyToast`。当加载失败弹出一次 Toast 并自然消失后，用户只要把手机横过来（屏幕旋转），新重建的 `MvvmUserActivity` 重新调用 `viewModel.stickyToastMessage.observe(this)`——由于 `LiveData` 天生具有粘性（会把最后一次的值立刻推给新观察者），**刚刚弹过的错误 Toast 会莫名其妙地凭空再弹一次！**（Demo 中关闭「粘性 Toast」开关即可切换为 `Event` 包装补丁做对比）：

![MVVM LiveData 粘性事件在转屏后重放 Toast](/images/Android-架构演进全解-从-MVC-MVP-MVVM-到-MVI-的原理-代码实战与得失权衡/07.png)

***

## 六、第四阶段：MVI（Model - View - Intent）

### 6.1 演进动机：如何用单向数据流（UDF）与状态机终结散装状态？

随着 **Kotlin Coroutines Flow** 的成熟以及 **Jetpack Compose（声明式 UI 框架）** 的全面铺开，吸收了前端 Redux / Elm 函数式架构思想的 **MVI（Model - View - Intent）** 成为了现代 Android 架构的集大成者。

在阅读 MVI 时，请务必刷新你对 **M** 和 **I** 的认知：

*   **Model（UI 状态模型 `UiState`）**：在 MVI 中，Model 不再指底层的数据仓库，而是指**整个页面在某一时刻的唯一、不可变（Immutable）状态快照**。页面上的所有元素（是否加载中、显示什么文本、是否报错）全部收拢在这**唯一的一个 `data class`** 中。
*   **View（声明式视图）**：只做一件事——把 `UiState` 映射为屏幕像素，即著名的公式：**`UI = f(State)`**。
*   **Intent（用户意图 `UiIntent`）**：注意，它绝不是 Android 系统的 `android.content.Intent`！它代表**用户在界面上发起的操作意图**（如“请求加载用户”、“点击点赞按钮”），通常使用 Kotlin 的密封接口 `sealed interface` 进行穷举。

```mermaid
graph LR
    subgraph UDF[MVI 单向数据流闭环  UDF ]
        View[View 视图层<br/>Compose / Activity] -->|1. 发送唯一意图入口<br/>dispatch: UiIntent| VM[ViewModel 状态机<br/>处理业务逻辑 & Reducer]
        VM -->|2. 调用数据层| Repo[Repository 数据源]
        Repo -->|3. 返回数据结果| VM
        VM -->|4. copy 演进出新状态<br/>唯一 StateFlow 承载 UiState| View
        VM -.->|5. 一次性副作用管道<br/>Channel 发送 UiEffect 如 Toast/导航| View
    end
```

**MVI 是如何精准狙击 MVVM 三大痛点的？**

1.  **对治“散装状态分裂”** → **状态唯一可信源**：废弃散装的十几个 `LiveData`，整个 `ViewModel` 只对外暴露**唯一的一个 `StateFlow<UserUiState>`**。每次状态变更通过 `data class` 的 `copy()` 原子性生成新状态，从根源上消灭“幽灵状态”。
2.  **对治“多入口难以溯源”** → **严格的单向数据流（UDF）**：View 不再调用 ViewModel 的五花八门的方法，只通过唯一的 `dispatch(intent: UserUiIntent)` 发送意图。数据永远沿着 `Intent -> ViewModel -> State -> View` 单向流动。
3.  **对治“粘性事件重放”** → **剥离一次性副作用（`UiEffect`）**：将持久化的“页面状态（`UiState`）”与瞬时的“一次性事件（`UiEffect`，如弹 Toast、页面路由跳转）”严格区分。`UiState` 用 `StateFlow`（屏幕旋转自动恢复界面），`UiEffect` 用 `Channel`（消费一次即销毁，屏幕旋转绝不重放）。
    但要注意 `Channel` 的另一半语义：它是**点对点**而非广播——页面不可见时事件会在缓冲区排队，回到前台才送达；多个 collector 还会竞争分食同一条消息。所以它保证的是“不重放”，并不保证“立即送达”。若确实需要广播语义，应改用 `SharedFlow`（`replay = 0`）。

### 6.2 代码实战：MVI 实现用户查询（Compose + XML 双视角）

> 可运行代码：[`ArchEvolutionDemo/app/src/main/java/com/example/archdemo/mvi/`](https://github.com/shuhui-sh/ArchEvolutionDemo/tree/main/app/src/main/java/com/example/archdemo/mvi)（三件套 + `MviUserViewModel` + Compose 版 `MviUserScreen` + XML 版 `MviXmlActivity`）

#### 第一步：定义 MVI 契约三件套（`State`、`Intent`、`Effect`）

```kotlin
// 1. Model (State)：页面 UI 状态的唯一可信源，所有字段均为不可变 val
data class UserUiState(
    val isLoading: Boolean = false,
    val currentUser: User? = null,
    val isError: Boolean = false,
    val loadedAt: String? = null
) {
    // 派生状态：界面文案直接由当前状态算出来，绝不会和 isLoading / isError 打架
    val displayText: String
        get() = when {
            isLoading -> "正在拼命加载中..."
            isError -> "加载失败，请重试"
            currentUser != null -> "姓名：${currentUser.name} | 等级：Lv.${currentUser.level}（加载于 ${loadedAt ?: "-"}）"
            else -> "请点击按钮加载"
        }

    // 日志面板用的一行摘要
    fun compact(): String =
        "UserUiState(loading=$isLoading, user=${currentUser?.name ?: "-"}, " +
            "lv=${currentUser?.level ?: "-"}, error=$isError)"
}

// 2. Intent：穷举用户在页面上的所有交互意图
sealed interface UserUiIntent {
    data class LoadUser(val userId: String) : UserUiIntent
    data object ClickLike : UserUiIntent
}

// 3. Effect：一次性副作用（弹 Toast、导航跳转等，消费即焚）
sealed interface UserUiEffect {
    data class ShowToast(val message: String) : UserUiEffect
}
```

#### 第二步：编写 `MviUserViewModel`（纯粹的状态机）

```kotlin
class MviUserViewModel(
    private val repository: UserRepository = UserRepository()
) : ViewModel() {

    // 【唯一状态输出】：整个页面只有这一个 StateFlow
    private val _uiState = MutableStateFlow(UserUiState())
    val uiState: StateFlow<UserUiState> = _uiState.asStateFlow()

    // 【唯一副作用管道】：Channel 里的事件被取走一次就没了，转屏绝不会重放
    private val _uiEffect = Channel<UserUiEffect>(Channel.BUFFERED)
    val uiEffect: Flow<UserUiEffect> = _uiEffect.receiveAsFlow()

    // 【日志面板】只用于演示，不是业务状态
    private val _flowLog = MutableStateFlow<List<String>>(emptyList())
    val flowLog: StateFlow<List<String>> = _flowLog.asStateFlow()

    init {
        // 直接观察自己的状态流：每个新状态出现时记一笔。
        // 这在散装 LiveData 的 MVVM 里做不到 —— 因为没有“唯一状态时刻”可言。
        viewModelScope.launch {
            uiState.collect { trace("[State] ${it.compact()}") }
        }
    }

    // 【唯一意图输入】：所有用户交互统一由此入口分发，极易记录日志与回放调试
    fun dispatch(intent: UserUiIntent) {
        trace("[Intent] $intent")
        when (intent) {
            is UserUiIntent.LoadUser -> loadUser(intent.userId)
            UserUiIntent.ClickLike -> clickLike()
        }
    }

    private fun loadUser(userId: String) {
        viewModelScope.launch {
            // 状态演进①：进入加载态，同时原子性地清掉上次的错误
            _uiState.update { it.copy(isLoading = true, isError = false) }

            val result = repository.fetchUserSuspend(userId)

            // 状态演进②：根据结果生成全新的不可变状态
            result.onSuccess { user ->
                _uiState.update {
                    it.copy(isLoading = false, currentUser = user, isError = false, loadedAt = stamp())
                }
            }.onFailure { error ->
                _uiState.update {
                    it.copy(isLoading = false, isError = true, currentUser = null)
                }
                val message = error.message ?: "请求失败"
                _uiEffect.send(UserUiEffect.ShowToast(message))
                trace("[Effect] ShowToast(\"$message\")")
            }
        }
    }

    private fun clickLike() {
        // 使用 getAndUpdate 将“读旧值”与“写新值”收在同一原子 CAS 区间，
        // 同时保持 lambda 纯粹（不在里面发副作用/打日志），避免 CAS 重试导致副作用重复触发。
        val previous = _uiState.getAndUpdate { old ->
            old.currentUser
                ?.let { user -> old.copy(currentUser = user.copy(level = user.level + 1)) }
                ?: old
        }
        if (previous.currentUser == null) {
            viewModelScope.launch {
                _uiEffect.send(UserUiEffect.ShowToast("请先加载用户数据"))
                trace("[Effect] ShowToast(\"请先加载用户数据\")")
            }
        }
    }

    private fun trace(line: String) {
        _flowLog.update { it + line }
    }
}
```

#### 第三步（视角 A）：在 Jetpack Compose 中实现 View 层（天作之合）

在 Jetpack Compose 中，MVI 的 `UI = f(State)` 哲学得到了最完美的体现（由宿主 `MviComposeActivity` 显式传入 `viewModel`，以便和下面的 XML 版共用同一个 `MviUserViewModel` 状态机）：

```kotlin
@Composable
fun MviUserScreen(viewModel: MviUserViewModel) {
    // 1. 订阅唯一状态流（生命周期感知：页面不可见时自动停止收集）
    val state by viewModel.uiState.collectAsStateWithLifecycle()
    val log by viewModel.flowLog.collectAsStateWithLifecycle()
    val context = LocalContext.current
    val lifecycleOwner = LocalLifecycleOwner.current

    // 2. 收集一次性副作用：配合 repeatOnLifecycle(STARTED) 保证退后台时在 Channel 排队、回到前台才消费，
    //    配合 Dispatchers.Main.immediate 避免配置变更瞬间丢失已取出的事件，转屏绝不重放
    LaunchedEffect(viewModel, lifecycleOwner) {
        lifecycleOwner.lifecycle.repeatOnLifecycle(Lifecycle.State.STARTED) {
            withContext(Dispatchers.Main.immediate) {
                viewModel.uiEffect.collect { effect ->
                    when (effect) {
                        is UserUiEffect.ShowToast ->
                            Toast.makeText(context, effect.message, Toast.LENGTH_SHORT).show()
                    }
                }
            }
        }
    }

    // 3. 纯声明式渲染：State 是什么，界面就画成什么样
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp)
    ) {
        Text(
            text = "④ MVI（Compose）—— 单一 UiState + 单向数据流",
            style = MaterialTheme.typography.titleMedium
        )
        Spacer(Modifier.height(6.dp))
        Text(
            text = "① 点加载 → ② 旋转屏幕 → ③ 看时间戳还在不在",
            fontSize = 12.sp,
            color = Color.Gray
        )

        Spacer(Modifier.height(16.dp))

        if (state.isLoading) {
            LinearProgressIndicator(modifier = Modifier.fillMaxWidth())
            Spacer(Modifier.height(8.dp))
        }

        Text(
            text = state.displayText,
            // 用 Color.Unspecified 跟随主题；写 Color.Black 会在深色模式下变成黑字黑底
            color = if (state.isError) Color.Red else Color.Unspecified
        )

        Spacer(Modifier.height(12.dp))

        Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
            Button(
                enabled = !state.isLoading,
                // 4. 只发意图，绝不直接调用 loadUser 之类的业务方法
                onClick = { viewModel.dispatch(UserUiIntent.LoadUser(UserRepository.SUCCESS_ID)) }
            ) {
                Text("加载用户")
            }
            Button(
                enabled = !state.isLoading,
                onClick = { viewModel.dispatch(UserUiIntent.LoadUser(UserRepository.FAIL_ID)) }
            ) {
                Text("失败用例")
            }
        }

        Spacer(Modifier.height(8.dp))

        Button(
            modifier = Modifier.fillMaxWidth(),
            enabled = !state.isLoading,
            onClick = { viewModel.dispatch(UserUiIntent.ClickLike) }
        ) {
            Text("点赞 +1 级")
        }

        Spacer(Modifier.height(16.dp))

        Text("状态流日志", fontWeight = FontWeight.Bold, fontSize = 13.sp)
        Spacer(Modifier.height(4.dp))
        FlowLogPanel(lines = log)
    }
}
```

#### 运行效果演示（单向数据流轨迹 + 转屏状态保留 + 一次性副作用不重放）

观察下方 MVI(Compose) 完整交互录屏，与前面的 MVVM 形成鲜明对照：

1.  点击 **「加载用户」→「点赞 +1 级」**，底部日志打印出一条连贯的 `[Intent] → [State]` 状态机轨迹，旋转屏幕后 **`Lv.100` 与时间戳原封不动保留**；
2.  点击 **「失败用例」**，界面切为红色错误态并弹出一次 Toast；等 Toast 消失后再次旋转屏幕——**错误态保留，但 Toast 绝不再重放**（`Channel` 消费即焚）：

![MVI Compose 单向数据流、转屏保留与副作用不重放演示](/images/Android-架构演进全解-从-MVC-MVP-MVVM-到-MVI-的原理-代码实战与得失权衡/08.png)

#### 第三步（视角 B）：在传统 XML `Activity` 中落地 MVI 与局部刷新优化

很多开发者误以为“不用 Compose 就不能用 MVI”。事实上，传统 XML View 体系同样可以复用**同一个 `MviUserViewModel`**，关键在于**使用 `map` + `distinctUntilChanged` 进行状态切片**，避免每次修改一个小字段都导致全页面所有控件无差别重绘：

```kotlin
class MviXmlActivity : AppCompatActivity() {

    private val viewModel: MviUserViewModel by viewModels()
    private lateinit var binding: ActivityUserBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityUserBinding.inflate(layoutInflater)
        setContentView(binding.root)

        binding.tvScreenTitle.text = "⑤ MVI（XML）—— 同一状态机 + 状态切片"
        binding.tvHint.text = "不用 Compose 也能 MVI：关键在 map + distinctUntilChanged 局部刷新"
        binding.debugPanel.visibility = View.GONE
        binding.tvError.visibility = View.GONE

        // 1. 输入：只发意图
        binding.btnLoad.setOnClickListener {
            viewModel.dispatch(UserUiIntent.LoadUser(UserRepository.SUCCESS_ID))
        }
        binding.btnLoadFail.setOnClickListener {
            viewModel.dispatch(UserUiIntent.LoadUser(UserRepository.FAIL_ID))
        }
        binding.btnLike.setOnClickListener {
            viewModel.dispatch(UserUiIntent.ClickLike)
        }

        // 2. 输出：状态切片（使用 repeatOnLifecycle 保证生命周期安全）
        lifecycleScope.launch {
            repeatOnLifecycle(Lifecycle.State.STARTED) {
                // 切片 1：只关心 isLoading
                launch {
                    viewModel.uiState
                        .map { it.isLoading }
                        .distinctUntilChanged()
                        .collect { loading ->
                            binding.progressBar.isVisible = loading
                            binding.btnLoad.isEnabled = !loading
                            binding.btnLoadFail.isEnabled = !loading
                            binding.btnLike.isEnabled = !loading
                        }
                }

                // 切片 2：只关心展示文案
                launch {
                    viewModel.uiState
                        .map { it.displayText }
                        .distinctUntilChanged()
                        .collect { text ->
                            binding.tvUserInfo.text = text
                        }
                }

                // 切片 3：只关心错误态
                launch {
                    viewModel.uiState
                        .map { it.isError }
                        .distinctUntilChanged()
                        .collect { error ->
                            binding.tvError.isVisible = error
                        }
                }

                // 一次性副作用：Channel 保证只消费一次，Main.immediate 避免配置变更瞬间丢事件
                launch {
                    withContext(Dispatchers.Main.immediate) {
                        viewModel.uiEffect.collect { effect ->
                            when (effect) {
                                is UserUiEffect.ShowToast ->
                                    Toast.makeText(this@MviXmlActivity, effect.message, Toast.LENGTH_SHORT).show()
                            }
                        }
                    }
                }

                // 日志面板
                launch {
                    viewModel.flowLog.collect { lines ->
                        binding.tvFlowLog.text = lines.joinToString("\n")
                    }
                }
            }
        }
    }
}
```

#### 运行效果截图（XML 视角共用同一状态机）

可以看到，XML 布局由完全相同的 `MviUserViewModel` 驱动，点击加载和点赞后产出的 `[Intent] → [State]` 轨迹与 Compose 版一模一样：

![MVI XML 状态切片运行截图](/images/Android-架构演进全解-从-MVC-MVP-MVVM-到-MVI-的原理-代码实战与得失权衡/09.png)

### 6.3 MVI 的得与失：局部刷新痛点与模板代码代价

*   **优点**：
    *   **状态高度一致，大幅压缩“幽灵状态”空间**：所有 UI 状态收拢在唯一的不可变 `UserUiState` 中，每次演进通过单次 `copy()` 原子产出，且派生状态（如 `displayText`）直接由当前快照计算得出，极大降低了多流遗漏重置的风险。（进阶提示：像本例这样用平铺布尔字段的 `data class`，类型系统层面仍允许构造 `isLoading = true` 且 `isError = true` 的非法组合；如果页面各状态严格互斥，可以改用 `sealed interface UiState` 在编译期彻底杜绝非法状态组合，在字段多、需增量复用时则用 `data class` 更顺手。）
    *   **极致的调试体验与可回溯性**：由于只有唯一的 `dispatch(intent)` 入口和唯一的 `uiState` 输出，只需在 `dispatch` 处记录收到的意图，并在统一的状态更新（或 `uiState` 收集）处记录每次状态变迁，即使面对异步协程任务，也能拼出完整的 `Intent → OldState → NewState` 流转轨迹——任何复杂的偶现 UI Bug，看一眼日志就能当场定位原因。
    *   **并发安全**：不可变对象（Immutable `data class`）配合 `MutableStateFlow.update` / `getAndUpdate`（内部是 CAS 重试循环），即使多个协程并发更新状态也不会丢更新。
        但有个重要前提：**CAS 失败时 `update` / `getAndUpdate` 会重新执行整个 lambda**，所以 lambda 必须是纯函数——绝不能在 lambda 里发事件、打日志或修改外部变量，否则并发下可能执行多次。本节把 `_uiEffect.send(...)` 全部放在 `update` / `getAndUpdate` 之外，正是这个原因。
*   **缺点与代价**：
    1.  **模板代码（Boilerplate）偏重**：哪怕是一个极简的“关于我们”页面，严格按照教条 MVI 也要新建 `State`、`Intent`、`Effect` 三个类/接口，通过 `dispatch` 转发，仪式感较重。
    2.  **大对象的频繁拷贝与 XML 局部刷新成本**：每次微小状态变化（如输入框每输入一个字符）都会 `copy()` 一个新的 `UiState` 实例。在 Compose 中有智能重组（Smart Recomposition）兜底；但在传统 XML View 体系下，若整体订阅 `uiState` 并逐字段无脑赋值，会产生大量多余的控件写入与潜在的重复布局测量（例如 `TextView.setText` 即使传入相同文本也会走完 `checkForRelayout()`，在 `wrap_content` 下仍会触发多余的 `requestLayout`/`invalidate`；而 `RecyclerView` 更需配合 `DiffUtil`，才能避免无谓的绑定与动画）。

***

## 七、四大架构演进脉络与全景对比

### 7.1 演进时间线与核心驱动力

```mermaid
flowchart TB
    MVC[1. MVC 早期 Android 时代 <br/>Activity 兼任 View 与 Controller<br/>痛点 - 千行上帝类, 生命周期泄漏, 无法单元测试]
    MVP[2. MVP 接口解耦时代 <br/>引入 Presenter 与 Contract 契约接口, 解放 Activity<br/>痛点 - 接口爆炸, 手动管生命周期, 命令式调用易漏状态]
    MVVM[3. MVVM Jetpack 响应式时代 <br/>引入 ViewModel + LiveData/Flow, 观察者模式数据驱动 UI<br/>痛点 - 十几个散装 LiveData 导致状态分裂, 粘性事件重放]
    MVI[4. MVI Compose 声明式时代 <br/>单向数据流  UDF  + 唯一不可变 UiState + Channel 副作用分离<br/>代价 - 仪式感与样板代码增加, XML 下需手动做状态切片 Diff]

    MVC -->|职责解耦| MVP -->|响应式数据驱动| MVVM -->|单向数据流与状态收敛| MVI
```

### 7.2 四大架构全方位横向对比表

| 评估维度                      | MVC                             | MVP                     | MVVM                           | MVI                                                 |
| :------------------------ | :------------------------------ | :---------------------- | :----------------------------- | :-------------------------------------------------- |
| **核心设计思想**                | 控制器直接调度                         | 面向接口 + 命令式驱动            | 观察者模式 + 响应式数据驱动                | 函数式状态机 + 单向数据流 (UDF)                                |
| **中间层是谁？**                | 无独立中间层（`Activity` 兼任）           | `Presenter`             | `ViewModel`                    | `ViewModel` (充当 State Machine)                      |
| **中间层是否持有 View？**         | 耦合在同一类中                         | 持有 `Contract.View` 接口引用 | **不持有**任何 View 引用              | **不持有**任何 View 引用                                   |
| **View 与中间层的通信方式**        | 内部直接调用                          | 双向接口调用（多对多）             | View 调多个方法，订阅多个流（多对多）          | **单一 `dispatch(Intent)` 入，单一 `StateFlow` 出（一对一环路）** |
| **UI 状态存储位置**             | 散落在 Activity 变量与控件属性中           | 散落在 Presenter 变量与控件中    | 分散在多个独立的 `LiveData` / `Flow` 中 | **收敛在唯一不可变的 `data class UiState` 中**                |
| **状态一致性保障**               | 极差                              | 较差（全靠程序员不漏调接口）          | 中等（多流并发更新易出冲突状态）               | **极高（Single Source of Truth + 原子 `copy`）**          |
| **一次性事件（Toast/跳转）**       | 直接调用                            | 直接调 View 接口             | 易踩 `LiveData` 粘性重放坑            | **通过 `Channel` (`UiEffect`) 分离，消费一次不重放**            |
| **屏幕旋转数据保留**              | 默认丢失（需手写 `onSaveInstanceState`） | 默认丢失                    | **自动保留（Jetpack `ViewModel`）**  | **自动保留（`ViewModel` + `StateFlow`）**                 |
| **单元测试难度**                | 极难（强依赖 Android SDK）             | 容易（Mock `View` 接口验证调用）  | 容易（验证各数据流的值）                   | **最纯粹（输入 `Intent` 序列 → 断言 `State` 序列）**             |
| **与 Jetpack Compose 契合度** | 无法配合                            | 格格不入（Compose 无法被命令式调用）  | 良好                             | **天作之合（与官方推荐的单向数据流一致）**                             |
| **样板代码量**                 | 最少                              | 最多（庞大繁琐的 `Contract` 接口） | 适中                             | 中偏多（需定义 `State` / `Intent` / `Effect`）              |

> *注：上表“屏幕旋转数据保留”指配置变更（Configuration Changes）场景；若 App 在后台因内存不足被系统杀死进程（Process Death），`ViewModel` 同样会销毁，需配合 `SavedStateHandle` 或本地持久化恢复数据。*

### 7.3 同一个点击事件在四种架构下的数据流向对比

为了让你建立最直观的肌肉记忆，我们对比一下**用户点击点赞按钮、等级 +1 并刷新文本**这同一件事，在四种模式下代码是怎么跑的：

*   **MVC**：
    `Button.onClick` → 在 `Activity` 里直接改 `user.level + 1` → 在 `Activity` 里直接调 `tvUserInfo.setText(...)`。
*   **MVP**：
    `Button.onClick` → 调 `presenter.onLikeClicked()` → Presenter 算出新等级 → Presenter 主动调用 `view.renderUserInfo(text)` 接口 → `Activity` 在接口实现里调 `tvUserInfo.setText(...)`。
*   **MVVM**：
    `Button.onClick` → 调 `viewModel.onLikeClicked()` → ViewModel 更新 `_userInfoText.value = text` → `Activity` 的 `observe` 回调自动触发 → 更新 `tvUserInfo`（或由 DataBinding 自动刷新）。
*   **MVI**：
    `Button.onClick` → 发送意图 `viewModel.dispatch(ClickLike)` → ViewModel 执行状态演进 `_uiState.getAndUpdate { ... }` → Compose / Activity 收到新的 `UiState` 快照 → 声明式重绘界面 `UI = f(State)`。

***

## 八、工程实战选型建议：教条与务实的平衡

> 第 2 条「务实派」的可运行实现：[`ArchEvolutionDemo/app/src/main/java/com/example/archdemo/pragmatic/`](https://github.com/shuhui-sh/ArchEvolutionDemo/tree/main/app/src/main/java/com/example/archdemo/pragmatic)

看完了四种架构的演进，我们在实际项目中到底该如何选型？是不是所有项目都必须无脑上最严格的 MVI？

结合 Google 官方最新的 **Android 应用架构指南（以及官方标杆开源项目 Now in Android）** 与社区工程实践，给出以下三条落地建议：

### 1. 存量老项目（XML 布局 + MVP / 早期 MVVM）

*   **原则：演进式重构，切忌推翻重写**。
*   如果老项目是成熟的 MVP，且业务稳定，不需要为了赶时髦强行改成 MVI；
*   如果正在维护散装 `LiveData` 的 MVVM 页面，遇到复杂状态 Bug 时，第一步最值得做的是**将十几个散装的 `LiveData` 合并收敛为一个 `StateFlow<UiState>`**。仅仅这一步改动，就能消灭 80% 的 UI 状态不一致 Bug。

### 2. 现代常规业务开发：推荐“务实派 MVVM + MVI（即 State-Holder UDF 模式）”

在真实团队协作中，完全教条的 MVI 最常被吐槽的一点是：**“我就写个简单的表单点击，为什么非逼我定义一个 `sealed interface UiIntent` 再去 `when(intent)` 分发？直接调 `viewModel.submitForm()` 方法不香吗？”**

目前 Google 官方在 *Now in Android* 中推崇的正是这种「**输出收敛、输入直调**」的务实 UDF 路线，团队在落地时通常按以下方式组织：

*   **在状态输出端（坚定采用 MVI 思想）**：
    废弃散装 `LiveData`，整个 `ViewModel` 严格只暴露唯一的 `val uiState: StateFlow<UiState>`。至于 Toast、导航等一次性事件，存在两种主流选择：
    *   **官方推荐做法**：把一次性事件也归入 `UiState`（如维护事件列表，UI 展示完毕后回调 `viewModel.onToastShown(id)` 将其移除），彻底避免事件丢失风险；
    *   **社区常见折中**：如果团队觉得“连弹个 Toast 都要塞进 State 再写消费回调”过于繁琐，可以搭配独立的 `Channel<UiEffect>` 处理一次性副作用（配套工程中的务实派即采用这种工程折中）。
*   **在事件输入端（保留 MVVM 的便捷性）**：
    不强制要求为所有简单页面编写 `sealed interface UiIntent` 和 `dispatch()`，允许 View 层直接调用 `viewModel.loadUser()`、`viewModel.onLikeClicked()` 等语义化方法；只有当页面交互极其复杂、需要对用户行为做统一拦截、日志埋点或事件节流（debounce）时，才引入显式的 `Intent` 密封类。

这种「**输出严格收敛为单一 `UiState`，输入按需选择方法调用或 `Intent` 分发**」的模式，兼具了 MVI 的状态安全性与 MVVM 的开发效率，是目前绝大多数 Android 团队的最佳甜点区。配套工程中的 `PragmaticViewModel` 即是该路线的完整样本：

```kotlin
class PragmaticViewModel(
    private val repository: UserRepository = UserRepository()
) : ViewModel() {

    private val _uiState = MutableStateFlow(UserUiState())
    val uiState: StateFlow<UserUiState> = _uiState.asStateFlow()

    private val _uiEffect = Channel<UserUiEffect>(Channel.BUFFERED)
    val uiEffect: Flow<UserUiEffect> = _uiEffect.receiveAsFlow()

    private val _flowLog = MutableStateFlow<List<String>>(emptyList())
    val flowLog: StateFlow<List<String>> = _flowLog.asStateFlow()

    init {
        viewModelScope.launch {
            uiState.collect { trace("[State] ${it.compact()}") }
        }
    }

    // ← 注意：这里没有 dispatch，没有 Intent 密封类，直接暴露语义化方法
    fun loadUser(userId: String) {
        trace("[Call] loadUser($userId)")
        viewModelScope.launch {
            _uiState.update { it.copy(isLoading = true, isError = false) }
            repository.fetchUserSuspend(userId)
                .onSuccess { user ->
                    _uiState.update {
                        it.copy(isLoading = false, currentUser = user, isError = false, loadedAt = stamp())
                    }
                }
                .onFailure { error ->
                    _uiState.update {
                        it.copy(isLoading = false, isError = true, currentUser = null)
                    }
                    val message = error.message ?: "请求失败"
                    _uiEffect.send(UserUiEffect.ShowToast(message))
                    trace("[Effect] ShowToast(\"$message\")")
                }
        }
    }

    fun onLikeClicked() {
        trace("[Call] onLikeClicked()")
        val previous = _uiState.getAndUpdate { old ->
            old.currentUser
                ?.let { user -> old.copy(currentUser = user.copy(level = user.level + 1)) }
                ?: old
        }
        if (previous.currentUser == null) {
            viewModelScope.launch {
                _uiEffect.send(UserUiEffect.ShowToast("请先加载用户数据"))
                trace("[Effect] ShowToast(\"请先加载用户数据\")")
            }
        }
    }

    private fun trace(line: String) {
        _flowLog.update { it + line }
    }
}
```

从下方运行截图可以看到，底部日志里的输入变成了直接的 `[Call] loadUser(1001)` 与 `[Call] onLikeClicked()`，而输出依然保持严格的单一 `[State] UserUiState(...)` 流转轨迹：

![务实派 StateFlow 收敛与语义方法直调运行截图](/images/Android-架构演进全解-从-MVC-MVP-MVVM-到-MVI-的原理-代码实战与得失权衡/10.png)

### 3. 全新 Jetpack Compose 项目 & 重度交互页面

*   对于全面采用 **Jetpack Compose** 的新项目，或是状态机高度复杂的重度页面（例如：**即时通讯聊天会话页、云游戏/音视频播放控制台、多步骤复杂购物车结算页**），强烈建议采用**完整的 MVI 架构**。
*   在这些高并发、多数据源交织的场景下，严格的 `UiIntent -> Reducer -> Immutable UiState` 闭环不仅能让 Compose 的重组性能发挥到极致，更能在需求频繁迭代、多人并行开发时，为你守住代码质量的底线。
