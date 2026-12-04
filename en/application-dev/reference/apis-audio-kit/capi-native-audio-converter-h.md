# native_audio_converter.h
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @xxngwang-->
<!--Designer: @jay-liusong-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=b648fd48b232031d772a88f1ea63d8936b3476e4 translatedAt=2026-11-30T12:44:22.115Z pushedAt=2026-12-03T07:36:43.499Z nl=1 -->

## Overview

This file declares the underlying data structures for input and output audio formats and the definitions of format conversion APIs.

**File to include**: <ohaudiosuite/native_audio_converter.h>

**Library**: libohaudiosuite.so

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**Related module**:  [OHAudioSuite](capi-ohaudiosuite.md)

## Summary

### Structs

| Name| typedef Keyword| Description|
| -- | -- | -- |
| [OH_AudioConverter_Format](capi-audioconverter-oh-audioconverter-format.md) | OH_AudioConverter_Format | Defines the data structure of the audio converter, which is used to describe the audio format.|
| [OH_AudioConverterStruct](capi-audioconverter-oh-audioconverterstruct.md) | OH_AudioConverter | Declares an audio format converter.<br> The handle of the audio format converter is used to perform functions related to it. |
|<!--DelRow--> [OH_AudioSuite_ConverterFormatEx](capi-ohaudiosuite-oh-audiosuite-converterformatex-sys.md) | OH_AudioSuite_ConverterFormatEx | Defines a struct for the extended audio converter format information.<br>**System API:** This API is a system API. |
|<!--DelRow--> [OH_AudioSuite_ConverterInputInfo](capi-ohaudiosuite-oh-audiosuite-converterinputinfo-sys.md) | OH_AudioSuite_ConverterInputInfo | Defines a struct for the input data of the audio converter.<br>**System API:** This API is a system API. |
|<!--DelRow--> [OH_AudioSuite_ConverterOutputInfo](capi-ohaudiosuite-oh-audiosuite-converteroutputinfo-sys.md) | OH_AudioSuite_ConverterOutputInfo | Defines a struct for the output data of the audio converter.<br>**System API:** This API is a system API. |

### Enums

