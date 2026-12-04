# Filter (System API)

```TypeScript
interface Filter
```

An image effect class used to add a specified effect to the effect chain through chained calls. It is suitable for scenarios such as image filter processing, visual effect enhancement, and image beautification. Before calling the methods of Filter, you need to create a Filter instance via createEffect. After adding effects, you need to call getEffectPixelMap to obtain the processed image.

**Since:** 9

<!--Device-effectKit-interface Filter--><!--Device-effectKit-interface Filter-End-->

**System capability:** SystemCapability.Multimedia.Image.Core

## Modules to Import

```TypeScript
import { effectKit } from '@kit.ArkGraphics2D';
```

## ellipticalGradientBlur

```TypeScript
ellipticalGradientBlur(blurRadius: number, center: EllipticalMaskCenter,
      maskRadius: EllipticalMaskRadius, fractionStops: FractionStop[]): Filter
```

Adds the elliptical gradient blur effect to the filter linked list, and returns the head node of the linked list.

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-Filter-ellipticalGradientBlur(blurRadius: double, center: EllipticalMaskCenter,      maskRadius: EllipticalMaskRadius, fractionStops: FractionStop[]): Filter--><!--Device-Filter-ellipticalGradientBlur(blurRadius: double, center: EllipticalMaskCenter,      maskRadius: EllipticalMaskRadius, fractionStops: FractionStop[]): Filter-End-->

**System capability:** SystemCapability.Multimedia.Image.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| blurRadius | number | Yes | Blur radius, in pixels. The blur effect is proportional to the configured value. A larger value indicates a more obvious effect. |
| center | [EllipticalMaskCenter](arkts-arkgraphics2d-effectkit-ellipticalmaskcenter-t-sys.md) | Yes | Set the center point of the ellipse. [0, 0] represents the top-left corner of the component, and floating-point numbers are allowed. Values exceeding the boundary will be automatically truncated during implementation. |
| maskRadius | [EllipticalMaskRadius](arkts-arkgraphics2d-effectkit-ellipticalmaskradius-t-sys.md) | Yes | Set the major axis and minor axis of the ellipse. A radius of 1 is equal to the height of the component. The value range is [0, 10], and floating-point numbers are allowed. Values exceeding the boundary will be automatically truncated during implementation. |
| fractionStops | FractionStop[] | Yes | Gradient blur position and intensity array. The position values must be strictly increasing. The array length cannot be less than 2, and the maximum is 12. Both position and intensity values are between 0 and 1. Position 0 corresponds to the ellipse center, and position 1 corresponds to the ellipse boundary. Intensity 0 means no blur, while intensity 1 equals the blur effect of the input blur radius. |

**Return value:**

| Type | Description |
| --- | --- |
| [Filter](arkts-arkgraphics2d-effectkit-filter-i.md) | Final image effect. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |

<!--Del-->
**Examples**

```TypeScript
import { image } from '@kit.ImageKit';
import { effectKit } from '@kit.ArkGraphics2D';
import { common } from '@kit.AbilityKit';
// Pass in the read image data
function ImageEllipticalGradientBlur(imageBuffer: ArrayBuffer): Promise<image.PixelMap> {
  return new Promise((resolve, reject) => {
    let imageSource = image.createImageSource(imageBuffer);
    let blurRadius:number = 25;
    let fractionStops:FractionStop[] = [[0, 0.2], [0.5, 0.7]];
    let maskRadius:effectKit.EllipticalMaskRadius = [1, 1];
    let center:effectKit.EllipticalMaskCenter = [0.5, 0.5];
    imageSource.createPixelMap().then(async (pixelMap: image.PixelMap) => {
      let headFilter = effectKit.createEffect(pixelMap);
      if (headFilter != null) {
        // Add an effect identifier to the image
        headFilter.ellipticalGradientBlur(blurRadius, center, maskRadius, fractionStops);
        // Process the image according to the added effect identifier and return the processed image data
        headFilter.getEffectPixelMap(false).then(imageData => {
          resolve(imageData);
        });
      }
    });
  });
}

@Entry
@Component
struct Index {
  @State imagePixelMap: image.PixelMap | null = null;
  private imageBuffer: ArrayBuffer | undefined = undefined;
  // Read the image file from the rawfile folder. You can also change the reading method as needed, as long as the final image data is in ArrayBuffer format.
  async getFileBuffer(): Promise<ArrayBuffer | undefined> {
    try {
      const context: Context = this.getUIContext().getHostContext() as common.UIAbilityContext;
      const fileData: Uint8Array = await context.resourceManager.getRawFileContent('image.png');
      const buffer: ArrayBuffer = fileData.buffer.slice(0);
      return buffer;
    } catch (err) {
      return undefined;
    }
  }

  async aboutToAppear(): Promise<void> {
    this.imageBuffer = await this.getFileBuffer();
    if (this.imageBuffer == undefined) {
      return;
    }
    // Image processing is an asynchronous operation. You can add await for synchronization as needed, depending on whether you need to obtain the processed image data before proceeding to the next step.
    this.imagePixelMap = await ImageEllipticalGradientBlur(this.imageBuffer);
  }

  build() {
    Column() {
      Image(this.imagePixelMap)
        .width(304)
        .height(305)
    }
    .height('100%')
    .width('100%')
  }
}
```

<!--DelEnd-->

## emboss

```TypeScript
emboss(outlineWidth: number, embossParam: EmbossParam): Filter
```

Adds the emboss effect to the effect chain and returns the head node of the chain. This effect extracts the edges of non-transparent areas in the image to generate a transparent outline that presents the emboss reflection, and simulates multiple light effects including refraction, edge lighting, darkening, spot light, and directional light. It supports adjusting the outline width and the multiple light effect parameters.

> **NOTE:** 
> 
> The input image should be a cutout image containing only a single subject with a clear contour, where the
> subject area is fully opaque and the background area is fully transparent. Input images that do not meet
> this standard may produce abnormal effects.
> 
> The pixel format of the input PixelMap should be RGBA_8888, BGRA_8888, RGBA_F16, or RGBA_1010102;
> pixel formats that do not meet this standard may cause abnormal output.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-Filter-emboss(outlineWidth: double, embossParam: EmbossParam): Filter--><!--Device-Filter-emboss(outlineWidth: double, embossParam: EmbossParam): Filter-End-->

**System capability:** SystemCapability.Multimedia.Image.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| outlineWidth | number | Yes | Outline width, in px. The subject extends outward with a transparent outline of the width specified by outlineWidth, which is automatically truncated beyond the image range. Value range: [0.0, +∞). @param { EmbossParam } embossParam - Parameters of the multiple light effects of the emboss effect, including refraction, edge lighting, darkening, spot light, and directional light. @returns { Filter } Returns the Filter instance with the added effects, for further adding effects or obtaining the processed image. @syscap SystemCapability.Multimedia.Image.Core @systemapi @stagemodelonly @since 26.1.0 dynamic&static |
| embossParam | [EmbossParam](arkts-arkgraphics2d-effectkit-embossparam-i-sys.md) | Yes |  |

## halftone

```TypeScript
halftone(halftoneParam: HalftoneParam, outlineWidth?: number, shadowOptions?: ShadowOptions): Filter
```

Adds the halftone, outline, and shadow effects to the effect chain and returns the head node of the chain. This effect divides the original image into a regular grid and generates halftone dots based on the sampled color and its brightness at the center of each grid. Each grid has a white background, and the dots consist of a black inner circle and a colored ring.

> **NOTE:** 
> 
> The input image should be a cutout image containing only a single subject with a clear contour, where the
> subject area is fully opaque and the background area is fully transparent. Input images that do not meet
> this standard may produce abnormal effects.
> The pixel format of the input PixelMap should be RGBA_8888, BGRA_8888, RGBA_F16, or RGBA_1010102. Pixel
> formats that do not meet this standard will cause abnormal output.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-Filter-halftone(halftoneParam: HalftoneParam, outlineWidth?: double, shadowOptions?: ShadowOptions): Filter--><!--Device-Filter-halftone(halftoneParam: HalftoneParam, outlineWidth?: double, shadowOptions?: ShadowOptions): Filter-End-->

