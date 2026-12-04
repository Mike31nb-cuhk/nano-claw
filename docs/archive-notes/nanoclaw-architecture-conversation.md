# NanoClaw Architecture Conversation

整理时间：2026-03-19

说明：这是一份按发言方整理的 Markdown 对话记录，保留了本轮关于 NanoClaw 架构讨论的主要内容，并明确标注哪些是用户说的，哪些是 Codex 说的。

---

## 用户

带我阅读nanoclaw的架构

## Codex

你提到的 `SPEC.md` 和仓库里的 `docs/SPEC.md` 是一致的，所以我按实际代码给你串了一遍。`nanoclaw` 真正的仓库在 `/Users/mike31nb/nanoclaw`。

NanoClaw 的核心其实很简单：它不是多服务系统，而是“一个宿主 Node.js orchestrator + SQLite 持久化 + 每个 group 一个隔离容器里的 Claude agent + 文件系统 IPC”。最重要的设计是把“接入、状态、调度”留在宿主，把“智能执行”放进容器，所以代码量不大但边界很清楚。

主链路可以概括为：

1. Channel 先自注册，再由 orchestrator 统一实例化。注册机制在 `src/channels/registry.ts` 和 `src/channels/index.ts`，启动入口在 `src/index.ts`。
2. Channel 只负责“把外部世界翻译成统一消息模型”，不会直接驱动 agent。Telegram 的例子很典型，收到消息后先写 chat metadata，再把已注册 group 的消息交给回调。
3. 宿主把所有事实状态放进 SQLite：`messages`、`scheduled_tasks`、`sessions`、`registered_groups`、`router_state`。这里有个关键点：`lastTimestamp` 表示“全局看过哪些消息”，`lastAgentTimestamp` 表示“某个 group 的 agent 处理到哪了”，这让它既能轮询，又能在触发词出现时把之前积累的上下文一起带上。
4. 真正的调度核心是 `src/group-queue.ts`：同一个 group 永远串行执行，但全局有并发上限；如果容器还活着，新消息会直接通过 IPC pipe 进当前会话；任务优先于消息；失败时指数退避重试。
5. 当某个 group 需要执行时，orchestrator 会调 `runContainerAgent()`。容器启动逻辑在 `src/container-runner.ts`，它会挂载 group 目录、group 私有 `.claude/`、group 私有 IPC 目录，还会给 main group 只读挂整个项目根目录。
6. 容器里真正跑 Claude SDK 的不是宿主，而是 `container/agent-runner/src/index.ts`。它会先跑一次 query，然后进入“等 IPC 新消息 -> 再续跑同一 session”的循环，所以 NanoClaw 不是每来一条消息就完全新开上下文，而是尽量复用 group session。
7. 容器不能直接改宿主状态，所以它通过 MCP 工具把请求写成 IPC 文件；宿主 watcher 再验证权限后落库或发消息。容器侧 MCP 在 `container/agent-runner/src/ipc-mcp-stdio.ts`，宿主侧处理在 `src/ipc.ts`。这也是它能支持 `schedule_task / register_group / send_message` 的原因。
8. 定时任务没有单独搞一套执行引擎，而是复用同一条容器执行链路。入口在 `src/task-scheduler.ts`，执行时还是调用 `runContainerAgent()`，只是 prompt 和 session 策略不同。

安全边界也很关键：

- 密钥不进容器，容器只连凭证代理，真实 token 由 `src/credential-proxy.ts` 注入。
- `.env` 不会直接暴露给 agent，配置读取也刻意区分了普通配置和 secret。
- 额外挂载要过 allowlist，而且 allowlist 放在仓库外面，容器改不到。
- group folder 和 IPC path 都做了路径约束，防止路径逃逸。

一句话总结：

“一个宿主 Node.js 进程，把多平台消息统一落到 SQLite，再按 group 调度隔离容器里的 Claude agent 执行，并通过文件 IPC 与容器交换命令和结果。”

---

## 用户

我不太清楚Node.js, SQL的架构。但我有架构研究基础，做过UE5源码开发。但让我们把研究架构分为两步。第一步是NanoClaw本身的架构，第二步是追踪，当我从Whatsapp发了一条消息以后，到底经过了什么路径，最后获得输出。

