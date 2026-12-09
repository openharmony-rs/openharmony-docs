# Select (System API)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @zhanghaibo0-->
<!--Designer: @zhanghaibo0-->
<!--Tester: @lxl007-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=754f5f88fdc336862679c9775809efb63d30f2b6 translatedAt=2026-11-28T08:02:32.471Z pushedAt=2026-12-01T06:48:38.952Z nl=1 -->

The **Select** component provides a drop-down menu that allows users to select among multiple options. It is suitable for scenarios such as form input and preference settings, and can standardize selection interactions, improve operation efficiency, and reduce the misoperation rate.

> **NOTE**
>
> - The initial APIs of this module are supported since API version 8. Newly added APIs will be marked with a superscript to indicate their earliest API version.
>
> - This topic describes only the system APIs provided by the module. For details about its public APIs, see [select](./ts-basic-components-select.md).

## Attributes

In addition to the [universal attributes](ts-component-general-attributes.md), the following attributes are supported.

### menuDistortionMode

menuDistortionMode(mode: DistortionMode)

Sets the distortion animation mode for a drop-down menu with the system material. If this API is not used, the default value is **DistortionMode.DISTORTION_AUTO**.

**Since**: 26.0.0

**System API**: This is a system API.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name| Type  | Mandatory| Description          |
| ------ | ------ | ---- | -------------- |
| mode | [DistortionMode](./ts-appendix-enums-sys.md#distortionmode) | Yes | Distortion animation mode of the drop-down menu with the system material. |

### menuEdgeLightMode

menuEdgeLightMode(mode: EdgeLightMode)

Sets the edge light mode for a drop-down menu with the system material. If this API is not used, the default value is **EdgeLightMode.EDGELIGHT_DISABLED**.

**Since**: 26.0.0

**System API**: This is a system API.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name| Type  | Mandatory| Description          |
| ------ | ------ | ---- | -------------- |
| mode | [EdgeLightMode](./ts-appendix-enums-sys.md#edgelightmode) | Yes| Edge light mode of the drop-down menu with a system material.|

