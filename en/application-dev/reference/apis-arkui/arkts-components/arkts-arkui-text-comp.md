# Text

The **Text** component is used to display text content. It supports the configuration of font styles, text alignment, line height, and decorative lines. It also supports mixed arrangement of images and text, text selection, and text recognition. This component is applicable to various application scenarios where text information needs to be displayed.

> **NOTE:** 
> 
> - This component is supported since API version 7. Newly added APIs will be marked with a superscript to indicate their
> 
> - To set whether to clear the text selection and handle when the user touches outside the text component, use the [setTextSelectionClearPolicy](../arkts-apis/arkts-arkui-arkui-uicontext-uicontext-c.md#settextselectionclearpolicy) API.
> 
> <!--RP3--><!--RP3End-->

## Child Components

This component can contain the [Span](arkts-arkui-span-comp.md), [ImageSpan](arkts-arkui-imagespan-comp.md), [SymbolSpan](arkts-arkui-symbolspan-comp-attribute.md#symbolspanattribute), and [ContainerSpan](arkts-arkui-containerspan-comp-attribute.md#containerspanattribute) child components.

> **NOTE:** 
> 
> Use [child components](../../../reference/apis-arkui/arkui-ts/ts-basic-components-text.md#child-components) to
> implement [text and image layout](../../../ui/arkts-text-image-layout.md) scenarios.

## Text

```TypeScript
Text(content?: string | Resource, value?: TextOptions)
```

Defines the constructor of Text.

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-TextInterface-(content?: string | Resource, value?: TextOptions): TextAttribute--><!--Device-TextInterface-(content?: string | Resource, value?: TextOptions): TextAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| content | string &#124; [Resource](../arkts-apis/arkts-arkui-resource-t.md) | No | Plain text. This parameter is required when the text content needs to be directly displayed. This parameter does not take effect when the subcomponent [Span](arkts-arkui-span-comp.md) is contained or the [styled string](../arkts-apis/arkts-arkui-styledstring-c.md) is set. <br>Default value: **' '** <br>**NOTE:** <br>Priority of displayed content: Styled string &gt; Content of the **Span** component &gt; Text content of the **Text** component. |
| value | [TextOptions](arkts-arkui-text-comp-textoptions-i.md) | No | Text component initialization option, which is used to configure the text controller. This parameter is required when the **TextController** feature needs to be used to control the text content and selection. <br>Default value: If this parameter is not set, the text controller is not used. <br> |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [TextAttribute](arkts-arkui-text-comp-attribute.md#textattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |
| [TextController](arkts-arkui-text-comp-textcontroller-c.md) | Defines the controller of the **Text** component. |

### Interfaces

| Name | Description |
| --- | --- |
| [TextMarqueeOptions](arkts-arkui-text-comp-textmarqueeoptions-i.md) | Describes the initialization options of the **Marquee** component. |
| [TextOptions](arkts-arkui-text-comp-textoptions-i.md) | Describes the initialization options of the **Text** component. |
| [TextOverflowOptions](arkts-arkui-text-comp-textoverflowoptions-i.md) | Defines the configuration object for text overflow behavior. |

### Enums

| Name | Description |
| --- | --- |
| [MarqueeStartPolicy](arkts-arkui-text-comp-marqueestartpolicy-e.md) | Enumerates the marquee scrolling modes. |
| [MarqueeState](arkts-arkui-text-comp-marqueestate-e.md) | Enumerates the return values of the marquee state callback. |
| [MarqueeUpdatePolicy](arkts-arkui-text-comp-marqueeupdatepolicy-e.md) | Sets the scrolling policy of the marquee after its attributes are updated. |
| [TextResponseType](arkts-arkui-text-comp-textresponsetype-e.md) | Response type of the menu. |
| [TextSpanType](arkts-arkui-text-comp-textspantype-e.md) | Provides the [span](arkts-arkui-span-comp.md) type information. |
