# trailOptimizedSpringMotion (System API)

## Modules to Import

```TypeScript
import { curves } from '@kit.ArkUI';
```

## trailOptimizedSpringMotion

```TypeScript
function trailOptimizedSpringMotion(response?: number, dampingFraction?: number, overlapDuration?: number, trail?: TrailOptimization): ICurve
```

Creates a spring animation curve. If multiple spring animations are applied to the same attribute of an object, each animation replaces their predecessor and inherits the velocity.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-curves-function trailOptimizedSpringMotion(response?: number, dampingFraction?: number, overlapDuration?: number, trail?: TrailOptimization): ICurve--><!--Device-curves-function trailOptimizedSpringMotion(response?: number, dampingFraction?: number, overlapDuration?: number, trail?: TrailOptimization): ICurve-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| response | number | No | Duration of one complete oscillation. <br>Default value: **0.55** <br>Unit: second <br> Value range: (0, +∞) <br>**NOTE:** <br>If this parameter is set to a value less than or equal to 0, the default value **0.55** is used. |
| dampingFraction | number | No | Damping coefficient. <br>**0**: undamped. In this case, the spring oscillates forever. <br>   > 0 and &lt; 1: underdamped. In this case, the spring overshoots the equilibrium position. <br>**1**: critically damped. <br> > 1: overdamped. In this case, the spring approaches equilibrium gradually. <br>Default value: **0.825** <br>Unit: second <br>Value range: [0, +∞) <br>**NOTE:** <br>A value less than 0 evaluates to the default value **0.825**. @param { number } [overlapDuration] - Duration for animations to overlap, in seconds. When animations overlap, the **response** values of these animations will transit smoothly over this duration if they are different. <br> Default value: **0** <br>Unit: second <br>Value range: [0, +∞) <br> **NOTE:** <br>A value less than 0 evaluates to the default value **0**. <br> The spring animation curve is physics-based. Its duration depends on the **springMotion** parameters and the previous velocity, rather than the **duration** parameter in [animation](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md), [animateTo](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md), or [pageTransition](../arkts-components/arkts-arkui-pagetransitionenter-comp.md). The time cannot be normalized. Therefore, the interpolation cannot be obtained using the **interpolate** function of the curve. @param { TrailOptimization } [trail] - Trail optimization configuration. When the animation progress reaches **progressThreshold**, the response of each frame becomes the previous frame's response multiplied by **responseDecayFactor** to accelerate convergence and optimize the trail duration. @returns { ICurve } Curve. <br>**NOTE:** <br>The spring animation curve is physics-based. Its duration depends on the **springMotion** parameters and the previous velocity, rather than the **duration** parameter in [animation](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md), [animateTo](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md), or [pageTransition](../arkts-components/arkts-arkui-pagetransitionenter-comp.md). The time cannot be normalized. Therefore, the interpolation cannot be obtained using the [interpolate](arkts-arkui-curves-icurve-i.md#interpolate) function of the curve. @syscap SystemCapability.ArkUI.ArkUI.Full @systemapi @stagemodelonly @since 26.0.0 dynamiconly |
| overlapDuration | number | No |  |
| trail | [TrailOptimization](arkts-arkui-curves-trailoptimization-i-sys.md) | No |  |
