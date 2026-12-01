# 项目开发模式 / Application development patterns

[简体中文](#简体中文) · [English](#english)

## 简体中文

[返回上一级](../README.md)

查阅应用项目的分层、界面、存储、集成与发布方式。方案可按实际需要组合。

### 应用边界

- [分层架构](layered-architecture.zh-CN.md) — 项目需要把交互、用例、业务规则和存储职责分开。
- [端口与适配器（六边形架构）](ports-and-adapters.zh-CN.md) — 业务需要独立于界面、存储和供应商 API 演进。
- [依赖注入](dependency-injection.zh-CN.md) — 组件需要外部依赖，并希望在不同环境更换实现。
- [服务层](service-layer.zh-CN.md) — 同一业务用例可能由页面、接口和后台任务共同触发。

### 界面组织

- [MVC](mvc.zh-CN.md) — 交互和业务数据变化需要由不同部件处理。
- [MVVM](mvvm.zh-CN.md) — 界面有多种状态，且框架支持状态绑定或观察。

### 数据访问

- [仓储](repository.zh-CN.md) — 领域对象需要按业务语义查询和保存，并希望封装存储细节。
- [工作单元](unit-of-work.zh-CN.md) — 一次业务操作产生多处数据变更，需要统一协调保存。
- [数据传输对象](data-transfer-object.zh-CN.md) — 跨进程或接口边界需要稳定的数据形状。
- [旁路缓存](cache-aside.zh-CN.md) — 读取频繁且允许短时间数据滞后，同时希望减少存储压力。
- [命令查询职责分离（CQRS）](cqrs.zh-CN.md) — 写入需要表达复杂业务约束，读取需要不同形状或性能策略。
- [事件溯源](event-sourcing.zh-CN.md) — 业务需要追溯发生过的更改，并支持由事件重建状态。

### 系统集成

- [发布订阅](publish-subscribe.zh-CN.md) — 同一业务事件需要被多个独立处理方消费。
- [事务发件箱](transactional-outbox.zh-CN.md) — 保存业务数据后必须发送事件，数据库和消息系统无法用同一事务提交。
- [管道与过滤器](pipes-and-filters.zh-CN.md) — 数据转换由多个顺序步骤组成，且各步骤可以独立替换或复用。
- [Saga 分布式事务](saga.zh-CN.md) — 一个业务操作跨越多个数据归属方，每一方只能提交自己的本地事务。

### 可靠性

- [重试](retry.zh-CN.md) — 依赖可能暂时不可用，并且重复请求的效果可控。
- [熔断器](circuit-breaker.zh-CN.md) — 依赖持续失败或超时，继续调用会占用资源并放大故障。
- [幂等键](idempotency-key.zh-CN.md) — 客户端可能在未收到响应时重试有副作用的请求。
- [舱壁隔离](bulkhead.zh-CN.md) — 一类请求或依赖可能耗尽共享资源，影响原本独立的工作。

### 交付与演进

- [功能开关](feature-flags.zh-CN.md) — 功能部署与启用需要分开，或需要按群体控制发布。
- [绞杀榕模式](strangler-fig.zh-CN.md) — 旧系统需要逐步替换，全面重写难以一次验证和切换。

## English

[Back to parent](../README.md#english)

Browse patterns for application boundaries, UI, storage, integration, reliability, and delivery. Combine them according to project needs.

### Application boundaries

- [Layered Architecture](layered-architecture.en.md) — Use when a project needs separate concerns for interaction, use cases, business rules, and storage.
- [Ports and Adapters](ports-and-adapters.en.md) — Use when business logic must evolve independently of UI, storage, or vendor APIs.
- [Dependency Injection](dependency-injection.en.md) — Use when a component needs a dependency whose implementation varies by environment.
- [Service Layer](service-layer.en.md) — Use when a screen, API, and background job may all trigger the same use case.

### UI structure

- [Model–View–Controller](mvc.en.md) — Use when interaction and business data changes should be handled by separate parts.
- [Model–View–ViewModel](mvvm.en.md) — Use when a UI has several states and the framework supports observing or binding them.

### Data access

- [Repository](repository.en.md) — Use when domain objects need business-level queries and persistence behind a storage boundary.
- [Unit of Work](unit-of-work.en.md) — Use when one business operation changes several records and needs one coordinated commit.
- [Data Transfer Object](data-transfer-object.en.md) — Use when a process or API boundary needs a stable data shape.
- [Cache-Aside](cache-aside.en.md) — Use when frequent reads tolerate some staleness and backing storage needs relief.
- [Command Query Responsibility Segregation](cqrs.en.md) — Use when writes enforce complex rules while reads need a different shape or performance profile.
- [Event Sourcing](event-sourcing.en.md) — Use when changes must be auditable and state must be reconstructible from recorded events.

### Integration

- [Publish–Subscribe](publish-subscribe.en.md) — Use when separate consumers need to react to the same business event.
- [Transactional Outbox](transactional-outbox.en.md) — Use when a database write must produce an event and the broker cannot share the database transaction.
- [Pipes and Filters](pipes-and-filters.en.md) — Use when data transformations have replaceable or reusable stages.
- [Saga](saga.en.md) — Use when a business operation crosses data owners that can commit only their own local transactions.

### Reliability

- [Retry](retry.en.md) — Use for transient failures when repeating the operation has controlled effects.
- [Circuit Breaker](circuit-breaker.en.md) — Use when sustained dependency failures would otherwise consume resources and spread.
- [Idempotency Key](idempotency-key.en.md) — Use when clients may retry a side-effecting request after losing the response.
- [Bulkhead](bulkhead.en.md) — Use when one request class or dependency could exhaust shared resources needed by unrelated work.

### Delivery and evolution

- [Feature Flags](feature-flags.en.md) — Use when deployment and activation need separate timing or rollout by cohort.
- [Strangler Fig](strangler-fig.en.md) — Use when a legacy system needs incremental replacement and a big-bang cutover is risky.
