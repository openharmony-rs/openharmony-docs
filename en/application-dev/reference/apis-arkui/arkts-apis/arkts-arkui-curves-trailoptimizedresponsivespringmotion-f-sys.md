# trailOptimizedResponsiveSpringMotion (System API)

## Modules to Import

```TypeScript
import { curves } from '@kit.ArkUI';
```

## trailOptimizedResponsiveSpringMotion

```TypeScript
function trailOptimizedResponsiveSpringMotion(response?: number, dampingFraction?: number, overlapDuration?: number, trail?: TrailOptimization): ICurve
```

Creates a responsive spring animation curve. It is a special case of [springMotion](arkts-arkui-curves-springmotion-f.md), with the only difference in the default values. It can be used together with **springMotion**.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-curves-function trailOptimizedResponsiveSpringMotion(response?: number, dampingFraction?: number, overlapDuration?: number, trail?: TrailOptimization): ICurve--><!--Device-curves-function trailOptimizedResponsiveSpringMotion(response?: number, dampingFraction?: number, overlapDuration?: number, trail?: TrailOptimization): ICurve-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| response | number | No | See **response** in **springMotion**. <br>Default value: **0.15** <br>Unit: second <br> Value range: (0, +∞) <br>**NOTE:** <br>If this parameter is set to a value less than or equal to 0, the default value **0.15** is used. |
| dampingFraction | number | No | See **dampingFraction** in **springMotion**. <br>Default value: **0.86** <br> Unit: second <br>Value range: [0, +∞) <br>**NOTE:** <br>A value less than 0 evaluates to the default value **0.86**. @param { number } [overlapDuration] - See **overlapDuration** in **springMotion**. <br>Default value: **0.25** <br> Unit: second <br>Value range: [0, +∞) <br>**NOTE:** <br>A value less than 0 evaluates to the default value **0.25**. <br>**ResponsiveSpringMotion** is a special case of **springMotion**, with the only difference in the default values. To apply custom settings for a spring animation, you are advised to use **springMotion**. When using **responsiveSpringMotion**, you are advised to retain the default settings. <br>The duration of the responsive spring animation depends on the **responsiveSpringMotion** parameters and the previous velocity, rather than the duration parameter in [animation](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md), [animateTo](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md), or [pageTransition](../arkts-components/arkts-arkui-pagetransitionenter-comp.md). In addition, the interpolation cannot be obtained using the **interpolate** function of the curve. @param { TrailOptimization } [trail] - Trail optimization configuration. When the animation progress reaches **progressThreshold**, the response of each frame becomes the previous frame's response multiplied by **responseDecayFactor** to accelerate convergence and optimize the trail duration. @returns { ICurve } Curve. <br>**NOTE:** <br>1. To apply custom settings for a spring animation, you are advised to use **springMotion**. When using **responsiveSpringMotion**, you are advised to retain the default settings. <br>2. The duration of the responsive spring animation depends on the **responsiveSpringMotion** parameters and the previous velocity, rather than the duration parameter in [animation](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md), [animateTo](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md), or [pageTransition](../arkts-components/arkts-arkui-pagetransitionenter-comp.md). In addition, the interpolation cannot be obtained using the [interpolate](arkts-arkui-curves-icurve-i.md#interpolate) function of the curve. @syscap SystemCapability.ArkUI.ArkUI.Full @systemapi @stagemodelonly @since 26.0.0 dynamiconly |
| overlapDuration | number | No |  |
| trail | [TrailOptimization](arkts-arkui-curves-trailoptimization-i-sys.md) | No |  |
