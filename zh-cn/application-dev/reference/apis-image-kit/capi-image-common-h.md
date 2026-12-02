# image_common.h
<!--Kit: Image Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @aulight02-->
<!--Designer: @XiaoYao555-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->

## 概述

声明图像接口使用的公共枚举和结构体。

**引用文件：** <multimedia/image_framework/image/image_common.h>

**库：** libimage_common.so

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 12

**相关模块：** [Image_NativeModule](capi-image-nativemodule.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [Image_Size](capi-image-nativemodule-image-size.md) | Image_Size | 图像大小结构体。 |
| [Image_Region](capi-image-nativemodule-image-region.md) | Image_Region | 待解码的图像源区域结构体。 |
| [Image_PositionArea](capi-image-nativemodule-image-positionarea.md) | Image_PositionArea | 要读取或写入的图像像素区域。 |
| [Image_Scale](capi-image-nativemodule-image-scale.md) | Image_Scale | 图像缩放倍数。 |
| [Image_String](capi-image-nativemodule-image-string.md) | Image_String/Image_MimeType | 字符串结构。 |
| [OH_PictureMetadata](capi-image-nativemodule-oh-picturemetadata.md) | OH_PictureMetadata | 声明用于Picture的元数据。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [Image_ErrorCode](#image_errorcode) | Image_ErrorCode | 错误码。 |
| [Image_MetadataType](#image_metadatatype) | Image_MetadataType | 定义元数据类型。 |
| [IMAGE_ALLOCATOR_MODE](#image_allocator_mode) | IMAGE_ALLOCATOR_MODE | pixelmap内存分配类型。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [Image_ErrorCode OH_PictureMetadata_Create(Image_MetadataType metadataType, OH_PictureMetadata **metadata)](#oh_picturemetadata_create) | 创建OH_PictureMetadata指针。 |
| [Image_ErrorCode OH_PictureMetadata_GetProperty(OH_PictureMetadata *metadata, Image_String *key, Image_String *value)](#oh_picturemetadata_getproperty) | 根据key获取Metadata的单条属性。该接口获取到的value.data缺少字符串结束符'\0'，请谨慎使用。 |
| [Image_ErrorCode OH_PictureMetadata_SetProperty(OH_PictureMetadata *metadata, Image_String *key, Image_String *value)](#oh_picturemetadata_setproperty) | 根据key修改Metadata的单条属性。 |
| [Image_ErrorCode OH_PictureMetadata_SetBlobData(OH_PictureMetadata *metadata, uint8_t *blob, uint32_t blobSize)](#oh_picturemetadata_setblobdata) | 使用二进制数据替换当前元数据。 |
| [Image_ErrorCode OH_PictureMetadata_GetBlobDataSize(OH_PictureMetadata *metadata, uint32_t *blobSize)](#oh_picturemetadata_getblobdatasize) | 获取元数据中blob数据的大小。 |
| [Image_ErrorCode OH_PictureMetadata_GetBlobData(OH_PictureMetadata *metadata, uint8_t *blob, uint32_t blobSize)](#oh_picturemetadata_getblobdata) | 以二进制数据的形式获取元数据。 |
| [Image_ErrorCode OH_PictureMetadata_GetPropertyWithNull(OH_PictureMetadata *metadata, Image_String *key, Image_String *value)](#oh_picturemetadata_getpropertywithnull) | 获取图片元数据的属性值。输出的value.data以字符串结束符'\0'结尾。 |
| [Image_ErrorCode OH_PictureMetadata_Release(OH_PictureMetadata *metadata)](#oh_picturemetadata_release) | 释放OH_PictureMetadata指针。 |
| <!--DelRow--> [Image_ErrorCode OH_PictureMetadata_GetMetadataByType(OH_PictureMetadata **metadatas, uint32_t metadataCount, int32_t type, OH_PictureMetadata *metadata)](#oh_picturemetadata_getmetadatabytype) | 从OH_PictureMetadata数组中获取与指定类型匹配的PictureMetadata对象。 |
| <!--DelRow--> [Image_ErrorCode OH_PictureMetadatas_Release(OH_PictureMetadata **metadatas, uint32_t metadatasCount)](#oh_picturemetadatas_release) | 释放OH_PictureMetadata对象数组。 |
| [Image_ErrorCode OH_PictureMetadata_Clone(OH_PictureMetadata *oldMetadata, OH_PictureMetadata **newMetadata)](#oh_picturemetadata_clone) | 拷贝元数据。 |

### 变量

| 名称 | 描述 |
| -- | -- |
| static const char * MIME_TYPE_BMP = "image/bmp" | bmp图片格式。<br>**起始版本：** 12 |
| static const char * MIME_TYPE_JPEG = "image/jpeg" | jpeg图片格式。<br>**起始版本：** 12 |
| static const char * MIME_TYPE_HEIC = "image/heic" | heic图片格式。<br>**起始版本：** 12 |
| static const char * MIME_TYPE_PNG = "image/png" | png图片格式。<br>**起始版本：** 12 |
| static const char * MIME_TYPE_WEBP = "image/webp" | webp图片格式。<br>**起始版本：** 12 |
| static const char * MIME_TYPE_GIF = "image/gif" | gif图片格式。<br>**起始版本：** 12 |
| static const char * MIME_TYPE_ICON = "image/x-icon" | ico图片格式。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_BITS_PER_SAMPLE = "BitsPerSample" | 每个像素比特数。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_ORIENTATION = "Orientation" | 图片方向。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_IMAGE_LENGTH = "ImageLength" | 图片长度。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_IMAGE_WIDTH = "ImageWidth" | 图片宽度。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_LATITUDE = "GPSLatitude" | 图片纬度。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_LONGITUDE = "GPSLongitude" | 图片经度。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_LATITUDE_REF = "GPSLatitudeRef" | 纬度引用，例如N或S。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_LONGITUDE_REF = "GPSLongitudeRef" | 经度引用，例如W或E。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_DATE_TIME_ORIGINAL = "DateTimeOriginal" | 拍摄时间，例如2022:09:06 15:48:00。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_EXPOSURE_TIME = "ExposureTime" | 曝光时间，例如1/33 sec。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_SCENE_TYPE = "SceneType" | 拍摄场景模式，例如人像、风光、运动、夜景等。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_ISO_SPEED_RATINGS = "ISOSpeedRatings" | ISO感光度，例如400。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_F_NUMBER = "FNumber" | 光圈值，例如f/1.8。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_COMPRESSED_BITS_PER_PIXEL = "CompressedBitsPerPixel" | 用于压缩图像的压缩模式，单位为每像素位数。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_COMPRESSION = "Compression" | 图像压缩方案。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_PHOTOMETRIC_INTERPRETATION = "PhotometricInterpretation" | 像素构成，例如RGB或YCbCr。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_STRIP_OFFSETS = "StripOffsets" | 每个strip的字节偏移量。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_SAMPLES_PER_PIXEL = "SamplesPerPixel" | 每个像素的分量数。由于该标准适用于RGB和YCbCr图像，因此该标签的值设置为3。在JPEG压缩数据中，使用JPEG标记代替该标签。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_ROWS_PER_STRIP = "RowsPerStrip" | 每个strip的图像数据行数。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_STRIP_BYTE_COUNTS = "StripByteCounts" | 每个图像数据带的总字节数。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_X_RESOLUTION = "XResolution" | 图像宽度方向的分辨率。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_Y_RESOLUTION = "YResolution" | 图像高度方向的分辨率。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_PLANAR_CONFIGURATION = "PlanarConfiguration" | 表示像素组件的记录格式，chunky格式或是planar格式。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_RESOLUTION_UNIT = "ResolutionUnit" | 用于测量XResolution和YResolution的单位。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_TRANSFER_FUNCTION = "TransferFunction" | 图像的传递函数，通常用于颜色校正。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_SOFTWARE = "Software" | 用于生成图像的软件的名称和版本。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_ARTIST = "Artist" | 创建图像的用户名称。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_WHITE_POINT = "WhitePoint" | 图像的白点色度。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_PRIMARY_CHROMATICITIES = "PrimaryChromaticities" | 图像的主要颜色的色度。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_YCBCR_COEFFICIENTS = "YCbCrCoefficients" | 从RGB到YCbCr图像数据的转换矩阵系数。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_YCBCR_SUB_SAMPLING = "YCbCrSubSampling" | 色度分量与亮度分量的采样比率。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_YCBCR_POSITIONING = "YCbCrPositioning" | 色度分量相对于亮度分量的位置。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_REFERENCE_BLACK_WHITE = "ReferenceBlackWhite" | 参考黑点值和参考白点值。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_COPYRIGHT = "Copyright" | 图像的版权信息。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_JPEG_INTERCHANGE_FORMAT = "JPEGInterchangeFormat" | JPEG压缩缩略图数据开始字节（SOI）的偏移。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_JPEG_INTERCHANGE_FORMAT_LENGTH = "JPEGInterchangeFormatLength" | JPEG压缩缩略图数据的字节数。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_EXPOSURE_PROGRAM = "ExposureProgram" | 拍照时相机用来设置曝光的程序的类别。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_SPECTRAL_SENSITIVITY = "SpectralSensitivity" | 表示所用相机的每个通道的光谱灵敏度。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_OECF = "OECF" | 表示ISO 14524中规定的光电转换函数（OECF）。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_EXIF_VERSION = "ExifVersion" | 支持的Exif标准版本。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_DATE_TIME_DIGITIZED = "DateTimeDigitized" | 图像作为数字数据存储的日期和时间，格式为YYYY:MM:DD HH:MM:SS。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_COMPONENTS_CONFIGURATION = "ComponentsConfiguration" | 压缩数据的特定信息。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_SHUTTER_SPEED_VALUE = "ShutterSpeedValue" | 快门速度，以APEX（摄影曝光的加法系统）值表示。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_BRIGHTNESS_VALUE = "BrightnessValue" | 图像的亮度值，以APEX单位表示。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_MAX_APERTURE_VALUE = "MaxApertureValue" | 最小F数镜头。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_SUBJECT_DISTANCE = "SubjectDistance" | 测量单位为米的主体距离。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_SUBJECT_AREA = "SubjectArea" | 该标签指示整个场景中主要主体的位置和区域。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_MAKER_NOTE = "MakerNote" | Exif/DCF制造商使用的标签，用于记录任何所需信息。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_SUBSEC_TIME = "SubsecTime" | 用于为DateTime标签记录秒的分数的标签。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_SUBSEC_TIME_ORIGINAL = "SubsecTimeOriginal" | 用于为DateTimeOriginal标签记录秒的分数的标签。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_SUBSEC_TIME_DIGITIZED = "SubsecTimeDigitized" | 用于为DateTimeDigitized标签记录秒的分数的标签。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_FLASHPIX_VERSION = "FlashpixVersion" | 该标签表示FPXR文件支持的Flashpix格式版本，增强了设备兼容性。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_COLOR_SPACE = "ColorSpace" | 色彩空间信息标签，通常记录为色彩空间指定符。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_RELATED_SOUND_FILE = "RelatedSoundFile" | 与图像数据相关的音频文件的名称。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_FLASH_ENERGY = "FlashEnergy" | 图像捕获时的闪光能量，以BCPS表示。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_SPATIAL_FREQUENCY_RESPONSE = "SpatialFrequencyResponse" | 相机或输入设备的空间频率表。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_FOCAL_PLANE_X_RESOLUTION = "FocalPlaneXResolution" | 图像宽度中每FocalPlaneResolutionUnit的像素。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_FOCAL_PLANE_Y_RESOLUTION = "FocalPlaneYResolution" | 图像高度中每FocalPlaneResolutionUnit的像素。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_FOCAL_PLANE_RESOLUTION_UNIT = "FocalPlaneResolutionUnit" | 测量FocalPlaneXResolution和FocalPlaneYResolution的单位。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_SUBJECT_LOCATION = "SubjectLocation" | 主要对象相对于左边缘的位置。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_EXPOSURE_INDEX = "ExposureIndex" | 捕获时选定的曝光指数。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_SENSING_METHOD = "SensingMethod" | 相机上的图像传感器类型。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_FILE_SOURCE = "FileSource" | 表明图像来源。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_CFA_PATTERN = "CFAPattern" | 图像传感器的色彩滤光片几何图案。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_CUSTOM_RENDERED = "CustomRendered" | 指示图像数据上的特殊处理。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_EXPOSURE_MODE = "ExposureMode" | 拍摄时设置的曝光模式。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_DIGITAL_ZOOM_RATIO = "DigitalZoomRatio" | 捕获时的数字变焦比率。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_SCENE_CAPTURE_TYPE = "SceneCaptureType" | 捕获的场景类型。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GAIN_CONTROL = "GainControl" | 整体图像增益调整的程度。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_CONTRAST = "Contrast" | 相机应用的对比度处理方向。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_SATURATION = "Saturation" | 相机应用的饱和度处理方向。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_SHARPNESS = "Sharpness" | 相机应用的锐度处理方向。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_DEVICE_SETTING_DESCRIPTION = "DeviceSettingDescription" | 特定相机模型的拍照条件信息。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_SUBJECT_DISTANCE_RANGE = "SubjectDistanceRange" | 表示主体到相机的距离范围。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_IMAGE_UNIQUE_ID = "ImageUniqueID" | 为每张图片唯一分配的标识符。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_VERSION_ID = "GPSVersionID" | GPSInfoIFD的版本。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_ALTITUDE_REF = "GPSAltitudeRef" | 用于GPS高度的参照高度。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_ALTITUDE = "GPSAltitude" | 基于GPSAltitudeRef的高度。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_SATELLITES = "GPSSatellites" | 用于测量的GPS卫星。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_STATUS = "GPSStatus" | 录制图像时GPS接收器的状态。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_MEASURE_MODE = "GPSMeasureMode" | GPS测量模式。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_DOP = "GPSDOP" | GPS DOP（数据精度等级）。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_SPEED_REF = "GPSSpeedRef" | 用来表示GPS接收器移动速度的单位。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_SPEED = "GPSSpeed" | GPS接收器的移动速度。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_TRACK_REF = "GPSTrackRef" | GPS接收机移动方向的参照。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_TRACK = "GPSTrack" | GPS接收机的移动方向。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_IMG_DIRECTION_REF = "GPSImgDirectionRef" | 图像方向的参照。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_IMG_DIRECTION = "GPSImgDirection" | 拍摄时图像的方向。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_MAP_DATUM = "GPSMapDatum" | GPS接收器使用的大地测量数据。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_DEST_LATITUDE_REF = "GPSDestLatitudeRef" | 目的地点的纬度参照。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_DEST_LATITUDE = "GPSDestLatitude" | 目的地点的纬度。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_DEST_LONGITUDE_REF = "GPSDestLongitudeRef" | 目的地点的经度参照。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_PROCESSING_METHOD = "GPSProcessingMethod" | 记录定位方法名的字符串。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_AREA_INFORMATION = "GPSAreaInformation" | 记录GPS区域名的字符串。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_DIFFERENTIAL = "GPSDifferential" | 此字段表示GPS数据是否应用了差分校正，对于精确的位置准确性至关重要。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_BODY_SERIAL_NUMBER = "BodySerialNumber" | 相机机身的序列号。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_CAMERA_OWNER_NAME = "CameraOwnerName" | 相机所有者的姓名。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_COMPOSITE_IMAGE = "CompositeImage" | 表示图像是否为合成图像。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_DNG_VERSION = "DNGVersion" | DNG版本标签编码了符合DNG规范的四级版本号。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_DEST_LONGITUDE = "GPSDestLongitude" | 目的地点的经度。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_DEST_BEARING_REF = "GPSDestBearingRef" | 指向目的地点的方位参照。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_DEST_BEARING = "GPSDestBearing" | 目的地方位。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_DEST_DISTANCE_REF = "GPSDestDistanceRef" | 目标点距离的测量单位。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_DEST_DISTANCE = "GPSDestDistance" | 到目的地点的距离。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_DEFAULT_CROP_SIZE = "DefaultCropSize" | DefaultCropSize指定了原始坐标中的最终图像大小，考虑了额外的边缘像素。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GAMMA = "Gamma" | 表示系数伽马的值。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_ISO_SPEED_LATITUDEYYY = "ISOSpeedLatitudeyyy" | 该标签指示摄像机或输入设备的ISO速度纬度yyy值，该值在ISO 12232中定义。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_ISO_SPEED_LATITUDEZZZ = "ISOSpeedLatitudezzz" | 该标签指示摄像机或输入设备的ISO速度纬度zzz值，该值在ISO 12232中定义。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_LENS_MAKE = "LensMake" | 镜头的制造商。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_LENS_MODEL = "LensModel" | 镜头的型号名称。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_LENS_SERIAL_NUMBER = "LensSerialNumber" | 镜头的序列号。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_LENS_SPECIFICATION = "LensSpecification" | 使用的镜头规格。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_NEW_SUBFILE_TYPE = "NewSubfileType" | 在Exif中，"NewSubfileType"字段用于标识子文件的数据类型，如全分辨率图像、缩略图或多帧图像的一部分。其值是位掩码，0代表全分辨率图像，1代表缩略图，2代表多帧图像的一部分。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_OFFSET_TIME = "OffsetTime" | 在Exif中，OffsetTime字段表示与UTC（协调世界时）的时间偏移，格式为±HH:MM，用于确定照片拍摄的本地时间。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_OFFSET_TIME_DIGITIZED = "OffsetTimeDigitized" | 此标签记录图像数字化时的UTC偏移量，有助于准确调整时间戳。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_OFFSET_TIME_ORIGINAL = "OffsetTimeOriginal" | 此标签记录原始图像创建时的UTC偏移量，对于时间敏感的应用至关重要。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_SOURCE_EXPOSURE_TIMES_OF_COMPOSITE_IMAGE = "SourceExposureTimesOfCompositeImage" | 合成图像的源图像曝光时间。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_SOURCE_IMAGE_NUMBER_OF_COMPOSITE_IMAGE = "SourceImageNumberOfCompositeImage" | 用于合成图像的源图像数量。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_SUBFILE_TYPE = "SubfileType" | 此标签指示此子文件中的数据类型。标签已弃用，请使用NewSubfileType替代。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GPS_H_POSITIONING_ERROR = "GPSHPositioningError" | 此标签指示水平定位误差，单位为米。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_PHOTOGRAPHIC_SENSITIVITY = "PhotographicSensitivity" | 此标签指示拍摄图像时相机或输入设备的灵敏度。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_BURST_NUMBER = "HwMnoteBurstNumber" | 连拍次数。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_FACE_CONF = "HwMnoteFaceConf" | 人脸置信度。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_FACE_LEYE_CENTER = "HwMnoteFaceLeyeCenter" | 左眼中心。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_FACE_MOUTH_CENTER = "HwMnoteFaceMouthCenter" | 嘴中心。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_FACE_POINTER = "HwMnoteFacePointer" | 脸部指针。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_FACE_RECT = "HwMnoteFaceRect" | 脸部矩形。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_FACE_REYE_CENTER = "HwMnoteFaceReyeCenter" | 右眼中心。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_FACE_SMILE_SCORE = "HwMnoteFaceSmileScore" | FaceCount张人脸的笑脸分数。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_FACE_VERSION = "HwMnoteFaceVersion" | 人脸算法版本信息。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_FRONT_CAMERA = "HwMnoteFrontCamera" | 是否是前置相机自拍。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_SCENE_POINTER = "HwMnoteScenePointer" | 场景指针。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_SCENE_VERSION = "HwMnoteSceneVersion" | 场景算法版本信息。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_IS_XMAGE_SUPPORTED = "HwMnoteIsXmageSupported" | 是否支持XMAGE。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_XMAGE_MODE = "HwMnoteXmageMode" | XMAGE水印模式。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_XMAGE_LEFT = "HwMnoteXmageLeft" | 水印区域X1坐标。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_XMAGE_TOP = "HwMnoteXmageTop" | 水印区域Y1坐标。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_XMAGE_RIGHT = "HwMnoteXmageRight" | 水印区域X2坐标<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_XMAGE_BOTTOM = "HwMnoteXmageBottom" | 水印区域Y2坐标。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_CLOUD_ENHANCEMENT_MODE = "HwMnoteCloudEnhancementMode" | 云增强模式。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_WIND_SNAPSHOT_MODE = "HwMnoteWindSnapshotMode" | 运动快拍模式。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_GIF_LOOP_COUNT = "GIFLoopCount" | GIF图片循环次数。<br>**起始版本：** 12 |
| static const char * OHOS_IMAGE_PROPERTY_X_IN_ORIGINAL = "XInOriginal" | 水印裁剪图左上角在原始图中的X坐标。<br>**起始版本：** 13 |
| static const char * OHOS_IMAGE_PROPERTY_Y_IN_ORIGINAL = "YInOriginal" | 水印裁剪图左上角在原始图中的Y坐标。<br>**起始版本：** 13 |
| static const char * OHOS_IMAGE_PROPERTY_FRAGMENT_WIDTH = "FragmentImageWidth" | 水印裁剪图的宽。<br>**起始版本：** 13 |
| static const char * OHOS_IMAGE_PROPERTY_FRAGMENT_HEIGHT = "FragmentImageHeight" | 水印裁剪图的高。<br>**起始版本：** 13 |
| static const char * IMAGE_PROPERTY_GIF_DELAY_TIME = "GifDelayTime" | GIF图片的每帧播放时长（单位为毫秒）。<br>**起始版本：** 20 |
| static const char * IMAGE_PROPERTY_GIF_DISPOSAL_TYPE = "GifDisposalType" | GIF图片每帧的帧过渡模式。<br>**起始版本：** 20 |
| static const char * OHOS_DNG_PROPERTY_DNG_VERSION = "DNGVersion" | DNG版本号。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyIntArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyintarray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_DNG_BACKWARD_VERSION = "DNGBackwardVersion" | DNG向后兼容版本号。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyIntArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyintarray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_UNIQUE_CAMERA_MODEL = "UniqueCameraModel" | 唯一的相机型号标识。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyString](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertystring)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_LOCALIZED_CAMERA_MODEL = "LocalizedCameraModel" | 本地化的相机型号。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyString](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertystring)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_CFA_PLANE_COLOR = "CFAPlaneColor" | CFA（色彩滤镜阵列）平面颜色。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyIntArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyintarray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_CFA_LAYOUT = "CFALayout" | CFA（色彩滤镜阵列）布局。取值可以通过[OH_ImageSourceNative_GetImagePropertyShort](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyshort)和[OH_ImageSourceNative_GetImagePropertyLong](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertylong)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_LINEARIZATION_TABLE = "LinearizationTable" | 线性化表。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyIntArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyintarray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_BLACK_LEVEL_REPEAT_DIM = "BlackLevelRepeatDim" | 黑电平重复维度。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyIntArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyintarray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_BLACK_LEVEL = "BlackLevel" | 零光照编码电平。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_BLACK_LEVEL_DELTA_H = "BlackLevelDeltaH" | 水平方向黑电平校正增量。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_BLACK_LEVEL_DELTA_V = "BlackLevelDeltaV" | 垂直方向黑电平校正增量。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_WHITE_LEVEL = "WhiteLevel" | 白电平。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_DEFAULT_SCALE = "DefaultScale" | 默认缩放比例。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_DEFAULT_CROP_ORIGIN = "DefaultCropOrigin" | 默认裁剪原点。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_DEFAULT_CROP_SIZE = "DefaultCropSize" | 默认裁剪尺寸。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyIntArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyintarray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_COLOR_MATRIX1 = "ColorMatrix1" | 第一个校准光源下的变换矩阵。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_COLOR_MATRIX2 = "ColorMatrix2" | 第二个校准光源下的变换矩阵。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_CAMERA_CALIBRATION1 = "CameraCalibration1" | 第一个校准光源下的校准矩阵。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_CAMERA_CALIBRATION2 = "CameraCalibration2" | 第二个校准光源下的校准矩阵。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_REDUCTION_MATRIX1 = "ReductionMatrix1" | 第一个校准光源下的降维矩阵。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_REDUCTION_MATRIX2 = "ReductionMatrix2" | 第二个校准光源下的降维矩阵。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_ANALOG_BALANCE = "AnalogBalance" | 模拟平衡。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_AS_SHOT_NEUTRAL = "AsShotNeutral" | 拍摄时中性色。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_AS_SHOT_WHITEXY = "AsShotWhiteXY" | 拍摄时白点的CIE（1931 色彩空间） x-y色度坐标。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_BASELINE_EXPOSURE = "BaselineExposure" | 基线曝光。取值可以通过[OH_ImageSourceNative_GetImagePropertyDouble](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydouble)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_BASELINE_NOISE = "BaselineNoise" | 基线噪点。取值可以通过[OH_ImageSourceNative_GetImagePropertyDouble](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydouble)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_BASELINE_SHARPNESS = "BaselineSharpness" | 基线锐度。取值可以通过[OH_ImageSourceNative_GetImagePropertyDouble](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydouble)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_BAYER_GREEN_SPLIT = "BayerGreenSplit" | Bayer图像中两个绿色通道的分离程度。取值可以通过[OH_ImageSourceNative_GetImagePropertyLong()](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertylong)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_LINEAR_RESPONSE_LIMIT = "LinearResponseLimit" | 线性响应限制。取值可以通过[OH_ImageSourceNative_GetImagePropertyDouble](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydouble)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_CAMERA_SERIAL_NUMBER = "CameraSerialNumber" | 相机序列号。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyString](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertystring)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_LENS_INFO = "LensInfo" | 镜头信息。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_CHROMA_BLUR_RADIUS = "ChromaBlurRadius" | 色差模糊半径，单位：像素。取值可以通过[OH_ImageSourceNative_GetImagePropertyDouble](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydouble)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_ANTI_ALIAS_STRENGTH = "AntiAliasStrength" | 抗锯齿强度。取值可以通过[OH_ImageSourceNative_GetImagePropertyDouble](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydouble)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_SHADOW_SCALE = "ShadowScale" | 阴影缩放。取值可以通过[OH_ImageSourceNative_GetImagePropertyDouble](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydouble)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_DNG_PRIVATE_DATA = "DNGPrivateData" | 私有数据。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyBlob](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyblob)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_MAKER_NOTE_SAFETY = "MakerNoteSafety" | EXIF MakerNote标签是否安全。0：不安全，1：安全。取值可以通过[OH_ImageSourceNative_GetImagePropertyShort](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyshort)和[OH_ImageSourceNative_GetImagePropertyLong](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertylong)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_CALIBRATION_ILLUMINANT1 = "CalibrationIlluminant1" | 第一个校准光源。取值可以通过[OH_ImageSourceNative_GetImagePropertyShort](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyshort)和[OH_ImageSourceNative_GetImagePropertyLong](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertylong)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_CALIBRATION_ILLUMINANT2 = "CalibrationIlluminant2" | 第二个校准光源。取值可以通过[OH_ImageSourceNative_GetImagePropertyShort](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyshort)和[OH_ImageSourceNative_GetImagePropertyLong](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertylong)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_BEST_QUALITY_SCALE = "BestQualityScale" | 最佳质量缩放。取值可以通过[OH_ImageSourceNative_GetImagePropertyDouble](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydouble)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_RAW_DATA_UNIQUE_ID = "RawDataUniqueID" | 原始图像数据的唯一标识符。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyString](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertystring)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_ORIGINAL_RAW_FILE_NAME = "OriginalRawFileName" | 原始文件名。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyString](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertystring)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_ORIGINAL_RAW_FILE_DATA = "OriginalRawFileData" | 原始文件数据。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyBlob](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyblob)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_ACTIVE_AREA = "ActiveArea" | 活动区域。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyIntArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyintarray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_MASKED_AREAS = "MaskedAreas" | 掩蔽区域。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyIntArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyintarray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_AS_SHOT_ICC_PROFILE = "AsShotICCProfile" | ICC配置文件。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyBlob](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyblob)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_AS_SHOT_PRE_PROFILE_MATRIX = "AsShotPreProfileMatrix" | 拍摄时预配置文件矩阵。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_CURRENT_ICC_PROFILE = "CurrentICCProfile" | 当前ICC配置文件。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyBlob](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyblob)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_CURRENT_PRE_PROFILE_MATRIX = "CurrentPreProfileMatrix" | 当前预配置文件矩阵。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_COLORIMETRIC_REFERENCE = "ColorimetricReference" | 色度参考。取值可以通过[OH_ImageSourceNative_GetImagePropertyShort](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyshort)和[OH_ImageSourceNative_GetImagePropertyLong](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertylong)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_CAMERA_CALIBRATION_SIGNATURE = "CameraCalibrationSignature" | 相机校准签名。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyString](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertystring)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_PROFILE_CALIBRATION_SIGNATURE = "ProfileCalibrationSignature" | 配置文件校准签名。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyString](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertystring)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_EXTRA_CAMERA_PROFILES = "ExtraCameraProfiles" | 额外相机配置文件。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyIntArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyintarray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_AS_SHOT_PROFILE_NAME = "AsShotProfileName" | 拍摄时配置文件名称。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyString](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertystring)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_NOISE_REDUCTION_APPLIED = "NoiseReductionApplied" | 应用的降噪量。取值可以通过[OH_ImageSourceNative_GetImagePropertyDouble](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydouble)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_PROFILE_NAME = "ProfileName" | 配置文件名称。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyString](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertystring)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_PROFILE_HUE_SAT_MAP_DIMS = "ProfileHueSatMapDims" | 配置文件色调/饱和度映射维度。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyIntArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyintarray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_PROFILE_HUE_SAT_MAP_DATA1 = "ProfileHueSatMapData1" | 第一个色调/饱和度映射表数据。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_PROFILE_HUE_SAT_MAP_DATA2 = "ProfileHueSatMapData2" | 第二个色调/饱和度映射表数据。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_PROFILE_TONE_CURVE = "ProfileToneCurve" | 配置文件色调曲线。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_PROFILE_EMBED_POLICY = "ProfileEmbedPolicy" | 配置文件嵌入策略。取值可以通过[OH_ImageSourceNative_GetImagePropertyLong()](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertylong)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_PROFILE_COPYRIGHT = "ProfileCopyright" | 配置文件版权。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyString](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertystring)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_FORWARD_MATRIX1 = "ForwardMatrix1" | 第一个前向矩阵。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_FORWARD_MATRIX2 = "ForwardMatrix2" | 第二个前向矩阵。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_PREVIEW_APPLICATION_NAME = "PreviewApplicationName" | 预览应用程序名称。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyString](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertystring)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_PREVIEW_APPLICATION_VERSION = "PreviewApplicationVersion" | 预览应用程序版本。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyString](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertystring)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_PREVIEW_SETTINGS_NAME = "PreviewSettingsName" | 预览设置名称。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyString](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertystring)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_PREVIEW_SETTINGS_DIGEST = "PreviewSettingsDigest" | 预览设置摘要。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyString](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertystring)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_PREVIEW_COLOR_SPACE = "PreviewColorSpace" | 预览颜色空间。取值可以通过[OH_ImageSourceNative_GetImagePropertyLong()](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertylong)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_PREVIEW_DATE_TIME = "PreviewDateTime" | 预览日期和时间。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyString](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertystring)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_RAW_IMAGE_DIGEST = "RawImageDigest" | 原始图像数据的MD5摘要。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyString](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertystring)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_ORIGINAL_RAW_FILE_DIGEST = "OriginalRawFileDigest" | 存储在OriginalRawFileData中的数据的MD5摘要。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyString](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertystring)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_SUB_TILE_BLOCK_SIZE = "SubTileBlockSize" | 子图块大小。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyIntArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyintarray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_ROW_INTERLEAVE_FACTOR = "RowInterleaveFactor" | 行交错因子。取值可以通过[OH_ImageSourceNative_GetImagePropertyShort](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyshort)和[OH_ImageSourceNative_GetImagePropertyLong](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertylong)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_PROFILE_LOOK_TABLE_DIMS = "ProfileLookTableDims" | 配置文件查找表维度。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyIntArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyintarray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_PROFILE_LOOK_TABLE_DATA = "ProfileLookTableData" | 配置文件查找表数据。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_OPCODE_LIST1 = "OpcodeList1" | 第一个操作码列表。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyBlob](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyblob)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_OPCODE_LIST2 = "OpcodeList2" | 第二个操作码列表。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyBlob](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyblob)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_OPCODE_LIST3 = "OpcodeList3" | 第三个操作码列表。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyBlob](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyblob)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_NOISE_PROFILE = "NoiseProfile" | 噪点配置文件。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_ORIGINAL_DEFAULT_FINAL_SIZE = "OriginalDefaultFinalSize" | 原始默认最终尺寸。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyIntArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyintarray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_ORIGINAL_BEST_QUALITY_FINAL_SIZE = "OriginalBestQualityFinalSize" | 原始最佳质量最终尺寸。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyIntArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyintarray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_ORIGINAL_DEFAULT_CROP_SIZE = "OriginalDefaultCropSize" | 原始默认裁剪尺寸。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyDoubleArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydoublearray)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_PROFILE_HUE_SAT_MAP_ENCODING = "ProfileHueSatMapEncoding" | 配置文件色调、饱和度映射编码。取值可以通过[OH_ImageSourceNative_GetImagePropertyLong()](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertylong)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_PROFILE_LOOK_TABLE_ENCODING = "ProfileLookTableEncoding" | 配置文件查找表编码。取值可以通过[OH_ImageSourceNative_GetImagePropertyLong()](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertylong)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_BASELINE_EXPOSURE_OFFSET = "BaselineExposureOffset" | 基线曝光偏移。取值可以通过[OH_ImageSourceNative_GetImagePropertyDouble](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydouble)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_DEFAULT_BLACK_RENDER = "DefaultBlackRender" | 默认黑色渲染。取值可以通过[OH_ImageSourceNative_GetImagePropertyLong()](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertylong)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_NEW_RAW_IMAGE_DIGEST = "NewRawImageDigest" | 修改后的原始图像数据MD5摘要。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyString](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertystring)共同获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_RAW_TO_PREVIEW_GAIN = "RawToPreviewGain" | 主原始IFD（Image File Directory）和预览IFD之间的增益。取值可以通过[OH_ImageSourceNative_GetImagePropertyDouble](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertydouble)获取。<br>**起始版本：** 24 |
| static const char * OHOS_DNG_PROPERTY_DEFAULT_USER_CROP = "DefaultUserCrop" | 默认用户裁剪。取值可以通过[OH_ImageSourceNative_GetImagePropertyArraySize](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyarraysize)和[OH_ImageSourceNative_GetImagePropertyIntArray](capi-image-source-native-h.md#oh_imagesourcenative_getimagepropertyintarray)共同获取。<br>**起始版本：** 24 |

## 枚举类型说明

### Image_ErrorCode

```c
enum Image_ErrorCode
```

**描述**

错误码。

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| IMAGE_SUCCESS = 0 | 操作成功。 |
| IMAGE_BAD_PARAMETER = 401 | 无效参数。 |
| OH_IMAGE_ERROR_NOT_SYSTEM_APPLICATION = 202 | 权限校验失败。非系统应用调用系统接口。<br>**起始版本：** 26.0.1 |
| IMAGE_UNSUPPORTED_MIME_TYPE = 7600101 | 不支持的MIME类型。 |
| IMAGE_UNKNOWN_MIME_TYPE = 7600102 | 未知的MIME类型。 |
| IMAGE_TOO_LARGE = 7600103 | 过大的数据或图片。 |
| IMAGE_GET_IMAGE_DATA_FAILED = 7600104 |  获取图像数据失败。<br>**起始版本：** 23 |
| IMAGE_PIXELMAP_RELEASED = 7600105 |  PixelMap已被释放。<br>**起始版本：** 26.0.0 |
| IMAGE_DMA_NOT_EXIST = 7600173 | 内存不是DMA内存。 |
| IMAGE_DMA_OPERATION_FAILED = 7600174 | DMA内存操作失败。 |
| IMAGE_UNSUPPORTED_OPERATION = 7600201 | 不支持的操作。 |
| IMAGE_UNSUPPORTED_METADATA = 7600202 | 不支持的metadata。 |
| IMAGE_UNSUPPORTED_CONVERSION = 7600203 | 不支持的转换。 |
| IMAGE_INVALID_REGION = 7600204 | 无效区域。 |
| IMAGE_UNSUPPORTED_MEMORY_FORMAT = 7600205 |  不支持的内存格式。<br>**起始版本：** 13 |
| IMAGE_INVALID_PARAMETER = 7600206 |  无效参数。<br>**起始版本：** 19 |
| IMAGE_UNSUPPORTED_DATA_FORMAT = 7600207 |  不支持的数据格式。<br>**起始版本：** 22 |
| OH_IMAGE_ERROR_DECOMPOSE_FAILED = 7600208 | 图像分解失败。<br>**起始版本：** 26.0.1 |
| IMAGE_ALLOC_FAILED = 7600301 | 申请内存失败。 |
| IMAGE_COPY_FAILED = 7600302 | 内存拷贝失败。 |
| IMAGE_LOCK_UNLOCK_FAILED = 7600303 |  内存加锁或解锁失败。<br>**起始版本：** 15 |
| IMAGE_INIT_FAILED = 7600304 |  初始化失败。<br>**起始版本：** 22 |
| IMAGE_CREATE_PIXELMAP_FAILED = 7600305 |  创建PixelMap失败。<br>**起始版本：** 22 |
| IMAGE_DATA_CONVERSION_FAILED = 7600306 |  数据转换失败。<br>**起始版本：** 26.0.0 |
| IMAGE_PURGEABLE_PIN_FAILED = 7600307 | 对PixelMap的可回收内存（purgeable memory）执行Pin操作失败。<br>**起始版本：** 26.1.0 |
| IMAGE_PURGEABLE_UNPIN_FAILED = 7600308 | 对PixelMap的可回收内存（purgeable memory）执行Unpin操作失败。<br>**起始版本：** 26.1.0 |
| IMAGE_PURGEABLE_QUERY_FAILED = 7600309 | 查询PixelMap的可回收内存（purgeable memory）关联状态失败。<br>**起始版本：** 26.1.0 |
| IMAGE_ALLOCATOR_MODE_UNSUPPORTED = 7600501 |  不支持的内存分配器类型。例如，使用共享内存创建hdr图像。<br> DMA内存支持hdr元数据。<br>**起始版本：** 20 |
| IMAGE_UNKNOWN_ERROR = 7600901 | 未知错误。 |
| IMAGE_BAD_SOURCE = 7700101 | 解码数据源异常。 |
| IMAGE_SOURCE_UNSUPPORTED_MIME_TYPE = 7700102 |  图片解码中不支持的MIME类型。<br>**起始版本：** 15 |
| IMAGE_SOURCE_TOO_LARGE = 7700103 |  图像过大。<br>**起始版本：** 15 |
| IMAGE_SOURCE_UNSUPPORTED_ALLOCATOR_TYPE = 7700201 |  不支持的分配器类型。例如，DMA支持HDR元数据，可以使用共享内存解码HDR图像。<br>**起始版本：** 15 |
| IMAGE_SOURCE_UNSUPPORTED_METADATA = 7700202 |  不支持的元数据类型。如不支持的属性名或属性值非法。<br>**起始版本：** 23 |
| IMAGE_SOURCE_UNSUPPORTED_OPTIONS = 7700203 |  不支持的选项。例如，无法将图像转换为所需的像素格式。<br>**起始版本：** 15 |
| IMAGE_SOURCE_INVALID_PARAMETER = 7700204 |  ImageSource的无效参数。<br>**起始版本：** 19 |
| IMAGE_DECODE_FAILED = 7700301 | 解码失败。 |
| IMAGE_SOURCE_ALLOC_FAILED = 7700302 |  内存申请失败。<br>**起始版本：** 15 |
| IMAGE_PACKER_INVALID_PARAMETER = 7800202 |  ImagePacker的无效参数。<br>**起始版本：** 19 |
| IMAGE_ENCODE_FAILED = 7800301 | 编码失败。 |
| IMAGE_RECEIVER_INVALID_PARAMETER = 7900201 |  ImageReceiver的无效参数。<br>**起始版本：** 20 |

### Image_MetadataType

```c
enum Image_MetadataType
```

**描述**

定义元数据类型。

**起始版本：** 13

| 枚举项 | 描述 |
| -- | -- |
| EXIF_METADATA = 1 | EXIF元数据。 |
| FRAGMENT_METADATA = 2 | 水印裁剪图元数据。 |
| GIF_METADATA = 5 | GIF图片元数据。<br>**起始版本：** 20 |

### IMAGE_ALLOCATOR_MODE

```c
enum IMAGE_ALLOCATOR_MODE
```

**描述**

Pixelmap的内存分配类型。

**起始版本：** 20

| 枚举项 | 描述 |
| -- | -- |
| IMAGE_ALLOCATOR_MODE_AUTO = 0 | 系统决定内存分配类型。系统会根据图像类型、图像大小、平台能力等选择内存类型。 |
| IMAGE_ALLOCATOR_MODE_DMA = 1 | 使用DMA（Direct Memory Access，直接内存访问）的内存类型，适用于对解码及渲染性能有较高要求的场景。根据设备硬件的差异可能会在每行像素的末尾产生用于内存对齐的空白填充字节。 |
| IMAGE_ALLOCATOR_MODE_SHARED_MEMORY = 2 | 使用共享内存（Shared Memory）的内存类型。 |


## 函数说明

### OH_PictureMetadata_Create()

```c
Image_ErrorCode OH_PictureMetadata_Create(Image_MetadataType metadataType, OH_PictureMetadata **metadata)
```

**描述**

创建OH_PictureMetadata指针。

使用约束：metadata不能为空指针。接口返回失败时，输出参数内容不应使用。

资源管理：接口成功返回的OH_PictureMetadata对象由调用方管理，使用完成后应调用[OH_PictureMetadata_Release](#oh_picturemetadata_release)释放。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Image_MetadataType](capi-image-common-h.md#image_metadatatype) metadataType | 元数据的类型。 |
| [OH_PictureMetadata](capi-image-nativemodule-oh-picturemetadata.md) **metadata | 指向OH_PictureMetadata对象的指针。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>         IMAGE_BAD_PARAMETER：参数错误。 |

### OH_PictureMetadata_GetProperty()

```c
Image_ErrorCode OH_PictureMetadata_GetProperty(OH_PictureMetadata *metadata, Image_String *key, Image_String *value)
```

**描述**

根据key获取Metadata的单条属性。该接口获取到的value.data缺少字符串结束符'\0'，请谨慎使用。

使用约束：metadata、key、key->data和value均不能为空指针，key->size必须大于0。接口返回失败时，不应读取value.data。

资源管理：接口执行成功后，value.data由接口分配，调用方使用完成后应使用delete[]释放。该接口返回的value.data不以字符串结束符'\0'结尾，如需按C字符串处理，建议使用[OH_PictureMetadata_GetPropertyWithNull](#oh_picturemetadata_getpropertywithnull)。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureMetadata](capi-image-nativemodule-oh-picturemetadata.md) *metadata | 指向OH_PictureMetadata对象的指针。 |
| [Image_String](capi-image-nativemodule-image-string.md) *key | 属性的键。 |
| [Image_String](capi-image-nativemodule-image-string.md) *value | 属性的值。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>         IMAGE_BAD_PARAMETER：参数错误。<br>         IMAGE_UNSUPPORTED_METADATA：不支持的元数据类型，或元数据类型与辅助图片类型不匹配。 |

### OH_PictureMetadata_SetProperty()

```c
Image_ErrorCode OH_PictureMetadata_SetProperty(OH_PictureMetadata *metadata, Image_String *key, Image_String *value)
```

**描述**

根据key修改Metadata的单条属性。

使用约束：metadata、key、key->data、value和value->data均不能为空指针，key->size和value->size必须大于0。

资源管理：接口会读取传入的key和value内容，不持有调用方传入的Image_String指针。接口返回后，调用方仍需自行管理key和value的生命周期。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureMetadata](capi-image-nativemodule-oh-picturemetadata.md) *metadata | 指向OH_PictureMetadata对象的指针。 |
| [Image_String](capi-image-nativemodule-image-string.md) *key | 属性的键。 |
| [Image_String](capi-image-nativemodule-image-string.md) *value | 属性的值。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>         IMAGE_BAD_PARAMETER：参数错误。<br>         IMAGE_UNSUPPORTED_METADATA：不支持的元数据类型，或元数据类型与辅助图片类型不匹配。 |

### OH_PictureMetadata_SetBlobData()

```c
Image_ErrorCode OH_PictureMetadata_SetBlobData(OH_PictureMetadata *metadata, uint8_t *blob, uint32_t blobSize)
```

**描述**

使用二进制数据替换当前元数据。

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureMetadata](capi-image-nativemodule-oh-picturemetadata.md) *metadata | 指向OH_PictureMetadata对象的指针。 |
| uint8_t *blob | 指向二进制数据的指针。 |
| uint32_t blobSize | 二进制数据的大小。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul><br>         <li>IMAGE_SUCCESS：执行成功。</li><br>         <li>IMAGE_INVALID_PARAMETER：metadata或blob为空指针、blobSize为0。</li><br>         <li>IMAGE_UNSUPPORTED_METADATA：不支持的元数据类型。</li><br>         <li>IMAGE_UNSUPPORTED_OPERATION：未能设置二进制数据。</li><br>         </ul> |

### OH_PictureMetadata_GetBlobDataSize()

```c
Image_ErrorCode OH_PictureMetadata_GetBlobDataSize(OH_PictureMetadata *metadata, uint32_t *blobSize)
```

**描述**

获取元数据中blob数据的大小。

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureMetadata](capi-image-nativemodule-oh-picturemetadata.md) *metadata | 指向OH_PictureMetadata对象的指针。 |
| uint32_t *blobSize | 指向二进制数据大小的指针。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul><br>         <li>IMAGE_SUCCESS：执行成功。</li><br>         <li>IMAGE_INVALID_PARAMETER：metadata或blobSize为空指针。</li><br>         <li>IMAGE_UNSUPPORTED_METADATA：不支持的元数据类型。</li><br>         </ul> |

