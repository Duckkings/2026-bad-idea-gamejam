# AGENTREAD: EventBus / RootTickRunner Quick Guide

这份文档给 AI agent 快速阅读。目标不是解释设计背景，而是让 agent 立刻知道：

- 这套系统做什么
- 正确接入顺序是什么
- 应该调用哪些 API
- 哪些约束不能踩

## 1. System Summary

- `EventBus`：字符串事件总线，支持按事件名订阅，也支持按标签订阅。
- `RootTickRunner`：统一初始化业务模块，并按表驱动顺序调用模块 `Tick()`。
- `ISystemModule`：业务模块接口。模块应由 `RootTickRunner` 驱动，而不是各自分散写初始化流程。

## 2. Core Files

- [`EventBus.cs`](C:/unity/project/2026badideagamejam/Assets/Scripts/EventBus/EventBus.cs)
- [`RootTickRunner.cs`](C:/unity/project/2026badideagamejam/Assets/Scripts/EventBus/RootTickRunner.cs)
- [`SystemInterfaces.cs`](C:/unity/project/2026badideagamejam/Assets/Scripts/EventBus/SystemInterfaces.cs)
- [`HowToUse.md`](C:/unity/project/2026badideagamejam/Assets/Scripts/EventBus/HowToUse.md)

## 3. Required Data Tables

必须先有 3 张表：

### `systemInitOrder`

字段：

- `id`：初始化顺序，越小越早
- `name`：模块名，必须和 `ISystemModule.Name` 完全一致
- `ticktype`：`0 = Update`，`1 = LateUpdate`

### Event Table

由 `EventBus.eventTableTemplateName` 指向。最少字段：

- `name`：事件名
- `tags`：标签列表，分隔符支持 `|` 或 `,`

### Tag Table

由 `EventBus.tagTableTemplateName` 指向。最少字段：

- `name`：标签名

## 4. Boot Flow

### Global Root Flow

典型用法：在一个根对象上同时挂 `RootTickRunner` 和 `EventBus`。

`RootTickRunner.Awake()` 会做这些事：

1. 设置单例 `RootTickRunner.Instance`
2. `DontDestroyOnLoad(gameObject)`
3. 调用 `DataEntityRuntimeLoader.Initialize()`
4. 获取同物体上的 `EventBus`，没有就自动 `AddComponent<EventBus>()`
5. 创建 `IDataTableRuntime` 适配器并调用 `eventBus.Init(dataRuntime)`
6. 注册两个基础服务：
   - `"eventbus"`
   - `"database"`（`IDataTableRuntime`，由 `DataEntityRuntimeAdapter` 包装底层 `DataEntityRuntimeLoader`）
7. 读取 `systemInitOrder`

### Module Flow

每个业务模块要：

1. 实现 `ISystemModule`
2. 在 `Start()` 里执行 `RootTickRunner.Instance.RegisterModule(this)`
3. 等待 `RootTickRunner` 在所有模块都注册完成后调用 `Init(root, eventBus)`
4. 之后由 `RootTickRunner.Update()` / `LateUpdate()` 调用 `Tick()`

## 5. Hard Rules

- `ISystemModule.Name` 必须和 `systemInitOrder.name` 完全一致
- `systemInitOrder` 表里列出的模块，运行时必须全部完成 `RegisterModule()`
- 只要有一个模块未注册，`InitAllModules()` 就不会触发
- 模块初始化逻辑写在 `Init()`，不要分散到自己的 `Awake()` / `Start()` / `Update()`
- 标签订阅必须先在标签表中声明该标签
- 本地总线开启作用域检查后，只允许子树内对象订阅

## 6. Module Template

```csharp
using GameFramework;
using UnityEngine;

public class ExampleSystem : MonoBehaviour, ISystemModule
{
    public string Name => "examplesystem";

    private EventBus eventBus;

    private void Start()
    {
        RootTickRunner.Instance.RegisterModule(this);
    }

    public void Init(RootTickRunner root, EventBus eventBus)
    {
        this.eventBus = eventBus;

        eventBus.SubscribeEvent(this, "Example.Run", OnExampleRun);
        eventBus.SubscribeTag(this, "Gameplay", OnGameplayTag);
    }

    public void Tick()
    {
    }

    private void OnExampleRun(object payload)
    {
    }

    private void OnGameplayTag(EventBus.Envelope envelope)
    {
    }

    private void OnDestroy()
    {
        if (eventBus != null)
        {
            eventBus.UnsubscribeAll(this);
        }
    }
}
```

## 7. EventBus API Cheat Sheet

### Init

