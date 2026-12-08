# OH_AudioDeviceDescriptorArray

```c
typedef struct OH_AudioDeviceDescriptorArray {...} OH_AudioDeviceDescriptorArray
```

## Overview

Declaring the audio device descriptor array.

<!--Device-struct OH_AudioDeviceDescriptorArray {...}--><!--Device-struct OH_AudioDeviceDescriptorArray {...}-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 12

**Related module**: [OHAudio](capi-audio-kit-ohaudio.md)

**Header file**: [native_audio_device_base.h](capi-native-audio-device-base-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| uint32_t size | Audio device descriptor array size.<br><!--Device-uint32_t size--><!--Device-uint32_t size-End--> |
| [OH_AudioDeviceDescriptor](capi-ohaudio-oh-audiodevicedescriptor.md) \*\*descriptors | Audio device descriptor array.<br><!--Device-OH_AudioDeviceDescriptor **descriptors--><!--Device-OH_AudioDeviceDescriptor **descriptors-End--> |