### OH_PictureMetadata_GetBlobData()

```c
Image_ErrorCode OH_PictureMetadata_GetBlobData(OH_PictureMetadata *metadata, uint8_t *blob, uint32_t blobSize)
```

**描述**

以二进制数据的形式获取元数据。

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureMetadata](capi-image-nativemodule-oh-picturemetadata.md) *metadata | 指向OH_PictureMetadata对象的指针。 |
| uint8_t *blob | 指向获取到的二进制数据的指针。 |
| uint32_t blobSize | 二进制数据的大小。该值必须大于或等于通过OH_PictureMetadata_GetBlobDataSize方法获取的值。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul><br>         <li>IMAGE_SUCCESS：执行成功。</li><br>         <li>IMAGE_INVALID_PARAMETER：metadata或blob为空指针、blobSize为0或小于要求。</li><br>         <li>IMAGE_UNSUPPORTED_METADATA：不支持的元数据类型。</li><br>         <li>IMAGE_UNSUPPORTED_OPERATION：无法获取二进制数据。</li><br>         </ul> |

### OH_PictureMetadata_GetPropertyWithNull()

```c
Image_ErrorCode OH_PictureMetadata_GetPropertyWithNull(OH_PictureMetadata *metadata, Image_String *key, Image_String *value)
```

