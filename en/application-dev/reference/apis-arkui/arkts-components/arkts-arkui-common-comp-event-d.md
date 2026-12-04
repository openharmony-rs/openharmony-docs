# @Event

```TypeScript
declare const Event: PropertyDecorator
```

**\@Event** decorates a callback function, which is used as the output of a custom component in [state management V2](../../../ui/state-management/arkts-state-management-overview.md). **\@Event** is usually used together with [@Param](arkts-arkui-common-comp-param-d.md#param). **\@Param** transfers data from a parent component to its child component. **\@Event** defines the callback for the child component to transfer messages to the parent component, which is applicable to scenarios where the parent component state change or event processing needs to be triggered in the child component.

For details, see [@Event Decorator: Standardizing Component Output](../../../ui/state-management/arkts-new-event.md).

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

**Widget capability:** This API can be used in ArkTS widgets since API version 23.

<!--Device-unnamed-declare const Event: PropertyDecorator--><!--Device-unnamed-declare const Event: PropertyDecorator-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full
