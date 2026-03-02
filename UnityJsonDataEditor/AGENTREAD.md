# AGENTREAD

面向 AI agent 的 Unity 侧数据库调用说明。

这里的“database”不是独立数据库服务，而是 `Assets/dataEntity/` 下的一组 JSON 表。编辑器在选择工作目录并保存后，会向 Unity 项目生成读取这些 JSON 的运行时代码。AI agent 在 Unity 里读取数据时，优先使用这些已注入的 API，不要重复手写 JSON 解析。

## 生成出来的关键文件

- `Assets/Scripts/csharpData/modelstruct/modelCsharpe.cs`
  - 定义 `TableSchema`、`ParamDef`、`ParameterIndexBinding`、`DataRef`。
- `Assets/Scripts/csharpData/modelstruct/DataEntityRuntimeLoader.cs`
  - 运行时主入口。绝大多数读取都应该通过它完成。
- `Assets/Scripts/csharpData/modelstruct/AGENTREAD.md`
  - 编辑器也会在 Unity 项目里生成一份同名说明，方便 agent 就地读取。
- `Assets/Scripts/csharpData/DataEntityRuntimeTester.cs`
  - 调试辅助组件。
- `Assets/Editor/DataEntityRuntimeTesterEditor.cs`
  - 给 `DataEntityRuntimeTester` 提供自定义 Inspector。

## 数据目录约定

- 主目录：`Assets/dataEntity/`
- 清单文件：`Assets/dataEntity/manifest.json`
- 每个模板一个 JSON：例如 `Assets/dataEntity/Monster.json`

`manifest.json` 结构：

```json
[
  { "template": "Monster", "path": "Monster.json" },
  { "template": "Weapon", "path": "Weapon.json" }
]
```

单个模板 JSON 结构：

```json
{
  "name": "Monster",
  "indexField": "id",
  "parameters": [
    { "name": "hp", "type": "int", "parameterIndexes": null },
    {
      "name": "dropWeapon",
      "type": "string",
      "parameterIndexes": {
        "template": "Weapon",
        "param": "id",
        "indexField": "id"
      }
    }
  ],
  "instances": [
    {
      "id": 1,
      "name": "Slime",
      "payload": {
        "template": "Monster",
        "id": 1,
        "name": "Slime",
        "index": "1",
        "hp": 35,
        "dropWeapon": {
          "template": "Weapon",
          "by": "id",
          "value": "1001"
        }
      }
    }
  ]
}
```

## 你应当优先使用的入口

首选 `DataEntityRuntimeLoader`。

最常用的 API：

```csharp
DataEntityRuntimeLoader.Initialize();
DataEntityRuntimeLoader.Initialize(customDataDirectory);

var schema = DataEntityRuntimeLoader.GetSchema("Monster");
var hp = DataEntityRuntimeLoader.GetValue<int>("Monster", null, "1", "hp");
var refObj = DataEntityRuntimeLoader.GetIndexReference("Monster", null, "1", "dropWeapon");
var refKey = DataEntityRuntimeLoader.GetIndexValue("Monster", null, "1", "dropWeapon");
DataEntityRuntimeLoader.Reload();
```

## 初始化规则

- 推荐在启动阶段显式调用一次 `DataEntityRuntimeLoader.Initialize()`。
- 不传路径时，默认读取 `Path.Combine(Application.dataPath, "dataEntity")`。
- 如果 JSON 不在 `Assets/dataEntity/`，必须显式传入目录。
- 未初始化时首次访问也会尝试自动初始化到默认目录，但不建议依赖这个隐式行为。

## 读取普通参数

普通参数直接用：

```csharp
var hp = DataEntityRuntimeLoader.GetValue<int>(
    "Monster",
    null,
    "1",
    "hp");
```

参数含义：

- `templateName`：模板名，例如 `Monster`
- `instanceName`：实例名，例如 `Slime`
- `indexKey`：实例索引值，例如 `1`
- `parameterName`：要读取的字段，例如 `hp`

实例定位规则：

- 如果 `indexKey` 非空，优先按索引查。
- 否则按 `instanceName` 查。
- 模板名、参数名、实例名匹配是大小写不敏感的。

## 读取索引参数 / 引用参数

如果参数定义里带 `parameterIndexes`，它不是普通值，而是一个引用。

例如：

```json
{
  "name": "dropWeapon",
  "type": "string",
  "parameterIndexes": {
    "template": "Weapon",
    "param": "id",
    "indexField": "id"
  }
}
```

这表示：

- 当前字段引用 `Weapon` 模板
- 用 `Weapon.id` 去匹配
- 当前单元格里保存的是被引用实例的键值，例如 `1001`

### 读取被引用实例的某个字段

必须使用带 `getParameter` 的重载：

```csharp
var damage = DataEntityRuntimeLoader.GetValue<int>(
    "Monster",
    null,
    "1",
    "dropWeapon",
    "damage");
```

