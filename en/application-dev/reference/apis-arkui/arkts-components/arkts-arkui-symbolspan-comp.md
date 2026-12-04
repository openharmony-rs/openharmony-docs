# SymbolSpan

As a child component of the **Text** component, **SymbolSpan** is used to display the system preset small icon symbols (Symbol icons) in text. It supports setting attributes such as color, size, font weight, rendering strategy, and effect strategy, and is suitable for scenarios where icon symbols need to be embedded in text, such as status indication and function identification. **SymbolSpan** supports only system preset symbol resources and can inherit the attribute settings of the parent **Text** component.

> **NOTE:** 
> 
> - This component supports inheriting the attributes of the parent **Text** component. That is, if the child component does not set an attribute but the parent component does, the child component inherits all the attributes set by the parent component.
> 
> - **SymbolSpan** does not gray out when dragged.

## Child Components

Not supported.

## SymbolSpan

```TypeScript
SymbolSpan(value: Resource)
```

Defines the constructor of SymbolSpan.

**Since:** 11

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

**Widget capability:** This API can be used in ArkTS widgets since API version 12.

<!--Device-SymbolSpanInterface-(value: Resource): SymbolSpanAttribute--><!--Device-SymbolSpanInterface-(value: Resource): SymbolSpanAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| value | [Resource](../arkts-apis/arkts-arkui-resource-t.md) | Yes | Resource reference of the SymbolSpan component, for example, $r('sys.symbol.ohos_wifi'). Only system preset symbol resources are supported. Referencing a non-symbol resource will cause display exceptions. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [SymbolSpanAttribute](arkts-arkui-symbolspan-comp-attribute.md#symbolspanattribute) | The [universal attributes](arkts-arkui-common-comp.md) are not supported. Only the following attributes are supported. |
