---
kits: ["Audio Kit"]
description: "Use AudioSessionManager in ArkTS to manage audio sessions, customize focus strategies, and monitor session states for short videos, live streaming, gaming, and VoIP."
keywords: [audio session, custom focus strategy, session strategy, session activation, focus development, AudioSession, ConcurrencyMode]
doctype: guide
status: active
---
# Audio Session Management (ArkTS)
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @LauJianghu-->
<!--Designer: @hao-liangfei-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=d0492e135d62c5dd140aecacde5f4bf9458a51ae translatedAt=2026-12-03T08:47:25.495Z nl=1 -->

In the scenario where multiple audio streams are concurrently playing, the system has preset a default [audio focus strategy](audio-playback-concurrency.md#audio-focus-strategy) for unified audio focus management across all audio streams (including playback and recording).

When the default focus strategy provided by the system cannot meet app requirements, you can use the APIs provided by audio session management to manage the focus of audio streams within the app, customize the focus strategy for audio streams, and adjust the timing for releasing audio focus to meet specific needs. The sample code in this document is all ArkTS. If you need to use OHAudio for development, see [Using OHAudio for Audio Session (C/C++)](using-ohaudio-for-session.md).

Audio session management provides two focus management approaches: [Independent Focus Management](#independent-focus-management) and [Unified Focus Management](#unified-focus-management). You can choose an appropriate focus management approach based on your own business requirements.

The [Audio Session Strategy](#audio-session-strategy) set by either approach takes effect on all streams, and the activation and release timing is the same: activate before audio stream playback and release after it stops.

| Aspect | Independent Focus Management | Unified Focus Management |
|:---|:---|:---|
| Focus management approach | AudioSession does not hold focus; each audio stream requests and releases focus independently. | AudioSession holds focus in a unified manner and manages the focus request and release of audio streams. |
| Applicable audio stream types | Applicable to both playback streams and recording streams. | Applicable to playback streams (except STREAM_USAGE_ALARM, STREAM_USAGE_NOTIFICATION, STREAM_USAGE_ACCESSIBILITY, and so on); not applicable to recording streams. |

The audio session APIs can be used to implement the following features:

- [Independent focus management](#independent-focus-management): The system default focus strategy cannot meet the current app requirements, and only the focus strategy of the audio stream needs to be adjusted.

  **Typical scenario:** When an app plays a short video, it interrupts background music. The app expects the background music to automatically resume after its own audio stream stops. This scenario requires the app to activate the audio session before starting the audio stream and deactivate the audio session after the audio stream stops.

- [Unified focus management](#unified-focus-management): Multiple audio streams need to be started and the continuity of the playback process must be ensured, so as to prevent other apps' audio from resuming due to focus release when audio streams switch.

  **Typical scenario:** When an app plays multiple audio clips consecutively, during the gaps between clips, the app does not want other affected background audio to automatically resume. Instead, it wants to maintain audio focus continuity throughout the entire playback process. This scenario requires the app to activate the audio session before the entire playback process starts and deactivate the audio session after the entire playback process ends.

> **NOTE**
>
> - The audio concurrency strategy priority is: STOP > PAUSE > DUCK > PLAYBOTH. When the specified audio session strategy has a higher priority than the default concurrency strategy, the specified audio session strategy will not take effect.
> - Before starting audio playback or recording, ensure that the audio session is already activated. Otherwise, the custom focus strategy of the audio session will not take effect. If the app uses asynchronous APIs, pay extra attention to the timing of asynchronous operations.

## Obtaining an Audio Session Manager

Before using any APIs of AudioSessionManager, you must call [getSessionManager](../../reference/apis-audio-kit/arkts-apis-audio-AudioManager.md#getsessionmanager12) to obtain a singleton AudioSessionManager instance.

For OHAudio development, see [Obtaining an Audio Session Manager](using-ohaudio-for-session.md#obtaining-an-audio-session-manager).

<!-- @[get_session_manager](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioSessionSampleJS/entry/src/main/ets/pages/Index.ets) --> 

``` TypeScript
import { audio } from '@kit.AudioKit';
// ...

let audioManager = audio.getAudioManager();
// Create an audio session manager.
let audioSessionManager: audio.AudioSessionManager = audioManager.getSessionManager();
```

## Audio Session Strategy

When activating an AudioSession, you must first specify an audio session strategy ([AudioSessionStrategy](../../reference/apis-audio-kit/arkts-apis-audio-i.md#audiosessionstrategy12)). You can specify different audio session strategies by setting the audio concurrency mode ([AudioConcurrencyMode](../../reference/apis-audio-kit/arkts-apis-audio-e.md#audioconcurrencymode12)).

For OHAudio development, see Audio Session Strategy ([OH_AudioSession_Strategy](../../reference/apis-audio-kit/capi-ohaudio-oh-audiosession-strategy.md)).

The system preset audio concurrency modes are as follows:

- Default mode (CONCURRENCY_DEFAULT): The system default [audio focus strategy](audio-playback-concurrency.md#audio-focus-strategy).

- Concurrency mode (CONCURRENCY_MIX_WITH_OTHERS): Plays concurrently with other audio streams.

  **Typical scenarios:**
  - When an app plays music, it may be interrupted by subsequent music or video. The app expects its own audio stream to play concurrently with the subsequent music or video. (This scenario requires the app to activate the AudioSession before starting the audio stream.)

  - When an app records audio, it interrupts background music or video that is playing. The app expects its own audio stream to play concurrently with the background music or video. (This scenario requires the app to activate the AudioSession before starting the audio stream.)

- Duck mode (CONCURRENCY_DUCK_OTHERS): Plays concurrently with other audio streams and reduces the volume of other audio streams.

  **Typical scenario:** When an app plays game sound effects, it plays concurrently with background music. The app expects to lower the volume of the background music while playing concurrently with it. (This scenario requires the app to activate the AudioSession before starting the audio stream.)

- Pause mode (CONCURRENCY_PAUSE_OTHERS): Pauses other audio streams and notifies them to resume after the focus is released.

  **Typical scenario:** When an app plays a short video, it interrupts background music that is playing. The app expects the background music to automatically resume after its own audio stream stops. (This scenario requires the app to activate the AudioSession before starting the audio stream and deactivate the AudioSession after the audio stream stops.)

> **NOTE**
>
> - When an app uses the above modes through AudioSession, the system will try its best to satisfy the focus strategy, but it may not be fully guaranteed in all scenarios.
> - The concurrency mode (CONCURRENCY_MIX_WITH_OTHERS) takes effect both when the current app requests focus and when other apps subsequently request focus. The duck mode (CONCURRENCY_DUCK_OTHERS) and pause mode (CONCURRENCY_PAUSE_OTHERS) take effect only when the current app requests focus. When other apps subsequently request focus, their concurrency modes take precedence.

## Independent Focus Management

When the system default focus strategy cannot meet the current app requirements, you can modify the focus strategy by specifying an [Audio Session Strategy](#audio-session-strategy) and then activating the AudioSession.

After the AudioSession is successfully activated, new audio streams started by the app will follow the modified focus strategy.

For OHAudio development, see [Using OHAudio for Audio Session (C/C++)](using-ohaudio-for-session.md).

> **NOTE**
> 
> When the AudioSession is deactivated due to timeout, the audio streams that were ducked by it will trigger an unduck operation, and the audio streams that were paused by it will trigger a stop operation.

### AudioSession Deactivation Event

When using AudioSession, it is recommended that you listen for the audio session deactivation event (AudioSessionDeactivatedEvent). When the AudioSession is deactivated (not proactively), the app receives this event notification. You can perform corresponding operations based on your service requirements, for example, releasing resources or reactivating the AudioSession.

The audio session deactivation event (AudioSessionDeactivatedEvent) contains the `AudioSessionDeactivatedReason` parameter, which identifies the specific reason for session deactivation (such as focus preemption or timeout).

1. App focus preempted (DEACTIVATED_LOWER_PRIORITY): When all audio streams of the app have their focus preempted by other apps, the AudioSession is deactivated at the same time.

2. Timeout (DEACTIVATED_TIMEOUT): If the AudioSession is in the activated state but the app has no audio stream running, the AudioSession will be deactivated after a specified period due to timeout.

> **NOTE**
> 
> The audio session deactivation event (`AudioSessionDeactivatedEvent`) only notifies the application that the audio session has been deactivated; it does not indicate the interruption state of an individual audio stream. To listen for stream interruptions, use [on('audioInterrupt')](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#onaudiointerrupt9) for playback streams or [on('audioInterrupt')](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md#onaudiointerrupt10) for recording streams.

### How to Develop

1. Specify an audio session strategy (AudioSessionStrategy) and activate the audio session.

   You can call [activateAudioSession](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#activateaudiosession12) to activate the audio session of the current app.

   When activating the AudioSession, you must specify an [Audio Session Strategy](#audio-session-strategy). The strategy contains the **concurrencyMode** parameter, which is of the [AudioConcurrencyMode](../../reference/apis-audio-kit/arkts-apis-audio-e.md#audioconcurrencymode12) type and is used to declare the audio concurrency strategy.

   <!-- @[activate_audio_session_v1](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioSessionSampleJS/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
   import { audio } from '@kit.AudioKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   // ...
   
     // Set the audio concurrency mode.
     let strategy: audio.AudioSessionStrategy = {
       concurrencyMode: audio.AudioConcurrencyMode.CONCURRENCY_MIX_WITH_OTHERS
     };
   
     // Activate the audio session.
     audioSessionManager.activateAudioSession(strategy).then(() => {
       console.info('Succeeded in activating audio session.');
       // ...
     }).catch((err: BusinessError) => {
       console.error(`Failed to activate audio session. Code: ${err.code}, message: ${err.message}`);
       // ...
     });
   ```

2. Check whether the audio session is activated (optional).

   You can call [isAudioSessionActivated](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#isaudiosessionactivated12) to check whether the audio session of the current app is activated.

   <!-- @[is_audio_session_activated](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioSessionSampleJS/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
   // Query whether the audio session is activated.
   let isActivated = audioSessionManager.isAudioSessionActivated();
   ```

3. Listen for audio session deactivation events (optional).

   You can call [on('audioSessionDeactivated')](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#onaudiosessiondeactivated12) to listen for audio session deactivation events ([AudioSessionDeactivatedEvent](../../reference/apis-audio-kit/arkts-apis-audio-i.md#audiosessiondeactivatedevent12)).

   When the AudioSession is deactivated (not proactively), the app receives an audio session deactivation event ([AudioSessionDeactivatedEvent](../../reference/apis-audio-kit/arkts-apis-audio-i.md#audiosessiondeactivatedevent12)), which contains the audio session deactivation reason ([AudioSessionDeactivatedReason](../../reference/apis-audio-kit/arkts-apis-audio-e.md#audiosessiondeactivatedreason12)).

   Upon this event, the application can perform operations based on service requirements, for example, releasing resources or reactivating the audio session.

   You can call [off('audioSessionDeactivated')](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#offaudiosessiondeactivated12) to cancel listening for audio session deactivation events.

   <!-- @[on_audio_session_deactivated](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioSessionSampleJS/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
   import { audio } from '@kit.AudioKit';
   // ...
   
     // Monitor the audio session deactivation event.
     audioSessionManager.on('audioSessionDeactivated', (audioSessionDeactivatedEvent: audio.AudioSessionDeactivatedEvent) => {
       // ...
       console.info(`Succeeded in using on function. AudioSessionDeactivatedEvent: ${JSON.stringify(audioSessionDeactivatedEvent)}`);
     });
   ```

4. Deactivate the audio session.

   You can call [deactivateAudioSession](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#deactivateaudiosession12) to deactivate the audio session of the current app.

   > **NOTE**
   >
   > After the AudioSession is deactivated, new audio streams started by the app will follow the default focus strategy.

   <!-- @[deactivate_audio_session_v1](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioSessionSampleJS/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
   import { BusinessError } from '@kit.BasicServicesKit';
   // ...
   
     // Deactivate the audio session.
     // ...
     audioSessionManager.deactivateAudioSession().then(() => {
       console.info('Succeeded in deactivating audio session.');
       // ...
     }).catch((err: BusinessError) => {
       console.error(`Failed to deactivate audio session. Code: ${err.code}, message: ${err.message}`);
       // ...
     });
   ```

### Complete Sample Code

The following shows the sample code for independent focus management for audio streams.

<!-- @[audio_session_v1](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioSessionSampleJS/entry/src/main/ets/pages/Index.ets) -->

``` TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
// ...

let audioManager = audio.getAudioManager();
// Create an audio session manager.
let audioSessionManager: audio.AudioSessionManager = audioManager.getSessionManager();
// ...
  // Set the audio concurrency mode.
  let strategy: audio.AudioSessionStrategy = {
    concurrencyMode: audio.AudioConcurrencyMode.CONCURRENCY_MIX_WITH_OTHERS
  };

  // Activate the audio session.
  audioSessionManager.activateAudioSession(strategy).then(() => {
    console.info('Succeeded in activating audio session.');
    // ...
  }).catch((err: BusinessError) => {
    console.error(`Failed to activate audio session. Code: ${err.code}, message: ${err.message}`);
    // ...
  });

  // Check whether the audio session is activated.
  let isActivated = audioSessionManager.isAudioSessionActivated();

  // Monitor the audio session deactivation event.
  audioSessionManager.on('audioSessionDeactivated', (audioSessionDeactivatedEvent: audio.AudioSessionDeactivatedEvent) => {
    // ...
    console.info(`Succeeded in using on function. AudioSessionDeactivatedEvent: ${JSON.stringify(audioSessionDeactivatedEvent)}`);
  });

  if (isActivated) {
    // After the audio session is activated, the application can perform audio playback, pause, stop, release, and other operations here.
  }
  // ...

  // Stop monitoring the audio session deactivation event.
  audioSessionManager.off('audioSessionDeactivated');

  // ...
  // Deactivate the audio session.
  // ...
  audioSessionManager.deactivateAudioSession().then(() => {
    console.info('Succeeded in deactivating audio session.');
    // ...
  }).catch((err: BusinessError) => {
    console.error(`Failed to deactivate audio session. Code: ${err.code}, message: ${err.message}`);
    // ...
  });
```

## Unified Focus Management

When an app needs to start multiple audio streams and ensure process continuity, you can request focus through AudioSession to ensure the continuity of multi-audio-stream playback.

When activating the AudioSession, the system requests the corresponding audio focus based on the [Audio Session Scene](#audio-session-scene) selected by the app, and the AudioSession holds the focus. Subsequent playback streams started by the app through AudioRenderer will no longer request audio focus.

For OHAudio development, see [Using OHAudio for Audio Session (C/C++)](using-ohaudio-for-session.md).

Typical usage scenarios are as follows:
- When swiping through multiple short videos, frequent focus requests and releases by multiple audio streams may cause audio leakage. Using AudioSession to request focus once can avoid frequent focus requests and releases during the playback of multiple audio streams, thereby preventing audio leakage.
- In a VoIP call scenario, you may need to start a ringtone stream, a recording stream, and a playback stream. These audio streams have different focus priorities, and some may be interrupted by audio streams from other apps. To maintain the continuity of the service experience, you can use AudioSession to request focus and prevent audio streams from being interrupted.
- An app uses a player SDK to play audio streams, does not hold an AudioRenderer object, but wants to listen for focus changes.

> **NOTE**
>
> - The focus requested through AudioSession is application-level. If the app contains different modules, coordinate them properly to avoid a situation where one module requests focus through AudioSession while another module's audio stream is affected by AudioSession focus management, producing unexpected results.
> - Focus requested through AudioSession takes effect only on playback streams, and does not take effect on recording streams and some playback streams (such as STREAM_USAGE_ALARM, STREAM_USAGE_NOTIFICATION, and STREAM_USAGE_ACCESSIBILITY).
> - If AudioSessionScene is dynamically modified during AudioSession activation, call activateAudioSession again for the change to take effect.
> - After focus is requested through AudioSession, the focus is held by AudioSession. After the current playback scenario ends, you must proactively deactivate AudioSession to release the focus, so as to avoid abnormal focus holding caused by unreleased focus after the playback stream stops.

### Audio Session Scene

When an audio session holds audio focus on behalf of its streams, the system provides the following audio session scenes. Before activating AudioSession, call [setAudioSessionScene](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#setaudiosessionscene20) to set the scene. On subsequent activation, the system requests audio focus based on the selected scene.

| Name | Value | Matching StreamUsage | Description | Applicable Scenario |
| :--------------------- |:--|:---------------|:--------|:----------|
| AUDIO_SESSION_SCENE_MEDIA | 0 | STREAM_USAGE_MUSIC, STREAM_USAGE_MOVIE, STREAM_USAGE_AUDIOBOOK | Media audio session scene. | Media playback scenarios that frequently request and release focus, such as swiping through short videos, or that require focus change notifications without holding an AudioRenderer object.<br>**Note:** Supported since API version 20. |
| AUDIO_SESSION_SCENE_GAME | 1 | STREAM_USAGE_GAME | Game audio session scene. | Game audio scenarios such as background music and voiceovers.<br>**Note:** Supported since API version 20. |
| AUDIO_SESSION_SCENE_VOICE_COMMUNICATION | 2 | STREAM_USAGE_RINGTONE, STREAM_USAGE_VOICE_COMMUNICATION, STREAM_USAGE_VIDEO_COMMUNICATION | VoIP voice call audio session scene. | Call scenarios that require a ringtone stream to start alongside a VoIP call.<br>**Note:** Supported since API version 20. |
| AUDIO_SESSION_SCENE_VOICE_MESSAGE | 3 | STREAM_USAGE_VOICE_MESSAGE | Voice message audio session scene. | Voice message playback in chat apps.<br>**Note:** Supported since API version 26.0.1. |

> **NOTE**
>
> If you do not use an audio session scene (AudioSessionScene) that matches the audio stream type (StreamUsage), the behavior of the audio stream may be inconsistent with expectations, causing the focus strategy to fail or playback to be abnormal.

### Listening for AudioSession Focus and State Change Events

The focus requested by AudioSession and the focus requested by AudioRenderer have equal status.

You can call [on('audioSessionStateChanged')](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#onaudiosessionstatechanged20) to listen for AudioSession focus and state changes. To maintain state consistency between the app and the system and ensure a good user experience, you should listen for AudioSession focus state events and respond accordingly when the focus changes.

[on('audioSessionStateChanged')](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#onaudiosessionstatechanged20) includes the information of [AudioSession deactivation event](#audiosession-deactivation-event). When [unified focus management](#unified-focus-management) is used, you do not need to additionally listen for audio session deactivation events (`AudioSessionDeactivatedEvent`).

> **NOTE**
>
> If the app also registers focus event listeners for AudioRenderer, note the following two points:
> - The app receives callbacks for AudioSession focus state changes and AudioRenderer focus changes ([InterruptEvent](../../reference/apis-audio-kit/arkts-apis-audio-i.md#interruptevent9)). Handle these callbacks as needed.
> - When the AudioSession focus changes from paused to resumed, the system sends the focus resume event only to AudioSession, not to AudioRenderer. To resume playback, you must perform the following operations in order:
>    1. Call [setAudioSessionScene](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#setaudiosessionscene20) to set the corresponding audio session scenario.
>    2. Call [activateAudioSession](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#activateaudiosession12) to activate AudioSession.
>    3. Call [start](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#start8) to resume playback.

### How to Develop

1. Specify an audio session scene (AudioSessionScene) and strategy (AudioSessionStrategy) and activate the audio session.

   The app requests focus through AudioSession. First, call [setAudioSessionScene](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#setaudiosessionscene20) to set the scene parameters, and then call [activateAudioSession](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#activateaudiosession12) to activate the AudioSession. When the AudioSession is activated, the system requests the corresponding audio focus based on the audio session scene selected by the app.

   > **NOTE**
   >
   > - When the AudioSession is activated, the system requests the corresponding audio focus based on the audio session scene selected by the app. Subsequent playback streams started by the app through AudioRenderer will no longer request audio focus.
   > - If the app already has a running audio playback stream when activating the AudioSession, the system releases the focus held by that playback stream and the AudioSession manages it uniformly.

   <!-- @[activate_audio_session_v2](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioSessionSampleJS/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
   import { audio } from '@kit.AudioKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   // ...
   
     // The application sets an appropriate audio session scenario based on its business scenario. When AudioSession is activated, the system requests the corresponding audio focus based on the selected audio session scenario.
     audioSessionManager.setAudioSessionScene(audio.AudioSessionScene.AUDIO_SESSION_SCENE_MEDIA);
     // ...
   
     // Set the audio session strategy.
     let strategy: audio.AudioSessionStrategy = {
       concurrencyMode: audio.AudioConcurrencyMode.CONCURRENCY_MIX_WITH_OTHERS
     };
   
     // Activate AudioSession.
     audioSessionManager.activateAudioSession(strategy).then(() => {
       console.info('Succeeded in activating audio session.');
       // ...
     }).catch((err: BusinessError) => {
       console.error(`Failed to activate audio session. Code: ${err.code}, message: ${err.message}`);
       // ...
     });
   ```

2. Check whether the audio session is activated (optional).

   You can call [isAudioSessionActivated](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#isaudiosessionactivated12) to check whether the audio session of the current app is activated.

   <!-- @[is_audio_session_activated](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioSessionSampleJS/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
   // Query whether the audio session is activated.
   let isActivated = audioSessionManager.isAudioSessionActivated();
   ```

3. Listen for AudioSession focus state change events.

   You can call [on('audioSessionStateChanged')](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#onaudiosessionstatechanged20) to listen for AudioSession focus and state changes.

   <!-- @[on_audio_session_state_changed](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioSessionSampleJS/entry/src/main/ets/pages/Index.ets) --> 
   
   ``` TypeScript
   import { audio } from '@kit.AudioKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   // ...
   
     // Monitor AudioSession focus and state change events.
     let audioSessionStateChangedCallback = (audioSessionStateChangedEvent: audio.AudioSessionStateChangedEvent) => {
       // ...
       console.info(`hint of audioSessionStateChanged: ${audioSessionStateChangedEvent.stateChangeHint} `);
   
       switch (audioSessionStateChangedEvent.stateChangeHint) {
         case audio.AudioSessionStateChangeHint.AUDIO_SESSION_STATE_CHANGE_HINT_PAUSE:
           // This branch indicates that the system has paused the audio stream, and the application must switch to the audio paused state.
           // Temporarily loses focus: AudioSession is deactivated and releases the focus, and playback of all audio streams of the application stops. Therefore, after the application receives the Resume callback, it must reactivate AudioSession and resume the audio streams that need to continue playing.
           break;
         case audio.AudioSessionStateChangeHint.AUDIO_SESSION_STATE_CHANGE_HINT_RESUME:
           // This branch indicates that the system releases the pause operation on the AudioSession focus.
           break;
         case audio.AudioSessionStateChangeHint.AUDIO_SESSION_STATE_CHANGE_HINT_STOP:
           // This branch indicates that the system has stopped the audio stream (permanently loses focus). To keep the state consistent, the application must switch to the audio paused state.
           // Permanently loses focus: AudioSession is deactivated and releases the focus, and playback of all audio streams of the application stops. No further audio focus events will be received, and resuming playback requires the user to trigger it proactively.
           break;
         case audio.AudioSessionStateChangeHint.AUDIO_SESSION_STATE_CHANGE_HINT_TIME_OUT_STOP:
           // This branch indicates that because no audio stream has been playing for a long time, the system has stopped AudioSession (permanently loses focus), and the application must switch to the audio stopped state.
           // Permanently loses focus: No further audio focus events will be received, and resuming playback requires the user to trigger it proactively.
           break;
         case audio.AudioSessionStateChangeHint.AUDIO_SESSION_STATE_CHANGE_HINT_DUCK:
           // This branch indicates that the system has lowered the volume of all playing audio streams of the application (to 20% of the normal volume by default).
           break;
         case audio.AudioSessionStateChangeHint.AUDIO_SESSION_STATE_CHANGE_HINT_UNDUCK:
           // This branch indicates that the system has restored the volume of all playing audio streams of the application to normal.
           break;
         case audio.AudioSessionStateChangeHint.AUDIO_SESSION_STATE_CHANGE_HINT_MUTE_SUGGESTION:
           // This branch indicates that another application starts playing non-mixing audio, and the system can decide whether to mute.
           break;
         case audio.AudioSessionStateChangeHint.AUDIO_SESSION_STATE_CHANGE_HINT_UNMUTE_SUGGESTION:
           // This branch indicates that the non-mixing audio playback of another application ends, and the system can decide whether to unmute.
           break;
         case audio.AudioSessionStateChangeHint.AUDIO_SESSION_STATE_CHANGE_HINT_MUTE:
           // This branch indicates that the system has muted all playing audio streams of the application.
           break;
         case audio.AudioSessionStateChangeHint.AUDIO_SESSION_STATE_CHANGE_HINT_UNMUTE:
           // This branch indicates that the system has unmuted all playing audio streams of the application.
           break;
         default:
           break;
       }
     };
   
     audioSessionManager.on('audioSessionStateChanged', audioSessionStateChangedCallback);
   ```

4. Deactivate the audio session.

   You can call [deactivateAudioSession](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#deactivateaudiosession12) to deactivate the audio session of the current app.

   > **NOTE**
   >
   > When the AudioSession is deactivated, the system releases the focus requested by the AudioSession and stops all audio streams being played by the app.

   <!-- @[deactivate_audio_session_v2](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioSessionSampleJS/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
   import { BusinessError } from '@kit.BasicServicesKit';
   // ...
   
     // Deactivate AudioSession, that is, release the focus and deactivate all audio streams currently playing in the application.
     audioSessionManager.deactivateAudioSession().then(() => {
       console.info('Succeeded in deactivating audio session.');
       // ...
     }).catch((err: BusinessError) => {
       console.error(`Failed to deactivate audio session. Code: ${err.code}, message: ${err.message}`);
       // ...
     });
   ```

### Complete Sample Code

The following shows the sample code for unified focus management for an audio session.

<!-- @[audio_session_v2](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioSessionSampleJS/entry/src/main/ets/pages/Index.ets) --> 

``` TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
// ...

  // The application sets an audio session scenario suitable for its own business scenario. When AudioSession is activated, the system requests the corresponding audio focus based on the selected audio session scenario.
  audioSessionManager.setAudioSessionScene(audio.AudioSessionScene.AUDIO_SESSION_SCENE_MEDIA);
  // ...

  // Set the audio session strategy.
  let strategy: audio.AudioSessionStrategy = {
    concurrencyMode: audio.AudioConcurrencyMode.CONCURRENCY_MIX_WITH_OTHERS
  };

  // Activate AudioSession.
  audioSessionManager.activateAudioSession(strategy).then(() => {
    console.info('Succeeded in activating audio session.');
    // ...
  }).catch((err: BusinessError) => {
    console.error(`Failed to activate audio session. Code: ${err.code}, message: ${err.message}`);
    // ...
  });

  // Listen for AudioSession focus and state change events.
  let audioSessionStateChangedCallback = (audioSessionStateChangedEvent: audio.AudioSessionStateChangedEvent) => {
    // ...
    console.info(`hint of audioSessionStateChanged: ${audioSessionStateChangedEvent.stateChangeHint} `);

    switch (audioSessionStateChangedEvent.stateChangeHint) {
      case audio.AudioSessionStateChangeHint.AUDIO_SESSION_STATE_CHANGE_HINT_PAUSE:
        // This branch indicates that the system has paused the audio stream, and the application must switch to the audio paused state.
        // Temporary focus loss: AudioSession is deactivated and releases the focus, and playback of all audio streams of the application is stopped. Therefore, after the application receives the Resume callback, it must reactivate AudioSession and resume the audio streams that need to continue playing.
        break;
      case audio.AudioSessionStateChangeHint.AUDIO_SESSION_STATE_CHANGE_HINT_RESUME:
        // This branch indicates that the system releases the pause operation on the AudioSession focus.
        break;
      case audio.AudioSessionStateChangeHint.AUDIO_SESSION_STATE_CHANGE_HINT_STOP:
        // This branch indicates that the system has stopped the audio stream (permanent focus loss). To keep the state consistent, the application must switch to the audio paused state.
        // Permanent focus loss: AudioSession is deactivated and releases the focus, and playback of all audio streams of the application is stopped. No further audio focus events will be received, and resuming playback requires the user to trigger it proactively.
        break;
      case audio.AudioSessionStateChangeHint.AUDIO_SESSION_STATE_CHANGE_HINT_TIME_OUT_STOP:
        // This branch indicates that the system has stopped AudioSession (permanent focus loss) because no audio stream has been playing for a long time, and the application must switch to the audio stopped state.
        // Permanent focus loss: No further audio focus events will be received, and resuming playback requires the user to trigger it proactively.
        break;
      case audio.AudioSessionStateChangeHint.AUDIO_SESSION_STATE_CHANGE_HINT_DUCK:
        // This branch indicates that the system has lowered the volume of all playing audio streams of the application (to 20% of the normal volume by default).
        break;
      case audio.AudioSessionStateChangeHint.AUDIO_SESSION_STATE_CHANGE_HINT_UNDUCK:
        // This branch indicates that the system has restored the volume of all playing audio streams of the application to normal.
        break;
      case audio.AudioSessionStateChangeHint.AUDIO_SESSION_STATE_CHANGE_HINT_MUTE_SUGGESTION:
        // This branch indicates that another application starts playing non-mixing audio, and the system can decide whether to mute it.
        break;
      case audio.AudioSessionStateChangeHint.AUDIO_SESSION_STATE_CHANGE_HINT_UNMUTE_SUGGESTION:
        // This branch indicates that the non-mixing audio playback of another application ends, and the system can decide whether to unmute it.
        break;
      case audio.AudioSessionStateChangeHint.AUDIO_SESSION_STATE_CHANGE_HINT_MUTE:
        // This branch indicates that the system has muted all playing audio streams of the application.
        break;
      case audio.AudioSessionStateChangeHint.AUDIO_SESSION_STATE_CHANGE_HINT_UNMUTE:
        // This branch indicates that the system has unmuted all playing audio streams of the application.
        break;
      default:
        break;
    }
  };

  audioSessionManager.on('audioSessionStateChanged', audioSessionStateChangedCallback);

  // Check whether the audio session is activated.
  let isActivated = audioSessionManager.isAudioSessionActivated();

  if (isActivated) {
    // After the audio session is activated, the application can perform audio playback, pause, stop, release, and other operations here normally.
    // Based on the actual business, the application can start multiple AudioRenderer audio playback streams. The audio playback streams started here no longer hold the focus and are managed by AudioSession.
    // If multiple audio streams are playing simultaneously, pay special attention to the timing of AudioSession deactivation (deactivating AudioSession also releases all audio playback streams of the application).
  }
  // ...

  // When the business ends, stop listening for AudioSession focus and state change events.
  audioSessionManager.off('audioSessionStateChanged');
  // ...

  // Deactivate AudioSession, that is, release the focus and deactivate all audio streams currently being played by the application.
  audioSessionManager.deactivateAudioSession().then(() => {
    console.info('Succeeded in deactivating audio session.');
    // ...
  }).catch((err: BusinessError) => {
    console.error(`Failed to deactivate audio session. Code: ${err.code}, message: ${err.message}`);
    // ...
  });
```

## Setting Session-Level Recording Stream Mute Hint

Starting from API version 24, when an app has muted the recording stream in the current audio session on the service side, you can call [setCapturerMuteHint](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#setcapturermutehint24) to report this state to the system audio module. The system audio module adjusts its strategy based on the reported state to reduce power consumption. Note that this feature currently takes effect only on certain PCs/2-in-1 devices. This API does not actually trigger muting or perform mute processing on recording data. It only notifies the system audio module that the app has muted the recording stream in the current audio session. You still need to handle the recording data yourself, for example, by not sending captured data or by sending mute data.

This API can only be called when there is a running recording stream in the current audio session. Otherwise, error code `6800103` is returned. If a recording stream has both the stream-level mute hint API [AudioCapturer.setMuteHint](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md#setmutehint24) and the session-level mute hint API called, the stream-level setting takes precedence. Therefore, when the mute states of multiple recording streams in the app are consistent, you can use the session-level API for unified reporting. When the mute states of different recording streams are inconsistent, use the stream-level API for specific recording streams. If you create a Mic audio source recording stream to call the session-level API, you need to request the microphone permission `ohos.permission.MICROPHONE`. No system query API is currently provided. If you need to display the mute hint state on the UI, you must maintain the most recently set state yourself. In the following example, `muteHint` set to `true` indicates reporting a mute hint, and `false` indicates canceling the mute hint.

<!-- @[set_capturer_mute_hint](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioSessionSampleJS/entry/src/main/ets/pages/Index.ets) -->

``` TypeScript
try {
  await audioSessionManager.setCapturerMuteHint(muteHint);
  console.info(`setCapturerMuteHint ${muteHint} success.`);
  // ...
} catch (err) {
  let error = err as BusinessError;
  console.error(`setCapturerMuteHint ${muteHint} failed. Code: ${error.code}, message: ${error.message}`);
  // ...
}
```

## Enabling Mute Suggestion Notifications for Mixed Playback

Starting from API version 23, when the current application plays audio in the **CONCURRENCY_MIX_WITH_OTHERS** concurrency mode, if audio from other applications is playing simultaneously, the audio from both will be mixed. In certain scenarios (such as games or broadcasts), applications can enable mute suggestion notifications to enhance user experience.

After enabling mute suggestion notifications, if other applications play audio that cannot be played concurrently with the current application while the current application is playing audio, the current application will receive a mute suggestion notification. The current application can either choose to take no action (allowing concurrent playback with other applications) or mute itself to let other applications play audio alone.

To enable mute suggestion notifications for mixed playback, you need to first call [setAudioSessionScene](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#setaudiosessionscene20) to set the scene parameters, call [enableMuteSuggestionWhenMixWithOthers](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#enablemutesuggestionwhenmixwithothers23) to enable the mute suggestion notification feature, subscribe to audio session state change events [AudioSessionStateChangedEvent](../../reference/apis-audio-kit/arkts-apis-audio-i.md#audiosessionstatechangedevent20), and finally call [activateAudioSession](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#activateaudiosession12) to activate the AudioSession. The prerequisite for enabling mute suggestion notifications is that the [AudioConcurrencyMode](../../reference/apis-audio-kit/arkts-apis-audio-e.md#audioconcurrencymode12) mode must be `CONCURRENCY_MIX_WITH_OTHERS`.

<!-- @[enable_mute_suggestion](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioSessionSampleJS/entry/src/main/ets/pages/Index.ets) -->

``` TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
// ...

  // Set an audio session scenario that suits your business scenario. When AudioSession is activated, the system requests the corresponding audio focus based on the selected audio session scenario.
  audioSessionManager.setAudioSessionScene(audio.AudioSessionScene.AUDIO_SESSION_SCENE_MEDIA);

  // This API takes effect only when called before the audio session is activated.
  audioSessionManager.enableMuteSuggestionWhenMixWithOthers(true);

  // Set the audio session strategy.
  let strategy: audio.AudioSessionStrategy = {
    concurrencyMode: audio.AudioConcurrencyMode.CONCURRENCY_MIX_WITH_OTHERS
  };

  // Activate AudioSession.
  audioSessionManager.activateAudioSession(strategy).then(() => {
    console.info('Succeeded in activating audio session.');
    // ...
  }).catch((err: BusinessError) => {
    console.error(`Failed to activate audio session. Code: ${err.code}, message: ${err.message}`);
    // ...
  });
```

## Setting Audio Session Behavior

Starting from API version 24, you can call [setAudioSessionBehavior](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#setaudiosessionbehavior24) to set audio session behavior parameters for a better audio focus experience in specific scenarios.

| Enum Value | API Version | Recommended Scenario |
| -------- | -------- | -------- |
| [AudioSessionBehaviorFlags](../../reference/apis-audio-kit/arkts-apis-audio-e.md#audiosessionbehaviorflags24).MUTE_WHEN_INTERRUPTED | 24 | Live streaming audio interrupted by another stream. |
| [AudioSessionBehaviorFlags](../../reference/apis-audio-kit/arkts-apis-audio-e.md#audiosessionbehaviorflags24).PAUSE_WHEN_INTERRUPTED | 26.0.0 | Media audio that needs to resume after interruption by short-duration media audio, such as an audio advertisement. |

When another app starts an audio stream, such as keyboard speech-to-text recording, it can interrupt a live stream and pause both its audio and video, disrupting the viewing experience. If the live streaming app sets [AudioSessionBehaviorFlags](../../reference/apis-audio-kit/arkts-apis-audio-e.md#audiosessionbehaviorflags24).MUTE_WHEN_INTERRUPTED, the live stream continues playing while muted rather than pausing, keeping the video uninterrupted. Audio is automatically unmuted when the interruption ends.

When media audio is interrupted by other short-duration media audio, the system does not normally notify the app to resume playback. Setting [AudioSessionBehaviorFlags](../../reference/apis-audio-kit/arkts-apis-audio-e.md#audiosessionbehaviorflags24).PAUSE_WHEN_INTERRUPTED makes the system notify the app to resume, preventing playback from remaining paused after a short interruption. This behavior does not take effect if the interruption exceeds the specified duration, that is, if the interrupting audio is long-duration media audio.

> **NOTE**
>
> - PAUSE_WHEN_INTERRUPTED and MUTE_WHEN_INTERRUPTED cannot take effect together. If both are set, only PAUSE_WHEN_INTERRUPTED takes effect.
> - When configuring this behavior through [setAudioSessionBehavior](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#setaudiosessionbehavior24), also call [setAudioSessionScene](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#setaudiosessionscene20). Otherwise, the configuration does not take effect.
> - If [setAudioSessionBehavior](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#setaudiosessionbehavior24) is called while the audio session is active, call [activateAudioSession](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#activateaudiosession12) again for the configuration to take effect.

If your app does not use audio session management, you can also set independent audio session behavior for a single audio stream. For playback streams, see [setIndependentAudioSessionStrategy](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#setindependentaudiosessionstrategy24). For recording streams, see [setIndependentAudioSessionStrategy](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md#setindependentaudiosessionstrategy24).

<!-- @[set_session_behavior](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioSessionSampleJS/entry/src/main/ets/pages/Index.ets) -->

``` TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
// ...

  // The application sets an audio session scenario that suits its business scenario. When AudioSession is activated, the system requests the corresponding audio focus based on the audio session scenario selected by the application.
  audioSessionManager.setAudioSessionScene(audio.AudioSessionScene.AUDIO_SESSION_SCENE_MEDIA);

  // Call this API before activating the audio session.
  // If this API is called while the audio session is active, reactivate the audio session for the change to take effect.
  let behavior = audio.AudioSessionBehaviorFlags.MUTE_WHEN_INTERRUPTED;
  audioSessionManager.setAudioSessionBehavior(behavior);

  // Set the audio session strategy.
  let strategy: audio.AudioSessionStrategy = {
    concurrencyMode: audio.AudioConcurrencyMode.CONCURRENCY_PAUSE_OTHERS
  };

  // Activate AudioSession.
  audioSessionManager.activateAudioSession(strategy).then(() => {
    console.info('Succeeded in activating audio session.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to activate audio session. Code: ${err.code}, message: ${err.message}`);
  });
```
