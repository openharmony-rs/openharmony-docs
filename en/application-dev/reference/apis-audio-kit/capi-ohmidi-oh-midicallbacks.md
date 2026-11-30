# OH_MIDICallbacks
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @tom_guo-->
<!--Designer: @owen_creeper-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=90cd9851bfe42a2fa994ee484626b4aa7dda772b translatedAt=2026-11-30T08:32:48.339Z pushedAt=2026-11-30T10:50:57.018Z nl=1 -->

```c
typedef struct {...} OH_MIDICallbacks
```

## Overview

Client callback struct used to listen for hot-plug events of MIDI devices and critical service errors. It contains callback function pointers for device hot-plug and error handling, and is suitable for scenarios where an application needs to perceive MIDI device state changes in real time and handle exceptions.

**Since:** 24

**Related module**: [OHMIDI](capi-ohmidi.md)

**Header file**: [native_midi_base.h](capi-native-midi-base-h.md)

## Summary

### Member Variables

| Name| Description|
| -- | -- |
| [OH_MIDICallback_OnDeviceChange](capi-native-midi-base-h.md#oh_midicallback_ondevicechange) onDeviceChange | Pointer to the callback invoked to handle device hot-swap events.<br>**Since:** 24 |
| [OH_MIDICallback_OnError](capi-native-midi-base-h.md#oh_midicallback_onerror) onError | Callback function pointer for handling critical errors that occur during service running.<br>**Since:** 24 |


