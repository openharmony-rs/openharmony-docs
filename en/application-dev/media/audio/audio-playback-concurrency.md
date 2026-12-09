---
kits: ["Audio Kit"]
description: "Introduces audio focus and its working mechanism, and describes how to request and release focus with appropriate audio types and handle focus interruption events."
keywords: [audio focus, focus preemption, audio interruption, concurrent playback, focus event, what is audio focus, short sound playback, silent playback, InterruptEvent]
doctype: guide
status: active
---
# Introduction to Audio Focus
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @LauJianghu-->
<!--Designer: @hao-liangfei-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=d33b821a97eb3656ac5e5a531c302741db6232e1 translatedAt=2026-12-08T03:52:52.830Z nl=1 -->

## Audio Focus Overview

When an application plays or records a sound, conflicts with other audio streams may occur, adversely affecting user experience. For example, when a video starts playing while music is playing in the background, users expect the music to pause to prioritize the video's audio. This is where audio focus comes into play. For applications that provide audio services, it is important to properly manage audio focus, which can significantly improve the audio experience of users.

This document describes the system's audio focus strategy and how to respond to focus changes. The system also provides an [audio session management](audio-session-management.md) mechanism, allowing apps to customize the focus policy for their audio streams.

## Cross-App Audio Focus Management

The system has a default [audio focus strategy](#audio-focus-strategy) that manages all playback and recording audio streams based on their types and the order in which they initiate.

When starting playback or recording, the system automatically [requests audio focus](#requesting-audio-focus) for the corresponding audio stream. After playback or recording ends, the system automatically [releases audio focus](#releasing-audio-focus). During playback or recording, focus may be lost due to the intervention of other audio streams. In this case, the app must take appropriate measures based on the focus change to [handle audio focus changes](#handling-audio-focus-changes).

To ensure a superior audio focus experience for users, applications should:

- Before starting playback, [select an appropriate playback stream type](using-right-streamusage-for-playback.md) based on the specific use of the audio, by accurately setting [StreamUsage](../../reference/apis-audio-kit/arkts-apis-audio-e.md#streamusage).

- During playback or recording, [handle audio focus changes](#handling-audio-focus-changes) by monitoring audio focus events, and take appropriate measures when receiving an audio focus interrupt event ([InterruptEvent](../../reference/apis-audio-kit/arkts-apis-audio-i.md#interruptevent9)).

- To actively manage audio focus, use the APIs related to [audio session management](audio-session-management.md).

### Audio Focus Workflow

The audio focus workflow starts with choosing a stream type. Based on the stream types and the order in which the streams start, the system automatically determines the focus behavior, such as stopping or pausing a stream or lowering its volume. Your app must listen for and respond to interruption callbacks. If the default focus strategy does not meet your needs, use AudioSession to customize the concurrency strategy or change the interruption behavior. The following figure shows the workflow:

![Audio focus workflow](figures/audio-focus-panorama.png)

### Choosing a Stream Type

The playback stream type (StreamUsage) and recording stream type (SourceType) determine the focus strategy when the stream runs alongside other audio streams. Choosing an incorrect stream type can result in unexpected focus behavior.

For details about the stream types, see [Choosing the Right Playback Stream Type](using-right-streamusage-for-playback.md) and [Choosing the Right Recording Stream Type](using-right-sourcetype-for-recording.md).

### Requesting Audio Focus

When an application starts to play or record audio, the system automatically requests audio focus for that audio stream.

For example, when an app [uses AudioRenderer for audio playback (ArkTS)](using-audiorenderer-for-playback.md) and calls [start](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#start8) of AudioRenderer, the system automatically requests audio focus for the app.

If the audio focus request is successful, the audio stream starts normally; otherwise, the audio stream fails to start.

It is recommended that the app proactively [handles audio focus changes](#handling-audio-focus-changes) by listening for audio focus events. If the audio focus request is rejected, the app receives an audio focus event ([InterruptEvent](../../reference/apis-audio-kit/arkts-apis-audio-i.md#interruptevent9)).

If an app wants to request focus only once and play multiple audio streams consecutively without interruption, it can use the APIs related to [audio session management](audio-session-management.md).

**Special scenarios:**

1. **Short sound playback**: If the app [uses SoundPool to play short sounds (ArkTS)](../media/using-soundpool-for-playback.md) and [StreamUsage](../../reference/apis-audio-kit/arkts-apis-audio-e.md#streamusage) is set to Music, Movie, AudioBook, or other types for short sound playback, the focus request defaults to concurrent mode and does not affect other audio.

2. **Silent playback**: If an application starts to play audio (or video) in mute mode and intends to avoid affecting other audio during the mute phase, and then seeks audio focus with a standard strategy when unmuting, it can call APIs related to the silent concurrent playback mode. For details, see:

   - [setMediaMuted](../../reference/apis-media-kit/arkts-apis-media-AVPlayer.md#setmediamuted12) function: [Using AVPlayer to Play Audio (ArkTS)](../media/using-avplayer-for-playback.md)

   - [Use AudioRenderer for audio playback (ArkTS)](using-audiorenderer-for-playback.md) and call the [setSilentModeAndMixWithOthers](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#setsilentmodeandmixwithothers12) function.

   - [Use OHAudio for audio playback (C/C++)](using-ohaudio-for-playback.md) and call the [OH_AudioRenderer_SetSilentModeAndMixWithOthers](../../reference/apis-audio-kit/capi-native-audiorenderer-h.md#oh_audiorenderer_setsilentmodeandmixwithothers) function.

   When app A plays a media stream first and app B then starts a media silent stream without setting the concurrent mode described above, app B interrupts the media audio playback of app A, affecting the user experience. For this scenario, the following optimization is available since API version 26.0.0:

   When app A and app B play media streams whose [StreamUsage](../../reference/apis-audio-kit/arkts-apis-audio-e.md#streamusage) is Music, Movie, or AudioBook, application B does not immediately interrupt app A. Whether an interruption occurs is determined by the following conditions:
   - Condition 1: When app B is silent throughout, it does not interrupt the playback of app A.
   - Condition 2: App B interrupts the playback of app A only when its media stream changes to non-silent data and the volume is greater than 0.

### Audio Focus Strategy

When an audio stream requests or releases audio focus, the system manages focus for all audio streams (including playback and recording) based on the audio focus strategy to determine which audio streams can run properly and which need to be interrupted or perform other operations.

The system's default audio focus strategy primarily considers the audio stream types and the order in which the streams start. You do not need to configure the strategy. Common audio focus scenarios are as follows:

- When a Movie stream starts playing, the Music stream that is playing will be paused. When the Movie stream ends, the Music stream will not receive any resume notification.
- When a Navigation stream starts playing, the Music stream that is playing will be ducked. When the Navigation stream ends, the volume of the Music stream will be restored.
- A Music stream and a Game stream can be mixed and played concurrently without affecting each other.
- When a VoiceCommunication stream starts playing, the Music stream that is playing will be paused. When the VoiceCommunication stream ends, the Music stream will receive a notification to resume playback.
- When a VoiceMessage stream starts recording, the Music stream will be paused. When the VoiceMessage recording ends, the Music stream will receive a notification to resume playback.

If the default audio focus strategy cannot meet the requirements of specific scenarios, the app can use [audio session management](audio-session-management.md) to adjust the audio focus strategy used by its audio streams.

### Handling Audio Focus Changes

During audio playback or recording, if another audio stream requests focus, the system handles focus based on the [audio focus strategy](#audio-focus-strategy). If it determines that the focus of this audio stream has changed and operations such as pause, resume, duck, or unduck are required, the system automatically performs necessary operations and notifies the app through an audio focus event ([InterruptEvent](../../reference/apis-audio-kit/arkts-apis-audio-i.md#interruptevent9)).

To maintain state consistency between the application and system and ensure a positive user experience, it is recommended that the application listen for audio focus events (specified by [InterruptEvent](../../reference/apis-audio-kit/arkts-apis-audio-i.md#interruptevent9)) and respond appropriately to the event when focus changes.

The manners for listening for audio focus events vary according to the development modes:

- If you [use AVPlayer for audio playback (ArkTS)](../media/using-avplayer-for-playback.md), call [on('audioInterrupt')](../../reference/apis-media-kit/arkts-apis-media-AVPlayer.md#onaudiointerrupt9) to listen for [InterruptEvent](../../reference/apis-audio-kit/arkts-apis-audio-i.md#interruptevent9).

- If you [use AVPlayer for audio playback (C/C++)](../media/using-ndk-avplayer-for-playback.md), call [OH_AVPlayer_SetOnInfoCallback()](../../reference/apis-media-kit/capi-avplayer-h.md#oh_avplayer_setoninfocallback) to listen for [OH_AVPlayerOnInfoCallback](../../reference/apis-media-kit/capi-avplayer-base-h.md#oh_avplayeroninfocallback).

- If you [use AudioRenderer for audio playback (ArkTS)](using-audiorenderer-for-playback.md), call [on('audioInterrupt')](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#onaudiointerrupt9) to monitor the audio focus event [InterruptEvent](../../reference/apis-audio-kit/arkts-apis-audio-i.md#interruptevent9).

- If you [use OHAudio for audio playback (C/C++)](using-ohaudio-for-playback.md), call [OH_AudioStreamBuilder_SetRendererCallback](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_setrenderercallback) to monitor the audio focus event [OH_AudioRenderer_OnInterruptEvent](../../reference/apis-audio-kit/capi-ohaudio-oh-audiorenderer-callbacks-struct.md#oh_audiorenderer_oninterruptevent).

- If you [use AudioCapturer for audio recording (ArkTS)](using-audiocapturer-for-recording.md), call [on('audioInterrupt')](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md#onaudiointerrupt10) to monitor the audio focus event [InterruptEvent](../../reference/apis-audio-kit/arkts-apis-audio-i.md#interruptevent9).

- If you [use OHAudio for audio recording (C/C++)](using-ohaudio-for-recording.md), call [OH_AudioStreamBuilder_SetCapturerCallback](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_setcapturercallback) to monitor the audio focus event [OH_AudioCapturer_OnInterruptEvent](../../reference/apis-audio-kit/capi-ohaudio-oh-audiocapturer-callbacks-struct.md#oh_audiocapturer_oninterruptevent).

When receiving an audio focus event (specified by [InterruptEvent](../../reference/apis-audio-kit/arkts-apis-audio-i.md#interruptevent9)), applications must perform corresponding processing based on the information in the event to maintain consistency with the system state and deliver a quality audio experience to users.

In an audio focus event, applications should pay attention to two key pieces of information: **InterruptForceType** and **InterruptHint**.

- [InterruptForceType](../../reference/apis-audio-kit/arkts-apis-audio-e.md#interruptforcetype9):

  This parameter specifies whether the focus change is forcibly performed by the system.

  - **INTERRUPT_FORCE**: enforced by the system. After receiving an interruption notification, the application does not need to call any system API. It just needs to perform necessary processing, such as updating the status and UI display.

  - **INTERRUPT_SHARE**: managed by the application, which can choose to respond or ignore, without system interference.

  By default, the system preferentially uses **INTERRUPT_FORCE**.

  > **NOTE**
  >
  > For operations that cannot be forcibly performed by the system (for example, **INTERRUPT_HINT_RESUME**), **INTERRUPT_SHARE** is used.

- [InterruptHint](../../reference/apis-audio-kit/arkts-apis-audio-e.md#interrupthint):

  This parameter is used to notify the application of the audio stream status.

  - Resume (**INTERRUPT_HINT_RESUME**): The audio stream can resume playback or recording. This is received only after a PAUSE event.

    This operation cannot be forcibly performed by the system, and the corresponding **InterruptForceType** must be **INTERRUPT_SHARE**.

  - **INTERRUPT_HINT_PAUSE**: The audio stream is paused and audio focus is lost temporarily. When focus is available, **INTERRUPT_HINT_RESUME** will be received.
  - **INTERRUPT_HINT_STOP**: The audio stream stops and audio focus is lost.
  - **INTERRUPT_HINT_DUCK**: The audio stream should lower its volume but continue playing, defaulting to 20% of the normal volume.
  - **INTERRUPT_HINT_UNDUCK**: The audio stream should return to its normal volume.

### Releasing Audio Focus

When an application stops playing or recording audio, the system automatically releases audio focus for that audio stream.

For example, when an app [uses AudioRenderer for audio playback (ArkTS)](using-audiorenderer-for-playback.md) and calls [pause](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#pause8), [stop](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#stop8), or [release](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#release8) of AudioRenderer, the system releases audio focus for it.

After the audio focus is released, other audio streams (for example, streams with reduced volume or paused streams) affected by the audio stream will be resumed.

If an app prefers not to release audio focus immediately when the audio stream stops, it can use the APIs related to [audio session management](audio-session-management.md) to delay the release of audio focus.

If an app has requested focus by activating an [audio session](audio-session-management.md), it must deactivate the AudioSession to release focus.

### AudioSession

If the default focus strategy does not meet your needs, use AudioSession to customize the concurrency strategy or change the interruption behavior. AudioSession provides two focus management methods and lets you configure session behavior.

**Two Focus Management Methods**

| Item | Independent Focus Management | Unified Focus Management |
|---|---|---|
| When to use | You only need to change the focus strategy. Each audio stream still requests and releases focus independently. | Multiple audio streams need to play without interruption. Keeping focus when switching streams prevents audio leakage or audio from another app resuming unexpectedly. |
| Typical scenarios | Automatically resuming background music after a short video ends. | Preventing audio leakage when swiping through short videos or keeping multiple VoIP call streams uninterrupted. |
| Supported stream types | Playback and recording streams. | Playback streams only, excluding types such as STREAM_USAGE_ALARM, STREAM_USAGE_NOTIFICATION, and STREAM_USAGE_ACCESSIBILITY. |

For development steps and code samples, see [Independent Focus Management](audio-session-management.md#independent-focus-management) and [Unified Focus Management](audio-session-management.md#unified-focus-management). When developing with OHAudio (C/C++), see [Activating an Audio Session](using-ohaudio-for-session.md#activating-an-audio-session) and [Requesting Focus by Setting Audio Session Scene Parameters](using-ohaudio-for-session.md#requesting-focus-by-setting-audio-session-scene-parameters).

**Session Behavior**

Under the default strategy, media streams interrupt each other with STOP. An interrupted stream does not receive RESUME and cannot resume automatically. To mute or pause a stream instead of stopping it so that it can resume, configure the session behavior ([AudioSessionBehaviorFlags](../../reference/apis-audio-kit/arkts-apis-audio-e.md#audiosessionbehaviorflags24)):

| Session Behavior | Value | Since | Effect of Interruption | Resume Behavior | Typical Scenarios |
|---|---|---|---|---|---|
| [MUTE_WHEN_INTERRUPTED](../../reference/apis-audio-kit/arkts-apis-audio-e.md#audiosessionbehaviorflags24) | 0x00000002 | 24 | The stream is muted and remains in the running state. | The stream is muted on MUTE and unmuted automatically on UNMUTE. | Scenarios where video playback must continue, such as livestreaming or video playback. |
| [PAUSE_WHEN_INTERRUPTED](../../reference/apis-audio-kit/arkts-apis-audio-e.md#audiosessionbehaviorflags24) | 0x00000004 | 26.0.0 | The stream is paused. | Pause on PAUSE. On RESUME, call start() to resume playback. | Scenarios that require resuming at the point of interruption, such as a music player with a progress bar. |

> **NOTE**
>
> These two settings are mutually exclusive. If both are set, only PAUSE_WHEN_INTERRUPTED takes effect. Before using PAUSE_WHEN_INTERRUPTED, call [setAudioSessionScene](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#setaudiosessionscene20) to set the scene, or the setting will not take effect. When using MUTE_WHEN_INTERRUPTED, do not manually call stop() or pause() on a recording stream while it is muted due to a call interruption. Once the stream releases focus, it cannot regain it.

You can configure session behavior in either of the following ways:
- Call AudioSession's [setAudioSessionBehavior](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#setaudiosessionbehavior24). The setting applies to all streams in the session.
- Call [setIndependentAudioSessionStrategy](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#setindependentaudiosessionstrategy24) on AudioRenderer or AudioCapturer. The setting applies only to that stream. You do not need to activate or deactivate AudioSession.

For details, see [Setting Audio Session Behavior](audio-session-management.md#setting-audio-session-behavior).

### Typical Scenarios

The following table lists typical focus adaptation scenarios.

| Audio Type of Application A      | Recommended Stream Type        | Audio Type of Application B| Recommended Stream Type           | Recommended User Experience                                                    | Adaptation Solution                                                    |
| ---------------- | ------------------ | ------------ | --------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Music        | STREAM_USAGE_MUSIC | Music        | STREAM_USAGE_MUSIC    | Application A stops playing the music, and the UI displays the stopped state. Application B plays the music normally.| Application A listens for audio focus events. When it receives the **INTERRUPT_HINT_STOP** event, it stops music playback and updates its UI.|
| Music        | STREAM_USAGE_MUSIC | Navigation        | STREAM_USAGE_NAVIGATION    | The navigation is played properly, and the music volume is decreased.<br>After the navigation ends, the music volume is restored to normal.| Application A listens for audio focus events. When it receives the **INTERRUPT_HINT_DUCK** and **INTERRUPT_HINT_UNDUCK** events, it updates its UI.|
| Video          | STREAM_USAGE_MOVIE | Alarm        | STREAM_USAGE_ALARM    | When the alarm rings, the video playback pauses.<br>When the alarm ends, the video playback resumes.        | Application A listens for audio focus events. When it receives the INTERRUPT_HINT_PAUSE event, it pauses video playback and updates its UI.<br>When the alarm ends, application A receives the **INTERRUPT_HINT_RESUME** event and restarts the playback.|
| Music        | STREAM_USAGE_MUSIC | Ringtone    | STREAM_USAGE_RINGTONE | When the phone rings, the music playback pauses.<br>When the call is not connected or the call is connected and then ended, the music playback resumes.| Application A listens for audio focus events. When it receives the INTERRUPT_HINT_PAUSE event, it pauses music playback and updates its UI.<br>When the call ends, application A receives the **INTERRUPT_HINT_RESUME** event and restarts the playback.|
| Music        | STREAM_USAGE_MUSIC | VoIP call    | STREAM_USAGE_VOICE_COMMUNICATION | When a call is connected, the music playback pauses.<br>When the call ends, the music playback resumes.| Application A listens for audio focus events.<br>When it receives the INTERRUPT_HINT_PAUSE event, it pauses music playback and updates its UI.<br>When the call ends, application A receives the **INTERRUPT_HINT_RESUME** event and restarts the playback.|
| Music | STREAM_USAGE_MUSIC | Microphone recording | SOURCE_TYPE_MIC | Music pauses when recording starts and resumes when recording ends. | The music app listens for audio focus events. On receiving the INTERRUPT_HINT_PAUSE event, it pauses music playback and updates its UI. When recording ends, it receives the INTERRUPT_HINT_RESUME event and restarts playback. |
| Video | STREAM_USAGE_MOVIE | Video | STREAM_USAGE_MOVIE | The video started later plays normally. The video started first stops and receives no resume event. | The app playing the first video listens for audio focus events. On receiving the INTERRUPT_HINT_STOP event, it stops video playback and updates its UI. |

**Example of handling audio focus:**

To deliver a better audio experience for users, the app must perform corresponding processing based on different audio focus event content. The following uses [AudioRenderer for audio playback (ArkTS)](using-audiorenderer-for-playback.md) as an example to demonstrate the recommended processing approach, with pseudocode for your reference.

Before listening for audio playback focus change events, you must obtain an [AudioRenderer](../../reference/apis-audio-kit/arkts-apis-audio-f.md#audiocreateaudiorenderer8) instance. If you use other APIs to develop audio playback or recording, the processing method is similar. You can compile the code based on service requirements or adjust the processing methods as needed.

<!-- @[renderer_interrupt](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioSessionSampleJS/entry/src/main/ets/pages/Index.ets) --> 

``` TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
// ...

let isPlaying: boolean; // Whether audio is playing. In actual development, this corresponds to the module related to the audio playback state.
let isDucked: boolean; // Whether the volume is lowered. In actual development, this corresponds to the module related to the audio volume.
let started: boolean; // An identifier specifying whether the start operation is successful.

async function onAudioInterrupt(): Promise<void> {
  if (audioRenderer == undefined) {
    return;
  }
  // The AudioRenderer is used as an example to describe how to develop audio playback. The audioRenderer variable is the AudioRenderer instance created for playback.
  audioRenderer.on('audioInterrupt', async(interruptEvent: audio.InterruptEvent) => {
    // ...
    // When audio focus changes, the AudioRenderer receives the interruptEvent callback and performs processing based on the content in the callback.
    // 1. (Optional) The AudioRenderer reads the value of interruptEvent.forceType to see whether the system has forcibly performed the operation.
    // Note: In the default focus strategy, INTERRUPT_HINT_RESUME maps to the force type INTERRUPT_SHARE, and others map to INTERRUPT_FORCE. Therefore, the value of forceType does not need to be checked.
    // 2. (Mandatory) The AudioRenderer then reads the value of interruptEvent.hintType and performs corresponding processing.
    if (interruptEvent.forceType === audio.InterruptForceType.INTERRUPT_FORCE) {
      // If the value of interruptEvent.forceType is INTERRUPT_FORCE, the system has performed audio-related processing, and the application needs to update its state and make adjustments accordingly.
      switch (interruptEvent.hintType) {
        case audio.InterruptHint.INTERRUPT_HINT_PAUSE:
          // The system has paused the audio stream (focus is temporarily lost). To ensure state consistency, the application needs to switch to the audio paused state.
          // Temporarily losing focus: After other audio streams release focus, the current audio stream will receive the audio focus event corresponding to resume and automatically resume the playback.
          isPlaying = false; // This statement is simplified and represents the operations for switching the application to the audio paused state.
          break;
        case audio.InterruptHint.INTERRUPT_HINT_STOP:
          // The system has stopped the audio stream (focus is permanently lost). To ensure state consistency, the application needs to switch to the audio paused state.
          // Permanently losing focus: No audio focus event will be received. The user must manually trigger the operation to resume playback.
          isPlaying = false; // This statement is simplified and represents the operations for switching the application to the audio paused state.
          break;
        case audio.InterruptHint.INTERRUPT_HINT_DUCK:
          // The system has ducked the volume down (to 20% of the normal volume by default).
          isDucked = true; // A simplified processing indicating several operations for switching the application to the volume decreased state.
          break;
        case audio.InterruptHint.INTERRUPT_HINT_UNDUCK:
          // The system has restored the audio volume to normal.
          isDucked = false; // A simplified processing indicating several operations for switching the application to the normal volume state.
          break;
        default:
          break;
      }
    } else if (interruptEvent.forceType === audio.InterruptForceType.INTERRUPT_SHARE) {
      // If the value of interruptEvent.forceType is INTERRUPT_SHARE, the application can take action or ignore as required.
      switch (interruptEvent.hintType) {
        case audio.InterruptHint.INTERRUPT_HINT_RESUME:
          // The paused audio stream can be played. It is recommended that the application continue to play the audio stream and switch to the audio playback state.
          // If the application does not want to continue the playback, it can ignore the event.
          // To continue the playback, the application needs to call start(), and use the identifier variable started to record the execution result of start().
          if (audioRenderer == undefined) {
            return;
          }
          try {
            await audioRenderer.start();
            started = true;
          } catch (err) {
            let error = err as BusinessError;
            console.error(`Failed to start audio renderer. Code: ${error.code}, message: ${error.message}`);
            started = false;
          }
          // If calling start() is successful, the application needs to switch to the audio playback state.
          if (started) {
            isPlaying = true; // This statement is simplified and represents the operations for switching the application to the audio playback state.
          } else {
            // Resuming the audio playback fails.
          }
          break;
        default:
          break;
      }
    }
  });
}
```

### Audio Focus Policy Differences on PC/2in1 Devices

On PC/2in1 devices, audio focus policies differ from the general policies in some typical scenarios because PC usage habits differ from those on other devices.

| Audio Type Played First | Recommended Stream Type | Audio Type Played Later | Recommended Stream Type | Policy Differences |
| -------- | ---------- | ------------ | ---------- | ------------ |
| Music | STREAM_USAGE_MUSIC | Music | STREAM_USAGE_MUSIC | **General policy**: The music played first stops and receives no resume event.<br>**PC/2in1 policy**: The music played first continues, and both streams play concurrently. |
| Music | STREAM_USAGE_MUSIC | Microphone recording | SOURCE_TYPE_MIC | **General policy**: Music pauses and receives a resume event when recording ends.<br>**PC/2in1 policy**: Music does not pause automatically. |
| Video | STREAM_USAGE_MOVIE | Video | STREAM_USAGE_MOVIE | **General policy**: The video played first stops and cannot resume automatically.<br>**PC/2in1 policy**: The video played first continues, and both videos play concurrently. |

## In-App Focus Management

For multiple audio streams created by the same app, the app can set the focus mode ([InterruptMode](../../reference/apis-audio-kit/arkts-apis-audio-e.md#interruptmode9)) to either self-manage them or allow the system to manage them uniformly.

The system preset focus modes are as follows:

| Focus Mode | Description | Specifications |
|---------|----------|-------------------|
| SHARE_MODE (default, recommended) | **Shared focus mode**, in which the system does not make focus decisions and the application decides the playback, pause, ducking, and other operations of each stream on its own. | No focus decision is made between this stream and other SHARE_MODE streams within the same application; the application manages them on its own.<br>Focus decisions are made by the system between this stream and INDEPENDENT_MODE streams within the same application. |
| INDEPENDENT_MODE | **Independent focus mode**, in which the system makes focus decisions and manages streams according to the inter-application focus policy. | Focus decisions are made by the system together with all streams within the same application (whether SHARE_MODE or INDEPENDENT_MODE). |

**Specification legend:**

![INTERRUPT_MODE](figures/audio-focus-interrupt-mode.png)

The shared focus mode (**SHARE_MODE**) is recommended. The app can manage the playback, pause, and resume operations of each stream as needed, avoiding the situation where the system default policy (such as **STOP**) prevents audio streams from being resumed.

Methods for setting the focus mode:

- If you [use AVPlayer for audio playback (ArkTS)](../media/using-avplayer-for-playback.md), set it by modifying the [audioInterruptMode](../../reference/apis-media-kit/arkts-apis-media-AVPlayer.md#properties) attribute of AVPlayer.

- If you [use AVPlayer for audio playback (C/C++)](../media/using-ndk-avplayer-for-playback.md), call the [OH_AVPlayer_SetAudioInterruptMode](../../reference/apis-media-kit/capi-avplayer-h.md#oh_avplayer_setaudiointerruptmode) function to set it.

- If you [use AudioRenderer for audio playback (ArkTS)](using-audiorenderer-for-playback.md), call the [setInterruptMode](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#setinterruptmode9) function to set it.

- If you [use OHAudio for audio playback (C/C++)](using-ohaudio-for-playback.md), call the [OH_AudioStreamBuilder_SetRendererInterruptMode](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_setrendererinterruptmode) function to set it.

Common in-app focus management practices are as follows. You can refer to these practices to manage streams in other scenarios.

**Practice: Music interrupting music within the same app**

Stream A is playing music (**STREAM_USAGE_MUSIC**), and stream B is about to start playing music (**STREAM_USAGE_MUSIC**). In this case, two media audio streams are concurrent within the same app, and the focus conflict between them must be handled.

Recommended approach: Use the default focus mode (**SHARE_MODE**), where the app manages the playback and resumption of each stream on its own. When stream B starts playing, the app actively pauses stream A. When stream B stops playing, the app actively resumes stream A. This is superior to the independent focus mode (**INDEPENDENT_MODE**), where the system stops the stream without resuming it.

<!-- @[toggle_stream_b](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioIntraAppFocusSample/entry/src/main/ets/pages/MusicVsMusicPage.ets) -->

``` TypeScript
async toggleStreamB() { // Toggle the playback state of stream B.
  await this.initStreams(); // Lazily initialize the two audio streams. Create the Renderer only on the first playback.
  if (this.streamBPlaying) { // Stream B is playing, and the user wants to stop it.
    // ...
    if (this.streamAPausedByApp) { // Stream A was paused by the application. After stream B stops, stream A should resume automatically.
      this.streamAPausedByApp = false; // Clear the flag. Stream A is about to resume and is no longer in the application-managed paused state.
      await this.streamA.startPlay(); // Resume the audio output of stream A to complete the pause-to-resume transition.
      this.promptAction.showToast({
        message: $r('app.string.app_control_stream_a_auto_resume'),
        duration: TOAST_DURATION
      });
    }
  } else { // Stream B is not playing, and the user wants to start it.
    if (this.appControl && this.currentMode === InterruptMode.SHARE_MODE && 
      this.streamAPlaying) { // Stream A is playing. Pause stream A.
      await this.streamA.pausePlay(); // Pause stream A proactively so that it can be resumed later, instead of letting the system stop it and make it unrecoverable.
      this.streamAPausedByApp = true; // Mark stream A as paused by the application. After stream B stops, stream A must resume automatically.
      this.promptAction.showToast({ 
        message: $r('app.string.app_control_stream_a_pause'),
        duration: TOAST_DURATION });
    }
    await this.streamB.startPlay(); // Start the audio output of stream B.
  }
}
```

In independent focus mode (**INDEPENDENT_MODE**), the policy between music streams is stop — the subsequently playing stream stops the previously playing stream, and the previously playing stream does not receive a resume event and cannot be automatically resumed.