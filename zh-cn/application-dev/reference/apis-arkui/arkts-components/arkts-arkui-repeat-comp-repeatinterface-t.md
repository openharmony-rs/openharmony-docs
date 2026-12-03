# RepeatInterface

```TypeScript
declare type RepeatInterface = <T>(arr: RepeatArray<T>, options?: RepeatOptions) => RepeatAttribute<T>
```

Repeat接口类型。

**起始版本：** 18

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本18开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本18开始，该接口支持在ArkTS卡片中使用。

<!--Device-unnamed-declare type RepeatInterface = <T>(arr: RepeatArray<T>, options?: RepeatOptions) => RepeatAttribute<T>--><!--Device-unnamed-declare type RepeatInterface = <T>(arr: RepeatArray<T>, options?: RepeatOptions) => RepeatAttribute<T>-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| arr | [RepeatArray](arkts-arkui-repeat-comp-repeatarray-t.md)&lt;T&gt; | 是 | 数据源，为`RepeatArray<T>`类型的数组，由开发者决定数据类型。 |
| options | [RepeatOptions](arkts-arkui-repeat-comp-repeatoptions-i.md) | 否 | 创建Repeat组件时的配置项。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [RepeatAttribute](arkts-arkui-repeat-comp-attribute.md)&lt;T&gt; | - |
