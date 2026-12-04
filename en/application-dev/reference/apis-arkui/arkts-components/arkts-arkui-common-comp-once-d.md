# @Once

```TypeScript
declare const Once: PropertyDecorator
```

**\@Once** is an auxiliary decorator used in [State Management V2](../../../ui/state-management/arkts-state-management-overview.md). It must be used together with [@Param](arkts-arkui-common-comp-param-d.md#param) and is applicable to scenarios where data is initialized from an external source only once without accepting subsequent synchronization changes. If **\@Once** is not used together with **\@Param**, an error will be reported during compilation when **\@Once** is used independently.

For details, see [@Once: Implementing Initialization Once](../../../ui/state-management/arkts-new-once.md).

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

**Widget capability:** This API can be used in ArkTS widgets since API version 23.

<!--Device-unnamed-declare const Once: PropertyDecorator--><!--Device-unnamed-declare const Once: PropertyDecorator-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full
