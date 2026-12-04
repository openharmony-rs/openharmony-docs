# native_avbuffer_info.h

## Overview

The file declares the attribute definition of the media struct AVBuffer.

**Library**: libnative_media_core.so

**System capability**: SystemCapability.Multimedia.Media.Core

**Since**: 9

**Related module**: [Core](capi-avcodec-kit-core.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_AVCodecBufferAttr](capi-core-oh-avcodecbufferattr.md) | OH_AVCodecBufferAttr | The struct describes the description information about the buffer of an OH_AVCodec instance. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_AVCodecBufferFlags](#oh_avcodecbufferflags) | OH_AVCodecBufferFlags | Enumerates the flags for the buffer of an OH_AVCodec instance. |

## Enum type description

### OH_AVCodecBufferFlags

```c
enum OH_AVCodecBufferFlags
```

**Description**

Enumerates the flags for the buffer of an OH_AVCodec instance.

<!--Device-enum OH_AVCodecBufferFlags--><!--Device-enum OH_AVCodecBufferFlags-End-->

**System capability**: SystemCapability.Multimedia.Media.Core

**Since**: 9

| Enum item | Description |
| -- | -- |
| AVCODEC_BUFFER_FLAGS_NONE = 0 | Common frame.<br>**Since**: 9<br><!--Device-AVCODEC_BUFFER_FLAGS_NONE = 0--><!--Device-AVCODEC_BUFFER_FLAGS_NONE = 0-End--> |
| AVCODEC_BUFFER_FLAGS_EOS = 1 << 0 | The buffer is an end-of-stream frame.<br>**Since**: 9<br><!--Device-AVCODEC_BUFFER_FLAGS_EOS = 1 << 0--><!--Device-AVCODEC_BUFFER_FLAGS_EOS = 1 << 0-End--> |
| AVCODEC_BUFFER_FLAGS_SYNC_FRAME = 1 << 1 | The buffer contains key frames.<br>**Since**: 9<br><!--Device-AVCODEC_BUFFER_FLAGS_SYNC_FRAME = 1 << 1--><!--Device-AVCODEC_BUFFER_FLAGS_SYNC_FRAME = 1 << 1-End--> |
| AVCODEC_BUFFER_FLAGS_INCOMPLETE_FRAME = 1 << 2 | The data in the buffer is only part of the frame.<br>**Since**: 9<br><!--Device-AVCODEC_BUFFER_FLAGS_INCOMPLETE_FRAME = 1 << 2--><!--Device-AVCODEC_BUFFER_FLAGS_INCOMPLETE_FRAME = 1 << 2-End--> |
| AVCODEC_BUFFER_FLAGS_CODEC_DATA = 1 << 3 | The buffer contains codec-specific data.<br>**Since**: 9<br><!--Device-AVCODEC_BUFFER_FLAGS_CODEC_DATA = 1 << 3--><!--Device-AVCODEC_BUFFER_FLAGS_CODEC_DATA = 1 << 3-End--> |
| AVCODEC_BUFFER_FLAGS_DISCARD = 1 << 4 | Flag is used to discard packets which are required to maintain valid decoder state but are not required for output and should be dropped after decoding.<br>**Since**: 12<br><!--Device-AVCODEC_BUFFER_FLAGS_DISCARD = 1 << 4--><!--Device-AVCODEC_BUFFER_FLAGS_DISCARD = 1 << 4-End--> |
| AVCODEC_BUFFER_FLAGS_DISPOSABLE = 1 << 5 | Flag is used to indicate packets that contain frames that can be discarded by the decoder, I.e. Non-reference frames.<br>**Since**: 12<br><!--Device-AVCODEC_BUFFER_FLAGS_DISPOSABLE = 1 << 5--><!--Device-AVCODEC_BUFFER_FLAGS_DISPOSABLE = 1 << 5-End--> |
| AVCODEC_BUFFER_FLAGS_FRAME_DROPPED = 1 << 6 | Indicates that the frame is discarded. This parameter is valid only when {@OH_MD_KEY_VIDEO_DECODER_ONLY_I_FRAME} is enabled.<br>**Since**: 26.1.0<br><!--Device-AVCODEC_BUFFER_FLAGS_FRAME_DROPPED = 1 << 6--><!--Device-AVCODEC_BUFFER_FLAGS_FRAME_DROPPED = 1 << 6-End--> |


