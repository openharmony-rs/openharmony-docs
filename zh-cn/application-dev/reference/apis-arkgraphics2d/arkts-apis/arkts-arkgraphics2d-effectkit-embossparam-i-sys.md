# EmbossParam（系统接口）

```TypeScript
interface EmbossParam
```

浮雕多重光效参数。

**起始版本：** 26.1.0

<!--Device-effectKit-interface EmbossParam--><!--Device-effectKit-interface EmbossParam-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { effectKit } from '@kit.ArkGraphics2D';
```

## dirIntensity

```TypeScript
dirIntensity: number
```

方向光（轮廓光）亮度系数，其漫反射结果同时用于控制边缘光强度。取值范围为[0.0, 2.0]，超出取值范围时按边界值截断。0.0表示方向光效果消失，2.0表示方向光亮度最大。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-EmbossParam-dirIntensity: double--><!--Device-EmbossParam-dirIntensity: double-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**系统接口：** 此接口为系统接口。

## edgeDarkIntensity

```TypeScript
edgeDarkIntensity: number
```

边缘光压暗强度。取值范围为[0.0, +∞)，负值按0.0处理。0.0表示边缘压暗效果消失。与edgeLightIntensity同时设置时，面朝光的边缘由edgeLightIntensity提亮，背对的边缘由edgeDarkIntensity压暗。光照方向为spotLightCenter指向图片中心的方向。同一像素只会被提亮或压暗，不会同时作用。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-EmbossParam-edgeDarkIntensity: double--><!--Device-EmbossParam-edgeDarkIntensity: double-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**系统接口：** 此接口为系统接口。

## edgeLightFeatherRate

```TypeScript
edgeLightFeatherRate: number
```

边缘羽化程度，取值范围为[0.0, 1.0]，超出取值范围时按边界值截断。0.0表示不羽化，1.0表示整个边缘光带均参与羽化。边缘羽化程度用于指定边缘光带内开始羽化的位置：0.0对应靠近图像的一端，1.0对应远离图像的一端。从该位置到远离图像的一端，边缘光强保持不变；从该位置到靠近图像的一端，边缘光强逐渐衰减至0.0，形成平滑过渡。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-EmbossParam-edgeLightFeatherRate: double--><!--Device-EmbossParam-edgeLightFeatherRate: double-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**系统接口：** 此接口为系统接口。

## edgeLightIntensity

```TypeScript
edgeLightIntensity: number
```

边缘光提亮强度。取值范围为[0.0, +∞)，负值按0.0处理。0.0表示边缘提亮效果消失。以spotLightCenter指向图片中心的方向为光照方向，面朝光的边缘提亮。根据光照方向与像素位置处的法向量，对边缘光带内的像素进行提亮。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-EmbossParam-edgeLightIntensity: double--><!--Device-EmbossParam-edgeLightIntensity: double-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**系统接口：** 此接口为系统接口。

## edgeLightWidth

```TypeScript
edgeLightWidth: number
```

边缘光带距离图像主体边缘的宽度，单位为px。边缘光带在[outlineWidth - edgeLightWidth, outlineWidth]区间内进行绘制，该区间以图像主体边缘为起点向外测量。取值范围为[0.0, outlineWidth]，超出取值范围时按边界值截断。0.0表示无边缘光带；取值为outlineWidth时，边缘光带宽度等于描边宽度，覆盖整个描边区域。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-EmbossParam-edgeLightWidth: double--><!--Device-EmbossParam-edgeLightWidth: double-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**系统接口：** 此接口为系统接口。

## refractionRate

```TypeScript
refractionRate: number
```

折射率，用于控制折射采样的偏移距离。取值范围为[0.0, 10.0]，超出取值范围时按边界值截断。0.0表示无折射效果，10.0表示折射偏移距离最大。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-EmbossParam-refractionRate: double--><!--Device-EmbossParam-refractionRate: double-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**系统接口：** 此接口为系统接口。

## specIntensity

```TypeScript
specIntensity: number
```

镜面反射强度，用于在主体正面模拟镜面反光，通过提亮形成高光效果。取值范围为[0.0, 1.0]，超出取值范围时按边界值截断。0.0表示高光效果消失，1.0表示高光亮度最大。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-EmbossParam-specIntensity: double--><!--Device-EmbossParam-specIntensity: double-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**系统接口：** 此接口为系统接口。

## specPow

```TypeScript
specPow: number
```

高光锐利度，对应Blinn-Phong模型中的高光指数。取值范围为[0.0, 1.0]，超出取值范围时按边界值截断。0.0表示高光区域最大，1.0表示高光区域最小、最锐利。高光区域指点光源在主体表面形成镜面反射的区域。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-EmbossParam-specPow: double--><!--Device-EmbossParam-specPow: double-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**系统接口：** 此接口为系统接口。

## spotLightCenter

```TypeScript
spotLightCenter: common2D.Point
```

点光源位置，坐标原点为图像左上角，x轴向右为正，y轴向下为正，x和y分量分别表示横坐标和纵坐标，单位为px，取值不限。

**类型：** [common2D.Point](arkts-arkgraphics2d-common2d-point-i.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-EmbossParam-spotLightCenter: common2D.Point--><!--Device-EmbossParam-spotLightCenter: common2D.Point-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**系统接口：** 此接口为系统接口。

## spotLightIntensity

```TypeScript
spotLightIntensity: number
```

点光源整体亮度系数，同时控制其漫反射和高光强度。取值范围为[0.0, 1.0]，超出取值范围时按边界值截断。0.0表示点光源效果消失，1.0表示点光源亮度最大。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-EmbossParam-spotLightIntensity: double--><!--Device-EmbossParam-spotLightIntensity: double-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**系统接口：** 此接口为系统接口。