```csharp
eventBus.Init(dbRuntime);
```

- 只初始化一次
- 需要先完成运行时数据表初始化

### Subscribe by Event

```csharp
eventBus.SubscribeEvent(this, "Player.Hit", payload => { });
```

- 参数类型：`Action<object>`
- 只拿到 `payload`

### Subscribe by Tag

```csharp
eventBus.SubscribeTag(this, "Battle", envelope => { });
```

- 参数类型：`Action<EventBus.Envelope>`
- 可读 `eventName` / `tags` / `sender` / `payload`

### Publish

```csharp
eventBus.PublishEvent(transform, "Player.Hit", 10);
```

- `sender` 可为 `null`
- `payload` 可为 `null`

### Runtime Register Custom Event

```csharp
eventBus.RegisterCustomEvent("Player.Custom", "PlayerEvent|Debug");
```

- 标签必须已存在于标签表，否则会被忽略并警告

### Cleanup

```csharp
eventBus.UnsubscribeAll(this);
```

- 推荐在 `OnDestroy()` 或 `OnDisable()` 中调用

## 8. RootTickRunner API Cheat Sheet

### Register Module

```csharp
RootTickRunner.Instance.RegisterModule(this);
```

### Get Service

```csharp
var bus = RootTickRunner.Instance.GetService<EventBus>("eventbus");
var db = RootTickRunner.Instance.GetService<IDataTableRuntime>("database");
var other = RootTickRunner.Instance.GetService<OtherSystem>("othersystem");
```

默认服务名：

- `"eventbus"`
- `"database"`：类型是 `IDataTableRuntime`
- 每个模块自己的 `Name`

## 9. Local EventBus Pattern

如果不是全局总线，而是某个对象内部的局部通信：

```csharp
localBus.mode = EventBus.BusMode.Local;
localBus.eventTableTemplateName = "Event";
localBus.tagTableTemplateName = "EventTag";
localBus.initTagFilters = new System.Collections.Generic.List<string> { "PlayerEvent" };
localBus.Init(RootTickRunner.Instance.GetService<IDataTableRuntime>("database"));
```

注意：

- 本地总线不会被 `RootTickRunner` 自动管理
- 需要自行配置并手动 `Init()`
- 若 `enableScopeCheckForLocal = true`，只有总线物体自身及子树内对象可订阅

## 10. Filter Rules

`initTagFilters` 的规则：

- 列表元素之间是 OR
- 单个字符串内部的 `|` 或 `,` 是 AND

示例：

```text
["PlayerEvent", "GameFlow|UI"]
```

含义：

- 声明所有带 `PlayerEvent` 的事件
- 或同时带 `GameFlow` 和 `UI` 的事件

列表为空时：加载事件表内全部事件。

## 11. Agent Checklist

如果 agent 要新增一个系统模块，按这个顺序执行：

1. 确认 `systemInitOrder` 中有该模块名
2. 确认模块类实现 `ISystemModule`
3. 确认 `Name` 与表一致
4. 在 `Start()` 调用 `RootTickRunner.Instance.RegisterModule(this)`
5. 在 `Init()` 中完成订阅、服务获取、资源初始化
6. 在 `Tick()` 中写帧逻辑
7. 在 `OnDestroy()` 或 `OnDisable()` 清理订阅

如果 agent 要新增事件：

1. 先确认标签是否已存在于标签表
2. 再把事件写入事件表，或运行时调用 `RegisterCustomEvent()`
3. 发布时调用 `PublishEvent(sender, eventName, payload)`
4. 订阅方用 `SubscribeEvent()` 或 `SubscribeTag()`

## 12. Common Failure Cases

### 模块没有进入 `Init()`

通常原因：

- 模块没写进 `systemInitOrder`
- 写进了表，但没有 `RegisterModule()`
- `Name` 不匹配

### 标签订阅失败

通常原因：

- 标签没在标签表声明
- 本地总线作用域检查拦截了订阅者

### 发布了事件但没人收到

通常原因：

- `EventBus.Init()` 没执行
- 事件名拼错
- 事件被 `initTagFilters` 过滤掉
- 根本没人订阅

## 13. Practical Guidance for AI Agents

- 想加新业务系统时，优先改 `systemInitOrder` 和模块类，而不是临时塞到某个已有模块里
- 想做跨模块通信时，优先用 `EventBus` 或 `GetService<T>()`，不要直接硬引用一串场景对象
- 想做局部通信时，优先考虑挂一个本地 `EventBus`
- 想排查初始化问题时，先看是否所有模块都成功注册
- 想排查事件问题时，先看表配置、过滤器、标签白名单
