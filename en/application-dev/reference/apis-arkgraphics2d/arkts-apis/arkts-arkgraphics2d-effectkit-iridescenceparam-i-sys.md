# IridescenceParam (System API)

```TypeScript
interface IridescenceParam
```

Spectrum-related parameters.

**Since:** 26.1.0

<!--Device-effectKit-interface IridescenceParam--><!--Device-effectKit-interface IridescenceParam-End-->

**System capability:** SystemCapability.Multimedia.Image.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { effectKit } from '@kit.ArkGraphics2D';
```

## direction

```TypeScript
direction: common2D.Point
```

Spectrum flow direction, perpendicular to the spectrum stripes. The coordinate origin is at the top-left corner of the image, the positive X-axis points right, and the positive Y-axis points downward. When the value is (0, 0), the spectrum stripes are arranged along the vertical direction.

**Type:** [common2D.Point](arkts-arkgraphics2d-common2d-point-i.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-IridescenceParam-direction: common2D.Point--><!--Device-IridescenceParam-direction: common2D.Point-End-->

**System capability:** SystemCapability.Multimedia.Image.Core

**System API:** This is a system API.

## frequency

```TypeScript
frequency: number
```

Spatial frequency of the spectrum stripes, i.e., the number of spectrum periods per 10 px along the direction. One spectrum period is the spatial length of one complete spectrum color cycle along the direction: the color changes continuously within a period and returns to the same color after one period. The period width in px is 10.0 / frequency. For example, a value of 1.0 means one period per 10 px (a 10 px period), and 0.5 means one period per 20 px. A larger value produces more periods and denser stripes. Value range: [0.0, +∞). Negative values are treated as 0.0. When the value is 0, no spectrum stripes are generated.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-IridescenceParam-frequency: double--><!--Device-IridescenceParam-frequency: double-End-->

**System capability:** SystemCapability.Multimedia.Image.Core

**System API:** This is a system API.

## progress

```TypeScript
progress: number
```

Spectrum flow progress. Value range: [0.0, 1.0]. Values outside the value range are clamped to the boundary value. As the value increases, the colors move along the direction specified by direction; when the value increases from 0.0 to 1.0, the colors move exactly one period.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-IridescenceParam-progress: double--><!--Device-IridescenceParam-progress: double-End-->

**System capability:** SystemCapability.Multimedia.Image.Core

**System API:** This is a system API.
