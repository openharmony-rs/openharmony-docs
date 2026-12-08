# picture_native.h

## 概述

提供获取picture数据和信息的API。

**库：** libpicture.so

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**相关模块：** [Image_NativeModule](capi-image-kit-image-nativemodule.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_PictureNative_AuxiliaryPictureCopyItem](capi-image-nativemodule-oh-picturenative-auxiliarypicturecopyitem.md) | OH_PictureNative_AuxiliaryPictureCopyItem | 此结构体用于在创建PictureNative对象的深拷贝时指定辅助图的拷贝规则。描述如何将辅助图从一种类型拷贝到另一种类型。 |
| [OH_PictureNative_MetadataCopyItem](capi-image-nativemodule-oh-picturenative-metadatacopyitem.md) | OH_PictureNative_MetadataCopyItem | 此结构体用于在创建PictureNative对象的深拷贝时指定元数据的拷贝规则。描述如何将元数据从一种类型拷贝到另一种类型。 |
| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) | OH_PictureNative | Picture结构体类型，用于执行picture相关操作。<br>Picture为多图对象结构体，包含主图、辅助图和元数据。<br>主图包含图像的大部分信息，主要用于显示图像内容。<br> 辅助图用于存储与主图相关但不同的数据，展示图像更丰富的信息。<br>元数据一般用来存储关于图像文件的信息。<br>有多种方式创建OH_PictureNative，具体如下：<br>使用 [OH_PictureNative_Release](capi-picture-native-h.md#oh_picturenative_release)函数释放OH_PictureNative对象。<br>使用约束：使用OH_PictureNative对象前，需先创建对象；使用完成后，应调用 [OH_PictureNative_Release](capi-picture-native-h.md#oh_picturenative_release)释放对象。通过[OH_ImageSourceNative_CreatePicture](capi-image-source-native-h.md#oh_imagesourcenative_createpicture)或 [OH_ImageSourceNative_CreatePictureAtIndex](capi-image-source-native-h.md#oh_imagesourcenative_createpictureatindex)解码Picture时，图片源格式需支持Picture解码。通过 [OH_PictureNative_CreatePicture](capi-picture-native-h.md#oh_picturenative_createpicture)创建Picture时，mainPixelmap和picture均不能为空指针。<br>资源管理： 释放OH_ImageSourceNative对象不会自动释放已创建的OH_PictureNative对象。通过OH_PictureNative获取到的OH_PixelmapNative、 OH_AuxiliaryPictureNative和OH_PictureMetadata对象由调用方管理，使用完成后需分别调用[OH_PixelmapNative_Destroy](capi-pixelmap-native-h.md#oh_pixelmapnative_destroy)、 [OH_AuxiliaryPictureNative_Release](capi-picture-native-h.md#oh_auxiliarypicturenative_release)和[OH_PictureMetadata_Release](capi-image-common-h.md#oh_picturemetadata_release)释放。获取PixelMap、辅助图或元数据的接口返回失败时， 输出参数的内容不能在后续流程中继续使用。<br>OH_PictureNative结构体内容和操作方式如下： |
| [OH_AuxiliaryPictureNative](capi-image-nativemodule-oh-auxiliarypicturenative.md) | OH_AuxiliaryPictureNative | AuxiliaryPicture结构体类型，用于执行AuxiliaryPicture相关操作。<br>使用[OH_AuxiliaryPictureNative_Create](capi-picture-native-h.md#oh_auxiliarypicturenative_create) 函数创建OH_AuxiliaryPictureNative对象。<br>使用[OH_PictureNative_GetAuxiliaryPicture](capi-picture-native-h.md#oh_picturenative_getauxiliarypicture) 函数从OH_PictureNative对象中按辅助图类型获取OH_AuxiliaryPictureNative对象。<br>使用[OH_AuxiliaryPictureNative_Release](capi-picture-native-h.md#oh_auxiliarypicturenative_release) 函数释放OH_AuxiliaryPictureNative对象。<br>使用约束：使用OH_AuxiliaryPictureNative对象前，需先创建或获取对象；使用完成后，应调用 [OH_AuxiliaryPictureNative_Release](capi-picture-native-h.md#oh_auxiliarypicturenative_release)释放对象。通过[OH_AuxiliaryPictureNative_Create](capi-picture-native-h.md#oh_auxiliarypicturenative_create)创建对象时，data、 size和auxiliaryPicture均不能为空指针，dataLength必须大于0，type必须为当前支持的[Image_AuxiliaryPictureType](capi-picture-native-h.md#image_auxiliarypicturetype)。<br>资源管理： 释放OH_PictureNative对象不会自动释放已经获取出的OH_AuxiliaryPictureNative对象； 释放OH_AuxiliaryPictureNative对象也不会从OH_PictureNative对象中移除对应辅助图。通过[OH_AuxiliaryPictureNative_GetInfo](capi-picture-native-h.md#oh_auxiliarypicturenative_getinfo) 获取到的OH_AuxiliaryPictureInfo对象由调用方管理，使用完成后应调用[OH_AuxiliaryPictureInfo_Release](capi-picture-native-h.md#oh_auxiliarypictureinfo_release)释放。通过 [OH_AuxiliaryPictureNative_GetMetadata](capi-picture-native-h.md#oh_auxiliarypicturenative_getmetadata)获取到的OH_PictureMetadata对象由调用方管理，使用完成后应调用 [OH_PictureMetadata_Release](capi-image-common-h.md#oh_picturemetadata_release)释放。接口返回失败时，输出参数的内容不能在后续流程中继续使用。<br>OH_AuxiliaryPictureNative结构体内容和操作方式如下： |
| [OH_AuxiliaryPictureInfo](capi-image-nativemodule-oh-auxiliarypictureinfo.md) | OH_AuxiliaryPictureInfo | AuxiliaryPictureInfo结构体类型，用于执行AuxiliaryPictureInfo相关操作。<br>使用[OH_AuxiliaryPictureInfo_Create](capi-picture-native-h.md#oh_auxiliarypictureinfo_create) 函数创建OH_AuxiliaryPictureInfo对象。<br>使用[OH_AuxiliaryPictureNative_GetInfo](capi-picture-native-h.md#oh_auxiliarypicturenative_getinfo) 函数从OH_AuxiliaryPictureNative对象中获取OH_AuxiliaryPictureInfo对象。<br>使用[OH_AuxiliaryPictureInfo_Release](capi-picture-native-h.md#oh_auxiliarypictureinfo_release) 函数释放OH_AuxiliaryPictureInfo对象。<br>使用约束：使用OH_AuxiliaryPictureInfo对象前，需先创建或获取对象；使用完成后，应调用 [OH_AuxiliaryPictureInfo_Release](capi-picture-native-h.md#oh_auxiliarypictureinfo_release)释放对象。调用[OH_AuxiliaryPictureInfo_GetType](capi-picture-native-h.md#oh_auxiliarypictureinfo_gettype)、 [OH_AuxiliaryPictureInfo_GetSize](capi-picture-native-h.md#oh_auxiliarypictureinfo_getsize)、[OH_AuxiliaryPictureInfo_GetRowStride](capi-picture-native-h.md#oh_auxiliarypictureinfo_getrowstride)或 [OH_AuxiliaryPictureInfo_GetPixelFormat](capi-picture-native-h.md#oh_auxiliarypictureinfo_getpixelformat)时，输出参数不允许传入nullptr；接口返回失败时，输出参数的内容不能在后续流程中继续使用。 只有在明确辅助图实际状态与OH_AuxiliaryPictureInfo对象信息不一致或有明确业务诉求时，才需要手动设置OH_AuxiliaryPictureInfo。<br>资源管理： [OH_AuxiliaryPictureNative_GetInfo](capi-picture-native-h.md#oh_auxiliarypicturenative_getinfo)成功返回的OH_AuxiliaryPictureInfo对象由调用方管理。通过 [OH_AuxiliaryPictureNative_SetInfo](capi-picture-native-h.md#oh_auxiliarypicturenative_setinfo)设置辅助图信息时，接口会读取并保存OH_AuxiliaryPictureInfo中的信息值， 接口返回后调用方仍需自行管理该OH_AuxiliaryPictureInfo对象的生命周期。<br>OH_AuxiliaryPictureInfo结构体内容和操作方式如下： |
| [OH_ComposeOptions](capi-image-nativemodule-oh-composeoptions.md) | OH_ComposeOptions | OH_ComposeOptions是native层封装的合成HDR选项参数结构体，用于设置合成选项参数。用于指定合成HDR所用的参数，例如目标像素格式。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [Image_AuxiliaryPictureType](#image_auxiliarypicturetype) | Image_AuxiliaryPictureType | 辅助图类型。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [Image_ErrorCode OH_ComposeOptions_Create(OH_ComposeOptions \*\*options)](#oh_composeoptions_create) | 创建OH_ComposeOptions实例。 |
| [Image_ErrorCode OH_ComposeOptions_SetDesiredPixelFormat(OH_ComposeOptions \*options, PIXEL_FORMAT desiredPixelFormat)](#oh_composeoptions_setdesiredpixelformat) | 设置OH_ComposeOptions中的目标像素格式。 |
| [Image_ErrorCode OH_ComposeOptions_GetDesiredPixelFormat(OH_ComposeOptions \*options, PIXEL_FORMAT \*desiredPixelFormat)](#oh_composeoptions_getdesiredpixelformat) | 获取OH_ComposeOptions中的像素格式。 |
| [Image_ErrorCode OH_ComposeOptions_Release(OH_ComposeOptions \*options)](#oh_composeoptions_release) | 释放OH_ComposeOptions指针。 |
| [Image_ErrorCode OH_PictureNative_CreatePicture(OH_PixelmapNative \*mainPixelmap, OH_PictureNative \*\*picture)](#oh_picturenative_createpicture) | 创建OH_PictureNative指针。 |
| [Image_ErrorCode OH_PictureNative_GetMainPixelmap(OH_PictureNative \*picture, OH_PixelmapNative \*\*mainPixelmap)](#oh_picturenative_getmainpixelmap) | 获取主图的OH_PixelmapNative指针。 |
| [Image_ErrorCode OH_PictureNative_GetHdrComposedPixelmap(OH_PictureNative \*picture, OH_PixelmapNative \*\*hdrPixelmap)](#oh_picturenative_gethdrcomposedpixelmap) | 获取hdr图的OH_PixelmapNative指针。 <br>使用约束：picture和hdrPixelmap均不能为空指针。Picture不支持HDR合成时，接口会返回IMAGE_UNSUPPORTED_OPERATION。 |
| [Image_ErrorCode OH_PictureNative_GetHdrComposedPixelmapWithOptions(OH_PictureNative \*picture, OH_ComposeOptions \*options, OH_PixelmapNative \*\*hdrPixelmap)](#oh_picturenative_gethdrcomposedpixelmapwithoptions) | 通过设置合成选项OH_ComposeOptions获取HDR图的OH_PixelmapNative指针。 <br>使用约束：picture、options和hdrPixelmap均不能为空指针。Picture不支持HDR合成时，接口会返回IMAGE_UNSUPPORTED_OPERATION。 |
| [Image_ErrorCode OH_PictureNative_GetGainmapPixelmap(OH_PictureNative \*picture, OH_PixelmapNative \*\*gainmapPixelmap)](#oh_picturenative_getgainmappixelmap) | 获取增益图的OH_PixelmapNative指针。 |
| [Image_ErrorCode OH_PictureNative_SetAuxiliaryPicture(OH_PictureNative \*picture, Image_AuxiliaryPictureType type, OH_AuxiliaryPictureNative \*auxiliaryPicture)](#oh_picturenative_setauxiliarypicture) | 设置辅助图。 <br>使用约束：picture和auxiliaryPicture均不能为空指针，type必须为当前支持的辅助图类型，且必须与auxiliaryPicture对象自身的辅助图类型一致。 |
| [Image_ErrorCode OH_PictureNative_GetAuxiliaryPicture(OH_PictureNative \*picture, Image_AuxiliaryPictureType type, OH_AuxiliaryPictureNative \*\*auxiliaryPicture)](#oh_picturenative_getauxiliarypicture) | 根据类型获取辅助图。 <br>使用约束：picture和auxiliaryPicture均不能为空指针，type必须为当前支持的辅助图类型。 |
| [Image_ErrorCode OH_PictureNative_GetMetadata(OH_PictureNative \*picture, Image_MetadataType metadataType, OH_PictureMetadata \*\*metadata)](#oh_picturenative_getmetadata) | 获取主图的元数据。 <br>使用约束：picture和metadata均不能为空指针，metadataType必须为Picture允许的元数据类型；不支持的元数据类型会返回IMAGE_UNSUPPORTED_METADATA。 |
| [Image_ErrorCode OH_PictureNative_SetMetadata(OH_PictureNative \*picture, Image_MetadataType metadataType, OH_PictureMetadata \*metadata)](#oh_picturenative_setmetadata) | 设置主图的元数据。 <br>使用约束：picture和metadata均不能为空指针，metadataType必须为Picture允许的元数据类型。 |
| [Image_ErrorCode OH_PictureNative_GetAuxiliaryPictureCount(OH_PictureNative \*picture, uint32_t \*count)](#oh_picturenative_getauxiliarypicturecount) | 获取辅助图数量。 |
| [Image_ErrorCode OH_PictureNative_GetAuxiliaryPictureTypes(OH_PictureNative \*picture, Image_AuxiliaryPictureType \*auxiliaryPictureTypes, uint32_t \*count)](#oh_picturenative_getauxiliarypicturetypes) | 获取辅助图类型。 |
| [Image_ErrorCode OH_PictureNative_GetMetadataCount(OH_PictureNative \*picture, uint32_t \*count)](#oh_picturenative_getmetadatacount) | 获取Picture对象中元数据的数量。 |
| [Image_ErrorCode OH_PictureNative_GetMetadataTypes(OH_PictureNative \*picture, Image_MetadataType \*metadataTypes, uint32_t \*count)](#oh_picturenative_getmetadatatypes) | 获取Picture对象中元数据的类型。 |
| [Image_ErrorCode OH_PictureNative_RemoveAuxiliaryPicture(OH_PictureNative \*picture, Image_AuxiliaryPictureType type)](#oh_picturenative_removeauxiliarypicture) | 从Picture对象中移除辅助图。 |
| [Image_ErrorCode OH_PictureNative_RemoveMetadata(OH_PictureNative \*picture, Image_MetadataType type)](#oh_picturenative_removemetadata) | 从Picture对象中移除元数据。 |
| [Image_ErrorCode OH_PictureNative_DeepCopyWithItems(OH_PictureNative \*source, const OH_PictureNative_AuxiliaryPictureCopyItem \*auxiliaryPictureCopyItems, uint32_t auxiliaryPictureCopyCount, const OH_PictureNative_MetadataCopyItem \*metadataCopyItems, uint32_t metadataCopyCount, Image_AuxiliaryPictureType \*sourceAuxPictureAsMainPixelMap, OH_PictureNative \*\*picture)](#oh_picturenative_deepcopywithitems) | 创建PictureNative对象的深拷贝，并将指定的辅助图和元数据拷贝到指定的目标类型。 |
| [Image_ErrorCode OH_PictureNative_Release(OH_PictureNative \*picture)](#oh_picturenative_release) | 释放OH_PictureNative指针。 |
| [Image_ErrorCode OH_AuxiliaryPictureNative_Create(uint8_t \*data, size_t dataLength, Image_Size \*size, Image_AuxiliaryPictureType type, OH_AuxiliaryPictureNative \*\*auxiliaryPicture)](#oh_auxiliarypicturenative_create) | 创建OH_AuxiliaryPictureNative指针。该接口仅支持传入[PIXEL_FORMAT](capi-pixelmap-native-h.md#pixel_format)为BGRA_8888的连续像素数据，会创建出RGBA_8888的辅助图。 |
| [Image_ErrorCode OH_AuxiliaryPictureNative_WritePixels(OH_AuxiliaryPictureNative \*auxiliaryPicture, uint8_t \*source, size_t bufferSize)](#oh_auxiliarypicturenative_writepixels) | 读取缓冲区的图像像素数据，并将结果写入辅助图中。 <br>使用约束：auxiliaryPicture和source均不能为空指针，bufferSize需与待写入像素数据大小匹配。 |
| [Image_ErrorCode OH_AuxiliaryPictureNative_ReadPixels(OH_AuxiliaryPictureNative \*auxiliaryPicture, uint8_t \*destination, size_t \*bufferSize)](#oh_auxiliarypicturenative_readpixels) | 读取辅助图的像素数据，结果写入缓冲区。 <br>使用约束：auxiliaryPicture、destination和bufferSize均不能为空指针，bufferSize需表示destination可写入的缓冲区大小；接口执行成功后， bufferSize会更新为实际读取的数据大小。 |
| [Image_ErrorCode OH_AuxiliaryPictureNative_GetType(OH_AuxiliaryPictureNative \*auxiliaryPicture, Image_AuxiliaryPictureType \*type)](#oh_auxiliarypicturenative_gettype) | 获取辅助图类型。 |
| [Image_ErrorCode OH_AuxiliaryPictureNative_GetInfo(OH_AuxiliaryPictureNative \*auxiliaryPicture, OH_AuxiliaryPictureInfo \*\*info)](#oh_auxiliarypicturenative_getinfo) | 获取辅助图信息。 <br>资源管理：接口成功返回的OH_AuxiliaryPictureInfo对象由调用方管理，使用完成后应调用OH_AuxiliaryPictureInfo_Release()释放。 |
| [Image_ErrorCode OH_AuxiliaryPictureNative_SetInfo(OH_AuxiliaryPictureNative \*auxiliaryPicture, OH_AuxiliaryPictureInfo \*info)](#oh_auxiliarypicturenative_setinfo) | 设置辅助图信息。 <br>资源管理：接口会读取并保存OH_AuxiliaryPictureInfo中的信息值，接口返回后调用方仍需自行管理该OH_AuxiliaryPictureInfo对象的生命周期。 |
| [Image_ErrorCode OH_AuxiliaryPictureNative_GetMetadata(OH_AuxiliaryPictureNative \*auxiliaryPicture, Image_MetadataType metadataType, OH_PictureMetadata \*\*metadata)](#oh_auxiliarypicturenative_getmetadata) | 获取辅助图的元数据。 |
| [Image_ErrorCode OH_AuxiliaryPictureNative_SetMetadata(OH_AuxiliaryPictureNative \*auxiliaryPicture, Image_MetadataType metadataType, OH_PictureMetadata \*metadata)](#oh_auxiliarypicturenative_setmetadata) | 设置辅助图的元数据。 |
| [Image_ErrorCode OH_AuxiliaryPictureNative_AcquirePixelmap(OH_AuxiliaryPictureNative \*auxiliaryPicture, OH_PixelmapNative \*\*pixelmap)](#oh_auxiliarypicturenative_acquirepixelmap) | 获取辅助图的OH_PixelmapNative对象。 |
| [Image_ErrorCode OH_AuxiliaryPictureNative_Release(OH_AuxiliaryPictureNative \*picture)](#oh_auxiliarypicturenative_release) | 释放OH_AuxiliaryPictureNative指针。 |
| [Image_ErrorCode OH_AuxiliaryPictureInfo_Create(OH_AuxiliaryPictureInfo \*\*info)](#oh_auxiliarypictureinfo_create) | 创建一个OH_AuxiliaryPictureInfo对象。 |
| [Image_ErrorCode OH_AuxiliaryPictureInfo_GetType(OH_AuxiliaryPictureInfo \*info, Image_AuxiliaryPictureType \*type)](#oh_auxiliarypictureinfo_gettype) | 获取OH_AuxiliaryPictureInfo中的辅助图类型。 |
| [Image_ErrorCode OH_AuxiliaryPictureInfo_SetType(OH_AuxiliaryPictureInfo \*info, Image_AuxiliaryPictureType type)](#oh_auxiliarypictureinfo_settype) | 设置OH_AuxiliaryPictureInfo中的辅助图类型。 |
| [Image_ErrorCode OH_AuxiliaryPictureInfo_GetSize(OH_AuxiliaryPictureInfo \*info, Image_Size \*size)](#oh_auxiliarypictureinfo_getsize) | 获取OH_AuxiliaryPictureInfo中的图片尺寸。 |
| [Image_ErrorCode OH_AuxiliaryPictureInfo_SetSize(OH_AuxiliaryPictureInfo \*info, Image_Size \*size)](#oh_auxiliarypictureinfo_setsize) | Sets the image size in **OH_AuxiliaryPictureInfo**. |
| [Image_ErrorCode OH_AuxiliaryPictureInfo_GetRowStride(OH_AuxiliaryPictureInfo \*info, uint32_t \*rowStride)](#oh_auxiliarypictureinfo_getrowstride) | 获取OH_AuxiliaryPictureInfo中的行跨距。 |
| [Image_ErrorCode OH_AuxiliaryPictureInfo_SetRowStride(OH_AuxiliaryPictureInfo \*info, uint32_t rowStride)](#oh_auxiliarypictureinfo_setrowstride) | 设置OH_AuxiliaryPictureInfo中的行跨距。 |
| [Image_ErrorCode OH_AuxiliaryPictureInfo_GetPixelFormat(OH_AuxiliaryPictureInfo \*info, PIXEL_FORMAT \*pixelFormat)](#oh_auxiliarypictureinfo_getpixelformat) | 获取OH_AuxiliaryPictureInfo中的像素格式。 |
| [Image_ErrorCode OH_AuxiliaryPictureInfo_SetPixelFormat(OH_AuxiliaryPictureInfo \*info, PIXEL_FORMAT pixelFormat)](#oh_auxiliarypictureinfo_setpixelformat) | 设置OH_AuxiliaryPictureInfo中的像素格式。 |
| [Image_ErrorCode OH_AuxiliaryPictureInfo_Release(OH_AuxiliaryPictureInfo \*info)](#oh_auxiliarypictureinfo_release) | 释放OH_AuxiliaryPictureInfo指针。 |

## 枚举类型说明

### Image_AuxiliaryPictureType

```c
enum Image_AuxiliaryPictureType
```

**描述：**

辅助图类型。

<!--Device-enum Image_AuxiliaryPictureType--><!--Device-enum Image_AuxiliaryPictureType-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

| 枚举项 | 描述 |
| -- | -- |
| AUXILIARY_PICTURE_TYPE_GAINMAP = 1 | 增益图，代表了一种增强SDR图像以产生具有可变显示调整能力的HDR图像的机制。它是一组描述如何应用gainmap元数据的组合。<br><!--Device-AUXILIARY_PICTURE_TYPE_GAINMAP = 1--><!--Device-AUXILIARY_PICTURE_TYPE_GAINMAP = 1-End--> |
| AUXILIARY_PICTURE_TYPE_DEPTH_MAP = 2 | 深度图，储存图像的深度数据，通过捕捉每个像素与摄像机之间的距离，提供场景的三维结构信息，通常用于3D重建和场景理解。<br><!--Device-AUXILIARY_PICTURE_TYPE_DEPTH_MAP = 2--><!--Device-AUXILIARY_PICTURE_TYPE_DEPTH_MAP = 2-End--> |
| AUXILIARY_PICTURE_TYPE_UNREFOCUS_MAP = 3 | 人像未对焦的原图，提供了一种在人像拍摄中突出背景模糊效果的方式，能够帮助用户在后期处理中选择焦点区域，增加创作自由度。<br><!--Device-AUXILIARY_PICTURE_TYPE_UNREFOCUS_MAP = 3--><!--Device-AUXILIARY_PICTURE_TYPE_UNREFOCUS_MAP = 3-End--> |
| AUXILIARY_PICTURE_TYPE_LINEAR_MAP = 4 | 线性图，用于提供额外的数据视角或补充信息，通常用于视觉效果的增强，它可以包含场景中光照、颜色或其他视觉元素的线性表示。<br><!--Device-AUXILIARY_PICTURE_TYPE_LINEAR_MAP = 4--><!--Device-AUXILIARY_PICTURE_TYPE_LINEAR_MAP = 4-End--> |
| AUXILIARY_PICTURE_TYPE_FRAGMENT_MAP = 5 | 水印裁剪图，表示在原图中被水印覆盖的区域，该图像用于修复或移除水印影响，恢复图像的完整性和可视性。<br><!--Device-AUXILIARY_PICTURE_TYPE_FRAGMENT_MAP = 5--><!--Device-AUXILIARY_PICTURE_TYPE_FRAGMENT_MAP = 5-End--> |
| OH_IMAGE_NATIVEMODULE_AUXILIARY_PICTURE_TYPE_OXY_MAP = 11 | 血氧图<br>**起始版本：** 26.0.1<br><!--Device-OH_IMAGE_NATIVEMODULE_AUXILIARY_PICTURE_TYPE_OXY_MAP = 11--><!--Device-OH_IMAGE_NATIVEMODULE_AUXILIARY_PICTURE_TYPE_OXY_MAP = 11-End--> |
| OH_IMAGE_NATIVEMODULE_AUXILIARY_PICTURE_TYPE_MEL_MAP = 12 | 色斑图<br>**起始版本：** 26.0.1<br><!--Device-OH_IMAGE_NATIVEMODULE_AUXILIARY_PICTURE_TYPE_MEL_MAP = 12--><!--Device-OH_IMAGE_NATIVEMODULE_AUXILIARY_PICTURE_TYPE_MEL_MAP = 12-End--> |


## 函数说明

### OH_ComposeOptions_Create()

```c
Image_ErrorCode OH_ComposeOptions_Create(OH_ComposeOptions **options)
```

**描述：**

创建OH_ComposeOptions实例。

<!--Device-Image_ErrorCode OH_ComposeOptions_Create(OH_ComposeOptions **options)--><!--Device-Image_ErrorCode OH_ComposeOptions_Create(OH_ComposeOptions **options)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ComposeOptions](capi-image-nativemodule-oh-composeoptions.md) \*\*options | 被操作的OH_ComposeOptions指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_ComposeOptions_SetDesiredPixelFormat()

```c
Image_ErrorCode OH_ComposeOptions_SetDesiredPixelFormat(OH_ComposeOptions *options, PIXEL_FORMAT desiredPixelFormat)
```

**描述：**

设置OH_ComposeOptions中的目标像素格式。

<!--Device-Image_ErrorCode OH_ComposeOptions_SetDesiredPixelFormat(OH_ComposeOptions *options, PIXEL_FORMAT desiredPixelFormat)--><!--Device-Image_ErrorCode OH_ComposeOptions_SetDesiredPixelFormat(OH_ComposeOptions *options, PIXEL_FORMAT desiredPixelFormat)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ComposeOptions](capi-image-nativemodule-oh-composeoptions.md) \*options | 被操作的OH_ComposeOptions指针。 |
| [PIXEL_FORMAT](capi-pixelmap-native-h.md#pixel_format) desiredPixelFormat | 被设置的像素格式，支持RGBA_1010102、YCBCR_P010和YCRCB_P010格式。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误，例如options为nullptr或传入了不支持的desiredPixelFormat。 |

### OH_ComposeOptions_GetDesiredPixelFormat()

```c
Image_ErrorCode OH_ComposeOptions_GetDesiredPixelFormat(OH_ComposeOptions *options, PIXEL_FORMAT *desiredPixelFormat)
```

**描述：**

获取OH_ComposeOptions中的像素格式。

<!--Device-Image_ErrorCode OH_ComposeOptions_GetDesiredPixelFormat(OH_ComposeOptions *options, PIXEL_FORMAT *desiredPixelFormat)--><!--Device-Image_ErrorCode OH_ComposeOptions_GetDesiredPixelFormat(OH_ComposeOptions *options, PIXEL_FORMAT *desiredPixelFormat)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ComposeOptions](capi-image-nativemodule-oh-composeoptions.md) \*options | 被操作的OH_ComposeOptions指针。 |
| [PIXEL_FORMAT](capi-pixelmap-native-h.md#pixel_format) \*desiredPixelFormat | 合成选项中的像素格式。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_ComposeOptions_Release()

```c
Image_ErrorCode OH_ComposeOptions_Release(OH_ComposeOptions *options)
```

**描述：**

释放OH_ComposeOptions指针。

<!--Device-Image_ErrorCode OH_ComposeOptions_Release(OH_ComposeOptions *options)--><!--Device-Image_ErrorCode OH_ComposeOptions_Release(OH_ComposeOptions *options)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ComposeOptions](capi-image-nativemodule-oh-composeoptions.md) \*options | 被操作的OH_ComposeOptions指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PictureNative_CreatePicture()

```c
Image_ErrorCode OH_PictureNative_CreatePicture(OH_PixelmapNative *mainPixelmap, OH_PictureNative **picture)
```

**描述：**

创建OH_PictureNative指针。

<!--Device-Image_ErrorCode OH_PictureNative_CreatePicture(OH_PixelmapNative *mainPixelmap, OH_PictureNative **picture)--><!--Device-Image_ErrorCode OH_PictureNative_CreatePicture(OH_PixelmapNative *mainPixelmap, OH_PictureNative **picture)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md) \*mainPixelmap | 主图的OH_PixelmapNative指针。 |
| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) \*\*picture | 被创建的OH_PictureNative指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PictureNative_GetMainPixelmap()

```c
Image_ErrorCode OH_PictureNative_GetMainPixelmap(OH_PictureNative *picture, OH_PixelmapNative **mainPixelmap)
```

**描述：**

获取主图的OH_PixelmapNative指针。

<!--Device-Image_ErrorCode OH_PictureNative_GetMainPixelmap(OH_PictureNative *picture, OH_PixelmapNative **mainPixelmap)--><!--Device-Image_ErrorCode OH_PictureNative_GetMainPixelmap(OH_PictureNative *picture, OH_PixelmapNative **mainPixelmap)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) \*picture | 被操作的OH_PictureNative指针。 |
| [OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md) \*\*mainPixelmap | 获取的OH_PixelmapNative指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PictureNative_GetHdrComposedPixelmap()

```c
Image_ErrorCode OH_PictureNative_GetHdrComposedPixelmap(OH_PictureNative *picture, OH_PixelmapNative **hdrPixelmap)
```

**描述：**

获取hdr图的OH_PixelmapNative指针。 <br>使用约束：picture和hdrPixelmap均不能为空指针。Picture不支持HDR合成时，接口会返回IMAGE_UNSUPPORTED_OPERATION。

<!--Device-Image_ErrorCode OH_PictureNative_GetHdrComposedPixelmap(OH_PictureNative *picture, OH_PixelmapNative **hdrPixelmap)--><!--Device-Image_ErrorCode OH_PictureNative_GetHdrComposedPixelmap(OH_PictureNative *picture, OH_PixelmapNative **hdrPixelmap)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) \*picture | 被操作的OH_PictureNative指针。 |
| [OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md) \*\*hdrPixelmap | 获取的hdr图OH_PixelmapNative指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。<br>IMAGE_UNSUPPORTED_OPERATION：操作不支持，例如picture对象中不包含增益图。 |

### OH_PictureNative_GetHdrComposedPixelmapWithOptions()

```c
Image_ErrorCode OH_PictureNative_GetHdrComposedPixelmapWithOptions(OH_PictureNative *picture, OH_ComposeOptions *options, OH_PixelmapNative **hdrPixelmap)
```

**描述：**

通过设置合成选项OH_ComposeOptions获取HDR图的OH_PixelmapNative指针。 <br>使用约束：picture、options和hdrPixelmap均不能为空指针。Picture不支持HDR合成时，接口会返回IMAGE_UNSUPPORTED_OPERATION。

<!--Device-Image_ErrorCode OH_PictureNative_GetHdrComposedPixelmapWithOptions(OH_PictureNative *picture, OH_ComposeOptions *options, OH_PixelmapNative **hdrPixelmap)--><!--Device-Image_ErrorCode OH_PictureNative_GetHdrComposedPixelmapWithOptions(OH_PictureNative *picture, OH_ComposeOptions *options, OH_PixelmapNative **hdrPixelmap)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) \*picture | 被操作的OH_PictureNative指针。 |
| [OH_ComposeOptions](capi-image-nativemodule-oh-composeoptions.md) \*options | 合成选项OH_ComposeOptions指针。 |
| [OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md) \*\*hdrPixelmap | 获取的HDR图OH_PixelmapNative指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。<br>IMAGE_UNSUPPORTED_OPERATION：操作不支持，例如picture对象中不包含增益图。 |

### OH_PictureNative_GetGainmapPixelmap()

```c
Image_ErrorCode OH_PictureNative_GetGainmapPixelmap(OH_PictureNative *picture, OH_PixelmapNative **gainmapPixelmap)
```

**描述：**

获取增益图的OH_PixelmapNative指针。

<!--Device-Image_ErrorCode OH_PictureNative_GetGainmapPixelmap(OH_PictureNative *picture, OH_PixelmapNative **gainmapPixelmap)--><!--Device-Image_ErrorCode OH_PictureNative_GetGainmapPixelmap(OH_PictureNative *picture, OH_PixelmapNative **gainmapPixelmap)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) \*picture | 被操作的OH_PictureNative指针。 |
| [OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md) \*\*gainmapPixelmap | 获取的增益图OH_PixelmapNative指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PictureNative_SetAuxiliaryPicture()

```c
Image_ErrorCode OH_PictureNative_SetAuxiliaryPicture(OH_PictureNative *picture, Image_AuxiliaryPictureType type, OH_AuxiliaryPictureNative *auxiliaryPicture)
```

**描述：**

设置辅助图。 <br>使用约束：picture和auxiliaryPicture均不能为空指针，type必须为当前支持的辅助图类型，且必须与auxiliaryPicture对象自身的辅助图类型一致。

<!--Device-Image_ErrorCode OH_PictureNative_SetAuxiliaryPicture(OH_PictureNative *picture, Image_AuxiliaryPictureType type, OH_AuxiliaryPictureNative *auxiliaryPicture)--><!--Device-Image_ErrorCode OH_PictureNative_SetAuxiliaryPicture(OH_PictureNative *picture, Image_AuxiliaryPictureType type, OH_AuxiliaryPictureNative *auxiliaryPicture)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) \*picture | 被操作的OH_PictureNative指针。 |
| [Image_AuxiliaryPictureType](capi-picture-native-h.md#image_auxiliarypicturetype) type | 辅助图的类型。 |
| [OH_AuxiliaryPictureNative](capi-image-nativemodule-oh-auxiliarypicturenative.md) \*auxiliaryPicture | 设置的OH_AuxiliaryPictureNative指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PictureNative_GetAuxiliaryPicture()

```c
Image_ErrorCode OH_PictureNative_GetAuxiliaryPicture(OH_PictureNative *picture, Image_AuxiliaryPictureType type, OH_AuxiliaryPictureNative **auxiliaryPicture)
```

**描述：**

根据类型获取辅助图。 <br>使用约束：picture和auxiliaryPicture均不能为空指针，type必须为当前支持的辅助图类型。

<!--Device-Image_ErrorCode OH_PictureNative_GetAuxiliaryPicture(OH_PictureNative *picture, Image_AuxiliaryPictureType type, OH_AuxiliaryPictureNative **auxiliaryPicture)--><!--Device-Image_ErrorCode OH_PictureNative_GetAuxiliaryPicture(OH_PictureNative *picture, Image_AuxiliaryPictureType type, OH_AuxiliaryPictureNative **auxiliaryPicture)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) \*picture | 被操作的OH_PictureNative指针。 |
| [Image_AuxiliaryPictureType](capi-picture-native-h.md#image_auxiliarypicturetype) type | 辅助图类型。 |
| [OH_AuxiliaryPictureNative](capi-image-nativemodule-oh-auxiliarypicturenative.md) \*\*auxiliaryPicture | 获取的OH_AuxiliaryPictureNative指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PictureNative_GetMetadata()

```c
Image_ErrorCode OH_PictureNative_GetMetadata(OH_PictureNative *picture, Image_MetadataType metadataType, OH_PictureMetadata **metadata)
```

**描述：**

获取主图的元数据。 <br>使用约束：picture和metadata均不能为空指针，metadataType必须为Picture允许的元数据类型；不支持的元数据类型会返回IMAGE_UNSUPPORTED_METADATA。

<!--Device-Image_ErrorCode OH_PictureNative_GetMetadata(OH_PictureNative *picture, Image_MetadataType metadataType, OH_PictureMetadata **metadata)--><!--Device-Image_ErrorCode OH_PictureNative_GetMetadata(OH_PictureNative *picture, Image_MetadataType metadataType, OH_PictureMetadata **metadata)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) \*picture | 被操作的OH_PictureNative指针。 |
| [Image_MetadataType](capi-image-common-h.md#image_metadatatype) metadataType | 元数据类型。 |
| [OH_PictureMetadata](capi-image-nativemodule-oh-picturemetadata.md) \*\*metadata | 主图的元数据。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。<br>IMAGE_UNSUPPORTED_METADATA：不支持的元数据类型。 |

### OH_PictureNative_SetMetadata()

```c
Image_ErrorCode OH_PictureNative_SetMetadata(OH_PictureNative *picture, Image_MetadataType metadataType, OH_PictureMetadata *metadata)
```

**描述：**

设置主图的元数据。 <br>使用约束：picture和metadata均不能为空指针，metadataType必须为Picture允许的元数据类型。

<!--Device-Image_ErrorCode OH_PictureNative_SetMetadata(OH_PictureNative *picture, Image_MetadataType metadataType, OH_PictureMetadata *metadata)--><!--Device-Image_ErrorCode OH_PictureNative_SetMetadata(OH_PictureNative *picture, Image_MetadataType metadataType, OH_PictureMetadata *metadata)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) \*picture | 被操作的OH_PictureNative指针。 |
| [Image_MetadataType](capi-image-common-h.md#image_metadatatype) metadataType | 元数据类型。 |
| [OH_PictureMetadata](capi-image-nativemodule-oh-picturemetadata.md) \*metadata | 将设置的元数据。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。<br>IMAGE_UNSUPPORTED_METADATA：不支持的元数据类型。 |

### OH_PictureNative_GetAuxiliaryPictureCount()

```c
Image_ErrorCode OH_PictureNative_GetAuxiliaryPictureCount(OH_PictureNative *picture, uint32_t *count)
```

**描述：**

获取辅助图数量。

<!--Device-Image_ErrorCode OH_PictureNative_GetAuxiliaryPictureCount(OH_PictureNative *picture, uint32_t *count)--><!--Device-Image_ErrorCode OH_PictureNative_GetAuxiliaryPictureCount(OH_PictureNative *picture, uint32_t *count)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) \*picture | 指向OH_PictureNative对象的指针。 |
| uint32_t \*count | 辅助图数量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <br><li>IMAGE_SUCCESS：执行成功。</li> <br><li>IMAGE_INVALID_PARAMETER：picture或count为空指针、获取picture失败。</li> <br></ul> |

### OH_PictureNative_GetAuxiliaryPictureTypes()

```c
Image_ErrorCode OH_PictureNative_GetAuxiliaryPictureTypes(OH_PictureNative *picture, Image_AuxiliaryPictureType *auxiliaryPictureTypes, uint32_t *count)
```

**描述：**

获取辅助图类型。

<!--Device-Image_ErrorCode OH_PictureNative_GetAuxiliaryPictureTypes(OH_PictureNative *picture, Image_AuxiliaryPictureType *auxiliaryPictureTypes, uint32_t *count)--><!--Device-Image_ErrorCode OH_PictureNative_GetAuxiliaryPictureTypes(OH_PictureNative *picture, Image_AuxiliaryPictureType *auxiliaryPictureTypes, uint32_t *count)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) \*picture | 指向OH_PictureNative对象的指针。 |
| [Image_AuxiliaryPictureType](capi-picture-native-h.md#image_auxiliarypicturetype) \*auxiliaryPictureTypes | 指向接收辅助图类型的数组的指针。 |
| uint32_t \*count | 输入时，为辅助图类型数组的大小。输出时，为辅助图的实际数量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <br><li>IMAGE_SUCCESS：执行成功。</li> <br><li>IMAGE_INVALID_PARAMETER：picture、auxiliaryPictureTypes或count为空指针、无法获取图片、count小于要求。</li> <br></ul> |

### OH_PictureNative_GetMetadataCount()

```c
Image_ErrorCode OH_PictureNative_GetMetadataCount(OH_PictureNative *picture, uint32_t *count)
```

**描述：**

获取Picture对象中元数据的数量。

<!--Device-Image_ErrorCode OH_PictureNative_GetMetadataCount(OH_PictureNative *picture, uint32_t *count)--><!--Device-Image_ErrorCode OH_PictureNative_GetMetadataCount(OH_PictureNative *picture, uint32_t *count)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) \*picture | 指向OH_PictureNative对象的指针。 |
| uint32_t \*count | 元数据数量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <br><li>IMAGE_SUCCESS：执行成功。</li> <br><li>IMAGE_INVALID_PARAMETER：picture或count为空指针、获取picture失败。</li> <br></ul> |

### OH_PictureNative_GetMetadataTypes()

```c
Image_ErrorCode OH_PictureNative_GetMetadataTypes(OH_PictureNative *picture, Image_MetadataType *metadataTypes, uint32_t *count)
```

**描述：**

获取Picture对象中元数据的类型。

<!--Device-Image_ErrorCode OH_PictureNative_GetMetadataTypes(OH_PictureNative *picture, Image_MetadataType *metadataTypes, uint32_t *count)--><!--Device-Image_ErrorCode OH_PictureNative_GetMetadataTypes(OH_PictureNative *picture, Image_MetadataType *metadataTypes, uint32_t *count)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) \*picture | 指向OH_PictureNative对象的指针。 |
| [Image_MetadataType](capi-image-common-h.md#image_metadatatype) \*metadataTypes | 接收元数据类型的数组指针。 |
| uint32_t \*count | 输入时，metadataTypes数组的大小。输出时，元数据的实际数量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <br><li>IMAGE_SUCCESS：执行成功。</li> <br><li>IMAGE_INVALID_PARAMETER：picture、metadataTypes或count为空指针、获取picture失败、count小于所需大小。</li> <br></ul> |

### OH_PictureNative_RemoveAuxiliaryPicture()

```c
Image_ErrorCode OH_PictureNative_RemoveAuxiliaryPicture(OH_PictureNative *picture, Image_AuxiliaryPictureType type)
```

**描述：**

从Picture对象中移除辅助图。

<!--Device-Image_ErrorCode OH_PictureNative_RemoveAuxiliaryPicture(OH_PictureNative *picture, Image_AuxiliaryPictureType type)--><!--Device-Image_ErrorCode OH_PictureNative_RemoveAuxiliaryPicture(OH_PictureNative *picture, Image_AuxiliaryPictureType type)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) \*picture | 指向OH_PictureNative对象的指针。 |
| [Image_AuxiliaryPictureType](capi-picture-native-h.md#image_auxiliarypicturetype) type | 移除的辅助图类型。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <br><li>IMAGE_SUCCESS：辅助图被成功移除或不存在。</li> <br><li>IMAGE_INVALID_PARAMETER：picture为空指针、获取picture失败、辅助图类型不支持。</li> <br></ul> |

### OH_PictureNative_RemoveMetadata()

```c
Image_ErrorCode OH_PictureNative_RemoveMetadata(OH_PictureNative *picture, Image_MetadataType type)
```

**描述：**

从Picture对象中移除元数据。

<!--Device-Image_ErrorCode OH_PictureNative_RemoveMetadata(OH_PictureNative *picture, Image_MetadataType type)--><!--Device-Image_ErrorCode OH_PictureNative_RemoveMetadata(OH_PictureNative *picture, Image_MetadataType type)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) \*picture | 指向OH_PictureNative对象的指针。 |
| [Image_MetadataType](capi-image-common-h.md#image_metadatatype) type | 移除的元数据类型。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <br><li>IMAGE_SUCCESS：元数据被成功移除或不存在。</li> <br><li>IMAGE_INVALID_PARAMETER：picture为空指针、获取picture失败。</li> <br><li>IMAGE_UNSUPPORTED_METADATA：不支持的元数据类型。</li> <br></ul> |

### OH_PictureNative_DeepCopyWithItems()

```c
Image_ErrorCode OH_PictureNative_DeepCopyWithItems(OH_PictureNative *source, const OH_PictureNative_AuxiliaryPictureCopyItem *auxiliaryPictureCopyItems, uint32_t auxiliaryPictureCopyCount, const OH_PictureNative_MetadataCopyItem *metadataCopyItems, uint32_t metadataCopyCount, Image_AuxiliaryPictureType *sourceAuxPictureAsMainPixelMap, OH_PictureNative **picture)
```

**描述：**

创建PictureNative对象的深拷贝，并将指定的辅助图和元数据拷贝到指定的目标类型。

<!--Device-Image_ErrorCode OH_PictureNative_DeepCopyWithItems(OH_PictureNative *source, const OH_PictureNative_AuxiliaryPictureCopyItem *auxiliaryPictureCopyItems, uint32_t auxiliaryPictureCopyCount, const OH_PictureNative_MetadataCopyItem *metadataCopyItems, uint32_t metadataCopyCount, Image_AuxiliaryPictureType *sourceAuxPictureAsMainPixelMap, OH_PictureNative **picture)--><!--Device-Image_ErrorCode OH_PictureNative_DeepCopyWithItems(OH_PictureNative *source, const OH_PictureNative_AuxiliaryPictureCopyItem *auxiliaryPictureCopyItems, uint32_t auxiliaryPictureCopyCount, const OH_PictureNative_MetadataCopyItem *metadataCopyItems, uint32_t metadataCopyCount, Image_AuxiliaryPictureType *sourceAuxPictureAsMainPixelMap, OH_PictureNative **picture)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 26.0.0

**资源释放：** [OH_PictureNative_Release](#oh_picturenative_release)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) \*source | 源PictureNative对象，不能为NULL。 |
| [const OH_PictureNative_AuxiliaryPictureCopyItem](capi-image-nativemodule-oh-picturenative-auxiliarypicturecopyitem.md) \*auxiliaryPictureCopyItems | 描述需要拷贝的辅助图的结构体。包括源辅助图和目标辅助图类型。如果auxiliaryPictureCopyCount为0，可以为NULL。 |
| uint32_t auxiliaryPictureCopyCount | 需要拷贝的辅助图数量。 |
| [const OH_PictureNative_MetadataCopyItem](capi-image-nativemodule-oh-picturenative-metadatacopyitem.md) \*metadataCopyItems | 描述需要拷贝的元数据的结构体。包括源元数据类型和目标元数据类型。如果metadataCopyCount为0，可以为NULL。 |
| uint32_t metadataCopyCount | 需要拷贝的元数据数量。 |
| [Image_AuxiliaryPictureType](capi-picture-native-h.md#image_auxiliarypicturetype) \*sourceAuxPictureAsMainPixelMap | 指定源图片中作为拷贝图片主图的辅助图类型。如果应使用原始主图，可以为NULL。 |
| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) \*\*picture | 输出参数，用于接收新创建的PictureNative对象。当调用者不再需要时释放该对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <br><li>IMAGE_SUCCESS：执行成功。</li> <br><li>IMAGE_INVALID_PARAMETER：source或picture为空指针、获取picture失败或数量不匹配、数量不为零但对应数组为空指针。</li> <br><li>IMAGE_ALLOC_FAILED：内存分配失败。</li> <br></ul> |

### OH_PictureNative_Release()

```c
Image_ErrorCode OH_PictureNative_Release(OH_PictureNative *picture)
```

**描述：**

释放OH_PictureNative指针。

<!--Device-Image_ErrorCode OH_PictureNative_Release(OH_PictureNative *picture)--><!--Device-Image_ErrorCode OH_PictureNative_Release(OH_PictureNative *picture)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) \*picture | 被操作的OH_PictureNative指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_AuxiliaryPictureNative_Create()

```c
Image_ErrorCode OH_AuxiliaryPictureNative_Create(uint8_t *data, size_t dataLength, Image_Size *size, Image_AuxiliaryPictureType type, OH_AuxiliaryPictureNative **auxiliaryPicture)
```

**描述：**

创建OH_AuxiliaryPictureNative指针。该接口仅支持传入[PIXEL_FORMAT](capi-pixelmap-native-h.md#pixel_format)为BGRA_8888的连续像素数据，会创建出RGBA_8888的辅助图。

<!--Device-Image_ErrorCode OH_AuxiliaryPictureNative_Create(uint8_t *data, size_t dataLength, Image_Size *size, Image_AuxiliaryPictureType type, OH_AuxiliaryPictureNative **auxiliaryPicture)--><!--Device-Image_ErrorCode OH_AuxiliaryPictureNative_Create(uint8_t *data, size_t dataLength, Image_Size *size, Image_AuxiliaryPictureType type, OH_AuxiliaryPictureNative **auxiliaryPicture)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint8_t \*data | 图像数据。 |
| size_t dataLength | 图像数据长度。 |
| [Image_Size](capi-image-nativemodule-image-size.md) \*size | 辅助图尺寸。 |
| [Image_AuxiliaryPictureType](capi-picture-native-h.md#image_auxiliarypicturetype) type | 辅助图类型。 |
| [OH_AuxiliaryPictureNative](capi-image-nativemodule-oh-auxiliarypicturenative.md) \*\*auxiliaryPicture | 被创建的OH_AuxiliaryPictureNative指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_AuxiliaryPictureNative_WritePixels()

```c
Image_ErrorCode OH_AuxiliaryPictureNative_WritePixels(OH_AuxiliaryPictureNative *auxiliaryPicture, uint8_t *source, size_t bufferSize)
```

**描述：**

读取缓冲区的图像像素数据，并将结果写入辅助图中。 <br>使用约束：auxiliaryPicture和source均不能为空指针，bufferSize需与待写入像素数据大小匹配。

<!--Device-Image_ErrorCode OH_AuxiliaryPictureNative_WritePixels(OH_AuxiliaryPictureNative *auxiliaryPicture, uint8_t *source, size_t bufferSize)--><!--Device-Image_ErrorCode OH_AuxiliaryPictureNative_WritePixels(OH_AuxiliaryPictureNative *auxiliaryPicture, uint8_t *source, size_t bufferSize)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AuxiliaryPictureNative](capi-image-nativemodule-oh-auxiliarypicturenative.md) \*auxiliaryPicture | 被操作的OH_AuxiliaryPictureNative指针。 |
| uint8_t \*source | 将被写入的图像像素数据。 |
| size_t bufferSize | 图像像素数据长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。<br>IMAGE_ALLOC_FAILED：内存分配失败。<br>IMAGE_COPY_FAILED：内存拷贝失败。 |

### OH_AuxiliaryPictureNative_ReadPixels()

```c
Image_ErrorCode OH_AuxiliaryPictureNative_ReadPixels(OH_AuxiliaryPictureNative *auxiliaryPicture, uint8_t *destination, size_t *bufferSize)
```

**描述：**

读取辅助图的像素数据，结果写入缓冲区。 <br>使用约束：auxiliaryPicture、destination和bufferSize均不能为空指针，bufferSize需表示destination可写入的缓冲区大小；接口执行成功后， bufferSize会更新为实际读取的数据大小。

<!--Device-Image_ErrorCode OH_AuxiliaryPictureNative_ReadPixels(OH_AuxiliaryPictureNative *auxiliaryPicture, uint8_t *destination, size_t *bufferSize)--><!--Device-Image_ErrorCode OH_AuxiliaryPictureNative_ReadPixels(OH_AuxiliaryPictureNative *auxiliaryPicture, uint8_t *destination, size_t *bufferSize)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AuxiliaryPictureNative](capi-image-nativemodule-oh-auxiliarypicturenative.md) \*auxiliaryPicture | 被操作的OH_AuxiliaryPictureNative指针。 |
| uint8_t \*destination | 缓冲区，获取的辅助图像素数据写入到该内存区域内。 |
| size_t \*bufferSize | 缓冲区大小。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。<br>IMAGE_ALLOC_FAILED：内存分配失败。<br>IMAGE_COPY_FAILED：内存拷贝失败。 |

### OH_AuxiliaryPictureNative_GetType()

```c
Image_ErrorCode OH_AuxiliaryPictureNative_GetType(OH_AuxiliaryPictureNative *auxiliaryPicture, Image_AuxiliaryPictureType *type)
```

**描述：**

获取辅助图类型。

<!--Device-Image_ErrorCode OH_AuxiliaryPictureNative_GetType(OH_AuxiliaryPictureNative *auxiliaryPicture, Image_AuxiliaryPictureType *type)--><!--Device-Image_ErrorCode OH_AuxiliaryPictureNative_GetType(OH_AuxiliaryPictureNative *auxiliaryPicture, Image_AuxiliaryPictureType *type)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AuxiliaryPictureNative](capi-image-nativemodule-oh-auxiliarypicturenative.md) \*auxiliaryPicture | 被操作的OH_AuxiliaryPictureNative指针。 |
| [Image_AuxiliaryPictureType](capi-picture-native-h.md#image_auxiliarypicturetype) \*type | 辅助图类型。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_AuxiliaryPictureNative_GetInfo()

```c
Image_ErrorCode OH_AuxiliaryPictureNative_GetInfo(OH_AuxiliaryPictureNative *auxiliaryPicture, OH_AuxiliaryPictureInfo **info)
```

**描述：**

获取辅助图信息。 <br>资源管理：接口成功返回的OH_AuxiliaryPictureInfo对象由调用方管理，使用完成后应调用OH_AuxiliaryPictureInfo_Release()释放。

<!--Device-Image_ErrorCode OH_AuxiliaryPictureNative_GetInfo(OH_AuxiliaryPictureNative *auxiliaryPicture, OH_AuxiliaryPictureInfo **info)--><!--Device-Image_ErrorCode OH_AuxiliaryPictureNative_GetInfo(OH_AuxiliaryPictureNative *auxiliaryPicture, OH_AuxiliaryPictureInfo **info)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AuxiliaryPictureNative](capi-image-nativemodule-oh-auxiliarypicturenative.md) \*auxiliaryPicture | 被操作的OH_AuxiliaryPictureNative指针。 |
| [OH_AuxiliaryPictureInfo](capi-image-nativemodule-oh-auxiliarypictureinfo.md) \*\*info | 辅助图信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_AuxiliaryPictureNative_SetInfo()

```c
Image_ErrorCode OH_AuxiliaryPictureNative_SetInfo(OH_AuxiliaryPictureNative *auxiliaryPicture, OH_AuxiliaryPictureInfo *info)
```

**描述：**

设置辅助图信息。 <br>资源管理：接口会读取并保存OH_AuxiliaryPictureInfo中的信息值，接口返回后调用方仍需自行管理该OH_AuxiliaryPictureInfo对象的生命周期。

<!--Device-Image_ErrorCode OH_AuxiliaryPictureNative_SetInfo(OH_AuxiliaryPictureNative *auxiliaryPicture, OH_AuxiliaryPictureInfo *info)--><!--Device-Image_ErrorCode OH_AuxiliaryPictureNative_SetInfo(OH_AuxiliaryPictureNative *auxiliaryPicture, OH_AuxiliaryPictureInfo *info)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AuxiliaryPictureNative](capi-image-nativemodule-oh-auxiliarypicturenative.md) \*auxiliaryPicture | 将操作的OH_AuxiliaryPictureNative指针。 |
| [OH_AuxiliaryPictureInfo](capi-image-nativemodule-oh-auxiliarypictureinfo.md) \*info | 将要设置的辅助图信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_AuxiliaryPictureNative_GetMetadata()

```c
Image_ErrorCode OH_AuxiliaryPictureNative_GetMetadata(OH_AuxiliaryPictureNative *auxiliaryPicture, Image_MetadataType metadataType, OH_PictureMetadata **metadata)
```

**描述：**

获取辅助图的元数据。

<!--Device-Image_ErrorCode OH_AuxiliaryPictureNative_GetMetadata(OH_AuxiliaryPictureNative *auxiliaryPicture, Image_MetadataType metadataType, OH_PictureMetadata **metadata)--><!--Device-Image_ErrorCode OH_AuxiliaryPictureNative_GetMetadata(OH_AuxiliaryPictureNative *auxiliaryPicture, Image_MetadataType metadataType, OH_PictureMetadata **metadata)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AuxiliaryPictureNative](capi-image-nativemodule-oh-auxiliarypicturenative.md) \*auxiliaryPicture | 将操作的OH_AuxiliaryPictureNative指针。 |
| [Image_MetadataType](capi-image-common-h.md#image_metadatatype) metadataType | 元数据类型。 |
| [OH_PictureMetadata](capi-image-nativemodule-oh-picturemetadata.md) \*\*metadata | 获取的元数据。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。<br>IMAGE_UNSUPPORTED_METADATA：不支持的元数据类型，或者元数据类型与辅助图片类型不匹配。 |

### OH_AuxiliaryPictureNative_SetMetadata()

```c
Image_ErrorCode OH_AuxiliaryPictureNative_SetMetadata(OH_AuxiliaryPictureNative *auxiliaryPicture, Image_MetadataType metadataType, OH_PictureMetadata *metadata)
```

**描述：**

设置辅助图的元数据。

<!--Device-Image_ErrorCode OH_AuxiliaryPictureNative_SetMetadata(OH_AuxiliaryPictureNative *auxiliaryPicture, Image_MetadataType metadataType, OH_PictureMetadata *metadata)--><!--Device-Image_ErrorCode OH_AuxiliaryPictureNative_SetMetadata(OH_AuxiliaryPictureNative *auxiliaryPicture, Image_MetadataType metadataType, OH_PictureMetadata *metadata)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AuxiliaryPictureNative](capi-image-nativemodule-oh-auxiliarypicturenative.md) \*auxiliaryPicture | 将操作的OH_AuxiliaryPictureNative指针。 |
| [Image_MetadataType](capi-image-common-h.md#image_metadatatype) metadataType | 元数据类型。 |
| [OH_PictureMetadata](capi-image-nativemodule-oh-picturemetadata.md) \*metadata | 将要设置的元数据。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。<br>IMAGE_UNSUPPORTED_METADATA：不支持的元数据类型，或者元数据类型与辅助图片类型不匹配。 |

### OH_AuxiliaryPictureNative_AcquirePixelmap()

```c
Image_ErrorCode OH_AuxiliaryPictureNative_AcquirePixelmap(OH_AuxiliaryPictureNative *auxiliaryPicture, OH_PixelmapNative **pixelmap)
```

**描述：**

获取辅助图的OH_PixelmapNative对象。

<!--Device-Image_ErrorCode OH_AuxiliaryPictureNative_AcquirePixelmap(OH_AuxiliaryPictureNative *auxiliaryPicture, OH_PixelmapNative **pixelmap)--><!--Device-Image_ErrorCode OH_AuxiliaryPictureNative_AcquirePixelmap(OH_AuxiliaryPictureNative *auxiliaryPicture, OH_PixelmapNative **pixelmap)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 26.0.0

**资源释放：** [OH_PixelmapNative_Destroy](capi-pixelmap-native-h.md#oh_pixelmapnative_destroy)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AuxiliaryPictureNative](capi-image-nativemodule-oh-auxiliarypicturenative.md) \*auxiliaryPicture | 指向OH_AuxiliaryPictureNative对象的指针。 |
| [OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md) \*\*pixelmap | 输出参数，用于接收获取到的OH_PixelmapNative对象地址。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <br><li>IMAGE_SUCCESS：执行成功。</li> <br><li>IMAGE_INVALID_PARAMETER：auxiliaryPicture或pixelmap为空指针。</li> <br><li>IMAGE_GET_IMAGE_DATA_FAILED：无法获取辅助图或像素数据。</li> <br><li>IMAGE_ALLOC_FAILED：内存分配失败。</li> <br></ul> |

### OH_AuxiliaryPictureNative_Release()

```c
Image_ErrorCode OH_AuxiliaryPictureNative_Release(OH_AuxiliaryPictureNative *picture)
```

**描述：**

释放OH_AuxiliaryPictureNative指针。

<!--Device-Image_ErrorCode OH_AuxiliaryPictureNative_Release(OH_AuxiliaryPictureNative *picture)--><!--Device-Image_ErrorCode OH_AuxiliaryPictureNative_Release(OH_AuxiliaryPictureNative *picture)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AuxiliaryPictureNative](capi-image-nativemodule-oh-auxiliarypicturenative.md) \*picture | 将操作的OH_AuxiliaryPictureNative指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_AuxiliaryPictureInfo_Create()

```c
Image_ErrorCode OH_AuxiliaryPictureInfo_Create(OH_AuxiliaryPictureInfo **info)
```

**描述：**

创建一个OH_AuxiliaryPictureInfo对象。

<!--Device-Image_ErrorCode OH_AuxiliaryPictureInfo_Create(OH_AuxiliaryPictureInfo **info)--><!--Device-Image_ErrorCode OH_AuxiliaryPictureInfo_Create(OH_AuxiliaryPictureInfo **info)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AuxiliaryPictureInfo](capi-image-nativemodule-oh-auxiliarypictureinfo.md) \*\*info | 将操作的OH_AuxiliaryPictureInfo指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_AuxiliaryPictureInfo_GetType()

```c
Image_ErrorCode OH_AuxiliaryPictureInfo_GetType(OH_AuxiliaryPictureInfo *info, Image_AuxiliaryPictureType *type)
```

**描述：**

获取OH_AuxiliaryPictureInfo中的辅助图类型。

<!--Device-Image_ErrorCode OH_AuxiliaryPictureInfo_GetType(OH_AuxiliaryPictureInfo *info, Image_AuxiliaryPictureType *type)--><!--Device-Image_ErrorCode OH_AuxiliaryPictureInfo_GetType(OH_AuxiliaryPictureInfo *info, Image_AuxiliaryPictureType *type)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AuxiliaryPictureInfo](capi-image-nativemodule-oh-auxiliarypictureinfo.md) \*info | 将操作的OH_AuxiliaryPictureInfo指针。 |
| [Image_AuxiliaryPictureType](capi-picture-native-h.md#image_auxiliarypicturetype) \*type | 获取的辅助图类型。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_AuxiliaryPictureInfo_SetType()

```c
Image_ErrorCode OH_AuxiliaryPictureInfo_SetType(OH_AuxiliaryPictureInfo *info, Image_AuxiliaryPictureType type)
```

**描述：**

设置OH_AuxiliaryPictureInfo中的辅助图类型。

<!--Device-Image_ErrorCode OH_AuxiliaryPictureInfo_SetType(OH_AuxiliaryPictureInfo *info, Image_AuxiliaryPictureType type)--><!--Device-Image_ErrorCode OH_AuxiliaryPictureInfo_SetType(OH_AuxiliaryPictureInfo *info, Image_AuxiliaryPictureType type)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AuxiliaryPictureInfo](capi-image-nativemodule-oh-auxiliarypictureinfo.md) \*info | 将操作的OH_AuxiliaryPictureInfo指针。 |
| [Image_AuxiliaryPictureType](capi-picture-native-h.md#image_auxiliarypicturetype) type | 将要设置的辅助图类型。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_AuxiliaryPictureInfo_GetSize()

```c
Image_ErrorCode OH_AuxiliaryPictureInfo_GetSize(OH_AuxiliaryPictureInfo *info, Image_Size *size)
```

**描述：**

获取OH_AuxiliaryPictureInfo中的图片尺寸。

<!--Device-Image_ErrorCode OH_AuxiliaryPictureInfo_GetSize(OH_AuxiliaryPictureInfo *info, Image_Size *size)--><!--Device-Image_ErrorCode OH_AuxiliaryPictureInfo_GetSize(OH_AuxiliaryPictureInfo *info, Image_Size *size)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AuxiliaryPictureInfo](capi-image-nativemodule-oh-auxiliarypictureinfo.md) \*info | 将操作的OH_AuxiliaryPictureInfo指针。 |
| [Image_Size](capi-image-nativemodule-image-size.md) \*size | 获取的图片尺寸。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_AuxiliaryPictureInfo_SetSize()

```c
Image_ErrorCode OH_AuxiliaryPictureInfo_SetSize(OH_AuxiliaryPictureInfo *info, Image_Size *size)
```

**描述：**

Sets the image size in **OH_AuxiliaryPictureInfo**.

<!--Device-Image_ErrorCode OH_AuxiliaryPictureInfo_SetSize(OH_AuxiliaryPictureInfo *info, Image_Size *size)--><!--Device-Image_ErrorCode OH_AuxiliaryPictureInfo_SetSize(OH_AuxiliaryPictureInfo *info, Image_Size *size)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AuxiliaryPictureInfo](capi-image-nativemodule-oh-auxiliarypictureinfo.md) \*info | Pointer to the OH_AuxiliaryPictureInfo object. |
| [Image_Size](capi-image-nativemodule-image-size.md) \*size | Pointer to the size. |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) info is nullptr, or size is nullptr. |

### OH_AuxiliaryPictureInfo_GetRowStride()

```c
Image_ErrorCode OH_AuxiliaryPictureInfo_GetRowStride(OH_AuxiliaryPictureInfo *info, uint32_t *rowStride)
```

**描述：**

获取OH_AuxiliaryPictureInfo中的行跨距。

<!--Device-Image_ErrorCode OH_AuxiliaryPictureInfo_GetRowStride(OH_AuxiliaryPictureInfo *info, uint32_t *rowStride)--><!--Device-Image_ErrorCode OH_AuxiliaryPictureInfo_GetRowStride(OH_AuxiliaryPictureInfo *info, uint32_t *rowStride)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AuxiliaryPictureInfo](capi-image-nativemodule-oh-auxiliarypictureinfo.md) \*info | 将操作的OH_AuxiliaryPictureInfo指针。 |
| uint32_t \*rowStride | 跨距，内存中每行像素所占的空间。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_AuxiliaryPictureInfo_SetRowStride()

```c
Image_ErrorCode OH_AuxiliaryPictureInfo_SetRowStride(OH_AuxiliaryPictureInfo *info, uint32_t rowStride)
```

**描述：**

设置OH_AuxiliaryPictureInfo中的行跨距。

<!--Device-Image_ErrorCode OH_AuxiliaryPictureInfo_SetRowStride(OH_AuxiliaryPictureInfo *info, uint32_t rowStride)--><!--Device-Image_ErrorCode OH_AuxiliaryPictureInfo_SetRowStride(OH_AuxiliaryPictureInfo *info, uint32_t rowStride)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AuxiliaryPictureInfo](capi-image-nativemodule-oh-auxiliarypictureinfo.md) \*info | 将操作的OH_AuxiliaryPictureInfo指针。 |
| uint32_t rowStride | 跨距，内存中每行像素所占的空间。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_AuxiliaryPictureInfo_GetPixelFormat()

```c
Image_ErrorCode OH_AuxiliaryPictureInfo_GetPixelFormat(OH_AuxiliaryPictureInfo *info, PIXEL_FORMAT *pixelFormat)
```

**描述：**

获取OH_AuxiliaryPictureInfo中的像素格式。

<!--Device-Image_ErrorCode OH_AuxiliaryPictureInfo_GetPixelFormat(OH_AuxiliaryPictureInfo *info, PIXEL_FORMAT *pixelFormat)--><!--Device-Image_ErrorCode OH_AuxiliaryPictureInfo_GetPixelFormat(OH_AuxiliaryPictureInfo *info, PIXEL_FORMAT *pixelFormat)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AuxiliaryPictureInfo](capi-image-nativemodule-oh-auxiliarypictureinfo.md) \*info | 将操作的OH_AuxiliaryPictureInfo指针。 |
| [PIXEL_FORMAT](capi-pixelmap-native-h.md#pixel_format) \*pixelFormat | 获取的像素格式。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_AuxiliaryPictureInfo_SetPixelFormat()

```c
Image_ErrorCode OH_AuxiliaryPictureInfo_SetPixelFormat(OH_AuxiliaryPictureInfo *info, PIXEL_FORMAT pixelFormat)
```

**描述：**

设置OH_AuxiliaryPictureInfo中的像素格式。

<!--Device-Image_ErrorCode OH_AuxiliaryPictureInfo_SetPixelFormat(OH_AuxiliaryPictureInfo *info, PIXEL_FORMAT pixelFormat)--><!--Device-Image_ErrorCode OH_AuxiliaryPictureInfo_SetPixelFormat(OH_AuxiliaryPictureInfo *info, PIXEL_FORMAT pixelFormat)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AuxiliaryPictureInfo](capi-image-nativemodule-oh-auxiliarypictureinfo.md) \*info | 将操作的OH_AuxiliaryPictureInfo指针。 |
| [PIXEL_FORMAT](capi-pixelmap-native-h.md#pixel_format) pixelFormat | 将要设置的像素格式。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_AuxiliaryPictureInfo_Release()

```c
Image_ErrorCode OH_AuxiliaryPictureInfo_Release(OH_AuxiliaryPictureInfo *info)
```

**描述：**

释放OH_AuxiliaryPictureInfo指针。

<!--Device-Image_ErrorCode OH_AuxiliaryPictureInfo_Release(OH_AuxiliaryPictureInfo *info)--><!--Device-Image_ErrorCode OH_AuxiliaryPictureInfo_Release(OH_AuxiliaryPictureInfo *info)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AuxiliaryPictureInfo](capi-image-nativemodule-oh-auxiliarypictureinfo.md) \*info | 将操作的OH_AuxiliaryPictureInfo指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |


