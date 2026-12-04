# PurgeableMode

```TypeScript
enum PurgeableMode
```

Purgeable memory modes requested when decoding a PixelMap.

**Since:** 26.1.0

<!--Device-image-enum PurgeableMode--><!--Device-image-enum PurgeableMode-End-->

**System capability:** SystemCapability.Multimedia.Image.ImageSource

## NONE

```TypeScript
NONE = 0
```

Do not request purgeable memory.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-PurgeableMode-NONE = 0--><!--Device-PurgeableMode-NONE = 0-End-->

**System capability:** SystemCapability.Multimedia.Image.ImageSource

## REBUILD

```TypeScript
REBUILD = 1
```

Request association with purgeable memory. PixelMap content reclaimed by the system can be restored by decoding again. Association failure does not affect successful decoding; a PixelMap not associated with purgeable memory is returned. After successful association, the purgeable memory starts with a pin count of 1. After the first use, call [unpinPurgeableMemory](arkts-image-image-pixelmap-i.md#unpinpurgeablememory) once to release this count. For association conditions and fallback behavior, see [purgeableMode](arkts-image-image-decodingoptions-i.md#purgeablemode).

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-PurgeableMode-REBUILD = 1--><!--Device-PurgeableMode-REBUILD = 1-End-->

**System capability:** SystemCapability.Multimedia.Image.ImageSource
