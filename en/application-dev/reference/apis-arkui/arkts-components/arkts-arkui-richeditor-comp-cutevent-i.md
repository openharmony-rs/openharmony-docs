# CutEvent

```TypeScript
declare interface CutEvent
```

Defines a custom cut event.

**Since:** 12

<!--Device-unnamed-declare interface CutEvent--><!--Device-unnamed-declare interface CutEvent-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## preventDefault

```TypeScript
preventDefault?: Callback<void>
```

Whether to prevent the system default cut event.

If omitted, the system default cut behavior is performed.

**Type:** [Callback](arkts-arkui-common-comp-callback-i.md)&lt;void&gt;

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-CutEvent-preventDefault?: Callback<void>--><!--Device-CutEvent-preventDefault?: Callback<void>-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full
