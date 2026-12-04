# DecodingOptions

```TypeScript
interface DecodingOptions
```

Describes the image decoding options.

**Since:** 7

<!--Device-image-interface DecodingOptions--><!--Device-image-interface DecodingOptions-End-->

**System capability:** SystemCapability.Multimedia.Image.ImageSource

## Modules to Import

```TypeScript
import { image } from '@kit.ImageKit';
```

## cropAndScaleStrategy

```TypeScript
cropAndScaleStrategy?: CropAndScaleStrategy
```

If **desiredRegion** and **desiredSize** are both specified, the order of cropping and scaling is determined.

Only **SCALE_FIRST** and **CROP_FIRST** are supported.

**Type:** [CropAndScaleStrategy](arkts-image-image-cropandscalestrategy-e.md)

**Since:** 18

<!--Device-DecodingOptions-cropAndScaleStrategy?: CropAndScaleStrategy--><!--Device-DecodingOptions-cropAndScaleStrategy?: CropAndScaleStrategy-End-->

**System capability:** SystemCapability.Multimedia.Image.ImageSource

## desiredColorSpace

```TypeScript
desiredColorSpace?: colorSpaceManager.ColorSpaceManager
```

Target color space. The default value is **UNKNOWN**.

**Type:** [colorSpaceManager.ColorSpaceManager](../../apis-arkgraphics2d/arkts-apis/arkts-arkgraphics2d-colorspacemanager-colorspacemanager-i.md)

**Since:** 11

<!--Device-DecodingOptions-desiredColorSpace?: colorSpaceManager.ColorSpaceManager--><!--Device-DecodingOptions-desiredColorSpace?: colorSpaceManager.ColorSpaceManager-End-->

**System capability:** SystemCapability.Multimedia.Image.ImageSource

## desiredDynamicRange

```TypeScript
desiredDynamicRange?: DecodingDynamicRange
```

Desired dynamic range. The default value is **SDR**.

