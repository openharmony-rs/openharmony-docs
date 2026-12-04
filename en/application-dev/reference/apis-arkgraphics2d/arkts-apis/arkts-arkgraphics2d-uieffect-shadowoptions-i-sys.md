# ShadowOptions (System API)

```TypeScript
interface ShadowOptions
```

Shadow configuration parameters.

**Since:** 26.1.0

<!--Device-uiEffect-interface ShadowOptions--><!--Device-uiEffect-interface ShadowOptions-End-->

**System capability:** SystemCapability.Graphics.Drawing

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { uiEffect } from '@kit.ArkGraphics2D';
```

## color

```TypeScript
color?: common2D.Color
```

Shadow color. Default value: black {red:0, green:0, blue:0, alpha:26}. The shadow opacity can be set through the Alpha channel.

**Type:** [common2D.Color](arkts-arkgraphics2d-common2d-color-i.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ShadowOptions-color?: common2D.Color--><!--Device-ShadowOptions-color?: common2D.Color-End-->

**System capability:** SystemCapability.Graphics.Drawing

**System API:** This is a system API.

## lightDirection

```TypeScript
lightDirection?: common2D.Point
```

Light direction vector, indicating the direction of shadow offset. Default value: (0, 0). Value range: (-∞, +∞). The positive X-axis direction is to the right, and the positive Y-axis direction is downward. When the vector is (0, 0), the shadow does not shift for any shadowDistance value.

**Type:** [common2D.Point](arkts-arkgraphics2d-common2d-point-i.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ShadowOptions-lightDirection?: common2D.Point--><!--Device-ShadowOptions-lightDirection?: common2D.Point-End-->

**System capability:** SystemCapability.Graphics.Drawing

**System API:** This is a system API.

## radius

```TypeScript
radius?: number
```

Shadow blur radius, in px. Value range: [0.0, +∞). Default value: 0.0. Negative values are treated as 0.0. When the value is 0.0, the shadow disappears. A larger value produces a softer shadow edge.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ShadowOptions-radius?: double--><!--Device-ShadowOptions-radius?: double-End-->

**System capability:** SystemCapability.Graphics.Drawing

**System API:** This is a system API.

## shadowDistance

```TypeScript
shadowDistance?: number
```

Shadow offset distance, in px. Value range: [0.0, +∞). Default value: 0.0. Negative values are treated as 0.0. This parameter determines the shadow offset distance, and together with lightDirection, determines the shadow coverage area. When the value is 0.0, the shadow does not shift for any lightDirection value.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ShadowOptions-shadowDistance?: double--><!--Device-ShadowOptions-shadowDistance?: double-End-->

**System capability:** SystemCapability.Graphics.Drawing

**System API:** This is a system API.
