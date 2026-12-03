# EmbossParam (System API)

```TypeScript
interface EmbossParam
```

Multiple light effect parameters of the emboss effect.

**Since:** 26.1.0

<!--Device-effectKit-interface EmbossParam--><!--Device-effectKit-interface EmbossParam-End-->

**System capability:** SystemCapability.Multimedia.Image.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { effectKit } from '@kit.ArkGraphics2D';
```

## dirIntensity

```TypeScript
dirIntensity: number
```

Brightness coefficient of the directional light (contour light), whose diffuse reflection result is also used to control the edge light intensity. Value range: [0.0, 2.0]; values outside the value range are clamped to the boundary value. 0.0 indicates the directional light effect disappears, and 2.0 indicates the maximum directional light brightness.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-EmbossParam-dirIntensity: double--><!--Device-EmbossParam-dirIntensity: double-End-->

**System capability:** SystemCapability.Multimedia.Image.Core

**System API:** This is a system API.

## edgeDarkIntensity

```TypeScript
edgeDarkIntensity: number
```

Edge light darkening intensity. Value range: [0.0, +∞). Negative values are treated as 0.0.0.0 indicates the edge darkening effect disappears. When set together with edgeLightIntensity, the edge facing the light is brightened by edgeLightIntensity, and the edge facing away from the light is darkened by edgeDarkIntensity. The light direction is from spotLightCenter toward the center of the image. A pixel is either brightened or darkened, not both.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-EmbossParam-edgeDarkIntensity: double--><!--Device-EmbossParam-edgeDarkIntensity: double-End-->

**System capability:** SystemCapability.Multimedia.Image.Core

**System API:** This is a system API.

## edgeLightFeatherRate

```TypeScript
edgeLightFeatherRate: number
```

Edge feathering degree. Value range: [0.0, 1.0]; values outside the value range are clamped to the boundary value. 0.0 indicates no feathering, and 1.0 indicates the entire edge light band is feathered. The edge feathering degree specifies the position within the edge light band where feathering starts: 0.0 corresponds to the end close to the image and 1.0 corresponds to the end away from the image. The edge light intensity remains unchanged from this position to the end away from the image, and gradually fades to 0.0 from this position to the end close to the image, forming a smooth transition.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-EmbossParam-edgeLightFeatherRate: double--><!--Device-EmbossParam-edgeLightFeatherRate: double-End-->

**System capability:** SystemCapability.Multimedia.Image.Core

**System API:** This is a system API.

## edgeLightIntensity

```TypeScript
edgeLightIntensity: number
```

Edge light brightening intensity. Value range: [0.0, +∞). Negative values are treated as 0.0.0.0 indicates the edge brightening effect disappears. The light direction is from spotLightCenter toward the center of the image: the edge facing the light is brightened. Pixels within the edge light band are brightened according to the light direction and the normal vector at the pixel position.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-EmbossParam-edgeLightIntensity: double--><!--Device-EmbossParam-edgeLightIntensity: double-End-->

**System capability:** SystemCapability.Multimedia.Image.Core

**System API:** This is a system API.

## edgeLightWidth

```TypeScript
edgeLightWidth: number
```

Width of the edge light band away from the image subject edge, in px. The edge light band is drawn within the range of [outlineWidth - edgeLightWidth, outlineWidth], measured outward from the image subject edge. Value range: [0.0, outlineWidth]. Values outside the value range are clamped to the boundary value. 0.0 indicates no edge light band. When the value is outlineWidth, the edge light band width equals the outline width and covers the entire outline.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-EmbossParam-edgeLightWidth: double--><!--Device-EmbossParam-edgeLightWidth: double-End-->

**System capability:** SystemCapability.Multimedia.Image.Core

**System API:** This is a system API.

## refractionRate

```TypeScript
refractionRate: number
```

Refraction rate, used to control the offset distance of refraction sampling. Value range: [0.0, 10.0]; values outside the value range are clamped to the boundary value. 0.0 indicates no refraction effect, and 10.0 indicates the maximum refraction offset.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-EmbossParam-refractionRate: double--><!--Device-EmbossParam-refractionRate: double-End-->

**System capability:** SystemCapability.Multimedia.Image.Core

**System API:** This is a system API.

## specIntensity

```TypeScript
specIntensity: number
```

Specular reflection intensity, used to simulate specular reflection on the front of the subject and form a highlight effect through brightening. Value range: [0.0, 1.0]; values outside the value range are clamped to the boundary value. 0.0 indicates the highlight effect disappears, and 1.0 indicates the maximum highlight brightness.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-EmbossParam-specIntensity: double--><!--Device-EmbossParam-specIntensity: double-End-->

**System capability:** SystemCapability.Multimedia.Image.Core

**System API:** This is a system API.

## specPow

```TypeScript
specPow: number
```

Specular sharpness of the spot light highlight on the subject surface, corresponding to the specular exponent in the Blinn-Phong model. Value range: [0.0, 1.0]; values outside the value range are clamped to the boundary value. 0.0 indicates the largest highlight area, and 1.0 indicates the smallest and sharpest highlight area. The highlight area is the region on the subject surface where the spot light's specular reflection is visible.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-EmbossParam-specPow: double--><!--Device-EmbossParam-specPow: double-End-->

**System capability:** SystemCapability.Multimedia.Image.Core

**System API:** This is a system API.

## spotLightCenter

```TypeScript
spotLightCenter: common2D.Point
```

Spot light position. The coordinate origin is at the top-left corner of the image, the positive X-axis points right, and the positive Y-axis points downward. The x and y components indicate the horizontal and vertical coordinates respectively, in px. The value is unrestricted.

**Type:** [common2D.Point](arkts-arkgraphics2d-common2d-point-i.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-EmbossParam-spotLightCenter: common2D.Point--><!--Device-EmbossParam-spotLightCenter: common2D.Point-End-->

**System capability:** SystemCapability.Multimedia.Image.Core

**System API:** This is a system API.

## spotLightIntensity

```TypeScript
spotLightIntensity: number
```

Overall brightness coefficient of the spot light, which controls both its diffuse reflection and specular intensity. Value range: [0.0, 1.0]; values outside the value range are clamped to the boundary value. 0.0 indicates the spot light effect disappears, and 1.0 indicates the maximum spot light brightness.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-EmbossParam-spotLightIntensity: double--><!--Device-EmbossParam-spotLightIntensity: double-End-->

**System capability:** SystemCapability.Multimedia.Image.Core

**System API:** This is a system API.