/btw 快速的side question, main channel是什么？是像whatsapp一样的，还是说nanoclaw存在一个dashboard？

## Codex

先回答你的 `/btw`：

`main channel` 不是 dashboard，也不是 NanoClaw 自己带的 UI。它就是一个“真实存在的聊天会话”，通常是你的私聊/自聊，比如 WhatsApp 的 self-chat，或者 Telegram 里你和 bot 的私聊。代码里它只是一个被标记为 `isMain: true` 的 group，有更高权限而已。NanoClaw 的理念本来就是“没有 dashboard，用聊天本身做控制台”。

然后只做第 1 步，只看 NanoClaw 自身架构，先不追一条 WhatsApp 消息。

先把 Node.js / SQLite 翻成你熟悉的话：

- `Node.js 主进程` = 一个常驻的宿主协调器，像“总控线程 / authority”
- `SQLite` = 不是独立数据库服务，而是一个嵌入式本地 `.db` 文件，像“带查询能力的持久化状态仓库”
- `channels` = 平台适配层，像不同平台的输入设备/网络适配器
- `group queue` = 调度器，控制每个 group 串行、全局并发上限
- `container agent` = 真正执行 AI 推理的隔离 worker world
- `IPC` = 宿主和容器之间的邮箱/命令通道，不是 RPC 总线

一号架构事实：

它的核心不是“多服务”，而是“两层系统”：

1. 宿主层：一个 Node.js orchestrator
2. 执行层：按 group 启动的容器内 Claude agent

宿主层负责：

- 接 channel
- 存状态
- 轮询新消息
- 调度任务
- 启停容器
- 做权限和隔离边界

容器层负责：

- 跑 Claude Agent SDK
- 读 group 工作目录
- 产出回复
- 通过 MCP/IPC 请求宿主代做“发消息、建任务、注册 group”

从模块看它的骨架：

1. Channel 接入层
2. Orchestrator 主控层
3. 持久化层
4. 调度层
5. 容器执行层
6. 容器内 agent 层

运行方式本质上是三个 loop：

- Message loop：轮询 DB 里的新消息
- Scheduler loop：轮询到期任务
- IPC watcher：轮询容器写回来的 IPC 文件

所以它不是事件总线驱动，而是一个“轻量 tick-based server”。

为什么不用更重的架构：

- 没有 Redis
- 没有消息队列中间件
- 没有微服务拆分
- 没有 API 网关
- 没有 dashboard

取而代之的是：

- SQLite 做状态
- 文件系统做 IPC
- 容器做隔离
- Claude agent 做高层行为逻辑

安全边界也很明确：

- 容器里拿不到真实 API key，真实凭证由代理注入
- main group 对项目根目录也只是只读挂载
- 非 main group 默认看不到全项目，只看到自己的 group 目录
- 额外挂载必须过 allowlist
- group folder / IPC path 都做了路径逃逸检查

一句话总结第 1 步：

“一个宿主 Node.js 进程，把多平台消息统一落到 SQLite，再按 group 调度隔离容器里的 Claude agent 执行，并通过文件 IPC 与容器交换命令和结果。”

---

## 用户

Node.js是system evaluator，SQL是一个巨大仓库，存储的数据结构能被快速查询，Channels是配置好的输入来源，group是什么？container agent这个词，container我懂，我用的是apple container，其他人用docker，container agent是指运行在container里的agent吗？IPC是什么，RPC是什么？

没事，不急着研究这些词。所谓的宿主，其实就是引擎里的主循环，然后隔离运行实例就是其它脚本，而主循环创造实例（通过工厂函数/设计模式？），通过类似delegate的机制通知运行实例，管理实例的生命周期？在这个里面，主循环/宿主是怎么实现的，运行实例是怎么实现的？它们具体负责什么？是否是：只有实例再真正干活，调用Claude Agent（它和Calude Code的关系是什么？显然这和OpenClaw的机制不太一样，OpenClaw并不是直接调Agent，还是调LLM的感觉，而直接调用Claude Agent说明NanoClaw把这部分实现“外包”了？）和MCP（IPC是什么，就是请求宿主代做的意思吗），主循环只是管理运行实例的管理者？

