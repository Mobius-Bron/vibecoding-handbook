# 软件开发模式 / Software development patterns

[简体中文](#简体中文) · [English](#english)

## 简体中文

[返回上一级](../README.md)

按 GoF 分类查阅对象创建、结构组织和行为协作模式。每篇使用独立示例说明可以怎样落地。

### 创建型

- [抽象工厂](abstract-factory.zh-CN.md) — 需要按同一平台或主题创建一组能配合使用的对象。
- [建造者](builder.zh-CN.md) — 对象有多项可选配置，或者必须在组装完成后才能验证组合约束。
- [工厂方法](factory-method.zh-CN.md) — 上层流程固定，流程中创建的产品类型由具体实现决定。
- [原型](prototype.zh-CN.md) — 同类对象初始化较繁琐，且常从一个已有配置派生。
- [单例](singleton.zh-CN.md) — 确实需要某个作用域内唯一的实例，并希望让调用者访问它。

### 结构型

- [适配器](adapter.zh-CN.md) — 现有接口和调用方的约定不同，但两者能表达相同的业务操作。
- [桥接](bridge.zh-CN.md) — 对象有两条独立变化的维度，组合数量随两者相乘。
- [组合](composite.zh-CN.md) — 对象和对象组构成树，调用者需要统一处理叶子与子树。
- [装饰器](decorator.zh-CN.md) — 需要按配置叠加行为，调用方仍使用共同接口。
- [外观](facade.zh-CN.md) — 一个常用用例需要调用多个子系统，调用方想使用一个稳定入口。
- [享元](flyweight.zh-CN.md) — 大量对象重复持有同一份只读数据，占用的内存可以通过共享降低。
- [代理](proxy.zh-CN.md) — 调用者需要用同一接口访问目标，同时控制访问、加载时机或远程通信。

### 行为型

- [责任链](chain-of-responsibility.zh-CN.md) — 请求可以由一系列候选处理器按顺序判断是否接手。
- [命令](command.zh-CN.md) — 需要把请求表示成能传递、排队或记录的对象。
- [解释器](interpreter.zh-CN.md) — 业务规则可以用一个规模较小、语法相对稳定的语言表达。
- [迭代器](iterator.zh-CN.md) — 调用者需要顺序遍历元素，并希望集合隐藏存储细节。
- [中介者](mediator.zh-CN.md) — 多个对象彼此协调，逻辑散在多条互相调用的路径上。
- [备忘录](memento.zh-CN.md) — 对象需要恢复到某个旧状态，同时由对象控制快照数据的结构。
- [观察者](observer.zh-CN.md) — 状态变化需要通知多个动态加入或离开的订阅者。
- [状态](state.zh-CN.md) — 同一个对象的合法操作和行为会随当前状态变化。
- [策略模式](../strategy-pattern.zh-CN.md) — 调用方需要在多种实现之间切换。
- [模板方法](template-method.zh-CN.md) — 一族流程遵守相同执行顺序，仅部分步骤因实现而异。
- [访问者](visitor.zh-CN.md) — 对象结构的类型相对稳定，需要经常为各类型增加新操作。

## English

[Back to parent](../README.md#english)

Browse the GoF patterns for object creation, structure, and behavior. Each entry uses an original example to show how the pattern can be applied.

### Creational

- [Abstract Factory](abstract-factory.en.md) — Use when a platform or theme determines a family of compatible objects.
- [Builder](builder.en.md) — Use when creation has many options or constraints that can be checked only after assembly.
- [Factory Method](factory-method.en.md) — Use when a workflow is stable and a concrete implementation chooses which product to create inside it.
- [Prototype](prototype.en.md) — Use when objects are expensive to configure and often start from an existing configuration.
- [Singleton](singleton.en.md) — Use when a scope genuinely requires one instance and callers need access to it.

### Structural

- [Adapter](adapter.en.md) — Use when an existing interface differs from the caller's contract and both can express the same operation.
- [Bridge](bridge.en.md) — Use when two dimensions vary independently and their combinations multiply.
- [Composite](composite.en.md) — Use when objects form a tree and callers need the same operation on leaves and groups.
- [Decorator](decorator.en.md) — Use when behavior must be stacked while callers keep the same interface.
- [Facade](facade.en.md) — Use when a recurring use case spans several subsystems and callers need a stable entry point.
- [Flyweight](flyweight.en.md) — Use when many objects duplicate read-only data and sharing can reduce memory use.
- [Proxy](proxy.en.md) — Use when callers need the target interface with controlled access, lazy loading, or remote communication.

### Behavioral

- [Chain of Responsibility](chain-of-responsibility.en.md) — Use when ordered candidate handlers can decide which one takes a request.
- [Command](command.en.md) — Use when a request needs to be passed around, queued, or recorded as an object.
- [Interpreter](interpreter.en.md) — Use when a small, relatively stable language describes business rules.
- [Iterator](iterator.en.md) — Use when callers need ordered traversal while the collection hides its storage.
- [Mediator](mediator.en.md) — Use when several objects coordinate through scattered calls to one another.
- [Memento](memento.en.md) — Use when an object must restore a prior state while controlling the snapshot format.
- [Observer](observer.en.md) — Use when state changes must notify subscribers that can join and leave.
- [State](state.en.md) — Use when legal actions and behavior depend on an object's current state.
- [Strategy Pattern](../strategy-pattern.en.md) — Callers need a choice between interchangeable implementations.
- [Template Method](template-method.en.md) — Use when a family of workflows follows one sequence with a few steps varying by implementation.
- [Visitor](visitor.en.md) — Use when an object structure has stable types and frequently gains new operations.
