# @ohos.promptAction (Prompt) (System API)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @houguobiao-->
<!--Designer: @houguobiao-->
<!--Tester: @lxl007-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=8b0ae1ebadd0e73c01da651511ff48bf8d57d682 translatedAt=2026-11-27T03:44:33.765Z pushedAt=2026-11-28T06:05:03.474Z nl=1 -->

The **promptAction** module provides APIs for creating and showing toasts, dialog boxes, and action menus. This module is applicable to scenarios where you need to display messages to users, obtain user confirmation, or provide operation options. It allows you to quickly implement pop-up interaction without the need for custom components, ensuring a consistent UI style.

> **NOTE**
>
> The initial APIs of this module are supported since API version 9. Newly added APIs will be marked with a superscript to indicate their earliest API version.
>
> This topic describes only the system APIs provided by the module. For details about its public APIs, see [@ohos.promptAction (Prompt)](js-apis-promptAction.md).

## Modules to Import

```ts
import { promptAction } from '@kit.ArkUI';
```

## ToastShowMode

Sets the display mode of a prompt. The prompt can be displayed in a window of the **TYPE_SYSTEM_TOAST** type.

**System API**: This is a system API.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name    | Value  | Description                  |
| -------- | ---- | ---------------------- |
| SYSTEM_TOP_MOST<sup>12+</sup> | 2    | The toast is displayed in a window of the **TYPE_SYSTEM_TOAST** type.<br/>**Model restriction**: This API can be used only in the stage model.|

## BaseDialogOptions<sup>11+</sup>

