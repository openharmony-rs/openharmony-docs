# AlphabetIndexer

The **AlphabetIndexer** component can be used with container components to quickly locate the display area of the container based on logical structure. It is suitable for scenarios requiring quick content location, such as contacts, city lists, and category lists.

> **NOTE:** 
> 
> - Primary indexes: letter indexes on the index bar, such as '#', 'A', 'B', 'C', etc.
> 
> - Secondary indexes: specific content list items displayed in the pop-up window, returned through the
> **onRequestPopupData** callback.
> 
> - Since API version 12, haptic feedback is enabled by default. Before using it, configure the vibration permission as described in [enableHapticFeedback](arkts-arkui-alphabetindexer-comp-attribute.md#enablehapticfeedback).

## Child Components

Not supported

## AlphabetIndexer

```TypeScript
AlphabetIndexer(options: AlphabetIndexerOptions)
```

Creates an **AlphabetIndexer** component.

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-AlphabetIndexerInterface-(options: AlphabetIndexerOptions): AlphabetIndexerAttribute--><!--Device-AlphabetIndexerInterface-(options: AlphabetIndexerOptions): AlphabetIndexerAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [AlphabetIndexerOptions](arkts-arkui-alphabetindexer-comp-alphabetindexeroptions-i.md) | Yes | Options of the **AlphabetIndexer** component. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [AlphabetIndexerAttribute](arkts-arkui-alphabetindexer-comp-attribute.md#alphabetindexerattribute) | When the [width](arkts-arkui-common-comp-commonmethod-c.md#width-1) attribute is set to **"auto"**, the width is adaptive. This means that the width will adjust according to the maximum width of the index items. |

### Interfaces

| Name | Description |
| --- | --- |
| [AlphabetIndexerOptions](arkts-arkui-alphabetindexer-comp-alphabetindexeroptions-i.md) | Defines the options of the **AlphabetIndexer** component. |

### Types

| Name | Description |
| --- | --- |
| [OnAlphabetIndexerPopupSelectCallback](arkts-arkui-alphabetindexer-comp-onalphabetindexerpopupselectcallback-t.md) | Represents the callback invoked when a secondary index item in the pop-up window is selected. |
| [OnAlphabetIndexerRequestPopupDataCallback](arkts-arkui-alphabetindexer-comp-onalphabetindexerrequestpopupdatacallback-t.md) | Represents the callback invoked when an index item is selected and [usingPopup](arkts-arkui-alphabetindexer-comp-attribute.md#usingpopup) is set to **true**. |
| [OnAlphabetIndexerSelectCallback](arkts-arkui-alphabetindexer-comp-onalphabetindexerselectcallback-t.md) | Represents the callback invoked when an index item is selected. |

### Enums

| Name | Description |
| --- | --- |
| [IndexerAlign](arkts-arkui-alphabetindexer-comp-indexeralign-e.md) | Enumerates the alignment styles of the indexer pop-up window. |
