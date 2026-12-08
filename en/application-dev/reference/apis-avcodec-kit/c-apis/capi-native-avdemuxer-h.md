# native_avdemuxer.h

## Overview

Declare the interface for parsing audio and video media data.

**Library**: libnative_media_avdemuxer.so

**System capability**: SystemCapability.Multimedia.Media.Spliter

**Since**: 10

**Related module**: [AVDemuxer](capi-avcodec-kit-avdemuxer.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_AVDemuxer](capi-avdemuxer-oh-avdemuxer.md) | OH_AVDemuxer | The struct describes a native object for the OH_AVDemuxer interface. |
| [DRM_MediaKeySystemInfo](capi-avdemuxer-drm-mediakeysysteminfo.md) | DRM_MediaKeySystemInfo | The struct describes a native object for the DRM_MediaKeySystemInfo interface. |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef void (\*DRM_MediaKeySystemInfoCallback)(DRM_MediaKeySystemInfo \*mediaKeySystemInfo)](#drm_mediakeysysteminfocallback) | DRM_MediaKeySystemInfoCallback | Defines a pointer to the callback function for DRM_MediaKeySystemInfo. No demuxer instance is returned. This callback function applies to the scenario where a single demuxer instance is used.<br> You need to call [OH_AVDemuxer_SetMediaKeySystemInfoCallback](capi-native-avdemuxer-h.md#oh_avdemuxer_setmediakeysysteminfocallback) to set the callback function as a callback.(Deprecated) |
| [typedef void (\*Demuxer_MediaKeySystemInfoCallback)(OH_AVDemuxer \*demuxer, DRM_MediaKeySystemInfo \*mediaKeySystemInfo)](#demuxer_mediakeysysteminfocallback) | Demuxer_MediaKeySystemInfoCallback | Defines a pointer to the callback function for [DRM_MediaKeySystemInfo](capi-avdemuxer-drm-mediakeysysteminfo.md). A demuxer instance is returned. This callback function applies to the scenario where multiple demuxer instances are used.<br> You need to call [OH_AVDemuxer_SetDemuxerMediaKeySystemInfoCallback](capi-native-avdemuxer-h.md#oh_avdemuxer_setdemuxermediakeysysteminfocallback) to set the callback function as a callback. This callback function is recommended. |
| [OH_AVDemuxer \*OH_AVDemuxer_CreateWithSource(OH_AVSource \*source)](#oh_avdemuxer_createwithsource) | - | Creates an OH_AVDemuxer instance based on a source instance.<br> For details about how to create, destroy, and use a source instance, see [OH_AVSource](capi-avsource-oh-avsource.md). |
| [OH_AVErrCode OH_AVDemuxer_Destroy(OH_AVDemuxer \*demuxer)](#oh_avdemuxer_destroy) | - | Destroys an OH_AVDemuxer instance and clears internal resources. An instance can be destroyed only once.<br> The destroyed instance cannot be used until it is re-created. You are advised to set the pointer to NULL after the instance is destroyed. |
| [OH_AVErrCode OH_AVDemuxer_SelectTrackByID(OH_AVDemuxer \*demuxer, uint32_t trackIndex)](#oh_avdemuxer_selecttrackbyid) | - | Selects a track from which the demuxer reads sample data.<br> You can select multiple tracks by calling this API multiple times, with a different track index passed in each time.<br> When [OH_AVDemuxer_ReadSample](capi-native-avdemuxer-h.md#oh_avdemuxer_readsample) is called, only the data in the selected track is read. If the same track is selected multiple times, [AV_ERR_OK](capi-native-averrors-h.md#oh_averrcode) is returned and the API call takes effect only once. |
| [OH_AVErrCode OH_AVDemuxer_UnselectTrackByID(OH_AVDemuxer \*demuxer, uint32_t trackIndex)](#oh_avdemuxer_unselecttrackbyid) | - | Deselects a track. The demuxer no longer reads sample data from a track after it is deselected.<br> You can deselect multiple tracks by calling this API multiple times, with a different track index passed in each time. If the same track is deselected multiple times, [AV_ERR_OK](capi-native-averrors-h.md#oh_averrcode) is returned and the API call takes effect only once. |
| [OH_AVErrCode OH_AVDemuxer_ReadSample(OH_AVDemuxer \*demuxer, uint32_t trackIndex, OH_AVMemory \*sample, OH_AVCodecBufferAttr \*info)](#oh_avdemuxer_readsample) | - | Reads the sample and related information from the specified track.<br> You must select a track before reading the sample. After this API is called, the demuxer automatically proceeds to the next frame.(Deprecated) |
| [OH_AVErrCode OH_AVDemuxer_ReadSampleBuffer(OH_AVDemuxer \*demuxer, uint32_t trackIndex, OH_AVBuffer \*sample)](#oh_avdemuxer_readsamplebuffer) | - | Reads the sample and related information from the specified track.<br> You can use [OH_AVDemuxer_SelectTrackByID](capi-native-avdemuxer-h.md#oh_avdemuxer_selecttrackbyid) to select a track before reading the sample. After this API is called, the demuxer automatically proceeds to the next frame. |
| [OH_AVErrCode OH_AVDemuxer_SeekToTime(OH_AVDemuxer \*demuxer, int64_t millisecond, OH_AVSeekMode mode)](#oh_avdemuxer_seektotime) | - | Seeks to the specified time for all the selected tracks based on a seek mode. Before calling this function, call **OH_AVDemuxer_SelectTrackByID** to select a track. |
| [OH_AVErrCode OH_AVDemuxer_SetMediaKeySystemInfoCallback(OH_AVDemuxer \*demuxer, DRM_MediaKeySystemInfoCallback callback)](#oh_avdemuxer_setmediakeysysteminfocallback) | - | Sets a callback for obtaining the media key system information.(Deprecated) |
| [OH_AVErrCode OH_AVDemuxer_SetDemuxerMediaKeySystemInfoCallback(OH_AVDemuxer \*demuxer, Demuxer_MediaKeySystemInfoCallback callback)](#oh_avdemuxer_setdemuxermediakeysysteminfocallback) | - | Sets a callback for obtaining the media key system information. |
| [OH_AVErrCode OH_AVDemuxer_GetMediaKeySystemInfo(OH_AVDemuxer \*demuxer, DRM_MediaKeySystemInfo \*mediaKeySystemInfo)](#oh_avdemuxer_getmediakeysysteminfo) | - | Obtains the media key system information. The media key system information can be obtained only after [Demuxer_MediaKeySystemInfoCallback](capi-native-avdemuxer-h.md#demuxer_mediakeysysteminfocallback) or [DRM_MediaKeySystemInfoCallback](capi-native-avdemuxer-h.md#drm_mediakeysysteminfocallback) is successfully invoked. |

## Function description

### DRM_MediaKeySystemInfoCallback()

```c
typedef void (*DRM_MediaKeySystemInfoCallback)(DRM_MediaKeySystemInfo *mediaKeySystemInfo)
```

**Description**

Defines a pointer to the callback function for DRM_MediaKeySystemInfo. No demuxer instance is returned. This callback function applies to the scenario where a single demuxer instance is used.<br> You need to call [OH_AVDemuxer_SetMediaKeySystemInfoCallback](capi-native-avdemuxer-h.md#oh_avdemuxer_setmediakeysysteminfocallback) to set the callback function as a callback.

<!--Device-typedef void (*DRM_MediaKeySystemInfoCallback)(DRM_MediaKeySystemInfo *mediaKeySystemInfo)--><!--Device-typedef void (*DRM_MediaKeySystemInfoCallback)(DRM_MediaKeySystemInfo *mediaKeySystemInfo)-End-->

**System capability**: SystemCapability.Multimedia.Media.Spliter

**Since**: 11

**Deprecated**: 14

**Replaced by**: Demuxer_MediaKeySystemInfoCallback

### Demuxer_MediaKeySystemInfoCallback()

```c
typedef void (*Demuxer_MediaKeySystemInfoCallback)(OH_AVDemuxer *demuxer, DRM_MediaKeySystemInfo *mediaKeySystemInfo)
```

**Description**

Defines a pointer to the callback function for [DRM_MediaKeySystemInfo](capi-avdemuxer-drm-mediakeysysteminfo.md). A demuxer instance is returned. This callback function applies to the scenario where multiple demuxer instances are used.<br> You need to call [OH_AVDemuxer_SetDemuxerMediaKeySystemInfoCallback](capi-native-avdemuxer-h.md#oh_avdemuxer_setdemuxermediakeysysteminfocallback) to set the callback function as a callback. This callback function is recommended.

<!--Device-typedef void (*Demuxer_MediaKeySystemInfoCallback)(OH_AVDemuxer *demuxer, DRM_MediaKeySystemInfo *mediaKeySystemInfo)--><!--Device-typedef void (*Demuxer_MediaKeySystemInfoCallback)(OH_AVDemuxer *demuxer, DRM_MediaKeySystemInfo *mediaKeySystemInfo)-End-->

**System capability**: SystemCapability.Multimedia.Media.Spliter

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AVDemuxer](capi-avdemuxer-oh-avdemuxer.md) \*demuxer | Player OH_AVDemuxer. |
| [DRM_MediaKeySystemInfo](capi-avdemuxer-drm-mediakeysysteminfo.md) \*mediaKeySystemInfo | DRM information. |

### OH_AVDemuxer_CreateWithSource()

```c
OH_AVDemuxer *OH_AVDemuxer_CreateWithSource(OH_AVSource *source)
```

**Description**

Creates an OH_AVDemuxer instance based on a source instance.<br> For details about how to create, destroy, and use a source instance, see [OH_AVSource](capi-avsource-oh-avsource.md).

<!--Device-OH_AVDemuxer *OH_AVDemuxer_CreateWithSource(OH_AVSource *source)--><!--Device-OH_AVDemuxer *OH_AVDemuxer_CreateWithSource(OH_AVSource *source)-End-->

**System capability**: SystemCapability.Multimedia.Media.Spliter

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AVSource](capi-avsource-oh-avsource.md) \*source | Pointer to an OH_AVSource instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AVDemuxer \*](capi-avdemuxer-oh-avdemuxer.md) | Pointer to an OH_AVDemuxer instance. <br>If the operation fails, NULL is returned. <br>The possible causes of an operation failure are as follows: <br> 1. `source` is a null pointer. <br> 2. `source` is not an OH_AVSource instance. |

### OH_AVDemuxer_Destroy()

```c
OH_AVErrCode OH_AVDemuxer_Destroy(OH_AVDemuxer *demuxer)
```

**Description**

Destroys an OH_AVDemuxer instance and clears internal resources. An instance can be destroyed only once.<br> The destroyed instance cannot be used until it is re-created. You are advised to set the pointer to NULL after the instance is destroyed.

<!--Device-OH_AVErrCode OH_AVDemuxer_Destroy(OH_AVDemuxer *demuxer)--><!--Device-OH_AVErrCode OH_AVDemuxer_Destroy(OH_AVDemuxer *demuxer)-End-->

**System capability**: SystemCapability.Multimedia.Media.Spliter

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AVDemuxer](capi-avdemuxer-oh-avdemuxer.md) \*demuxer | Pointer to an OH_AVDemuxer instance. |

**Returns**:

| Type | Description |
| -- | -- |
| OH_AVErrCode | [AV_ERR_OK](capi-native-averrors-h.md#oh_averrcode): The operation is successful. <br>[AV_ERR_INVALID_VAL](capi-native-averrors-h.md#oh_averrcode): The value of **demuxer** is nullptr or does not point to a demuxer instance. |

### OH_AVDemuxer_SelectTrackByID()

```c
OH_AVErrCode OH_AVDemuxer_SelectTrackByID(OH_AVDemuxer *demuxer, uint32_t trackIndex)
```

**Description**

Selects a track from which the demuxer reads sample data.<br> You can select multiple tracks by calling this API multiple times, with a different track index passed in each time.<br> When [OH_AVDemuxer_ReadSample](capi-native-avdemuxer-h.md#oh_avdemuxer_readsample) is called, only the data in the selected track is read. If the same track is selected multiple times, [AV_ERR_OK](capi-native-averrors-h.md#oh_averrcode) is returned and the API call takes effect only once.

<!--Device-OH_AVErrCode OH_AVDemuxer_SelectTrackByID(OH_AVDemuxer *demuxer, uint32_t trackIndex)--><!--Device-OH_AVErrCode OH_AVDemuxer_SelectTrackByID(OH_AVDemuxer *demuxer, uint32_t trackIndex)-End-->

**System capability**: SystemCapability.Multimedia.Media.Spliter

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AVDemuxer](capi-avdemuxer-oh-avdemuxer.md) \*demuxer | Pointer to an OH_AVDemuxer instance. |
| uint32_t trackIndex | Index of the track. |

**Returns**:

| Type | Description |
| -- | -- |
| OH_AVErrCode | [AV_ERR_OK](capi-native-averrors-h.md#oh_averrcode): The operation is successful. <br>[AV_ERR_INVALID_VAL](capi-native-averrors-h.md#oh_averrcode): <br>1. The value of **demuxer** is nullptr or does not point to a demuxer instance. <br>2. The track index is out of range. <br>3. Track reading is not supported. <br>[AV_ERR_OPERATE_NOT_PERMIT](capi-native-averrors-h.md#oh_averrcode): The demuxer is not correctly initialized. |

### OH_AVDemuxer_UnselectTrackByID()

```c
OH_AVErrCode OH_AVDemuxer_UnselectTrackByID(OH_AVDemuxer *demuxer, uint32_t trackIndex)
```

**Description**

Deselects a track. The demuxer no longer reads sample data from a track after it is deselected.<br> You can deselect multiple tracks by calling this API multiple times, with a different track index passed in each time. If the same track is deselected multiple times, [AV_ERR_OK](capi-native-averrors-h.md#oh_averrcode) is returned and the API call takes effect only once.

<!--Device-OH_AVErrCode OH_AVDemuxer_UnselectTrackByID(OH_AVDemuxer *demuxer, uint32_t trackIndex)--><!--Device-OH_AVErrCode OH_AVDemuxer_UnselectTrackByID(OH_AVDemuxer *demuxer, uint32_t trackIndex)-End-->

**System capability**: SystemCapability.Multimedia.Media.Spliter

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AVDemuxer](capi-avdemuxer-oh-avdemuxer.md) \*demuxer | Pointer to an OH_AVDemuxer instance. |
| uint32_t trackIndex | Index of the track. |

**Returns**:

| Type | Description |
| -- | -- |
| OH_AVErrCode | [AV_ERR_OK](capi-native-averrors-h.md#oh_averrcode): The operation is successful. <br>[AV_ERR_INVALID_VAL](capi-native-averrors-h.md#oh_averrcode): The value of **demuxer** is nullptr or does not point to a demuxer instance. <br>[AV_ERR_OPERATE_NOT_PERMIT](capi-native-averrors-h.md#oh_averrcode): The demuxer is not correctly initialized. |

### OH_AVDemuxer_ReadSample()

```c
OH_AVErrCode OH_AVDemuxer_ReadSample(OH_AVDemuxer *demuxer, uint32_t trackIndex, OH_AVMemory *sample, OH_AVCodecBufferAttr *info)
```

**Description**

Reads the sample and related information from the specified track.<br> You must select a track before reading the sample. After this API is called, the demuxer automatically proceeds to the next frame.

<!--Device-OH_AVErrCode OH_AVDemuxer_ReadSample(OH_AVDemuxer *demuxer, uint32_t trackIndex, OH_AVMemory *sample, OH_AVCodecBufferAttr *info)--><!--Device-OH_AVErrCode OH_AVDemuxer_ReadSample(OH_AVDemuxer *demuxer, uint32_t trackIndex, OH_AVMemory *sample, OH_AVCodecBufferAttr *info)-End-->

**System capability**: SystemCapability.Multimedia.Media.Spliter

**Since**: 10

**Deprecated**: 11

**Replaced by**: OH_AVDemuxer_ReadSampleBuffer

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AVDemuxer](capi-avdemuxer-oh-avdemuxer.md) \*demuxer | Pointer to an OH_AVDemuxer instance. |
| uint32_t trackIndex | Index of the track from which the compressed frame is to be read. |
| OH_AVMemory \*sample | Pointer to the OH_AVMemory instance for storing the compressed frame data. |
| OH_AVCodecBufferAttr \*info | Pointer to the OH_AVCodecBufferAttr instance for storing the compressed frame information. |

**Returns**:

| Type | Description |
| -- | -- |
| OH_AVErrCode | [AV_ERR_OK](capi-native-averrors-h.md#oh_averrcode): The operation is successful. <br>[AV_ERR_INVALID_VAL](capi-native-averrors-h.md#oh_averrcode): <br>1. The value of **demuxer** is nullptr or does not point to a demuxer instance. <br>2. The track index is out of range. <br>3. Track reading is not supported. <br>4. The value of **sample** is null. <br>5. The value of **info** is null. <br>[AV_ERR_OPERATE_NOT_PERMIT](capi-native-averrors-h.md#oh_averrcode): <br>1. The track with the specified index is not selected. <br>2. The demuxer is not correctly initialized. <br>[AV_ERR_NO_MEMORY](capi-native-averrors-h.md#oh_averrcode): The sample capacity is insufficient to store all frame data. <br>[AV_ERR_UNKNOWN](capi-native-averrors-h.md#oh_averrcode): Failed to read or parse the frame from the file. |

### OH_AVDemuxer_ReadSampleBuffer()

```c
OH_AVErrCode OH_AVDemuxer_ReadSampleBuffer(OH_AVDemuxer *demuxer, uint32_t trackIndex, OH_AVBuffer *sample)
```

**Description**

Reads the sample and related information from the specified track.<br> You can use [OH_AVDemuxer_SelectTrackByID](capi-native-avdemuxer-h.md#oh_avdemuxer_selecttrackbyid) to select a track before reading the sample. After this API is called, the demuxer automatically proceeds to the next frame.

<!--Device-OH_AVErrCode OH_AVDemuxer_ReadSampleBuffer(OH_AVDemuxer *demuxer, uint32_t trackIndex, OH_AVBuffer *sample)--><!--Device-OH_AVErrCode OH_AVDemuxer_ReadSampleBuffer(OH_AVDemuxer *demuxer, uint32_t trackIndex, OH_AVBuffer *sample)-End-->

**System capability**: SystemCapability.Multimedia.Media.Spliter

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AVDemuxer](capi-avdemuxer-oh-avdemuxer.md) \*demuxer | Pointer to an OH_AVDemuxer instance. |
| uint32_t trackIndex | Index of the track from which the compressed frame is to be read. |
| OH_AVBuffer \*sample | Pointer to the OH_AVBuffer instance for storing the compressed frame data and related information. |

**Returns**:

| Type | Description |
| -- | -- |
| OH_AVErrCode | [AV_ERR_OK](capi-native-averrors-h.md#oh_averrcode): The operation is successful. <br>[AV_ERR_INVALID_VAL](capi-native-averrors-h.md#oh_averrcode): <br>1. The value of **demuxer** is nullptr or does not point to a demuxer instance. <br>2. The value of **sample** is nullptr. <br>3. The track index is out of range. <br>[AV_ERR_OPERATE_NOT_PERMIT](capi-native-averrors-h.md#oh_averrcode): <br>1. The track with the specified index is not selected. <br>2. The demuxer is not correctly initialized. <br>[AV_ERR_NO_MEMORY](capi-native-averrors-h.md#oh_averrcode): The sample capacity is insufficient to store all frame data. <br>[AV_ERR_UNKNOWN](capi-native-averrors-h.md#oh_averrcode): Failed to read or parse the frame from the file. |

### OH_AVDemuxer_SeekToTime()

```c
OH_AVErrCode OH_AVDemuxer_SeekToTime(OH_AVDemuxer *demuxer, int64_t millisecond, OH_AVSeekMode mode)
```

**Description**

Seeks to the specified time for all the selected tracks based on a seek mode. Before calling this function, call **OH_AVDemuxer_SelectTrackByID** to select a track.

<!--Device-OH_AVErrCode OH_AVDemuxer_SeekToTime(OH_AVDemuxer *demuxer, int64_t millisecond, OH_AVSeekMode mode)--><!--Device-OH_AVErrCode OH_AVDemuxer_SeekToTime(OH_AVDemuxer *demuxer, int64_t millisecond, OH_AVSeekMode mode)-End-->

**System capability**: SystemCapability.Multimedia.Media.Spliter

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AVDemuxer](capi-avdemuxer-oh-avdemuxer.md) \*demuxer | Pointer to an OH_AVDemuxer instance. |
| int64_t millisecond | Time to seek to, in milliseconds. The timestamp is relative to the start position of the file. |
| [OH_AVSeekMode](capi-native-avcodec-base-h.md#oh_avseekmode) mode | Seek mode. |

**Returns**:

| Type | Description |
| -- | -- |
| OH_AVErrCode | [AV_ERR_OK](capi-native-averrors-h.md#oh_averrcode): The operation is successful. <br>[AV_ERR_INVALID_VAL](capi-native-averrors-h.md#oh_averrcode): <br>1. The value of **demuxer** is nullptr or does not point to a demuxer instance. <br>2. The value of **millisecond** is out of range. <br>[AV_ERR_OPERATE_NOT_PERMIT](capi-native-averrors-h.md#oh_averrcode): <br>1. The track with the specified index is not selected. <br>2. The demuxer is not correctly initialized. <br>3. The seek operation cannot be performed on the resource. <br>[AV_ERR_UNKNOWN](capi-native-averrors-h.md#oh_averrcode): <br>1. The seek operation fails. <br>2. **OH_AVSeekMode** is set to **SEEK_MODE_NEXT_SYNC** and there is no I-frame following the specified position. |

### OH_AVDemuxer_SetMediaKeySystemInfoCallback()

```c
OH_AVErrCode OH_AVDemuxer_SetMediaKeySystemInfoCallback(OH_AVDemuxer *demuxer, DRM_MediaKeySystemInfoCallback callback)
```

**Description**

Sets a callback for obtaining the media key system information.

<!--Device-OH_AVErrCode OH_AVDemuxer_SetMediaKeySystemInfoCallback(OH_AVDemuxer *demuxer, DRM_MediaKeySystemInfoCallback callback)--><!--Device-OH_AVErrCode OH_AVDemuxer_SetMediaKeySystemInfoCallback(OH_AVDemuxer *demuxer, DRM_MediaKeySystemInfoCallback callback)-End-->

**System capability**: SystemCapability.Multimedia.Media.Spliter

**Since**: 11

**Deprecated**: 14

**Replaced by**: OH_AVDemuxer_SetDemuxerMediaKeySystemInfoCallback

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AVDemuxer](capi-avdemuxer-oh-avdemuxer.md) \*demuxer | Pointer to an OH_AVDemuxer instance. |
| [DRM_MediaKeySystemInfoCallback](capi-native-avdemuxer-h.md#drm_mediakeysysteminfocallback) callback | Callback function. |

**Returns**:

| Type | Description |
| -- | -- |
| OH_AVErrCode | [AV_ERR_OK](capi-native-averrors-h.md#oh_averrcode): The operation is successful. <br>[AV_ERR_OPERATE_NOT_PERMIT](capi-native-averrors-h.md#oh_averrcode): The demuxer is not correctly initialized. <br>[AV_ERR_INVALID_VAL](capi-native-averrors-h.md#oh_averrcode): The value of **demuxer** is nullptr or does not point to a demuxer instance. |

### OH_AVDemuxer_SetDemuxerMediaKeySystemInfoCallback()

```c
OH_AVErrCode OH_AVDemuxer_SetDemuxerMediaKeySystemInfoCallback(OH_AVDemuxer *demuxer, Demuxer_MediaKeySystemInfoCallback callback)
```

**Description**

Sets a callback for obtaining the media key system information.

<!--Device-OH_AVErrCode OH_AVDemuxer_SetDemuxerMediaKeySystemInfoCallback(OH_AVDemuxer *demuxer, Demuxer_MediaKeySystemInfoCallback callback)--><!--Device-OH_AVErrCode OH_AVDemuxer_SetDemuxerMediaKeySystemInfoCallback(OH_AVDemuxer *demuxer, Demuxer_MediaKeySystemInfoCallback callback)-End-->

**System capability**: SystemCapability.Multimedia.Media.Spliter

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AVDemuxer](capi-avdemuxer-oh-avdemuxer.md) \*demuxer | Pointer to an OH_AVDemuxer instance. |
| [Demuxer_MediaKeySystemInfoCallback](capi-native-avdemuxer-h.md#demuxer_mediakeysysteminfocallback) callback | Callback function. |

**Returns**:

| Type | Description |
| -- | -- |
| OH_AVErrCode | [AV_ERR_OK](capi-native-averrors-h.md#oh_averrcode): The operation is successful. <br>[AV_ERR_OPERATE_NOT_PERMIT](capi-native-averrors-h.md#oh_averrcode): The demuxer is not correctly initialized. <br>[AV_ERR_INVALID_VAL](capi-native-averrors-h.md#oh_averrcode): The value of **demuxer** is nullptr or does not point to a demuxer instance. |

### OH_AVDemuxer_GetMediaKeySystemInfo()

```c
OH_AVErrCode OH_AVDemuxer_GetMediaKeySystemInfo(OH_AVDemuxer *demuxer, DRM_MediaKeySystemInfo *mediaKeySystemInfo)
```

**Description**

Obtains the media key system information. The media key system information can be obtained only after [Demuxer_MediaKeySystemInfoCallback](capi-native-avdemuxer-h.md#demuxer_mediakeysysteminfocallback) or [DRM_MediaKeySystemInfoCallback](capi-native-avdemuxer-h.md#drm_mediakeysysteminfocallback) is successfully invoked.

<!--Device-OH_AVErrCode OH_AVDemuxer_GetMediaKeySystemInfo(OH_AVDemuxer *demuxer, DRM_MediaKeySystemInfo *mediaKeySystemInfo)--><!--Device-OH_AVErrCode OH_AVDemuxer_GetMediaKeySystemInfo(OH_AVDemuxer *demuxer, DRM_MediaKeySystemInfo *mediaKeySystemInfo)-End-->

**System capability**: SystemCapability.Multimedia.Media.Spliter

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AVDemuxer](capi-avdemuxer-oh-avdemuxer.md) \*demuxer | Pointer to an OH_AVDemuxer instance. |
| [DRM_MediaKeySystemInfo](capi-avdemuxer-drm-mediakeysysteminfo.md) \*mediaKeySystemInfo | Pointer to the media key system information. |

**Returns**:

| Type | Description |
| -- | -- |
| OH_AVErrCode | [AV_ERR_OK](capi-native-averrors-h.md#oh_averrcode): The operation is successful. <br>[AV_ERR_OPERATE_NOT_PERMIT](capi-native-averrors-h.md#oh_averrcode): The demuxer engine is not initialized or fails to be initialized. <br>[AV_ERR_INVALID_VAL](capi-native-averrors-h.md#oh_averrcode): <br>1. The value of **demuxer** is nullptr or does not point to a demuxer instance. <br>2. The value of **mediaKeySystemInfo** is nullptr. |


