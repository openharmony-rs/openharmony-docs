# ArcAlphabetIndexer

The **ArcAlphabetIndexer** is a component arranged in an arc that allows quick location by alphabetical order. It can be bound with container components to quickly locate the container display area based on logical structure, making it suitable for circular screen devices such as watches.

> **NOTE:** 
> 
> - This component can be used on phones, PCs, 2-in-1 devices, tablets, TVs, and wearables. In API version 22 and earlier versions, a compilation warning will be reported when this component is used on phones, PCs, 2-in-1devices, tablets, and TVs, but the component can still run properly.

## Child Components

Not supported

## ArcAlphabetIndexer

```TypeScript
ArcAlphabetIndexer(info: ArcAlphabetIndexerInitInfo)
```

Creates and initializes an **ArcAlphabetIndexer** component.

**Since:** 18

**Atomic service API:** This API can be used in atomic services since API version 18.

<!--Device-ArcAlphabetIndexerInterface-(info: ArcAlphabetIndexerInitInfo): ArcAlphabetIndexerAttribute--><!--Device-ArcAlphabetIndexerInterface-(info: ArcAlphabetIndexerInitInfo): ArcAlphabetIndexerAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Circle

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| info | [ArcAlphabetIndexerInitInfo](arkts-arkui-arcalphabetindexer-comp-arcalphabetindexerinitinfo-i.md) | Yes | Initialization parameters of the arc alphabet index bar, including the alphabet index string array and the initial selected item index value. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [ArcAlphabetIndexerAttribute](arkts-arkui-arcalphabetindexer-comp-attribute.md#arcalphabetindexerattribute) | In addition to the [universal attributes](arkts-arkui-common-comp.md), the following attributes are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [ArcAlphabetIndexerInitInfo](arkts-arkui-arcalphabetindexer-comp-arcalphabetindexerinitinfo-i.md) | Initialization parameters for the **ArcAlphabetIndexer** component. |

### Types

| Name | Description |
| --- | --- |
| [OnSelectCallback](arkts-arkui-arcalphabetindexer-comp-onselectcallback-t.md) | Defines the callback used in [onSelect](arkts-arkui-arcalphabetindexer-comp-attribute.md#onselect). |
