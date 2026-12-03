# DialogDismissal

```TypeScript
export interface DialogDismissal
```

Provides information about the action to dismiss the dialog box.

**Since:** 26.0.1

<!--Device-unnamed-export interface DialogDismissal--><!--Device-unnamed-export interface DialogDismissal-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## Modules to Import

```TypeScript
import { dialog, DialogBaseAlignment, DialogButtonOrientation, DialogState, DialogResult, DialogDismissal, DialogBaseController, HandednessFollowMode } from '@kit.ArkUI';
```

## dismiss

```TypeScript
dismiss: VoidCallback
```

Callback for dismissing the dialog box. This API is called only when the dialog box needs to be exited.

**Type:** [VoidCallback](arkts-arkui-voidcallback-t.md)

**Since:** 26.0.1

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-DialogDismissal-dismiss: VoidCallback--><!--Device-DialogDismissal-dismiss: VoidCallback-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## reason

```TypeScript
reason: DismissReason
```

Types of reasons triggering the dialog box close action.

**Type:** [DismissReason](../arkts-components/arkts-arkui-common-comp-dismissreason-e.md)

**Since:** 26.0.1

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-DialogDismissal-reason: DismissReason--><!--Device-DialogDismissal-reason: DismissReason-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full