我觉得很重要的是group的概念。显然这和Whatsapp中的group chat不一样。Orchestrator就是宿主吗？还是宿主中的一个层？

这六个层是什么关系，是否是线性的，权限从上到下？oh，nanoclaw在运行时不能改名字是不是就是因为，所有东西被打包装进了Orchestrator，而调度层没有权限向上看？我没有太理解持久化层存在的意义，好像就是一层缓存？

---

tick-based我熟啊，所有引擎都是tick-based的。如何理解polling loop这个词？我想三个循环和六个层是重中之重，理解它们就能理解nanoclaw的架构。那么，从whatsapp发来消息以后，经过的所有东西，是否都应该在所谓的容器执行层和容器内agent层里？当然了，我们可以在某一个进度的时候流氓地对一个函数黑盒化，这样可以不用深究它的逻辑。

这些架构，是官方承认的，还是你分析的？我看官方的Architecture里，先把所有东西分成了Host和Container，container里是Agent runner，而Host里是Channels，SQL（我理解这个数据库就是为了做prompt engineering用的），Message Loop（同样，这个loop是干什么的？也是prompt engineering吗？polls这个词是什么意思？拉取吗？），Schedular loop（这个loop性质是否和message loop不一样，还是二者平行？schedular给我一种agent中一个LLM先plan，其它再跑的这种感觉，所谓的plan mode，但是schedular loop并不在Container里，并不属于所谓的“agent runner”模块），IPC watcher file based（同样，这个IPC指的是什么？）

## Codex

先给一个总判断：你现在不是没看懂 NanoClaw，而是碰到了三个维度混在一起。

1. 部署边界：`Host` 和 `Container`
2. 运行机制：`三个 loop`
3. 功能分工：我帮你拆出来的“六层”

这三个维度不是一回事。把它们分开，架构就会清楚很多。

先把名词翻译成你的语言：

- `Orchestrator` 基本就是宿主里的主控层。更准确地说，`Host` 是整个宿主侧 Node.js 进程；`Orchestrator` 是这个进程里负责协调的核心逻辑，主要在 `src/index.ts`。
- `group` 不是“WhatsApp 群聊”这个狭义概念。NanoClaw 里的 `group` 更像“一个注册过的对话上下文实例”。
- 它可能对应一个 WhatsApp 群、一个 Telegram 私聊、一个 self-chat，或者未来别的平台会话。
- 一个 NanoClaw `group` 绑定了一个聊天标识 `jid`、一个本地工作目录 `folder`、一个独立 Claude session、一套权限、一个独立队列、一个可选的容器挂载配置。
- 所以它更像“一个 conversation sandbox”，不是“社交平台上的 group chat”。

关于 `container agent`：

- 你的理解是对的，就是“运行在 container 里的 agent”。
- 宿主侧负责拉起容器。
- 容器里真正跑 agent 的入口是 `container/agent-runner/src/index.ts`。

关于 `IPC`、`RPC`、`MCP`：

- `IPC` = Inter-Process Communication，进程间通信。
- `RPC` = Remote Procedure Call，远程过程调用。
- 在 NanoClaw 里，`IPC` 是宿主进程和容器进程之间交换信息。
- 它这里主要用“文件夹投递 JSON 文件 + stdout 标记”来做。
- 所以“IPC 是不是请求宿主代做的意思”，在这个项目里基本可以这么理解，但更准确地说：IPC 是通信机制；“请求宿主代做”只是它承载的一类消息。
- `MCP` 是 agent 看到的工具协议；在 NanoClaw 里，agent 调 MCP 工具后，底层其实还是写 IPC 文件回宿主。

Node.js、SQLite、Channels 的再定义：

- `Node.js` 这里不是 “system evaluator”，更像“宿主侧控制器/主循环容器”
- `SQLite` 不是“巨大仓库”，更像“内嵌式持久化状态库”
- `Channels` 是输入输出适配层，不只是输入来源

最关键的一刀：Host/Container 是官方架构，六层是基于源码的归纳。

官方文档明确承认的是：

- `Host / Container` 二分法
- Host 里有 `Channels`、`SQLite`、`Message Loop`、`Scheduler Loop`、`IPC Watcher`
- Container 里有 `Agent Runner`