含义是：

- 先取出 `Monster[1].dropWeapon`
- 解析成 `DataRef`
- 找到 `Weapon.id == dropWeapon.value` 的那条实例
- 返回该实例的 `damage`

### 读取引用对象本身

```csharp
var dataRef = DataEntityRuntimeLoader.GetIndexReference(
    "Monster",
    null,
    "1",
    "dropWeapon");
```

`DataRef` 字段：

```csharp
public class DataRef
{
    public string template;
    public string by;
    public string value;
    [JsonIgnore] public object instance;
}
```

### 只读取引用键值

```csharp
var weaponId = DataEntityRuntimeLoader.GetIndexValue(
    "Monster",
    null,
    "1",
    "dropWeapon");
```

这返回的是引用里的 `value`，不是目标实例的字段值。

## 索引参数的关键规则

- 索引参数不能像普通参数一样直接 `GetValue<T>(..., "dropWeapon")`。
- 对索引参数直接普通读取会抛 `InvalidOperationException`。
- 正确做法只有两类：
  - `GetValue<T>(..., parameterName, getParameter)`
  - `GetIndexReference(...)` / `GetIndexValue(...)`

## `parameterIndexes` 和 `getParameter` 不是一回事

- `parameterIndexes.param`
  - 表示“拿目标模板的哪个字段做匹配”
  - 例如 `id`
- `getParameter`
  - 表示“匹配到目标实例后，最终要读它的哪个字段”
  - 例如 `damage`

典型例子：

```csharp
// Weapon.id == "1001"
// 然后读取 Weapon.damage
var damage = DataEntityRuntimeLoader.GetValue<int>(
    "Monster", null, "1", "dropWeapon", "damage");
```

## 获取整张表

如果 agent 需要遍历整张表，用：

```csharp
var schema = DataEntityRuntimeLoader.GetSchema("Monster");
var rows = schema.instances;
```

说明：

- `schema.instances` 是 `Dictionary<string, object>`
- key 通常是实例的 `payload.index`
- 如果某实例没有 `payload.index`，会退回到 `id`
- 如果索引重复，后续实例会被自动追加 `_1`、`_2` 后缀，并输出错误日志

## 高级用法

当类型只在运行时可知时，可以使用非泛型重载：

```csharp
object value = DataEntityRuntimeLoader.GetValue(
    "Monster",
    null,
    "1",
    "hp",
    typeof(int));
```

带引用读取：

```csharp
object value = DataEntityRuntimeLoader.GetValue(
    "Monster",
    null,
    "1",
    "dropWeapon",
    typeof(int),
    "damage");
```

## 异常和失败模式

常见异常：

- `FileNotFoundException`
  - 找不到 `manifest.json` 或某个模板 JSON
- `KeyNotFoundException`
  - 模板、实例、参数、被引用字段不存在
- `InvalidOperationException`
  - 把索引参数当普通参数读，或者对普通参数错误传了 `getParameter`
- `InvalidCastException`
  - 目标值无法转换成请求类型
- `ArgumentException`
  - 模板名或参数名为空

另外：

- 被引用模板未加载、引用目标不存在时，会写 `Debug.LogError`
- `Reload()` 在 Unity Editor 下会短暂控制 `EditorApplication.isPaused`

## 给 AI agent 的建议调用策略

在 Unity 代码里读取数据时，按这个顺序判断：

1. 先 `Initialize()`，除非项目已有更早的初始化点。
2. 如果只是拿单个普通字段，用 `GetValue<T>()`。
3. 如果参数是引用字段，用 `GetValue<T>(..., getParameter)`。
4. 如果需要知道引用目标是谁，用 `GetIndexReference()` 或 `GetIndexValue()`。
5. 如果需要批量遍历，用 `GetSchema()`。
6. 不要直接重新实现 JSON 反序列化，除非明确绕过这套运行时。

## 最小可用示例

```csharp
using UnityEngine;

public class DatabaseExample : MonoBehaviour
{
    private void Awake()
    {
        DataEntityRuntimeLoader.Initialize();

        int hp = DataEntityRuntimeLoader.GetValue<int>("Monster", null, "1", "hp");
        int weaponDamage = DataEntityRuntimeLoader.GetValue<int>("Monster", null, "1", "dropWeapon", "damage");
        string weaponId = DataEntityRuntimeLoader.GetIndexValue("Monster", null, "1", "dropWeapon");

        Debug.Log($"hp={hp}, weaponId={weaponId}, weaponDamage={weaponDamage}");
    }
}
```

## 调试入口

如果只是快速验证读表是否正常，可在场景里挂载 `DataEntityRuntimeTester`，并通过 Inspector 执行：

- `Initialize`
- `Reload`
- `GetValue`

这比临时手写调试脚本更快。
