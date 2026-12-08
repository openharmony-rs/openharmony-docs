# Image (系统接口)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @liyujie43-->
<!--Designer: @weixin_52725220-->
<!--Tester: @xiong0104-->
<!--Adviser: @Brilliantry_Rui-->

Image为图片组件，常用于在应用中显示图片。

> **说明：**
>
> - 本模块同时支持ArkTS-Dyn、ArkTS-Sta。
>
> - 该组件从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
>
> - 当前页面仅包含本模块的系统接口，其他公开接口参见[Image](ts-basic-components-image.md)。

## 属性

### analyzerConfig<sup>11+</sup>

ArkTS-Dyn: analyzerConfig(config: ImageAnalyzerConfig)

ArkTS-Sta: analyzerConfig(config: ImageAnalyzerConfig | undefined)

设置AI分析类型，包括主体识别和文字识别功能，默认全部开启。分析类型不支持动态修改。

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**ArkTS-Dyn起始版本：** 11

**ArkTS-Sta起始版本：** 23

**参数：** 

| 参数名 | 类型                                          | 必填 | 说明         |
| ------ | --------------------------------------------- | ---- | ------------ |
| config | ArkTS-Dyn: [ImageAnalyzerConfig](ts-image-common.md#imageanalyzerconfig12)<br/>ArkTS-Sta: [ImageAnalyzerConfig](ts-image-common.md#imageanalyzerconfig12) \| undefined | 是   | AI分析类型。设置undefined时，按默认值处理。 |

### edgeAntialiasing<sup>11+</sup>

ArkTS-Dyn: edgeAntialiasing(value: number)

ArkTS-Sta: edgeAntialiasing(value: double | undefined)

设置SVG图源边缘抗锯齿效果，仅对SVG图源生效。取值范围为$(0.333, 1.333]$，有效数字保留小数点后3位。

适用于超低分辨率设备（PPI低于200的设备）的SVG图源的锯齿优化，存在一定的性能影响，请谨慎使用。

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**ArkTS-Dyn起始版本：** 11

**ArkTS-Sta起始版本：** 23

**参数：** 

| 参数名 | 类型   | 必填 | 说明                                |
| ------ | ------ | ---- | ----------------------------------- |
| value  | ArkTS-Dyn: number<br/>ArkTS-Sta: double \| undefined | 是   | SVG图源边缘抗锯齿效果。<br/>设置undefined时，按默认值处理。<br/>默认值：0.0 |

### pointLight<sup>11+</sup>

ArkTS-Dyn: pointLight(value: PointLightStyle)

ArkTS-Sta: pointLight(value: PointLightStyle | undefined)

设置点光源样式。

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**ArkTS-Dyn起始版本：** 11

**ArkTS-Sta起始版本：** 23

**参数：** 

| 参数名 | 类型                                                         | 必填 | 说明         |
| ------ | ------------------------------------------------------------ | ---- | ------------ |
| value  | ArkTS-Dyn: [PointLightStyle](ts-universal-attributes-point-light-style-sys.md#pointlightstyle)<br/>ArkTS-Sta: [PointLightStyle](ts-universal-attributes-point-light-style-sys.md#pointlightstyle) \| undefined | 是   | 点光源样式。设置undefined时，按默认值处理。 |

### enhancedImageQuality<sup>12+</sup>

ArkTS-Dyn: enhancedImageQuality(imageQuality: ResolutionQuality)

ArkTS-Sta: enhancedImageQuality(imageQuality: ResolutionQuality | undefined)

设置增强的图像解码分辨率选项。画质等级越高，解码耗时与内存占用越大，请按显示需求选择：Low 解码速度快、内存占用低，适合列表缩略图等低内存场景；Medium 平衡画质与性能；High 画质最佳但解码耗时与内存占用更高，适合全屏高清展示。

该属性不支持 SVG、[PixelMap](../../apis-image-kit/arkts-apis-image-PixelMap.md)和[DrawableDescriptor](../js-apis-arkui-drawableDescriptor.md#drawabledescriptor) 等非解码图片类型。

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**ArkTS-Dyn起始版本：** 12

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型                                    | 必填 | 说明                             |
| ------ | --------------------------------------- | ---- | -------------------------------- |
| imageQuality | ArkTS-Dyn: [ResolutionQuality](#resolutionquality12)<br/>ArkTS-Sta: [ResolutionQuality](#resolutionquality12) \| undefined | 是   | 图像解码分辨率质量。<br/>设置undefined时，按默认值处理。<br/>默认值：ResolutionQuality.Low，即默认采用低分辨率解码以降低内存占用并提升解码性能。 |

### vibrancyMode

ArkTS-Dyn: vibrancyMode(mode: VibrancyMode)

ArkTS-Sta: vibrancyMode(mode: VibrancyMode | undefined)

设置图片的提亮压暗模式。设置后，图片的显示会相应变亮或变暗，以提高在半透明材质背景下的可读性。仅在中高算力设备生效。设备的计算能力等级可通过[uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel)获取。未通过该接口设置时，默认为VibrancyMode.DISABLED。

> **说明：**
>
> 该接口与[advancedBlendMode](ts-universal-attributes-image-effect-sys.md#advancedblendmode13)、[blendMode](ts-universal-attributes-image-effect.md#blendmode11)接口冲突。

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**参数：**

| 参数名 | 类型                                    | 必填 | 说明                             |
| ------ | --------------------------------------- | ---- | -------------------------------- |
| mode  | ArkTS-Dyn: [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode)<br/>ArkTS-Sta: [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) \| undefined | 是   | 图片的提亮压暗模式。<br/>设置为undefined时，取默认值VibrancyMode.DISABLED。 |

## ResolutionQuality<sup>12+</sup>

ArkTS-Dyn: type ResolutionQuality = import('../api/@ohos.multimedia.image').default.ResolutionQuality

ArkTS-Sta: type ResolutionQuality = image.ResolutionQuality;

分辨率质量等级类型。

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**ArkTS-Dyn起始版本：** 12

**ArkTS-Sta起始版本：** 23

| 类型     | 说明       |
| ------ | ---------- |
| ArkTS-Dyn: import('../api/@ohos.multimedia.image').default.[ResolutionQuality](../../apis-image-kit/js-apis-image-sys.md#resolutionquality12)<br/>ArkTS-Sta: image.[ResolutionQuality](../../apis-image-kit/js-apis-image-sys.md#resolutionquality12) | 分辨率质量等级类型。 |