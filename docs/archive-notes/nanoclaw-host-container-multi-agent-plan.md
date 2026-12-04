# 在 NanoClaw 中实现基于 Host-Container 交互的多 Agent 编排策划案

## 1. 项目定位

### 1.1 背景

NanoClaw 当前的核心抽象是：

- Host 负责消息接入、状态持久化、调度、权限控制、容器生命周期管理
- Container 负责运行 Claude Agent SDK，执行推理与工具调用
- 一个 `group` 默认对应一个活跃容器、一个会话状态、一个 IPC 命名空间

这一设计非常适合单 Agent 场景，但不适合以 Host 为核心的多 Agent 协作研究。原因在于现有系统仍然是“按 group 串行处理一个 agent”，而不是“由 Host 编排多个 agent 实例协同完成一个请求”。

### 1.2 研究目标

本项目不研究“容器内部的 Agent Teams”，而研究：

**如何在不破坏 NanoClaw Host-Container 安全边界的前提下，由 Host 显式编排多个 Container Agent 实例，实现投票型、分工型、讨论型多 Agent 协作。**

换句话说，本项目的重点不是让 Container 自己组织团队，而是把 Host 升级为：

- 多 Agent 调度器
- 多 Agent 消息路由器
- 多 Agent 结果汇聚器
- 多 Agent 状态机

### 1.3 非目标

本项目暂不追求：

- 直接复用 Claude SDK 内部的 Agent Teams 作为主方案
- 让多个 container 直接共享一个 IPC 文件夹后自行互相消费消息
- 一步到位实现任意图结构的完全通用编排系统
- 改造 NanoClaw 成通用工作流引擎

---

## 2. 核心判断

### 2.1 现有架构的关键约束

当前 NanoClaw 中，多项资源是按 `group.folder` 绑定的：

- Session 持久化按 `group_folder -> session_id`
- `.claude/` 目录按 group 挂载
- IPC 路径按 group 挂载
- GroupQueue 默认按 group 串行，只允许一个活跃处理实例

因此，如果直接在“同一个 group”下启动多个 container，会出现以下问题：

- 多个容器共享同一个 session 状态，导致对话分支互相污染
- 多个容器共享同一个 IPC `input/`，导致消息消费竞争
- Host 无法区分哪个输出来自哪个 agent 实例
- 现有状态结构无法表示一个 group 下多个 agent 的生命周期

### 2.2 本策划案的总体思路

为保证研究重点落在 Host-Container 交互上，本项目提出：

**把系统抽象从 `group` 升级为 `group + agent_instance`。**

具体来说：

- group 仍表示外部聊天上下文
- agent_instance 表示由 Host 拉起的某个具体执行体
- Host 不再只管理“这个 group 有没有活跃 container”
- Host 改为管理“这个 group 当前有哪些 agent 实例、它们处于什么阶段、彼此如何通信、谁负责汇聚”

这使得 Host 成为真正的编排中心，而 Container 保持为被调度的隔离 worker。

---

## 3. 总体架构方案

### 3.1 新的角色划分

在一次多 Agent 请求中，引入以下角色：

- `Coordinator`：Host 内部状态机与调度逻辑，不是 LLM agent
- `Planner Agent`：可选，负责先输出任务分工方案
- `Worker Agents`：并行执行子任务
- `Aggregator Agent`：负责收敛多个 worker 输出，形成最终答复

其中最关键的一点是：

**Coordinator 必须位于 Host，而不是某个 Container 中。**

因为只有 Host 同时掌握：

- 所有 agent instance 的生命周期
- 所有输入输出路径
- 权限边界
- 可审计通信记录
- 任务完成状态

### 3.2 新抽象

新增抽象：

- `AgentProfile`
  - 定义角色、模型、system prompt 模板、能力限制
- `AgentInstance`
  - 某次编排运行中的具体 container 实例
- `Run`
  - 一次用户请求对应的一轮多 Agent 协作过程
- `MessageEnvelope`
  - Host 路由消息时使用的统一消息格式

### 3.3 抽象关系

