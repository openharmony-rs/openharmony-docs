# @ohos.arkui.advanced.Dialog(Dialog)

A dialog is a modal window that temporarily displays information that requires user attention or actions that need to
 be performed, while preserving the current context.
 Users must complete the interaction before exiting this modal state.

> **NOTE**
 >
 > - If the **Dialog** component has [universal attributes](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) and [universal events](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md)
 > configured,
 > the compiler toolchain automatically generates an additional \_\_Common\_\_ node and mounts the universal
 > attributes and universal events on this node rather than the **Dialog** component itself.
 > As a result, the configured universal attributes and universal events may fail to take effect or behave as
 > intended. For this reason,
 > avoid using universal attributes and events with the **Dialog** component.

## Child Components

Not supported

## Modules to Import

```TypeScript
import { AlertDialog, ButtonOptions, ConfirmDialog, LoadingDialog, SelectDialog, TipsDialog, CustomContentDialog, PopoverDialog, PopoverOptions } from '@kit.ArkUI';
```

## Summary

### Classes

| Name | Description |
| --- | --- |
| [ButtonOptions](arkts-arkui-arkui-advanced-dialog-buttonoptions-c.md) |  |

### Structs

| Name | Description |
| --- | --- |
| [AlertDialog](arkts-arkui-arkui-advanced-dialog-alertdialog-s.md) | Defines an alert dialog box used to warn the user when triggering an irreversible operation that will have serious consequences (such as deletion, reset, cancel editing, stop, etc.). |
| [ConfirmDialog](arkts-arkui-arkui-advanced-dialog-confirmdialog-s.md) | Defines a confirmation dialog box used to provide error feedback or prompt information when an operation is not correctly executed (for example, a network error or low battery level) or when an incorrect operation is performed (for example, fingerprint enrollment). |
| [CustomContentDialog](arkts-arkui-arkui-advanced-dialog-customcontentdialog-s.md) | Displays a dialog box that contains custom content and operation area. |
| [LoadingDialog](arkts-arkui-arkui-advanced-dialog-loadingdialog-s.md) | Displays a loading dialog box to inform the user of the operation progress. |
| [PopoverDialog](arkts-arkui-arkui-advanced-dialog-popoverdialog-s.md) | Defines a follow-hand dialog box that pops up based on the position of the target component. The aforementioned **TipsDialog**, **SelectDialog**, **ConfirmDialog**, **AlertDialog**, **LoadingDialog**, and **CustomContentDialog** can all serve as the content of the dialog box. |
| [SelectDialog](arkts-arkui-arkui-advanced-dialog-selectdialog-s.md) | Displays a dialog box from which the user can select options presented in a list or grid. |
| [TipsDialog](arkts-arkui-arkui-advanced-dialog-tipsdialog-s.md) | Defines a tip dialog box used to remind users to pay attention to specific matters or perform confirmation operations. |

### Interfaces

| Name | Description |
| --- | --- |
| [PopoverOptions](arkts-arkui-arkui-advanced-dialog-popoveroptions-i.md) | Defines a set of options used to configure the popover dialog box, including its content and position. |
