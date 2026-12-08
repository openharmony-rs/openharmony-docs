# OH_AudioSuite_MetaFrame（系统接口）

```c
typedef struct OH_AudioSuite_MetaFrame {...} OH_AudioSuite_MetaFrame
```

## 概述

定义包含音频数据和元数据的帧结构。

<!--Device-struct OH_AudioSuite_MetaFrame {...}--><!--Device-struct OH_AudioSuite_MetaFrame {...}-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.0.0

**系统接口：** 此接口为系统接口。

**相关模块：** [OHAudioSuite](capi-audio-kit-ohaudiosuite.md)

**所在头文件：** [native_audio_suite_base.h（系统接口）](capi-native-audio-suite-base-h-sys.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| void\* audioData | 音频数据指针。<br>**起始版本：** 26.0.0<br><!--Device-void* audioData--><!--Device-void* audioData-End--> |
| int32_t audioDataSize | 音频数据大小。<br>**起始版本：** 26.0.0<br><!--Device-int32_t audioDataSize--><!--Device-int32_t audioDataSize-End--> |
| void\* metaData | 元数据指针。<br>**起始版本：** 26.0.0<br><!--Device-void* metaData--><!--Device-void* metaData-End--> |
| int32_t metaDataSize | 元数据大小。<br>**起始版本：** 26.0.0<br><!--Device-int32_t metaDataSize--><!--Device-int32_t metaDataSize-End--> |


