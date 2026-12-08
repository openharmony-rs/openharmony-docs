# avmetakeys.h

## 概述

定义音视频元数据键。

**引用文件：** <multimedia/player_framework/avmetakeys.h>

**库：** libavmedia_base.so

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 23

**相关模块：** [AVMediaBase](capi-media-kit-avmediabase.md)

## 汇总

### 变量

| 名称 | 描述 |
| -- | -- |
| const char \*OH_AVMETA_KEY_TRACK_INDEX | 轨道索引，值类型为int32_t。<br>**起始版本：** 23<br>**系统能力：** SystemCapability.Multimedia.Media.Core<br><!--Device-const char *OH_AVMETA_KEY_TRACK_INDEX--><!--Device-const char *OH_AVMETA_KEY_TRACK_INDEX-End--> |
| const char \*OH_AVMETA_KEY_TRACK_TYPE | 轨道类型，值类型为int32_t。<br>**起始版本：** 23<br>**系统能力：** SystemCapability.Multimedia.Media.Core<br><!--Device-const char *OH_AVMETA_KEY_TRACK_TYPE--><!--Device-const char *OH_AVMETA_KEY_TRACK_TYPE-End--> |
| const char \*OH_AVMETA_KEY_MIME_TYPE | 编解码器MIME类型，值类型为字符串（string）。<br>**起始版本：** 23<br>**系统能力：** SystemCapability.Multimedia.Media.Core<br><!--Device-const char *OH_AVMETA_KEY_MIME_TYPE--><!--Device-const char *OH_AVMETA_KEY_MIME_TYPE-End--> |
| const char \*OH_AVMETA_KEY_DURATION | 媒体时长，单位为微秒（μs），值类型为int64_t。<br>**起始版本：** 23<br>**系统能力：** SystemCapability.Multimedia.Media.Core<br><!--Device-const char *OH_AVMETA_KEY_DURATION--><!--Device-const char *OH_AVMETA_KEY_DURATION-End--> |
| const char \*OH_AVMETA_KEY_BITRATE | 比特率（单位：bps），值类型为int64_t。<br>**起始版本：** 23<br>**系统能力：** SystemCapability.Multimedia.Media.Core<br><!--Device-const char *OH_AVMETA_KEY_BITRATE--><!--Device-const char *OH_AVMETA_KEY_BITRATE-End--> |
| const char \*OH_AVMETA_KEY_FRAME_RATE | 视频帧率（每100秒的帧数），值类型为double。<br>**起始版本：** 23<br>**系统能力：** SystemCapability.Multimedia.Media.Core<br><!--Device-const char *OH_AVMETA_KEY_FRAME_RATE--><!--Device-const char *OH_AVMETA_KEY_FRAME_RATE-End--> |
| const char \*OH_AVMETA_KEY_WIDTH | 视频宽度，单位为像素（px），值类型为int32_t。<br>**起始版本：** 23<br>**系统能力：** SystemCapability.Multimedia.Media.Core<br><!--Device-const char *OH_AVMETA_KEY_WIDTH--><!--Device-const char *OH_AVMETA_KEY_WIDTH-End--> |
| const char \*OH_AVMETA_KEY_HEIGHT | 视频高度，单位为像素（px），值类型为int32_t。<br>**起始版本：** 23<br>**系统能力：** SystemCapability.Multimedia.Media.Core<br><!--Device-const char *OH_AVMETA_KEY_HEIGHT--><!--Device-const char *OH_AVMETA_KEY_HEIGHT-End--> |
| const char \*OH_AVMETA_KEY_CHANNEL_COUNT | 音频声道数，值类型为int32_t。<br>**起始版本：** 23<br>**系统能力：** SystemCapability.Multimedia.Media.Core<br><!--Device-const char *OH_AVMETA_KEY_CHANNEL_COUNT--><!--Device-const char *OH_AVMETA_KEY_CHANNEL_COUNT-End--> |
| const char \*OH_AVMETA_KEY_SAMPLE_RATE | 音频采样率，单位为赫兹（Hz），值类型为int32_t。<br>**起始版本：** 23<br>**系统能力：** SystemCapability.Multimedia.Media.Core<br><!--Device-const char *OH_AVMETA_KEY_SAMPLE_RATE--><!--Device-const char *OH_AVMETA_KEY_SAMPLE_RATE-End--> |
| const char \*OH_AVMETA_KEY_SAMPLE_DEPTH | 音频采样位深，单位为比特（bit），值类型为int32_t。<br>**起始版本：** 23<br>**系统能力：** SystemCapability.Multimedia.Media.Core<br><!--Device-const char *OH_AVMETA_KEY_SAMPLE_DEPTH--><!--Device-const char *OH_AVMETA_KEY_SAMPLE_DEPTH-End--> |
| const char \*OH_AVMETA_KEY_LANGUAGE | 语言标识，值类型为字符串（string）。<br>**起始版本：** 23<br>**系统能力：** SystemCapability.Multimedia.Media.Core<br><!--Device-const char *OH_AVMETA_KEY_LANGUAGE--><!--Device-const char *OH_AVMETA_KEY_LANGUAGE-End--> |
| const char \*OH_AVMETA_KEY_TRACK_NAME | 轨道名称，值类型为字符串（string）。<br>**起始版本：** 23<br>**系统能力：** SystemCapability.Multimedia.Media.Core<br><!--Device-const char *OH_AVMETA_KEY_TRACK_NAME--><!--Device-const char *OH_AVMETA_KEY_TRACK_NAME-End--> |
| const char \*OH_AVMETA_KEY_HDR_TYPE | HDR类型，值类型为int32_t。<br>**起始版本：** 23<br>**系统能力：** SystemCapability.Multimedia.Media.Core<br><!--Device-const char *OH_AVMETA_KEY_HDR_TYPE--><!--Device-const char *OH_AVMETA_KEY_HDR_TYPE-End--> |
| const char \*OH_AVMETA_KEY_ORIGINAL_WIDTH | 原始视频宽度，值类型为int32_t。<br>**起始版本：** 23<br>**系统能力：** SystemCapability.Multimedia.Media.Core<br><!--Device-const char *OH_AVMETA_KEY_ORIGINAL_WIDTH--><!--Device-const char *OH_AVMETA_KEY_ORIGINAL_WIDTH-End--> |
| const char \*OH_AVMETA_KEY_ORIGINAL_HEIGHT | 原始视频高度，值类型为int32_t。<br>**起始版本：** 23<br>**系统能力：** SystemCapability.Multimedia.Media.Core<br><!--Device-const char *OH_AVMETA_KEY_ORIGINAL_HEIGHT--><!--Device-const char *OH_AVMETA_KEY_ORIGINAL_HEIGHT-End--> |
| const char \*OH_AVMETA_KEY_REF_TRACK_IDS | 被引用的轨道ID列表，仅用于元数据提取器。<br>**起始版本：** 23<br>**系统能力：** SystemCapability.Multimedia.Media.Core<br><!--Device-const char *OH_AVMETA_KEY_REF_TRACK_IDS--><!--Device-const char *OH_AVMETA_KEY_REF_TRACK_IDS-End--> |
| const char \*OH_AVMETA_KEY_TRACK_REF_TYPE | 轨道引用类型，仅用于元数据提取器。<br>**起始版本：** 23<br>**系统能力：** SystemCapability.Multimedia.Media.Core<br><!--Device-const char *OH_AVMETA_KEY_TRACK_REF_TYPE--><!--Device-const char *OH_AVMETA_KEY_TRACK_REF_TYPE-End--> |