**描述**

获取图片元数据的属性值。输出的value.data以字符串结束符'\0'结尾。

使用场景：适用于读取字符串形式的元数据属性值。与[OH_PictureMetadata_GetProperty](#oh_picturemetadata_getproperty)相比，本接口返回的value.data以'\0'结尾，更适合直接按C字符串处理。

使用约束：metadata、key、key->data和value均不能为空指针，key->size必须大于0。接口返回失败时，不应读取value.data。

资源管理：接口执行成功后，value.data由接口分配，调用方使用完成后应使用delete[]释放。

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureMetadata](capi-image-nativemodule-oh-picturemetadata.md) *metadata | 将被操作的PictureMetadata指针。 |
| [Image_String](capi-image-nativemodule-image-string.md) *key | 属性键指针。 |
| [Image_String](capi-image-nativemodule-image-string.md) *value | 属性值指针。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>         IMAGE_INVALID_PARAMETER：metadata、key或value为空。<br>         IMAGE_UNSUPPORTED_METADATA：不支持的元数据类型，或元数据类型与辅助图片类型不匹配。 |

### OH_PictureMetadata_Release()

```c
Image_ErrorCode OH_PictureMetadata_Release(OH_PictureMetadata *metadata)
```

**描述**

释放OH_PictureMetadata指针。

