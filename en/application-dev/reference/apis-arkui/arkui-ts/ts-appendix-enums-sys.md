# Enums (System API)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @zhou-chaobo-->
<!--Designer: @piggyguy-->
<!--Tester: @songyanhong-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=9c92183287fa23162e04874223c3b068eb1f8a4d translatedAt=2026-12-01T02:18:30.627Z pushedAt=2026-12-04T08:49:48.938Z nl=1 -->

>**NOTE**
>
> - The initial APIs of this module are supported since API version 11. Newly added APIs will be marked with a superscript to indicate their earliest API version.
>
> - The APIs of this module can be used only in the stage model.

## IlluminatedType

Defines the illumination types, which specify whether a component can be illuminated by a light source and the type of illumination.

**System API**: This is a system API.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name  | Value  | Description                                              |
| ------ | ---- | ------------------------------------------------------ |
| NONE | 0    | The component is not illuminated.|
| BORDER | 1    | The borders of the component can be illuminated.|
| CONTENT | 2    | The content of the component can be illuminated.|
| BORDER_CONTENT | 3    | The borders and content of the component can be illuminated.|
| BLOOM_BORDER | 4    | The borders of the component can be illuminated, with a luminous effect applied to the borders.|
| BLOOM_BORDER_CONTENT | 5    | The borders and content of the component can be illuminated, with a luminous effect applied to the borders.|

## ColorSpace<sup>20+</sup>

Enumerates color space types for specifying color rendering modes.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name   |  Value  | Description                  |
| ------  | ---- | -------------------- |
| BT2020 | 2 | BT2020 color space, which has a wider color gamut and is suitable for high-end display devices. <br/>**Model restriction:** This API can be used only in the stage model. <br/>**System API:** This is a system API. <br/>**Since:** 26.0.0. |

## EdgeLightPosition

Defines the edge light position.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**System API**: This is a system API.

| Name          | Value | Description                        |
| -------------- | --- |---------------------------- |
| TOP_LEFT       | 0   | Edge light at the top-left corner.           |
| TOP_RIGHT      | 1   | Edge light at the top-right corner.           |
| BOTTOM_LEFT    | 2   | Edge light at the bottom-left corner.           |
| BOTTOM_RIGHT   | 3   | Edge light at the bottom-right corner.           |
| TOP            | 4   | Edge light along the top side.             |
| BOTTOM         | 5   | Edge light along the bottom side.             |
| LEFT           | 6   | Edge light along the left side.             |
| RIGHT          | 7   | Edge light along the right side.             |

## DistortionMode

Enumerates distortion modes.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**System API**: This is a system API.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name    | Value| Description             |
| ------ | --- | --------------- |
| DISTORTION_AUTO | 0 | When a material of the [IMMERSIVE](../arkts-apis-uimaterial.md#immersivematerial) type is set, the distortion effect automatically takes effect based on the device computing power level and the immersive light sensing configuration in system settings. On high-computing-power devices, the effect takes effect when the immersive light sensing configuration is strong or balanced, and does not take effect when it is weak. The effect does not take effect on medium- or low-computing-power devices. |
| DISTORTION_ENABLED | 1 | The nonlinear animation effect takes effect under immersive materials. |
| DISTORTION_DISABLED | 2 | The nonlinear animation effect does not take effect under immersive materials. |


## EdgeLightMode

Enumerates edge light modes.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**System API**: This is a system API.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name    | Value| Description             |
| ------ | --- | --------------- |
| EDGELIGHT_AUTO | 0 | When the material of the [IMMERSIVE](../arkts-apis-uimaterial.md#immersivematerial) type is set, the automatic activation rules of the edge light effect vary with the component type. For components without special instructions at their APIs, the edge light effect is automatically activated based on the device computing power level and the immersive light sensing configuration in system settings: on high-computing-power devices, the edge light animation is activated when the immersive light sensing configuration is strong or balanced, and is not activated when it is weak; on medium-computing-power devices, the edge light animation is activated when the immersive light sensing configuration is strong, and is not activated when it is balanced or weak; on low-computing-power devices, the edge light effect is not activated. |
| EDGELIGHT_ENABLED | 1 | The edge light animation effect takes effect under immersive materials. |
| EDGELIGHT_DISABLED | 2 | The edge light animation effect does not take effect under immersive materials. |