- 一个 `group` 下可发起多次 `run`
- 一个 `run` 下可包含多个 `agent_instance`
- 一个 `agent_instance` 绑定一个独立 session 与独立 IPC 命名空间
- Host 负责将 `agent_instance` 输出路由给其它实例或最终用户

---

## 4. 数据模型设计

### 4.1 新增数据表建议

建议在 SQLite 中新增以下表：

#### `agent_profiles`

- `id`
- `name`
- `role`
- `model`
- `system_prompt`
- `tools_policy`
- `created_at`

用途：

- 存储 Planner、Worker、Aggregator 等角色模板

#### `agent_runs`

- `id`
- `group_folder`
- `chat_jid`
- `trigger_message_id`
- `mode`
- `status`
- `created_at`
- `completed_at`

用途：

- 表示一次多 Agent 编排运行

#### `agent_instances`

- `id`
- `run_id`
- `profile_id`
- `group_folder`
- `agent_name`
- `status`
- `session_id`
- `ipc_namespace`
- `started_at`
- `completed_at`
- `parent_instance_id`

用途：

- 表示每个具体 agent container

#### `agent_messages`

- `id`
- `run_id`
- `from_instance_id`
- `to_instance_id`
- `message_type`
- `payload`
- `created_at`
- `delivered_at`

用途：

- 记录实例间路由消息
- 支持审计、复现和调试

#### `agent_outputs`

- `id`
- `instance_id`
- `output_type`
- `content`
- `created_at`

用途：

- 记录 worker 产出
- 供 aggregator 汇总

### 4.2 原有表的兼容策略

保留原有：

- `registered_groups`
- `sessions`
- `messages`
- `scheduled_tasks`

但对于多 Agent 模式，应逐步把“会话归属”从 `group_folder` 迁移为：

- 单 Agent 模式：仍可沿用 `group_folder`
- 多 Agent 模式：优先按 `agent_instance_id`

---

## 5. IPC 设计

### 5.1 设计原则

不建议让多个 container 直接共享同一个 IPC 输入目录并自行互相消费。原因是：

- 容易出现抢读和重复消费
- 容易出现顺序不确定
- 容易打破 Host 的审计与控制中心地位
- 不利于体现“Host-Container 交互研究”的主题

因此本方案采用：

**每个 agent instance 拥有自己的 IPC 命名空间，所有跨实例消息都必须经由 Host 路由。**

### 5.2 IPC 目录结构建议

建议从原有 `data/ipc/<group-folder>/...` 升级为：

```text
data/ipc/
  <group-folder>/
    runs/
      <run-id>/
        instances/
          <agent-instance-id>/
            input/
            outbox/
            control/
            current_tasks.json
            available_groups.json
```

说明：

- `input/`
  - Host 投递给该 instance 的消息
- `outbox/`
  - instance 写给 Host 的结构化消息
- `control/`
  - Host 下发控制指令，如 stop、flush、barrier_release

### 5.3 Message Envelope 格式

建议所有跨实例通信统一使用：

```json
{
  "id": "msg-001",
  "runId": "run-123",
  "from": "agent-worker-a",
  "to": "agent-aggregator",
  "type": "partial_result",
  "payload": {
    "summary": "..."
  },
  "timestamp": "2026-03-21T12:00:00.000Z"
}
```

### 5.4 Host 路由模型

路由流程：

1. Worker 将消息写入自己的 `outbox/`
2. Host IPC watcher 读取 `outbox/`
3. Host 验证 `run_id`、发送者身份、目标实例合法性
4. Host 将消息写入目标实例 `input/`
5. Host 在 SQLite 中记录消息流

这样可以完整保留：

- 审计性
- 可调试性
- 安全边界
- 研究主题的一致性

---

## 6. 容器生命周期设计

### 6.1 当前问题

NanoClaw 当前已经支持“query 完成后等待下一条 IPC 消息”，这对单实例续聊很有用。

但在多 Agent 编排中，仅有“继续等待下一条消息”还不够，因为我们还需要：

- 区分来自用户、来自 Host、来自 peer 的不同输入
- 区分普通消息、控制信号、同步屏障
- 支持一个 run 下多个实例并存

### 6.2 新的生命周期状态

建议引入以下状态：