**System capability:** SystemCapability.Multimedia.Image.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| halftoneParam | [HalftoneParam](arkts-arkgraphics2d-effectkit-halftoneparam-i-sys.md) | Yes | Halftone configuration parameters. |
| outlineWidth | number | No | Optional. Outline width, in px. The subject extends outward with a white edge of the width specified by outlineWidth, which is automatically truncated beyond the image range. Value range: [0, +∞). Values outside the value range are clamped to the boundary value. Default value: 0.0. @param { ShadowOptions } [shadowOptions] - Optional. Shadow configuration parameters. When not specified, the default shadow configuration is used. @returns { Filter } Returns the Filter instance with the added effects, for further adding effects or obtaining the processed image. @syscap SystemCapability.Multimedia.Image.Core @systemapi @stagemodelonly @since 26.1.0 dynamic&static |
| shadowOptions | [ShadowOptions](arkts-arkgraphics2d-effectkit-shadowoptions-i-sys.md) | No |  |

## iridescence

```TypeScript
iridescence(iridescenceParam: IridescenceParam, outlineWidth?: number, shadowOptions?: ShadowOptions): Filter
```

Adds the iridescence and shadow effects to the effect chain and returns the head node of the chain. This effect generates spectrum stripes on the image based on the spectrum parameters. It supports adjusting the outline width, spectrum stripe density, spectrum direction, flow progress, and shadow configuration.

> **NOTE:** 
> 
> The input image should be a cutout image containing only a single subject with a clear contour, where the
> subject area is fully opaque and the background area is fully transparent. Input images that do
> not meet this standard may produce abnormal effects.
> 
> The pixel format of the input PixelMap should be RGBA_8888, BGRA_8888, RGBA_F16, or RGBA_1010102;
> pixel formats that do not meet this standard may cause abnormal output.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-Filter-iridescence(iridescenceParam: IridescenceParam, outlineWidth?: double, shadowOptions?: ShadowOptions): Filter--><!--Device-Filter-iridescence(iridescenceParam: IridescenceParam, outlineWidth?: double, shadowOptions?: ShadowOptions): Filter-End-->

**System capability:** SystemCapability.Multimedia.Image.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| iridescenceParam | [IridescenceParam](arkts-arkgraphics2d-effectkit-iridescenceparam-i-sys.md) | Yes | Spectrum-related parameters, used to set the spectrum stripe density, spectrum direction, and progress. |
| outlineWidth | number | No | Optional. Outline width, in px. The subject extends outward with a white edge of the width specified by outlineWidth, which is automatically truncated beyond the image range. Value range: [0.0, +∞). Default value: 0.0. @param { ShadowOptions } [shadowOptions] - Optional. Shadow configuration parameters. When not specified, the default shadow configuration is used. @returns { Filter } Returns the Filter instance with the added effects, for further adding effects or obtaining the processed image. @syscap SystemCapability.Multimedia.Image.Core @systemapi @stagemodelonly @since 26.1.0 dynamic&static |
| shadowOptions | [ShadowOptions](arkts-arkgraphics2d-effectkit-shadowoptions-i-sys.md) | No |  |

## outline

```TypeScript
outline(outlineWidth: number, shadowOptions?: ShadowOptions): Filter
```

Adds the outline and shadow effects to the effect chain and returns the head node of the chain. This effect extracts the contour of non-transparent areas in the image to generate an outline, and generates a projection based on the shadow configuration.

> **NOTE:** 
> 
> The input image should be a cutout image containing only a single subject with a clear contour, where the
> subject area is fully opaque and the background area is fully transparent. Input images that do not meet
> this standard may produce abnormal effects.
> The pixel format of the input PixelMap should be RGBA_8888, BGRA_8888, RGBA_F16, or RGBA_1010102. Pixel
> formats that do not meet this standard will cause abnormal output.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-Filter-outline(outlineWidth: double, shadowOptions?: ShadowOptions): Filter--><!--Device-Filter-outline(outlineWidth: double, shadowOptions?: ShadowOptions): Filter-End-->

**System capability:** SystemCapability.Multimedia.Image.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| outlineWidth | number | Yes | Outline width, in px. The subject extends outward with a white edge of the width specified by outlineWidth, which is automatically truncated beyond the image range. Value range: [0, +∞). Values outside the value range are clamped to the boundary value. @param { ShadowOptions } [shadowOptions] - Optional. Shadow configuration parameters. When not specified, the default shadow configuration is used. @returns { Filter } Returns the Filter instance with the added effects, for further adding effects or obtaining the processed image. @syscap SystemCapability.Multimedia.Image.Core @systemapi @stagemodelonly @since 26.1.0 dynamic&static |
| shadowOptions | [ShadowOptions](arkts-arkgraphics2d-effectkit-shadowoptions-i-sys.md) | No |  |