使用约束：metadata不能为空指针。

资源管理：调用该接口后，metadata指向的OH_PictureMetadata对象会被释放，不应继续使用。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureMetadata](capi-image-nativemodule-oh-picturemetadata.md) *metadata | 被操作的OH_PictureMetadata指针。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>         IMAGE_BAD_PARAMETER：参数错误。 |
<!--Del-->
### OH_PictureMetadata_GetMetadataByType()

```c
Image_ErrorCode OH_PictureMetadata_GetMetadataByType(OH_PictureMetadata **metadatas, uint32_t metadataCount, int32_t type, OH_PictureMetadata *metadata)
```

**描述**

从OH_PictureMetadata数组中获取与指定类型匹配的PictureMetadata对象。

**起始版本：** 26.0.0

**系统接口：** 该接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureMetadata](capi-image-nativemodule-oh-picturemetadata.md) **metadatas | 指向OH_PictureMetadata数组的指针。 |
| uint32_t metadataCount | OH_PictureMetadata数组的长度。 |
| int32_t type | 要匹配的目标元数据类型。 |
| [OH_PictureMetadata](capi-image-nativemodule-oh-picturemetadata.md) *metadata | 指向OH_PictureMetadata输出对象的指针，用于存储匹配的内容。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul><br>         <li>IMAGE_SUCCESS：执行成功。</li><br>         <li>202：非系统应用程序调用该接口则返回此错误码。</li><br>         <li>IMAGE_INVALID_PARAMETER：metadatas或metadata为空指针、数组长度为0。</li><br>         </ul> |