- `pending`
- `booting`
- `running`
- `waiting_input`
- `waiting_barrier`
- `completed`
- `failed`
- `cancelled`

### 6.3 生命周期控制权

状态切换应由 Host 主导：

- Container 负责报告“我已产出结果”或“我在等待下一条输入”
- Host 负责判断是：
  - 继续派发消息
  - 等待其它 worker
  - 触发 aggregator
  - 结束整个 run

### 6.4 Agent Runner 需要的最小改动

在不重写 runner 的前提下，建议只做以下增强：

- 在 `ContainerInput` 中新增：
  - `runId`
  - `agentInstanceId`
  - `agentRole`
  - `agentProfile`
  - `interactionMode`
- 在 runner 中区分：
  - 用户输入
  - Host 路由消息
  - 控制消息
- 允许 runner 向 `outbox/` 写结构化事件，而不只是经 stdout 返回纯文本结果

---

## 7. 三类协作模式的落地方案

### 7.1 模式一：投票型

#### 目标

多个 worker 并行回答同一个问题，由 aggregator 收敛最终结果。

#### 执行流程

1. Host 接收到用户请求
2. Host 创建一个 `run`
3. Host 并行启动 N 个 worker instances
4. 每个 worker 独立执行，同步写回各自结果
5. Host 等待所有 worker 完成
6. Host 启动一个 aggregator instance
7. Host 将 N 个结果拼为结构化输入投喂 aggregator
8. Aggregator 产出最终答案
9. Host 将最终答案发送给用户

#### 优点

- 工程实现相对最直接
- 最容易验证 Host 多实例调度逻辑
- 最适合作为第一阶段 Demo

#### 难点

- 需要 worker 独立 session
- 需要 Host 实现 fan-out 与 join
- 需要结果收敛策略

### 7.2 模式二：分工型

#### 目标

先由一个强模型 Planner 输出分工，再由 Host 按分工调度 workers。

#### 执行流程

1. Host 启动 Planner instance
2. Planner 输出 JSON 计划，例如：
   - agent A：查背景
   - agent B：写反方意见
   - agent C：做代码审阅
3. Host 验证该 JSON 结构
4. Host 根据 plan 生成 worker instances
5. Host 并行执行 workers
6. Host 收集 worker 输出
7. Host 启动 aggregator 汇总

#### 优点

- 能体现“Host 解析 agent 计划并执行”的编排能力
- 研究价值高
- 非常符合“Host 是 control plane”的主题

#### 难点

- Planner 输出必须强约束为结构化格式
- Host 需要实现 plan parser 和校验器
- 需要失败回退策略

### 7.3 模式三：讨论型

#### 目标

多个 worker 之间发生多轮交换，最后由 aggregator 总结。

#### 执行流程

1. Host 启动多个 worker instances
2. Worker A 将阶段性结果写入 `outbox/`
3. Host 读取后按策略路由给 B 或广播给其它 workers
4. 收到 peer 消息的 worker 继续推理并写回
5. 若达到轮次上限或收敛条件，Host 终止 peer 交换
6. Host 启动 aggregator 生成最终回答

#### 优点

- 展示 Host 作为 message broker 的能力
- 研究意义最大
- 最能体现 Host-Container 交互的复杂性

#### 难点

- 状态机复杂
- 需要 barrier、轮次上限、超时控制
- 容易出现消息风暴

---

## 8. Host 侧状态机设计

### 8.1 核心状态机

建议 Coordinator 在 Host 内管理如下流程：

- `received`
- `planning`
- `fanout`
- `worker_running`
- `collecting`
- `debating`
- `aggregating`
- `finalizing`
- `done`
- `error`

### 8.2 关键调度能力

Coordinator 至少需要实现：

- `spawnInstance(profile, input)`
- `routeMessage(from, to, envelope)`
- `waitForInstances(runId, instances[])`
- `startAggregation(runId)`
- `cancelRun(runId)`
- `retryInstance(instanceId)`

### 8.3 Barrier 机制

在讨论型场景下，建议加入 barrier：

- Host 设定一轮讨论的截止条件
- 所有 worker 完成当前轮输出后，Host 才开启下一轮

