# native_avmetadata.h
<!--Kit: AVSession Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @gcw_7KSyM10J; @devil_red-->
<!--Designer: @gcw_7KSyM10J-->
<!--Tester: @chenmingxi1_huawei-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=6db95933f92c36be892f64316b822565946ecf49 translatedAt=2026-11-30T13:02:56.445Z pushedAt=2026-12-03T09:02:53.603Z nl=1 -->

## Overview

The file declares the definitions of playback control metadata.

**File to include**: <multimedia/av_session/native_avmetadata.h>

**Library**: libohavsession.so

**System capability**: SystemCapability.Multimedia.AVSession.Core

**Since**: 13

**Related module**: [OHAVSession](capi-ohavsession.md)

## Summary

### Structs

| Name| typedef Keyword| Description|
| -- | -- | -- |
| [OH_AVMetadataBuilderStruct](capi-ohavsession-oh-avmetadatabuilderstruct.md) | OH_AVMetadataBuilder | Defines a struct for the session metadata builder. The builder is used to construct session metadata. |
| [OH_AVMetadataStruct](capi-ohavsession-oh-avmetadatastruct.md) | OH_AVMetadata | Defines a struct for storing media resource metadata. |

### Functions

| Name| Description|
| -- | -- |
| [AVMetadata_Result OH_AVMetadataBuilder_Create(OH_AVMetadataBuilder** builder)](#oh_avmetadatabuilder_create) | Creates a metadata builder.|
| [AVMetadata_Result OH_AVMetadataBuilder_Destroy(OH_AVMetadataBuilder* builder)](#oh_avmetadatabuilder_destroy) | Destroys a metadata builder.|
| [AVMetadata_Result OH_AVMetadataBuilder_SetAssetId(OH_AVMetadataBuilder* builder, const char* assetId)](#oh_avmetadatabuilder_setassetid) | Sets the ID of the media asset. |
| [AVMetadata_Result OH_AVMetadataBuilder_SetTitle(OH_AVMetadataBuilder* builder, const char* title)](#oh_avmetadatabuilder_settitle) | Sets a title for the media asset.|
| [AVMetadata_Result OH_AVMetadataBuilder_SetArtist(OH_AVMetadataBuilder* builder, const char* artist)](#oh_avmetadatabuilder_setartist) | Sets an artist for the media asset.|
| [AVMetadata_Result OH_AVMetadataBuilder_SetAuthor(OH_AVMetadataBuilder* builder, const char* author)](#oh_avmetadatabuilder_setauthor) | Sets an author for the media asset.|
| [AVMetadata_Result OH_AVMetadataBuilder_SetAlbum(OH_AVMetadataBuilder* builder, const char* album)](#oh_avmetadatabuilder_setalbum) | Sets an album name for the media asset.|
| [AVMetadata_Result OH_AVMetadataBuilder_SetWriter(OH_AVMetadataBuilder* builder, const char* writer)](#oh_avmetadatabuilder_setwriter) | Sets a writer for the media asset.|
| [AVMetadata_Result OH_AVMetadataBuilder_SetComposer(OH_AVMetadataBuilder* builder, const char* composer)](#oh_avmetadatabuilder_setcomposer) | Sets a composer for the media asset.|
| [AVMetadata_Result OH_AVMetadataBuilder_SetDuration(OH_AVMetadataBuilder* builder, int64_t duration)](#oh_avmetadatabuilder_setduration) | Sets the playback duration for the media asset.|
| [AVMetadata_Result OH_AVMetadataBuilder_SetMediaImageUri(OH_AVMetadataBuilder* builder, const char* mediaImageUri)](#oh_avmetadatabuilder_setmediaimageuri) | Sets the URI of a media image. |
| [AVMetadata_Result OH_AVMetadataBuilder_SetSubtitle(OH_AVMetadataBuilder* builder, const char* subtitle)](#oh_avmetadatabuilder_setsubtitle) | Sets a subtitle for the media asset.|
| [AVMetadata_Result OH_AVMetadataBuilder_SetDescription(OH_AVMetadataBuilder* builder, const char* description)](#oh_avmetadatabuilder_setdescription) | Sets a description for the media asset.|
| [AVMetadata_Result OH_AVMetadataBuilder_SetLyric(OH_AVMetadataBuilder* builder, const char* lyric)](#oh_avmetadatabuilder_setlyric) | Sets lyrics for the media asset.|
| [AVMetadata_Result OH_AVMetadataBuilder_SetSkipIntervals(OH_AVMetadataBuilder* builder, AVMetadata_SkipIntervals intervals)](#oh_avmetadatabuilder_setskipintervals) | Sets the skip intervals for the media asset.|
| [AVMetadata_Result OH_AVMetadataBuilder_SetDisplayTags(OH_AVMetadataBuilder* builder, int32_t tags)](#oh_avmetadatabuilder_setdisplaytags) | Sets display tags for the media asset.|
| [AVMetadata_Result OH_AVMetadataBuilder_SetFilter(OH_AVMetadataBuilder* builder, uint32_t filter)](#oh_avmetadatabuilder_setfilter) | Sets the supported protocols.|
| [AVMetadata_Result OH_AVMetadataBuilder_GenerateAVMetadata(OH_AVMetadataBuilder* builder, OH_AVMetadata** avMetadata)](#oh_avmetadatabuilder_generateavmetadata) | Generates an **OH_AVMetadata** object.|
| [AVMetadata_Result OH_AVMetadata_Destroy(OH_AVMetadata* avMetadata)](#oh_avmetadata_destroy) | Releases an **OH_AVMetadata** object.|

## Function Description

### OH_AVMetadataBuilder_Create()

```c
AVMetadata_Result OH_AVMetadataBuilder_Create(OH_AVMetadataBuilder** builder)
```

**Description**

Creates a metadata builder.

**Since**: 13

**Parameters**

| Name| Description|
| -- | -- |
| [OH_AVMetadataBuilder](capi-ohavsession-oh-avmetadatabuilderstruct.md)** builder | Pointer to the created builder instance. |

**Returns**

| Type| Description|
| -- | -- |
| [AVMetadata_Result](capi-native-avsession-errors-h.md#avmetadata_result) | **AVMETADATA_SUCCESS**: The function is executed successfully.<br>         **AVMETADATA_ERROR_INVALID_PARAM**: **builder** is nullptr.<br>         **AVMETADATA_ERROR_NO_MEMORY**: The memory is insufficient.|

### OH_AVMetadataBuilder_Destroy()

```c
AVMetadata_Result OH_AVMetadataBuilder_Destroy(OH_AVMetadataBuilder* builder)
```

**Description**

Destroys a metadata builder.

**Since**: 13

**Parameters**

| Name| Description|
| -- | -- |
| [OH_AVMetadataBuilder](capi-ohavsession-oh-avmetadatabuilderstruct.md)* builder | Pointer to an **OH_AVMetadataBuilder** instance.|

**Returns**

| Type| Description|
| -- | -- |
| [AVMetadata_Result](capi-native-avsession-errors-h.md#avmetadata_result) | **AVMETADATA_SUCCESS**: The function is executed successfully.<br> **AVMETADATA_ERROR_INVALID_PARAM**: **builder** is nullptr.|

### OH_AVMetadataBuilder_SetAssetId()

```c
AVMetadata_Result OH_AVMetadataBuilder_SetAssetId(OH_AVMetadataBuilder* builder, const char* assetId)
```

**Description**

Sets the ID of the media asset.

**Since**: 13

**Parameters**

| Name| Description|
| -- | -- |
| [OH_AVMetadataBuilder](capi-ohavsession-oh-avmetadatabuilderstruct.md)* builder | Pointer to an **OH_AVMetadataBuilder** instance.|
| const char* assetId | Asset ID. |

**Returns**

| Type| Description|
| -- | -- |
| [AVMetadata_Result](capi-native-avsession-errors-h.md#avmetadata_result) | **AVMETADATA_SUCCESS**: The function is executed successfully.<br>         **AVMETADATA_ERROR_INVALID_PARAM**:<br>                                       1. **builder** is nullptr.<br>                                       2. **assetId** is a null pointer.|

### OH_AVMetadataBuilder_SetTitle()

```c
AVMetadata_Result OH_AVMetadataBuilder_SetTitle(OH_AVMetadataBuilder* builder, const char* title)
```

**Description**

Sets a title for the media asset.

**Since**: 13

**Parameters**

| Name| Description|
| -- | -- |
| [OH_AVMetadataBuilder](capi-ohavsession-oh-avmetadatabuilderstruct.md)* builder | Pointer to an **OH_AVMetadataBuilder** instance.|
| const char* title | Title.|

**Returns**

| Type| Description|
| -- | -- |
| [AVMetadata_Result](capi-native-avsession-errors-h.md#avmetadata_result) | **AVMETADATA_SUCCESS**: The function is executed successfully.<br>         **AVMETADATA_ERROR_INVALID_PARAM**:<br>                                       1. **builder** is nullptr.<br>                                       2. **title** is nullptr.|

### OH_AVMetadataBuilder_SetArtist()

```c
AVMetadata_Result OH_AVMetadataBuilder_SetArtist(OH_AVMetadataBuilder* builder, const char* artist)
```

**Description**

Sets an artist for the media asset.

**Since**: 13

**Parameters**

| Name| Description|
| -- | -- |
| [OH_AVMetadataBuilder](capi-ohavsession-oh-avmetadatabuilderstruct.md)* builder | Pointer to an **OH_AVMetadataBuilder** instance.|
| const char* artist | Artist of the media asset.|

**Returns**

| Type| Description|
| -- | -- |
| [AVMetadata_Result](capi-native-avsession-errors-h.md#avmetadata_result) | **AVMETADATA_SUCCESS**: The function is executed successfully.<br>         **AVMETADATA_ERROR_INVALID_PARAM**:<br>                                       1. **builder** is nullptr.<br>                                       2. **artist** is nullptr.|

### OH_AVMetadataBuilder_SetAuthor()

```c
AVMetadata_Result OH_AVMetadataBuilder_SetAuthor(OH_AVMetadataBuilder* builder, const char* author)
```

**Description**

Sets an author for the media asset.

**Since**: 13

**Parameters**

| Name| Description|
| -- | -- |
| [OH_AVMetadataBuilder](capi-ohavsession-oh-avmetadatabuilderstruct.md)* builder | Pointer to an **OH_AVMetadataBuilder** instance.|
| const char* author | Author.|

**Returns**

| Type| Description|
| -- | -- |
| [AVMetadata_Result](capi-native-avsession-errors-h.md#avmetadata_result) | **AVMETADATA_SUCCESS**: The function is executed successfully.<br>         **AVMETADATA_ERROR_INVALID_PARAM**:<br>                                       1. **builder** is nullptr.<br>                                       2. **author** is nullptr.|

### OH_AVMetadataBuilder_SetAlbum()

```c
AVMetadata_Result OH_AVMetadataBuilder_SetAlbum(OH_AVMetadataBuilder* builder, const char* album)
```

**Description**

Sets an album name for the media asset.

**Since**: 13

**Parameters**

| Name| Description|
| -- | -- |
| [OH_AVMetadataBuilder](capi-ohavsession-oh-avmetadatabuilderstruct.md)* builder | Pointer to an **OH_AVMetadataBuilder** instance.|
| const char* album | Album name.|

**Returns**

| Type| Description|
| -- | -- |
| [AVMetadata_Result](capi-native-avsession-errors-h.md#avmetadata_result) | **AVMETADATA_SUCCESS**: The function is executed successfully.<br>         **AVMETADATA_ERROR_INVALID_PARAM**:<br>                                       1. **builder** is nullptr.<br>                                       2. **album** is nullptr.|

### OH_AVMetadataBuilder_SetWriter()

```c
AVMetadata_Result OH_AVMetadataBuilder_SetWriter(OH_AVMetadataBuilder* builder, const char* writer)
```

**Description**

Sets a writer for the media asset.

**Since**: 13

**Parameters**

| Name| Description|
| -- | -- |
| [OH_AVMetadataBuilder](capi-ohavsession-oh-avmetadatabuilderstruct.md)* builder | Pointer to an **OH_AVMetadataBuilder** instance.|
| const char* writer | Writer.|

**Returns**

| Type| Description|
| -- | -- |
| [AVMetadata_Result](capi-native-avsession-errors-h.md#avmetadata_result) | **AVMETADATA_SUCCESS**: The function is executed successfully.<br>         **AVMETADATA_ERROR_INVALID_PARAM**:<br>                                       1. **builder** is nullptr.<br>                                       2. **writer** is nullptr.|

### OH_AVMetadataBuilder_SetComposer()

```c
AVMetadata_Result OH_AVMetadataBuilder_SetComposer(OH_AVMetadataBuilder* builder, const char* composer)
```

**Description**

Sets a composer for the media asset.

**Since**: 13

**Parameters**

| Name| Description|
| -- | -- |
| [OH_AVMetadataBuilder](capi-ohavsession-oh-avmetadatabuilderstruct.md)* builder | Pointer to an **OH_AVMetadataBuilder** instance.|
| const char* composer | Composer.|

**Returns**

| Type| Description|
| -- | -- |
| [AVMetadata_Result](capi-native-avsession-errors-h.md#avmetadata_result) | **AVMETADATA_SUCCESS**: The function is executed successfully.<br>         **AVMETADATA_ERROR_INVALID_PARAM**:<br>                                       1. **builder** is nullptr.<br>                                       2. **composer** is nullptr.|

### OH_AVMetadataBuilder_SetDuration()

```c
AVMetadata_Result OH_AVMetadataBuilder_SetDuration(OH_AVMetadataBuilder* builder, int64_t duration)
```

**Description**

Sets the playback duration for the media asset.

**Since**: 13

**Parameters**

| Name| Description|
| -- | -- |
| [OH_AVMetadataBuilder](capi-ohavsession-oh-avmetadatabuilderstruct.md)* builder | Pointer to an **OH_AVMetadataBuilder** instance.|
| int64_t duration | Playback duration, in ms.|

**Returns**

| Type| Description|
| -- | -- |
| [AVMetadata_Result](capi-native-avsession-errors-h.md#avmetadata_result) | **AVMETADATA_SUCCESS**: The function is executed successfully.<br>         **AVMETADATA_ERROR_INVALID_PARAM**: **builder** is nullptr.|

### OH_AVMetadataBuilder_SetMediaImageUri()

```c
AVMetadata_Result OH_AVMetadataBuilder_SetMediaImageUri(OH_AVMetadataBuilder* builder, const char* mediaImageUri)
```

**Description**

Sets the URI of a media image.

**Since**: 13

**Parameters**

| Name| Description|
| -- | -- |
| [OH_AVMetadataBuilder](capi-ohavsession-oh-avmetadatabuilderstruct.md)* builder | Pointer to an **OH_AVMetadataBuilder** instance.|
| const char* mediaImageUri | URI of a media image. |

**Returns**

| Type| Description|
| -- | -- |
| [AVMetadata_Result](capi-native-avsession-errors-h.md#avmetadata_result) | **AVMETADATA_SUCCESS**: The function is executed successfully.<br>         **AVMETADATA_ERROR_INVALID_PARAM**:<br>                                       1. **builder** is nullptr.<br>                                       2. **mediaImageUri** is nullptr.|

### OH_AVMetadataBuilder_SetSubtitle()

```c
AVMetadata_Result OH_AVMetadataBuilder_SetSubtitle(OH_AVMetadataBuilder* builder, const char* subtitle)
```

**Description**

Sets a subtitle for the media asset.

**Since**: 13

**Parameters**

| Name| Description|
| -- | -- |
| [OH_AVMetadataBuilder](capi-ohavsession-oh-avmetadatabuilderstruct.md)* builder | Pointer to an **OH_AVMetadataBuilder** instance.|
| const char* subtitle | Subtitle.|

**Returns**

| Type| Description|
| -- | -- |
| [AVMetadata_Result](capi-native-avsession-errors-h.md#avmetadata_result) | **AVMETADATA_SUCCESS**: The function is executed successfully.<br>         **AVMETADATA_ERROR_INVALID_PARAM**:<br>                                       1. **builder** is nullptr.<br>                                       2. **subtitle** is nullptr.|

### OH_AVMetadataBuilder_SetDescription()

```c
AVMetadata_Result OH_AVMetadataBuilder_SetDescription(OH_AVMetadataBuilder* builder, const char* description)
```

**Description**

Sets a description for the media asset.

**Since**: 13

**Parameters**

| Name| Description|
| -- | -- |
| [OH_AVMetadataBuilder](capi-ohavsession-oh-avmetadatabuilderstruct.md)* builder | Pointer to an **OH_AVMetadataBuilder** instance.|
| const char* description | Description.|

**Returns**

| Type| Description|
| -- | -- |
| [AVMetadata_Result](capi-native-avsession-errors-h.md#avmetadata_result) | **AVMETADATA_SUCCESS**: The function is executed successfully.<br>         **AVMETADATA_ERROR_INVALID_PARAM**:<br>                                       1. **builder** is nullptr.<br>                                       2. **description** is nullptr.|

### OH_AVMetadataBuilder_SetLyric()

```c
AVMetadata_Result OH_AVMetadataBuilder_SetLyric(OH_AVMetadataBuilder* builder, const char* lyric)
```

**Description**

Sets lyrics for the media asset.

**Since**: 13

**Parameters**

| Name| Description|
| -- | -- |
| [OH_AVMetadataBuilder](capi-ohavsession-oh-avmetadatabuilderstruct.md)* builder | Pointer to an **OH_AVMetadataBuilder** instance.|
| const char* lyric | Pointer to the lyrics in the LRC format.|

**Returns**

| Type| Description|
| -- | -- |
| [AVMetadata_Result](capi-native-avsession-errors-h.md#avmetadata_result) | **AVMETADATA_SUCCESS**: The function is executed successfully.<br>         **AVMETADATA_ERROR_INVALID_PARAM**:<br>                                       1. **builder** is nullptr.<br>                                       2. **lyric** is nullptr.|

### OH_AVMetadataBuilder_SetSkipIntervals()

```c
AVMetadata_Result OH_AVMetadataBuilder_SetSkipIntervals(OH_AVMetadataBuilder* builder, AVMetadata_SkipIntervals intervals)
```

**Description**

Sets the skip intervals for the media asset.

**Since**: 13

**Parameters**

| Name| Description|
| -- | -- |
| [OH_AVMetadataBuilder](capi-ohavsession-oh-avmetadatabuilderstruct.md)* builder | Pointer to an **OH_AVMetadataBuilder** instance.|
| [AVMetadata_SkipIntervals](capi-native-avsession-base-h.md#avmetadata_skipintervals) intervals | Skip intervals.|

**Returns**

| Type| Description|
| -- | -- |
| [AVMetadata_Result](capi-native-avsession-errors-h.md#avmetadata_result) | **AVMETADATA_SUCCESS**: The function is executed successfully.<br>         **AVMETADATA_ERROR_INVALID_PARAM**:<br>                                       1. **builder** is nullptr.<br>                                       2. **intervals** is a null pointer.|

### OH_AVMetadataBuilder_SetDisplayTags()

```c
AVMetadata_Result OH_AVMetadataBuilder_SetDisplayTags(OH_AVMetadataBuilder* builder, int32_t tags)
```

**Description**

Sets display tags for the media asset.

**Since**: 13

**Parameters**

| Name| Description|
| -- | -- |
| [OH_AVMetadataBuilder](capi-ohavsession-oh-avmetadatabuilderstruct.md)* builder | Pointer to an **OH_AVMetadataBuilder** instance.|
| int32_t tags | Display tags of the media asset to be displayed on the media controller. For details, see the definition in [AVMetadata_DisplayTag](capi-native-avsession-base-h.md#avmetadata_displaytag). |

**Returns**

| Type| Description|
| -- | -- |
| [AVMetadata_Result](capi-native-avsession-errors-h.md#avmetadata_result) | **AVMETADATA_SUCCESS**: The function is executed successfully.<br>         **AVMETADATA_ERROR_INVALID_PARAM**: **builder** is nullptr.|

### OH_AVMetadataBuilder_SetFilter()

```c
AVMetadata_Result OH_AVMetadataBuilder_SetFilter(OH_AVMetadataBuilder* builder, uint32_t filter)
```

**Description**

Sets the supported protocols.

**Since:** 23

**Parameters**

| Name| Description|
| -- | -- |
| [OH_AVMetadataBuilder](capi-ohavsession-oh-avmetadatabuilderstruct.md)* builder | Pointer to an **OH_AVMetadataBuilder** instance.|
| uint32_t filter | Protocol supported by the session. If this parameter is not set, [AVSession_ProtocolType](capi-native-avsession-base-h.md#avsession_protocoltype).TYPE_CAST_PLUS_STREAM is used by default.|

**Returns**

| Type| Description|
| -- | -- |
| [AVMetadata_Result](capi-native-avsession-errors-h.md#avmetadata_result) | **AVMETADATA_SUCCESS**: The function is executed successfully.<br>         **AVMETADATA_ERROR_INVALID_PARAM**:<br>                                       1. **builder** is nullptr.<br>                                       2. The **filter** parameter is invalid.|

### OH_AVMetadataBuilder_GenerateAVMetadata()

```c
AVMetadata_Result OH_AVMetadataBuilder_GenerateAVMetadata(OH_AVMetadataBuilder* builder, OH_AVMetadata** avMetadata)
```

**Description**

Generates an **OH_AVMetadata** object.

**Since**: 13

**Parameters**

| Name| Description|
| -- | -- |
| [OH_AVMetadataBuilder](capi-ohavsession-oh-avmetadatabuilderstruct.md)* builder | Pointer to an **OH_AVMetadataBuilder** instance.|
| [OH_AVMetadata](capi-ohavsession-oh-avmetadatastruct.md)** avMetadata | Pointer to the **OH_AVMetadata** object, which is used to receive the generated metadata object. |

**Returns**

| Type| Description|
| -- | -- |
| [AVMetadata_Result](capi-native-avsession-errors-h.md#avmetadata_result) | **AVMETADATA_SUCCESS**: The function is executed successfully.<br>         **AVMETADATA_ERROR_NO_MEMORY**: The memory is insufficient.<br>         **AVMETADATA_ERROR_INVALID_PARAM**:<br>                                       1. **builder** is nullptr.<br>                                       2. **avMetadata** is nullptr.|

### OH_AVMetadata_Destroy()

```c
AVMetadata_Result OH_AVMetadata_Destroy(OH_AVMetadata* avMetadata)
```

**Description**

Releases an **OH_AVMetadata** object.

**Since**: 13

**Parameters**

| Name| Description|
| -- | -- |
| [OH_AVMetadata](capi-ohavsession-oh-avmetadatastruct.md)* avMetadata | Pointer to the metadata instance. |

**Returns**

| Type| Description|
| -- | -- |
| [AVMetadata_Result](capi-native-avsession-errors-h.md#avmetadata_result) | **AVMETADATA_SUCCESS**: The function is executed successfully.<br>         **AVMETADATA_ERROR_INVALID_PARAM**: **avMetadata** is nullptr.|


