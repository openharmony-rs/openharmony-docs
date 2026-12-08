# image_source_native.h

## 概述

图片解码API。

**库：** libimage_source.so

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**相关模块：** [Image_NativeModule](capi-image-kit-image-nativemodule.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) | - | OH_ImageSourceNative是native层封装的ImageSource结构体，用于创建图片数据。OH_ImageSourceNative结构体不可直接操作，而是采用函数调用方式创建、 释放结构体以及操作具体字段。<br>有多种方式创建OH_ImageSourceNative，具体如下：<br>使用[OH_ImageSourceNative_Release](capi-image-source-native-h.md#oh_imagesourcenative_release) 函数释放OH_ImageSourceNative对象。<br>使用约束：使用OH_ImageSourceNative对象前，必须先通过上述接口创建对象；使用完成后，应调用 [OH_ImageSourceNative_Release](capi-image-source-native-h.md#oh_imagesourcenative_release)释放对象。通过[OH_ImageSourceNative_CreateFromDataWithUserBuffer](capi-image-source-native-h.md#oh_imagesourcenative_createfromdatawithuserbuffer)创建对象时， 在OH_ImageSourceNative对象生命周期内，调用方传入的数据缓存必须保持有效，不能被释放、复用或修改为其他图片数据。<br>资源管理：通过OH_ImageSourceNative解码或获取到的 [OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md)、[OH_PictureNative](capi-image-nativemodule-oh-picturenative.md)、[OH_ImageRawData](capi-image-nativemodule-oh-imagerawdata.md)对象由调用方分别管理。 释放OH_ImageSourceNative对象不会自动释放这些对象，需要调用对应接口释放或销毁。<br>OH_ImageSourceNative结构体内容和操作方式如下： |
| [OH_ImageSource_Info](capi-image-nativemodule-oh-imagesource-info.md) | - | OH_ImageSource_Info是native层封装的ImageSource信息结构体，OH_ImageSource_Info结构体不可直接操作，而是采用函数调用方式创建、释放结构体以及操作具体字段。<br> 使用[OH_ImageSourceInfo_Create](capi-image-source-native-h.md#oh_imagesourceinfo_create)函数创建OH_ImageSource_Info对象。<br>使用[OH_ImageSourceNative_GetImageInfo](capi-image-source-native-h.md#oh_imagesourcenative_getimageinfo) 函数将OH_ImageSourceNative中的图像信息写入创建好的OH_ImageSource_Info对象。<br>使用[OH_ImageSourceInfo_Release](capi-image-source-native-h.md#oh_imagesourceinfo_release) 函数释放OH_ImageSource_Info对象。<br>使用约束：OH_ImageSource_Info对象通常配合[OH_ImageSourceNative_GetImageInfo](capi-image-source-native-h.md#oh_imagesourcenative_getimageinfo)使用，用于承载指定序号图片的宽、 高、动态范围和MIME类型等信息。使用前需通过[OH_ImageSourceInfo_Create](capi-image-source-native-h.md#oh_imagesourceinfo_create)创建对象；使用完成后，应调用[OH_ImageSourceInfo_Release](capi-image-source-native-h.md#oh_imagesourceinfo_release)释放对象。<br> OH_ImageSource_Info结构体内容和操作方式如下： |
| [OH_DecodingOptionsForPicture](capi-image-nativemodule-oh-decodingoptionsforpicture.md) | OH_DecodingOptionsForPicture | Picture解码参数结构体。<br>使用[OH_DecodingOptionsForPicture_Create](capi-image-source-native-h.md#oh_decodingoptionsforpicture_create)函数创建OH_DecodingOptionsForPicture对象。<br>使用 [OH_DecodingOptionsForPicture_Release](capi-image-source-native-h.md#oh_decodingoptionsforpicture_release)函数释放OH_DecodingOptionsForPicture对象。<br>资源管理： 释放OH_ImageSourceNative或解码生成的OH_PictureNative对象，不会自动释放OH_DecodingOptionsForPicture对象。OH_DecodingOptionsForPicture释放后， 不应继续传入Picture解码接口或调用其字段获取和设置接口。<br>OH_DecodingOptionsForPicture结构体内容和操作方式如下： |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) | - | OH_DecodingOptions是native层封装的解码选项参数结构体，用于设置解码选项参数，在创建Pixelmap时作为入参传入，详细信息见 [OH_ImageSourceNative_CreatePixelmap](capi-image-source-native-h.md#oh_imagesourcenative_createpixelmap)。<br>OH_DecodingOptions结构体不可直接操作，而是采用函数调用方式创建、释放结构体以及操作具体字段。<br>使用 [OH_DecodingOptions_Create](capi-image-source-native-h.md#oh_decodingoptions_create)函数创建OH_DecodingOptions对象。<br>使用[OH_DecodingOptions_Release](capi-image-source-native-h.md#oh_decodingoptions_release) 函数释放OH_DecodingOptions对象。<br>使用约束：OH_DecodingOptions用于配置PixelMap解码参数，通常作为[OH_ImageSourceNative_CreatePixelmap](capi-image-source-native-h.md#oh_imagesourcenative_createpixelmap)、 [OH_ImageSourceNative_CreatePixelmapUsingAllocator](capi-image-source-native-h.md#oh_imagesourcenative_createpixelmapusingallocator)或[OH_ImageSourceNative_CreatePixelmapList](capi-image-source-native-h.md#oh_imagesourcenative_createpixelmaplist)的入参。使用前需通过 [OH_DecodingOptions_Create](capi-image-source-native-h.md#oh_decodingoptions_create)创建对象；使用完成后，应调用[OH_DecodingOptions_Release](capi-image-source-native-h.md#oh_decodingoptions_release)释放对象。<br>资源管理： 释放OH_ImageSourceNative或解码生成的OH_PixelmapNative对象，不会自动释放OH_DecodingOptions对象。OH_DecodingOptions释放后， 不应继续传入解码接口或调用其字段获取和设置接口。<br>OH_DecodingOptions结构体内容和操作方式如下： |
| [OH_ImageRawData](capi-image-nativemodule-oh-imagerawdata.md) | OH_ImageRawData | OH_ImageRawData用于承载图像中的原始数据。<br>使用[OH_ImageSourceNative_CreateImageRawData](capi-image-source-native-h.md#oh_imagesourcenative_createimagerawdata) 函数从OH_ImageSourceNative对象中创建OH_ImageRawData对象。<br>使用[OH_ImageSourceNative_DestroyImageRawData](capi-image-source-native-h.md#oh_imagesourcenative_destroyimagerawdata) 函数销毁OH_ImageRawData对象。<br>资源管理：OH_ImageRawData使用完成后，应调用[OH_ImageSourceNative_DestroyImageRawData](capi-image-source-native-h.md#oh_imagesourcenative_destroyimagerawdata)销毁。 释放OH_ImageSourceNative对象不会自动销毁OH_ImageRawData对象，二者生命周期相互独立。通过[OH_ImageSourceNative_GetBufferFromRawData](capi-image-source-native-h.md#oh_imagesourcenative_getbufferfromrawdata) 获取到的data指向OH_ImageRawData对象内部缓冲区，调用方不应对data调用free()。OH_ImageRawData对象销毁后，该data地址失效。如需在OH_ImageRawData对象销毁后继续使用数据， 应在销毁前自行拷贝。<br>OH_ImageRawData结构体内容和操作方式如下：<br>\| 字段类型 \| 字段名称 \| 字段描述 \| 字段获取函数 \|\| -- \| -- \| -- \| -- \|\| uint8_t\| data<br>\| 原始数据缓冲区首地址。 \| [OH_ImageSourceNative_GetBufferFromRawData](capi-image-source-native-h.md#oh_imagesourcenative_getbufferfromrawdata) \|\| size_t \| length \| 原始数据缓冲区长度。 \| [OH_ImageSourceNative_GetBufferFromRawData](capi-image-source-native-h.md#oh_imagesourcenative_getbufferfromrawdata) \|\| uint8_t \| bitsPerPixel \| 缓冲区数据中每个像素实际占用的位数。 \| [OH_ImageSourceNative_GetBitsPerPixelFromRawData](capi-image-source-native-h.md#oh_imagesourcenative_getbitsperpixelfromrawdata) \| |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [IMAGE_DYNAMIC_RANGE](#image_dynamic_range) | IMAGE_DYNAMIC_RANGE | 解码指定期望动态范围。 |
| [OH_ImageSource_PurgeableMode](#oh_imagesource_purgeablemode) | OH_ImageSource_PurgeableMode | 解码创建PixelMap对象时请求的可回收内存模式。 |
| [IMAGE_ALLOCATOR_TYPE](#image_allocator_type) | IMAGE_ALLOCATOR_TYPE | 用于分配PixelMap内存的分配器类型。 |
| [Image_CropAndScaleStrategy](#image_cropandscalestrategy) | Image_CropAndScaleStrategy | 在同时指定desiredSize和desiredRegion时执行裁剪和缩放的策略。 <br>如果在配置解码选项[OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md)时，未填入参数Image_CropAndScaleStrategy，并且同时设置了desiredRegion和desiredSize， 由于系统对于不同图片格式采用的解码算法不同，最终解码效果将略有差异。 <br>例如原始图片大小200x200，传入desiredSize:{width: 150, height: 150}，desiredRegion:{x: 0, y: 0, width: 100, height: 100}， 即预期解码原图左上角1/4区域，最终将pixelMap大小缩放至150x150返回。 <br>对于jpeg、webp图片（部分dng图片解码时会优先解码图片中的jpeg预览图，在此场景下也会被视为jpeg图片格式）会先进行下采样，例如按照7/8下采样，再基于175x175的图片大小进行区域裁剪， 因此最终的区域内容稍大于原图的左上角1/4区域。 <br>对于svg图片，由于是矢量图，可以任意缩放不损失清晰度，在解码时会根据desiredSize与原图Size的比例选择缩放比例，再基于缩放后的图片大小进行区域裁剪，因此最终返回的解码区域会有所差异。 <br>针对该场景，建议在解码选项同时设置了desiredRegion与desiredSize时，参数Image_CropAndScaleStrategy应传入CROP_FIRST参数保证效果一致。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [Image_ErrorCode OH_ImageSourceInfo_Create(OH_ImageSource_Info \*\*info)](#oh_imagesourceinfo_create) | 创建OH_ImageSource_Info指针。 |
| [Image_ErrorCode OH_ImageSourceInfo_GetWidth(OH_ImageSource_Info \*info, uint32_t \*width)](#oh_imagesourceinfo_getwidth) | 获取图片的宽。对于没有width标签的SVG图片，返回默认值0。 |
| [Image_ErrorCode OH_ImageSourceInfo_GetHeight(OH_ImageSource_Info \*info, uint32_t \*height)](#oh_imagesourceinfo_getheight) | 获取图片的高。对于没有height标签的SVG图片，返回默认值0。 |
| [Image_ErrorCode OH_ImageSourceInfo_GetDynamicRange(OH_ImageSource_Info \*info, bool \*isHdr)](#oh_imagesourceinfo_getdynamicrange) | 获取图片是否为高动态范围的信息。 |
| [Image_ErrorCode OH_ImageSourceInfo_GetMimeType(OH_ImageSource_Info \*info, Image_MimeType \*mimetype)](#oh_imagesourceinfo_getmimetype) | 获取图片源的MIME类型。 |
| [Image_ErrorCode OH_ImageSourceInfo_Release(OH_ImageSource_Info \*info)](#oh_imagesourceinfo_release) | 释放OH_ImageSource_Info指针。调用该接口后，通过OH_ImageSourceInfo_GetMimeType()获取到的mimeType.data会失效；如需在释放后继续使用MIME类型数据， 应在释放前自行深拷贝。 |
| [Image_ErrorCode OH_DecodingOptions_Create(OH_DecodingOptions \*\*options)](#oh_decodingoptions_create) | 创建OH_DecodingOptions指针。 |
| [Image_ErrorCode OH_DecodingOptions_GetPixelFormat(OH_DecodingOptions \*options, int32_t \*pixelFormat)](#oh_decodingoptions_getpixelformat) | 获取pixel格式。 |
| [Image_ErrorCode OH_DecodingOptions_SetPixelFormat(OH_DecodingOptions \*options, int32_t pixelFormat)](#oh_decodingoptions_setpixelformat) | 设置pixel格式。 |
| [Image_ErrorCode OH_DecodingOptions_GetIndex(OH_DecodingOptions \*options, uint32_t \*index)](#oh_decodingoptions_getindex) | 获取解码图片序号。 |
| [Image_ErrorCode OH_DecodingOptions_SetIndex(OH_DecodingOptions \*options, uint32_t index)](#oh_decodingoptions_setindex) | 设置解码图片序号。 |
| [Image_ErrorCode OH_DecodingOptions_GetRotate(OH_DecodingOptions \*options, float \*rotate)](#oh_decodingoptions_getrotate) | 获取旋转角度。 |
| [Image_ErrorCode OH_DecodingOptions_SetRotate(OH_DecodingOptions \*options, float rotate)](#oh_decodingoptions_setrotate) | 设置旋转角度。 |
| [Image_ErrorCode OH_DecodingOptions_GetDesiredSize(OH_DecodingOptions \*options, Image_Size \*desiredSize)](#oh_decodingoptions_getdesiredsize) | 获取期望输出大小。 |
| [Image_ErrorCode OH_DecodingOptions_SetDesiredSize(OH_DecodingOptions \*options, Image_Size \*desiredSize)](#oh_decodingoptions_setdesiredsize) | 设置期望输出大小。desiredSize参数决定解码得到的PixelMap大小，且宽、高须为正整数。若与原尺寸比例不一致，则会进行拉伸/缩放到指定尺寸。默认为原始尺寸。 |
| [Image_ErrorCode OH_DecodingOptions_GetDesiredRegion(OH_DecodingOptions \*options, Image_Region \*desiredRegion)](#oh_decodingoptions_getdesiredregion) | 获取解码区域。 <br>由于对应SetDesiredRegion接口无法满足区域解码诉求，从API version 19开始，推荐配套使用[OH_DecodingOptions_GetCropRegion](capi-image-source-native-h.md#oh_decodingoptions_getcropregion)接口替代。 |
| [Image_ErrorCode OH_DecodingOptions_SetDesiredRegion(OH_DecodingOptions \*options, Image_Region \*desiredRegion)](#oh_decodingoptions_setdesiredregion) | 设置解码区域。 <br>实际解码结果会按照原图解码，无区域解码效果。从API version 19开始，推荐使用接口[OH_DecodingOptions_SetCropRegion](capi-image-source-native-h.md#oh_decodingoptions_setcropregion)替代。 |
| [Image_ErrorCode OH_DecodingOptions_GetDesiredDynamicRange(OH_DecodingOptions \*options, int32_t \*desiredDynamicRange)](#oh_decodingoptions_getdesireddynamicrange) | 获取解码时设置的期望动态范围。 |
| [Image_ErrorCode OH_DecodingOptions_SetDesiredDynamicRange(OH_DecodingOptions \*options, int32_t desiredDynamicRange)](#oh_decodingoptions_setdesireddynamicrange) | 设置解码时的期望动态范围。 |
| [Image_ErrorCode OH_DecodingOptions_GetCropAndScaleStrategy(OH_DecodingOptions \*options, int32_t \*cropAndScaleStrategy)](#oh_decodingoptions_getcropandscalestrategy) | 获取解码选项的裁剪和缩放策略。 |
| [Image_ErrorCode OH_DecodingOptions_SetCropAndScaleStrategy(OH_DecodingOptions \*options, int32_t cropAndScaleStrategy)](#oh_decodingoptions_setcropandscalestrategy) | 设置解码选项的裁剪和缩放策略。 |
| [Image_ErrorCode OH_DecodingOptions_SetDesiredColorSpace(OH_DecodingOptions \*options, int32_t colorSpace)](#oh_decodingoptions_setdesiredcolorspace) | 设置解码期望得到的色彩空间。 |
| [Image_ErrorCode OH_DecodingOptions_GetPurgeableMode(OH_DecodingOptions \*options, OH_ImageSource_PurgeableMode \*mode)](#oh_decodingoptions_getpurgeablemode) | 获取解码创建PixelMap时请求的可回收内存模式。 |
| [Image_ErrorCode OH_DecodingOptions_SetPurgeableMode(OH_DecodingOptions \*options, OH_ImageSource_PurgeableMode mode)](#oh_decodingoptions_setpurgeablemode) | 设置解码创建PixelMap时请求的可回收内存模式。 |
| [Image_ErrorCode OH_DecodingOptions_GetDesiredColorSpace(OH_DecodingOptions \*options, int32_t \*colorSpace)](#oh_decodingoptions_getdesiredcolorspace) | 获取解码参数中设置的色彩空间。 |
| [Image_ErrorCode OH_DecodingOptions_SetCropRegion(OH_DecodingOptions \*options, Image_Region \*cropRegion)](#oh_decodingoptions_setcropregion) | 设置解码参数中的裁剪区域。 |
| [Image_ErrorCode OH_DecodingOptions_GetCropRegion(OH_DecodingOptions \*options, Image_Region \*cropRegion)](#oh_decodingoptions_getcropregion) | 获取解码参数中的裁剪区域。 |
| [Image_ErrorCode OH_DecodingOptions_Release(OH_DecodingOptions \*options)](#oh_decodingoptions_release) | 释放OH_DecodingOptions指针。 |
| [Image_ErrorCode OH_ImageSourceNative_CreateFromUri(char \*uri, size_t uriSize, OH_ImageSourceNative \*\*res)](#oh_imagesourcenative_createfromuri) | 通过uri创建OH_ImageSourceNative指针。 |
| [Image_ErrorCode OH_ImageSourceNative_CreateFromFd(int32_t fd, OH_ImageSourceNative \*\*res)](#oh_imagesourcenative_createfromfd) | 通过fd创建OH_ImageSourceNative指针。 |
| [Image_ErrorCode OH_ImageSourceNative_CreateFromData(uint8_t \*data, size_t dataSize, OH_ImageSourceNative \*\*res)](#oh_imagesourcenative_createfromdata) | 通过缓冲区数据创建OH_ImageSourceNative指针。 <br>data数据应该是未解码的数据，不要传入类似于RGBA，YUV的像素buffer数据。 <br>如果想通过像素buffer数据创建pixelMap，可以调用[OH_PixelmapNative_CreatePixelmap](capi-pixelmap-native-h.md#oh_pixelmapnative_createpixelmap)这一类接口。 <br>使用场景：适用于应用已经通过网络、文件或其他模块获取到完整编码图片数据的场景，例如JPEG、PNG、WebP等格式的二进制数据。该接口创建的是图片源对象，后续可继续调用 [OH_ImageSourceNative_GetImageInfo](capi-image-source-native-h.md#oh_imagesourcenative_getimageinfo)读取图片信息，或调用[OH_ImageSourceNative_CreatePixelmap](capi-image-source-native-h.md#oh_imagesourcenative_createpixelmap)解码为PixelMap。 <br>资源管理：成功创建的OH_ImageSourceNative对象由调用方持有，使用完成后必须调用[OH_ImageSourceNative_Release](capi-image-source-native-h.md#oh_imagesourcenative_release)释放。传入的data仍由调用方管理， 不应传入已经解码后的像素数据。 |
| [Image_ErrorCode OH_ImageSourceNative_CreateFromDataWithUserBuffer(uint8_t \*data, size_t datalength, OH_ImageSourceNative \*\*imageSource)](#oh_imagesourcenative_createfromdatawithuserbuffer) | 由数据缓存创建图片源。传入的数据缓存将在图片源对象中直接访问，在图片源对象的生命周期内，数据缓存需要保持可用。 <br>使用场景：适用于希望减少图片源创建过程中的数据拷贝，并且调用方能够保证输入缓冲区生命周期的场景。 <br>资源管理：在调用[OH_ImageSourceNative_Release](capi-image-source-native-h.md#oh_imagesourcenative_release)释放图片源对象之前，data指向的缓冲区不能被释放、复用或修改为其他图片数据。否则后续读取图片信息、解码或读取元数据时可能访问无效数据。 |
| [Image_ErrorCode OH_ImageSourceNative_CreateFromRawFile(RawFileDescriptor \*rawFile, OH_ImageSourceNative \*\*res)](#oh_imagesourcenative_createfromrawfile) | 通过图像资源文件的RawFileDescriptor创建OH_ImageSourceNative指针。 |
| [Image_ErrorCode OH_ImageSourceNative_CreatePixelmap(OH_ImageSourceNative \*source, OH_DecodingOptions \*options, OH_PixelmapNative \*\*pixelmap)](#oh_imagesourcenative_createpixelmap) | 通过图片解码参数创建OH_PixelmapNative指针。 <br>使用场景：适用于将JPEG、PNG、WebP、GIF单帧等编码图片解码为可读取、处理或再编码的PixelMap。解码前可通过OH_DecodingOptions设置帧序号、目标像素格式、目标尺寸、裁剪区域、期望动态范围等参数。 <br>使用约束：source、options和pixelmap均不能为空指针。调用前需先创建OH_ImageSourceNative对象；如需自定义解码参数，需先创建并设置OH_DecodingOptions对象。接口执行成功后， pixelmap指向新创建的OH_PixelmapNative对象；接口执行失败时，不应使用pixelmap指向的对象。 <br>资源管理：成功创建的OH_PixelmapNative对象由调用方持有，使用完成后应调用[OH_PixelmapNative_Destroy](capi-pixelmap-native-h.md#oh_pixelmapnative_destroy)释放。 OH_DecodingOptions和OH_ImageSourceNative对象不会因为创建PixelMap而自动释放，需要分别调用[OH_DecodingOptions_Release](capi-image-source-native-h.md#oh_decodingoptions_release)和 [OH_ImageSourceNative_Release](capi-image-source-native-h.md#oh_imagesourcenative_release)释放。 |
| [Image_ErrorCode OH_ImageSourceNative_CreatePixelmapUsingAllocator(OH_ImageSourceNative \*source, OH_DecodingOptions \*options, IMAGE_ALLOCATOR_TYPE allocator, OH_PixelmapNative \*\*pixelmap)](#oh_imagesourcenative_createpixelmapusingallocator) | 根据解码参数创建一个PixelMap，PixelMap使用的内存类型可以通过allocatorType来指定。 <br>默认情况下，系统会根据图像类型、图像大小、平台能力等选择内存类型。在处理通过此接口返回的PixelMap时，请始终考虑步幅（stride）的影响。 <br>使用场景：适用于调用方需要明确指定PixelMap内存类型的场景。例如，后续图像处理链路要求DMA内存时，可指定IMAGE_ALLOCATOR_TYPE_DMA。 <br>使用约束：source、options和pixelmap均不能为空指针。allocator需为[IMAGE_ALLOCATOR_TYPE](capi-image-source-native-h.md#image_allocator_type)中定义的有效枚举值。指定的内存类型可能受图片类型、图片大小、 系统版本和设备能力限制，接口可能返回IMAGE_SOURCE_UNSUPPORTED_ALLOCATOR_TYPE。 <br>资源管理：成功创建的PixelMap需要调用[OH_PixelmapNative_Destroy](capi-pixelmap-native-h.md#oh_pixelmapnative_destroy)释放。读取或写入像素数据时，不能假设每行字节数等于宽度乘以每像素字节数，应通过 [OH_PixelmapImageInfo_GetRowStride](capi-pixelmap-native-h.md#oh_pixelmapimageinfo_getrowstride)获取行跨距。 |
| [Image_ErrorCode OH_ImageSourceNative_CreatePixelmapList(OH_ImageSourceNative \*source, OH_DecodingOptions \*options, OH_PixelmapNative \*resVecPixMap[], size_t size)](#oh_imagesourcenative_createpixelmaplist) | 通过图片解码参数创建OH_PixelmapNative数组。 <br>注意，此接口会一次性解码全部帧，当帧数过多或单帧图像过大时，会占用较大内存，造成系统内存紧张，此种情况推荐使用Image组件显示动图，Image组件采用逐帧解码，占用内存比此接口少。 <br>使用场景：适用于需要一次性获取动图所有帧并自行处理的场景，例如生成缩略图序列、分析每帧内容或重新编码动图。仅播放动图时，不建议优先使用该接口。 <br>使用约束：source、options和resVecPixMap均不能为空指针。调用方需根据帧数准备足够长度的resVecPixMap数组，size应与数组可写入元素数量一致。调用前可通过 [OH_ImageSourceNative_GetFrameCount](capi-image-source-native-h.md#oh_imagesourcenative_getframecount)查询帧数。 <br>资源管理：resVecPixMap数组由调用方提供，数组中的每个OH_PixelmapNative对象创建成功后都由调用方持有。使用完成后，需要逐个调用[OH_PixelmapNative_Destroy](capi-pixelmap-native-h.md#oh_pixelmapnative_destroy)释放。 如果接口返回失败，也应检查数组中已写入的非空PixelMap指针并释放。 |
| [Image_ErrorCode OH_ImageSourceNative_CreatePicture(OH_ImageSourceNative \*source, OH_DecodingOptionsForPicture \*options, OH_PictureNative \*\*picture)](#oh_imagesourcenative_createpicture) | 通过图片解码创建OH_PictureNative指针。 <br>使用约束：source、options和picture均不能为空指针。 |
| [Image_ErrorCode OH_ImageSourceNative_CreatePictureAtIndex(OH_ImageSourceNative \*source, uint32_t index, OH_PictureNative \*\*picture)](#oh_imagesourcenative_createpictureatindex) | 通过指定序号的图片解码创建OH_PictureNative指针。 |
| [Image_ErrorCode OH_ImageSourceNative_GetDelayTimeList(OH_ImageSourceNative \*source, int32_t \*delayTimeList, size_t size)](#oh_imagesourcenative_getdelaytimelist) | 获取图像延迟时间数组。 |
| [Image_ErrorCode OH_ImageSourceNative_GetImageInfo(OH_ImageSourceNative \*source, int32_t index, OH_ImageSource_Info \*info)](#oh_imagesourcenative_getimageinfo) | 获取指定序号的图片信息。 |
| [Image_ErrorCode OH_ImageSourceNative_GetImageProperty(OH_ImageSourceNative \*source, Image_String \*key, Image_String \*value)](#oh_imagesourcenative_getimageproperty) | 获取图片指定属性键的值。 <br>该接口获取到的value.data缺少字符串结束符'\0'，请谨慎使用。 |
| [Image_ErrorCode OH_ImageSourceNative_GetImagePropertyWithNull(OH_ImageSourceNative \*source, Image_String \*key, Image_String \*value)](#oh_imagesourcenative_getimagepropertywithnull) | 获取图像属性值。输出的value.data以字符串结束符'\0'结尾。 <br>使用场景：适用于读取字符串形式的图像属性，例如图片方向、拍摄时间、设备信息等。与[OH_ImageSourceNative_GetImageProperty](capi-image-source-native-h.md#oh_imagesourcenative_getimageproperty)相比，本接口返回的value.data以'\0'结尾， 更适合直接按C字符串处理。 <br>使用约束：source、key和value均不能为空指针。调用前应将value.data置为NULL、value.size置为0。接口执行成功后，可通过value.data和value.size读取属性值；接口执行失败时， 不应读取value.data。 <br>资源管理：接口执行成功后，value.data由系统分配，调用方使用完成后必须调用free()释放。 |
| [Image_ErrorCode OH_ImageSourceNative_ModifyImageProperty(OH_ImageSourceNative \*source, Image_String \*key, Image_String \*value)](#oh_imagesourcenative_modifyimageproperty) | 通过指定的键修改图片属性的值。 <br>使用场景：适用于修改ImageSource中的图像属性，例如方向、用户注释等字符串属性。对于短整型、长整型、浮点型、数组或二进制对象类型的属性，优先使用对应的ModifyImagePropertyShort、 ModifyImagePropertyLong、ModifyImagePropertyDouble、ModifyImagePropertyIntArray、 ModifyImagePropertyDoubleArray或ModifyImagePropertyBlob接口，避免类型不匹配。 <br>资源管理：key和value指向的内存由调用方管理，接口不会接管其生命周期。修改后的属性保存在当前ImageSource对象中；如需生成包含修改后属性的图片文件或图片数据，需要结合编码接口重新输出。 |
| [Image_ErrorCode OH_ImageSourceNative_GetFrameCount(OH_ImageSourceNative \*source, uint32_t \*frameCount)](#oh_imagesourcenative_getframecount) | 获取图像帧数。 |
| [Image_ErrorCode OH_ImageSourceNative_Release(OH_ImageSourceNative \*source)](#oh_imagesourcenative_release) | 释放OH_ImageSourceNative指针。 <br>资源管理：由OH_ImageSourceNative_CreateFromUri、OH_ImageSourceNative_CreateFromFd、OH_ImageSourceNative_CreateFromData、 OH_ImageSourceNative_CreateFromDataWithUserBuffer或OH_ImageSourceNative_CreateFromRawFile成功创建的对象，都应在不再使用时调用本接口释放。 释放后不得再将该source传入读取图片信息、解码、读取或修改属性等接口。释放ImageSource不会自动释放已经创建出的OH_PixelmapNative、OH_PictureNative或OH_ImageRawData对象， 这些对象需要分别调用对应释放接口。 |
| [Image_ErrorCode OH_DecodingOptionsForPicture_Create(OH_DecodingOptionsForPicture \*\*options)](#oh_decodingoptionsforpicture_create) | 创建OH_DecodingOptionsForPicture指针。 <br>使用约束：options不能为空指针。接口返回失败时，输出参数的内容不能在后续流程中继续使用。 |
| [Image_ErrorCode OH_DecodingOptionsForPicture_GetDesiredAuxiliaryPictures(OH_DecodingOptionsForPicture \*options, Image_AuxiliaryPictureType \*\*desiredAuxiliaryPictures, size_t \*length)](#oh_decodingoptionsforpicture_getdesiredauxiliarypictures) | 获取解码时设置的期望辅助图（期望解码出的picture包含的辅助图）。 <br>使用约束：options、desiredAuxiliaryPictures和length均不能为空指针。未设置期望辅助图时，接口返回IMAGE_BAD_PARAMETER。 <br>资源管理：接口成功返回的desiredAuxiliaryPictures数组由接口分配，使用完成后调用方应使用delete[]释放。 |
| [Image_ErrorCode OH_DecodingOptionsForPicture_SetDesiredAuxiliaryPictures(OH_DecodingOptionsForPicture \*options, Image_AuxiliaryPictureType \*desiredAuxiliaryPictures, size_t length)](#oh_decodingoptionsforpicture_setdesiredauxiliarypictures) | 设置解码选项中的期望辅助图。 <br>使用约束：options和desiredAuxiliaryPictures均不能为空指针，length必须大于0， desiredAuxiliaryPictures数组中的辅助图类型必须为当前支持的Image_AuxiliaryPictureType。 <br>资源管理：接口会将传入数组中的辅助图类型保存到OH_DecodingOptionsForPicture对象中，不会持有传入的数组指针，接口返回后调用方可自行释放或复用该数组。多次调用该接口时， 新传入的辅助图类型会追加到已有集合中；重复类型只保留一份。 |
| [Image_ErrorCode OH_DecodingOptionsForPicture_Release(OH_DecodingOptionsForPicture \*options)](#oh_decodingoptionsforpicture_release) | 释放OH_DecodingOptionsForPicture指针。 |
| [Image_ErrorCode OH_ImageSourceNative_GetSupportedFormats(Image_MimeType\*\* supportedFormats, size_t\* length)](#oh_imagesourcenative_getsupportedformats) | 获取支持解码的图片格式。 <br>使用场景：适用于在创建图片源或展示格式选择前，动态查询当前系统支持的解码格式。部分格式的解码能力可能和系统版本、设备能力有关，建议以该接口返回结果为准。 |
| [Image_ErrorCode OH_ImageSourceNative_GetImagePropertyShort(OH_ImageSourceNative \*source, Image_String \*key, uint16_t \*value)](#oh_imagesourcenative_getimagepropertyshort) | 以短整型类型获取图像属性的值。 |
| [Image_ErrorCode OH_ImageSourceNative_GetImagePropertyLong(OH_ImageSourceNative \*source, Image_String \*key, uint32_t \*value)](#oh_imagesourcenative_getimagepropertylong) | 以长整型类型获取图像属性的值。 |
| [Image_ErrorCode OH_ImageSourceNative_GetImagePropertyDouble(OH_ImageSourceNative \*source, Image_String \*key, double \*value)](#oh_imagesourcenative_getimagepropertydouble) | 以浮点型类型获取图像属性的值。 |
| [Image_ErrorCode OH_ImageSourceNative_GetImagePropertyArraySize(OH_ImageSourceNative \*source, Image_String \*key, size_t \*size)](#oh_imagesourcenative_getimagepropertyarraysize) | 获取数组类型属性的数组长度或字符串类型属性的字符串长度。 <br>使用场景：适用于读取字符串、数组或二进制对象类型的图像属性前，先查询需要分配的缓冲区大小。典型流程为：先调用本接口获取长度，再由调用方分配缓冲区，最后调用 [OH_ImageSourceNative_GetImagePropertyString](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertystring)、[OH_ImageSourceNative_GetImagePropertyIntArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyintarray)、 [OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)或[OH_ImageSourceNative_GetImagePropertyBlob](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyblob)读取实际内容。 <br>资源管理：本接口不分配属性值缓冲区。后续读取属性值时，如果缓冲区由调用方分配，则由调用方释放；如果使用[OH_ImageSourceNative_GetImageProperty](capi-image-source-native-h.md#oh_imagesourcenative_getimageproperty)或 [OH_ImageSourceNative_GetImagePropertyWithNull](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertywithnull)由系统分配value->data，使用完成后必须调用free()释放。 |
| [Image_ErrorCode OH_ImageSourceNative_GetImagePropertyString(OH_ImageSourceNative \*source, Image_String \*key, char \*value, size_t size)](#oh_imagesourcenative_getimagepropertystring) | 以字符串类型获取图像属性的值。 |
| [Image_ErrorCode OH_ImageSourceNative_GetImagePropertyIntArray(OH_ImageSourceNative \*source, Image_String \*key, int32_t \*value, size_t size)](#oh_imagesourcenative_getimagepropertyintarray) | 以整型数组类型获取图像属性的值。 |
| [Image_ErrorCode OH_ImageSourceNative_GetImagePropertyDoubleArray(OH_ImageSourceNative \*source, Image_String \*key, double \*value, size_t size)](#oh_imagesourcenative_getimagepropertydoublearray) | 以浮点型数组类型获取图像属性的值。 |
| [Image_ErrorCode OH_ImageSourceNative_GetImagePropertyBlob(OH_ImageSourceNative \*source, Image_String \*key, void \*value, size_t size)](#oh_imagesourcenative_getimagepropertyblob) | 以二进制对象类型获取图像属性的值。 |
| [Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyShort(OH_ImageSourceNative \*source, Image_String \*key, uint16_t value)](#oh_imagesourcenative_modifyimagepropertyshort) | 修改图像属性中短整型的值。 |
| [Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyLong(OH_ImageSourceNative \*source, Image_String \*key, uint32_t value)](#oh_imagesourcenative_modifyimagepropertylong) | 修改图像属性中长整型的值。 |
| [Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyDouble(OH_ImageSourceNative \*source, Image_String \*key, double value)](#oh_imagesourcenative_modifyimagepropertydouble) | 修改图像属性中浮点型的值。 |
| [Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyIntArray(OH_ImageSourceNative \*source, Image_String \*key, int32_t \*value, size_t size)](#oh_imagesourcenative_modifyimagepropertyintarray) | 修改图像属性中整型数组型的值。 |
| [Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyDoubleArray(OH_ImageSourceNative \*source, Image_String \*key, double \*value, size_t size)](#oh_imagesourcenative_modifyimagepropertydoublearray) | 修改图像属性中浮点型数组型的值。 |
| [Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyBlob(OH_ImageSourceNative \*source, Image_String \*key, void \*value, size_t size)](#oh_imagesourcenative_modifyimagepropertyblob) | 修改图像属性中二进制对象的值。 |
| [Image_ErrorCode OH_ImageSourceNative_CreateImageRawData(const OH_ImageSourceNative \*source, OH_ImageRawData \*\*rawData)](#oh_imagesourcenative_createimagerawdata) | 从图像中获取rawData对象。rawData对象通常占用大量内存，因为它包含来自相机的原始数据。 <br>当不再使用rawData对象时，请及时调用[OH_ImageSourceNative_DestroyImageRawData](capi-image-source-native-h.md#oh_imagesourcenative_destroyimagerawdata)方法销毁，以释放内存资源。 <br>使用场景：适用于从包含原始图像数据的图片源中读取rawData，并交给自定义图像处理、算法分析或保存链路使用。普通图片显示或常规像素处理场景，通常应使用 [OH_ImageSourceNative_CreatePixelmap](capi-image-source-native-h.md#oh_imagesourcenative_createpixelmap)解码为PixelMap。 <br>资源管理：成功创建的OH_ImageRawData对象由调用方持有，使用完成后必须调用[OH_ImageSourceNative_DestroyImageRawData](capi-image-source-native-h.md#oh_imagesourcenative_destroyimagerawdata)销毁。 rawData对象和OH_ImageSourceNative对象生命周期相互独立，释放ImageSource不会自动销毁rawData。 |
| [Image_ErrorCode OH_ImageSourceNative_GetBufferFromRawData(const OH_ImageRawData \*rawData, uint8_t \*\*data, size_t \*length)](#oh_imagesourcenative_getbufferfromrawdata) | Gets binary data from the rawData object. |
| [Image_ErrorCode OH_ImageSourceNative_GetBitsPerPixelFromRawData(const OH_ImageRawData \*rawData, uint8_t \*bitsPerPixel)](#oh_imagesourcenative_getbitsperpixelfromrawdata) | 获取缓冲区数据中每个像素实际占用的位数。 |
| [Image_ErrorCode OH_ImageSourceNative_DestroyImageRawData(OH_ImageRawData \*rawData)](#oh_imagesourcenative_destroyimagerawdata) | 销毁rawData对象。 <br>资源管理：该接口只销毁OH_ImageRawData对象及其内部资源，不会释放OH_ImageSourceNative对象。销毁后，之前通过 [OH_ImageSourceNative_GetBufferFromRawData](capi-image-source-native-h.md#oh_imagesourcenative_getbufferfromrawdata)获取到的data地址立即失效。 |

## 枚举类型说明

### IMAGE_DYNAMIC_RANGE

```c
enum IMAGE_DYNAMIC_RANGE
```

**描述：**

解码指定期望动态范围。

<!--Device-enum IMAGE_DYNAMIC_RANGE--><!--Device-enum IMAGE_DYNAMIC_RANGE-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| IMAGE_DYNAMIC_RANGE_AUTO = 0 | 根据图片自适应处理。<br><!--Device-IMAGE_DYNAMIC_RANGE_AUTO = 0--><!--Device-IMAGE_DYNAMIC_RANGE_AUTO = 0-End--> |
| IMAGE_DYNAMIC_RANGE_SDR = 1 | 标准动态范围。<br><!--Device-IMAGE_DYNAMIC_RANGE_SDR = 1--><!--Device-IMAGE_DYNAMIC_RANGE_SDR = 1-End--> |
| IMAGE_DYNAMIC_RANGE_HDR = 2 | 高动态范围。<br><!--Device-IMAGE_DYNAMIC_RANGE_HDR = 2--><!--Device-IMAGE_DYNAMIC_RANGE_HDR = 2-End--> |

### OH_ImageSource_PurgeableMode

```c
enum OH_ImageSource_PurgeableMode
```

**描述：**

解码创建PixelMap对象时请求的可回收内存模式。

<!--Device-enum OH_ImageSource_PurgeableMode--><!--Device-enum OH_ImageSource_PurgeableMode-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_IMAGESOURCE_PURGEABLE_MODE_NONE = 0 | 不请求关联可回收内存。<br>**起始版本：** 26.1.0<br><!--Device-OH_IMAGESOURCE_PURGEABLE_MODE_NONE = 0--><!--Device-OH_IMAGESOURCE_PURGEABLE_MODE_NONE = 0-End--> |
| OH_IMAGESOURCE_PURGEABLE_MODE_REBUILD = 1 | 请求关联可回收内存，内存回收后可重建。关联失败不影响解码成功，仍返回普通PixelMap对象。 成功关联时为调用方提供一次内存驻留计数。<br>**起始版本：** 26.1.0<br><!--Device-OH_IMAGESOURCE_PURGEABLE_MODE_REBUILD = 1--><!--Device-OH_IMAGESOURCE_PURGEABLE_MODE_REBUILD = 1-End--> |

### IMAGE_ALLOCATOR_TYPE

```c
enum IMAGE_ALLOCATOR_TYPE
```

**描述：**

用于分配PixelMap内存的分配器类型。

<!--Device-enum IMAGE_ALLOCATOR_TYPE--><!--Device-enum IMAGE_ALLOCATOR_TYPE-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 15

| 枚举项 | 描述 |
| -- | -- |
| IMAGE_ALLOCATOR_TYPE_AUTO = 0 | 由系统决定使用DMA内存或共享内存来创建PixelMap。<br><!--Device-IMAGE_ALLOCATOR_TYPE_AUTO = 0--><!--Device-IMAGE_ALLOCATOR_TYPE_AUTO = 0-End--> |
| IMAGE_ALLOCATOR_TYPE_DMA = 1 | 使用DMA内存来创建PixelMap。<br><!--Device-IMAGE_ALLOCATOR_TYPE_DMA = 1--><!--Device-IMAGE_ALLOCATOR_TYPE_DMA = 1-End--> |
| IMAGE_ALLOCATOR_TYPE_SHARE_MEMORY = 2 | 使用共享内存来创建PixelMap。<br><!--Device-IMAGE_ALLOCATOR_TYPE_SHARE_MEMORY = 2--><!--Device-IMAGE_ALLOCATOR_TYPE_SHARE_MEMORY = 2-End--> |

### Image_CropAndScaleStrategy

```c
enum Image_CropAndScaleStrategy
```

**描述：**

在同时指定desiredSize和desiredRegion时执行裁剪和缩放的策略。 <br>如果在配置解码选项[OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md)时，未填入参数Image_CropAndScaleStrategy，并且同时设置了desiredRegion和desiredSize， 由于系统对于不同图片格式采用的解码算法不同，最终解码效果将略有差异。 <br>例如原始图片大小200x200，传入desiredSize:{width: 150, height: 150}，desiredRegion:{x: 0, y: 0, width: 100, height: 100}， 即预期解码原图左上角1/4区域，最终将pixelMap大小缩放至150x150返回。 <br>对于jpeg、webp图片（部分dng图片解码时会优先解码图片中的jpeg预览图，在此场景下也会被视为jpeg图片格式）会先进行下采样，例如按照7/8下采样，再基于175x175的图片大小进行区域裁剪， 因此最终的区域内容稍大于原图的左上角1/4区域。 <br>对于svg图片，由于是矢量图，可以任意缩放不损失清晰度，在解码时会根据desiredSize与原图Size的比例选择缩放比例，再基于缩放后的图片大小进行区域裁剪，因此最终返回的解码区域会有所差异。 <br>针对该场景，建议在解码选项同时设置了desiredRegion与desiredSize时，参数Image_CropAndScaleStrategy应传入CROP_FIRST参数保证效果一致。

<!--Device-enum Image_CropAndScaleStrategy--><!--Device-enum Image_CropAndScaleStrategy-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 18

| 枚举项 | 描述 |
| -- | -- |
| IMAGE_CROP_AND_SCALE_STRATEGY_SCALE_FIRST = 1 | 先缩放，后裁剪。<br>**起始版本：** 18<br><!--Device-IMAGE_CROP_AND_SCALE_STRATEGY_SCALE_FIRST = 1--><!--Device-IMAGE_CROP_AND_SCALE_STRATEGY_SCALE_FIRST = 1-End--> |
| IMAGE_CROP_AND_SCALE_STRATEGY_CROP_FIRST = 2 | 先裁剪，后缩放。<br>**起始版本：** 18<br><!--Device-IMAGE_CROP_AND_SCALE_STRATEGY_CROP_FIRST = 2--><!--Device-IMAGE_CROP_AND_SCALE_STRATEGY_CROP_FIRST = 2-End--> |


## 函数说明

### OH_ImageSourceInfo_Create()

```c
Image_ErrorCode OH_ImageSourceInfo_Create(OH_ImageSource_Info **info)
```

**描述：**

创建OH_ImageSource_Info指针。

<!--Device-Image_ErrorCode OH_ImageSourceInfo_Create(OH_ImageSource_Info **info)--><!--Device-Image_ErrorCode OH_ImageSourceInfo_Create(OH_ImageSource_Info **info)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**资源释放：** [OH_ImageSourceInfo_Release](#oh_imagesourceinfo_release)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSource_Info](capi-image-nativemodule-oh-imagesource-info.md) \*\*info | 被操作的OH_ImageSource_Info指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_ImageSourceInfo_GetWidth()

```c
Image_ErrorCode OH_ImageSourceInfo_GetWidth(OH_ImageSource_Info *info, uint32_t *width)
```

**描述：**

获取图片的宽。对于没有width标签的SVG图片，返回默认值0。

<!--Device-Image_ErrorCode OH_ImageSourceInfo_GetWidth(OH_ImageSource_Info *info, uint32_t *width)--><!--Device-Image_ErrorCode OH_ImageSourceInfo_GetWidth(OH_ImageSource_Info *info, uint32_t *width)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSource_Info](capi-image-nativemodule-oh-imagesource-info.md) \*info | 被操作的OH_ImageSource_Info指针。 |
| uint32_t \*width | 图片的宽，单位为像素（px）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_ImageSourceInfo_GetHeight()

```c
Image_ErrorCode OH_ImageSourceInfo_GetHeight(OH_ImageSource_Info *info, uint32_t *height)
```

**描述：**

获取图片的高。对于没有height标签的SVG图片，返回默认值0。

<!--Device-Image_ErrorCode OH_ImageSourceInfo_GetHeight(OH_ImageSource_Info *info, uint32_t *height)--><!--Device-Image_ErrorCode OH_ImageSourceInfo_GetHeight(OH_ImageSource_Info *info, uint32_t *height)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSource_Info](capi-image-nativemodule-oh-imagesource-info.md) \*info | 被操作的OH_ImageSource_Info指针。 |
| uint32_t \*height | 图片的高，单位为像素（px）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_ImageSourceInfo_GetDynamicRange()

```c
Image_ErrorCode OH_ImageSourceInfo_GetDynamicRange(OH_ImageSource_Info *info, bool *isHdr)
```

**描述：**

获取图片是否为高动态范围的信息。

<!--Device-Image_ErrorCode OH_ImageSourceInfo_GetDynamicRange(OH_ImageSource_Info *info, bool *isHdr)--><!--Device-Image_ErrorCode OH_ImageSourceInfo_GetDynamicRange(OH_ImageSource_Info *info, bool *isHdr)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSource_Info](capi-image-nativemodule-oh-imagesource-info.md) \*info | 被操作的OH_ImageSource_Info指针。 |
| bool \*isHdr | 表示是否为高动态范围（HDR）的信息。true表示是高动态范围的信息，false表示不是高动态范围的信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数校验错误。 |

### OH_ImageSourceInfo_GetMimeType()

```c
Image_ErrorCode OH_ImageSourceInfo_GetMimeType(OH_ImageSource_Info *info, Image_MimeType *mimetype)
```

**描述：**

获取图片源的MIME类型。

<!--Device-Image_ErrorCode OH_ImageSourceInfo_GetMimeType(OH_ImageSource_Info *info, Image_MimeType *mimetype)--><!--Device-Image_ErrorCode OH_ImageSourceInfo_GetMimeType(OH_ImageSource_Info *info, Image_MimeType *mimetype)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSource_Info](capi-image-nativemodule-oh-imagesource-info.md) \*info | OH_ImageSource_Info指针。 |
| [Image_MimeType](capi-image-nativemodule-image-string.md) \*mimetype | Pointer to the MIME type of the image source. |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：参数错误，INFO或者MIME类型为空。 |

### OH_ImageSourceInfo_Release()

```c
Image_ErrorCode OH_ImageSourceInfo_Release(OH_ImageSource_Info *info)
```

**描述：**

释放OH_ImageSource_Info指针。调用该接口后，通过OH_ImageSourceInfo_GetMimeType()获取到的mimeType.data会失效；如需在释放后继续使用MIME类型数据， 应在释放前自行深拷贝。

<!--Device-Image_ErrorCode OH_ImageSourceInfo_Release(OH_ImageSource_Info *info)--><!--Device-Image_ErrorCode OH_ImageSourceInfo_Release(OH_ImageSource_Info *info)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSource_Info](capi-image-nativemodule-oh-imagesource-info.md) \*info | 被操作的OH_ImageSource_Info指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_DecodingOptions_Create()

```c
Image_ErrorCode OH_DecodingOptions_Create(OH_DecodingOptions **options)
```

**描述：**

创建OH_DecodingOptions指针。

<!--Device-Image_ErrorCode OH_DecodingOptions_Create(OH_DecodingOptions **options)--><!--Device-Image_ErrorCode OH_DecodingOptions_Create(OH_DecodingOptions **options)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**资源释放：** [OH_DecodingOptions_Release](#oh_decodingoptions_release)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*\*options | 被操作的OH_DecodingOptions指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_DecodingOptions_GetPixelFormat()

```c
Image_ErrorCode OH_DecodingOptions_GetPixelFormat(OH_DecodingOptions *options, int32_t *pixelFormat)
```

**描述：**

获取pixel格式。

<!--Device-Image_ErrorCode OH_DecodingOptions_GetPixelFormat(OH_DecodingOptions *options, int32_t *pixelFormat)--><!--Device-Image_ErrorCode OH_DecodingOptions_GetPixelFormat(OH_DecodingOptions *options, int32_t *pixelFormat)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 被操作的OH_DecodingOptions指针。 |
| int32_t \*pixelFormat | pixel格式[PIXEL_FORMAT](capi-pixelmap-native-h.md#pixel_format)，默认值为RGBA_8888。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_DecodingOptions_SetPixelFormat()

```c
Image_ErrorCode OH_DecodingOptions_SetPixelFormat(OH_DecodingOptions *options, int32_t pixelFormat)
```

**描述：**

设置pixel格式。

<!--Device-Image_ErrorCode OH_DecodingOptions_SetPixelFormat(OH_DecodingOptions *options, int32_t pixelFormat)--><!--Device-Image_ErrorCode OH_DecodingOptions_SetPixelFormat(OH_DecodingOptions *options, int32_t pixelFormat)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 被操作的OH_DecodingOptions指针。 |
| int32_t pixelFormat | pixel格式[PIXEL_FORMAT](capi-pixelmap-native-h.md#pixel_format)，默认值为RGBA_8888。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_DecodingOptions_GetIndex()

```c
Image_ErrorCode OH_DecodingOptions_GetIndex(OH_DecodingOptions *options, uint32_t *index)
```

**描述：**

获取解码图片序号。

<!--Device-Image_ErrorCode OH_DecodingOptions_GetIndex(OH_DecodingOptions *options, uint32_t *index)--><!--Device-Image_ErrorCode OH_DecodingOptions_GetIndex(OH_DecodingOptions *options, uint32_t *index)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 被操作的OH_DecodingOptions指针。 |
| uint32_t \*index | 解码图片序号，默认值为0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_DecodingOptions_SetIndex()

```c
Image_ErrorCode OH_DecodingOptions_SetIndex(OH_DecodingOptions *options, uint32_t index)
```

**描述：**

设置解码图片序号。

<!--Device-Image_ErrorCode OH_DecodingOptions_SetIndex(OH_DecodingOptions *options, uint32_t index)--><!--Device-Image_ErrorCode OH_DecodingOptions_SetIndex(OH_DecodingOptions *options, uint32_t index)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 被操作的OH_DecodingOptions指针。 |
| uint32_t index | 解码图片序号，默认值为0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_DecodingOptions_GetRotate()

```c
Image_ErrorCode OH_DecodingOptions_GetRotate(OH_DecodingOptions *options, float *rotate)
```

**描述：**

获取旋转角度。

<!--Device-Image_ErrorCode OH_DecodingOptions_GetRotate(OH_DecodingOptions *options, float *rotate)--><!--Device-Image_ErrorCode OH_DecodingOptions_GetRotate(OH_DecodingOptions *options, float *rotate)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 被操作的OH_DecodingOptions指针。 |
| float \*rotate | 旋转角度，单位为角度（deg），默认值为0。取值范围为[0, 360]。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_DecodingOptions_SetRotate()

```c
Image_ErrorCode OH_DecodingOptions_SetRotate(OH_DecodingOptions *options, float rotate)
```

**描述：**

设置旋转角度。

<!--Device-Image_ErrorCode OH_DecodingOptions_SetRotate(OH_DecodingOptions *options, float rotate)--><!--Device-Image_ErrorCode OH_DecodingOptions_SetRotate(OH_DecodingOptions *options, float rotate)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 被操作的OH_DecodingOptions指针。 |
| float rotate | 旋转角度，单位为角度（deg），默认值为0。取值范围为[0, 360]。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_DecodingOptions_GetDesiredSize()

```c
Image_ErrorCode OH_DecodingOptions_GetDesiredSize(OH_DecodingOptions *options, Image_Size *desiredSize)
```

**描述：**

获取期望输出大小。

<!--Device-Image_ErrorCode OH_DecodingOptions_GetDesiredSize(OH_DecodingOptions *options, Image_Size *desiredSize)--><!--Device-Image_ErrorCode OH_DecodingOptions_GetDesiredSize(OH_DecodingOptions *options, Image_Size *desiredSize)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 被操作的OH_DecodingOptions指针。 |
| [Image_Size](capi-image-nativemodule-image-size.md) \*desiredSize | 期望输出大小，默认为原始图片尺寸。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_DecodingOptions_SetDesiredSize()

```c
Image_ErrorCode OH_DecodingOptions_SetDesiredSize(OH_DecodingOptions *options, Image_Size *desiredSize)
```

**描述：**

设置期望输出大小。desiredSize参数决定解码得到的PixelMap大小，且宽、高须为正整数。若与原尺寸比例不一致，则会进行拉伸/缩放到指定尺寸。默认为原始尺寸。

<!--Device-Image_ErrorCode OH_DecodingOptions_SetDesiredSize(OH_DecodingOptions *options, Image_Size *desiredSize)--><!--Device-Image_ErrorCode OH_DecodingOptions_SetDesiredSize(OH_DecodingOptions *options, Image_Size *desiredSize)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 被操作的OH_DecodingOptions指针。 |
| [Image_Size](capi-image-nativemodule-image-size.md) \*desiredSize | 期望输出大小，默认为原始图片尺寸。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_DecodingOptions_GetDesiredRegion()

```c
Image_ErrorCode OH_DecodingOptions_GetDesiredRegion(OH_DecodingOptions *options, Image_Region *desiredRegion)
```

**描述：**

获取解码区域。 <br>由于对应SetDesiredRegion接口无法满足区域解码诉求，从API version 19开始，推荐配套使用[OH_DecodingOptions_GetCropRegion](capi-image-source-native-h.md#oh_decodingoptions_getcropregion)接口替代。

<!--Device-Image_ErrorCode OH_DecodingOptions_GetDesiredRegion(OH_DecodingOptions *options, Image_Region *desiredRegion)--><!--Device-Image_ErrorCode OH_DecodingOptions_GetDesiredRegion(OH_DecodingOptions *options, Image_Region *desiredRegion)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 被操作的OH_DecodingOptions指针。 |
| [Image_Region](capi-image-nativemodule-image-region.md) \*desiredRegion | 解码区域，默认为完整图片大小的区域。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_DecodingOptions_SetDesiredRegion()

```c
Image_ErrorCode OH_DecodingOptions_SetDesiredRegion(OH_DecodingOptions *options, Image_Region *desiredRegion)
```

**描述：**

设置解码区域。 <br>实际解码结果会按照原图解码，无区域解码效果。从API version 19开始，推荐使用接口[OH_DecodingOptions_SetCropRegion](capi-image-source-native-h.md#oh_decodingoptions_setcropregion)替代。

<!--Device-Image_ErrorCode OH_DecodingOptions_SetDesiredRegion(OH_DecodingOptions *options, Image_Region *desiredRegion)--><!--Device-Image_ErrorCode OH_DecodingOptions_SetDesiredRegion(OH_DecodingOptions *options, Image_Region *desiredRegion)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 被操作的OH_DecodingOptions指针。 |
| [Image_Region](capi-image-nativemodule-image-region.md) \*desiredRegion | 解码区域，默认为完整图片大小的区域。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_DecodingOptions_GetDesiredDynamicRange()

```c
Image_ErrorCode OH_DecodingOptions_GetDesiredDynamicRange(OH_DecodingOptions *options, int32_t *desiredDynamicRange)
```

**描述：**

获取解码时设置的期望动态范围。

<!--Device-Image_ErrorCode OH_DecodingOptions_GetDesiredDynamicRange(OH_DecodingOptions *options, int32_t *desiredDynamicRange)--><!--Device-Image_ErrorCode OH_DecodingOptions_GetDesiredDynamicRange(OH_DecodingOptions *options, int32_t *desiredDynamicRange)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 被操作的OH_DecodingOptions指针。 |
| int32_t \*desiredDynamicRange | 期望的动态范围值[IMAGE_DYNAMIC_RANGE](capi-image-source-native-h.md#image_dynamic_range)，默认值为SDR。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数校验错误。 |

### OH_DecodingOptions_SetDesiredDynamicRange()

```c
Image_ErrorCode OH_DecodingOptions_SetDesiredDynamicRange(OH_DecodingOptions *options, int32_t desiredDynamicRange)
```

**描述：**

设置解码时的期望动态范围。

<!--Device-Image_ErrorCode OH_DecodingOptions_SetDesiredDynamicRange(OH_DecodingOptions *options, int32_t desiredDynamicRange)--><!--Device-Image_ErrorCode OH_DecodingOptions_SetDesiredDynamicRange(OH_DecodingOptions *options, int32_t desiredDynamicRange)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 被操作的OH_DecodingOptions指针。 |
| int32_t desiredDynamicRange | 期望的动态范围值[IMAGE_DYNAMIC_RANGE](capi-image-source-native-h.md#image_dynamic_range)，默认值为SDR。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数校验错误。 |

### OH_DecodingOptions_GetCropAndScaleStrategy()

```c
Image_ErrorCode OH_DecodingOptions_GetCropAndScaleStrategy(OH_DecodingOptions *options, int32_t *cropAndScaleStrategy)
```

**描述：**

获取解码选项的裁剪和缩放策略。

<!--Device-Image_ErrorCode OH_DecodingOptions_GetCropAndScaleStrategy(OH_DecodingOptions *options, int32_t *cropAndScaleStrategy)--><!--Device-Image_ErrorCode OH_DecodingOptions_GetCropAndScaleStrategy(OH_DecodingOptions *options, int32_t *cropAndScaleStrategy)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 被操作的OH_DecodingOptions指针。 |
| int32_t \*cropAndScaleStrategy | 指向在同时指定desiredSize和desiredRegion时执行裁剪和缩放策略的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：options或者cropAndScaleStrategy为空指针。 |

### OH_DecodingOptions_SetCropAndScaleStrategy()

```c
Image_ErrorCode OH_DecodingOptions_SetCropAndScaleStrategy(OH_DecodingOptions *options, int32_t cropAndScaleStrategy)
```

**描述：**

设置解码选项的裁剪和缩放策略。

<!--Device-Image_ErrorCode OH_DecodingOptions_SetCropAndScaleStrategy(OH_DecodingOptions *options, int32_t cropAndScaleStrategy)--><!--Device-Image_ErrorCode OH_DecodingOptions_SetCropAndScaleStrategy(OH_DecodingOptions *options, int32_t cropAndScaleStrategy)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 被操作的OH_DecodingOptions指针。 |
| int32_t cropAndScaleStrategy | 在同时指定desiredSize和desiredRegion时执行裁剪和缩放的策略。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：options空指针或者cropAndScaleStrategy取值不在Image_CropAndScaleStrategy枚举值定义之中。 |

### OH_DecodingOptions_SetDesiredColorSpace()

```c
Image_ErrorCode OH_DecodingOptions_SetDesiredColorSpace(OH_DecodingOptions *options, int32_t colorSpace)
```

**描述：**

设置解码期望得到的色彩空间。

<!--Device-Image_ErrorCode OH_DecodingOptions_SetDesiredColorSpace(OH_DecodingOptions *options, int32_t colorSpace)--><!--Device-Image_ErrorCode OH_DecodingOptions_SetDesiredColorSpace(OH_DecodingOptions *options, int32_t colorSpace)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 解码参数。 |
| int32_t colorSpace | 期望的色彩空间，参考[ColorSpaceName](../../apis-arkgraphics2d/c-apis/capi-native-color-space-manager-h.md#colorspacename)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：参数错误。options为空，或者传入了不支持的colorSpace。 |

### OH_DecodingOptions_GetPurgeableMode()

```c
Image_ErrorCode OH_DecodingOptions_GetPurgeableMode(OH_DecodingOptions *options, OH_ImageSource_PurgeableMode *mode)
```

**描述：**

获取解码创建PixelMap时请求的可回收内存模式。

<!--Device-Image_ErrorCode OH_DecodingOptions_GetPurgeableMode(OH_DecodingOptions *options, OH_ImageSource_PurgeableMode *mode)--><!--Device-Image_ErrorCode OH_DecodingOptions_GetPurgeableMode(OH_DecodingOptions *options, OH_ImageSource_PurgeableMode *mode)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 解码参数。 |
| [OH_ImageSource_PurgeableMode](capi-image-source-native-h.md#oh_imagesource_purgeablemode) \*mode | 解码参数中设置的可回收内存模式。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode):操作成功。</li> <li>[IMAGE_SOURCE_INVALID_PARAMETER](capi-image-common-h.md#image_errorcode): 参数错误，options或mode为空。</li> </ul> |

### OH_DecodingOptions_SetPurgeableMode()

```c
Image_ErrorCode OH_DecodingOptions_SetPurgeableMode(OH_DecodingOptions *options, OH_ImageSource_PurgeableMode mode)
```

**描述：**

设置解码创建PixelMap时请求的可回收内存模式。

<!--Device-Image_ErrorCode OH_DecodingOptions_SetPurgeableMode(OH_DecodingOptions *options, OH_ImageSource_PurgeableMode mode)--><!--Device-Image_ErrorCode OH_DecodingOptions_SetPurgeableMode(OH_DecodingOptions *options, OH_ImageSource_PurgeableMode mode)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 解码参数。 |
| [OH_ImageSource_PurgeableMode](capi-image-source-native-h.md#oh_imagesource_purgeablemode) mode | 期望的可回收内存模式。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode):操作成功。</li> <li>[IMAGE_SOURCE_INVALID_PARAMETER](capi-image-common-h.md#image_errorcode):参数错误。options为空，或者传入了不支持的mode。</li> </ul> |

### OH_DecodingOptions_GetDesiredColorSpace()

```c
Image_ErrorCode OH_DecodingOptions_GetDesiredColorSpace(OH_DecodingOptions *options, int32_t *colorSpace)
```

**描述：**

获取解码参数中设置的色彩空间。

<!--Device-Image_ErrorCode OH_DecodingOptions_GetDesiredColorSpace(OH_DecodingOptions *options, int32_t *colorSpace)--><!--Device-Image_ErrorCode OH_DecodingOptions_GetDesiredColorSpace(OH_DecodingOptions *options, int32_t *colorSpace)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 解码参数。 |
| int32_t \*colorSpace | 解码参数中设置的色彩空间，参考[ColorSpaceName](../../apis-arkgraphics2d/c-apis/capi-native-color-space-manager-h.md#colorspacename)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：参数错误。options或colorSpace为空。 |

### OH_DecodingOptions_SetCropRegion()

```c
Image_ErrorCode OH_DecodingOptions_SetCropRegion(OH_DecodingOptions *options, Image_Region *cropRegion)
```

**描述：**

设置解码参数中的裁剪区域。

<!--Device-Image_ErrorCode OH_DecodingOptions_SetCropRegion(OH_DecodingOptions *options, Image_Region *cropRegion)--><!--Device-Image_ErrorCode OH_DecodingOptions_SetCropRegion(OH_DecodingOptions *options, Image_Region *cropRegion)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 指向解码参数指针。 |
| [Image_Region](capi-image-nativemodule-image-region.md) \*cropRegion | 指向要裁剪的目标区域指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：操作成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：options或cropRegion为空。 |

### OH_DecodingOptions_GetCropRegion()

```c
Image_ErrorCode OH_DecodingOptions_GetCropRegion(OH_DecodingOptions *options, Image_Region *cropRegion)
```

**描述：**

获取解码参数中的裁剪区域。

<!--Device-Image_ErrorCode OH_DecodingOptions_GetCropRegion(OH_DecodingOptions *options, Image_Region *cropRegion)--><!--Device-Image_ErrorCode OH_DecodingOptions_GetCropRegion(OH_DecodingOptions *options, Image_Region *cropRegion)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 指向解码参数指针。 |
| [Image_Region](capi-image-nativemodule-image-region.md) \*cropRegion | 指向要裁剪的目标区域指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：操作成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：options或cropRegion为空。 |

### OH_DecodingOptions_Release()

```c
Image_ErrorCode OH_DecodingOptions_Release(OH_DecodingOptions *options)
```

**描述：**

释放OH_DecodingOptions指针。

<!--Device-Image_ErrorCode OH_DecodingOptions_Release(OH_DecodingOptions *options)--><!--Device-Image_ErrorCode OH_DecodingOptions_Release(OH_DecodingOptions *options)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 被操作的OH_DecodingOptions指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_ImageSourceNative_CreateFromUri()

```c
Image_ErrorCode OH_ImageSourceNative_CreateFromUri(char *uri, size_t uriSize, OH_ImageSourceNative **res)
```

**描述：**

通过uri创建OH_ImageSourceNative指针。

<!--Device-Image_ErrorCode OH_ImageSourceNative_CreateFromUri(char *uri, size_t uriSize, OH_ImageSourceNative **res)--><!--Device-Image_ErrorCode OH_ImageSourceNative_CreateFromUri(char *uri, size_t uriSize, OH_ImageSourceNative **res)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| char \*uri | 指向图像源URI的指针。只接受文件URI或Base64 URI。当前文件资源只支持绝对路径。 |
| size_t uriSize | URI长度。 |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*\*res | 指向c++本地层创建的OH_ImageSourceNative对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。<br>IMAGE_BAD_SOURCE：解码数据源异常。 |

### OH_ImageSourceNative_CreateFromFd()

```c
Image_ErrorCode OH_ImageSourceNative_CreateFromFd(int32_t fd, OH_ImageSourceNative **res)
```

**描述：**

通过fd创建OH_ImageSourceNative指针。

<!--Device-Image_ErrorCode OH_ImageSourceNative_CreateFromFd(int32_t fd, OH_ImageSourceNative **res)--><!--Device-Image_ErrorCode OH_ImageSourceNative_CreateFromFd(int32_t fd, OH_ImageSourceNative **res)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t fd | 文件描述符fd。 |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*\*res | 指向c++本地层创建的OH_ImageSourceNative对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：fd无效。 |

### OH_ImageSourceNative_CreateFromData()

```c
Image_ErrorCode OH_ImageSourceNative_CreateFromData(uint8_t *data, size_t dataSize, OH_ImageSourceNative **res)
```

**描述：**

通过缓冲区数据创建OH_ImageSourceNative指针。 <br>data数据应该是未解码的数据，不要传入类似于RGBA，YUV的像素buffer数据。 <br>如果想通过像素buffer数据创建pixelMap，可以调用[OH_PixelmapNative_CreatePixelmap](capi-pixelmap-native-h.md#oh_pixelmapnative_createpixelmap)这一类接口。 <br>使用场景：适用于应用已经通过网络、文件或其他模块获取到完整编码图片数据的场景，例如JPEG、PNG、WebP等格式的二进制数据。该接口创建的是图片源对象，后续可继续调用 [OH_ImageSourceNative_GetImageInfo](capi-image-source-native-h.md#oh_imagesourcenative_getimageinfo)读取图片信息，或调用[OH_ImageSourceNative_CreatePixelmap](capi-image-source-native-h.md#oh_imagesourcenative_createpixelmap)解码为PixelMap。 <br>资源管理：成功创建的OH_ImageSourceNative对象由调用方持有，使用完成后必须调用[OH_ImageSourceNative_Release](capi-image-source-native-h.md#oh_imagesourcenative_release)释放。传入的data仍由调用方管理， 不应传入已经解码后的像素数据。

<!--Device-Image_ErrorCode OH_ImageSourceNative_CreateFromData(uint8_t *data, size_t dataSize, OH_ImageSourceNative **res)--><!--Device-Image_ErrorCode OH_ImageSourceNative_CreateFromData(uint8_t *data, size_t dataSize, OH_ImageSourceNative **res)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint8_t \*data | 图像缓冲区数据。 |
| size_t dataSize | 图像缓冲区数据长度。 |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*\*res | 指向c++本地层创建的OH_ImageSourceNative对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：data是空指针，或者dataSize为0。 |

### OH_ImageSourceNative_CreateFromDataWithUserBuffer()

```c
Image_ErrorCode OH_ImageSourceNative_CreateFromDataWithUserBuffer(uint8_t *data, size_t datalength, OH_ImageSourceNative **imageSource)
```

**描述：**

由数据缓存创建图片源。传入的数据缓存将在图片源对象中直接访问，在图片源对象的生命周期内，数据缓存需要保持可用。 <br>使用场景：适用于希望减少图片源创建过程中的数据拷贝，并且调用方能够保证输入缓冲区生命周期的场景。 <br>资源管理：在调用[OH_ImageSourceNative_Release](capi-image-source-native-h.md#oh_imagesourcenative_release)释放图片源对象之前，data指向的缓冲区不能被释放、复用或修改为其他图片数据。否则后续读取图片信息、解码或读取元数据时可能访问无效数据。

<!--Device-Image_ErrorCode OH_ImageSourceNative_CreateFromDataWithUserBuffer(uint8_t *data, size_t datalength, OH_ImageSourceNative **imageSource)--><!--Device-Image_ErrorCode OH_ImageSourceNative_CreateFromDataWithUserBuffer(uint8_t *data, size_t datalength, OH_ImageSourceNative **imageSource)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint8_t \*data | 数据缓存指针。 |
| size_t datalength | 数据缓存长度。 |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*\*imageSource | 图片源的二级指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：data或imageSource是空指针，datalength为0。 |

### OH_ImageSourceNative_CreateFromRawFile()

```c
Image_ErrorCode OH_ImageSourceNative_CreateFromRawFile(RawFileDescriptor *rawFile, OH_ImageSourceNative **res)
```

**描述：**

通过图像资源文件的RawFileDescriptor创建OH_ImageSourceNative指针。

<!--Device-Image_ErrorCode OH_ImageSourceNative_CreateFromRawFile(RawFileDescriptor *rawFile, OH_ImageSourceNative **res)--><!--Device-Image_ErrorCode OH_ImageSourceNative_CreateFromRawFile(RawFileDescriptor *rawFile, OH_ImageSourceNative **res)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [RawFileDescriptor](../../apis-localization-kit/c-apis/capi-rawfile-rawfiledescriptor.md) \*rawFile | 指示raw文件的文件描述符。 |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*\*res | 指向c++本地层创建的OH_ImageSourceNative对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_ImageSourceNative_CreatePixelmap()

```c
Image_ErrorCode OH_ImageSourceNative_CreatePixelmap(OH_ImageSourceNative *source, OH_DecodingOptions *options, OH_PixelmapNative **pixelmap)
```

**描述：**

通过图片解码参数创建OH_PixelmapNative指针。 <br>使用场景：适用于将JPEG、PNG、WebP、GIF单帧等编码图片解码为可读取、处理或再编码的PixelMap。解码前可通过OH_DecodingOptions设置帧序号、目标像素格式、目标尺寸、裁剪区域、期望动态范围等参数。 <br>使用约束：source、options和pixelmap均不能为空指针。调用前需先创建OH_ImageSourceNative对象；如需自定义解码参数，需先创建并设置OH_DecodingOptions对象。接口执行成功后， pixelmap指向新创建的OH_PixelmapNative对象；接口执行失败时，不应使用pixelmap指向的对象。 <br>资源管理：成功创建的OH_PixelmapNative对象由调用方持有，使用完成后应调用[OH_PixelmapNative_Destroy](capi-pixelmap-native-h.md#oh_pixelmapnative_destroy)释放。 OH_DecodingOptions和OH_ImageSourceNative对象不会因为创建PixelMap而自动释放，需要分别调用[OH_DecodingOptions_Release](capi-image-source-native-h.md#oh_decodingoptions_release)和 [OH_ImageSourceNative_Release](capi-image-source-native-h.md#oh_imagesourcenative_release)释放。

<!--Device-Image_ErrorCode OH_ImageSourceNative_CreatePixelmap(OH_ImageSourceNative *source, OH_DecodingOptions *options, OH_PixelmapNative **pixelmap)--><!--Device-Image_ErrorCode OH_ImageSourceNative_CreatePixelmap(OH_ImageSourceNative *source, OH_DecodingOptions *options, OH_PixelmapNative **pixelmap)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被操作的OH_ImageSourceNative指针。 |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 解码参数。 |
| [OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md) \*\*pixelmap | 指向c++本地层创建的OH_PixelmapNative对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：source为空。<br>IMAGE_SOURCE_UNSUPPORTED_OPTIONS：不支持的选项。例如，无法将图像转换为所需的像素格式。 |

### OH_ImageSourceNative_CreatePixelmapUsingAllocator()

```c
Image_ErrorCode OH_ImageSourceNative_CreatePixelmapUsingAllocator(OH_ImageSourceNative *source, OH_DecodingOptions *options, IMAGE_ALLOCATOR_TYPE allocator, OH_PixelmapNative **pixelmap)
```

**描述：**

根据解码参数创建一个PixelMap，PixelMap使用的内存类型可以通过allocatorType来指定。 <br>默认情况下，系统会根据图像类型、图像大小、平台能力等选择内存类型。在处理通过此接口返回的PixelMap时，请始终考虑步幅（stride）的影响。 <br>使用场景：适用于调用方需要明确指定PixelMap内存类型的场景。例如，后续图像处理链路要求DMA内存时，可指定IMAGE_ALLOCATOR_TYPE_DMA。 <br>使用约束：source、options和pixelmap均不能为空指针。allocator需为[IMAGE_ALLOCATOR_TYPE](capi-image-source-native-h.md#image_allocator_type)中定义的有效枚举值。指定的内存类型可能受图片类型、图片大小、 系统版本和设备能力限制，接口可能返回IMAGE_SOURCE_UNSUPPORTED_ALLOCATOR_TYPE。 <br>资源管理：成功创建的PixelMap需要调用[OH_PixelmapNative_Destroy](capi-pixelmap-native-h.md#oh_pixelmapnative_destroy)释放。读取或写入像素数据时，不能假设每行字节数等于宽度乘以每像素字节数，应通过 [OH_PixelmapImageInfo_GetRowStride](capi-pixelmap-native-h.md#oh_pixelmapimageinfo_getrowstride)获取行跨距。

<!--Device-Image_ErrorCode OH_ImageSourceNative_CreatePixelmapUsingAllocator(OH_ImageSourceNative *source, OH_DecodingOptions *options, IMAGE_ALLOCATOR_TYPE allocator, OH_PixelmapNative **pixelmap)--><!--Device-Image_ErrorCode OH_ImageSourceNative_CreatePixelmapUsingAllocator(OH_ImageSourceNative *source, OH_DecodingOptions *options, IMAGE_ALLOCATOR_TYPE allocator, OH_PixelmapNative **pixelmap)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被操作的OH_ImageSourceNative指针。 |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 解码参数。 |
| [IMAGE_ALLOCATOR_TYPE](capi-image-source-native-h.md#image_allocator_type) allocator | 指示返回的PixelMap将使用哪种内存类型。 |
| [OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md) \*\*pixelmap | 指向c++本地层创建的OH_PixelmapNative对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。<br>IMAGE_BAD_SOURCE：数据源异常。<br>IMAGE_SOURCE_UNSUPPORTED_MIME_TYPE：不支持的MIME类型。<br>IMAGE_SOURCE_TOO_LARGE：图像过大。<br>IMAGE_SOURCE_UNSUPPORTED_ALLOCATOR_TYPE：不支持的分配器类型。例如，使用共享内存解码HDR图像，因为只有DMA支持HDR元数据。<br>IMAGE_SOURCE_UNSUPPORTED_OPTIONS：不支持的选项。例如，无法将图像转换为所需的像素格式。<br>IMAGE_DECODE_FAILED：解码失败。<br>IMAGE_SOURCE_ALLOC_FAILED：内存分配失败。 |

### OH_ImageSourceNative_CreatePixelmapList()

```c
Image_ErrorCode OH_ImageSourceNative_CreatePixelmapList(OH_ImageSourceNative *source, OH_DecodingOptions *options, OH_PixelmapNative *resVecPixMap[], size_t size)
```

**描述：**

通过图片解码参数创建OH_PixelmapNative数组。 <br>注意，此接口会一次性解码全部帧，当帧数过多或单帧图像过大时，会占用较大内存，造成系统内存紧张，此种情况推荐使用Image组件显示动图，Image组件采用逐帧解码，占用内存比此接口少。 <br>使用场景：适用于需要一次性获取动图所有帧并自行处理的场景，例如生成缩略图序列、分析每帧内容或重新编码动图。仅播放动图时，不建议优先使用该接口。 <br>使用约束：source、options和resVecPixMap均不能为空指针。调用方需根据帧数准备足够长度的resVecPixMap数组，size应与数组可写入元素数量一致。调用前可通过 [OH_ImageSourceNative_GetFrameCount](capi-image-source-native-h.md#oh_imagesourcenative_getframecount)查询帧数。 <br>资源管理：resVecPixMap数组由调用方提供，数组中的每个OH_PixelmapNative对象创建成功后都由调用方持有。使用完成后，需要逐个调用[OH_PixelmapNative_Destroy](capi-pixelmap-native-h.md#oh_pixelmapnative_destroy)释放。 如果接口返回失败，也应检查数组中已写入的非空PixelMap指针并释放。

<!--Device-Image_ErrorCode OH_ImageSourceNative_CreatePixelmapList(OH_ImageSourceNative *source, OH_DecodingOptions *options, OH_PixelmapNative *resVecPixMap[], size_t size)--><!--Device-Image_ErrorCode OH_ImageSourceNative_CreatePixelmapList(OH_ImageSourceNative *source, OH_DecodingOptions *options, OH_PixelmapNative *resVecPixMap[], size_t size)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被操作的OH_ImageSourceNative指针。 |
| [OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md) \*options | 解码参数。 |
| [OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md) \*resVecPixMap[] | Indicates a pointer array to the <b>Pixelmap</b> objects obtained at the C++ native layer. It cannot be a null pointer. |
| size_t size | 数组长度。 用户可以使用[OH_ImageSourceNative_GetFrameCount](capi-image-source-native-h.md#oh_imagesourcenative_getframecount)获取。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：source为空，或者options为空，或者resVecPixMap为空。 |

### OH_ImageSourceNative_CreatePicture()

```c
Image_ErrorCode OH_ImageSourceNative_CreatePicture(OH_ImageSourceNative *source, OH_DecodingOptionsForPicture *options, OH_PictureNative **picture)
```

**描述：**

通过图片解码创建OH_PictureNative指针。 <br>使用约束：source、options和picture均不能为空指针。

<!--Device-Image_ErrorCode OH_ImageSourceNative_CreatePicture(OH_ImageSourceNative *source, OH_DecodingOptionsForPicture *options, OH_PictureNative **picture)--><!--Device-Image_ErrorCode OH_ImageSourceNative_CreatePicture(OH_ImageSourceNative *source, OH_DecodingOptionsForPicture *options, OH_PictureNative **picture)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被操作的OH_ImageSourceNative指针。 |
| [OH_DecodingOptionsForPicture](capi-image-nativemodule-oh-decodingoptionsforpicture.md) \*options | 解码参数。 |
| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) \*\*picture | 指向c++本地层创建的OH_PictureNative对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。<br>IMAGE_DECODE_FAILED：解码失败。 |

### OH_ImageSourceNative_CreatePictureAtIndex()

```c
Image_ErrorCode OH_ImageSourceNative_CreatePictureAtIndex(OH_ImageSourceNative *source, uint32_t index, OH_PictureNative **picture)
```

**描述：**

通过指定序号的图片解码创建OH_PictureNative指针。

<!--Device-Image_ErrorCode OH_ImageSourceNative_CreatePictureAtIndex(OH_ImageSourceNative *source, uint32_t index, OH_PictureNative **picture)--><!--Device-Image_ErrorCode OH_ImageSourceNative_CreatePictureAtIndex(OH_ImageSourceNative *source, uint32_t index, OH_PictureNative **picture)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被操作的OH_ImageSourceNative指针。 |
| uint32_t index | 解码图片序号。 |
| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) \*\*picture | 指向c++本地层创建的OH_PictureNative对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_SOURCE：数据源异常。<br>IMAGE_SOURCE_UNSUPPORTED_MIME_TYPE：不支持的MIME类型。<br>IMAGE_SOURCE_TOO_LARGE：图像过大。<br>IMAGE_SOURCE_UNSUPPORTED_OPTIONS：不支持的选项。例如，无效的图片序号。<br>IMAGE_DECODE_FAILED：解码失败。 |

### OH_ImageSourceNative_GetDelayTimeList()

```c
Image_ErrorCode OH_ImageSourceNative_GetDelayTimeList(OH_ImageSourceNative *source, int32_t *delayTimeList, size_t size)
```

**描述：**

获取图像延迟时间数组。

<!--Device-Image_ErrorCode OH_ImageSourceNative_GetDelayTimeList(OH_ImageSourceNative *source, int32_t *delayTimeList, size_t size)--><!--Device-Image_ErrorCode OH_ImageSourceNative_GetDelayTimeList(OH_ImageSourceNative *source, int32_t *delayTimeList, size_t size)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被操作的OH_ImageSourceNative指针。 |
| int32_t \*delayTimeList | 指向获得的延迟时间列表的指针。它不能是空指针。 |
| size_t size | delayTimeList的大小。用户可以从[OH_ImageSourceNative_GetFrameCount](capi-image-source-native-h.md#oh_imagesourcenative_getframecount)获得大小。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_ImageSourceNative_GetImageInfo()

```c
Image_ErrorCode OH_ImageSourceNative_GetImageInfo(OH_ImageSourceNative *source, int32_t index, OH_ImageSource_Info *info)
```

**描述：**

获取指定序号的图片信息。

<!--Device-Image_ErrorCode OH_ImageSourceNative_GetImageInfo(OH_ImageSourceNative *source, int32_t index, OH_ImageSource_Info *info)--><!--Device-Image_ErrorCode OH_ImageSourceNative_GetImageInfo(OH_ImageSourceNative *source, int32_t index, OH_ImageSource_Info *info)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被操作的OH_ImageSourceNative指针。 |
| int32_t index | 图片序号。对GIF图片可传入[0,N-1],N表示GIF的帧数。对只有一帧数据的图片格式，可传入0。 |
| [OH_ImageSource_Info](capi-image-nativemodule-oh-imagesource-info.md) \*info | 指向获取的图像源信息的OH_ImageSource_Info指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_ImageSourceNative_GetImageProperty()

```c
Image_ErrorCode OH_ImageSourceNative_GetImageProperty(OH_ImageSourceNative *source, Image_String *key, Image_String *value)
```

**描述：**

获取图片指定属性键的值。 <br>该接口获取到的value.data缺少字符串结束符'\0'，请谨慎使用。

<!--Device-Image_ErrorCode OH_ImageSourceNative_GetImageProperty(OH_ImageSourceNative *source, Image_String *key, Image_String *value)--><!--Device-Image_ErrorCode OH_ImageSourceNative_GetImageProperty(OH_ImageSourceNative *source, Image_String *key, Image_String *value)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被操作的OH_ImageSourceNative指针。OH_ImageSourceNative使用完成后需要主动释放，参见[OH_ImageSourceNative_Release](capi-image-source-native-h.md#oh_imagesourcenative_release)。 |
| [Image_String](capi-image-nativemodule-image-string.md) \*key | 指向属性的指针。key的取值范围请参考image_common.h的变量中定义的OHOS_IMAGE_PROPERTY_XXX系列常量。 |
| [Image_String](capi-image-nativemodule-image-string.md) \*value | 指向获取的值的指针（输出参数）。调用本接口前，用户应将value->data置为空指针，并将value->size设为0。接口会为value->data自动分配所需内存，并对value->size赋值。 完成对该内存的使用后，用户必须使用C标准库提供的free()函数释放value->data指向的内存，否则会出现内存泄漏。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：source为空，或者key为空，或者value为空。<br>IMAGE_ALLOC_FAILED：内存分配失败。<br>IMAGE_COPY_FAILED：内存拷贝失败。 |

### OH_ImageSourceNative_GetImagePropertyWithNull()

```c
Image_ErrorCode OH_ImageSourceNative_GetImagePropertyWithNull(OH_ImageSourceNative *source, Image_String *key, Image_String *value)
```

**描述：**

获取图像属性值。输出的value.data以字符串结束符'\0'结尾。 <br>使用场景：适用于读取字符串形式的图像属性，例如图片方向、拍摄时间、设备信息等。与[OH_ImageSourceNative_GetImageProperty](capi-image-source-native-h.md#oh_imagesourcenative_getimageproperty)相比，本接口返回的value.data以'\0'结尾， 更适合直接按C字符串处理。 <br>使用约束：source、key和value均不能为空指针。调用前应将value.data置为NULL、value.size置为0。接口执行成功后，可通过value.data和value.size读取属性值；接口执行失败时， 不应读取value.data。 <br>资源管理：接口执行成功后，value.data由系统分配，调用方使用完成后必须调用free()释放。

<!--Device-Image_ErrorCode OH_ImageSourceNative_GetImagePropertyWithNull(OH_ImageSourceNative *source, Image_String *key, Image_String *value)--><!--Device-Image_ErrorCode OH_ImageSourceNative_GetImagePropertyWithNull(OH_ImageSourceNative *source, Image_String *key, Image_String *value)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被操作的OH_ImageSourceNative指针。OH_ImageSourceNative使用完成后需要主动释放，参见[OH_ImageSourceNative_Release](capi-image-source-native-h.md#oh_imagesourcenative_release)。 |
| [Image_String](capi-image-nativemodule-image-string.md) \*key | 指向属性键的指针。key的取值范围请参考image_common.h的变量中定义的OHOS_IMAGE_PROPERTY_XXX系列常量。 |
| [Image_String](capi-image-nativemodule-image-string.md) \*value | 指向属性值的指针（输出参数）。调用本接口前，用户应将value->data置为空指针，并将value->size设为0。接口会为value->data自动分配所需内存，并对value->size赋值。 完成对该内存的使用后，用户必须使用C标准库提供的free()函数释放value->data指向的内存，否则可能导致内存泄漏。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：source、key或value为空。 |

### OH_ImageSourceNative_ModifyImageProperty()

```c
Image_ErrorCode OH_ImageSourceNative_ModifyImageProperty(OH_ImageSourceNative *source, Image_String *key, Image_String *value)
```

**描述：**

通过指定的键修改图片属性的值。 <br>使用场景：适用于修改ImageSource中的图像属性，例如方向、用户注释等字符串属性。对于短整型、长整型、浮点型、数组或二进制对象类型的属性，优先使用对应的ModifyImagePropertyShort、 ModifyImagePropertyLong、ModifyImagePropertyDouble、ModifyImagePropertyIntArray、 ModifyImagePropertyDoubleArray或ModifyImagePropertyBlob接口，避免类型不匹配。 <br>资源管理：key和value指向的内存由调用方管理，接口不会接管其生命周期。修改后的属性保存在当前ImageSource对象中；如需生成包含修改后属性的图片文件或图片数据，需要结合编码接口重新输出。

<!--Device-Image_ErrorCode OH_ImageSourceNative_ModifyImageProperty(OH_ImageSourceNative *source, Image_String *key, Image_String *value)--><!--Device-Image_ErrorCode OH_ImageSourceNative_ModifyImageProperty(OH_ImageSourceNative *source, Image_String *key, Image_String *value)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被操作的OH_ImageSourceNative指针。OH_ImageSourceNative使用完成后需要主动释放，参见[OH_ImageSourceNative_Release](capi-image-source-native-h.md#oh_imagesourcenative_release)。 |
| [Image_String](capi-image-nativemodule-image-string.md) \*key | 指向属性键的指针。key的取值范围请参考image_common.h的变量中定义的OHOS_IMAGE_PROPERTY_XXX系列常量。 |
| [Image_String](capi-image-nativemodule-image-string.md) \*value | 需要修改的属性值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_ImageSourceNative_GetFrameCount()

```c
Image_ErrorCode OH_ImageSourceNative_GetFrameCount(OH_ImageSourceNative *source, uint32_t *frameCount)
```

**描述：**

获取图像帧数。

<!--Device-Image_ErrorCode OH_ImageSourceNative_GetFrameCount(OH_ImageSourceNative *source, uint32_t *frameCount)--><!--Device-Image_ErrorCode OH_ImageSourceNative_GetFrameCount(OH_ImageSourceNative *source, uint32_t *frameCount)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被操作的OH_ImageSourceNative指针。 |
| uint32_t \*frameCount | Indicates a pointer to the number of frames obtained. |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_ImageSourceNative_Release()

```c
Image_ErrorCode OH_ImageSourceNative_Release(OH_ImageSourceNative *source)
```

**描述：**

释放OH_ImageSourceNative指针。 <br>资源管理：由OH_ImageSourceNative_CreateFromUri、OH_ImageSourceNative_CreateFromFd、OH_ImageSourceNative_CreateFromData、 OH_ImageSourceNative_CreateFromDataWithUserBuffer或OH_ImageSourceNative_CreateFromRawFile成功创建的对象，都应在不再使用时调用本接口释放。 释放后不得再将该source传入读取图片信息、解码、读取或修改属性等接口。释放ImageSource不会自动释放已经创建出的OH_PixelmapNative、OH_PictureNative或OH_ImageRawData对象， 这些对象需要分别调用对应释放接口。

<!--Device-Image_ErrorCode OH_ImageSourceNative_Release(OH_ImageSourceNative *source)--><!--Device-Image_ErrorCode OH_ImageSourceNative_Release(OH_ImageSourceNative *source)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 要释放的OH_ImageSourceNative指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_DecodingOptionsForPicture_Create()

```c
Image_ErrorCode OH_DecodingOptionsForPicture_Create(OH_DecodingOptionsForPicture **options)
```

**描述：**

创建OH_DecodingOptionsForPicture指针。 <br>使用约束：options不能为空指针。接口返回失败时，输出参数的内容不能在后续流程中继续使用。

<!--Device-Image_ErrorCode OH_DecodingOptionsForPicture_Create(OH_DecodingOptionsForPicture **options)--><!--Device-Image_ErrorCode OH_DecodingOptionsForPicture_Create(OH_DecodingOptionsForPicture **options)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptionsForPicture](capi-image-nativemodule-oh-decodingoptionsforpicture.md) \*\*options | 被操作的OH_DecodingOptionsForPicture指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_DecodingOptionsForPicture_GetDesiredAuxiliaryPictures()

```c
Image_ErrorCode OH_DecodingOptionsForPicture_GetDesiredAuxiliaryPictures(OH_DecodingOptionsForPicture *options, Image_AuxiliaryPictureType **desiredAuxiliaryPictures, size_t *length)
```

**描述：**

获取解码时设置的期望辅助图（期望解码出的picture包含的辅助图）。 <br>使用约束：options、desiredAuxiliaryPictures和length均不能为空指针。未设置期望辅助图时，接口返回IMAGE_BAD_PARAMETER。 <br>资源管理：接口成功返回的desiredAuxiliaryPictures数组由接口分配，使用完成后调用方应使用delete[]释放。

<!--Device-Image_ErrorCode OH_DecodingOptionsForPicture_GetDesiredAuxiliaryPictures(OH_DecodingOptionsForPicture *options, Image_AuxiliaryPictureType **desiredAuxiliaryPictures, size_t *length)--><!--Device-Image_ErrorCode OH_DecodingOptionsForPicture_GetDesiredAuxiliaryPictures(OH_DecodingOptionsForPicture *options, Image_AuxiliaryPictureType **desiredAuxiliaryPictures, size_t *length)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptionsForPicture](capi-image-nativemodule-oh-decodingoptionsforpicture.md) \*options | 被操作的OH_DecodingOptionsForPicture指针。 |
| [Image_AuxiliaryPictureType](capi-picture-native-h.md#image_auxiliarypicturetype) \*\*desiredAuxiliaryPictures | 解码选项中的期望辅助图。 |
| size_t \*length | 期望辅助图长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_DecodingOptionsForPicture_SetDesiredAuxiliaryPictures()

```c
Image_ErrorCode OH_DecodingOptionsForPicture_SetDesiredAuxiliaryPictures(OH_DecodingOptionsForPicture *options, Image_AuxiliaryPictureType *desiredAuxiliaryPictures, size_t length)
```

**描述：**

设置解码选项中的期望辅助图。 <br>使用约束：options和desiredAuxiliaryPictures均不能为空指针，length必须大于0， desiredAuxiliaryPictures数组中的辅助图类型必须为当前支持的Image_AuxiliaryPictureType。 <br>资源管理：接口会将传入数组中的辅助图类型保存到OH_DecodingOptionsForPicture对象中，不会持有传入的数组指针，接口返回后调用方可自行释放或复用该数组。多次调用该接口时， 新传入的辅助图类型会追加到已有集合中；重复类型只保留一份。

<!--Device-Image_ErrorCode OH_DecodingOptionsForPicture_SetDesiredAuxiliaryPictures(OH_DecodingOptionsForPicture *options, Image_AuxiliaryPictureType *desiredAuxiliaryPictures, size_t length)--><!--Device-Image_ErrorCode OH_DecodingOptionsForPicture_SetDesiredAuxiliaryPictures(OH_DecodingOptionsForPicture *options, Image_AuxiliaryPictureType *desiredAuxiliaryPictures, size_t length)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptionsForPicture](capi-image-nativemodule-oh-decodingoptionsforpicture.md) \*options | 被操作的OH_DecodingOptionsForPicture指针。 |
| [Image_AuxiliaryPictureType](capi-picture-native-h.md#image_auxiliarypicturetype) \*desiredAuxiliaryPictures | 将要设置的期望辅助图。 |
| size_t length | 期望辅助图长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_DecodingOptionsForPicture_Release()

```c
Image_ErrorCode OH_DecodingOptionsForPicture_Release(OH_DecodingOptionsForPicture *options)
```

**描述：**

释放OH_DecodingOptionsForPicture指针。

<!--Device-Image_ErrorCode OH_DecodingOptionsForPicture_Release(OH_DecodingOptionsForPicture *options)--><!--Device-Image_ErrorCode OH_DecodingOptionsForPicture_Release(OH_DecodingOptionsForPicture *options)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_DecodingOptionsForPicture](capi-image-nativemodule-oh-decodingoptionsforpicture.md) \*options | 要释放的OH_DecodingOptionsForPicture指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_ImageSourceNative_GetSupportedFormats()

```c
Image_ErrorCode OH_ImageSourceNative_GetSupportedFormats(Image_MimeType** supportedFormats, size_t* length)
```

**描述：**

获取支持解码的图片格式。 <br>使用场景：适用于在创建图片源或展示格式选择前，动态查询当前系统支持的解码格式。部分格式的解码能力可能和系统版本、设备能力有关，建议以该接口返回结果为准。

<!--Device-Image_ErrorCode OH_ImageSourceNative_GetSupportedFormats(Image_MimeType** supportedFormats, size_t* length)--><!--Device-Image_ErrorCode OH_ImageSourceNative_GetSupportedFormats(Image_MimeType** supportedFormats, size_t* length)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Image_MimeType](capi-image-nativemodule-image-string.md)\*\* supportedFormats | 支持解码的图片格式。 |
| size_t\* length | 数组长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：操作成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：参数异常，supportedFormats或length为空。 |

### OH_ImageSourceNative_GetImagePropertyShort()

```c
Image_ErrorCode OH_ImageSourceNative_GetImagePropertyShort(OH_ImageSourceNative *source, Image_String *key, uint16_t *value)
```

**描述：**

以短整型类型获取图像属性的值。

<!--Device-Image_ErrorCode OH_ImageSourceNative_GetImagePropertyShort(OH_ImageSourceNative *source, Image_String *key, uint16_t *value)--><!--Device-Image_ErrorCode OH_ImageSourceNative_GetImagePropertyShort(OH_ImageSourceNative *source, Image_String *key, uint16_t *value)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被查询属性的ImageSource。 |
| [Image_String](capi-image-nativemodule-image-string.md) \*key | 被查询的属性。 |
| uint16_t \*value | 被查询的属性的查询结果。输出参数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：source、key或value为nullptr。<br>IMAGE_SOURCE_UNSUPPORTED_MIME_TYPE：不支持查询当前mimetype的图像属性。<br>IMAGE_SOURCE_UNSUPPORTED_METADATA：指定的元数据不存在，或者不是短整型的值。 |

### OH_ImageSourceNative_GetImagePropertyLong()

```c
Image_ErrorCode OH_ImageSourceNative_GetImagePropertyLong(OH_ImageSourceNative *source, Image_String *key, uint32_t *value)
```

**描述：**

以长整型类型获取图像属性的值。

<!--Device-Image_ErrorCode OH_ImageSourceNative_GetImagePropertyLong(OH_ImageSourceNative *source, Image_String *key, uint32_t *value)--><!--Device-Image_ErrorCode OH_ImageSourceNative_GetImagePropertyLong(OH_ImageSourceNative *source, Image_String *key, uint32_t *value)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被查询属性的ImageSource。 |
| [Image_String](capi-image-nativemodule-image-string.md) \*key | 被查询的属性。 |
| uint32_t \*value | 被查询属性的查询结果。输出参数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：source、key或value为nullptr。<br>IMAGE_SOURCE_UNSUPPORTED_MIME_TYPE：不支持查询当前mimetype的图像属性。<br>IMAGE_SOURCE_UNSUPPORTED_METADATA：指定的元数据不存在，或者不是长整型的值。 |

### OH_ImageSourceNative_GetImagePropertyDouble()

```c
Image_ErrorCode OH_ImageSourceNative_GetImagePropertyDouble(OH_ImageSourceNative *source, Image_String *key, double *value)
```

**描述：**

以浮点型类型获取图像属性的值。

<!--Device-Image_ErrorCode OH_ImageSourceNative_GetImagePropertyDouble(OH_ImageSourceNative *source, Image_String *key, double *value)--><!--Device-Image_ErrorCode OH_ImageSourceNative_GetImagePropertyDouble(OH_ImageSourceNative *source, Image_String *key, double *value)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被查询属性的ImageSource。 |
| [Image_String](capi-image-nativemodule-image-string.md) \*key | 被查询的属性。 |
| double \*value | 被查询属性的查询结果。输出参数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：source、key或value为nullptr。<br>IMAGE_SOURCE_UNSUPPORTED_MIME_TYPE：不支持查询当前mimetype的图像属性。<br>IMAGE_SOURCE_UNSUPPORTED_METADATA：指定的元数据不存在，或者不是浮点型的值。 |

### OH_ImageSourceNative_GetImagePropertyArraySize()

```c
Image_ErrorCode OH_ImageSourceNative_GetImagePropertyArraySize(OH_ImageSourceNative *source, Image_String *key, size_t *size)
```

**描述：**

获取数组类型属性的数组长度或字符串类型属性的字符串长度。 <br>使用场景：适用于读取字符串、数组或二进制对象类型的图像属性前，先查询需要分配的缓冲区大小。典型流程为：先调用本接口获取长度，再由调用方分配缓冲区，最后调用 [OH_ImageSourceNative_GetImagePropertyString](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertystring)、[OH_ImageSourceNative_GetImagePropertyIntArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyintarray)、 [OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)或[OH_ImageSourceNative_GetImagePropertyBlob](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyblob)读取实际内容。 <br>资源管理：本接口不分配属性值缓冲区。后续读取属性值时，如果缓冲区由调用方分配，则由调用方释放；如果使用[OH_ImageSourceNative_GetImageProperty](capi-image-source-native-h.md#oh_imagesourcenative_getimageproperty)或 [OH_ImageSourceNative_GetImagePropertyWithNull](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertywithnull)由系统分配value->data，使用完成后必须调用free()释放。

<!--Device-Image_ErrorCode OH_ImageSourceNative_GetImagePropertyArraySize(OH_ImageSourceNative *source, Image_String *key, size_t *size)--><!--Device-Image_ErrorCode OH_ImageSourceNative_GetImagePropertyArraySize(OH_ImageSourceNative *source, Image_String *key, size_t *size)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被查询属性的ImageSource。 |
| [Image_String](capi-image-nativemodule-image-string.md) \*key | 被查询的属性。 |
| size_t \*size | 数组类型属性的数组长度，字符串类型属性的字符串长度。输出参数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：source、key或size为nullptr。<br>IMAGE_SOURCE_UNSUPPORTED_MIME_TYPE：不支持查询当前mimetype的图像属性。<br>IMAGE_SOURCE_UNSUPPORTED_METADATA：指定的元数据不存在，或者不是数组或字符串类型的值。 |

### OH_ImageSourceNative_GetImagePropertyString()

```c
Image_ErrorCode OH_ImageSourceNative_GetImagePropertyString(OH_ImageSourceNative *source, Image_String *key, char *value, size_t size)
```

**描述：**

以字符串类型获取图像属性的值。

<!--Device-Image_ErrorCode OH_ImageSourceNative_GetImagePropertyString(OH_ImageSourceNative *source, Image_String *key, char *value, size_t size)--><!--Device-Image_ErrorCode OH_ImageSourceNative_GetImagePropertyString(OH_ImageSourceNative *source, Image_String *key, char *value, size_t size)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被查询属性的ImageSource。 |
| [Image_String](capi-image-nativemodule-image-string.md) \*key | 被查询的属性。 |
| char \*value | 被查询属性的查询结果。输出参数。调用者需要管理内存并释放。 |
| size_t size | 字符串长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：source、key、value或size为nullptr。<br>IMAGE_SOURCE_UNSUPPORTED_MIME_TYPE：不支持查询当前mimetype的图像属性。<br>IMAGE_SOURCE_UNSUPPORTED_METADATA：指定的元数据不存在，或者不是字符串类型的值。 |

### OH_ImageSourceNative_GetImagePropertyIntArray()

```c
Image_ErrorCode OH_ImageSourceNative_GetImagePropertyIntArray(OH_ImageSourceNative *source, Image_String *key, int32_t *value, size_t size)
```

**描述：**

以整型数组类型获取图像属性的值。

<!--Device-Image_ErrorCode OH_ImageSourceNative_GetImagePropertyIntArray(OH_ImageSourceNative *source, Image_String *key, int32_t *value, size_t size)--><!--Device-Image_ErrorCode OH_ImageSourceNative_GetImagePropertyIntArray(OH_ImageSourceNative *source, Image_String *key, int32_t *value, size_t size)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被查询属性的ImageSource。 |
| [Image_String](capi-image-nativemodule-image-string.md) \*key | 被查询的属性。 |
| int32_t \*value | 被查询属性的查询结果。输出参数。调用者需要管理内存并释放。 |
| size_t size | 数组长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：source、key、value或size为nullptr。<br>IMAGE_SOURCE_UNSUPPORTED_MIME_TYPE：不支持查询当前mimetype的图像属性。<br>IMAGE_SOURCE_UNSUPPORTED_METADATA：指定的元数据不存在，或者不是整型数组类型的值。 |

### OH_ImageSourceNative_GetImagePropertyDoubleArray()

```c
Image_ErrorCode OH_ImageSourceNative_GetImagePropertyDoubleArray(OH_ImageSourceNative *source, Image_String *key, double *value, size_t size)
```

**描述：**

以浮点型数组类型获取图像属性的值。

<!--Device-Image_ErrorCode OH_ImageSourceNative_GetImagePropertyDoubleArray(OH_ImageSourceNative *source, Image_String *key, double *value, size_t size)--><!--Device-Image_ErrorCode OH_ImageSourceNative_GetImagePropertyDoubleArray(OH_ImageSourceNative *source, Image_String *key, double *value, size_t size)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被查询属性的ImageSource。 |
| [Image_String](capi-image-nativemodule-image-string.md) \*key | 被查询的属性。 |
| double \*value | 被查询属性的查询结果。输出参数。调用者需要管理内存并释放。 |
| size_t size | 数组长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：source、key、value或size为nullptr。<br>IMAGE_SOURCE_UNSUPPORTED_MIME_TYPE：不支持查询当前mimetype的图像属性。<br>IMAGE_SOURCE_UNSUPPORTED_METADATA：指定的元数据不存在，或者不是浮点型数组类型的值。 |

### OH_ImageSourceNative_GetImagePropertyBlob()

```c
Image_ErrorCode OH_ImageSourceNative_GetImagePropertyBlob(OH_ImageSourceNative *source, Image_String *key, void *value, size_t size)
```

**描述：**

以二进制对象类型获取图像属性的值。

<!--Device-Image_ErrorCode OH_ImageSourceNative_GetImagePropertyBlob(OH_ImageSourceNative *source, Image_String *key, void *value, size_t size)--><!--Device-Image_ErrorCode OH_ImageSourceNative_GetImagePropertyBlob(OH_ImageSourceNative *source, Image_String *key, void *value, size_t size)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被查询属性的ImageSource。 |
| [Image_String](capi-image-nativemodule-image-string.md) \*key | 被查询的属性。 |
| void \*value | 被查询属性的查询结果。输出参数。调用者需要管理内存并释放。 |
| size_t size | 数组长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：source、key、value或size为nullptr。<br>IMAGE_SOURCE_UNSUPPORTED_MIME_TYPE：不支持查询当前mimetype的图像属性。<br>IMAGE_SOURCE_UNSUPPORTED_METADATA：指定的元数据不存在，或者不是二进制对象类型的值。 |

### OH_ImageSourceNative_ModifyImagePropertyShort()

```c
Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyShort(OH_ImageSourceNative *source, Image_String *key, uint16_t value)
```

**描述：**

修改图像属性中短整型的值。

<!--Device-Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyShort(OH_ImageSourceNative *source, Image_String *key, uint16_t value)--><!--Device-Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyShort(OH_ImageSourceNative *source, Image_String *key, uint16_t value)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被修改属性的ImageSource。 |
| [Image_String](capi-image-nativemodule-image-string.md) \*key | 被修改的属性。 |
| uint16_t value | 为属性设置的值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：source、key或value为nullptr。<br>IMAGE_SOURCE_UNSUPPORTED_MIME_TYPE：不支持查询当前mimetype的图像属性。<br>IMAGE_SOURCE_UNSUPPORTED_METADATA：指定的元数据不存在，或者不是短整型的值。 |

### OH_ImageSourceNative_ModifyImagePropertyLong()

```c
Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyLong(OH_ImageSourceNative *source, Image_String *key, uint32_t value)
```

**描述：**

修改图像属性中长整型的值。

<!--Device-Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyLong(OH_ImageSourceNative *source, Image_String *key, uint32_t value)--><!--Device-Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyLong(OH_ImageSourceNative *source, Image_String *key, uint32_t value)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被修改属性的ImageSource。 |
| [Image_String](capi-image-nativemodule-image-string.md) \*key | 被修改的属性。 |
| uint32_t value | 为属性设置的值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：source、key或value为nullptr。<br>IMAGE_SOURCE_UNSUPPORTED_MIME_TYPE：不支持查询当前mimetype的图像属性。<br>IMAGE_SOURCE_UNSUPPORTED_METADATA：指定的元数据不存在，或者不是长整型的值。 |

### OH_ImageSourceNative_ModifyImagePropertyDouble()

```c
Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyDouble(OH_ImageSourceNative *source, Image_String *key, double value)
```

**描述：**

修改图像属性中浮点型的值。

<!--Device-Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyDouble(OH_ImageSourceNative *source, Image_String *key, double value)--><!--Device-Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyDouble(OH_ImageSourceNative *source, Image_String *key, double value)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被修改属性的ImageSource。 |
| [Image_String](capi-image-nativemodule-image-string.md) \*key | 被修改的属性。 |
| double value | 为属性设置的值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：source、key或value为nullptr。<br>IMAGE_SOURCE_UNSUPPORTED_MIME_TYPE：不支持查询当前mimetype的图像属性。<br>IMAGE_SOURCE_UNSUPPORTED_METADATA：指定的元数据不存在，或者不是浮点型的值。 |

### OH_ImageSourceNative_ModifyImagePropertyIntArray()

```c
Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyIntArray(OH_ImageSourceNative *source, Image_String *key, int32_t *value, size_t size)
```

**描述：**

修改图像属性中整型数组型的值。

<!--Device-Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyIntArray(OH_ImageSourceNative *source, Image_String *key, int32_t *value, size_t size)--><!--Device-Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyIntArray(OH_ImageSourceNative *source, Image_String *key, int32_t *value, size_t size)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被修改属性的ImageSource。 |
| [Image_String](capi-image-nativemodule-image-string.md) \*key | 被修改的属性。 |
| int32_t \*value | 为属性设置的值。 |
| size_t size | 数组长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：source、key或value为nullptr。<br>IMAGE_SOURCE_UNSUPPORTED_MIME_TYPE：不支持查询当前mimetype的图像属性。<br>IMAGE_SOURCE_UNSUPPORTED_METADATA：指定的元数据不存在，或者不是整型数组类型的值。 |

### OH_ImageSourceNative_ModifyImagePropertyDoubleArray()

```c
Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyDoubleArray(OH_ImageSourceNative *source, Image_String *key, double *value, size_t size)
```

**描述：**

修改图像属性中浮点型数组型的值。

<!--Device-Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyDoubleArray(OH_ImageSourceNative *source, Image_String *key, double *value, size_t size)--><!--Device-Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyDoubleArray(OH_ImageSourceNative *source, Image_String *key, double *value, size_t size)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被修改属性的ImageSource。 |
| [Image_String](capi-image-nativemodule-image-string.md) \*key | 被修改的属性。 |
| double \*value | 为属性设置的值。 |
| size_t size | 数组长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：source、key或value为nullptr。<br>IMAGE_SOURCE_UNSUPPORTED_MIME_TYPE：不支持查询当前mimetype的图像属性。<br>IMAGE_SOURCE_UNSUPPORTED_METADATA：指定的元数据不存在，或者不是浮点型数组类型的值。 |

### OH_ImageSourceNative_ModifyImagePropertyBlob()

```c
Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyBlob(OH_ImageSourceNative *source, Image_String *key, void *value, size_t size)
```

**描述：**

修改图像属性中二进制对象的值。

<!--Device-Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyBlob(OH_ImageSourceNative *source, Image_String *key, void *value, size_t size)--><!--Device-Image_ErrorCode OH_ImageSourceNative_ModifyImagePropertyBlob(OH_ImageSourceNative *source, Image_String *key, void *value, size_t size)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 被修改属性的ImageSource。 |
| [Image_String](capi-image-nativemodule-image-string.md) \*key | 被修改的属性。 |
| void \*value | 为属性设置的值。 |
| size_t size | 数组长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：source、key或value为nullptr。<br>IMAGE_SOURCE_UNSUPPORTED_MIME_TYPE：不支持查询当前mimetype的图像属性。<br>IMAGE_SOURCE_UNSUPPORTED_METADATA：指定的元数据不存在，或者不是二进制对象类型的值。 |

### OH_ImageSourceNative_CreateImageRawData()

```c
Image_ErrorCode OH_ImageSourceNative_CreateImageRawData(const OH_ImageSourceNative *source, OH_ImageRawData **rawData)
```

**描述：**

从图像中获取rawData对象。rawData对象通常占用大量内存，因为它包含来自相机的原始数据。 <br>当不再使用rawData对象时，请及时调用[OH_ImageSourceNative_DestroyImageRawData](capi-image-source-native-h.md#oh_imagesourcenative_destroyimagerawdata)方法销毁，以释放内存资源。 <br>使用场景：适用于从包含原始图像数据的图片源中读取rawData，并交给自定义图像处理、算法分析或保存链路使用。普通图片显示或常规像素处理场景，通常应使用 [OH_ImageSourceNative_CreatePixelmap](capi-image-source-native-h.md#oh_imagesourcenative_createpixelmap)解码为PixelMap。 <br>资源管理：成功创建的OH_ImageRawData对象由调用方持有，使用完成后必须调用[OH_ImageSourceNative_DestroyImageRawData](capi-image-source-native-h.md#oh_imagesourcenative_destroyimagerawdata)销毁。 rawData对象和OH_ImageSourceNative对象生命周期相互独立，释放ImageSource不会自动销毁rawData。

<!--Device-Image_ErrorCode OH_ImageSourceNative_CreateImageRawData(const OH_ImageSourceNative *source, OH_ImageRawData **rawData)--><!--Device-Image_ErrorCode OH_ImageSourceNative_CreateImageRawData(const OH_ImageSourceNative *source, OH_ImageRawData **rawData)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | 指向图像源的指针。 |
| [OH_ImageRawData](capi-image-nativemodule-oh-imagerawdata.md) \*\*rawData | 解码后获得的rawData对象的双指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_SOURCE：源错误。<br>IMAGE_SOURCE_INVALID_PARAMETER：rawData对象无效。<br>IMAGE_SOURCE_UNSUPPORTED_MIME_TYPE：不支持的MIME类型。 |

### OH_ImageSourceNative_GetBufferFromRawData()

```c
 Image_ErrorCode OH_ImageSourceNative_GetBufferFromRawData(const OH_ImageRawData *rawData, uint8_t **data, size_t *length)
```

**描述：**

Gets binary data from the rawData object.

<!--Device-Image_ErrorCode OH_ImageSourceNative_GetBufferFromRawData(const OH_ImageRawData *rawData, uint8_t **data, size_t *length)--><!--Device-Image_ErrorCode OH_ImageSourceNative_GetBufferFromRawData(const OH_ImageRawData *rawData, uint8_t **data, size_t *length)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_ImageRawData](capi-image-nativemodule-oh-imagerawdata.md) \*rawData | Pointer to the rawData object. |
| uint8_t \*\*data | Pointer to the binary buffer data. |
| size_t \*length | Pointer to the length of data obtained. |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_SOURCE_INVALID_PARAMETER](capi-image-common-h.md#image_errorcode) if the rawData object is invalid. |

### OH_ImageSourceNative_GetBitsPerPixelFromRawData()

```c
Image_ErrorCode OH_ImageSourceNative_GetBitsPerPixelFromRawData(const OH_ImageRawData *rawData, uint8_t *bitsPerPixel)
```

**描述：**

获取缓冲区数据中每个像素实际占用的位数。

<!--Device-Image_ErrorCode OH_ImageSourceNative_GetBitsPerPixelFromRawData(const OH_ImageRawData *rawData, uint8_t *bitsPerPixel)--><!--Device-Image_ErrorCode OH_ImageSourceNative_GetBitsPerPixelFromRawData(const OH_ImageRawData *rawData, uint8_t *bitsPerPixel)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_ImageRawData](capi-image-nativemodule-oh-imagerawdata.md) \*rawData | 指向rawData对象的指针。 |
| uint8_t \*bitsPerPixel | 指向所获取的每像素位数的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：rawData对象无效。 |

### OH_ImageSourceNative_DestroyImageRawData()

```c
Image_ErrorCode OH_ImageSourceNative_DestroyImageRawData(OH_ImageRawData *rawData)
```

**描述：**

销毁rawData对象。 <br>资源管理：该接口只销毁OH_ImageRawData对象及其内部资源，不会释放OH_ImageSourceNative对象。销毁后，之前通过 [OH_ImageSourceNative_GetBufferFromRawData](capi-image-source-native-h.md#oh_imagesourcenative_getbufferfromrawdata)获取到的data地址立即失效。

<!--Device-Image_ErrorCode OH_ImageSourceNative_DestroyImageRawData(OH_ImageRawData *rawData)--><!--Device-Image_ErrorCode OH_ImageSourceNative_DestroyImageRawData(OH_ImageRawData *rawData)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImageRawData](capi-image-nativemodule-oh-imagerawdata.md) \*rawData | 指向rawData对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_SOURCE_INVALID_PARAMETER：rawData对象无效。 |