这样可以避免：

- 某个 worker 超前多轮输出
- 系统进入不可控异步雪崩

---

## 9. 安全与审计设计

### 9.1 为什么不能让容器直接互聊

如果允许 container 直接共享并消费同一个 peer 文件夹，会出现：

- Host 无法保证消息一定被谁消费
- Host 无法精确记录路由过程
- Host 无法做权限和目标验证
- 容器可能绕过主控逻辑直接形成隐式拓扑

这会削弱 NanoClaw 最重要的安全卖点：

- 能力和思考解耦
- 高权限操作由 Host 审计

### 9.2 本方案的安全优势

本方案中：

- 所有 peer 消息都先写给 Host
- Host 决定消息能否被转发
- Host 决定哪些实例可见哪些消息
- 所有消息和输出都能持久化审计

因此它比“共享目录直连”更符合 NanoClaw 的架构精神。

---

## 10. 分阶段实施计划

### Phase 0：调研与重构准备

目标：

- 梳理当前 `group -> session -> ipc -> queue` 绑定关系
- 抽出可复用的 instance 启动接口

产出：

- 现状分析文档
- 新数据结构草案

### Phase 1：投票型 MVP

目标：

- 支持一条请求触发多个 worker 并行执行
- Host 收集结果后调用 aggregator 汇总

所需改动：

- 新增 `run` 和 `agent_instance` 数据模型
- 允许同一 group 下启动多个隔离实例
- 为每个实例分配独立 IPC 和独立 session

验收标准：

- 同一条用户请求可稳定生成 3 个 worker 输出
- 最终由 aggregator 输出单一答案

### Phase 2：分工型 MVP

目标：

- 增加 Planner agent
- 支持 Planner 输出 JSON plan

所需改动：

- Host 新增 plan parser
- 新增 `AgentProfile`
- 支持按 profile 启动不同实例

验收标准：

- Planner 可以把问题拆成 2 到 4 个子任务
- Host 可按 plan 启动对应 workers

### Phase 3：讨论型 MVP

目标：

- 支持 Host 作为 broker 转发 worker 间消息

所需改动：

- 新增 `outbox/`
- 新增消息路由器
- 引入轮次控制与 barrier

验收标准：

- 两个以上 worker 可在限定轮次内互相交换消息
- Host 可完整记录所有路由日志

### Phase 4：评测与论文化整理

目标：

- 比较三类协作模式在该架构下的效果与成本

评测维度：

- 延迟
- 容器数量
- Token 成本
- 实现复杂度
- 审计性
- 安全边界清晰度

---

## 11. 主要风险

### 11.1 状态复杂度膨胀

从单实例升级为多实例后，Host 状态机会明显复杂化。

应对方式：

- 强制将所有编排流程显式建模为 `run`
- 每个 instance 保持严格状态枚举

### 11.2 Session 污染

若实例仍共享原有 `.claude` 与 session，结果会失真。

应对方式：

- 为每个 instance 分配独立 sessionDir
- 数据库 session 由 `group_folder` 扩展为 `instance_id`

### 11.3 消息风暴

讨论型中，多轮广播可能迅速膨胀。

应对方式：

- 限制轮次
- 限制广播范围
- 对 envelope 大小和频率设上限

### 11.4 Host 过载

当 Host 同时管理大量实例时，轮询与路由开销会上升。

应对方式：

- 先以小规模实例数验证
- 后续再考虑更高效的 watcher 策略

---

## 12. 预期成果

本项目预期产出不只是“能跑起来的多 Agent demo”，还包括：

- 一套清晰的 Host-Container 多 Agent 编排模型
- 一个从 `group` 升级到 `group + agent_instance` 的架构重构方案
- 三类协作模式在 NanoClaw 中的落地比较
- 一份可用于学习汇报、技术分享或论文原型的体系化材料

---

## 13. 一句话总结

本策划案的核心不是“让多个 container 同时存在”，而是：

**把 NanoClaw 的 Host 从单 Agent 生命周期管理器，升级为面向多 Agent 的调度器、消息路由器和结果汇聚器，同时保持 Container 作为隔离执行体的安全边界。**
