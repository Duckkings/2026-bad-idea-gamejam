# AGENTREAD

面向 AI agent 的 Unity 读表说明。

database 指的是 Assets/dataEntity/ 下的 JSON 数据表，不是独立数据库服务。Unity 侧读取这些数据时，优先使用已经注入的 DataEntityRuntimeLoader，不要重复手写 JSON 解析。

## 生成文件

- Assets/Scripts/csharpData/modelstruct/modelCsharpe.cs
- Assets/Scripts/csharpData/modelstruct/DataEntityRuntimeLoader.cs
- Assets/Scripts/csharpData/modelstruct/DataEntityRuntimeLoaderGuide.txt
- Assets/Scripts/csharpData/modelstruct/AGENTREAD.md
- Assets/Scripts/csharpData/DataEntityRuntimeTester.cs
- Assets/Editor/DataEntityRuntimeTesterEditor.cs

## 优先使用的 API

```csharp
DataEntityRuntimeLoader.Initialize();
var schema = DataEntityRuntimeLoader.GetSchema("Monster");
int hp = DataEntityRuntimeLoader.GetValue<int>("Monster", null, "1", "hp");
int damage = DataEntityRuntimeLoader.GetValue<int>("Monster", null, "1", "dropWeapon", "damage");
var refObj = DataEntityRuntimeLoader.GetIndexReference("Monster", null, "1", "dropWeapon");
string refKey = DataEntityRuntimeLoader.GetIndexValue("Monster", null, "1", "dropWeapon");
DataEntityRuntimeLoader.Reload();
```

## 初始化

- 推荐显式调用一次 Initialize()。
- 不传路径时默认读取 Path.Combine(Application.dataPath, "dataEntity")。
- 首次访问时如果还没初始化，会尝试自动初始化到默认目录，但不建议依赖这个隐式行为。

## 普通参数读取

- GetValue<T>(templateName, instanceName, indexKey, parameterName)
- 如果 indexKey 非空，优先按 indexKey 查实例。
- 否则按 instanceName 查实例。
- 模板名、参数名、实例名匹配大小写不敏感。

## 索引参数 / 引用参数

如果参数定义里包含 parameterIndexes，它就是引用参数，不是普通值。

- parameterIndexes.template: 被引用的目标模板
- parameterIndexes.param: 用目标模板的哪个字段做匹配
- getParameter: 匹配到目标实例后，最终要读取的字段

例子：dropWeapon 引用 Weapon，按 Weapon.id 匹配，最后读取 Weapon.damage。

```csharp
int damage = DataEntityRuntimeLoader.GetValue<int>(
    "Monster",
    null,
    "1",
    "dropWeapon",
    "damage");
```

## 读取引用本身

- GetIndexReference(...) 返回 DataRef
- GetIndexValue(...) 返回 DataRef.value

DataRef 结构：

```csharp
public class DataRef
{
    public string template;
    public string by;
    public string value;
    [JsonIgnore] public object instance;
}
```

## 重要规则

- 索引参数不能直接像普通字段那样 GetValue<T>(..., "dropWeapon")。
- 对索引参数直接普通读取会抛 InvalidOperationException。
- 索引参数正确读法只有两类：
  - GetValue<T>(..., parameterName, getParameter)
  - GetIndexReference(...) / GetIndexValue(...)

## 遍历整张表

```csharp
var schema = DataEntityRuntimeLoader.GetSchema("Monster");
var rows = schema.instances;
```

- schema.instances 是 Dictionary<string, object>。
- key 通常来自 payload.index；没有时回退到 id。
- 如果索引重复，后续实例会自动追加 _1、_2 后缀，并输出错误日志。

## 常见异常

- FileNotFoundException: manifest.json 或模板 JSON 不存在
- KeyNotFoundException: 模板、实例、参数或引用字段不存在
- InvalidOperationException: 把索引参数当普通参数读，或对普通参数错误传了 getParameter
- InvalidCastException: 目标值无法转换成请求类型

## 建议的调用顺序

1. 先 Initialize()。
2. 普通字段用 GetValue<T>()。
3. 引用字段用 GetValue<T>(..., getParameter)。
4. 需要拿到引用对象时，用 GetIndexReference() 或 GetIndexValue()。
5. 需要批量遍历时，用 GetSchema()。

## 最小示例

```csharp
using UnityEngine;

public class DatabaseExample : MonoBehaviour
{
    private void Awake()
    {
        DataEntityRuntimeLoader.Initialize();
        int hp = DataEntityRuntimeLoader.GetValue<int>("Monster", null, "1", "hp");
        int damage = DataEntityRuntimeLoader.GetValue<int>("Monster", null, "1", "dropWeapon", "damage");
        string weaponId = DataEntityRuntimeLoader.GetIndexValue("Monster", null, "1", "dropWeapon");
        Debug.Log("hp=" + hp + ", damage=" + damage + ", weaponId=" + weaponId);
    }
}
```