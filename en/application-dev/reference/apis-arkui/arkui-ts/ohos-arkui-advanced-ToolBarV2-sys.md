# ToolBarV2 (System API)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @song-song-song-->
<!--Designer: @fenglinbailu-->
<!--Tester: @weixin_45530366-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=d0360521bbca6399de6fe54dec39568ea0b1b40d translatedAt=2026-11-26T12:08:51.531Z pushedAt=2026-11-27T09:24:32.926Z nl=1 -->

A toolbar is used to display operation options for the content on the current page. It is suitable for scenarios where users need quick access to operations.

> **NOTE**
>
> - The APIs of this module can be used only under the stage model.
>
> - This page contains only the system APIs of this module. For details about other public APIs, see [ToolBarV2](ohos-arkui-advanced-ToolBarV2.md).

**Since:** 26.1.0

## ToolbarV2StyleOptions

Used to construct a [ToolbarV2StyleConfigs](ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleconfigs) object. This page only describes the system API fields. For details about other public fields, see [ToolbarV2StyleOptions](ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleoptions).

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name                   | Type                                            | Read-Only | Optional | Description                                                                                                                                      |
| :--------------------- | :---------------------------------------------- | :--- | :--- | :---------------------------------------------------------------------------------------------------------------------------------------- |
| systemBackgroundMaterial | [uiMaterial.Material](../arkts-apis-uimaterial.md#material)  | No   | Yes   | Toolbar background material. Setting the system style material effect affects the toolbar's backgroundColor, borderColor, borderWidth, shadow, and other visual attributes. After setting, borderColor and borderWidth do not take effect.<br />Default value: undefined.<br />When the value is undefined, the system material effect is not set. |
| systemMaterialStyle | [ToolBarV2MaterialStyle](#toolbarv2materialstyle) | No   | Yes   | System material style of the toolbar. After setting, it affects the toolbar's backgroundColor, borderColor, borderWidth, and other visual attributes, and borderColor and borderWidth do not take effect.<br />Default value: undefined.<br />When the value is undefined, the system material style is not set. When systemBackgroundMaterial and systemMaterialStyle are set simultaneously, systemBackgroundMaterial takes precedence. |

## ToolbarV2StyleConfigs

Toolbar style configuration. This page only describes the system API fields. For details about other public fields, see [ToolbarV2StyleConfigs](ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleconfigs).

**Since:** 26.1.0

**Decorator**: @ObservedV2

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

### Attributes

**Since:** 26.1.0

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**System API**: This is a system API.

**Model restriction**: This API can be used only in the stage model.

| Name                   | Type                                            | Read-Only | Optional | Description                                                                                                                                      |
| :--------------------- | :---------------------------------------------- | :--- | :--- | :---------------------------------------------------------------------------------------------------------------------------------------- |
| systemBackgroundMaterial | [uiMaterial.Material](../arkts-apis-uimaterial.md#material)  | No   | Yes   | Toolbar background material. Setting the system style material effect affects the toolbar's backgroundColor, borderColor, borderWidth, shadow, and other visual attributes. After setting, borderColor and borderWidth do not take effect.<br />Default value: undefined.<br />When the value is undefined, the system material effect is not set.<br />Decorator: @Trace |
| systemMaterialStyle | [ToolBarV2MaterialStyle](#toolbarv2materialstyle) | No   | Yes   | The toolbar simplifies the system material style. After setting, it affects the toolbar's backgroundColor, borderColor, borderWidth, and other visual attributes, and borderColor and borderWidth do not take effect.<br />Default value: undefined.<br />When the value is undefined, the system material style is not set. When systemBackgroundMaterial and systemMaterialStyle are set simultaneously, systemBackgroundMaterial takes precedence.<br />Decorator: @Trace |

## ToolBarV2MaterialStyle

Enumerates the system material styles of the toolbar.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name    | Value | Description                       |
| ------- | - | -------------------------- |
| NONE    | 0 | No system material style.           |
| DEFAULT | 1 | Default system material style configuration.   |
