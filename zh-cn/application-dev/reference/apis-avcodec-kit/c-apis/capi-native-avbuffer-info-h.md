# native_avbuffer_info.h

## 概述

声明了媒体数据结构AVBuffer属性的定义。

**引用文件：** <multimedia/player_framework/native_avbuffer_info.h>

**库：** libnative_media_core.so

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 9

**相关模块：** [Core](capi-avcodec-kit-core.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_AVCodecBufferAttr](capi-core-oh-avcodecbufferattr.md) | OH_AVCodecBufferAttr | 定义OH_AVCodec的缓冲区描述信息。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_AVCodecBufferFlags](#oh_avcodecbufferflags) | OH_AVCodecBufferFlags | 枚举OH_AVCodec缓冲区标记的类别。 |

## 枚举类型说明

### OH_AVCodecBufferFlags

```c
enum OH_AVCodecBufferFlags
```

**描述：**

枚举OH_AVCodec缓冲区标记的类别。

<!--Device-enum OH_AVCodecBufferFlags--><!--Device-enum OH_AVCodecBufferFlags-End-->

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 9

| 枚举项 | 描述 |
| -- | -- |
| AVCODEC_BUFFER_FLAGS_NONE = 0 | 表示为普通帧。<br>**起始版本：** 9<br><!--Device-AVCODEC_BUFFER_FLAGS_NONE = 0--><!--Device-AVCODEC_BUFFER_FLAGS_NONE = 0-End--> |
| AVCODEC_BUFFER_FLAGS_EOS = 1 << 0 | 表示缓冲区是流结束帧。<br>**起始版本：** 9<br><!--Device-AVCODEC_BUFFER_FLAGS_EOS = 1 << 0--><!--Device-AVCODEC_BUFFER_FLAGS_EOS = 1 << 0-End--> |
| AVCODEC_BUFFER_FLAGS_SYNC_FRAME = 1 << 1 | 表示缓冲区包含关键帧。<br>**起始版本：** 9<br><!--Device-AVCODEC_BUFFER_FLAGS_SYNC_FRAME = 1 << 1--><!--Device-AVCODEC_BUFFER_FLAGS_SYNC_FRAME = 1 << 1-End--> |
| AVCODEC_BUFFER_FLAGS_INCOMPLETE_FRAME = 1 << 2 | 表示缓冲区中的数据只是帧的一部分。<br>**起始版本：** 9<br><!--Device-AVCODEC_BUFFER_FLAGS_INCOMPLETE_FRAME = 1 << 2--><!--Device-AVCODEC_BUFFER_FLAGS_INCOMPLETE_FRAME = 1 << 2-End--> |
| AVCODEC_BUFFER_FLAGS_CODEC_DATA = 1 << 3 | 表示缓冲区包含编解码特定数据。<br>**起始版本：** 9<br><!--Device-AVCODEC_BUFFER_FLAGS_CODEC_DATA = 1 << 3--><!--Device-AVCODEC_BUFFER_FLAGS_CODEC_DATA = 1 << 3-End--> |
| AVCODEC_BUFFER_FLAGS_DISCARD = 1 << 4 | 表示缓冲区被解码器依赖，解码之后的数据可丢弃。<br>**起始版本：** 12<br><!--Device-AVCODEC_BUFFER_FLAGS_DISCARD = 1 << 4--><!--Device-AVCODEC_BUFFER_FLAGS_DISCARD = 1 << 4-End--> |
| AVCODEC_BUFFER_FLAGS_DISPOSABLE = 1 << 5 | 表示缓冲区不被参考可直接丢弃。<br>**起始版本：** 12<br><!--Device-AVCODEC_BUFFER_FLAGS_DISPOSABLE = 1 << 5--><!--Device-AVCODEC_BUFFER_FLAGS_DISPOSABLE = 1 << 5-End--> |
| AVCODEC_BUFFER_FLAGS_FRAME_DROPPED = 1 << 6 | 表示帧被丢弃，只在{@OH_MD_KEY_VIDEO_DECODER_ONLY_I_FRAME}使能的时候生效。<br>**起始版本：** 26.1.0<br><!--Device-AVCODEC_BUFFER_FLAGS_FRAME_DROPPED = 1 << 6--><!--Device-AVCODEC_BUFFER_FLAGS_FRAME_DROPPED = 1 << 6-End--> |


