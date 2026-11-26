# Class (JfifMetadata)
<!--Kit: Image Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @aulight02-->
<!--Designer: @XiaoYao555-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=02cbb69d846b416c22fbfe23b7c3d4b90452b8ef translatedAt=2026-11-25T13:01:59.856Z pushedAt=2026-11-26T12:24:23.295Z nl=1 -->

JfifMetadata.

JFIF image metadata class, which is used to store image metadata.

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
| densityUnit | number | Yes | Yes | Physical unit of measurement for **Xdensity** (horizontal pixel density) and **Ydensity** (vertical pixel density). The value can be **0**, **1**, or **2**.<br>- **0** indicates no unit (pixel aspect ratio only).<br>- **1** indicates pixels per inch (DPI).<br>- **2** indicates pixels per centimeter (DPC). |
| xDensity | number | Yes  | Yes  | Pixel density in the X direction of the JFIF image.<br>The value is a positive integer.|
| yDensity | number | Yes  | Yes  | Pixel density in the Y direction of the JFIF image.<br>The value is a positive integer.|
| isProgressive | boolean | Yes  | Yes  | Whether the image uses progressive encoding, that is, the image gradually improves in clarity through multiple scans during loading. The value **true** indicates yes, and the value **false** indicates no.|
| version | number[] | Yes  | Yes  | JFIF image version.|