This property cannot be set for an image source created using [CreateIncrementalSource](arkts-image-image-createincrementalsource-f.md#createincrementalsource-1). By default, the image source is decoded as SDR content.

If the platform does not support HDR, the setting is invalid and the content is decoded as SDR content by default.

**Type:** [DecodingDynamicRange](arkts-image-image-decodingdynamicrange-e.md)

**Since:** 12

<!--Device-DecodingOptions-desiredDynamicRange?: DecodingDynamicRange--><!--Device-DecodingOptions-desiredDynamicRange?: DecodingDynamicRange-End-->

**System capability:** SystemCapability.Multimedia.Image.ImageSource

## desiredPixelFormat

```TypeScript
desiredPixelFormat?: PixelMapFormat
```

Pixel format for decoding. The default value is **RGBA_8888**. Only RGBA_8888, BGRA_8888, and RGB_565 are supported. RGB_565 is not supported for images with alpha channels, such as PNG, GIF, ICO, and WEBP.

**Type:** [PixelMapFormat](arkts-image-image-pixelmapformat-e.md)

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 12.

<!--Device-DecodingOptions-desiredPixelFormat?: PixelMapFormat--><!--Device-DecodingOptions-desiredPixelFormat?: PixelMapFormat-End-->

**System capability:** SystemCapability.Multimedia.Image.ImageSource

## desiredRegion

```TypeScript
desiredRegion?: Region
```

Rectangle specified by **Region** in the decoded image. When the original image is large and only a specific part of the image is required, you can set this parameter to improve performance. The default value is the original image size.

Note: If both **desiredSize** and **desiredRegion** are passed to the decoding API, you must also include **cropAndScaleStrategy** to determine whether to crop or scale first. **CROP_FIRST** is recommended.

**Type:** [Region](arkts-image-image-region-i.md)

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 12.

<!--Device-DecodingOptions-desiredRegion?: Region--><!--Device-DecodingOptions-desiredRegion?: Region-End-->

**System capability:** SystemCapability.Multimedia.Image.ImageSource

## desiredSize

```TypeScript
desiredSize?: Size
```

Expected output size. The value must be a positive integer and defaults to the original image size. If the output size is different from the original size, the output is stretched or scaled to the specified size.

Note: If both **desiredSize** and **desiredRegion** are passed to the decoding API, you must also include **cropAndScaleStrategy** to determine whether to crop or scale first. **CROP_FIRST** is recommended.

**Type:** Size

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 12.

<!--Device-DecodingOptions-desiredSize?: Size--><!--Device-DecodingOptions-desiredSize?: Size-End-->

**System capability:** SystemCapability.Multimedia.Image.ImageSource

## editable

```TypeScript
editable?: boolean
```

Whether the image is editable. **true** if editable, **false** otherwise. The default value is **false**. If this option is set to **false**, the image cannot be edited again, and operations such as writing pixels will fail.

**Type:** boolean

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 12.

<!--Device-DecodingOptions-editable?: boolean--><!--Device-DecodingOptions-editable?: boolean-End-->

**System capability:** SystemCapability.Multimedia.Image.ImageSource

## fitDensity

```TypeScript
fitDensity?: number
```

Pixel density, in ppi. The default value is **0**.

**Type:** number

**Since:** 9

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 12.

<!--Device-DecodingOptions-fitDensity?: int--><!--Device-DecodingOptions-fitDensity?: int-End-->

**System capability:** SystemCapability.Multimedia.Image.ImageSource

## index

```TypeScript
index?: number
```

Index of the image to decode. The default value is **0**, indicating the first image. If this parameter is set to N, the (N+1)th image is used. For single-frame images, the value is always **0**. For multi-frame images such as animations, the value ranges from 0 to (Number of frames – 1).

**Type:** number

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 12.

<!--Device-DecodingOptions-index?: int--><!--Device-DecodingOptions-index?: int-End-->

**System capability:** SystemCapability.Multimedia.Image.ImageSource

## purgeableMode

```TypeScript
purgeableMode?: PurgeableMode
```

Requests purgeable memory for the decoded PixelMap. The default value is [NONE](arkts-image-image-purgeablemode-e.md#none). `PurgeableMode.REBUILD` attempts association under the following conditions:
1. Association is attempted only when decoding creates a new PixelMap without requesting an existing PixelMap
as its output. PixelMaps decoded from an ImageSource created for incremental decoding are not associated, even after all input data has been supplied.

2. The decoded PixelMap must use shared memory or a DMA buffer. This option does not change how the decoder
selects the pixel memory type.

3. The size of the encoded input (the data before decoding, such as PNG or JPEG data) does not exceed 50% of
the memory actually allocated for the PixelMap.

If the association conditions are not met, purgeable support is disabled, backup creation fails, or memory association fails, the PixelMap cannot be associated with purgeable memory; decoding still succeeds and returns a PixelMap not associated with purgeable memory. Use [isPurgeable](arkts-image-image-pixelmap-i.md#ispurgeable) to check the actual result.

Allowed values refer to [PurgeableMode](arkts-image-image-purgeablemode-e.md).

After successful association, the purgeable memory starts with a pin count of 1. After the first use, call [unpinPurgeableMemory](arkts-image-image-pixelmap-i.md#unpinpurgeablememory) once to release this count. The system retains the encoded input and decoding options, but not later edits to the PixelMap content.

**Type:** [PurgeableMode](arkts-image-image-purgeablemode-e.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-DecodingOptions-purgeableMode?: PurgeableMode--><!--Device-DecodingOptions-purgeableMode?: PurgeableMode-End-->

**System capability:** SystemCapability.Multimedia.Image.ImageSource

## rotate

```TypeScript
rotate?: number
```

Rotation angle. The default value is **0**.

**Type:** number

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 12.

<!--Device-DecodingOptions-rotate?: int--><!--Device-DecodingOptions-rotate?: int-End-->

**System capability:** SystemCapability.Multimedia.Image.ImageSource

## sampleSize

```TypeScript
sampleSize?: number
```

Sampling size of the thumbnail. The default value is **1**. Currently, the value can only be **1**.

**Type:** number

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 12.

<!--Device-DecodingOptions-sampleSize?: int--><!--Device-DecodingOptions-sampleSize?: int-End-->

**System capability:** SystemCapability.Multimedia.Image.ImageSource
