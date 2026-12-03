# TabsSidebarSearchableOptions

```TypeScript
declare interface TabsSidebarSearchableOptions
```

Defines the options for the searchable sidebar tab bar.

**Since:** 26.0.1

<!--Device-unnamed-declare interface TabsSidebarSearchableOptions--><!--Device-unnamed-declare interface TabsSidebarSearchableOptions-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## placeholder

```TypeScript
placeholder?: ResourceStr
```

Placeholder text displayed when the search input is empty.

**Type:** [ResourceStr](../arkts-apis/arkts-arkui-resourcestr-t.md)

**Since:** 26.0.1

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-TabsSidebarSearchableOptions-placeholder?: ResourceStr--><!--Device-TabsSidebarSearchableOptions-placeholder?: ResourceStr-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## searchCallback

```TypeScript
searchCallback?: (text: string) => void
```

Callback triggered when the search text changes.

**Type:** (text: string) =&gt; void

**Since:** 26.0.1

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-TabsSidebarSearchableOptions-searchCallback?: (text: string) => void--><!--Device-TabsSidebarSearchableOptions-searchCallback?: (text: string) => void-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## searchFilter

```TypeScript
searchFilter?: TabsSidebarSearchFilterCallback
```

Filter function to determine whether a tab should be displayed based on the search text.

**Type:** [TabsSidebarSearchFilterCallback](arkts-arkui-tabs-comp-tabssidebarsearchfiltercallback-t.md)

**Since:** 26.0.1

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-TabsSidebarSearchableOptions-searchFilter?: TabsSidebarSearchFilterCallback--><!--Device-TabsSidebarSearchableOptions-searchFilter?: TabsSidebarSearchFilterCallback-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## searchText

```TypeScript
searchText?: ResourceStr
```

Sets the text input in the search text box.

**Type:** [ResourceStr](../arkts-apis/arkts-arkui-resourcestr-t.md)

**Since:** 26.0.1

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-TabsSidebarSearchableOptions-searchText?: ResourceStr--><!--Device-TabsSidebarSearchableOptions-searchText?: ResourceStr-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full
