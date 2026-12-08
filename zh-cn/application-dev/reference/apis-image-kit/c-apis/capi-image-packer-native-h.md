# image_packer_native.h

## 概述

图片编码API。

**库：** libimage_packer.so

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 12

**相关模块：** [Image_NativeModule](capi-image-kit-image-nativemodule.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) | - | OH_ImagePackerNative用于将ImageSource、PixelMap、Picture或PixelMap序列编码为图片数据或文件。<br>使用 [OH_ImagePackerNative_Create](capi-image-packer-native-h.md#oh_imagepackernative_create)函数创建OH_ImagePackerNative对象。<br>使用[OH_ImagePackerNative_Release](capi-image-packer-native-h.md#oh_imagepackernative_release) 函数释放OH_ImagePackerNative对象。<br>资源管理：OH_ImagePackerNative使用完成后，应调用[OH_ImagePackerNative_Release](capi-image-packer-native-h.md#oh_imagepackernative_release)释放。 释放OH_ImagePackerNative对象不会释放OH_PackingOptions、OH_PackingOptionsForSequence、OH_ImageSourceNative、 OH_PixelmapNative或OH_PictureNative对象。<br>OH_ImagePackerNative支持的编码方式如下：<br>\| 输入对象 \| 输出位置 \| 编码函数 \| 描述 \|\| -- \| -- \| --<br>\| -- \|\| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \| 数据缓冲区 \| [OH_ImagePackerNative_PackToDataFromImageSource](capi-image-packer-native-h.md#oh_imagepackernative_packtodatafromimagesource) \| 将ImageSource编码为指定格式的数据。 \|\| [OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md) \| 数据缓冲区 \| [OH_ImagePackerNative_PackToDataFromPixelmap](capi-image-packer-native-h.md#oh_imagepackernative_packtodatafrompixelmap) \| 将PixelMap编码为指定格式的数据。 \|\| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) \| 数据缓冲区 \| [OH_ImagePackerNative_PackToDataFromPicture](capi-image-packer-native-h.md#oh_imagepackernative_packtodatafrompicture) \| 将Picture编码为指定格式的数据，仅支持JPEG和HEIF。 \|\| OH_PixelmapNative数组 \| 数据缓冲区 \| [OH_ImagePackerNative_PackToDataFromPixelmapSequence](capi-image-packer-native-h.md#oh_imagepackernative_packtodatafrompixelmapsequence) \| 将PixelMap序列编码为GIF格式数据。 \|\| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md)<br>\| 文件描述符 \| [OH_ImagePackerNative_PackToFileFromImageSource](capi-image-packer-native-h.md#oh_imagepackernative_packtofilefromimagesource) \| 将ImageSource编码到文件中。 \|\| [OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md) \| 文件描述符 \| [OH_ImagePackerNative_PackToFileFromPixelmap](capi-image-packer-native-h.md#oh_imagepackernative_packtofilefrompixelmap) \| 将PixelMap编码到文件中。 \|\| [OH_PictureNative](capi-image-nativemodule-oh-picturenative.md) \| 文件描述符 \| [OH_ImagePackerNative_PackToFileFromPicture](capi-image-packer-native-h.md#oh_imagepackernative_packtofilefrompicture) \| 将Picture编码到文件中，仅支持JPEG和HEIF。 \|\| OH_PixelmapNative数组 \| 文件描述符 \| [OH_ImagePackerNative_PackToFileFromPixelmapSequence](capi-image-packer-native-h.md#oh_imagepackernative_packtofilefrompixelmapsequence) \| 将PixelMap序列编码为GIF格式并写入文件。 \|<br>获取支持编码的图片格式使用 [OH_ImagePackerNative_GetSupportedFormats](capi-image-packer-native-h.md#oh_imagepackernative_getsupportedformats)函数。 |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) | - | OH_PackingOptions是native层封装的图像编码选项结构体，不可直接操作，而是采用函数调用方式创建、释放结构体以及操作具体字段。<br>使用 [OH_PackingOptions_Create](capi-image-packer-native-h.md#oh_packingoptions_create)函数创建OH_PackingOptions对象。<br>使用[OH_PackingOptions_Release](capi-image-packer-native-h.md#oh_packingoptions_release) 函数释放OH_PackingOptions对象。<br>使用约束：OH_PackingOptions用于配置ImageSource、PixelMap或Picture编码参数。<br>资源管理： 释放OH_ImagePackerNative对象不会自动释放OH_PackingOptions对象。OH_PackingOptions使用完成后，应调用[OH_PackingOptions_Release](capi-image-packer-native-h.md#oh_packingoptions_release)释放， 释放后不应继续传入图像编码接口或调用其字段获取和设置接口。<br>OH_PackingOptions结构体内容和操作方式如下：<br>\| 字段类型 \| 字段名称 \| 字段描述 \| 字段获取函数 \| 字段设置函数 \|\| -- \| --<br>\| -- \| -- \| -- \|\| [Image_MimeType](capi-image-nativemodule-image-string.md) \| mimeType \| 目标编码格式的MIME类型。ImageSource或PixelMap编码支持`image/jpeg`、`image/webp` 、`image/png`、`image/heic`或`image/heif`、`image/sdr_astc_4x4`、`image/sdr_sut_superfast_4x4`、`image/hdr_astc_4x4`； Picture编码支持`image/jpeg`、`image/heic`或`image/heif`。实际支持范围以[OH_ImagePackerNative_GetSupportedFormats](capi-image-packer-native-h.md#oh_imagepackernative_getsupportedformats)返回结果为准。 \| [OH_PackingOptions_GetMimeType](capi-image-packer-native-h.md#oh_packingoptions_getmimetype)、[OH_PackingOptions_GetMimeTypeWithNull](capi-image-packer-native-h.md#oh_packingoptions_getmimetypewithnull) \| [OH_PackingOptions_SetMimeType](capi-image-packer-native-h.md#oh_packingoptions_setmimetype) \|\| uint32_t \| quality \| 编码质量，实际编码效果取决于目标编码格式。 \| [OH_PackingOptions_GetQuality](capi-image-packer-native-h.md#oh_packingoptions_getquality) \| [OH_PackingOptions_SetQuality](capi-image-packer-native-h.md#oh_packingoptions_setquality) \|\| bool \| needsPackProperties \| 是否需要编码图像属性，例如Exif。 \| [OH_PackingOptions_GetNeedsPackProperties](capi-image-packer-native-h.md#oh_packingoptions_getneedspackproperties) \| [OH_PackingOptions_SetNeedsPackProperties](capi-image-packer-native-h.md#oh_packingoptions_setneedspackproperties) \|\| int32_t \| desiredDynamicRange \| 编码时期望的图片动态范围，取值见 [IMAGE_PACKER_DYNAMIC_RANGE](capi-image-packer-native-h.md#image_packer_dynamic_range)。 \| [OH_PackingOptions_GetDesiredDynamicRange](capi-image-packer-native-h.md#oh_packingoptions_getdesireddynamicrange) \| [OH_PackingOptions_SetDesiredDynamicRange](capi-image-packer-native-h.md#oh_packingoptions_setdesireddynamicrange) \| |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) | OH_PackingOptionsForSequence | OH_PackingOptionsForSequence是native层封装的GIF序列编码选项结构体，不可直接操作，而是采用函数调用方式创建、释放结构体以及操作具体字段。<br>使用 [OH_PackingOptionsForSequence_Create](capi-image-packer-native-h.md#oh_packingoptionsforsequence_create)函数创建OH_PackingOptionsForSequence对象。<br>使用 [OH_PackingOptionsForSequence_Release](capi-image-packer-native-h.md#oh_packingoptionsforsequence_release)函数释放OH_PackingOptionsForSequence对象。<br>使用约束： OH_PackingOptionsForSequence用于配置PixelMap序列编码为GIF格式时的编码参数，需传入 [OH_ImagePackerNative_PackToDataFromPixelmapSequence](capi-image-packer-native-h.md#oh_imagepackernative_packtodatafrompixelmapsequence)或 [OH_ImagePackerNative_PackToFileFromPixelmapSequence](capi-image-packer-native-h.md#oh_imagepackernative_packtofilefrompixelmapsequence)使用。<br>资源管理：OH_PackingOptionsForSequence使用完成后，应调用 [OH_PackingOptionsForSequence_Release](capi-image-packer-native-h.md#oh_packingoptionsforsequence_release)释放。释放后不应继续传入图像序列编码接口或调用其字段获取和设置接口。通过 [OH_PackingOptionsForSequence_SetDelayTimeList](capi-image-packer-native-h.md#oh_packingoptionsforsequence_setdelaytimelist)和[OH_PackingOptionsForSequence_SetDisposalTypes](capi-image-packer-native-h.md#oh_packingoptionsforsequence_setdisposaltypes) 传入的数组不会被拷贝，调用方需保证OH_PackingOptionsForSequence对象使用期间数组数据有效。释放OH_PackingOptionsForSequence对象不会释放这些数组。<br> OH_PackingOptionsForSequence结构体内容和操作方式如下：<br>\| 字段类型 \| 字段名称 \| 字段描述 \| 字段获取函数 \| 字段设置函数 \|\| -- \| -- \| -- \| -- \| -- \|\| uint32_t \| frameCount \| 编码时指定的帧数，编码时必须大于0。 \| [OH_PackingOptionsForSequence_GetFrameCount](capi-image-packer-native-h.md#oh_packingoptionsforsequence_getframecount) \| [OH_PackingOptionsForSequence_SetFrameCount](capi-image-packer-native-h.md#oh_packingoptionsforsequence_setframecount) \|\| int32_t\| delayTimeList \| 编码时图片的延迟时间数组， 数组中的每个延迟时间必须大于0且不超过65535，单位为10毫秒（ms）。 \| [OH_PackingOptionsForSequence_GetDelayTimeList](capi-image-packer-native-h.md#oh_packingoptionsforsequence_getdelaytimelist) \| [OH_PackingOptionsForSequence_SetDelayTimeList](capi-image-packer-native-h.md#oh_packingoptionsforsequence_setdelaytimelist) \|\| uint32_t\| disposalTypes \| 编码时图片的过渡帧模式数组，数组中的每个取值必须小于等于3， 取值含义见[OH_PackingOptionsForSequence_SetDisposalTypes](capi-image-packer-native-h.md#oh_packingoptionsforsequence_setdisposaltypes)。 \| [OH_PackingOptionsForSequence_GetDisposalTypes](capi-image-packer-native-h.md#oh_packingoptionsforsequence_getdisposaltypes) \| [OH_PackingOptionsForSequence_SetDisposalTypes](capi-image-packer-native-h.md#oh_packingoptionsforsequence_setdisposaltypes) \|\| uint32_t \| loopCount \| 编码时图片循环播放次数，取值范围为[0, 65535]。 \| [OH_PackingOptionsForSequence_GetLoopCount](capi-image-packer-native-h.md#oh_packingoptionsforsequence_getloopcount) \| [OH_PackingOptionsForSequence_SetLoopCount](capi-image-packer-native-h.md#oh_packingoptionsforsequence_setloopcount) \| |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [IMAGE_PACKER_DYNAMIC_RANGE](#image_packer_dynamic_range) | IMAGE_PACKER_DYNAMIC_RANGE | 编码指定动态范围。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [Image_ErrorCode OH_PackingOptions_Create(OH_PackingOptions \*\*options)](#oh_packingoptions_create) | 创建PackingOptions结构体的指针。 <br>使用约束：options不能为空指针；接口返回失败时，输出参数内容不应使用。 <br>资源管理：接口成功返回的OH_PackingOptions对象由调用方管理，使用完成后应调用[OH_PackingOptions_Release](capi-image-packer-native-h.md#oh_packingoptions_release)释放。 |
| [Image_ErrorCode OH_PackingOptions_GetMimeType(OH_PackingOptions \*options, Image_MimeType \*format)](#oh_packingoptions_getmimetype) | 获取编码参数中的MIME类型。该接口获取的format.data缺少字符串结束符'\0'，请谨慎使用。 <br>使用约束：options和format均不能为空指针。调用前若format->size不为0，则format->size必须大于或等于当前MIME类型长度。接口返回失败时，不应读取format.data。 <br>资源管理：接口执行成功后，format.data由接口分配，调用方使用完成后应使用free()释放。该接口返回的format.data不以字符串结束符'\0'结尾，如需按C字符串处理，建议使用 [OH_PackingOptions_GetMimeTypeWithNull](capi-image-packer-native-h.md#oh_packingoptions_getmimetypewithnull)。 |
| [Image_ErrorCode OH_PackingOptions_GetMimeTypeWithNull(OH_PackingOptions \*options, Image_MimeType \*format)](#oh_packingoptions_getmimetypewithnull) | 获取编码参数中的MIME类型。该接口获取的format.data以字符串结束符'\0'结尾。 <br>使用场景：适用于读取字符串形式的MIME类型。与[OH_PackingOptions_GetMimeType](capi-image-packer-native-h.md#oh_packingoptions_getmimetype)相比，本接口返回的format.data以'\0'结尾，更适合直接按C字符串处理。 <br>使用约束：options和format均不能为空指针。调用前若format->size不为0，则format->size必须大于或等于当前MIME类型长度。接口返回失败时，不应读取format.data。 <br>资源管理：接口执行成功后，format.data由接口分配，调用方使用完成后应使用free()释放。 |
| [Image_ErrorCode OH_PackingOptions_SetMimeType(OH_PackingOptions \*options, Image_MimeType \*format)](#oh_packingoptions_setmimetype) | Sets the MIME type. |
| [Image_ErrorCode OH_PackingOptions_GetQuality(OH_PackingOptions \*options, uint32_t \*quality)](#oh_packingoptions_getquality) | 获取编码质量。 <br>使用约束：options和quality均不能为空指针。接口返回失败时，输出参数内容不应使用。 |
| [Image_ErrorCode OH_PackingOptions_SetQuality(OH_PackingOptions \*options, uint32_t quality)](#oh_packingoptions_setquality) | 设置编码质量。 <br>使用约束：options不能为空指针，quality取值范围为[0, 100]。OH_PackingOptions创建后，quality默认值为0，建议设置quality不低于80。quality的实际效果取决于目标编码格式。 |
| [Image_ErrorCode OH_PackingOptions_GetNeedsPackProperties(OH_PackingOptions \*options, bool \*needsPackProperties)](#oh_packingoptions_getneedspackproperties) | 获取OH_PackingOptions结构体的needsPackProperties参数。 <br>使用约束：options和needsPackProperties均不能为空指针。接口返回失败时，输出参数内容不应使用。 |
| [Image_ErrorCode OH_PackingOptions_SetNeedsPackProperties(OH_PackingOptions \*options, bool needsPackProperties)](#oh_packingoptions_setneedspackproperties) | 设置OH_PackingOptions结构体的needsPackProperties参数。 <br>使用场景：当需要在编码输出中保留或写入图片属性信息（例如Exif）时，将needsPackProperties设置为true。如果只关心像素内容、希望减少输出数据体积或目标格式不需要保留属性信息，可设置为false。 <br>使用约束：options不能为空指针。 |
| [Image_ErrorCode OH_PackingOptions_GetDesiredDynamicRange(OH_PackingOptions \*options, int32_t\* desiredDynamicRange)](#oh_packingoptions_getdesireddynamicrange) | 获取编码时期望的图片动态范围。 <br>使用约束：options和desiredDynamicRange均不能为空指针。接口返回失败时，输出参数内容不应使用。 |
| [Image_ErrorCode OH_PackingOptions_SetDesiredDynamicRange(OH_PackingOptions \*options, int32_t desiredDynamicRange)](#oh_packingoptions_setdesireddynamicrange) | 设置编码时期望的图片动态范围。 <br>使用约束：options不能为空指针。 |
| [Image_ErrorCode OH_PackingOptions_Release(OH_PackingOptions \*options)](#oh_packingoptions_release) | 释放OH_PackingOptions指针。 <br>使用约束：options不能为空指针。 <br>资源管理：由[OH_PackingOptions_Create](capi-image-packer-native-h.md#oh_packingoptions_create)成功创建的对象，都应在编码完成后调用本接口释放。释放OH_PackingOptions不会影响已经完成的编码输出， 也不会释放OH_ImagePackerNative对象；调用该接口后，options指向的OH_PackingOptions对象会被释放，不应继续使用。 |
| [Image_ErrorCode OH_PackingOptionsForSequence_Create(OH_PackingOptionsForSequence \*\*options)](#oh_packingoptionsforsequence_create) | 创建OH_PackingOptionsForSequence结构体的指针。 <br>使用约束：options不能为空指针。接口返回失败时，输出参数内容不应使用。 <br>资源管理：接口成功返回的OH_PackingOptionsForSequence对象由调用方管理，使用完成后应调用[OH_PackingOptionsForSequence_Release](capi-image-packer-native-h.md#oh_packingoptionsforsequence_release)释放。 |
| [Image_ErrorCode OH_PackingOptionsForSequence_SetFrameCount(OH_PackingOptionsForSequence \*options, uint32_t frameCount)](#oh_packingoptionsforsequence_setframecount) | 设置编码时指定的帧数。 <br>使用约束：options不能为空指针。 |
| [Image_ErrorCode OH_PackingOptionsForSequence_GetFrameCount(OH_PackingOptionsForSequence \*options, uint32_t \*frameCount)](#oh_packingoptionsforsequence_getframecount) | 获取编码时指定的帧数。 <br>使用约束：options和frameCount均不能为空指针。接口返回失败时，输出参数内容不应使用。 |
| [Image_ErrorCode OH_PackingOptionsForSequence_SetDelayTimeList(OH_PackingOptionsForSequence \*options, int32_t \*delayTimeList, size_t delayTimeListLength)](#oh_packingoptionsforsequence_setdelaytimelist) | 设定编码时图片的延迟时间数组。 <br>使用约束：options不能为空指针。 <br>资源管理：接口会保存传入的delayTimeList指针，不拷贝数组内容。调用方需保证OH_PackingOptionsForSequence对象使用期间delayTimeList指向的数据有效。多次调用该接口时， 新的delayTimeList指针会替换此前保存的指针。 |
| [Image_ErrorCode OH_PackingOptionsForSequence_GetDelayTimeList(OH_PackingOptionsForSequence \*options, int32_t \*delayTimeList, size_t delayTimeListLength)](#oh_packingoptionsforsequence_getdelaytimelist) | 获取编码时图片的延迟时间数组。 <br>使用约束：options和delayTimeList均不能为空指针，delayTimeListLength必须大于0。接口会将已设置的延迟时间数组拷贝到调用方传入的delayTimeList缓冲区。接口返回失败时， 输出缓冲区内容不应使用。 |
| [Image_ErrorCode OH_PackingOptionsForSequence_SetDisposalTypes(OH_PackingOptionsForSequence \*options, uint32_t \*disposalTypes, size_t disposalTypesLength)](#oh_packingoptionsforsequence_setdisposaltypes) | 设定编码时图片的过渡帧模式数组。 <br>使用约束：options不能为空指针。 <br>资源管理：接口会保存传入的disposalTypes指针，不拷贝数组内容。调用方需保证OH_PackingOptionsForSequence对象使用期间disposalTypes指向的数据有效。多次调用该接口时， 新的disposalTypes指针会替换此前保存的指针。 |
| [Image_ErrorCode OH_PackingOptionsForSequence_GetDisposalTypes(OH_PackingOptionsForSequence \*options, uint32_t \*disposalTypes, size_t disposalTypesLength)](#oh_packingoptionsforsequence_getdisposaltypes) | 获取编码时图片的过渡帧模式数组。 <br>使用约束：options和disposalTypes均不能为空指针，disposalTypesLength必须大于0。接口会将已设置的过渡帧模式数组拷贝到调用方传入的disposalTypes缓冲区。接口返回失败时， 输出缓冲区内容不应使用。 |
| [Image_ErrorCode OH_PackingOptionsForSequence_SetLoopCount(OH_PackingOptionsForSequence \*options, uint32_t loopCount)](#oh_packingoptionsforsequence_setloopcount) | 设定编码时图片循环播放次数，取值范围为[0, 65535]，0表示无限循环；若无此字段，则表示不循环播放。 <br>使用约束：options不能为空指针。本接口仅保存传入的loopCount。当loopCount大于65535时，本接口仍会返回成功，但后续调用 [OH_ImagePackerNative_PackToDataFromPixelmapSequence](capi-image-packer-native-h.md#oh_imagepackernative_packtodatafrompixelmapsequence)或 [OH_ImagePackerNative_PackToFileFromPixelmapSequence](capi-image-packer-native-h.md#oh_imagepackernative_packtofilefrompixelmapsequence)编码时会返回参数错误。 |
| [Image_ErrorCode OH_PackingOptionsForSequence_GetLoopCount(OH_PackingOptionsForSequence \*options, uint32_t \*loopCount)](#oh_packingoptionsforsequence_getloopcount) | 获取编码时图片循环播放次数。 <br>使用约束：options和loopCount均不能为空指针。接口返回失败时，输出参数内容不应使用。 |
| [Image_ErrorCode OH_PackingOptionsForSequence_Release(OH_PackingOptionsForSequence \*options)](#oh_packingoptionsforsequence_release) | 释放OH_PackingOptionsForSequence指针。 <br>使用约束：options不能为空指针。 <br>资源管理：调用该接口后，options指向的OH_PackingOptionsForSequence对象会被释放，不应继续使用。释放OH_PackingOptionsForSequence对象不会释放通过 [OH_PackingOptionsForSequence_SetDelayTimeList](capi-image-packer-native-h.md#oh_packingoptionsforsequence_setdelaytimelist)或[OH_PackingOptionsForSequence_SetDisposalTypes](capi-image-packer-native-h.md#oh_packingoptionsforsequence_setdisposaltypes)传入的数组。 |
| [Image_ErrorCode OH_ImagePackerNative_Create(OH_ImagePackerNative \*\*imagePacker)](#oh_imagepackernative_create) | 创建OH_ImagePackerNative指针。 <br>使用场景：适用于将ImageSource、PixelMap、Picture或PixelMap序列编码为JPEG、PNG、WebP等格式的数据或文件。创建ImagePacker后， 需要结合OH_PackingOptions或OH_PackingOptionsForSequence设置编码格式、质量、是否保留图片属性等参数。 <br>使用约束：imagePacker不能为空指针。接口返回失败时，输出参数内容不应使用。 <br>资源管理：成功创建的OH_ImagePackerNative对象由调用方持有，使用完成后必须调用[OH_ImagePackerNative_Release](capi-image-packer-native-h.md#oh_imagepackernative_release)释放。Packer不会接管输入ImageSource、 PixelMap、Picture或编码参数对象的生命周期。 |
| [Image_ErrorCode OH_ImagePackerNative_PackToDataFromImageSource(OH_ImagePackerNative \*imagePacker, OH_PackingOptions \*options, OH_ImageSourceNative \*imageSource, uint8_t \*outData, size_t \*size)](#oh_imagepackernative_packtodatafromimagesource) | 将ImageSource编码为指定格式的数据。 <br>使用场景：适用于将已有ImageSource转码为另一种图片格式，或在修改图片属性后重新输出为内存数据。 <br>使用约束：imagePacker、options、imageSource、outData和size均不能为空指针。调用前，*size应设置为outData的容量。接口返回失败时，不应使用outData中的内容或size输出值。 <br>资源管理：outData由调用方申请和释放。调用前，*size应设置为outData可写缓冲区大小。调用成功后，*size会更新为实际写入的编码数据长度。imagePacker、 options和imageSource的生命周期仍由调用方管理，本接口不会释放这些对象。 |
| [Image_ErrorCode OH_ImagePackerNative_PackToDataFromPixelmap(OH_ImagePackerNative \*imagePacker, OH_PackingOptions \*options, OH_PixelmapNative \*pixelmap, uint8_t \*outData, size_t \*size)](#oh_imagepackernative_packtodatafrompixelmap) | 将Pixelmap编码为指定格式的数据。 <br>使用场景：适用于将解码、编辑、绘制或算法处理后的PixelMap编码为JPEG、PNG、WebP等格式的内存数据，以便上传、缓存或继续写入文件。 <br>使用约束：imagePacker、options、pixelmap、outData和size均不能为空指针。调用前，*size应设置为outData的容量；接口返回失败时，不应使用outData中的内容或size输出值。 <br>资源管理：outData由调用方申请和释放。调用前，*size应设置为outData可写缓冲区大小。调用成功后，*size会更新为实际写入的编码数据长度。imagePacker、 options和pixelmap的生命周期仍由调用方管理，本接口不会释放这些对象。 |
| [Image_ErrorCode OH_ImagePackerNative_PackToDataFromPicture(OH_ImagePackerNative \*imagePacker, OH_PackingOptions \*options, OH_PictureNative \*picture, uint8_t \*outData, size_t \*size)](#oh_imagepackernative_packtodatafrompicture) | 将Picture编码为指定格式的数据。 <br>使用约束：imagePacker、options、picture、outData和size均不能为空指针。调用前，*size应设置为outData的容量。接口返回失败时，不应使用outData中的内容或size输出值。 <br>资源管理：outData由调用方申请和释放。调用前，*size应设置为outData可写缓冲区大小。调用成功后，*size会更新为实际写入的编码数据长度。imagePacker、 options和picture的生命周期仍由调用方管理，本接口不会释放这些对象。 |
| [Image_ErrorCode OH_ImagePackerNative_PackToDataFromPixelmapSequence(OH_ImagePackerNative \*imagePacker, OH_PackingOptionsForSequence \*options, OH_PixelmapNative \*\*pixelmapSequence, size_t sequenceLength, uint8_t \*outData, size_t \*outDataSize)](#oh_imagepackernative_packtodatafrompixelmapsequence) | 将Pixelmap序列编码为数据。 <br>使用场景：适用于将多帧PixelMap编码为动图或其他支持序列帧的图片格式。编码前应通过OH_PackingOptionsForSequence设置帧数、延迟时间、循环次数等参数。 <br>使用约束：接口返回失败时，不应使用outData中的内容或outDataSize输出值。 <br>资源管理：outData由调用方申请和释放。imagePacker、options和pixelmapSequence中PixelMap对象的生命周期仍由调用方管理，本接口不会释放这些对象。 |
| [Image_ErrorCode OH_ImagePackerNative_PackToFileFromImageSource(OH_ImagePackerNative \*imagePacker, OH_PackingOptions \*options, OH_ImageSourceNative \*imageSource, int32_t fd)](#oh_imagepackernative_packtofilefromimagesource) | 将一个ImageSource编码到文件中。 <br>使用场景：适用于将ImageSource转码后直接写入文件描述符，避免调用方自行管理编码后的内存缓冲区。 <br>使用约束：imagePacker、options和imageSource均不能为空指针，fd必须为可写文件描述符。 <br>资源管理：fd必须是可写文件描述符，文件描述符的打开和关闭由调用方负责。接口不会释放imagePacker、options或imageSource。 |
| [Image_ErrorCode OH_ImagePackerNative_PackToFileFromPixelmap(OH_ImagePackerNative \*imagePacker, OH_PackingOptions \*options, OH_PixelmapNative \*pixelmap, int32_t fd)](#oh_imagepackernative_packtofilefrompixelmap) | 将一个Pixelmap编码到文件中。 <br>使用场景：适用于将处理后的PixelMap直接保存为文件。与PackToDataFromPixelmap相比，该接口不需要调用方预先分配输出数据缓冲区。 <br>使用约束：imagePacker、options和pixelmap均不能为空指针，fd必须为可写文件描述符。 <br>资源管理：fd必须是可写文件描述符，文件描述符的打开和关闭由调用方负责。接口不会释放imagePacker、options或pixelmap。 |
| [Image_ErrorCode OH_ImagePackerNative_PackToFileFromPicture(OH_ImagePackerNative \*imagePacker, OH_PackingOptions \*options, OH_PictureNative \*picture, int32_t fd)](#oh_imagepackernative_packtofilefrompicture) | 将一个Picture编码到文件中。 <br>使用约束：imagePacker、options和picture均不能为空指针，fd必须为可写文件描述符。 <br>资源管理：fd的打开和关闭由调用方负责。接口不会释放imagePacker、options或picture。 |
| [Image_ErrorCode OH_ImagePackerNative_PackToFileFromPixelmapSequence(OH_ImagePackerNative \*imagePacker, OH_PackingOptionsForSequence \*options, OH_PixelmapNative \*\*pixelmapSequence, size_t sequenceLength, int32_t fd)](#oh_imagepackernative_packtofilefrompixelmapsequence) | 将一个Pixelmap序列编码到文件中。 <br>使用约束：接口返回失败时，目标文件中的内容不应继续使用。 <br>资源管理：fd的打开和关闭由调用方负责。接口不会释放imagePacker、options或pixelmapSequence中的PixelMap对象。 |
| [Image_ErrorCode OH_ImagePackerNative_Release(OH_ImagePackerNative \*imagePacker)](#oh_imagepackernative_release) | 释放OH_ImagePackerNative指针。 <br>使用约束：imagePacker不能为空指针。 <br>资源管理：由[OH_ImagePackerNative_Create](capi-image-packer-native-h.md#oh_imagepackernative_create)成功创建的对象，在使用完毕后必须调用本接口释放。释放Packer不会释放OH_PackingOptions、 OH_PackingOptionsForSequence、OH_ImageSourceNative、OH_PixelmapNative或OH_PictureNative对象。调用该接口后， imagePacker指向的OH_ImagePackerNative对象会被释放，不应继续使用。 |
| [Image_ErrorCode OH_ImagePackerNative_GetSupportedFormats(Image_MimeType\*\* supportedFormats, size_t\* length)](#oh_imagepackernative_getsupportedformats) | 获取支持编码的图片格式。 <br>使用场景：适用于在编码前动态查询当前系统支持的目标格式，并据此设置[OH_PackingOptions_SetMimeType](capi-image-packer-native-h.md#oh_packingoptions_setmimetype)的MIME类型。 <br>使用约束：supportedFormats和length均不能为空指针。接口返回失败时，输出参数内容不应使用。 <br>资源管理：接口成功返回的supportedFormats数组由系统内部管理，调用方不需要也不应释放或修改。如需长期保存，应自行拷贝数组内容。 |

## 枚举类型说明

### IMAGE_PACKER_DYNAMIC_RANGE

```c
enum IMAGE_PACKER_DYNAMIC_RANGE
```

**描述：**

编码指定动态范围。

<!--Device-enum IMAGE_PACKER_DYNAMIC_RANGE--><!--Device-enum IMAGE_PACKER_DYNAMIC_RANGE-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| IMAGE_PACKER_DYNAMIC_RANGE_AUTO = 0 | 编码动态范围根据图像信息自适应。<br><!--Device-IMAGE_PACKER_DYNAMIC_RANGE_AUTO = 0--><!--Device-IMAGE_PACKER_DYNAMIC_RANGE_AUTO = 0-End--> |
| IMAGE_PACKER_DYNAMIC_RANGE_SDR = 1 | 编码图片为标准动态范围。<br><!--Device-IMAGE_PACKER_DYNAMIC_RANGE_SDR = 1--><!--Device-IMAGE_PACKER_DYNAMIC_RANGE_SDR = 1-End--> |


## 函数说明

### OH_PackingOptions_Create()

```c
Image_ErrorCode OH_PackingOptions_Create(OH_PackingOptions **options)
```

**描述：**

创建PackingOptions结构体的指针。 <br>使用约束：options不能为空指针；接口返回失败时，输出参数内容不应使用。 <br>资源管理：接口成功返回的OH_PackingOptions对象由调用方管理，使用完成后应调用[OH_PackingOptions_Release](capi-image-packer-native-h.md#oh_packingoptions_release)释放。

<!--Device-Image_ErrorCode OH_PackingOptions_Create(OH_PackingOptions **options)--><!--Device-Image_ErrorCode OH_PackingOptions_Create(OH_PackingOptions **options)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 12

**资源释放：** [OH_PackingOptions_Release](#oh_packingoptions_release)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*\*options | 用于操作的PackingOptions指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PackingOptions_GetMimeType()

```c
Image_ErrorCode OH_PackingOptions_GetMimeType(OH_PackingOptions *options, Image_MimeType *format)
```

**描述：**

获取编码参数中的MIME类型。该接口获取的format.data缺少字符串结束符'\0'，请谨慎使用。 <br>使用约束：options和format均不能为空指针。调用前若format->size不为0，则format->size必须大于或等于当前MIME类型长度。接口返回失败时，不应读取format.data。 <br>资源管理：接口执行成功后，format.data由接口分配，调用方使用完成后应使用free()释放。该接口返回的format.data不以字符串结束符'\0'结尾，如需按C字符串处理，建议使用 [OH_PackingOptions_GetMimeTypeWithNull](capi-image-packer-native-h.md#oh_packingoptions_getmimetypewithnull)。

<!--Device-Image_ErrorCode OH_PackingOptions_GetMimeType(OH_PackingOptions *options, Image_MimeType *format)--><!--Device-Image_ErrorCode OH_PackingOptions_GetMimeType(OH_PackingOptions *options, Image_MimeType *format)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | 被操作的OH_PackingOptions指针。 |
| [Image_MimeType](capi-image-nativemodule-image-string.md) \*format | 图像格式。format无需手动初始化，系统将分配内存，但必须在使用后释放内存。 <br>该接口获取到的format.data缺少字符串结束符'\0'，需要检查实际数据长度是否超出了申请缓冲区的长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：options为空，或者format为空。<br>IMAGE_ALLOC_FAILED：内存分配失败。<br>IMAGE_COPY_FAILED：内存拷贝失败。 |

### OH_PackingOptions_GetMimeTypeWithNull()

```c
Image_ErrorCode OH_PackingOptions_GetMimeTypeWithNull(OH_PackingOptions *options, Image_MimeType *format)
```

**描述：**

获取编码参数中的MIME类型。该接口获取的format.data以字符串结束符'\0'结尾。 <br>使用场景：适用于读取字符串形式的MIME类型。与[OH_PackingOptions_GetMimeType](capi-image-packer-native-h.md#oh_packingoptions_getmimetype)相比，本接口返回的format.data以'\0'结尾，更适合直接按C字符串处理。 <br>使用约束：options和format均不能为空指针。调用前若format->size不为0，则format->size必须大于或等于当前MIME类型长度。接口返回失败时，不应读取format.data。 <br>资源管理：接口执行成功后，format.data由接口分配，调用方使用完成后应使用free()释放。

<!--Device-Image_ErrorCode OH_PackingOptions_GetMimeTypeWithNull(OH_PackingOptions *options, Image_MimeType *format)--><!--Device-Image_ErrorCode OH_PackingOptions_GetMimeTypeWithNull(OH_PackingOptions *options, Image_MimeType *format)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | 编码参数指针。 |
| [Image_MimeType](capi-image-nativemodule-image-string.md) \*format | 编码参数中的 MIME 类型的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_PACKER_INVALID_PARAMETER：options或format为空。 |

### OH_PackingOptions_SetMimeType()

```c
Image_ErrorCode OH_PackingOptions_SetMimeType(OH_PackingOptions *options, Image_MimeType *format)
```

**描述：**

Sets the MIME type.

<!--Device-Image_ErrorCode OH_PackingOptions_SetMimeType(OH_PackingOptions *options, Image_MimeType *format)--><!--Device-Image_ErrorCode OH_PackingOptions_SetMimeType(OH_PackingOptions *options, Image_MimeType *format)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | Pointer to an OH_PackingOptions struct. |
| [Image_MimeType](capi-image-nativemodule-image-string.md) \*format | Pointer to a MIME type string in the form "type/subtype". |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) options is nullptr, or format is nullptr. <br>[IMAGE_ALLOC_FAILED](capi-image-common-h.md#image_errorcode) allocate memory failed. <br>[IMAGE_COPY_FAILED](capi-image-common-h.md#image_errorcode) copy memory failed. |

### OH_PackingOptions_GetQuality()

```c
Image_ErrorCode OH_PackingOptions_GetQuality(OH_PackingOptions *options, uint32_t *quality)
```

**描述：**

获取编码质量。 <br>使用约束：options和quality均不能为空指针。接口返回失败时，输出参数内容不应使用。

<!--Device-Image_ErrorCode OH_PackingOptions_GetQuality(OH_PackingOptions *options, uint32_t *quality)--><!--Device-Image_ErrorCode OH_PackingOptions_GetQuality(OH_PackingOptions *options, uint32_t *quality)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | 被操作的OH_PackingOptions指针。 |
| uint32_t \*quality | 编码质量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PackingOptions_SetQuality()

```c
Image_ErrorCode OH_PackingOptions_SetQuality(OH_PackingOptions *options, uint32_t quality)
```

**描述：**

设置编码质量。 <br>使用约束：options不能为空指针，quality取值范围为[0, 100]。OH_PackingOptions创建后，quality默认值为0，建议设置quality不低于80。quality的实际效果取决于目标编码格式。

<!--Device-Image_ErrorCode OH_PackingOptions_SetQuality(OH_PackingOptions *options, uint32_t quality)--><!--Device-Image_ErrorCode OH_PackingOptions_SetQuality(OH_PackingOptions *options, uint32_t quality)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | 被操作的OH_PackingOptions指针。 |
| uint32_t quality | 编码质量，取值范围为[0, 100]，默认值为0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：options或quality为空。 |

### OH_PackingOptions_GetNeedsPackProperties()

```c
Image_ErrorCode OH_PackingOptions_GetNeedsPackProperties(OH_PackingOptions *options, bool *needsPackProperties)
```

**描述：**

获取OH_PackingOptions结构体的needsPackProperties参数。 <br>使用约束：options和needsPackProperties均不能为空指针。接口返回失败时，输出参数内容不应使用。

<!--Device-Image_ErrorCode OH_PackingOptions_GetNeedsPackProperties(OH_PackingOptions *options, bool *needsPackProperties)--><!--Device-Image_ErrorCode OH_PackingOptions_GetNeedsPackProperties(OH_PackingOptions *options, bool *needsPackProperties)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | 被操作的OH_PackingOptions指针。 |
| bool \*needsPackProperties | 是否需要编码图片属性信息（例如Exif）。true表示需要，false表示不需要。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PackingOptions_SetNeedsPackProperties()

```c
Image_ErrorCode OH_PackingOptions_SetNeedsPackProperties(OH_PackingOptions *options, bool needsPackProperties)
```

**描述：**

设置OH_PackingOptions结构体的needsPackProperties参数。 <br>使用场景：当需要在编码输出中保留或写入图片属性信息（例如Exif）时，将needsPackProperties设置为true。如果只关心像素内容、希望减少输出数据体积或目标格式不需要保留属性信息，可设置为false。 <br>使用约束：options不能为空指针。

<!--Device-Image_ErrorCode OH_PackingOptions_SetNeedsPackProperties(OH_PackingOptions *options, bool needsPackProperties)--><!--Device-Image_ErrorCode OH_PackingOptions_SetNeedsPackProperties(OH_PackingOptions *options, bool needsPackProperties)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | 被操作的OH_PackingOptions指针。 |
| bool needsPackProperties | 是否需要编码图片属性信息（例如Exif）。true表示需要，false表示不需要。默认值为false。 <br>如果原始图片本身没有Exif数据，那么即使设置needsPackProperties为true，输出文件也不会包含这些属性。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PackingOptions_GetDesiredDynamicRange()

```c
Image_ErrorCode OH_PackingOptions_GetDesiredDynamicRange(OH_PackingOptions *options, int32_t* desiredDynamicRange)
```

**描述：**

获取编码时期望的图片动态范围。 <br>使用约束：options和desiredDynamicRange均不能为空指针。接口返回失败时，输出参数内容不应使用。

<!--Device-Image_ErrorCode OH_PackingOptions_GetDesiredDynamicRange(OH_PackingOptions *options, int32_t* desiredDynamicRange)--><!--Device-Image_ErrorCode OH_PackingOptions_GetDesiredDynamicRange(OH_PackingOptions *options, int32_t* desiredDynamicRange)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | 被操作的OH_PackingOptions指针。 |
| int32_t\* desiredDynamicRange | 期望的动态范围[IMAGE_PACKER_DYNAMIC_RANGE](capi-image-packer-native-h.md#image_packer_dynamic_range)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PackingOptions_SetDesiredDynamicRange()

```c
Image_ErrorCode OH_PackingOptions_SetDesiredDynamicRange(OH_PackingOptions *options, int32_t desiredDynamicRange)
```

**描述：**

设置编码时期望的图片动态范围。 <br>使用约束：options不能为空指针。

<!--Device-Image_ErrorCode OH_PackingOptions_SetDesiredDynamicRange(OH_PackingOptions *options, int32_t desiredDynamicRange)--><!--Device-Image_ErrorCode OH_PackingOptions_SetDesiredDynamicRange(OH_PackingOptions *options, int32_t desiredDynamicRange)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | 被操作的OH_PackingOptions指针。 |
| int32_t desiredDynamicRange | 期望的动态范围[IMAGE_PACKER_DYNAMIC_RANGE](capi-image-packer-native-h.md#image_packer_dynamic_range)。默认值为IMAGE_PACKER_DYNAMIC_RANGE_SDR。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PackingOptions_Release()

```c
Image_ErrorCode OH_PackingOptions_Release(OH_PackingOptions *options)
```

**描述：**

释放OH_PackingOptions指针。 <br>使用约束：options不能为空指针。 <br>资源管理：由[OH_PackingOptions_Create](capi-image-packer-native-h.md#oh_packingoptions_create)成功创建的对象，都应在编码完成后调用本接口释放。释放OH_PackingOptions不会影响已经完成的编码输出， 也不会释放OH_ImagePackerNative对象；调用该接口后，options指向的OH_PackingOptions对象会被释放，不应继续使用。

<!--Device-Image_ErrorCode OH_PackingOptions_Release(OH_PackingOptions *options)--><!--Device-Image_ErrorCode OH_PackingOptions_Release(OH_PackingOptions *options)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | 被操作的OH_PackingOptions指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PackingOptionsForSequence_Create()

```c
Image_ErrorCode OH_PackingOptionsForSequence_Create(OH_PackingOptionsForSequence **options)
```

**描述：**

创建OH_PackingOptionsForSequence结构体的指针。 <br>使用约束：options不能为空指针。接口返回失败时，输出参数内容不应使用。 <br>资源管理：接口成功返回的OH_PackingOptionsForSequence对象由调用方管理，使用完成后应调用[OH_PackingOptionsForSequence_Release](capi-image-packer-native-h.md#oh_packingoptionsforsequence_release)释放。

<!--Device-Image_ErrorCode OH_PackingOptionsForSequence_Create(OH_PackingOptionsForSequence **options)--><!--Device-Image_ErrorCode OH_PackingOptionsForSequence_Create(OH_PackingOptionsForSequence **options)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*\*options | 用于操作的OH_PackingOptionsForSequence指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PackingOptionsForSequence_SetFrameCount()

```c
Image_ErrorCode OH_PackingOptionsForSequence_SetFrameCount(OH_PackingOptionsForSequence *options, uint32_t frameCount)
```

**描述：**

设置编码时指定的帧数。 <br>使用约束：options不能为空指针。

<!--Device-Image_ErrorCode OH_PackingOptionsForSequence_SetFrameCount(OH_PackingOptionsForSequence *options, uint32_t frameCount)--><!--Device-Image_ErrorCode OH_PackingOptionsForSequence_SetFrameCount(OH_PackingOptionsForSequence *options, uint32_t frameCount)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*options | 用于操作的OH_PackingOptionsForSequence指针。 |
| uint32_t frameCount | 图片的帧数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PackingOptionsForSequence_GetFrameCount()

```c
Image_ErrorCode OH_PackingOptionsForSequence_GetFrameCount(OH_PackingOptionsForSequence *options, uint32_t *frameCount)
```

**描述：**

获取编码时指定的帧数。 <br>使用约束：options和frameCount均不能为空指针。接口返回失败时，输出参数内容不应使用。

<!--Device-Image_ErrorCode OH_PackingOptionsForSequence_GetFrameCount(OH_PackingOptionsForSequence *options, uint32_t *frameCount)--><!--Device-Image_ErrorCode OH_PackingOptionsForSequence_GetFrameCount(OH_PackingOptionsForSequence *options, uint32_t *frameCount)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*options | 用于操作的OH_PackingOptionsForSequence指针。 |
| uint32_t \*frameCount | 图片的帧数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PackingOptionsForSequence_SetDelayTimeList()

```c
Image_ErrorCode OH_PackingOptionsForSequence_SetDelayTimeList(OH_PackingOptionsForSequence *options, int32_t *delayTimeList, size_t delayTimeListLength)
```

**描述：**

设定编码时图片的延迟时间数组。 <br>使用约束：options不能为空指针。 <br>资源管理：接口会保存传入的delayTimeList指针，不拷贝数组内容。调用方需保证OH_PackingOptionsForSequence对象使用期间delayTimeList指向的数据有效。多次调用该接口时， 新的delayTimeList指针会替换此前保存的指针。

<!--Device-Image_ErrorCode OH_PackingOptionsForSequence_SetDelayTimeList(OH_PackingOptionsForSequence *options, int32_t *delayTimeList, size_t delayTimeListLength)--><!--Device-Image_ErrorCode OH_PackingOptionsForSequence_SetDelayTimeList(OH_PackingOptionsForSequence *options, int32_t *delayTimeList, size_t delayTimeListLength)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*options | 用于操作的OH_PackingOptionsForSequence指针。 |
| int32_t \*delayTimeList | 图片延迟时间数组的指针。延迟时间的单位为10毫秒（ms）。 |
| size_t delayTimeListLength | 图片延迟时间数组的长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PackingOptionsForSequence_GetDelayTimeList()

```c
Image_ErrorCode OH_PackingOptionsForSequence_GetDelayTimeList(OH_PackingOptionsForSequence *options, int32_t *delayTimeList, size_t delayTimeListLength)
```

**描述：**

获取编码时图片的延迟时间数组。 <br>使用约束：options和delayTimeList均不能为空指针，delayTimeListLength必须大于0。接口会将已设置的延迟时间数组拷贝到调用方传入的delayTimeList缓冲区。接口返回失败时， 输出缓冲区内容不应使用。

<!--Device-Image_ErrorCode OH_PackingOptionsForSequence_GetDelayTimeList(OH_PackingOptionsForSequence *options, int32_t *delayTimeList, size_t delayTimeListLength)--><!--Device-Image_ErrorCode OH_PackingOptionsForSequence_GetDelayTimeList(OH_PackingOptionsForSequence *options, int32_t *delayTimeList, size_t delayTimeListLength)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*options | 用于操作的OH_PackingOptionsForSequence指针。 |
| int32_t \*delayTimeList | 图片延迟时间数组的指针。 |
| size_t delayTimeListLength | 图片延迟时间数组的长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PackingOptionsForSequence_SetDisposalTypes()

```c
Image_ErrorCode OH_PackingOptionsForSequence_SetDisposalTypes(OH_PackingOptionsForSequence *options, uint32_t *disposalTypes, size_t disposalTypesLength)
```

**描述：**

设定编码时图片的过渡帧模式数组。 <br>使用约束：options不能为空指针。 <br>资源管理：接口会保存传入的disposalTypes指针，不拷贝数组内容。调用方需保证OH_PackingOptionsForSequence对象使用期间disposalTypes指向的数据有效。多次调用该接口时， 新的disposalTypes指针会替换此前保存的指针。

<!--Device-Image_ErrorCode OH_PackingOptionsForSequence_SetDisposalTypes(OH_PackingOptionsForSequence *options, uint32_t *disposalTypes, size_t disposalTypesLength)--><!--Device-Image_ErrorCode OH_PackingOptionsForSequence_SetDisposalTypes(OH_PackingOptionsForSequence *options, uint32_t *disposalTypes, size_t disposalTypesLength)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*options | 用于操作的OH_PackingOptionsForSequence指针。 |
| uint32_t \*disposalTypes | 图片过渡帧模式数组的指针，图片帧过渡模式的参数，如果长度小于frameCount，不足的部分将使用disposalTypes中的最后一个值进行填充，可取值如下： <br>0：不需要任何操作。 <br>1：保持图形不变。 <br>2：恢复背景色。 <br>3：恢复到之前的状态。 |
| size_t disposalTypesLength | 图片过渡帧模式数组的长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PackingOptionsForSequence_GetDisposalTypes()

```c
Image_ErrorCode OH_PackingOptionsForSequence_GetDisposalTypes(OH_PackingOptionsForSequence *options, uint32_t *disposalTypes, size_t disposalTypesLength)
```

**描述：**

获取编码时图片的过渡帧模式数组。 <br>使用约束：options和disposalTypes均不能为空指针，disposalTypesLength必须大于0。接口会将已设置的过渡帧模式数组拷贝到调用方传入的disposalTypes缓冲区。接口返回失败时， 输出缓冲区内容不应使用。

<!--Device-Image_ErrorCode OH_PackingOptionsForSequence_GetDisposalTypes(OH_PackingOptionsForSequence *options, uint32_t *disposalTypes, size_t disposalTypesLength)--><!--Device-Image_ErrorCode OH_PackingOptionsForSequence_GetDisposalTypes(OH_PackingOptionsForSequence *options, uint32_t *disposalTypes, size_t disposalTypesLength)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*options | 用于操作的OH_PackingOptionsForSequence指针。 |
| uint32_t \*disposalTypes | 图片过渡帧模式数组的指针。 |
| size_t disposalTypesLength | 图片过渡帧模式数组的长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PackingOptionsForSequence_SetLoopCount()

```c
Image_ErrorCode OH_PackingOptionsForSequence_SetLoopCount(OH_PackingOptionsForSequence *options, uint32_t loopCount)
```

**描述：**

设定编码时图片循环播放次数，取值范围为[0, 65535]，0表示无限循环；若无此字段，则表示不循环播放。 <br>使用约束：options不能为空指针。本接口仅保存传入的loopCount。当loopCount大于65535时，本接口仍会返回成功，但后续调用 [OH_ImagePackerNative_PackToDataFromPixelmapSequence](capi-image-packer-native-h.md#oh_imagepackernative_packtodatafrompixelmapsequence)或 [OH_ImagePackerNative_PackToFileFromPixelmapSequence](capi-image-packer-native-h.md#oh_imagepackernative_packtofilefrompixelmapsequence)编码时会返回参数错误。

<!--Device-Image_ErrorCode OH_PackingOptionsForSequence_SetLoopCount(OH_PackingOptionsForSequence *options, uint32_t loopCount)--><!--Device-Image_ErrorCode OH_PackingOptionsForSequence_SetLoopCount(OH_PackingOptionsForSequence *options, uint32_t loopCount)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*options | 用于操作的OH_PackingOptionsForSequence指针。 |
| uint32_t loopCount | 图片循环播放次数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PackingOptionsForSequence_GetLoopCount()

```c
Image_ErrorCode OH_PackingOptionsForSequence_GetLoopCount(OH_PackingOptionsForSequence *options, uint32_t *loopCount)
```

**描述：**

获取编码时图片循环播放次数。 <br>使用约束：options和loopCount均不能为空指针。接口返回失败时，输出参数内容不应使用。

<!--Device-Image_ErrorCode OH_PackingOptionsForSequence_GetLoopCount(OH_PackingOptionsForSequence *options, uint32_t *loopCount)--><!--Device-Image_ErrorCode OH_PackingOptionsForSequence_GetLoopCount(OH_PackingOptionsForSequence *options, uint32_t *loopCount)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*options | 用于操作的OH_PackingOptionsForSequence指针。 |
| uint32_t \*loopCount | 图片循环播放次数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PackingOptionsForSequence_Release()

```c
Image_ErrorCode OH_PackingOptionsForSequence_Release(OH_PackingOptionsForSequence *options)
```

**描述：**

释放OH_PackingOptionsForSequence指针。 <br>使用约束：options不能为空指针。 <br>资源管理：调用该接口后，options指向的OH_PackingOptionsForSequence对象会被释放，不应继续使用。释放OH_PackingOptionsForSequence对象不会释放通过 [OH_PackingOptionsForSequence_SetDelayTimeList](capi-image-packer-native-h.md#oh_packingoptionsforsequence_setdelaytimelist)或[OH_PackingOptionsForSequence_SetDisposalTypes](capi-image-packer-native-h.md#oh_packingoptionsforsequence_setdisposaltypes)传入的数组。

<!--Device-Image_ErrorCode OH_PackingOptionsForSequence_Release(OH_PackingOptionsForSequence *options)--><!--Device-Image_ErrorCode OH_PackingOptionsForSequence_Release(OH_PackingOptionsForSequence *options)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*options | 用于操作的OH_PackingOptionsForSequence指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_ImagePackerNative_Create()

```c
Image_ErrorCode OH_ImagePackerNative_Create(OH_ImagePackerNative **imagePacker)
```

**描述：**

创建OH_ImagePackerNative指针。 <br>使用场景：适用于将ImageSource、PixelMap、Picture或PixelMap序列编码为JPEG、PNG、WebP等格式的数据或文件。创建ImagePacker后， 需要结合OH_PackingOptions或OH_PackingOptionsForSequence设置编码格式、质量、是否保留图片属性等参数。 <br>使用约束：imagePacker不能为空指针。接口返回失败时，输出参数内容不应使用。 <br>资源管理：成功创建的OH_ImagePackerNative对象由调用方持有，使用完成后必须调用[OH_ImagePackerNative_Release](capi-image-packer-native-h.md#oh_imagepackernative_release)释放。Packer不会接管输入ImageSource、 PixelMap、Picture或编码参数对象的生命周期。

<!--Device-Image_ErrorCode OH_ImagePackerNative_Create(OH_ImagePackerNative **imagePacker)--><!--Device-Image_ErrorCode OH_ImagePackerNative_Create(OH_ImagePackerNative **imagePacker)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 12

**资源释放：** [OH_ImagePackerNative_Release](#oh_imagepackernative_release)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) \*\*imagePacker | 被操作的OH_ImagePackerNative指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_ImagePackerNative_PackToDataFromImageSource()

```c
Image_ErrorCode OH_ImagePackerNative_PackToDataFromImageSource(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_ImageSourceNative *imageSource, uint8_t *outData, size_t *size)
```

**描述：**

将ImageSource编码为指定格式的数据。 <br>使用场景：适用于将已有ImageSource转码为另一种图片格式，或在修改图片属性后重新输出为内存数据。 <br>使用约束：imagePacker、options、imageSource、outData和size均不能为空指针。调用前，*size应设置为outData的容量。接口返回失败时，不应使用outData中的内容或size输出值。 <br>资源管理：outData由调用方申请和释放。调用前，*size应设置为outData可写缓冲区大小。调用成功后，*size会更新为实际写入的编码数据长度。imagePacker、 options和imageSource的生命周期仍由调用方管理，本接口不会释放这些对象。

<!--Device-Image_ErrorCode OH_ImagePackerNative_PackToDataFromImageSource(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_ImageSourceNative *imageSource, uint8_t *outData, size_t *size)--><!--Device-Image_ErrorCode OH_ImagePackerNative_PackToDataFromImageSource(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_ImageSourceNative *imageSource, uint8_t *outData, size_t *size)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) \*imagePacker | 被操作的OH_ImagePackerNative指针。 |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | 编码选项参数。 |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*imageSource | 用于编码的image source指针。 |
| uint8_t \*outData | 用于存储打包图像输出数据的缓冲区。 |
| size_t \*size | 用于存储打包图像输出数据的缓冲区大小。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：imagePacker为空，或者options为空，或者imageSource为空，或者outData为空。<br>IMAGE_ENCODE_FAILED：编码失败。 |

### OH_ImagePackerNative_PackToDataFromPixelmap()

```c
Image_ErrorCode OH_ImagePackerNative_PackToDataFromPixelmap(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PixelmapNative *pixelmap, uint8_t *outData, size_t *size)
```

**描述：**

将Pixelmap编码为指定格式的数据。 <br>使用场景：适用于将解码、编辑、绘制或算法处理后的PixelMap编码为JPEG、PNG、WebP等格式的内存数据，以便上传、缓存或继续写入文件。 <br>使用约束：imagePacker、options、pixelmap、outData和size均不能为空指针。调用前，*size应设置为outData的容量；接口返回失败时，不应使用outData中的内容或size输出值。 <br>资源管理：outData由调用方申请和释放。调用前，*size应设置为outData可写缓冲区大小。调用成功后，*size会更新为实际写入的编码数据长度。imagePacker、 options和pixelmap的生命周期仍由调用方管理，本接口不会释放这些对象。

<!--Device-Image_ErrorCode OH_ImagePackerNative_PackToDataFromPixelmap(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PixelmapNative *pixelmap, uint8_t *outData, size_t *size)--><!--Device-Image_ErrorCode OH_ImagePackerNative_PackToDataFromPixelmap(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PixelmapNative *pixelmap, uint8_t *outData, size_t *size)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) \*imagePacker | 被操作的OH_ImagePackerNative指针。 |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | 编码选项参数。 |
| [OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md) \*pixelmap | 用于编码的Pixelmap指针。 |
| uint8_t \*outData | 用于存储打包图像输出数据的缓冲区。 |
| size_t \*size | 用于存储打包图像输出数据的缓冲区大小。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：imagePacker为空，或者options为空，或者pixelmap为空，或者outData为空。<br>IMAGE_ENCODE_FAILED：编码失败。 |

### OH_ImagePackerNative_PackToDataFromPicture()

```c
Image_ErrorCode OH_ImagePackerNative_PackToDataFromPicture(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PictureNative *picture, uint8_t *outData, size_t *size)
```

**描述：**

将Picture编码为指定格式的数据。 <br>使用约束：imagePacker、options、picture、outData和size均不能为空指针。调用前，*size应设置为outData的容量。接口返回失败时，不应使用outData中的内容或size输出值。 <br>资源管理：outData由调用方申请和释放。调用前，*size应设置为outData可写缓冲区大小。调用成功后，*size会更新为实际写入的编码数据长度。imagePacker、 options和picture的生命周期仍由调用方管理，本接口不会释放这些对象。

<!--Device-Image_ErrorCode OH_ImagePackerNative_PackToDataFromPicture(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PictureNative *picture, uint8_t *outData, size_t *size)--><!--Device-Image_ErrorCode OH_ImagePackerNative_PackToDataFromPicture(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PictureNative *picture, uint8_t *outData, size_t *size)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) \*imagePacker | 被操作的OH_ImagePackerNative指针。 |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | 编码选项参数。 |
| OH_PictureNative \*picture | 用于编码的Picture指针。 |
| uint8_t \*outData | 用于存储打包图像输出数据的缓冲区。 |
| size_t \*size | 用于存储打包图像输出数据的缓冲区大小。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：imagePacker为空，或者options为空，或者picture为空，或者size无效。<br>IMAGE_ENCODE_FAILED：编码失败。 |

### OH_ImagePackerNative_PackToDataFromPixelmapSequence()

```c
Image_ErrorCode OH_ImagePackerNative_PackToDataFromPixelmapSequence(OH_ImagePackerNative *imagePacker, OH_PackingOptionsForSequence *options, OH_PixelmapNative **pixelmapSequence, size_t sequenceLength, uint8_t *outData, size_t *outDataSize)
```

**描述：**

将Pixelmap序列编码为数据。 <br>使用场景：适用于将多帧PixelMap编码为动图或其他支持序列帧的图片格式。编码前应通过OH_PackingOptionsForSequence设置帧数、延迟时间、循环次数等参数。 <br>使用约束：接口返回失败时，不应使用outData中的内容或outDataSize输出值。 <br>资源管理：outData由调用方申请和释放。imagePacker、options和pixelmapSequence中PixelMap对象的生命周期仍由调用方管理，本接口不会释放这些对象。

<!--Device-Image_ErrorCode OH_ImagePackerNative_PackToDataFromPixelmapSequence(OH_ImagePackerNative *imagePacker, OH_PackingOptionsForSequence *options, OH_PixelmapNative **pixelmapSequence, size_t sequenceLength, uint8_t *outData, size_t *outDataSize)--><!--Device-Image_ErrorCode OH_ImagePackerNative_PackToDataFromPixelmapSequence(OH_ImagePackerNative *imagePacker, OH_PackingOptionsForSequence *options, OH_PixelmapNative **pixelmapSequence, size_t sequenceLength, uint8_t *outData, size_t *outDataSize)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) \*imagePacker | 被操作的OH_ImagePackerNative指针，不允许为NULL。 |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*options | 编码选项参数，不允许为NULL。frameCount必须大于0，需设置有效的delayTimeList，loopCount取值范围为[0, 65535]。 delayTimeList中的每个延迟时间必须大于0且不超过65535，单位为10毫秒（ms）。disposalTypes中的每个取值必须小于等于3。 |
| [OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md) \*\*pixelmapSequence | 用于编码的Pixelmap序列指针，不允许为NULL。数组中用于编码的Pixelmap指针不允许为NULL。 |
| size_t sequenceLength | 用于编码的Pixelmap序列长度，必须大于0。 |
| uint8_t \*outData | 用于存储编码后图像输出数据的缓冲区，不允许为NULL。 |
| size_t \*outDataSize | 用于存储编码后图像输出数据缓冲区大小的指针，不允许为NULL。调用前，*outDataSize应设置为outData可写缓冲区大小；调用成功后，*<br>outDataSize会更新为实际写入的编码数据长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：其中一个指针类型的参数是空，或者size/length无效。<br>IMAGE_ENCODE_FAILED：编码失败。 |

### OH_ImagePackerNative_PackToFileFromImageSource()

```c
Image_ErrorCode OH_ImagePackerNative_PackToFileFromImageSource(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_ImageSourceNative *imageSource, int32_t fd)
```

**描述：**

将一个ImageSource编码到文件中。 <br>使用场景：适用于将ImageSource转码后直接写入文件描述符，避免调用方自行管理编码后的内存缓冲区。 <br>使用约束：imagePacker、options和imageSource均不能为空指针，fd必须为可写文件描述符。 <br>资源管理：fd必须是可写文件描述符，文件描述符的打开和关闭由调用方负责。接口不会释放imagePacker、options或imageSource。

<!--Device-Image_ErrorCode OH_ImagePackerNative_PackToFileFromImageSource(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_ImageSourceNative *imageSource, int32_t fd)--><!--Device-Image_ErrorCode OH_ImagePackerNative_PackToFileFromImageSource(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_ImageSourceNative *imageSource, int32_t fd)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) \*imagePacker | 被操作的OH_ImagePackerNative指针。 |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | 编码选项参数。 |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*imageSource | 用于编码的image source指针。 |
| int32_t fd | 可写的文件描述符。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。<br>IMAGE_BAD_PARAMETER：imagePacker为空，或者options为空，或者imageSource为空，或者fd无效。<br>IMAGE_ENCODE_FAILED：编码失败。 |

### OH_ImagePackerNative_PackToFileFromPixelmap()

```c
Image_ErrorCode OH_ImagePackerNative_PackToFileFromPixelmap(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PixelmapNative *pixelmap, int32_t fd)
```

**描述：**

将一个Pixelmap编码到文件中。 <br>使用场景：适用于将处理后的PixelMap直接保存为文件。与PackToDataFromPixelmap相比，该接口不需要调用方预先分配输出数据缓冲区。 <br>使用约束：imagePacker、options和pixelmap均不能为空指针，fd必须为可写文件描述符。 <br>资源管理：fd必须是可写文件描述符，文件描述符的打开和关闭由调用方负责。接口不会释放imagePacker、options或pixelmap。

<!--Device-Image_ErrorCode OH_ImagePackerNative_PackToFileFromPixelmap(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PixelmapNative *pixelmap, int32_t fd)--><!--Device-Image_ErrorCode OH_ImagePackerNative_PackToFileFromPixelmap(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PixelmapNative *pixelmap, int32_t fd)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) \*imagePacker | 被操作的OH_ImagePackerNative指针。 |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | 编码选项参数。 |
| [OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md) \*pixelmap | 用于编码的pixelmap指针。 |
| int32_t fd | 可写的文件描述符。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。<br>IMAGE_BAD_PARAMETER：imagePacker为空，或者options为空，或者pixelmap为空，或者fd无效。<br>IMAGE_ENCODE_FAILED：编码失败。 |

### OH_ImagePackerNative_PackToFileFromPicture()

```c
Image_ErrorCode OH_ImagePackerNative_PackToFileFromPicture(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PictureNative *picture, int32_t fd)
```

**描述：**

将一个Picture编码到文件中。 <br>使用约束：imagePacker、options和picture均不能为空指针，fd必须为可写文件描述符。 <br>资源管理：fd的打开和关闭由调用方负责。接口不会释放imagePacker、options或picture。

<!--Device-Image_ErrorCode OH_ImagePackerNative_PackToFileFromPicture(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PictureNative *picture, int32_t fd)--><!--Device-Image_ErrorCode OH_ImagePackerNative_PackToFileFromPicture(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PictureNative *picture, int32_t fd)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) \*imagePacker | 被操作的OH_ImagePackerNative指针。 |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | 编码选项参数。 |
| OH_PictureNative \*picture | 用于编码的picture指针。 |
| int32_t fd | 可写的文件描述符。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。<br>IMAGE_BAD_PARAMETER：imagePacker为空，或者picture为空，或者fd无效。<br>IMAGE_ENCODE_FAILED：编码失败。 |

### OH_ImagePackerNative_PackToFileFromPixelmapSequence()

```c
Image_ErrorCode OH_ImagePackerNative_PackToFileFromPixelmapSequence(OH_ImagePackerNative *imagePacker, OH_PackingOptionsForSequence *options, OH_PixelmapNative **pixelmapSequence, size_t sequenceLength, int32_t fd)
```

**描述：**

将一个Pixelmap序列编码到文件中。 <br>使用约束：接口返回失败时，目标文件中的内容不应继续使用。 <br>资源管理：fd的打开和关闭由调用方负责。接口不会释放imagePacker、options或pixelmapSequence中的PixelMap对象。

<!--Device-Image_ErrorCode OH_ImagePackerNative_PackToFileFromPixelmapSequence(OH_ImagePackerNative *imagePacker, OH_PackingOptionsForSequence *options, OH_PixelmapNative **pixelmapSequence, size_t sequenceLength, int32_t fd)--><!--Device-Image_ErrorCode OH_ImagePackerNative_PackToFileFromPixelmapSequence(OH_ImagePackerNative *imagePacker, OH_PackingOptionsForSequence *options, OH_PixelmapNative **pixelmapSequence, size_t sequenceLength, int32_t fd)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) \*imagePacker | 被操作的OH_ImagePackerNative指针，不允许为NULL。 |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*options | 编码选项参数，不允许为NULL。frameCount必须大于0，需设置有效的delayTimeList，loopCount取值范围为[0, 65535]。 delayTimeList中的每个延迟时间必须大于0且不超过65535。disposalTypes中的每个取值必须小于等于3。 |
| [OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md) \*\*pixelmapSequence | 用于编码的Pixelmap序列指针，不允许为NULL。数组中用于编码的Pixelmap指针不允许为NULL。 |
| size_t sequenceLength | 用于编码的Pixelmap序列长度，必须大于0。 |
| int32_t fd | 文件描述符，必须为可写文件描述符。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：其中一个指针类型的参数是空，或者length无效。<br>IMAGE_ENCODE_FAILED：编码失败。 |

### OH_ImagePackerNative_Release()

```c
Image_ErrorCode OH_ImagePackerNative_Release(OH_ImagePackerNative *imagePacker)
```

**描述：**

释放OH_ImagePackerNative指针。 <br>使用约束：imagePacker不能为空指针。 <br>资源管理：由[OH_ImagePackerNative_Create](capi-image-packer-native-h.md#oh_imagepackernative_create)成功创建的对象，在使用完毕后必须调用本接口释放。释放Packer不会释放OH_PackingOptions、 OH_PackingOptionsForSequence、OH_ImageSourceNative、OH_PixelmapNative或OH_PictureNative对象。调用该接口后， imagePacker指向的OH_ImagePackerNative对象会被释放，不应继续使用。

<!--Device-Image_ErrorCode OH_ImagePackerNative_Release(OH_ImagePackerNative *imagePacker)--><!--Device-Image_ErrorCode OH_ImagePackerNative_Release(OH_ImagePackerNative *imagePacker)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) \*imagePacker | 被操作的OH_ImagePackerNative指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>IMAGE_BAD_PARAMETER：参数错误。 |

### OH_ImagePackerNative_GetSupportedFormats()

```c
Image_ErrorCode OH_ImagePackerNative_GetSupportedFormats(Image_MimeType** supportedFormats, size_t* length)
```

**描述：**

获取支持编码的图片格式。 <br>使用场景：适用于在编码前动态查询当前系统支持的目标格式，并据此设置[OH_PackingOptions_SetMimeType](capi-image-packer-native-h.md#oh_packingoptions_setmimetype)的MIME类型。 <br>使用约束：supportedFormats和length均不能为空指针。接口返回失败时，输出参数内容不应使用。 <br>资源管理：接口成功返回的supportedFormats数组由系统内部管理，调用方不需要也不应释放或修改。如需长期保存，应自行拷贝数组内容。

<!--Device-Image_ErrorCode OH_ImagePackerNative_GetSupportedFormats(Image_MimeType** supportedFormats, size_t* length)--><!--Device-Image_ErrorCode OH_ImagePackerNative_GetSupportedFormats(Image_MimeType** supportedFormats, size_t* length)-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImagePacker

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Image_MimeType](capi-image-nativemodule-image-string.md)\*\* supportedFormats | 支持编码的图片格式。 |
| size_t\* length | 数组长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：操作成功。<br>IMAGE_PACKER_INVALID_PARAMETER：参数异常，supportedFormats或length为空。 |