| Name| typedef Keyword| Description|
| -- | -- | -- |
| [OH_AudioConverter_Result](#oh_audioconverter_result) | OH_AudioConverter_Result | Enumerates the return results of function execution.|
| [OH_AudioConverter_InputStatus](#oh_audioconverter_inputstatus) | OH_AudioConverter_InputStatus | Enumerates the statuses of input audio data provided by the [OH_AudioConverter_RequestDataCallback](capi-native-audio-converter-h.md#oh_audioconverter_requestdatacallback) callback function. The converter uses the statuses to determine how to handle subsequent conversion logic, for example, continuing data extraction, or pausing or clearing cache data.<br> Note: Even if the callback returns **AUDIOCONVERTER_INPUT_DATA_FINISHED**, you must repeatedly call **OH_AudioConverter_Process** until [OH_AudioConverter_Process](capi-native-audio-converter-h.md#oh_audioconverter_process) returns **AUDIOCONVERTER_SUCCESS** and **outputSize** is **0** (indicating that all cache data has been processed).|

### Function

| Name| typedef Keyword| Description|
| -- | -- | -- |
| [OH_AudioConverter_Result OH_AudioConverter_Create(const OH_AudioConverter_Format* inputFormat, const OH_AudioConverter_Format* outputFormat, OH_AudioConverter** converter)](#oh_audioconverter_create) | - | Creates an audio converter.|
| [void OH_AudioConverter_Destroy(OH_AudioConverter* converter)](#oh_audioconverter_destroy) | - | Destroys an audio converter.|
| [typedef int32_t (\*OH_AudioConverter_RequestDataCallback)(void* userData, const void** outInputData, OH_AudioConverter_InputStatus* outStatus)](#oh_audioconverter_requestdatacallback) | OH_AudioConverter_RequestDataCallback | Defines a data request callback function. An audio converter calls this callback function to proactively request input audio data during the [OH_AudioConverter_Process](capi-native-audio-converter-h.md#oh_audioconverter_process) call.<br> The caller must fill in the output parameters (**outInputData** and **outStatus**) and return the size of the data read through the callback function.<br> The maximum data size returned by a single callback is 400 KB.<br> The memory to which **outInputData** points must remain valid until **OH_AudioConverter_Process** returns a message indicating that the processing is complete. |
| [OH_AudioConverter_Result OH_AudioConverter_SetInputCallback(OH_AudioConverter* converter, OH_AudioConverter_RequestDataCallback callback, void* userData)](#oh_audioconverter_setinputcallback) | - | Sets the data request callback function for a converter. This function binds the audio converter's input data callback function. The callback function is called by [OH_AudioConverter_Process](capi-native-audio-converter-h.md#oh_audioconverter_process) to obtain the input audio data for processing.|
| [OH_AudioConverter_Result OH_AudioConverter_Process(OH_AudioConverter* converter, void* outputData, int32_t outputCapacity, int32_t* outputSize)](#oh_audioconverter_process) | - | Executes audio format conversion. This function converts the input audio to the target format. Note that this function must be called after [OH_AudioConverter_SetInputCallback](capi-native-audio-converter-h.md#oh_audioconverter_setinputcallback), and the output buffer to which the final conversion result is written must be allocated and managed by the caller.|
|<!--DelRow--> [OH_AudioConverter_Result OH_AudioSuite_ConverterCreateEx(const OH_AudioSuite_ConverterFormatEx *inputFormat, const OH_AudioSuite_ConverterFormatEx *outputFormat, OH_AudioConverter **outOwnedConverter)](#oh_audiosuite_convertercreateex) | - | Creates an audio converter that supports extended formats.<br>**System API:** This API is a system API. |
|<!--DelRow--> [OH_AudioConverter_Result OH_AudioSuite_ConverterGetMinInOutSizes(OH_AudioConverter *converter, uint32_t *inputMinSize, uint32_t *outputMinSize)](#oh_audiosuite_convertergetmininoutsizes) | - | Calculates the minimum input data size that ensures the output is an integer number and the corresponding output data size.<br> The minimum data size is jointly determined by the input and output formats set when the converter is created, and is related to the sampling rate, the number of channels, and bit depth.<br>**System API:** This API is a system API. |
|<!--DelRow--> [OH_AudioConverter_Result OH_AudioSuite_ConverterDirectProcess(OH_AudioConverter *converter, const OH_AudioSuite_ConverterInputInfo *inData, OH_AudioSuite_ConverterOutputInfo *outData)](#oh_audiosuite_converterdirectprocess) | - | Performs audio format conversion, with the input data passed directly by the caller.<br> This API processes the input data passed directly by the caller, and supports up to 1000 milliseconds of input audio data per call. The same converter instance cannot set a callback using [OH_AudioConverter_SetInputCallback](capi-native-audio-converter-h.md#oh_audioconverter_setinputcallback) and pass in incoming data using this API at the same time. Only one operation is allowed. When the input and output sampling rates are different, silence data is padded before the output data on the first call and on the first call after each call of [OH_AudioSuite_ConverterFlush()](#oh_audiosuite_converterflush). No padding is required when the sample rates are the same. The size of silence data to pad can be obtained through [OH_AudioSuite_ConverterGetDelaySize()](#oh_audiosuite_convertergetdelaysize).<br>**System API:** This API is a system API. |
|<!--DelRow--> [OH_AudioConverter_Result OH_AudioSuite_ConverterGetDelaySize(OH_AudioConverter *converter, uint32_t *delaySize)](#oh_audiosuite_convertergetdelaysize) | - | Obtains the size of silence data padded before the first output data during sampling rate conversion.<br> This API needs to be called after [OH_AudioSuite_ConverterDirectProcess()](#oh_audiosuite_converterdirectprocess) generates silence data for padding. After [OH_AudioSuite_ConverterFlush()](#oh_audiosuite_converterflush) is called, silence data will be regenerated for padding. **0** is returned when the sample rates are the same.<br>**System API:** This API is a system API. |
|<!--DelRow--> [OH_AudioConverter_Result OH_AudioSuite_ConverterFlush(OH_AudioConverter *converter)](#oh_audiosuite_converterflush) | - | Flushes the internal cache and processing state of the audio converter.<br> When the audio data is discontinuous (for example, in fast-forward or rewind scenarios), or when a new audio stream needs to be started before the processing of an audio stream ends, call this API to flush the internal cache and processing state of the converter and restore the converter to its initial state. After the call, the converter can continue to receive new audio data for conversion, with no need to destroy and recreate it.<br>**System API:** This API is a system API. |

## Enum Description

### OH_AudioConverter_Result

```c
enum OH_AudioConverter_Result
```

**Description**

Enumerates the return results of function execution.

**Since**: 26.0.0

| Enum Item| Description|
| -- | -- |
| AUDIOCONVERTER_SUCCESS = 0 |  The function is successfully called.<br>**Since**: 26.0.0|
| AUDIOCONVERTER_ERROR_INVALID_PARAM = 1 |  The function input parameter is invalid. For example, the input format converter pointer is nullptr.<br>**Since**: 26.0.0|
| AUDIOCONVERTER_ERROR_UNSUPPORTED_FORMAT = 2 |  Unsupported audio format, for example, unsupported encoding type or sampling format.<br>**Since**: 26.0.0|
| AUDIOCONVERTER_ERROR_SYSTEM = 3 |  A system error occurs. For example, a destroyed format converter is used to perform format conversion.<br>**Since**: 26.0.0|
| AUDIOCONVERTER_ERROR_MEMORY_ALLOC_FAILED = 4 |  Memory allocation failed. For example, the memory of the internal output data buffer fails to be allocated.<br>**Since**: 26.0.0|
| AUDIOCONVERTER_ERROR_BUFFER_TOO_SMALL = 5 |  Insufficient output buffer capacity. For example, the configured capacity for storing output data is insufficient to store one frame of output data.<br>**Since**: 26.0.0|
| AUDIOCONVERTER_ERROR_NOT_INITIALIZED = 6 |  The audio converter instance is not initialized. For example, the format conversion function is directly executed without creating a format converter.<br>**Since**: 26.0.0|
| AUDIOCONVERTER_ERROR_CALLBACK_INVALID = 7 |  Invalid input callback function. For example, the amount of data returned by the input callback function is less than 0 or greater than the maximum value of 400 KB.<br>**Since**: 26.0.0|
| AUDIOCONVERTER_ERROR_CALLBACK_NOT_SET = 8 |  The callback function is not set. For example, the input callback function pointer is nullptr.<br>**Since**: 26.0.0|
| AUDIOCONVERTER_ERROR_NOT_SYSTEM_APP = 202 |  Permission verification failed. A non-system application calls a system API.<br>**Since:** 26.1.0 |
| AUDIOCONVERTER_ERROR_UNSUPPORTED_OPERATION = 6800104 |  The operation is not supported. For example, audio is processed by passing data directly after the input callback has been set.<br>**Since:** 26.1.0 |

### OH_AudioConverter_InputStatus

```c
enum OH_AudioConverter_InputStatus
```

**Description**

Enumerates the statuses of input audio data provided by the [OH_AudioConverter_RequestDataCallback](capi-native-audio-converter-h.md#oh_audioconverter_requestdatacallback) callback function. The converter uses the statuses to determine how to handle subsequent conversion logic, for example, continuing data extraction, or pausing or clearing cache data.<br> Note: Even if the callback returns **AUDIOCONVERTER_INPUT_DATA_FINISHED**, you must repeatedly call **OH_AudioConverter_Process** until [OH_AudioConverter_Process](capi-native-audio-converter-h.md#oh_audioconverter_process) returns **AUDIOCONVERTER_SUCCESS** and **outputSize** is **0** (indicating that all cache data has been processed).

**Since**: 26.0.0

| Enum Item| Description|
| -- | -- |
| AUDIOCONVERTER_INPUT_HAVE_DATA = 1 | The provided input data is valid.|
| AUDIOCONVERTER_INPUT_NO_AVAILABLE_DATA = 2 | No input data is available temporarily.|
| AUDIOCONVERTER_INPUT_DATA_FINISHED = 3 | The input data stream is complete.|


## Function Description

### OH_AudioConverter_Create()

```c
OH_AudioConverter_Result OH_AudioConverter_Create(const OH_AudioConverter_Format* inputFormat, const OH_AudioConverter_Format* outputFormat, OH_AudioConverter** converter)
```

**Description**

Creates an audio converter.

> **NOTE** 
>
> - The converter instance created by this function must be explicitly destroyed using [OH_AudioConverter_Destroy](capi-native-audio-converter-h.md#oh_audioconverter_destroy).
> - Supported audio formats (applicable to input/output):
> Pulse code modulation (PCM) audio format
> - Supported sampling rates: 8,000 Hz, 11,025 Hz, 12,000 Hz, 16,000 Hz, 22,050 Hz, 24,000 Hz, 32,000 Hz, 44,100 Hz, 48,000 Hz,
> 64,000 Hz, 88,200 Hz, 96,000 Hz, 176,400 Hz, and 192,000 Hz.
> - Supported channel layouts: CH_LAYOUT_MONO, CH_LAYOUT_STEREO, CH_LAYOUT_STEREO_DOWNMIX,
> CH_LAYOUT_2POINT1, CH_LAYOUT_3POINT0, CH_LAYOUT_SURROUND, CH_LAYOUT_3POINT1, CH_LAYOUT_4POINT0, CH_LAYOUT_QUAD_SIDE,
> CH_LAYOUT_QUAD, CH_LAYOUT_2POINT0POINT2, CH_LAYOUT_4POINT1, CH_LAYOUT_5POINT0, CH_LAYOUT_5POINT0_BACK,
> CH_LAYOUT_2POINT1POINT2, CH_LAYOUT_3POINT0POINT2, CH_LAYOUT_5POINT1, CH_LAYOUT_5POINT1_BACK, CH_LAYOUT_6POINT0,
> CH_LAYOUT_3POINT1POINT2, CH_LAYOUT_6POINT0_FRONT, CH_LAYOUT_HEXAGONAL, CH_LAYOUT_6POINT1, CH_LAYOUT_6POINT1_BACK,
> CH_LAYOUT_6POINT1_FRONT, CH_LAYOUT_7POINT0, CH_LAYOUT_7POINT0_FRONT, CH_LAYOUT_7POINT1, CH_LAYOUT_OCTAGONAL,
> CH_LAYOUT_5POINT1POINT2, CH_LAYOUT_7POINT1_WIDE, and CH_LAYOUT_7POINT1_WIDE_BACK.
> - Supported sampling formats (bit depth): SAMPLE_U8 (8-bit unsigned PCM),
> SAMPLE_S16LE (16-bit little-endian short PCM), SAMPLE_S24LE (24-bit little-endian short PCM),
> SAMPLE_S32LE (32-bit little-endian short PCM), and SAMPLE_F32LE (32-bit little-endian float PCM)

**Since**: 26.0.0

**Parameters**

| Name| Description|
| --- | --- |
| const [OH_AudioConverter_Format](capi-audioconverter-oh-audioconverter-format.md)* inputFormat | Pointer to the input audio format.|
| const [OH_AudioConverter_Format](capi-audioconverter-oh-audioconverter-format.md)* outputFormat | Pointer to the output audio format.|
| [OH_AudioConverter](capi-audioconverter-oh-audioconverterstruct.md)** converter | Pointer to an available audio converter.|

**Returns**

| Type| Description|
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | **AUDIOCONVERTER_SUCCESS**: The audio format converter is successfully created, and subsequent operations can proceed normally.<br>         **AUDIOCONVERTER_ERROR_INVALID_PARAM**: The input parameter is invalid. Check whether the passed-in audio format converter pointer is not nullptr.<br>         **AUDIOCONVERTER_ERROR_UNSUPPORTED_FORMAT**: The audio input/output format combination is not supported. The input/output format is out of the allowed range. Verify the configured audio formats.<br>          **AUDIOCONVERTER_ERROR_MEMORY_ALLOC_FAILED**: Buffer allocation failed when creating the audio format converter.<br>          **AUDIOCONVERTER_ERROR_SYSTEM**: A system error occurred. Check whether a destroyed audio format converter is used to perform format conversion. |

### OH_AudioConverter_Destroy()

```c
void OH_AudioConverter_Destroy(OH_AudioConverter* converter)
```

**Description**

Destroys an audio converter.

**Since**: 26.0.0

**Parameters**

| Name| Description|
| -- | -- |
| [OH_AudioConverter](capi-audioconverter-oh-audioconverterstruct.md)* converter | Audio converter created by the [OH_AudioConverter_Create](capi-native-audio-converter-h.md#oh_audioconverter_create) function.|

### OH_AudioConverter_RequestDataCallback()

```c
typedef int32_t (*OH_AudioConverter_RequestDataCallback)(void* userData, const void** outInputData, OH_AudioConverter_InputStatus* outStatus
)
```

**Description**

Defines a data request callback function. An audio converter calls this callback function to proactively request input audio data during the [OH_AudioConverter_Process](capi-native-audio-converter-h.md#oh_audioconverter_process) call.<br> The caller must fill in the output parameters (**outInputData** and **outStatus**) and return the size of the data read through the callback function.<br> The maximum data size returned by a single callback is 400 KB.<br> The memory to which **outInputData** points must remain valid until **OH_AudioConverter_Process** returns a message indicating that the processing is complete.

**Since**: 26.0.0

**Parameters**

| Name| Description|
| -- | -- |
| void\* userData | Pointer to the user-defined data passed to the callback function.|
| const void\*\* outInputData | Pointer to the input audio data buffer set by the callback function. |
| [OH_AudioConverter_InputStatus](capi-native-audio-converter-h.md#oh_audioconverter_inputstatus)\* outStatus | Pointer to the input data status to be sent to the converter, which is set by the callback function.|

**Returns**

| Type| Description|
| -- | -- |
| int32_t | Size of the valid input data pointed to by the **outInputData** pointer.|

### OH_AudioConverter_SetInputCallback()

```c
OH_AudioConverter_Result OH_AudioConverter_SetInputCallback(OH_AudioConverter* converter, OH_AudioConverter_RequestDataCallback callback, void* userData
)
```

**Description**

Sets the data request callback function for a converter. This function binds the audio converter's input data callback function. The callback function is called by [OH_AudioConverter_Process](capi-native-audio-converter-h.md#oh_audioconverter_process) to obtain the input audio data for processing.

**Since**: 26.0.0

**Parameters**

| Name| Description|
| -- | -- |
| [OH_AudioConverter](capi-audioconverter-oh-audioconverterstruct.md)* converter | Audio converter created by the [OH_AudioConverter_Create](capi-native-audio-converter-h.md#oh_audioconverter_create) function.|
| [OH_AudioConverter_RequestDataCallback](capi-native-audio-converter-h.md#oh_audioconverter_requestdatacallback) callback | Callback function used to write audio data. |
| void* userData | Pointer to the application data structure that will be passed to the callback function. |

**Returns**

| Type| Description|
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | **AUDIOCONVERTER_SUCCESS**: The input callback function is set successfully, and subsequent processes can proceed normally.<br>         **AUDIOCONVERTER_ERROR_INVALID_PARAM**: The input parameter is invalid. Check whether the passed-in audio format converter pointer is not nullptr.<br>         **AUDIOCONVERTER_ERROR_NOT_INITIALIZED**: The audio format converter is not initialized. Check whether the current audio format converter is valid.<br>         **AUDIOCONVERTER_ERROR_CALLBACK_INVALID**: The callback function is invalid. Check whether the data size returned by the input callback function is within the allowed range.<br>         **AUDIOCONVERTER_ERROR_CALLBACK_NOT_SET**: The callback function is not set. Check whether the callback function pointer is not null.<br>         **AUDIOCONVERTER_ERROR_SYSTEM**: A system error occurred. Check whether a destroyed audio format converter is used to perform format conversion.<br>         **AUDIOCONVERTER_ERROR_UNSUPPORTED_OPERATION**: The current process does not support setting the callback. **Since:** 26.1.0. |

### OH_AudioConverter_Process()

```c
OH_AudioConverter_Result OH_AudioConverter_Process(OH_AudioConverter* converter, void* outputData, int32_t outputCapacity, int32_t* outputSize
)
```

**Description**

Executes audio format conversion. This function converts the input audio to the target format. Note that this function must be called after [OH_AudioConverter_SetInputCallback](capi-native-audio-converter-h.md#oh_audioconverter_setinputcallback), and the output buffer to which the final conversion result is written must be allocated and managed by the caller.

**Since**: 26.0.0

**Parameters**

| Name| Description|
| -- | -- |
| [OH_AudioConverter](capi-audioconverter-oh-audioconverterstruct.md)* converter | Audio converter created by the [OH_AudioConverter_Create](capi-native-audio-converter-h.md#oh_audioconverter_create) function.|
| void* outputData | Pointer to the output buffer allocated by the caller.|
| int32_t outputCapacity | Size of the output buffer specified by the caller. |
| int32_t* outputSize | Size of the data actually written to the output buffer.  |

**Returns**

| Type| Description|
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | **AUDIOCONVERTER_SUCCESS**: The PCM audio data is successfully converted, and the subsequent process can be performed normally.<br>         **AUDIO_CONVERTER_ERROR_INVALID_PARAM**: The input parameter is invalid. Check whether the passed format converter pointer is not nullptr. <br>         **AUDIOCONVERTER_ERROR_NOT_INITIALIZED**: The format converter is not initialized. Check whether the current format converter is valid.<br>         **AUDIO_CONVERTER_ERROR_CALLBACK_INVALID**: The input callback function is invalid. Check whether the amount of data returned by the input callback function is within the allowed range.<br>         **AUDIOCONVERTER_ERROR_CALLBACK_NOT_SET**: The callback function is not set. Check whether the callback function is successfully set and whether the function pointer is not null.<br>         **AUDIOCONVERTER_ERROR_BUFFER_TOO_SMALL**: The output buffer capacity is insufficient. Check whether the capacity of the buffer for storing the output data is sufficient to store one frame of output data.<br>          **AUDIO_CONVERTER_ERROR_SYSTEM**: A system error occurred. Check whether you are performing format conversion using a destroyed converter.|

<!--Del-->
### OH_AudioSuite_ConverterCreateEx()

```c
OH_AudioConverter_Result OH_AudioSuite_ConverterCreateEx(const OH_AudioSuite_ConverterFormatEx *inputFormat, const OH_AudioSuite_ConverterFormatEx *outputFormat, OH_AudioConverter **outOwnedConverter)
```

**Description**

Creates an audio converter that supports extended formats. It supports passing data directly for processing without setting a callback for reading data.

**Since:** 26.1.0

**Resource release:** [OH_AudioConverter_Destroy](capi-native-audio-converter-h.md#oh_audioconverter_destroy)

**System API**: This is a system API.

**Parameters**

| Name | Description |
| -- | -- |
| [const OH_AudioSuite_ConverterFormatEx](capi-ohaudiosuite-oh-audiosuite-converterformatex-sys.md) *inputFormat | [in] Pointer to the input audio format. It cannot be null, and the caller must ensure that it remains valid until this call returns a result. |
| [const OH_AudioSuite_ConverterFormatEx](capi-ohaudiosuite-oh-audiosuite-converterformatex-sys.md) *outputFormat | [in] Pointer to the output audio format configuration. It cannot be null and must remain valid during the call. |
| [OH_AudioConverter](capi-audioconverter-oh-audioconverterstruct.md) **outOwnedConverter | [Output parameter] Pointer to the created audio converter instance. This instance belongs to the caller, who must call [OH_AudioConverter_Destroy](capi-native-audio-converter-h.md#oh_audioconverter_destroy) to release it. This pointer cannot be null and does not need to be initialized in advance. When the call fails, no content will be written to this parameter. |

**Return**

| Type | Description |
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | <ul> <li>[AUDIOCONVERTER_SUCCESS](capi-native-audio-converter-h.md#oh_audioconverter_result): The operation is successful.</li> <li>[AUDIOCONVERTER_ERROR_NOT_SYSTEM_APP](capi-native-audio-converter-h.md#oh_audioconverter_result): Permission verification failed. A non-system application calls a system API.</li> <li>[AUDIOCONVERTER_ERROR_INVALID_PARAM](capi-native-audio-converter-h.md#oh_audioconverter_result): Invalid parameter. The possible causes are as follows:<br>**inputFormat** is **NULL**.<br>**outputFormat** is **NULL**.<br>**outOwnedConverter** is **NULL**.</li> <li>[AUDIOCONVERTER_ERROR_UNSUPPORTED_FORMAT](capi-native-audio-converter-h.md#oh_audioconverter_result): The audio format in **inputFormat** or **outputFormat** is not supported.</li> <li>[AUDIOCONVERTER_ERROR_MEMORY_ALLOC_FAILED](capi-native-audio-converter-h.md#oh_audioconverter_result): Memory allocation failure.</li> </ul> |

### OH_AudioSuite_ConverterGetMinInOutSizes()

```c
OH_AudioConverter_Result OH_AudioSuite_ConverterGetMinInOutSizes(OH_AudioConverter *converter, uint32_t *inputMinSize, uint32_t *outputMinSize)
```

**Description**

Calculates the minimum input data size that ensures the output is an integer number and the corresponding output data size. The minimum data size is jointly determined by the input and output formats set when the converter is created, and is related to the sampling ratio, the number of channels, and bit depth.

**Since:** 26.1.0

**System API**: This is a system API.

**Parameters**

| Name | Description |
| -- | -- |
| [OH_AudioConverter](capi-audioconverter-oh-audioconverterstruct.md) *converter | [in] Converter instance created by [OH_AudioSuite_ConverterCreateEx](capi-native-audio-converter-h.md#oh_audiosuite_convertercreateex) or [OH_AudioConverter_Create](capi-native-audio-converter-h.md#oh_audioconverter_create). It cannot be null and must remain valid during the call. |
| uint32_t *inputMinSize | [out] Minimum input data size, in bytes. **`inputMinSize`** cannot be null, and the variable pointed to by **`inputMinSize`** does not need to be initialized. No content is written when the call fails. |
| uint32_t *outputMinSize | [out] Corresponding minimum output data size, in bytes. **`outputMinSize`** cannot be null, and the variable pointed to by **`outputMinSize`** does not need to be initialized. No content is written when the call fails. |

**Returns:**

| Type | Description |
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | <ul> <li>[AUDIOCONVERTER_SUCCESS](capi-native-audio-converter-h.md#oh_audioconverter_result): The operation is successful.</li> <li>[AUDIOCONVERTER_ERROR_NOT_SYSTEM_APP](capi-native-audio-converter-h.md#oh_audioconverter_result): Permission verification failed. A non-system application calls a system API.</li> <li>[AUDIOCONVERTER_ERROR_INVALID_PARAM](capi-native-audio-converter-h.md#oh_audioconverter_result) Invalid parameter. The possible causes are as follows:<br>**converter** is **NULL**.<br>**inputMinSize** is **NULL**.<br>**outputMinSize** is **NULL**.</li> </ul> |

### OH_AudioSuite_ConverterDirectProcess()

```c
OH_AudioConverter_Result OH_AudioSuite_ConverterDirectProcess(OH_AudioConverter *converter, const OH_AudioSuite_ConverterInputInfo *inData, OH_AudioSuite_ConverterOutputInfo *outData)
```

**Description**

Performs audio format conversion, with the input data passed directly by the caller.<br> This API processes the input data passed directly by the caller, and supports up to 1000 milliseconds of input audio data per call. The same converter instance only uses one of the following methods to input data: use [OH_AudioConverter_SetInputCallback](capi-native-audio-converter-h.md#oh_audioconverter_setinputcallback) to set the input callback or use this API to input data. When the input and output sampling rates are different, silence data is padded before the output data on the first call and on the first call after each call of [OH_AudioSuite_ConverterFlush](#oh_audiosuite_converterflush). No padding is required when the sample rates are the same. The size of silence data to pad can be obtained through [OH_AudioSuite_ConverterGetDelaySize](#oh_audiosuite_convertergetdelaysize).

**Since:** 26.1.0

**System API**: This is a system API.

**Parameters**

| Name | Description |
| -- | -- |
| [OH_AudioConverter](capi-audioconverter-oh-audioconverterstruct.md) *converter | [in] Converter instance created by [OH_AudioSuite_ConverterCreateEx](capi-native-audio-converter-h.md#oh_audiosuite_convertercreateex) or [OH_AudioConverter_Create](capi-native-audio-converter-h.md#oh_audioconverter_create). It cannot be null and must remain valid during the call. |
| [const OH_AudioSuite_ConverterInputInfo](capi-ohaudiosuite-oh-audiosuite-converterinputinfo-sys.md) *inData | [in] Pointer to the input audio data descriptor. It cannot be null and must remain valid during the call. **`inData->size`** is the input data size, which must be an integer multiple of the minimum input data size returned by [OH_AudioSuite_ConverterGetMinInOutSizes()](#oh_audiosuite_convertergetmininoutsizes). |
| [OH_AudioSuite_ConverterOutputInfo](capi-ohaudiosuite-oh-audiosuite-converteroutputinfo-sys.md) *outData | [input parameter, output parameter] Pointer to the output audio data descriptor. This parameter cannot be null and must remain valid during this call. The caller must allocate the output buffer and set **`outData->data`** and **`outData->size`**. If **`inData->size`** is *k* times the minimum input data size, **`outData->size`** must not be less than *k* times the minimum output data size; the minimum input data size and the minimum output data size are obtained by calling [OH_AudioSuite_ConverterGetMinInOutSizes()](#oh_audiosuite_convertergetmininoutsizes). The conversion result is written to **`outData->data`**, and the actual size of data written is returned through **`outData->writeSize`**. When the call fails, no content is written to **`outData->data`**. |

**Returns:**

| Type | Description |
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | <ul> <li>[AUDIOCONVERTER_SUCCESS](capi-native-audio-converter-h.md#oh_audioconverter_result): The operation is successful.</li> <li>[AUDIOCONVERTER_ERROR_NOT_SYSTEM_APP](capi-native-audio-converter-h.md#oh_audioconverter_result): Permission verification failed. A non-system application calls a system API.</li> <li>[AUDIOCONVERTER_ERROR_INVALID_PARAM](capi-native-audio-converter-h.md#oh_audioconverter_result): Invalid parameter. The possible causes are as follows:<br>**converter** is **NULL**.<br>**inData** is **NULL**.<br>**inData->data** is **NULL**.<br>**inData->size** is **0**.<br>**inData->size** is not an integer multiple of the minimum input data size returned by [OH_AudioSuite_ConverterGetMinInOutSizes()](#oh_audiosuite_convertergetmininoutsizes).<br>The audio duration corresponding to **inData->size** exceeds 1000 milliseconds.<br>**outData** is **NULL**.<br>**outData->data** is **NULL**.</li> <li>[AUDIOCONVERTER_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-converter-h.md#oh_audioconverter_result): The callback is set using [OH_AudioConverter_SetInputCallback](capi-native-audio-converter-h.md#oh_audioconverter_setinputcallback).</li> <li>[AUDIOCONVERTER_ERROR_BUFFER_TOO_SMALL](capi-native-audio-converter-h.md#oh_audioconverter_result): Insufficient output buffer.</li> <li>[AUDIOCONVERTER_ERROR_SYSTEM](capi-native-audio-converter-h.md#oh_audioconverter_result): Internal system error.</li> </ul> |

### OH_AudioSuite_ConverterGetDelaySize()

```c
OH_AudioConverter_Result OH_AudioSuite_ConverterGetDelaySize(OH_AudioConverter *converter, uint32_t *delaySize)
```

**Description**

Obtains the size of silence data padded before the first output data during sampling rate conversion.<br> This API needs to be called after [OH_AudioSuite_ConverterDirectProcess()](#oh_audiosuite_converterdirectprocess) generates silence data for padding. After [OH_AudioSuite_ConverterFlush()](#oh_audiosuite_converterflush) is called, silence data will be regenerated for padding. **0** is returned when the sample rates are the same.

**Since:** 26.1.0

**System API**: This is a system API.

**Parameters**

| Name | Description |
| -- | -- |
| [OH_AudioConverter](capi-audioconverter-oh-audioconverterstruct.md) *converter | [in] Converter instance created by [OH_AudioSuite_ConverterCreateEx](capi-native-audio-converter-h.md#oh_audiosuite_convertercreateex) or [OH_AudioConverter_Create](capi-native-audio-converter-h.md#oh_audioconverter_create). It cannot be null and must remain valid during the call. |
| uint32_t *delaySize | [out] Size of the silence data padded before the first output data, in bytes. It cannot be null and do not need to be initialized. No content is written when the call fails. |

**Returns:**

| Type | Description |
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | <ul> <li>[AUDIOCONVERTER_SUCCESS](capi-native-audio-converter-h.md#oh_audioconverter_result): The operation is successful.</li> <li>[AUDIOCONVERTER_ERROR_NOT_SYSTEM_APP](capi-native-audio-converter-h.md#oh_audioconverter_result): Permission verification failed. A non-system application calls a system API.</li> <li>[AUDIOCONVERTER_ERROR_INVALID_PARAM](capi-native-audio-converter-h.md#oh_audioconverter_result) Invalid parameter. The possible causes are as follows:<br>**converter** is **NULL**.<br>**delaySize** is **NULL**.</li> </ul> |

### OH_AudioSuite_ConverterFlush()

```c
OH_AudioConverter_Result OH_AudioSuite_ConverterFlush(OH_AudioConverter *converter)
```

**Description**

Flushes the internal cache and processing state of the audio converter.<br> When the audio data is discontinuous (for example, in fast-forward or rewind scenarios), or when a new audio stream needs to be started before the processing of an audio stream ends, call this API to restore the converter to its initial state. After the call, the converter can continue to receive new audio data for conversion, with no need to destroy and recreate it.

**Since:** 26.1.0

**System API**: This is a system API.

**Parameters**

| Name | Description |
| -- | -- |
| [OH_AudioConverter](capi-audioconverter-oh-audioconverterstruct.md) *converter | [in] Converter instance created by [OH_AudioSuite_ConverterCreateEx](capi-native-audio-converter-h.md#oh_audiosuite_convertercreateex) or [OH_AudioConverter_Create](capi-native-audio-converter-h.md#oh_audioconverter_create). It cannot be null and must remain valid during the call. |

**Returns:**

| Type | Description |
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | <ul> <li>[AUDIOCONVERTER_SUCCESS](capi-native-audio-converter-h.md#oh_audioconverter_result): The operation is successful.</li> <li>[AUDIOCONVERTER_ERROR_NOT_SYSTEM_APP](capi-native-audio-converter-h.md#oh_audioconverter_result): Permission verification failed. A non-system application calls a system API.</li> <li>[AUDIOCONVERTER_ERROR_INVALID_PARAM](capi-native-audio-converter-h.md#oh_audioconverter_result): Invalid parameter. **converter** is **NULL**.</li> </ul> |
<!--DelEnd-->
