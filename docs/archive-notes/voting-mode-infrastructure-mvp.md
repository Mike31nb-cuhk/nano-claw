# NanoClaw 投票模式 Infrastructure MVP

## 目标

在不重写 NanoClaw 主架构的前提下，先做出第一版可运行的投票型多 Agent 基建：

- 同一条用户请求可并行启动多个 Worker Container
- 每个 Worker 拥有独立 session 与独立 IPC 命名空间
- Host 收集 Worker 结果后，再启动一个 Aggregator Container
- 最终只向用户发送 Aggregator 的收敛结果

这版 MVP 的重点是：

- 证明 Host 可以在一次 group 请求内调度多个隔离实例
- 证明结果 fan-out / join / aggregate 可以稳定跑通
- 为后续分工型、讨论型保留演进空间

不是这版 MVP 的重点：

- 不要求一步到位引入完整的多 Agent SQLite 数据模型
- 不要求本阶段支持 Agent 间消息路由
- 不要求重写 container 内部 lifecycle
- 不要求把 GroupQueue 直接改成“同 group 多活跃实例”

## 阅读文档后的共识

几份策划和学习汇报在第一阶段上高度一致：

- 第一阶段应该先做投票型，而不是先做讨论型
- 关键问题不是 prompt engineering，而是底层隔离
- 必须把 `group` 绑定的 session / IPC / process 语义拆开
- Host 必须继续担任 control plane
- Aggregator 应该是一个单独实例，而不是在 Host 里用字符串拼接直接返回

## 结合现有代码后的关键判断

当前 nanoclaw 的真实约束是：

- `src/group-queue.ts` 仍然把 `groupJid` 视为唯一活跃执行单元
- `src/container-runner.ts` 默认把 session、IPC、agent-runner 源码目录都绑定到 `group.folder`
- `src/index.ts` 用 `sessions[group.folder]` 维护 session
- `container/agent-runner/src/index.ts` 默认只认识 `/workspace/ipc/input`

因此，第一版投票模式最稳的做法不是直接把整个系统重写成完全的 `group + agent_instance` 普适模型，而是：

**保留“每个 group 同时只有一轮外层请求在运行”的语义，但允许这一轮请求在内部并行拉起多个隔离 instance。**

这样有两个好处：

- 不需要先改坏现有消息循环和 GroupQueue
- 可以把第一版复杂度集中在“实例隔离”和“结果收敛”上

## MVP 的最小抽象

建议先补一个运行时抽象，而不是先补一整套数据库表：

### `ExecutionNamespace`

用于描述一个具体 container instance 实际挂载到哪里的运行资源。

建议包含：

- `groupFolder`
- `runId`
- `instanceId`
- `sessionNamespace`
- `ipcNamespace`
- `agentRunnerNamespace`

其中：

- `groupFolder` 仍然表示用户上下文目录，也就是 `/workspace/group`
- `sessionNamespace` 决定 `.claude/` 实际挂载目录
- `ipcNamespace` 决定 `/workspace/ipc` 实际对应哪个宿主目录
- `agentRunnerNamespace` 决定 `/app/src` 使用哪份隔离 runner 源码副本

第一版目录建议：

```text
data/
  sessions/
    <group-folder>/
      runs/
        <run-id>/
          <instance-id>/
            .claude/
            agent-runner-src/
  ipc/
    <group-folder>/
      runs/
        <run-id>/
          <instance-id>/
            input/
            messages/
            tasks/
            current_tasks.json
            available_groups.json
```

注意：

- `group` 工作目录仍可共享，因为它承载的是用户材料和可读上下文
- 真正必须隔离的是 `.claude/`、IPC、runner 源码副本

但还要明确一个边界：

- **共享可写的 `/workspace/group` 只适合以“阅读、分析、回答”为主的投票型任务**
- 如果 worker 需要并行修改文件，这个共享目录会带来写冲突

因此第一版投票模式更适合作为：

- 问答
- 分析
- 评审
- 方案对比

而不是并行代码落盘。真正的“多 worker 并行写文件”建议留到后续再引入：

- 每 instance 独立 worktree
- 或只读主目录 + 独立 scratch 目录

## 第一版 Host 流程

### 1. 外层调度不变

消息仍然先走现有：

- `startMessageLoop()`
- `processGroupMessages()`
- `GroupQueue`

也就是说：

- 对同一个 `chatJid`，外层仍然只有一个活跃请求
- 只是这个请求不再只调用一次 `runAgent()`，而是进入新的 `runVotingMode()`

这里有一个很重要的实现细节：

- `GroupQueue` 仍然只负责“外层这轮请求是否占住了 group”
- `runVotingMode()` 内部拉起的多个 worker 进程**不要**逐个注册进 `queue.registerProcess()`

原因是当前 `GroupQueue` 只能记住一个：

- `process`
- `containerName`
- `groupFolder`

如果把多个 worker 都塞进去，状态会被不断覆盖。

### 2. `runVotingMode()` 的执行流程

建议流程：

1. Host 生成 `runId`
2. Host 构造 N 个 Worker `instanceId`
3. Host 并行启动 N 个 Worker Container
4. 每个 Worker 使用相同原始问题，但拥有独立 `ExecutionNamespace`
5. Host 收集每个 Worker 的首个有效输出
6. Host 主动给对应 Worker 写 `_close`，尽快结束空转等待
7. 当 Worker 全部完成或超时后，Host 只保留成功结果
8. Host 构造 Aggregator prompt
9. Host 启动一个 Aggregator Container
10. Aggregator 输出最终结果，Host 再发给用户

