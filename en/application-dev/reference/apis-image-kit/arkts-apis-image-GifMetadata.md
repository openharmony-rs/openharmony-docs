# Class (GifMetadata)
<!--Kit: Image Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @aulight02-->
<!--Designer: @XiaoYao555-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=02cbb69d846b416c22fbfe23b7c3d4b90452b8ef translatedAt=2026-11-25T12:58:28.790Z pushedAt=2026-11-26T12:24:23.287Z nl=1 -->

GifMetadata.

GIF image metadata class, which is used to store image metadata.

**Since**: 26.0.0

## Modules to Import

```ts
import { image } from '@kit.ImageKit';
```

## Properties

**Since**: 26.0.0

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Multimedia.Image.Core

| Name                        | Type  | Read-Only| Optional| Description                                      |
| ---------------------------- | ------ | ---- | ---- | ------------------------------------------ |
| delayTime | number | Yes  | Yes  | Frame delay of a GIF image after clamping. The clamp range is [100, 65535].<br>The unit is milliseconds.<br>The value is a positive integer.|
| unclampedDelayTime | number | Yes  | Yes  | Frame delay of a GIF image without clamping.<br>The unit is milliseconds.<br>The value is a positive integer.|
| hasGlobalColorMap | boolean | Yes  | Yes  | Whether the global color table is contained.<br>The value **true** indicates yes, and the value **false** indicates no.|
| loopCount | number | Yes  | Yes  | Number of GIF loops.<br>The value can be **0** or a positive integer. The value **0** indicates infinite looping, and another value indicates the actual number of loops.|
| disposalType | number | Yes | Yes | Disposal method of each frame of the GIF image. The value can be **0**, **1**, **2**, or **3**.<br>- **0** indicates unspecified.<br>- **1** indicates no disposal.<br>- **2** indicates restoration to the background color.<br>- **3** indicates restoration to the previous frame. |
| canvasHeight | number | Yes  | Yes  | Canvas height of a GIF image.<br>The unit is px.|
| canvasWidth | number | Yes  | Yes  | Canvas width of a GIF image.<br>The unit is px.|
