# PurgeableMode

```TypeScript
enum PurgeableMode
```

解码创建PixelMap时请求的可丢弃内存（purgeable memory）模式。

**起始版本：** 26.1.0

<!--Device-image-enum PurgeableMode--><!--Device-image-enum PurgeableMode-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

## NONE

```TypeScript
NONE = 0
```

不请求关联可回收内存（purgeable memory）。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-PurgeableMode-NONE = 0--><!--Device-PurgeableMode-NONE = 0-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

## REBUILD

```TypeScript
REBUILD = 1
```

请求关联可回收内存。PixelMap内容被系统回收后，可通过重新解码恢复。关联失败不影响解码成功，仍返回未关联可回收内存的PixelMap。关联成功后，可回收内存的Pin计数初始值为1。首次使用结束后，应调用一次[unpinPurgeableMemory](arkts-image-image-pixelmap-i.md#unpinpurgeablememory)释放该计数。关联条件和回退行为见[purgeableMode](arkts-image-image-decodingoptions-i.md#purgeablemode)。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-PurgeableMode-REBUILD = 1--><!--Device-PurgeableMode-REBUILD = 1-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource
