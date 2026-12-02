# Progress
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @Zhang-Dong-hui-->
<!--Designer: @xiangyuan6-->
<!--Tester: @jiaoaozihao-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=bf76fce28aeb3204bb6f3347753ae4a1bf29e8ba translatedAt=2026-11-28T07:51:49.250Z pushedAt=2026-11-30T11:33:11.938Z nl=1 -->

The **Progress** component represents a progress indicator that displays the progress of content loading or an operation. It supports multiple styles, such as linear, ring, circle, and capsule, and allows for custom colors, gradient effects, and animations. It is applicable to scenarios where the progress status needs to be displayed, such as file download, data loading, and task processing. With various styles and animation configurations, the progress can be quickly visualized, improving user experience.

>  **NOTE**
>
>  This component is supported since API version 7. Newly added APIs will be marked with a superscript to indicate their earliest API version.


## Child Components

Not supported

## APIs

Progress(options: ProgressOptions)

Creates a progress indicator.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters** 

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| options |  [ProgressOptions](#progressoptions)| Yes| Options of the progress indicator, which vary by progress indicator type.|

## ProgressOptions

Defines progress bar options.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name                       | Type                               | Read-Only| Optional| Description                                    |
| -------------------------- | ----------------------------------- | ---- | ---------------------------------------- | ---------------------------------------- |
| value                      | number                              | No   | No   | Current progress.<br>Default value: **0**<br>Value range: [0, total]. If a value less than 0 is set, **0** is used. If a value greater than that of **total** is set, the value of **total** is used. If an invalid value is set, the default value is used.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 9.<br>**Atomic service API**: This API can be used in atomic services since API version 11. |
| total                      | number                              | No   | Yes   | Total progress. If the value is less than 0, the value **100** is used.<br>Default value: **100**<br>Value range: (0, +∞).<br>**Widget capability**: This API can be used in ArkTS widgets since API version 9.<br>**Atomic service API**: This API can be used in atomic services since API version 11. |
| type<sup>8+</sup>          | Type   | No   | Yes   | Style of the progress indicator. **Type** inherits from [ProgressStyleMap](#progressstylemap10).<br>Default value: **ProgressType.Linear**<br>**Widget capability**: This API can be used in ArkTS widgets since API version 9.<br>**Note**: Different [ProgressType](#progresstype8) values correspond to different [style](#style8) settings. For details about the mapping, see [ProgressStyleMap](#progressstylemap10).<br>**Atomic service API**: This API can be used in atomic services since API version 11. |
| style<sup>(deprecated)</sup> | [ProgressStyle](#progressstyle) | No | Yes | Style of the progress indicator.<br>This API is supported since API version 7 and deprecated since API version 8. You are advised to use [type](#progresstype8) instead.<br>Default value: **ProgressStyle.Linear** |

## ProgressType<sup>8+</sup>

Enumerates progress indicator types.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name                    | Value| Description                                    |
| ---------------------- | - | ---------------------------------------- |
| Linear                 | 0 | Linear type. Since API version 9, the progress indicator adapts to vertical display when its height is greater than its width.  |
| Ring      | 1 | Indeterminate ring type. The ring fills up as the progress increases.                |
| Eclipse  | 2 | Eclipse type, which visualizes the progress in a way similar to the moon waxing from new to full.        |
| ScaleRing | 3 | Ring style with scales, which is similar to the clock scale style. Since API version 9, the progress indicator automatically switches to a non‑scaled ring style when the outer scales overlap.|
| Capsule   | 4 | Capsule type. At both ends, the progress indicator works in the same manner as the eclipse type. In the middle part of the capsule, the progress indicator works in the same manner as the linear type. Since API version 9, the progress indicator adapts to vertical display when its height is greater than its width. |

##  ProgressStyle

Enumerates progress indicator styles.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name       | Value| Description                                    |
| --------- | - | ---------------------------------------- |
| Linear    | 0 | Linear type. The progress indicator is filled from one end to the other along a straight line.                                    |
| Ring<sup>8+</sup>      | 1 | Indeterminate ring type. The ring fills up as the progress increases.                 |
| Eclipse   | 2 | Eclipse style, which visualizes the progress in a way similar to the moon waxing from new to full.        |
| ScaleRing<sup>8+</sup> | 3 | Ring style with scales, which is similar to the clock scale style. Since API version 9, the progress indicator automatically switches to a non‑scaled ring style when the outer scales overlap.               |
| Capsule<sup>8+</sup>   | 4 | Capsule type. At both ends, the progress indicator works in the same manner as the eclipse type. In the middle part of the capsule, the progress indicator works in the same manner as the linear type. Since API version 9, the progress indicator adapts to vertical display when its height is greater than its width. |

##  ProgressStyleMap<sup>10+</sup>

Defines the mapping between progress indicators and styles.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name                        | Type                                | Read-Only | Optional | Description                                     |
| -------------------------- | ----------------------------------- | ---- | ---- | ---------------------------------------- |
| [ProgressType.Linear] | [LinearStyleOptions](#linearstyleoptions10)&nbsp; \| &nbsp;[ProgressStyleOptions](#progressstyleoptions8)&nbsp; | No | No | Style of the linear progress bar. |
| [ProgressType.Ring] | [RingStyleOptions](#ringstyleoptions10)&nbsp; \| &nbsp;[ProgressStyleOptions](#progressstyleoptions8)&nbsp; | No | No | Style of the ring progress bar without scale. |
| [ProgressType.Eclipse] | [EclipseStyleOptions](#eclipsestyleoptions10)&nbsp;  \| &nbsp;[ProgressStyleOptions](#progressstyleoptions8)&nbsp; | No | No | Style of the eclipse progress bar. |
| [ProgressType.ScaleRing] | [ScaleRingStyleOptions](#scaleringstyleoptions10)&nbsp; \| &nbsp;[ProgressStyleOptions](#progressstyleoptions8)&nbsp; | No | No | Style of the ring progress bar with scale. |
| [ProgressType.Capsule] | [CapsuleStyleOptions](#capsulestyleoptions10)&nbsp; \| &nbsp;[ProgressStyleOptions](#progressstyleoptions8)&nbsp; | No | No | Style of the capsule progress bar. |

## Attributes

In addition to the [universal attributes](ts-component-general-attributes.md), the following attributes are supported.

> **NOTE**
>
> This component overrides the universal attribute [backgroundColor](ts-universal-attributes-background.md#backgroundcolor). When applied directly to the **Progress** component, it sets the background color of the progress indicator itself. To set the background color for the entire **Progress** component area, apply **backgroundColor** to the outer container that wraps the **Progress** component.

### value

value(value: number)

Current progress. Values less than 0 are adjusted to **0**, and values greater than the **total** value are capped at the **total** value. If an invalid value is set, the default value is used. When the **status** attribute of the ring style is set to **ProgressStatus.LOADING**, the progress value does not take effect.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters** 

| Name| Type  | Mandatory| Description        |
| ------ | ------ | ---- | ------------ |
| value  | number | Yes   | Current progress.<br>Default value: **0**<br>Value range: [0, total]. If a value less than 0 is set, **0** is used. If a value greater than that of **total** is set, the value of **total** is used. If an invalid value is set, the default value is used.<br>**Note**: When **status** of a ring progress indicator is set to **ProgressStatus.LOADING**, the progress value does not take effect. |

### color

color(value: ResourceColor | LinearGradient)

Sets the foreground color of the progress indicator.

Since API version 10, [LinearGradient](ts-basic-components-datapanel.md#lineargradient10) can be used to set a gradient color for the ring style. Setting opacity is not recommended for the ring type. If opacity is required, use [DataPanel](ts-basic-components-datapanel.md).

**LinearGradient** is supported for the **Linear** and **Capsule** types since API version 23. If this API is used in API version 22 and earlier versions, the default theme color is used.

**Widget capability**: This API can be used in ArkTS widgets since API version 9, except that **LinearGradient** is not supported.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters** 

| Name| Type                                                        | Mandatory| Description                                                        |
| ------ | ------------------------------------------------------------ | ---- | ------------------------------------------------------------ |
| value  | [ResourceColor](ts-types.md#resourcecolor) \| [LinearGradient](ts-basic-components-datapanel.md#lineargradient10) | Yes   | Foreground color of the progress indicator.<br>Since API version 10, **LinearGradient** can be used to set gradient colors for the ring style. Since API version 23, **LinearGradient** can be used to set gradient colors for the linear and capsule styles.<br>Default value:<br>- Capsule:<br>&nbsp;&nbsp;&nbsp;API version 9 or earlier: **'\#ff007dff'**<br>&nbsp;&nbsp;&nbsp;API version 10: **'\#33006cde'**<br>&nbsp;&nbsp;&nbsp;API version 11 or later: **'\#33007dff'**<br>- Ring:<br>&nbsp;&nbsp;&nbsp;API version 9 or earlier: **'\#ff007dff'**<br>&nbsp;&nbsp;&nbsp;API version 10 or later: start: **'\#ff86c1ff'**, end: **'\#ff254ff7'**<br>- Other styles: **'\#ff007dff'** |

### style<sup>8+</sup>

style(value: Style)

Sets the component style.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters** 

| Name| Type                                                        | Mandatory| Description                                                        |
| ------ | ------------------------------------------------------------ | ---- | ------------------------------------------------------------ |
| value  | Style | Yes   | Component style. **Style** inherits from [ProgressStyleMap](#progressstylemap10).<br>**Note**: Different [ProgressType](#progresstype8) values correspond to different [style](#style8) settings. For details about the mapping, see [ProgressStyleMap](#progressstylemap10).<br>- [CapsuleStyleOptions](#capsulestyleoptions10): Sets the capsule style.<br>- [RingStyleOptions](#ringstyleoptions10): Sets the ring style.<br>- [LinearStyleOptions](#linearstyleoptions10): Sets the linear style.<br>- [ScaleRingStyleOptions](#scaleringstyleoptions10): Sets the scale ring style.<br>- [EclipseStyleOptions](#eclipsestyleoptions10): Sets the eclipse style.<br>- [ProgressStyleOptions](#progressstyleoptions8): Sets only **strokeWidth**, **scaleCount**, and **scaleWidth** of a progress indicator. This parameter is valid only for the progress indicator that supports these style settings. |

### contentModifier<sup>12+</sup>
contentModifier(modifier:ContentModifier\<ProgressConfiguration\>)

Creates a content modifier.

**Atomic service API**: This API can be used in atomic services since API version 12.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**
| Name| Type  | Mandatory| Description        |
| ------ | ------ | ---- | ------------ |
| modifier | [ContentModifier](./ts-universal-attributes-content-modifier.md#contentmodifiert)<[ProgressConfiguration](#progressconfiguration12)> | Yes | Content modifier to apply to the **Progress** component.<br>**modifier**: content modifier. You need to customize a class to implement the **ContentModifier** API. |

### privacySensitive<sup>12+</sup>

privacySensitive(isPrivacySensitiveMode: Optional\<boolean\>)

Sets whether to enable privacy-sensitive mode.

>**NOTE**
>
> This API can be called in [attributeModifier](ts-universal-attributes-attribute-modifier.md#attributemodifier) since API version 20.

**Widget capability**: This API can be used in ArkTS widgets since API version 12.

**Atomic service API**: This API can be used in atomic services since API version 12.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters** 

| Name| Type                                                     | Mandatory| Description                                                 |
| ------ | --------------------------------------------------------- | ---- | ----------------------------------------------------- |
| isPrivacySensitiveMode  | [Optional](ts-universal-attributes-custom-property.md#optionalt)\<boolean\> | Yes   | Whether to enable privacy-sensitive mode, in which the progress indicator is cleared and text content is masked. **true**: enable the privacy-sensitive mode. **false**: disable the privacy-sensitive mode.<br> Default value: **false**<br>**NOTE**<br>Setting this parameter to **null** indicates that no specific privacy sensitivity is applied.<!--Del--><br>For widgets, this property must be used with [FormComponent](./ts-basic-components-formcomponent-sys.md) and the [obscured](./ts-universal-attributes-obscured.md) attribute to display privacy masking effects.<!--DelEnd--> |

## ProgressConfiguration<sup>12+</sup>

Provides progress indicator configuration. Inherits from [CommonConfiguration](ts-universal-attributes-content-modifier.md#commonconfigurationt).

**Atomic service API**: This API can be used in atomic services since API version 12.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name| Type | Read-Only| Optional|Description        |
| ------ | ------ | ------- |------------|------------|
| value  | number | No | No | Current progress. Values less than 0 are adjusted to **0**. Values greater than the value of **total** are capped at the value of **total**.<br>Default value: **0**<br>Value range: [0, total]<br>**Note**: When **status** of a ring progress indicator is set to **ProgressStatus.LOADING**, the progress value does not take effect.|
| total  | number | No | No | Total progress.<br>Value range: (0, +∞)<br>**NOTE**<br>If the value of **total** is less than or equal to 0, the value **100** is used.|

## CommonProgressStyleOptions<sup>10+</sup>

Provides common style configuration options for the progress indicator.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name         | Type                     | Read-Only| Optional| Description                                                                                       |
| ------------ | ---------------------------- | ---- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| enableSmoothEffect | boolean | No | Yes | Whether to enable the smooth effect. When this feature is enabled, the progress value transitions from the current value to the target value with a progress change animation displayed on the page. When this feature is disabled, the progress value jumps directly to the target value without any animation.<br>**true**: enable the smooth effect.<br>**false**: disable the smooth effect.<br>Default value: **true** |

## ScanEffectOptions<sup>10+</sup>

Defines the scan effect options.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name         | Type| Read-Only| Optional| Description|
| ------------- | ------- | ---- | -------- | -------- |
| enableScanEffect | boolean | No | Yes | Whether to enable the scan effect. Only the progress indicators whose [ProgressType](#progresstype8) is set to **Linear**, **Ring**, or **Capsule** are supported.<br>**true**: enable the scan effect.<br>**false**: disable the scan effect.<br>Default value: **false** |

## ProgressStyleOptions<sup>8+</sup>

Defines the progress bar style options.

Inherits from [CommonProgressStyleOptions](#commonprogressstyleoptions10).

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name         | Type                     | Read-Only| Optional| Description                                                                                       |
| ------------ | ---------------------------- | ---- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| strokeWidth  | [Length](ts-types.md#length) | No  | Yes  | Stroke width of the progress indicator. Percentage values are not supported.<br>Default value: **4.0vp**<br>Value range: a number greater than 0.<br>If the value is not within the value range or is invalid, the default value is used.|
| scaleCount   | number                       | No  | Yes  | Number of divisions on the ring-style progress indicator.<br>Default value: **120**<br>Value range: [2, min(width, height) × π/scaleWidth]. If the value is outside this range, the progress indicator is displayed in the indeterminate ring style.<br>If both **scaleCount** and **scaleWidth** use the default values and the component width or height is set to a value less than 77 vp, the progress indicator is displayed in the indeterminate ring style.                     |
| scaleWidth   | [Length](ts-types.md#length) | No  | Yes  | Scale width of the ring-style progress indicator. Percentage values are not supported.<br>Default value: **2.0vp**<br>Value range: a number greater than 0.<br>If the value is not within the value range or is invalid, the default value is used.<br>If the scale width is greater than the stroke width of the progress indicator, the default scale width is used.<br>If both **scaleCount** and **scaleWidth** use the default values and the component width or height is set to a value less than 77 vp, the progress indicator is displayed in the indeterminate ring style.      |

## CapsuleStyleOptions<sup>10+</sup>

Capsule style options.

Inherits from [ScanEffectOptions](#scaneffectoptions10) and [CommonProgressStyleOptions](#commonprogressstyleoptions10).

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name         | Type| Read-Only| Optional| Description|
| ------------- | ------- | ---- | -------- | -------- |
| borderColor | [ResourceColor](ts-types.md#resourcecolor) | No | Yes | Border color.<br>Default value:<br>API version 10: **'\#33006cde'**<br>API version 11 or later: **'\#33007dff'**<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| borderWidth | [Length](ts-types.md#length) | No | Yes | Border width.<br>Default value: **1vp**<br>Value range: a number greater than or equal to 0. Percentages are not supported.<br>If the value is not within the value range or is invalid, the default value is used.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| content | [ResourceStr](ts-types.md#resourcestr) | No | Yes | Text content, which can be customized.<br>This parameter is used when you need to display custom text on the capsule progress indicator. If this parameter is not passed, no text is displayed. (To display the percentage text, set **showDefaultPercentage** to **true**.)<br>The Resource type is supported since API version 20.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| font | [Font](ts-types.md#font) | No | Yes | Text style.<br>Default value:<br>Font size (percentage values are not supported): **12fp**<br>Other text parameters are subject to the theme values of the [Text](ts-basic-components-text.md) component.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| fontColor | [ResourceColor](ts-types.md#resourcecolor) | No | Yes | Font color.<br>Default value: **'\#ff182431'**<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| showDefaultPercentage | boolean | No | Yes | Whether to display the percentage text. After this feature is enabled, the progress percentage is displayed on the progress indicator. This property does not take effect when **content** is set.<br>**true**: The percentage text is displayed. **false**: The percentage text is not displayed.<br>Default value: **false**<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| borderRadius<sup>18+</sup> |  [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | No | Yes | Border radius. Percentage values are not supported.<br>Value range: [0, Component height/2] Default value: Component height/2<br>If an invalid value is set, the default value is used.<br>**Atomic service API**: This API can be used in atomic services since API version 18. |

## RingStyleOptions<sup>10+</sup>

Options of the ring style without scales.

Inherits from [ScanEffectOptions](#scaneffectoptions10) and [CommonProgressStyleOptions](#commonprogressstyleoptions10).

**Atomic service API**: This API can be used in atomic services since API version 11.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name          | Type                     | Read-Only| Optional| Description                                                                                       |
| ------------- | ---------------------------- | ---- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| strokeWidth   | [Length](ts-types.md#length) | No  | Yes  | Stroke width of the progress indicator.<br>Default value: **4.0vp**<br>Value range: a number greater than 0. Percentages are not supported.<br>If the value is not within the value range or is invalid, the default value is used.<br>When the width is greater than or equal to the radius, it defaults to half the radius.|
| shadow        | boolean                      | No  | Yes  | Whether to enable the shadow effect.<br>**true**: enable the shadow effect. **false**: disable the shadow effect.<br>Default value: **false**                                                             |
| status        | [ProgressStatus<sup>10+</sup>](#progressstatus10) | No | Yes | Progress state. When this parameter is set to **ProgressStatus.LOADING**, the update check animation is enabled. When the value changes from **ProgressStatus.LOADING** to **ProgressStatus.PROGRESSING**, the update check animation runs to completion and then stops.<br>Default value: **ProgressStatus.PROGRESSING**<br>**Note**: When this parameter is set to **ProgressStatus.LOADING**, the progress value setting does not take effect. For details, see the description of the [value](#value) attribute. |

## LinearStyleOptions<sup>10+</sup>

Linear style options.

Inherits from [ScanEffectOptions](#scaneffectoptions10) and [CommonProgressStyleOptions](#commonprogressstyleoptions10).

**Atomic service API**: This API can be used in atomic services since API version 11.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name          | Type                     | Read-Only| Optional| Description                                                                                       |
| ------------- | ---------------------------- | ---- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| strokeWidth   | [Length](ts-types.md#length) | No  | Yes  | Stroke width of the progress indicator.<br>Default value: **4.0vp**<br>Value range: a number greater than 0. Percentages are not supported.<br>If the value is not within the value range or is invalid, the default value is used.|
| strokeRadius   | [PX](ts-types.md#px10)    \| [VP](ts-types.md#vp10)    \| [LPX](ts-types.md#lpx10)    \| [Resource](ts-types.md#resource)| No  | Yes  | Border radius of the linear progress indicator.<br>Value range: [0, strokeWidth / 2]. Default value: **strokeWidth/2**.<br>If the value is out of the range, the default value is used.|

## ScaleRingStyleOptions<sup>10+</sup>

Options of the ring style with scales.

Inherits from [CommonProgressStyleOptions](#commonprogressstyleoptions10).

**Atomic service API**: This API can be used in atomic services since API version 11.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name         | Type                     | Read-Only| Optional| Description                                                                                       |
| ------------ | ---------------------------- | ---- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| strokeWidth  | [Length](ts-types.md#length) | No  | Yes  | Stroke width of the progress indicator.<br>Default value: **4.0vp**<br>Value range: a number greater than 0 (unit: vp). Percentages are not supported.<br>If the value is not within the value range or is invalid, the default value is used.|
| scaleCount   | number                       | No  | Yes  | Number of divisions on the ring-style progress indicator.<br>Default value: **120**<br>Value range: [2, min(width, height) × π/scaleWidth]. If the value is outside this range, the progress indicator is displayed in the indeterminate ring style.<br>If both **scaleCount** and **scaleWidth** use the default values and the component width or height is set to a value less than 77 vp, the progress indicator is displayed in the indeterminate ring style.                     |
| scaleWidth   | [Length](ts-types.md#length) | No  | Yes  | Scale width of the ring-style progress indicator. Percentage values are not supported.<br>Default value: **2.0vp**<br>Value range: a number greater than 0 (unit: vp).<br>If the scale width is greater than the stroke width of the progress indicator, the default scale width is used.<br>If both **scaleCount** and **scaleWidth** use the default values and the component width or height is set to a value less than 77 vp, the progress indicator is displayed in the indeterminate ring style.|

## EclipseStyleOptions<sup>10+</sup>

Options of the eclipse style. The eclipse style visualizes the progress in a way similar to the moon waxing from new to full.

Inherits from [CommonProgressStyleOptions](#commonprogressstyleoptions10).

**Atomic service API**: This API can be used in atomic services since API version 11.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

## ProgressStatus<sup>10+</sup>

Current state of the progress indicator.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name                   | Value    | Description     |
| ----------------------- | ---------------- | ---------------- |
| LOADING  | 'LOADING' | Loading. The update check animation is enabled. In this case, the progress value does not take effect. |
| PROGRESSING | 'PROGRESSING' | Progressing.|

## Events

The [universal events](ts-component-general-events.md) are supported.

## Example

### Example 1: Setting Progress Indicator Types

This example demonstrates how to set the progress indicator type using the input parameter **type** of [ProgressOptions](#progressoptions).

```ts
// xxx.ets
@Entry
@Component
struct ProgressExample {
  build() {
    Column({ space: 15 }) {
      Text('Linear Progress').fontSize(9).fontColor(0xCCCCCC).width('90%')
      Progress({ value: 10, type: ProgressType.Linear }).width(200)
      Progress({ value: 20, total: 150, type: ProgressType.Linear }).color(Color.Grey).value(50).width(200)


      Text('Eclipse Progress').fontSize(9).fontColor(0xCCCCCC).width('90%')
      Row({ space: 40 }) {
        Progress({ value: 10, type: ProgressType.Eclipse }).width(100)
        Progress({ value: 20, total: 150, type: ProgressType.Eclipse }).color(Color.Grey).value(50).width(100)
      }

      Text('ScaleRing Progress').fontSize(9).fontColor(0xCCCCCC).width('90%')
      Row({ space: 40 }) {
        Progress({ value: 10, type: ProgressType.ScaleRing }).width(100)
        Progress({ value: 20, total: 150, type: ProgressType.ScaleRing })
          .color(Color.Grey).value(50).width(100)
          .style({ strokeWidth: 15, scaleCount: 15, scaleWidth: 5 })
      }

      // scaleCount vs. scaleWidth
      Row({ space: 40 }) {
        Progress({ value: 20, total: 150, type: ProgressType.ScaleRing })
          .color(Color.Grey).value(50).width(100)
          .style({ strokeWidth: 20, scaleCount: 20, scaleWidth: 5 })
        Progress({ value: 20, total: 150, type: ProgressType.ScaleRing })
          .color(Color.Grey).value(50).width(100)
          .style({ strokeWidth: 20, scaleCount: 30, scaleWidth: 3 })
      }

      Text('Ring Progress').fontSize(9).fontColor(0xCCCCCC).width('90%')
      Row({ space: 40 }) {
        Progress({ value: 10, type: ProgressType.Ring }).width(100)
        Progress({ value: 20, total: 150, type: ProgressType.Ring })
          .color(Color.Grey).value(50).width(100)
          .style({ strokeWidth: 20 })
      }

      Text('Capsule Progress').fontSize(9).fontColor(0xCCCCCC).width('90%')
      Row({ space: 40 }) {
        Progress({ value: 10, type: ProgressType.Capsule }).width(100).height(50)
        Progress({ value: 20, total: 150, type: ProgressType.Capsule })
          .color(Color.Grey)
          .value(50)
          .width(100)
          .height(50)
      }
    }.width('100%').margin({ top: 30 })
  }
}
```

![progress](figures/arkts-progress.png)

### Example 2: Setting Ring Progress Indicator Attributes

This example demonstrates how to set attributes of a ring progress indicator using the **strokeWidth** and **shadow** properties in the [style](#style8) API.

```ts
// xxx.ets
@Entry
@Component
struct ProgressExample {
  private gradientColor: LinearGradient = new LinearGradient([{ color: Color.Yellow, offset: 0.5 },
    { color: Color.Orange, offset: 1.0 }]);

  build() {
    Column({ space: 15 }) {
      Text('Gradient Color').fontSize(9).fontColor(0xCCCCCC).width('90%')
      Progress({ value: 70, total: 100, type: ProgressType.Ring })
        .width(100).style({ strokeWidth: 20 })
        .color(this.gradientColor)

      Text('Shadow').fontSize(9).fontColor(0xCCCCCC).width('90%')
      Progress({ value: 70, total: 100, type: ProgressType.Ring })
        .width(120).color(Color.Orange)
        .style({ strokeWidth: 20, shadow: true })
    }.width('100%').padding({ top: 5 })
  }
}
```
![ringProgressStyleEffect](figures/arkts-ringProgressStyleEffect.png)

### Example 3: Setting the Animation for the Ring Progress Indicator

This example demonstrates how to enable or disable animations for a ring progress indicator using the **status** and **enableScanEffect** properties in the [style](#style8) API.

```ts
// xxx.ets
@Entry
@Component
struct ProgressExample {
  build() {
    Column({ space: 15 }) {
      Text('Loading Effect').fontSize(9).fontColor(0xCCCCCC).width('90%')
      Progress({ value: 0, total: 100, type: ProgressType.Ring })
        .width(100).color(Color.Blue)
        .style({ strokeWidth: 20, status: ProgressStatus.LOADING })

      Text('Scan Effect').fontSize(9).fontColor(0xCCCCCC).width('90%')
      Progress({ value: 30, total: 100, type: ProgressType.Ring })
        .width(100).color(Color.Orange)
        .style({ strokeWidth: 20, enableScanEffect: true })
    }.width('100%').padding({ top: 5 })
  }
}
```
![ringProgressAnimation](figures/arkts-ringProgressAnimation.gif)

### Example 4: Setting Capsule Progress Indicator Attributes

This example demonstrates how to set attributes for a capsule progress indicator using properties such as **borderColor**, **borderWidth**, **content**, **font**, **fontColor**, **enableScanEffect**, and **showDefaultPercentage** in the [style](#style8) API.

```ts
// xxx.ets
@Entry
@Component
struct ProgressExample {
  build() {
    Column({ space: 15 }) {
      Row({ space: 40 }) {
        Progress({ value: 100, total: 100, type: ProgressType.Capsule }).width(100).height(50)
          .style({
            borderColor: Color.Blue,
            borderWidth: 1,
            content: 'Installing...',
            font: { size: 13, style: FontStyle.Normal },
            fontColor: Color.Gray,
            enableScanEffect: false,
            showDefaultPercentage: false
          })
      }
    }.width('100%').padding({ top: 5 })
  }
}
```
![capsuleProgressStyleEffect](figures/arkts-capsuleProgressStyleEffect.png)

### Example 5: Setting the Smooth Effect

This example demonstrates how to enable or disable the smooth effect for the progress animation using the **enableSmoothEffect** property in the [style](#style8) API.

```ts
// xxx.ets
@Entry
@Component
struct Index {
  @State value: number = 0;

  build() {
    Column({ space: 10 }) {
      Text('enableSmoothEffect: true')
        .fontSize(9)
        .fontColor(0xCCCCCC)
        .width('90%')
        .margin(5)
        .margin({ top: 20 })
      Progress({ value: this.value, total: 100, type: ProgressType.Linear })
        .style({ strokeWidth: 10, enableSmoothEffect: true })

      Text('enableSmoothEffect: false').fontSize(9).fontColor(0xCCCCCC).width('90%').margin(5)
      Progress({ value: this.value, total: 100, type: ProgressType.Linear })
        .style({ strokeWidth: 10, enableSmoothEffect: false })

      Button('value +10').onClick(() => {
        this.value += 10;
      })
        .width(75)
        .height(15)
        .fontSize(9)
    }
    .width('50%')
    .height('100%')
    .margin({ left: 20 })
  }
}

```
![progressSmoothEffect](figures/arkts-progressSmoothEffect.gif)

### Example 6: Setting the Custom Content Area

This example implements a custom progress indicator using the [contentModifier](#contentmodifier12) API. This progress indicator displays a star shape with a total progress value of **3**, and the current value can be incremented or decremented through buttons. The achieved progress is filled with a custom color.

```ts
// xxx.ets
class MyProgressModifier implements ContentModifier<ProgressConfiguration> {
  color: ResourceColor = Color.White;

  constructor(color: ResourceColor) {
    this.color = color;
  }

  applyContent(): WrappedBuilder<[ProgressConfiguration]> {
    return wrapBuilder(myProgress);
  }
}

@Builder
function myProgress(config: ProgressConfiguration) {

  Column({ space: 30 }) {
    Text('Current progress: ' + config.value + '/' + config.total).fontSize(20)
    Row() {
      Flex({ justifyContent: FlexAlign.SpaceBetween }) {
        Path()
          .width('30%')
          .height('30%')
          .commands('M108 0 L141 70 L218 78.3 L162 131 L175 205 L108 170 L41.2 205 L55 131 L1 78 L75 68 L108 0 Z')
          .fill(config.enabled && config.value >= 1 ? (config.contentModifier as MyProgressModifier).color :
          Color.White)
          .stroke(Color.Black)
          .strokeWidth(3)
        Path()
          .width('30%')
          .height('30%')
          .commands('M108 0 L141 70 L218 78.3 L162 131 L175 205 L108 170 L41.2 205 L55 131 L1 78 L75 68 L108 0 Z')
          .fill(config.enabled && config.value >= 2 ? (config.contentModifier as MyProgressModifier).color :
          Color.White)
          .stroke(Color.Black)
          .strokeWidth(3)
        Path()
          .width('30%')
          .height('30%')
          .commands('M108 0 L141 70 L218 78.3 L162 131 L175 205 L108 170 L41.2 205 L55 131 L1 78 L75 68 L108 0 Z')
          .fill(config.enabled && config.value >= 3 ? (config.contentModifier as MyProgressModifier).color :
          Color.White)
          .stroke(Color.Black)
          .strokeWidth(3)
      }.width('100%')
    }
  }.margin({ bottom: 100 })
}

@Entry
@Component
struct Index {
  @State currentValue: number = 0;
  modifier = new MyProgressModifier('rgb(39, 135, 217)');

  build() {
    Column() {
      Progress({ value: this.currentValue, total: 3, type: ProgressType.Ring }).contentModifier(this.modifier)
      Button('Progress++').onClick(() => {
        if (this.currentValue < 3) {
          this.currentValue += 1;
        }
      }).width('30%')
      Button('Progress--').onClick(() => {
        if (this.currentValue > 0) {
          this.currentValue -= 1;
        }
      }).width('30%').margin('10')
    }.width('100%').height('100%')
  }
}

```
![progressCustom](figures/arkts-progressCustom.gif)

### Example 7: Securing Sensitive Information

This example illustrates how to secure sensitive information using the [privacySensitive](#privacysensitive12) attribute. Note that the display requires widget framework support.

```ts
@Entry
@Component
struct ProgressExample {
  build() {
    Row() {
      Column({ space: 15 }) {
        Progress({ value: 33, total: 100, type: ProgressType.Capsule }).width(300).height(50)
          .color(Color.Blue)
          .style({
            borderWidth: 5,
            font: { size: 13, style: FontStyle.Normal },
            enableScanEffect: false,
            showDefaultPercentage: true
          })
          .privacySensitive(true)
        Progress({ value: 33, total: 100, type: ProgressType.Capsule }).width(300).height(50)
          .color(Color.Blue)
          .style({
            borderWidth: 5,
            content: 'Installing...',
            font: { size: 13, style: FontStyle.Normal },
            enableScanEffect: false,
          })
          .privacySensitive(true)
      }
    }
  }
}
```
![progressSensitive](figures/progress-privacysensitive.gif)

### Example 8: Setting Capsule Progress Indicator Border Radius

This example demonstrates how to set the border radius of the capsule progress indicator using the input parameter **borderRadius** of [CapsuleStyleOptions](#capsulestyleoptions10).

The **borderRadius** attribute is supported since API version 18.

```ts
import { LengthMetrics } from '@kit.ArkUI';

@Entry
@Component
struct ProgressExample {
  build() {
    Column({ space: 15 }) {
      Text('Capsule Progress').fontSize(9).width('90%')
      Row({ space: 15 }) {
        Progress({ value: 30, total: 100, type: ProgressType.Capsule })
          .style({ content: 'Default radius', borderWidth: 5 })
          .width(100)
          .height(60)
      }

      Row({ space: 15 }) {
        Progress({ value: 30, total: 100, type: ProgressType.Capsule })
          .style({ content: 'Radius 20 vp', borderWidth: 5, borderRadius: LengthMetrics.vp(20) })
          .width(100)
          .height(60)
      }
    }
    .width('100%')
    .margin({ top: 30 })
  }
}

```
![capsuleProgressBorderRadius](figures/arkts-capsuleProgressBorderRadius.png)

### Example 9: Setting Attributes of Linear and Capsule Progress Indicators

This example demonstrates how to implement the gradient color of the linear progress indicator and capsule progress indicator using **LinearGradient** (available since API version 23) of the [color](#color) attribute.

```ts
// xxx.ets
@Entry
@Component
struct ProgressExample {
  private linearGradientColor: LinearGradient = new LinearGradient([{ color: "#87BDF9", offset: 0.5 },
    { color: "#3662F0", offset: 1.0 }]);
  public capsuleGradientColor: LinearGradient = new LinearGradient([{ color: "#A5A5AF", offset: 0.5 }, 
    { color: "#67666C", offset: 1.0 }]);

  build() {
    Column({ space: 15 }) {
      Text('Linear: ').fontSize(9).fontColor(0xCCCCCC).width('90%')
      Progress({ value: 70, total: 100, type: ProgressType.Linear })
        .width(100).style({ strokeWidth: 20 })
        .color(this.linearGradientColor)

      Text('Capsule: ').fontSize(9).fontColor(0xCCCCCC).width('90%')
      Progress({ value: 50, total: 100, type: ProgressType.Capsule })
        .width(120).style({ strokeWidth: 40 })
        .color(this.capsuleGradientColor)
    }.width('100%').padding({ top: 5 })
  }
}
```
![linearProgressGradient](figures/arkts-linearProgressGradient.png)
