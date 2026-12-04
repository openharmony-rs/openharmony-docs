# responsiveSpringMotion

## Modules to Import

```TypeScript
import { curves } from '@kit.ArkUI';
```

## responsiveSpringMotion

```TypeScript
function responsiveSpringMotion(response?: number, dampingFraction?: number, overlapDuration?: number): ICurve
```

Creates a responsive spring animation curve. It is a special case of [springMotion](arkts-arkui-curves-springmotion-f.md), with the only difference in the default values. It can be used together with **springMotion**.

**Since:** 9

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-curves-function responsiveSpringMotion(response?: number, dampingFraction?: number, overlapDuration?: number): ICurve--><!--Device-curves-function responsiveSpringMotion(response?: number, dampingFraction?: number, overlapDuration?: number): ICurve-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| response | number | No | See **response** in **springMotion**. <br>Default value: **0.15** <br>Unit: second <br>Value range: (0, +∞) <br>**NOTE:** <br>If this parameter is set to a value less than or equal to 0, the default value **0.15** is used. |
| dampingFraction | number | No | See **dampingFraction** in **springMotion**. <br>Default value: **0.86** <br>Value range: [0, +∞) <br>**NOTE:** <br>A value less than 0 evaluates to the default value **0.86**. @param { number } [overlapDuration] - See **overlapDuration** in **springMotion**. When **overlapDuration** is set to **0**, the response parameter does not undergo a smooth transition. Instead, it immediately switches to the new response value. <br>Default value: **0.25** <br>Unit: second <br>Value range: [0, +∞) <br>**NOTE:** <br>A value less than 0 evaluates to the default value **0.25**. <br>**ResponsiveSpringMotion** is a special case of **springMotion**, with the only difference in the default values. To apply custom settings for a spring animation, you are advised to use **springMotion**. When using **responsiveSpringMotion**, you are advised to retain the default settings. <br>The duration of the responsive spring animation depends on the **responsiveSpringMotion** parameters and the previous velocity, rather than the duration parameter in [animation](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md), [animateTo](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md), or [pageTransition](../arkts-components/arkts-arkui-pagetransitionenter-comp.md). In addition, the interpolation cannot be obtained using the **interpolate** function of the curve. @returns { ICurve } Curve. <br>**NOTE:** <br>1. To apply custom settings for a spring animation, you are advised to use **springMotion**. When using **responsiveSpringMotion**, you are advised to retain the default settings. <br>2. The duration of the responsive spring animation depends on the **responsiveSpringMotion** parameters and the previous velocity, rather than the duration parameter in [animation](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md), [animateTo](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md), or [pageTransition](../arkts-components/arkts-arkui-pagetransitionenter-comp.md). In addition, the interpolation cannot be obtained using the [interpolate](arkts-arkui-curves-icurve-i.md#interpolate) function of the curve. @syscap SystemCapability.ArkUI.ArkUI.Full @crossplatform<br>**Since:** 10 |
| overlapDuration | number | No |  |

**Examples**

```TypeScript
import { curves } from '@kit.ArkUI';
curves.responsiveSpringMotion(); // Create a responsive spring animation curve with default settings.
```
