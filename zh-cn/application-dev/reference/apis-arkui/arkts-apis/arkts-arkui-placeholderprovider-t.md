# PlaceholderProvider

```TypeScript
export type PlaceholderProvider = (index: number) => PlaceholderOptions | undefined
```

提供可滚动组件子项的占位信息。

<br>**说明：** </br>该函数在UI线程滚动过程中同步调用，须为纯计算，不得执行耗时操作。返回undefined表示该列表项不需要占位。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-unnamed-export type PlaceholderProvider = (index: number) => PlaceholderOptions | undefined--><!--Device-unnamed-export type PlaceholderProvider = (index: number) => PlaceholderOptions | undefined-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | number | 是 | 即将创建的列表项索引。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [PlaceholderOptions](arkts-arkui-arkui-placeholderregister-placeholderoptions-i.md) &#124; undefined | 该项的占位信息；返回undefined表示该列表项不需要占位。 |
