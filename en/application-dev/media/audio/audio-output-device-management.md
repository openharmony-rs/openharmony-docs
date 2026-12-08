---
kits: ["Audio Kit"]
description: "Introduces audio output device management: query output device information and monitor device connection and priority changes through AudioRoutingManager or AudioSession."
keywords: [audio output device, AudioRoutingManager, AudioSessionManager, getDevices, getPreferOutputDeviceForRendererInfo, setDefaultOutputDevice, speaker, earpiece, Bluetooth headset, speaker playback, device monitoring, device query]
doctype: guide
status: active
---
# Querying and Listening for Audio Output Devices
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @songshenke-->
<!--Designer: @zhanganxiang1-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=8f0c96a861e00761140bb92cd3573276e0fe09e1 translatedAt=2026-12-03T08:47:25.495Z nl=2 -->

Applications can query and listen for audio output devices in either of the following ways:
- Generally, applications can [query and listen for audio output devices using AudioRoutingManager](#querying-and-listening-for-audio-output-devices-using-audioroutingmanager).
- Starting from API version 20, AudioSessionManager offers certain APIs for managing output devices. Applications can now [query and listen for audio output devices using AudioSession](#querying-and-listening-for-audio-output-devices-using-audiosession). This is useful for simultaneously managing audio focus and output.

The following examples are code snippets. You can get the [complete sample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRoutingAndVolumeSample) via the link at the bottom right of the sample code.

## Querying and Listening for Audio Output Devices Using AudioRoutingManager

You can use APIs to manage audio output devices, including querying audio device information and listening for connection state changes. For details about the APIs, see [AudioRoutingManager](../../reference/apis-audio-kit/arkts-apis-audio-AudioRoutingManager.md).

### Creating an AudioRoutingManager Instance

Before using AudioRoutingManager to manage audio devices, import the audio module and create an AudioManager instance.

<!-- @[getRoutingManager](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRoutingAndVolumeSample/entry/src/main/ets/pages/AudioOutputDeviceManagement.ets) -->

``` TypeScript
import { audio } from '@kit.AudioKit';
// ...

let audioManager = audio.getAudioManager();
let audioRoutingManager = audioManager.getRoutingManager();
```

### Supported Audio Output Device Types

The table below lists common audio output device types. For type definitions, see [DeviceType](../../reference/apis-audio-kit/arkts-apis-audio-e.md#devicetype). The devices actually available depend on the hardware capabilities and device connection state.

| Name| Value| Description|
| -------- | -------- | -------- |
| EARPIECE | 1 | Earpiece.|
| SPEAKER | 2 | Speaker.|
| WIRED_HEADSET | 3 | Wired headset with a microphone.|
| WIRED_HEADPHONES | 4 | Wired headset without microphone.|
| BLUETOOTH_SCO | 7 | Bluetooth device using Synchronous Connection Oriented (SCO) links.|
| BLUETOOTH_A2DP | 8 | Bluetooth device using Advanced Audio Distribution Profile (A2DP) links.|
| USB_HEADSET | 22 | USB headset with a microphone.|
| NEARLINK | 31 | NearLink device. |

The preceding table lists common audio output device types. Earpieces (EARPIECE) are available only on devices such as phones and tablets. PCs/2-in-1 devices also support the following audio peripherals as output devices:

| Name| Value| Description|
| -------- | -------- | -------- |
| DISPLAY_PORT | 23 | Audio output from DP (DisplayPort) display devices, such as external monitors. |
| USB_DEVICE | 25 | Audio output from USB audio devices other than headsets, such as USB speakers and USB sound cards. |
| HDMI | 27 | Audio output from HDMI devices, such as external monitors and TVs. |
| LINE_DIGITAL | 28 | Audio output from digital audio interfaces, such as optical and coaxial interfaces. |

**Audio Output Device Differences on PCs/2-in-1 Devices:**
1. **More peripheral types**: PCs/2-in-1 devices often connect to external monitors through DP or HDMI and to peripherals such as speakers through USB. They therefore support the four additional output device types listed above. Phones generally support peripherals such as USB headsets, Bluetooth devices, NearLink devices, and wired headsets.
2. **No earpiece**: PCs/2-in-1 devices do not have an earpiece (EARPIECE). Call and voice audio is output through speakers or external devices by default.
3. **More concurrent multi-device scenarios**: PCs/2-in-1 devices often have multiple output devices connected, such as built-in speakers, an external monitor, and USB speakers. Starting from API version 26.0.0, applications can use [AudioDeviceEnhanceManager](../../reference/apis-audio-kit/arkts-apis-audio-AudioDeviceEnhanceManager.md) to specify output devices at the application or audio stream level and control audio destinations in multi-device scenarios. For details, see [Output Device Switching on PCs/2-in-1 Devices](audio-output-device-switcher.md#output-device-switching-on-pcs2-in-1-devices).

### Obtaining Output Device Information

Call [getDevices](../../reference/apis-audio-kit/arkts-apis-audio-AudioRoutingManager.md#getdevices9) with `audio.DeviceFlag.OUTPUT_DEVICES_FLAG` to obtain information about the current output devices.

> **NOTE**
>
> - The return value is [AudioDeviceDescriptors](../../reference/apis-audio-kit/arkts-apis-audio-t.md#audiodevicedescriptors). Identify devices by descriptor properties such as `id`, `deviceType`, and `name`.
>
> - The query returns the device list at the time of the call. The listed devices are not necessarily those currently used for playback by the application. To maintain an up-to-date list, also handle device connections and disconnections through the `deviceChange` event.
>
> - To query the highest-priority output device for a specific audio stream usage, use [getPreferOutputDeviceForRendererInfo](#obtaining-information-about-the-output-device-with-the-highest-priority).

<!-- @[getDevices](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRoutingAndVolumeSample/entry/src/main/ets/pages/AudioOutputDeviceManagement.ets) -->

``` TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
// ...

  audioRoutingManager.getDevices(audio.DeviceFlag.OUTPUT_DEVICES_FLAG).then((audioDeviceDescriptors: audio.
    AudioDeviceDescriptors) => {
    console.info(`Succeeded in getting devices. AudioDeviceDescriptors: ${JSON.stringify(audioDeviceDescriptors)}`);
    // ...
  }).catch((err: BusinessError) => {
    console.error(`Failed to get devices. Code: ${err.code}, message: ${err.message}`);
    // ...
  });
```

### Listening for Device Connection State Changes

Set a listener to listen for changes of the device connection state. When a device is connected or disconnected, a callback is triggered.

> **NOTE**
>
> - The example subscribes to output device connection state changes with `audio.DeviceFlag.OUTPUT_DEVICES_FLAG`. In the callback, `DeviceChangeAction.type` indicates the connection state change, and `deviceDescriptors` provides information about the affected devices.
>
> - Do not use device connection state changes directly as the basis for actions such as automatic pause. For automatic pause handling, see [Device Change Reason](audio-output-device-change.md#device-change-reason).
>
> - When the listener is no longer needed, call [off('deviceChange')](../../reference/apis-audio-kit/arkts-apis-audio-AudioRoutingManager.md#offdevicechange9) to unsubscribe.

<!-- @[onDeviceChange](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRoutingAndVolumeSample/entry/src/main/ets/pages/AudioOutputDeviceManagement.ets) -->  

``` TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
// ...

  try {
    // Listen for audio output device status changes.
    audioRoutingManager.on('deviceChange', audio.DeviceFlag.OUTPUT_DEVICES_FLAG, (deviceChanged: audio.DeviceChangeAction) => {
      console.info(`Succeeded in using on function. DeviceChangeAction: ${JSON.stringify(deviceChanged)}`);
      // ...
    });
  } catch (err) {
    let error = err as BusinessError;
    console.error(`Failed to use on function. Code: ${error.code}, message: ${error.message}`);
    // ...
  }
```

<!--Del-->
### Selecting an Audio Output Device (for System Applications only)

Currently, only one output device can be selected, and the device ID is used as the unique identifier. For details about audio device descriptors, see [AudioDeviceDescriptors](../../reference/apis-audio-kit/arkts-apis-audio-t.md#audiodevicedescriptors).

> **NOTE**
>
> - This API is available only to system applications. Query the output device list first and pass the target device descriptor to the API. Do not use the device ID and property values from the example directly.
>
> - Only one output device can currently be selected. The `AudioDeviceDescriptors` passed in must contain one target device descriptor.
>
> - The user can connect to a group of audio devices (for example, a pair of Bluetooth headsets), but the system treats them as one device. The group shares one device ID.

``` TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';

let outputAudioDeviceDescriptor: audio.AudioDeviceDescriptors = [{
    deviceRole : audio.DeviceRole.OUTPUT_DEVICE,
    deviceType : audio.DeviceType.SPEAKER,
    id : 1,
    name : "",
    address : "",
    sampleRates : [44100],
    channelCounts : [2],
    channelMasks : [0],
    networkId : audio.LOCAL_NETWORK_ID,
    interruptGroupId : 1,
    volumeGroupId : 1,
    displayName : ""
}];

async function selectOutputDevice() {
  audioRoutingManager.selectOutputDevice(outputAudioDeviceDescriptor).then(() => {
    console.info('Invoke selectOutputDevice succeeded.');
  }).catch((err: BusinessError) => {
    console.error(`Invoke selectOutputDevice failed, code is ${err.code}, message is ${err.message}`);
  });
}
```
<!--DelEnd-->

### Obtaining Information About the Output Device with the Highest Priority

Use [getPreferOutputDeviceForRendererInfo](../../reference/apis-audio-kit/arkts-apis-audio-AudioRoutingManager.md#getpreferoutputdeviceforrendererinfo10) to obtain the output device with the highest priority.

> **NOTE**
>
> - The system determines the highest-priority output device for a stream type based on the supplied `AudioRendererInfo` and the current device selection strategy. Set `usage` to match the actual service, for example, `STREAM_USAGE_VOICE_COMMUNICATION` for voice calls.
> - Streams with different usages may use different output devices. Do not use the query result for one usage as the output device for all streams.

<!-- @[getPreferOutputDeviceForRendererInfo](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRoutingAndVolumeSample/entry/src/main/ets/pages/AudioOutputDeviceManagement.ets) -->  

``` TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
// ...

let audioRendererInfo: audio.AudioRendererInfo = {
  usage: audio.StreamUsage.STREAM_USAGE_VOICE_COMMUNICATION, // Audio stream usage type: voice communication. Configure it based on the service scenario. For details, see StreamUsage.
  rendererFlags: 0 // AudioRenderer flag.
};
// ...

  audioRoutingManager.getPreferOutputDeviceForRendererInfo(audioRendererInfo).
    then((audioDeviceDescriptors: audio.AudioDeviceDescriptors) => {
    console.info(`Succeeded in getting prefer output device for renderer info. AudioDeviceDescriptors: ${JSON.stringify(audioDeviceDescriptors)}`);
    // ...
  }).catch((err: BusinessError) => {
    console.error(`Failed to get prefer output device for renderer info. Code: ${err.code}, message: ${err.message}`);
    // ...
  });
```

### Listening for Changes of the Output Device with the Highest Priority

Call [on('preferOutputDeviceChangeForRendererInfo')](../../reference/apis-audio-kit/arkts-apis-audio-AudioRoutingManager.md#onpreferoutputdevicechangeforrendererinfo10) with `AudioRendererInfo` matching the service scenario. When the highest-priority output device for that scenario changes, the callback returns information about the new devices.

> **NOTE**
>
> - To obtain device information when the UI is first displayed, call the query API first, and use the listener API to update subsequent changes.
>
> - When the listener is no longer needed, call [off('preferOutputDeviceChangeForRendererInfo')](../../reference/apis-audio-kit/arkts-apis-audio-AudioRoutingManager.md#offpreferoutputdevicechangeforrendererinfo10) to unsubscribe.

<!-- @[onPreferOutputDeviceChangeForRendererInfo](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRoutingAndVolumeSample/entry/src/main/ets/pages/AudioOutputDeviceManagement.ets) -->  

``` TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
// ...

let audioRendererInfo: audio.AudioRendererInfo = {
  usage: audio.StreamUsage.STREAM_USAGE_VOICE_COMMUNICATION, // Audio stream usage type: voice communication. Configure it based on the service scenario. For details, see StreamUsage.
  rendererFlags: 0 // AudioRenderer flag.
};
// ...

  try {
    audioRoutingManager.on('preferOutputDeviceChangeForRendererInfo', audioRendererInfo, (audioDeviceDescriptors: audio.AudioDeviceDescriptors) => {
      console.info(`Succeeded in using on function. DeviceChangeAction: ${JSON.stringify(audioDeviceDescriptors)}`);
      // ...
    });
  } catch (err) {
    let error = err as BusinessError;
    console.error(`Failed to use on function. Code: ${error.code}, message: ${error.message}`);
    // ...
  }
```

## Querying and Listening for Audio Output Devices Using AudioSession
When an application uses a player SDK to play audio streams, it may not hold an [AudioRenderer](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md) object and therefore cannot flexibly control playback device selection or status monitoring. Starting from API version 20, AudioSession provides audio output device management in addition to audio focus management, including setting the default output device and listening for device changes. For more information, see the following documents:
- ArkTS APIs: [AudioSessionManager](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md)
- C APIs: [native_audio_session_manager.h](../../reference/apis-audio-kit/capi-native-audio-session-manager-h.md)

### Creating an AudioSession Instance
Before using AudioSessionManager to manage audio devices, import the module and create an AudioSessionManager instance.

<!-- @[getSessionManager](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRoutingAndVolumeSample/entry/src/main/ets/pages/AudioOutputDeviceManagement.ets) -->

``` TypeScript
import { audio } from '@kit.AudioKit';
// ...

let audioManager = audio.getAudioManager();
// ...
let audioSessionManager = audioManager.getSessionManager();
```

### Setting the Default Audio Output Device

Call [setDefaultOutputDevice](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#setdefaultoutputdevice20) to set the default output device.
> **NOTE**
> 
> - This API supports only `audio.DeviceType.EARPIECE` (earpiece), `audio.DeviceType.SPEAKER` (speaker), and `audio.DeviceType.DEFAULT` (system default device). It sets the default built-in sound output device, not a Bluetooth or wired headset.
>
> - AudioSessionManager provides application-level settings. This API applies to all applicable streams in the current application and overrides the default output device set through the AudioRenderer `setDefaultOutputDevice` API.
>
> - To cancel the output device set through `setDefaultOutputDevice`, set the parameter to `audio.DeviceType.DEFAULT` to return device selection to the system. An uncanceled configuration is retained and takes effect when AudioSession is activated later and the preceding applicability conditions are met.

<!-- @[setDefaultOutputDevice](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRoutingAndVolumeSample/entry/src/main/ets/pages/AudioOutputDeviceManagement.ets) -->  

``` TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
// ...

  // The application sets an audio session scenario that suits its business scenario. When AudioSession is activated, the system requests the corresponding audio focus based on the audio session scenario selected by the application.
  audioSessionManager.setAudioSessionScene(audio.AudioSessionScene.AUDIO_SESSION_SCENE_VOICE_COMMUNICATION);

  // Set the audio session policy.
  let strategy: audio.AudioSessionStrategy = {
    concurrencyMode: audio.AudioConcurrencyMode.CONCURRENCY_MIX_WITH_OTHERS
  };

  // Activate the AudioSession.
  audioSessionManager.activateAudioSession(strategy).then(() => {
    console.info('Succeeded in activating audio session.');
    // ...
  }).catch((err: BusinessError) => {
    console.error(`Failed to activate audio session. Code: ${err.code}, message: ${err.message}`);
    // ...
  });
  // ...

  // Set the default output device to the speaker.
  audioSessionManager.setDefaultOutputDevice(audio.DeviceType.SPEAKER).then(() => {
    console.info('Succeeded in setting default output device.');
    // ...
  }).catch((err: BusinessError) => {
    console.error(`Failed to set default output device. Code: ${err.code}, message: ${err.message}`);
    // ...
  });
  // ...

  // Set the default output device to the earpiece.
  audioSessionManager.setDefaultOutputDevice(audio.DeviceType.EARPIECE).then(() => {
    console.info('Succeeded in setting default output device.');
    // ...
  }).catch((err: BusinessError) => {
    console.error(`Failed to set default output device. Code: ${err.code}, message: ${err.message}`);
    // ...
  });
```

### Obtaining the Default Audio Output Device

Call [getDefaultOutputDevice](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#getdefaultoutputdevice20) to obtain the default output device.
> **NOTE**
>
> - This API returns the default output device type set through [setDefaultOutputDevice](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#setdefaultoutputdevice20), allowing the application to confirm its configuration.

<!-- @[getDefaultOutputDevice](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRoutingAndVolumeSample/entry/src/main/ets/pages/AudioOutputDeviceManagement.ets) -->

``` TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
// ...

  try {
    let deviceType = audioSessionManager.getDefaultOutputDevice();
    console.info(`Succeeded in getting default output device. DeviceType: ${deviceType}`);
    // ...
  } catch (err) {
    let error = err as BusinessError;
    console.error(`Failed to get default output device. Code: ${error.code}, message: ${error.message}`);
    // ...
  }
```

### Listening for Output Device Changes

Call [on('currentOutputDeviceChanged')](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#oncurrentoutputdevicechanged20) to listen for current output device changes. The callback parameter type is [CurrentOutputDeviceChangedEvent](../../reference/apis-audio-kit/arkts-apis-audio-i.md#currentoutputdevicechangedevent20).

> **NOTE**
>
> - In the callback parameter, `devices` contains the new output device information, `changeReason` indicates the reason for the device change, and `recommendedAction` indicates the recommended action after the change. For possible values, see [OutputDeviceChangeRecommendedAction](../../reference/apis-audio-kit/arkts-apis-audio-e.md#outputdevicechangerecommendedaction20).
>
> - This event reports current output device changes, unlike `deviceChange`, which reports device connection state changes. In addition to peripheral connection or disconnection, callbacks may be triggered by forced device selection by the user, audio session activation, or the presence of a higher-priority audio stream.
>
> - When the listener is no longer needed, call [off('currentOutputDeviceChanged')](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#offcurrentoutputdevicechanged20) to unsubscribe.

<!-- @[onCurrentOutputDeviceChanged](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRoutingAndVolumeSample/entry/src/main/ets/pages/AudioOutputDeviceManagement.ets) -->

``` TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
// ...

let currentOutputDeviceChangedCallback = (currentOutputDeviceChangedEvent: audio.CurrentOutputDeviceChangedEvent) => {
  console.info(`Succeeded in using on or off function. CurrentOutputDeviceChangedEvent: ${JSON.stringify(currentOutputDeviceChangedEvent)}`);
  // ...

  switch (currentOutputDeviceChangedEvent.changeReason) {
    case audio.AudioStreamDeviceChangeReason.REASON_OLD_DEVICE_UNAVAILABLE:
      // Respond to the device unavailable event. If the application is playing, pause playback and update the UX.
      break;
    case audio.AudioStreamDeviceChangeReason.REASON_NEW_DEVICE_AVAILABLE:
      // Handle the event where a new device is available based on the application's service logic.
      break;
    case audio.AudioStreamDeviceChangeReason.REASON_OVERRODE:
      // Handle the event where the device is overridden based on the application's service logic.
      break;
    case audio.AudioStreamDeviceChangeReason.REASON_SESSION_ACTIVATED:
      // The application responds to the output device information when the audioSession is activated based on the business scenario.
      break;
    case audio.AudioStreamDeviceChangeReason.REASON_STREAM_PRIORITY_CHANGED:
      // Handle the event where a higher-priority audio stream triggers a device change based on the application's service logic.
      break;
    case audio.AudioStreamDeviceChangeReason.REASON_UNKNOWN:
      // Handle the event for unknown reasons based on the application's service logic.
      break;
  }
};
// ...

  try {
    audioSessionManager.on('currentOutputDeviceChanged', currentOutputDeviceChangedCallback);
  } catch (err) {
    let error = err as BusinessError;
    console.error(`Failed to use on function. Code: ${error.code}, message: ${error.message}`);
    // ...
  }
```

<!--Del-->
### Obtaining Active Output Device Information (Only Open to System Applications)

Starting from API version 26.0.0, use [getActiveOutputDeviceDescriptors](../../reference/apis-audio-kit/js-apis-audio-sys.md#getactiveoutputdevicedescriptors) to obtain the active output device descriptors in the current audio device scenario.

> **NOTE**
>
> - This AudioRoutingManager API is available only to system applications in the stage model. Before calling it, [create an AudioRoutingManager instance](#creating-an-audioroutingmanager-instance).
>
> - Active output devices are selected by the system for the current audio device scenario. This API returns active device descriptors, whereas `getDevices(OUTPUT_DEVICES_FLAG)` returns the output device list. These APIs serve different purposes; do not treat all connected devices as active devices.

```typescript
import { audio } from '@kit.AudioKit';  // Import the audio module.
import { BusinessError } from '@kit.BasicServicesKit';

async function getActiveOutputDeviceDescriptors() {
  audioRoutingManager.getActiveOutputDeviceDescriptors().then((audioDeviceDescriptors: audio.AudioDeviceDescriptors) => {
    console.info(`Succeeded in getting active output device descriptors, AudioDeviceDescriptors: ${JSON.stringify(audioDeviceDescriptors)}.`);
    for (let i = 0; i < audioDeviceDescriptors.length; i++) {
      console.info(`Active Device ${i} - id: ${audioDeviceDescriptors[i].id}`);
      console.info(`Active Device ${i} - name: ${audioDeviceDescriptors[i].name}`);
      console.info(`Active Device ${i} - type: ${audioDeviceDescriptors[i].deviceType}`);
      console.info(`Active Device ${i} - role: ${audioDeviceDescriptors[i].deviceRole}`);
      console.info(`Active Device ${i} - address: ${audioDeviceDescriptors[i].address}`);
    }
  }).catch((err: BusinessError) => {
    console.error(`Failed to get active output device descriptors. Code: ${err.code}, message: ${err.message}`);
  });
}
```
<!--DelEnd-->

## Related Topics

- [Switching Audio Output Devices](audio-output-device-switcher.md)
- [Querying and Listening for Audio Input Devices](audio-input-device-management.md)
- [Handling Output Device Changes Gracefully](audio-output-device-change.md)