Defines the options of the dialog box.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name           | Type                                                        | Read-Only| Optional| Description                                                        |
| --------------- | ------------------------------------------------------------ | ---- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| distortionMode | [DistortionMode](./arkui-ts/ts-appendix-enums-sys.md#distortionmode) | No | Yes | Non-linear animation mode for a dialog box with the system material.<br>**Default value**: DistortionMode.DISTORTION_AUTO<br>**System API**: This is a system API.<br>**Since**: 26.0.0<br>**Model restriction**: This API can be used only in the stage model.|
| edgeLightMode | [EdgeLightMode](./arkui-ts/ts-appendix-enums-sys.md#edgelightmode) | No | Yes | Flowing light animation mode for a dialog box with the system material.<br>**Default value**: EdgeLightMode.EDGELIGHT_AUTO<br>**System API**: This is a system API.<br>**Since**: 26.0.0<br>**Model restriction**: This API can be used only in the stage model. |

## ActionMenuOptions

Describes the options for showing the action menu.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name                         | Type                                                        | Read-Only| Optional| Description                                                        |
| ----------------------------- | ------------------------------------------------------------ | ---- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| distortionMode | [DistortionMode](./arkui-ts/ts-appendix-enums-sys.md#distortionmode) | No | Yes | Non-linear animation mode for a dialog box with the system material.<br>**Default value**: DistortionMode.DISTORTION_AUTO<br>**System API**: This is a system API.<br>**Since**: 26.0.0<br>**Model restriction**: This API can be used only in the stage model.|
| edgeLightMode | [EdgeLightMode](./arkui-ts/ts-appendix-enums-sys.md#edgelightmode) | No | Yes | Flowing light animation mode for a dialog box with the system material.<br>**Default value**: EdgeLightMode.EDGELIGHT_AUTO<br>**System API**: This is a system API.<br>**Since**: 26.0.0<br>**Model restriction**: This API can be used only in the stage model. |

## ShowDialogOptions

Describes the options for showing the dialog box.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name                             | Type                                                        | Read-Only| Optional| Description                                                        |
| --------------------------------- | ------------------------------------------------------------ | ---- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| distortionMode | [DistortionMode](./arkui-ts/ts-appendix-enums-sys.md#distortionmode) | No | Yes | Non-linear animation mode for a dialog box with the system material.<br>**Default value**: DistortionMode.DISTORTION_AUTO<br>**System API**: This is a system API.<br>**Since**: 26.0.0<br>**Model restriction**: This API can be used only in the stage model.|
| edgeLightMode | [EdgeLightMode](./arkui-ts/ts-appendix-enums-sys.md#edgelightmode) | No | Yes | Flowing light animation mode for a dialog box with the system material.<br>**Default value**: EdgeLightMode.EDGELIGHT_AUTO<br>**System API**: This is a system API.<br>**Since**: 26.0.0<br>**Model restriction**: This API can be used only in the stage model. |

## Example

### Example 1: Setting the Immersive Material, Non-linear Deformation, and Flowing Light for a Text Dialog Box

This example shows how to use [showDialog](./js-apis-promptAction.md#showdialogoptions) to set **systemMaterial** in [ShowDialogOptions](#showdialogoptions), as well as the non-linear distortion [distortionMode](#showdialogoptions) and flowing light [edgeLightMode](#showdialogoptions), both of which are set to **AUTO** mode (which takes effect adaptively based on the device computing power level and the immersive light configuration in system settings).

Since API version 26.0.0, the **distortionMode** and **edgeLightMode** attributes are added to [ShowDialogOptions](#showdialogoptions).

```ts
import { uiMaterial } from '@kit.ArkUI';

@Entry
@Component
struct ShowDialogExample {
  build() {
    Column() {
      Button("showDialog")
        .margin(20)
        .onClick(() => {
          this.getUIContext().getPromptAction().showDialog({
            title: 'showDialog Title',
            message: 'showDialog Text',
            buttons: [
              { text: 'button1', color: '#0000ff' },
              { text: 'button2', color: '#0000ff' }
            ],
            // Set the immersive material.
            systemMaterial: new uiMaterial.ImmersiveMaterial({ style: uiMaterial.ImmersiveStyle.ULTRA_THICK }),
            // Adapt the non-linear distortion.
            distortionMode: DistortionMode.DISTORTION_AUTO,
            // Adapt the flowing light.
            edgeLightMode: EdgeLightMode.EDGELIGHT_AUTO,
          });
        })
    }
    .height('100%')
    .width('100%')
    .backgroundColor(Color.Gray)
  }
}
```

The following figure shows the strong effect on a high-computing-power device with the immersive material, non-linear distortion, and flowing light set.

![ShowDialogExample](./arkui-ts/figures/showDialog_material.gif)

The following figure shows the strong effect on a high-computing-power device without the immersive material, non-linear distortion, or flowing light set.

![ShowDialogNoExample](./arkui-ts/figures/showDialog_nomaterial.gif)

### Example 2: Setting the Immersive Material, Non-linear Deformation, and Flowing Light for an Action Menu

This example shows how to use [showActionMenu](./arkts-apis-uicontext-promptaction.md#showactionmenu11) to set **systemMaterial** in [ActionMenuOptions](#actionmenuoptions), as well as the non-linear deformation [distortionMode](#actionmenuoptions) and flowing light [edgeLightMode](#actionmenuoptions), both of which are set to **AUTO** mode (which takes effect adaptively based on the device computing power level and the immersive light configuration in system settings).

Since API version 26.0.0, the **distortionMode** and **edgeLightMode** attributes are added to [ActionMenuOptions](#actionmenuoptions).

```ts
import { uiMaterial } from '@kit.ArkUI';

@Entry
@Component
struct ShowActionMenuExample {
  build() {
    Column() {
      Button("showActionMenu")
        .margin(20)
        .onClick(() => {
          this.getUIContext().getPromptAction().showActionMenu({
            title: 'showActionMenu Title',
            buttons: [
              { text: 'button1', color: '#0000ff' },
              { text: 'button2', color: '#0000ff' },
              { text: 'button3', color: '#0000ff' }
            ],
            // Set the immersive material.
            systemMaterial: new uiMaterial.ImmersiveMaterial({ style: uiMaterial.ImmersiveStyle.ULTRA_THICK }),
            // Adapt the non-linear distortion.
            distortionMode: DistortionMode.DISTORTION_AUTO,
            // Adapt the flowing light.
            edgeLightMode: EdgeLightMode.EDGELIGHT_AUTO,
          });
        })
    }
    .height('100%')
    .width('100%')
    .backgroundColor(Color.Gray)
  }
}
```

The figure in this example shows the strong effect on a high-computing-power device with the immersive material, nonlinear deformation, and flowing light set.

![ShowActionMenuExample](./arkui-ts/figures/ActionMenu_material.gif)

The figure in this example shows the strong effect on a high-computing-power device without the immersive material, nonlinear deformation, or flowing light set.

![ShowActionMenuNoExample](./arkui-ts/figures/ActionMenu_nomaterial.gif)