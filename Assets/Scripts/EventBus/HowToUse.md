# EventBus / RootTickRunner How To Use

这份文档面向“要把这套系统接进 Unity 项目里的人”，重点说明两件事：

- 怎么配置事件表、标签表、模块顺序表
- 怎么在 Unity 场景里挂载并在脚本中使用

## 一句话理解这套东西

- `EventBus` 负责发布/订阅事件。
- `RootTickRunner` 负责统一初始化业务模块，并统一调度模块的 `Tick()`。
- 业务模块自己不要再写一套分散的 `Update()` 初始化流程，而是实现 `ISystemModule`，交给 `RootTickRunner` 管理。

## 1. 先准备三张表

这套系统最少依赖 3 张表：

- `EventTag` 或你自定义名字的标签表
- `Event` 或你自定义名字的事件表
- `systemInitOrder` 模块初始化顺序表

### 1.1 标签表

标签表至少需要一个字段：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `name` | string | 标签名，必须唯一 |

示例：

| name |
| --- |
| `PlayerEvent` |
| `Battle` |
| `UI` |
| `GameFlow` |

作用：

- `SubscribeTag()` 只能订阅这里声明过的标签
- 事件绑定了未声明的标签时，会被忽略并打印警告

### 1.2 事件表

事件表至少需要两个字段：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `name` | string | 事件名，必须唯一 |
| `tags` | string | 标签列表，使用 `|` 或 `,` 分隔 |

示例：

| name | tags |
| --- | --- |
| `Player.Hit` | `PlayerEvent|Battle` |
| `Player.Dead` | `PlayerEvent|Battle|GameFlow` |
| `UI.OpenPause` | `UI|GameFlow` |

说明：

- `SubscribeEvent()` 订阅的是 `name`
- `SubscribeTag()` 订阅的是 `tags`
- 一个事件可以挂多个标签

### 1.3 `systemInitOrder` 表

`RootTickRunner` 会读取这张表来决定模块初始化顺序和 Tick 阶段。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | int | 初始化顺序，越小越早 |
| `name` | string | 模块名，必须和代码里的 `Name` 完全一致 |
| `ticktype` | int | `0 = Update`，`1 = LateUpdate` |

示例：

| id | name | ticktype |
| --- | --- | --- |
| `10` | `inputsystem` | `0` |
| `20` | `playersystem` | `0` |
| `30` | `uisystem` | `1` |

关键点：

- 这张表里写了几个模块，运行时就要求这几个模块都注册完成
- 少一个模块没有 `RegisterModule()`，`RootTickRunner` 就不会执行 `InitAllModules()`

## 2. 在 Unity 里怎么挂

### 2.1 全局总线 + RootTickRunner

最常见的接法：

1. 在场景里创建一个根对象，例如 `GameRoot`
2. 挂上 `RootTickRunner`
3. 在同一个 `GameObject` 上挂 `EventBus`

原因：

- `RootTickRunner` 会优先 `GetComponent<EventBus>()`
- 如果同物体上没有，它会自动 `AddComponent<EventBus>()`
- 所以最稳妥的方式是把它们挂在同一个对象上，并提前配好 Inspector 参数

### 2.2 `EventBus` Inspector 配置项

`EventBus` 上需要关注这些字段：

| 字段 | 怎么填 | 说明 |
| --- | --- | --- |
| `mode` | 一般填 `Global` | 全局总线/本地总线 |
| `eventTableTemplateName` | 事件表模板名 | 例如 `Event` |
| `tagTableTemplateName` | 标签表模板名 | 例如 `EventTag` |
| `initTagFilters` | 可留空 | 留空表示加载全部事件 |
| `enableScopeCheckForLocal` | 本地总线建议开 | 限制订阅者必须在本地总线子树下 |
| `allowTriggerTagAtRuntime` | 默认关 | 只给调试接口 `TriggerTagForTest()` 用 |
| `logVerbose` | 调试时开 | 输出更详细日志 |

### 2.3 `initTagFilters` 怎么理解

这个字段用来控制“当前这个总线在初始化时要声明哪些事件”。

规则：

- 整个列表是 OR
- 单个字符串内部的 `|` 或 `,` 是 AND

示例：

```text
["PlayerEvent", "GameFlow|UI"]
```

含义：

- 包含 `PlayerEvent` 标签的事件会被加载
- 或者同时包含 `GameFlow` 和 `UI` 的事件会被加载

如果你暂时不想做分流，直接留空最省事。

## 3. 业务模块怎么写

业务模块要实现 [`ISystemModule`](./SystemInterfaces.cs)，并由 `RootTickRunner` 驱动。

最小示例：