“六层”是基于这些官方块，再按源码职责细分出来的代码级解释，不是官方原图原文。

六层和三个 loop 不是同一轴：

- 六层是“谁负责什么”
- 三个 loop 是“系统一直在反复做什么”

三个 loop 是：

- Message loop：反复查有没有新消息
- Scheduler loop：反复查有没有到期任务
- IPC watcher：反复查容器有没有写回请求

另外还有第四个 loop，官方图没强调，但代码里明确存在：

- Container query loop：容器里的 agent 跑完一轮后，继续等下一条 IPC 消息，再续跑同一个 session

所以：

- 六层 = 模块分工
- 三个 loop = 宿主运行机制
- Host/Container = 部署边界

主循环和运行实例分别是什么：

- 宿主/主控 = control plane
- 容器实例 = execution plane

宿主负责：

- 接受 channel 回调
- 落库
- trigger 检查
- 注册 group
- 任务调度
- 会话 cursor 管理
- 权限校验
- 启停容器
- 处理容器发回来的 IPC 请求

容器实例负责：

- 真正跑 Claude Agent SDK
- 使用工具
- 读取 group 工作目录
- 产出回复
- 发 MCP 请求让宿主代做外部动作

所以“主循环只是管理运行实例的管理者”差不多对，但要补一句：宿主不只是 manager，它还承担大量确定性业务逻辑。AI 推理外包了，但系统控制没有外包。

它们是怎么实现的：

- Channel 的创建很像工厂注册：channel 模块先自注册，orchestrator 启动时遍历 factory 创建实例。
- 宿主和 channel 的关系很像 delegate/callback：channel 收到消息后，调用 `onMessage` / `onChatMetadata` 回调给宿主。
- 容器实例不是工厂对象，而是实际 OS 进程。
- 宿主用 `spawn(container runtime ...)` 拉起一个容器进程。
- 宿主往容器发第一条 prompt 用 stdin。
- 后续消息通过挂载的 IPC 目录写文件。
- 容器输出通过 stdout marker 流回。

所以它不是“主循环直接调实例函数”，而是“宿主进程管理另一个隔离进程的生命周期和通信”。

Claude Agent、Claude Code、OpenClaw 的关系：

- `Claude Code` 是现成的 agent 产品/工具链。
- `Claude Agent SDK` 是以编程方式调用那套 agent runtime 的 SDK。
- NanoClaw 在容器里用的是 `@anthropic-ai/claude-agent-sdk`。
- 容器镜像里也安装了 `@anthropic-ai/claude-code` CLI。

所以 NanoClaw 自己没有实现一整套 agent runtime，而是把这部分外包给 Anthropic；它自己保留的是 control plane。

持久化层不是缓存，而是 source of truth。它至少承担五件事：

- 消息历史，供之后 catch-up 成 prompt
- `registered_groups`，定义系统有哪些会话上下文
- `sessions`，记录每个 group 当前 Claude session id
- `scheduled_tasks`，任务本体
- `router_state`，消息 cursor，保证宕机恢复

所以它不是临时缓存，而是宿主的持久化状态中心。

权限不是按六层从上到下流动的。权限真正主要来自两条轴：

- `Host` vs `Container`
- `Main group` vs `Non-main group`

改名字不是因为层级看不到上层，而是配置加载时机问题。`ASSISTANT_NAME` 和 `TRIGGER_PATTERN` 在启动时从配置生成，所以改名字通常意味着改配置然后重启进程，不是权限问题。

最后，把官方图翻成一句最准确的话：

- `Channels` 把外部平台消息转成统一输入
- `SQLite` 保存系统运行事实
- `Message Loop` 轮询新消息并触发 group 处理
- `Scheduler Loop` 轮询到期任务并触发执行
- `IPC Watcher` 处理容器写回的宿主请求
- `Agent Runner` 在容器里执行 Claude agent

这些 loop 是并行的 host-side 运行机制，不是容器里 agent 的 plan mode。

---

## 用户

将我们的对话保存到一个.md文件里，标注清楚哪些是你说的，哪些是我说的。给我一个去你保存的md文件的link。

