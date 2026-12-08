# native_audio_converter.h

## 概述

声明输入音频格式、输出音频格式底层数据结构和格式转换接口。

**库：** libohaudiosuite.so

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.0.0

**相关模块：** [OHAudioSuite](capi-audio-kit-ohaudiosuite.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_AudioConverter_Format](capi-ohaudiosuite-oh-audioconverter-format.md) | OH_AudioConverter_Format | 定义音频转换器格式数据结构，用于描述基本音频格式。 |
| [OH_AudioConverterStruct](capi-ohaudiosuite-oh-audioconverterstruct.md) | OH_AudioConverter | 声明音频格式转换器。<br> 音频格式转换器句柄用于执行音频格式转换相关功能。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_AudioConverter_Result](#oh_audioconverter_result) | OH_AudioConverter_Result | 定义函数执行的返回结果。 |
| [OH_AudioConverter_InputStatus](#oh_audioconverter_inputstatus) | OH_AudioConverter_InputStatus | 定义回调函数[OH_AudioConverter_RequestDataCallback](capi-native-audio-converter-h.md#oh_audioconverter_requestdatacallback)提供的输入音频数据的状态。 转换器使用此状态来确定如何处理后续的转换逻辑。例如，继续提取数据，暂停或清除缓存数据。 <br>注意：即使回调返回AUDIOCONVERTER_INPUT_DATA_FINISHED，也必须重复调用OH_AudioConverter_Process， 直到[OH_AudioConverter_Process](capi-native-audio-converter-h.md#oh_audioconverter_process) 返回AUDIOCONVERTER_SUCCESS，并且outputSize=0（表示所有缓存数据均已处理完成）。 |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_AudioConverter_Result OH_AudioConverter_Create(const OH_AudioConverter_Format\* inputFormat, const OH_AudioConverter_Format\* outputFormat, OH_AudioConverter\*\* converter)](#oh_audioconverter_create) | - | 创建音频格式转换器。 |
| [void OH_AudioConverter_Destroy(OH_AudioConverter\* converter)](#oh_audioconverter_destroy) | - | 销毁音频格式转换器。 |
| [typedef int32_t (\*OH_AudioConverter_RequestDataCallback)(void\* userData, const void\*\* outInputData, OH_AudioConverter_InputStatus\* outStatus)](#oh_audioconverter_requestdatacallback) | OH_AudioConverter_RequestDataCallback | 请求数据的回调函数。转换器在[OH_AudioConverter_Process](capi-native-audio-converter-h.md#oh_audioconverter_process)期间调用此回调函数以主动请求输入音频数据。 <br>调用者必须填充输出参数（outInputData，outStatus），并返回通过回调函数读取的数据大小。 <br>单个回调返回的最大数据大小为400KB。 <br>outInputData指向的内存必须保持有效，直到OH_AudioConverter_Process返回处理完成为止。 |
| [OH_AudioConverter_Result OH_AudioConverter_SetInputCallback(OH_AudioConverter\* converter, OH_AudioConverter_RequestDataCallback callback, void\* userData)](#oh_audioconverter_setinputcallback) | - | 设置转换器请求数据回调函数。此函数绑定音频格式转换器的输入数据回调函数。 回调函数由[OH_AudioConverter_Process](capi-native-audio-converter-h.md#oh_audioconverter_process)调用，获取输入音频数据并进行处理。 |
| [OH_AudioConverter_Result OH_AudioConverter_Process(OH_AudioConverter\* converter, void\* outputData, int32_t outputCapacity, int32_t\* outputSize)](#oh_audioconverter_process) | - | 执行音频格式转换处理函数。该函数执行音频转换过程，将输入音频转换为目标格式， 需要注意：该函数必须在[OH_AudioConverter_SetInputCallback](capi-native-audio-converter-h.md#oh_audioconverter_setinputcallback)之后调用， 并且最终转换结果写入的输出缓冲区必须由调用方分配和管理。即使回调返回AUDIOCONVERTER_INPUT_DATA_FINISHED， 也必须重复调用此函数， 直到返回AUDIOCONVERTER_SUCCESS且outputSize=0（表示所有缓存数据均已处理完成）。 |

## 枚举类型说明

### OH_AudioConverter_Result

```c
enum OH_AudioConverter_Result
```

**描述：**

定义函数执行的返回结果。

<!--Device-enum OH_AudioConverter_Result--><!--Device-enum OH_AudioConverter_Result-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.0.0

| 枚举项 | 描述 |
| -- | -- |
| AUDIOCONVERTER_SUCCESS = 0 | &nbsp;函数调用成功。<br>**起始版本：** 26.0.0<br><!--Device-AUDIOCONVERTER_SUCCESS = 0--><!--Device-AUDIOCONVERTER_SUCCESS = 0-End--> |
| AUDIOCONVERTER_ERROR_INVALID_PARAM = 1 | &nbsp;函数输入参数无效。例如传入的格式转换器指针为nullptr。<br>**起始版本：** 26.0.0<br><!--Device-AUDIOCONVERTER_ERROR_INVALID_PARAM = 1--><!--Device-AUDIOCONVERTER_ERROR_INVALID_PARAM = 1-End--> |
| AUDIOCONVERTER_ERROR_UNSUPPORTED_FORMAT = 2 | &nbsp;不支持的音频格式。例如不支持的编码类型、采样格式等。<br>**起始版本：** 26.0.0<br><!--Device-AUDIOCONVERTER_ERROR_UNSUPPORTED_FORMAT = 2--><!--Device-AUDIOCONVERTER_ERROR_UNSUPPORTED_FORMAT = 2-End--> |
| AUDIOCONVERTER_ERROR_SYSTEM = 3 | &nbsp;系统错误。例如使用已销毁的格式转换器执行格式转换。<br>**起始版本：** 26.0.0<br><!--Device-AUDIOCONVERTER_ERROR_SYSTEM = 3--><!--Device-AUDIOCONVERTER_ERROR_SYSTEM = 3-End--> |
| AUDIOCONVERTER_ERROR_MEMORY_ALLOC_FAILED = 4 | &nbsp;内存分配失败。例如内部输出数据缓冲区内存分配失败。<br>**起始版本：** 26.0.0<br><!--Device-AUDIOCONVERTER_ERROR_MEMORY_ALLOC_FAILED = 4--><!--Device-AUDIOCONVERTER_ERROR_MEMORY_ALLOC_FAILED = 4-End--> |
| AUDIOCONVERTER_ERROR_BUFFER_TOO_SMALL = 5 | &nbsp;输出缓存容量不足。例如设置的存储输出数据的容量不足以存储一帧输出数据量。<br>**起始版本：** 26.0.0<br><!--Device-AUDIOCONVERTER_ERROR_BUFFER_TOO_SMALL = 5--><!--Device-AUDIOCONVERTER_ERROR_BUFFER_TOO_SMALL = 5-End--> |
| AUDIOCONVERTER_ERROR_NOT_INITIALIZED = 6 | &nbsp;音频转换器实例未初始化。例如未创建格式转换器直接执行格式转换处理函数。<br>**起始版本：** 26.0.0<br><!--Device-AUDIOCONVERTER_ERROR_NOT_INITIALIZED = 6--><!--Device-AUDIOCONVERTER_ERROR_NOT_INITIALIZED = 6-End--> |
| AUDIOCONVERTER_ERROR_CALLBACK_INVALID = 7 | &nbsp;输入回调函数无效。例如输入回调函数返回数据量小于0或大于最大值400KB。<br>**起始版本：** 26.0.0<br><!--Device-AUDIOCONVERTER_ERROR_CALLBACK_INVALID = 7--><!--Device-AUDIOCONVERTER_ERROR_CALLBACK_INVALID = 7-End--> |
| AUDIOCONVERTER_ERROR_CALLBACK_NOT_SET = 8 | &nbsp;未设置回调函数。例如输入回调函数指针为空指针。<br>**起始版本：** 26.0.0<br><!--Device-AUDIOCONVERTER_ERROR_CALLBACK_NOT_SET = 8--><!--Device-AUDIOCONVERTER_ERROR_CALLBACK_NOT_SET = 8-End--> |
| AUDIOCONVERTER_ERROR_NOT_SYSTEM_APP = 202 | 权限校验失败，非系统应用调用了系统API。<br>**起始版本：** 26.1.0<br><!--Device-AUDIOCONVERTER_ERROR_NOT_SYSTEM_APP = 202--><!--Device-AUDIOCONVERTER_ERROR_NOT_SYSTEM_APP = 202-End--> |
| AUDIOCONVERTER_ERROR_UNSUPPORTED_OPERATION = 6800104 | 操作不支持。<br>**起始版本：** 26.1.0<br><!--Device-AUDIOCONVERTER_ERROR_UNSUPPORTED_OPERATION = 6800104--><!--Device-AUDIOCONVERTER_ERROR_UNSUPPORTED_OPERATION = 6800104-End--> |

### OH_AudioConverter_InputStatus

```c
enum OH_AudioConverter_InputStatus
```

**描述：**

定义回调函数[OH_AudioConverter_RequestDataCallback](capi-native-audio-converter-h.md#oh_audioconverter_requestdatacallback)提供的输入音频数据的状态。 转换器使用此状态来确定如何处理后续的转换逻辑。例如，继续提取数据，暂停或清除缓存数据。 <br>注意：即使回调返回AUDIOCONVERTER_INPUT_DATA_FINISHED，也必须重复调用OH_AudioConverter_Process， 直到[OH_AudioConverter_Process](capi-native-audio-converter-h.md#oh_audioconverter_process) 返回AUDIOCONVERTER_SUCCESS，并且outputSize=0（表示所有缓存数据均已处理完成）。

<!--Device-enum OH_AudioConverter_InputStatus--><!--Device-enum OH_AudioConverter_InputStatus-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.0.0

| 枚举项 | 描述 |
| -- | -- |
| AUDIOCONVERTER_INPUT_HAVE_DATA = 1 | 提供的输入数据有效。<br>**起始版本：** 26.0.0<br><!--Device-AUDIOCONVERTER_INPUT_HAVE_DATA = 1--><!--Device-AUDIOCONVERTER_INPUT_HAVE_DATA = 1-End--> |
| AUDIOCONVERTER_INPUT_NO_AVAILABLE_DATA = 2 | 暂时没有可用的输入数据。<br>**起始版本：** 26.0.0<br><!--Device-AUDIOCONVERTER_INPUT_NO_AVAILABLE_DATA = 2--><!--Device-AUDIOCONVERTER_INPUT_NO_AVAILABLE_DATA = 2-End--> |
| AUDIOCONVERTER_INPUT_DATA_FINISHED = 3 | 输入数据流已完成。<br>**起始版本：** 26.0.0<br><!--Device-AUDIOCONVERTER_INPUT_DATA_FINISHED = 3--><!--Device-AUDIOCONVERTER_INPUT_DATA_FINISHED = 3-End--> |


## 函数说明

### OH_AudioConverter_Create()

```c
OH_AudioConverter_Result OH_AudioConverter_Create(const OH_AudioConverter_Format* inputFormat, const OH_AudioConverter_Format* outputFormat, OH_AudioConverter** converter)
```

**描述：**

创建音频格式转换器。

<!--Device-OH_AudioConverter_Result OH_AudioConverter_Create(const OH_AudioConverter_Format* inputFormat, const OH_AudioConverter_Format* outputFormat, OH_AudioConverter** converter)--><!--Device-OH_AudioConverter_Result OH_AudioConverter_Create(const OH_AudioConverter_Format* inputFormat, const OH_AudioConverter_Format* outputFormat, OH_AudioConverter** converter)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.0.0

**资源释放：** [OH_AudioConverter_Destroy](#oh_audioconverter_destroy)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_AudioConverter_Format](capi-ohaudiosuite-oh-audioconverter-format.md)\* inputFormat | 指向输入音频格式的指针。 |
| [const OH_AudioConverter_Format](capi-ohaudiosuite-oh-audioconverter-format.md)\* outputFormat | 指向输出音频格式的指针。 |
| [OH_AudioConverter](capi-ohaudiosuite-oh-audioconverterstruct.md)\*\* converter | 指向可用的音频格式转换器的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | AUDIOCONVERTER_SUCCESS：创建音频格式转换器成功，可以正常执行后续流程。<br>AUDIOCONVERTER_ERROR_INVALID_PARAM：函数输入参数无效，需要检查传入的音频格式转换器指针是否非空指针。<br>AUDIOCONVERTER_ERROR_UNSUPPORTED_FORMAT：音频输入/输出格式组合不支持，输入或输出格式超出允许范围，需要检查配置的音频格式。<br>AUDIOCONVERTER_ERROR_MEMORY_ALLOC_FAILED：创建音频格式转换器内存分配失败。<br>AUDIOCONVERTER_ERROR_SYSTEM：系统错误，需要检查是否使用已销毁的音频格式转换器执行格式转换。 |

### OH_AudioConverter_Destroy()

```c
void OH_AudioConverter_Destroy(OH_AudioConverter* converter)
```

**描述：**

销毁音频格式转换器。

<!--Device-void OH_AudioConverter_Destroy(OH_AudioConverter* converter)--><!--Device-void OH_AudioConverter_Destroy(OH_AudioConverter* converter)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioConverter](capi-ohaudiosuite-oh-audioconverterstruct.md)\* converter | 由[OH_AudioConverter_Create](capi-native-audio-converter-h.md#oh_audioconverter_create)函数创建的转换器。 |

### OH_AudioConverter_RequestDataCallback()

```c
typedef int32_t (*OH_AudioConverter_RequestDataCallback)(void* userData, const void** outInputData, OH_AudioConverter_InputStatus* outStatus)
```

**描述：**

请求数据的回调函数。转换器在[OH_AudioConverter_Process](capi-native-audio-converter-h.md#oh_audioconverter_process)期间调用此回调函数以主动请求输入音频数据。 <br>调用者必须填充输出参数（outInputData，outStatus），并返回通过回调函数读取的数据大小。 <br>单个回调返回的最大数据大小为400KB。 <br>outInputData指向的内存必须保持有效，直到OH_AudioConverter_Process返回处理完成为止。

<!--Device-typedef int32_t (*OH_AudioConverter_RequestDataCallback)(void* userData, const void** outInputData, OH_AudioConverter_InputStatus* outStatus)--><!--Device-typedef int32_t (*OH_AudioConverter_RequestDataCallback)(void* userData, const void** outInputData, OH_AudioConverter_InputStatus* outStatus)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| void\* userData | 传递给回调函数的用户自定义数据。 |
| const void\*\* outInputData | 指向回调函数设置的指向输入音频数据缓冲区的指针。 |
| [OH_AudioConverter_InputStatus](capi-native-audio-converter-h.md#oh_audioconverter_inputstatus)\* outStatus | 通过回调函数设置，用于通知转换器输入数据的状态。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 通过outInputData指针指向有效的输入数据的大小。 |

### OH_AudioConverter_SetInputCallback()

```c
OH_AudioConverter_Result OH_AudioConverter_SetInputCallback(OH_AudioConverter* converter, OH_AudioConverter_RequestDataCallback callback, void* userData)
```

**描述：**

设置转换器请求数据回调函数。此函数绑定音频格式转换器的输入数据回调函数。 回调函数由[OH_AudioConverter_Process](capi-native-audio-converter-h.md#oh_audioconverter_process)调用，获取输入音频数据并进行处理。

<!--Device-OH_AudioConverter_Result OH_AudioConverter_SetInputCallback(OH_AudioConverter* converter, OH_AudioConverter_RequestDataCallback callback, void* userData)--><!--Device-OH_AudioConverter_Result OH_AudioConverter_SetInputCallback(OH_AudioConverter* converter, OH_AudioConverter_RequestDataCallback callback, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioConverter](capi-ohaudiosuite-oh-audioconverterstruct.md)\* converter | 由[OH_AudioConverter_Create](capi-native-audio-converter-h.md#oh_audioconverter_create)函数创建转换器。 |
| [OH_AudioConverter_RequestDataCallback](capi-native-audio-converter-h.md#oh_audioconverter_requestdatacallback) callback | 回调函数用于写入音频数据。 |
| void\* userData | 指向将传递给回调函数的应用程序数据结构的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | <ul> <li>[AUDIOCONVERTER_SUCCESS](capi-native-audio-converter-h.md#oh_audioconverter_result) 设置输入回调函数成功，可以正常执行后续流程。</li> <li>[AUDIOCONVERTER_ERROR_INVALID_PARAM](capi-native-audio-converter-h.md#oh_audioconverter_result) 函数输入参数无效，需要检查传入的音频格式转换器指针是否非空指针。</li> <li>[AUDIOCONVERTER_ERROR_NOT_INITIALIZED](capi-native-audio-converter-h.md#oh_audioconverter_result) 音频格式转换器未初始化，需要检查当前音频格式转换器是否有效。</li> <li>[AUDIOCONVERTER_ERROR_CALLBACK_INVALID](capi-native-audio-converter-h.md#oh_audioconverter_result) 回调函数无效，需要检查输入回调函数返回数据量是否在允许范围内。</li> <li>[AUDIOCONVERTER_ERROR_CALLBACK_NOT_SET](capi-native-audio-converter-h.md#oh_audioconverter_result) 回调函数未设置，需要检查回调函数指针是否非空。</li> <li>[AUDIOCONVERTER_ERROR_SYSTEM](capi-native-audio-converter-h.md#oh_audioconverter_result) 系统错误，需要检查是否使用已销毁的音频格式转换器执行格式转换。</li> <li>[AUDIOCONVERTER_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-converter-h.md#oh_audioconverter_result) 当前处理流程不支持设置回调。[since 26.1.0]</li> </ul> |

### OH_AudioConverter_Process()

```c
OH_AudioConverter_Result OH_AudioConverter_Process(OH_AudioConverter* converter, void* outputData, int32_t outputCapacity, int32_t* outputSize)
```

**描述：**

执行音频格式转换处理函数。该函数执行音频转换过程，将输入音频转换为目标格式， 需要注意：该函数必须在[OH_AudioConverter_SetInputCallback](capi-native-audio-converter-h.md#oh_audioconverter_setinputcallback)之后调用， 并且最终转换结果写入的输出缓冲区必须由调用方分配和管理。即使回调返回AUDIOCONVERTER_INPUT_DATA_FINISHED， 也必须重复调用此函数， 直到返回AUDIOCONVERTER_SUCCESS且outputSize=0（表示所有缓存数据均已处理完成）。

<!--Device-OH_AudioConverter_Result OH_AudioConverter_Process(OH_AudioConverter* converter, void* outputData, int32_t outputCapacity, int32_t* outputSize)--><!--Device-OH_AudioConverter_Result OH_AudioConverter_Process(OH_AudioConverter* converter, void* outputData, int32_t outputCapacity, int32_t* outputSize)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioConverter](capi-ohaudiosuite-oh-audioconverterstruct.md)\* converter | 由[OH_AudioConverter_Create](capi-native-audio-converter-h.md#oh_audioconverter_create)函数创建转换器。 |
| void\* outputData | 指向调用者分配的输出缓冲区的指针。 |
| int32_t outputCapacity | 调用者指定的输出缓冲区大小。 |
| int32_t\* outputSize | 系统实际写入输出缓冲区数据的大小。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | AUDIOCONVERTER_SUCCESS：PCM音频数据格式转换成功，可以正常执行后续流程。<br>AUDIOCONVERTER_ERROR_INVALID_PARAM：函数输入参数无效，需要检查传入的音频格式转换器指针是否非空指针。<br>AUDIOCONVERTER_ERROR_NOT_INITIALIZED：音频格式转换器未初始化，需要检查当前音频格式转换器是否有效。<br>AUDIOCONVERTER_ERROR_CALLBACK_INVALID：输入回调函数无效，需要检查输入回调函数返回数据量是否在允许范围内。<br>AUDIOCONVERTER_ERROR_CALLBACK_NOT_SET：回调函数未设置，需要检查回调函数是否已成功设置并且函数指针是否非空。<br>AUDIOCONVERTER_ERROR_BUFFER_TOO_SMALL：输出缓冲区容量不足，需要检查设置的存储输出数据的缓冲区容量是否足够存放一帧输出数据。<br>AUDIOCONVERTER_ERROR_SYSTEM：系统错误，需要检查是否使用已销毁的音频格式转换器执行格式转换。 |