```csharp
using GameFramework;
using UnityEngine;

public class PlayerSystem : MonoBehaviour, ISystemModule
{
    public string Name => "playersystem";

    private RootTickRunner root;
    private EventBus eventBus;

    private void Start()
    {
        RootTickRunner.Instance.RegisterModule(this);
    }

    public void Init(RootTickRunner root, EventBus eventBus)
    {
        this.root = root;
        this.eventBus = eventBus;

        eventBus.SubscribeEvent(this, "Player.Hit", OnPlayerHit);
        eventBus.SubscribeTag(this, "GameFlow", OnGameFlowEvent);
    }

    public void Tick()
    {
        // 这里写每帧逻辑
    }

    private void OnPlayerHit(object payload)
    {
        Debug.Log($"Player.Hit payload = {payload}");
    }

    private void OnGameFlowEvent(EventBus.Envelope envelope)
    {
        Debug.Log($"Tag Event: {envelope.eventName}");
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

### 3.1 模块实现时要守的规则

- `Name` 必须和 `systemInitOrder.name` 完全一致
- 在 `Start()` 里调用 `RootTickRunner.Instance.RegisterModule(this)`
- 初始化逻辑写进 `Init()`
- 每帧逻辑写进 `Tick()`
- 不要把核心逻辑再散到各自的 `Update()` 里

## 4. 如何发布和订阅事件

### 4.1 订阅具体事件

```csharp
eventBus.SubscribeEvent(this, "Player.Hit", payload =>
{
    Debug.Log($"受到伤害: {payload}");
});
```

特点：

- 回调参数只有 `payload`
- 适合强关注某一个明确事件

### 4.2 按标签订阅

```csharp
eventBus.SubscribeTag(this, "Battle", envelope =>
{
    Debug.Log($"收到 Battle 标签事件: {envelope.eventName}");
});
```

特点：

- 回调拿到的是 `EventBus.Envelope`
- 可以读到 `eventName`、`tags`、`sender`、`payload`
- 适合监听一类语义相近的事件流

### 4.3 发布事件

```csharp
eventBus.PublishEvent(transform, "Player.Hit", 10);
```

参数含义：

- 第一个参数 `sender`：谁发的，可传 `transform`
- 第二个参数 `eventName`：事件名
- 第三个参数 `payload`：附带数据，可为 `null`

如果 `payload == null`，系统会使用内部默认占位对象。

### 4.4 运行时注册自定义事件

如果某个事件不是表里预定义的，可以在运行时注册：

```csharp
eventBus.RegisterCustomEvent("Player.CustomEvent", "PlayerEvent|Debug");
eventBus.PublishEvent(transform, "Player.CustomEvent", null);
```

注意：

- 自定义事件绑定的标签也必须已经存在于标签表中
- 未声明标签会被忽略并打印警告

## 5. 如何获取总线和其他模块

`RootTickRunner` 内部维护了服务字典，默认会注册：

- `eventbus`
- `database`（类型为 `IDataTableRuntime`）
- 每个成功注册的业务模块，键名就是模块自己的 `Name`

示例：

```csharp
var root = RootTickRunner.Instance;
var eventBus = root.GetService<EventBus>("eventbus");
var dbRuntime = root.GetService<IDataTableRuntime>("database");
var playerSystem = root.GetService<PlayerSystem>("playersystem");
```

适合：

- 模块之间低耦合互相取引用
- 从其他脚本里获取全局 EventBus

## 6. 本地 EventBus 怎么用

除了全局总线，也可以给某个对象单独挂一个本地总线。

典型场景：

- 玩家对象内部的多个子组件通信
- Boss 身上的技能、表现、状态模块协作
- 某个 UI 根节点下的局部消息系统

使用方式：

1. 在目标对象上挂 `EventBus`
2. `mode` 设为 `Local`
3. 配好 `eventTableTemplateName`、`tagTableTemplateName`、`initTagFilters`
4. 在合适时机手动调用 `Init(dbRuntime)`

示例：

```csharp
public class PlayerLocalBusBootstrap : MonoBehaviour
{
    [SerializeField] private EventBus localBus;

    private void Awake()
    {
        localBus.mode = EventBus.BusMode.Local;
        localBus.eventTableTemplateName = "Event";
        localBus.tagTableTemplateName = "EventTag";
        localBus.initTagFilters = new System.Collections.Generic.List<string> { "PlayerEvent" };

        localBus.Init(RootTickRunner.Instance.GetService<IDataTableRuntime>("database"));
    }
}
```

本地总线的额外限制：

- 当 `enableScopeCheckForLocal = true` 时
- 只有总线所在物体自身及其子物体上的 `MonoBehaviour / GameObject / Transform` 才能成功订阅
- 子树外的对象调用 `SubscribeEvent()` 或 `SubscribeTag()` 会被拒绝

## 7. 推荐接入顺序

建议按这个顺序做，最不容易出错：

1. 先把 `EventTag`、`Event`、`systemInitOrder` 三张表补齐
2. 在场景里放一个 `GameRoot`，挂 `RootTickRunner` 和 `EventBus`
3. 配好 `EventBus` Inspector 参数
4. 给每个业务系统实现 `ISystemModule`
5. 保证每个模块的 `Name` 都能和 `systemInitOrder` 对上
6. 在各模块 `Start()` 里注册
7. 在 `Init()` 里做订阅和初始化
8. 运行后检查日志，确认模块已全部初始化

## 8. 常见坑

### 8.1 模块一直没有进入 `Init()`

优先检查：

- 是否有模块没写进 `systemInitOrder`
- 是否有模块写进了表，但运行时没有 `RegisterModule(this)`
- `Name` 是否大小写和表完全一致

### 8.2 订阅标签失败

优先检查：

- 标签是否已经在标签表声明
- 本地总线是否开启了作用域检查
- 订阅者是否真的在总线物体的子树下

### 8.3 发布事件后没有任何回调

优先检查：

- `EventBus.Init()` 是否已经调用
- 事件名是否拼错
- 事件是否被 `initTagFilters` 过滤掉
- 订阅是不是发生在模块 `Init()` 之前就被跳过

### 8.4 销毁对象后还在收到事件

记得在 `OnDestroy()` 或 `OnDisable()` 里清理：

```csharp
eventBus.UnsubscribeAll(this);
```

## 9. 最小可运行组合

如果你只想先跑通最小版本，至少保证下面这些成立：

- 一个带 `RootTickRunner` 的根对象
- 同物体上一个已配置好的 `EventBus`
- 一张 `systemInitOrder` 表
- 一张标签表
- 一张事件表
- 至少一个实现了 `ISystemModule` 的模块
- 模块在 `Start()` 里注册，`Init()` 里订阅，`Tick()` 里执行逻辑

这样就能把“初始化顺序 + Tick 调度 + 事件系统”三件事先跑起来。
