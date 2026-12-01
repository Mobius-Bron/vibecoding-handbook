# 游戏开发模式 / Game development patterns

[简体中文](#简体中文) · [English](#english)

## 简体中文

[返回上一级](../README.md)

查阅游戏运行、玩法组合、性能、输入、AI 和联网模拟中的常用结构。

### 运行与调度

- [游戏循环](game-loop.zh-CN.md) — 游戏需要持续处理输入、推进模拟和显示，即使玩家暂时没有操作。
- [固定时间步](fixed-timestep.zh-CN.md) — 物理或其他模拟需要稳定的步长，而画面刷新随设备变化。
- [更新方法](update-method.zh-CN.md) — 场景内的多个对象需要逐帧或按模拟步执行独立行为。
- [场景栈](scene-stack.zh-CN.md) — 暂停、设置或对话框要临时覆盖当前场景，关闭后恢复下层。

### 玩法组合

- [组件组合](component.zh-CN.md) — 实体的功能来自可组合能力，继承树会因能力组合变大。
- [实体组件系统（ECS）](entity-component-system.zh-CN.md) — 大量实体需要按具有的组件类型分组处理，逻辑可组织成对数据的批处理。
- [类型对象](type-object.zh-CN.md) — 玩法变体主要由配置区分，新增类型不应每次都创建一个子类。
- [服务定位器](service-locator.zh-CN.md) — 引擎或插件边界限制了构造时的依赖传递，而多个调用方需要获取同一种运行服务。

### 性能与资源

- [对象池](object-pool.zh-CN.md) — 短生命周期对象被频繁创建，且实测分配或初始化导致帧时间抖动。
- [脏标记](dirty-flag.zh-CN.md) — 派生结果计算昂贵，源数据可能多次改变后才有人读取。
- [空间划分](spatial-partition.zh-CN.md) — 附近对象查询开销高，逐个遍历全部实体已经成为瓶颈。
- [数据局部性](data-locality.zh-CN.md) — 性能分析显示热点循环常因访问分散的数据等待内存。
- [双缓冲](double-buffer.zh-CN.md) — 读取方应看到完整快照，而写入方正在逐步准备下一份数据。

### 输入与行为

- [事件队列](event-queue.zh-CN.md) — 事件产生和处理的时机不同，处理器需要在安全阶段统一消费。
- [输入动作映射](input-action-mapping.zh-CN.md) — 需要支持多输入设备、按键重绑或不同交互上下文。
- [有限状态机](finite-state-machine.zh-CN.md) — 实体行为有明确的状态和转换，例如站立、跑动和跳跃。
- [行为树](behavior-tree.zh-CN.md) — NPC 决策要组合多项可重复的条件和动作，并支持执行过程跨帧持续。

### 模拟与联网

- [确定性回放](deterministic-replay.zh-CN.md) — 需要从同一局的输入重现故障，或生成体积较小的过程回放。
- [客户端预测与校正](client-side-prediction.zh-CN.md) — 联网游戏需要及时响应本地输入，同时由服务器维护权威状态。
- [版本化存档](versioned-save-state.zh-CN.md) — 游戏需要在多个版本间恢复进度，并且运行时对象结构会改变。

## English

[Back to parent](../README.md#english)

Browse patterns for game runtime, gameplay composition, performance, input, AI, and networked simulation.

### Runtime and scheduling

- [Game Loop](game-loop.en.md) — A game needs to process input, advance simulation, and display frames continuously even when the player does nothing.
- [Fixed Timestep](fixed-timestep.en.md) — Use when physics or other simulation needs a stable step while rendering rates vary.
- [Update Method](update-method.en.md) — Use when many scene objects need independent behavior each frame or simulation tick.
- [Scene Stack](scene-stack.en.md) — Use when a pause menu, settings panel, or dialog temporarily covers a scene and then gives control back.

### Gameplay composition

- [Component Composition](component.en.md) — Use when entities combine capabilities and inheritance would multiply the variants.
- [Entity Component System](entity-component-system.en.md) — Use when many entities can be grouped by component types and processed in batches.
- [Type Object](type-object.en.md) — Use when variants largely differ by configuration and each new type should not require a subclass.
- [Service Locator](service-locator.en.md) — Use when engine or plugin boundaries limit constructor wiring and several callers need access to a shared service.

### Performance and resources

- [Object Pool](object-pool.en.md) — Use when profiling shows frequent short-lived allocations or initialization are causing frame-time spikes.
- [Dirty Flag](dirty-flag.en.md) — Use when a derived result is costly and inputs may change several times before it is read.
- [Spatial Partition](spatial-partition.en.md) — Use when nearby-object queries spend too much time scanning all entities.
- [Data Locality](data-locality.en.md) — Use when profiling indicates a hot loop stalls on scattered data access.
- [Double Buffer](double-buffer.en.md) — Use when readers need a consistent snapshot while writers are gradually composing the next one.

### Input and behavior

- [Event Queue](event-queue.en.md) — Use when event production and handling occur at different times and consumption belongs to a safe phase.
- [Input Action Mapping](input-action-mapping.en.md) — Use when a game supports multiple input devices, remapping, or interaction contexts.
- [Finite State Machine](finite-state-machine.en.md) — Use when an entity has explicit states and transitions such as idle, running, and jumping.
- [Behavior Tree](behavior-tree.en.md) — Use when NPC decisions combine reusable tests and actions, some of which span multiple ticks.

### Simulation and networking

- [Deterministic Replay](deterministic-replay.en.md) — Use when reproducing a match from its inputs or building compact session replays.
- [Client-side Prediction and Reconciliation](client-side-prediction.en.md) — Use when networked games need immediate local input feedback with server-authoritative state.
- [Versioned Save State](versioned-save-state.en.md) — Use when game progress must survive releases that change the runtime object model.
