# RepeatInterface

```TypeScript
declare type RepeatInterface = <T>(arr: RepeatArray<T>, options?: RepeatOptions) => RepeatAttribute<T>
```

Indicates the type of Repeat.

**Since:** 18

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 18.

**Widget capability:** This API can be used in ArkTS widgets since API version 18.

<!--Device-unnamed-declare type RepeatInterface = <T>(arr: RepeatArray<T>, options?: RepeatOptions) => RepeatAttribute<T>--><!--Device-unnamed-declare type RepeatInterface = <T>(arr: RepeatArray<T>, options?: RepeatOptions) => RepeatAttribute<T>-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| arr | [RepeatArray](arkts-arkui-repeat-comp-repeatarray-t.md)&lt;T&gt; | Yes | The Data Source. |
| options | [RepeatOptions](arkts-arkui-repeat-comp-repeatoptions-i.md) | No | Options for creating the **Repeat** component. |

**Return value:**

| Type | Description |
| --- | --- |
| [RepeatAttribute](arkts-arkui-repeat-comp-attribute.md)&lt;T&gt; | The Attribute of Repeat. |