### 3. Barrier 先用最简单版本

第一版不需要复杂 barrier 状态机，直接使用：

- `Promise.allSettled()` 等待 Worker 完成
- 成功结果数量达到最小阈值即可进入 aggregator

建议阈值：

- 默认 `minSuccess = 1`
- 如果 3 个 worker 里有 2 个成功更好
- 如果全失败，则整轮失败

### 4. 并发上限不要完全绕过

虽然外层 `GroupQueue` 只把一次 voting run 看成一个 group 请求，但 run 内部实际会拉起多个 container。

因此第一版最好至少补一个 run 内并发限制，例如：

- `workerCount = min(configuredWorkers, MAX_VOTING_WORKERS)`
- Aggregator 在 worker 结束后再启动，不和 worker 同时抢满资源

否则多个 group 同时进入 voting mode 时，很容易把宿主的真实 container 数量冲爆。

## 第一版不必先做的东西

为了把 MVP 做窄，以下内容建议明确延后：

### 1. 不先改 `src/ipc.ts`

投票型第一版不需要 Host 读取 Worker `outbox/` 再转发，因为：

- Worker 结果可以直接从现有 stdout marker 收集
- 讨论型真正需要 `outbox/`

### 2. 不先改 container runner 的 query loop 语义

投票型第一版不需要 Worker 在多轮消息之间持续讨论，只需要：

- 初始 prompt
- 一个最终答案

因此无需为了第一版就大改：

- `waitForIpcMessage()`
- `pollIpcDuringQuery()`
- peer inbox / outbox

### 3. 不先把 `sessions` 表彻底升级成 instance 维度

投票型第一版里，Worker session 完全可以是 run 内临时 session：

- 不必复用到下一轮用户消息
- 不必先做 `agent_instances` 数据表

真正需要长期 session 归属迁移的是分工型和讨论型。

## 建议的代码切口

### `src/container-runner.ts`

这是第一版最关键的切口。

建议改造方向：

- 给 `runContainerAgent()` 增加 instance 级运行配置
- 把 `buildVolumeMounts()` 从 “只吃 group” 改成 “group + namespace/runtime options”
- 让 `writeTasksSnapshot()` / `writeGroupsSnapshot()` 可以写入 instance IPC
- 支持按 instance 覆盖模型

建议新增类似：

```ts
interface AgentInstanceRuntime {
  instanceId: string;
  runId: string;
  sessionDir: string;
  ipcDir: string;
  agentRunnerSrcDir: string;
  model?: string;
}
```

### `src/index.ts`

建议新增：

- `runVotingMode()`
- `buildVotingWorkerPrompt()`
- `buildAggregatorPrompt()`

并让 `processGroupMessages()` 在命中投票模式时走这条新分支，而不是直接 `runAgent()`。

这里最好在 `processGroupMessages()` 里尽早分支，避免复用当前单 Agent 流程里的这几件事：

- 单容器 idle timer
- `queue.notifyIdle(chatJid)`
- worker 首次输出就直接发给用户

投票模式里：

- Worker 输出应只被 Host 收集
- 最终只有 Aggregator 结果发回用户

### `src/types.ts`

建议最小新增：

- `ContainerConfig.model?: string`

第一版里：

- Worker 用默认模型或显式 worker model
- Aggregator 用更强模型

### `src/group-queue.ts`

第一版尽量少动。

建议保持：

- 外层依然一个 `groupJid` 对应一个活跃请求
- `GroupQueue` 只管“这轮请求有没有在跑”

不要在这里提前引入多实例生命周期管理，否则会把整个系统一次拖进深水区。

## 推荐的失败策略

### Worker 失败

- 单个 Worker 超时或报错，不要立刻整轮失败
- 只要还有成功 Worker，就继续 aggregator

### Aggregator 失败

- 如果 aggregator 失败但存在成功 Worker，回退到：
  - 第一优先：最完整的一份 worker 输出
  - 第二优先：把多份 worker 输出原样拼接发给用户，并标记为未完成收敛

### 清理策略

- Worker 一旦产出首个最终结果，就写 `_close`
- 防止 container 白白等满 idle timeout

## 第一版测试重点

建议优先补三类测试：

1. namespace 隔离测试
   - 不同 worker 的 sessionDir / ipcDir 不相同
2. voting 聚合测试
   - 3 个 worker 输出能正确进入 aggregator prompt
3. 容错测试
   - 一个 worker 失败时，剩余结果仍可完成最终回复

## 建议的落地顺序

1. 先重构 `runContainerAgent()` 的运行命名空间
2. 再给 container 支持按 instance 覆盖模型
3. 然后在 Host 加 `runVotingMode()`
4. 最后补测试和失败回退

## 一句话结论

投票模式第一版 infrastructure 的关键，不是先把 NanoClaw 彻底改造成通用多 Agent 平台，而是：

**先在“单个 group 的一次外层请求”内部，引入多个真正隔离的 instance 运行命名空间，让 Host 稳定完成 fan-out、收集、aggregation。**
