---
kits: ["Audio Kit"]
description: "Pause playback appropriately when an audio stream output device changes; monitor output device change events to obtain the reason and adapt playback for headset disconnection and device switching using the samples."
keywords: [output device change, outputDeviceChangeWithInfo, currentOutputDeviceChanged, AudioStreamDeviceChangeReason, headset disconnection, Bluetooth disconnection, device unavailable, playback pause, music interruption]
doctype: guide
status: active
---
# Handling Output Device Changes Gracefully
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @songshenke-->
<!--Designer: @zhanganxiang1-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=8c8af514331f54a28834a342645982d5390c6b7e translatedAt=2026-12-03T08:47:25.495Z nl=1 -->

You can listen for audio output device changes and implement appropriate responses. For example, if the output device disconnects during music playback, the application should pause playback immediately to avoid disrupting the user.

You can use [on('outputDeviceChangeWithInfo')](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#onoutputdevicechangewithinfo11) of **AudioRenderer** or [on('currentOutputDeviceChanged')](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#oncurrentoutputdevicechanged20) of **AudioSessionManager** to listen for changes in the audio output device and the associated reason. When the audio output device is changed due to the online/offline status change, forcible user selection, device preemption, or device selection strategy change, the system uses this API to notify the application of the change, including the audio output device information and change reason.

## Audio Output Device Information

The audio device change information returned by [on('outputDeviceChangeWithInfo')](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#onoutputdevicechangewithinfo11) of **AudioRenderer** or [on('currentOutputDeviceChanged')](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#oncurrentoutputdevicechanged20) of **AudioSessionManager** contains the audio output device information, delivered as an array. Typically, this array contains information about only one device. For details, please refer to [AudioDeviceDescriptors](../../reference/apis-audio-kit/arkts-apis-audio-t.md#audiodevicedescriptors) (device information list).

## Device Change Reason

> **NOTE**
> 
> The reason for a device change is provided by [AudioStreamDeviceChangeReason](../../reference/apis-audio-kit/arkts-apis-audio-e.md#audiostreamdevicechangereason11). Handle services according to the reason in the callback; do not treat every device connection or disconnection as a change to the current output device. See the API reference for the supported version of each enum value.

- **REASON_NEW_DEVICE_AVAILABLE**: A new device is available.

  **Trigger conditions**:

  Typical Bluetooth devices (such as headsets, smart glasses, speakers, and telematics devices) are connected; Bluetooth devices that support wear detection (such as headsets and smart glasses) are put on; wired devices (such as 3.5mm headsets, Type-C headsets, USB headsets, and USB speakers) are plugged in; distributed devices are brought online.

- **REASON_OLD_DEVICE_UNAVAILABLE**: The old device is unavailable.

  When this reason is reported, the application should consider pausing audio playback.

  **Trigger conditions**:

  Typical Bluetooth devices (such as headsets, smart glasses, speakers, and telematics devices) are disconnected; Bluetooth devices that support wear detection (such as headsets and smart glasses) are taken off; wired devices (such as 3.5mm headsets, Type-C headsets, USB headsets, and USB speakers) are unplugged; distributed devices are brought offline.

  The handling suggestions for typical service scenarios are as follows:

  - Gaming scenario: Do not pause audio playback.
  - Audiobook scenario: Pause audio playback.
  - Music scenario: Pause audio playback.
  - Video scenario: Pause audio playback.

  > **NOTE**
  > 
  > If the application has activated an audio session, pause playback and then call [deactivateAudioSession](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#deactivateaudiosession12) to deactivate it. Otherwise, playback in other applications may be affected.

- **REASON_OVERRODE**: The user forcibly selects a device.

  **Trigger conditions**:

  The user selects another audio output device from the UI, and selects to answer a cellular or VoIP call from the peripheral.

- **REASON_UNKNOWN**: Unknown reason.

  Check for other conditions and handle them according to the service state. Avoid unconditionally starting or resuming playback.

## Example

The following examples are code snippets. You can get the [complete sample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRoutingAndVolumeSample) via the link at the bottom right of the sample code.

### AudioRenderer Sample

Use this approach when the application plays audio directly through AudioRenderer and needs to handle device changes, such as headset disconnection, for that stream. Register the listener on the specific AudioRenderer instance. Use the device information and change reason in the callback to handle the stream associated with that instance.

> **NOTE**
> 
> The example omits audio data writing, playback startup, and UI updates. Set `usage` to match the actual service. For example, use the appropriate media usage for music playback. Do not change the stream usage just to listen for device changes.

  <!-- @[onOutputDeviceChangeWithInfo](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRoutingAndVolumeSample/entry/src/main/ets/pages/AudioOutputDeviceChange.ets) -->  
  
  ``` TypeScript
  import { audio } from '@kit.AudioKit';
  import { BusinessError } from '@kit.BasicServicesKit';
  // ...
  
  let audioRenderer: audio.AudioRenderer | undefined = undefined;
  let audioStreamInfo: audio.AudioStreamInfo = {
    samplingRate: audio.AudioSamplingRate.SAMPLE_RATE_48000, // Sampling rate.
    channels: audio.AudioChannel.CHANNEL_2, // Channel.
    sampleFormat: audio.AudioSampleFormat.SAMPLE_FORMAT_S16LE, // Sampling format.
    encodingType: audio.AudioEncodingType.ENCODING_TYPE_RAW // Encoding format.
  };
  let audioRendererInfo: audio.AudioRendererInfo = {
    usage: audio.StreamUsage.STREAM_USAGE_VOICE_COMMUNICATION, // Audio stream usage type: voice communication. Configure it based on the service scenario. For details, see StreamUsage.
    rendererFlags: 0 // AudioRenderer flag.
  };
  let audioRendererOptions: audio.AudioRendererOptions = {
    streamInfo: audioStreamInfo,
    rendererInfo: audioRendererInfo
  };
  // ...
  
    // Create an AudioRenderer instance.
    audio.createAudioRenderer(audioRendererOptions, (err, renderer) => {
      if (!err) {
        console.info('Succeeded in creating audio renderer.');
        // ...
        audioRenderer = renderer;
        // ...
      } else {
        console.error(`Failed to create audio renderer. Code: ${err.code}, message: ${err.message}`);
        // ...
      }
    });
    // ...
  
    try {
      audioRenderer?.on('outputDeviceChangeWithInfo', (deviceChangeInfo: audio.AudioStreamDeviceChangeInfo) => {
        console.info(`Succeeded in using on function. AudioStreamDeviceChangeInfo: ${JSON.stringify(deviceChangeInfo)}`);
        // ...
        switch (deviceChangeInfo.changeReason) {
          case audio.AudioStreamDeviceChangeReason.REASON_OLD_DEVICE_UNAVAILABLE:
            // Respond to the device unavailable event. If the application is playing, pause playback and update the UX.
            audioRenderer?.pause();
            break;
          case audio.AudioStreamDeviceChangeReason.REASON_NEW_DEVICE_AVAILABLE:
            // The application responds to the device availability event based on the service status.
            break;
          case audio.AudioStreamDeviceChangeReason.REASON_OVERRODE:
            // The application responds to the forcible device selection event based on the service status.
            break;
          case audio.AudioStreamDeviceChangeReason.REASON_UNKNOWN:
            // The application responds to the unknown reason event based on the service status.
            break;
        }
      });
    } catch (err) {
      let error = err as BusinessError;
      console.error(`Failed to use on function. Code: ${error.code}, message: ${error.message}`);
      // ...
    }
  ```

### AudioSessionManager Sample

Use this approach when the application manages audio focus through AudioSession and needs to adjust playback when the current output device changes. Unlike the AudioRenderer example, the listener is registered on AudioSessionManager. Applications that use a player SDK without holding an AudioRenderer object can also use this approach.

> **NOTE**
> 
> The following example uses AudioRenderer as the playback object that performs the pause. AudioSessionManager provides device change notifications; it does not pause the player. Update the UI after playback is successfully paused, and maintain the existing playback state when a notification recommends continuing playback. To unsubscribe from this service, pass `off` the same callback function used to register with `on`.

  <!-- @[onCurrentOutputDeviceChanged](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRoutingAndVolumeSample/entry/src/main/ets/pages/AudioOutputDeviceChange.ets) -->  
  
  ``` TypeScript
  import { audio } from '@kit.AudioKit';
  import { BusinessError } from '@kit.BasicServicesKit';
  // ...
  
  let audioRenderer: audio.AudioRenderer | undefined = undefined;
  let audioStreamInfo: audio.AudioStreamInfo = {
    samplingRate: audio.AudioSamplingRate.SAMPLE_RATE_48000, // Sampling rate.
    channels: audio.AudioChannel.CHANNEL_2, // Channel.
    sampleFormat: audio.AudioSampleFormat.SAMPLE_FORMAT_S16LE, // Sampling format.
    encodingType: audio.AudioEncodingType.ENCODING_TYPE_RAW // Encoding format.
  };
  let audioRendererInfo: audio.AudioRendererInfo = {
    usage: audio.StreamUsage.STREAM_USAGE_VOICE_COMMUNICATION, // Audio stream usage type: voice communication. Configure it based on the business scenario. For details, see StreamUsage.
    rendererFlags: 0 // AudioRenderer flag.
  };
  let audioRendererOptions: audio.AudioRendererOptions = {
    streamInfo: audioStreamInfo,
    rendererInfo: audioRendererInfo
  };
  
  let audioSessionManager = audio.getAudioManager().getSessionManager();
  // ...
  
    // Create an AudioRenderer instance.
    audio.createAudioRenderer(audioRendererOptions, (err, renderer) => {
      if (!err) {
        console.info('Succeeded in creating audio renderer.');
        // ...
        audioRenderer = renderer;
        // ...
      } else {
        console.error(`Failed to create audio renderer. Code: ${err.code}, message: ${err.message}`);
        // ...
      }
    });
    // ...
  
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
  
    try {
      // Subscribe to audio output device changes, carrying the change reason.
      audioSessionManager.on('currentOutputDeviceChanged', async (deviceChangeInfo: audio.CurrentOutputDeviceChangedEvent) => {
        console.info(`Succeeded in using on function. AudioStreamDeviceChangeInfo: ${JSON.stringify(deviceChangeInfo)}`);
        // ...
        switch (deviceChangeInfo.changeReason) {
          case audio.AudioStreamDeviceChangeReason.REASON_OLD_DEVICE_UNAVAILABLE:
            // Respond to the device unavailable event. If the application is playing content, pause the playback and update the UX.
            audioRenderer?.pause();
            console.info('REASON_OLD_DEVICE_UNAVAILABLE, pause audio is recommended');
            break;
          case audio.AudioStreamDeviceChangeReason.REASON_NEW_DEVICE_AVAILABLE:
            // The application responds to the device availability event based on the service status.
            break;
          case audio.AudioStreamDeviceChangeReason.REASON_OVERRODE:
            // The application responds to the forcible device selection event based on the service status.
            break;
          case audio.AudioStreamDeviceChangeReason.REASON_UNKNOWN:
            // The application responds to the unknown reason event based on the service status.
            break;
        }
      });
    } catch (err) {
      let error = err as BusinessError;
      console.error(`Failed to use on function. Code: ${error.code}, message: ${error.message}`);
      // ...
    }
  ```

## Related Topics

- [Querying and Listening for Audio Output Devices](audio-output-device-management.md)
- [Switching Audio Output Devices](audio-output-device-switcher.md)
- [Troubleshooting Silent Playback Issues](audio-playback-no-sound-troubleshooting.md)