### OH_PictureMetadatas_Release()

```c
Image_ErrorCode OH_PictureMetadatas_Release(OH_PictureMetadata **metadatas, uint32_t metadatasCount)
```

**描述**

释放OH_PictureMetadata对象数组。

**起始版本：** 26.0.0

**系统接口：** 该接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureMetadata](capi-image-nativemodule-oh-picturemetadata.md) **metadatas | 指向OH_PictureMetadata数组的指针。 |
| uint32_t metadatasCount | OH_PictureMetadata数组的长度。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul><br>         <li>IMAGE_SUCCESS：执行成功。</li><br>         <li>202：非系统应用程序调用该接口则返回此错误码。</li><br>         <li>IMAGE_INVALID_PARAMETER：metadatas为空指针、数组长度为0。</li><br>         </ul> |
<!--DelEnd-->

### OH_PictureMetadata_Clone()

```c
Image_ErrorCode OH_PictureMetadata_Clone(OH_PictureMetadata *oldMetadata, OH_PictureMetadata **newMetadata)
```

**描述**

拷贝元数据。

使用约束：oldMetadata和newMetadata均不能为空指针；接口返回失败时，输出参数内容不应使用。

资源管理：接口成功返回的newMetadata由调用方管理，使用完成后应调用[OH_PictureMetadata_Release](#oh_picturemetadata_release)释放。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PictureMetadata](capi-image-nativemodule-oh-picturemetadata.md) *oldMetadata | 被操作的OH_PictureMetadata指针。 |
| [OH_PictureMetadata](capi-image-nativemodule-oh-picturemetadata.md) **newMetadata | 拷贝得到的OH_PictureMetadata指针。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | IMAGE_SUCCESS：执行成功。<br>         IMAGE_BAD_PARAMETER：参数错误。<br>         IMAGE_ALLOC_FAILED：内存分配失败。<br>         IMAGE_COPY_FAILED：内存拷贝失败。 |


