---
kits: ["Media Kit / Media Services"]
description: "Summarizes common AVScreenCapture issues and solutions, including exceeding the instance limit and being unable to start screen capture during a call."
keywords: [AVScreenCapture, screen capture during calls, state callbacks]
doctype: faq
status: active
---

# Screen Capture FAQs

<!--Kit: Media Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @chenkun613227-->
<!--Designer: @yxc2-->
<!--Tester: @xdlinc-->
<!--Adviser: @zzs911-->
<!-- md-trans-meta sourceCommit=563177e70c5faa7f43aa0243ce6057063a58c45c translatedAt=2026-12-08T03:52:52.830Z nl=1 -->

## Error Code AV_SCREEN_CAPTURE_ERR_OPERATE_NOT_PERMIT Is Reported When Starting Screen Capture

### Symptom

Screen capture parameter configuration or startup fails.

### Possible Causes

1. The number of instances exceeds the current limit of two instances per data format.

2. Screen capture cannot start because the policy for keeping capture active during calls has not been set.

3. Screen capture cannot start because its parameters exceed the supported limits.

### Solution

1. If screen capture stops due to a state change, release capture resources asynchronously in the [OH_AVScreenCapture_SetStateCallback()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_setstatecallback) state callback.

   Screen capture session limits:

   - Up to four client apps can run concurrently, for example, meeting screen sharing, meeting screen projection, background music recognition, and system screen recording.

   - Each application can create up to two instances per operational mode (saving to files or saving as streams). A typical use case is simultaneously recording meeting content while sharing the screen during an online meeting.

2. Starting from API version 20, use [OH_AVScreenCapture_StrategyForKeepCaptureDuringCall()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_strategyforkeepcaptureduringcall) to keep screen capture active during cellular calls.

3. Video encoding parameters are validated when starting screen capture in file output mode. videoBitrate must be in the range [1, 30000000], in bits per second (bit/s). Values outside this range cause startup to fail. Check and adjust the capture configuration.

## Low Frame Rate in Captured Video

### Symptom

Screen capture starts successfully and no errors are reported through callbacks, but the captured video has a noticeably low frame rate.

In **OH_ORIGINAL_STREAM** mode, the application receives fewer video frames through **OH_AVScreenCapture_OnBufferAvailable()** than expected. The frame rate is much lower than the configured target, with almost no new frames received when the screen remains static for an extended period.

In **OH_CAPTURE_FILE** mode, the generated MP4 file can be played, but the frame rate of its video track is much lower than expected. For example, the configured frame rate is 30 fps, but the actual frame rate is only 5 to 10 fps.

### Possible Causes

1. **The system stops producing new frames when the screen is static (by design)**: Video data generation depends on changes to the captured screen content. Screen capture uses virtual screen mirroring and composes and produces new frames only when the screen content changes. When the screen is completely static, with no animation, interaction, or redrawn areas, composition is not triggered and the virtual screen's producer generates no new data. Consequently, **OnBufferAvailable** is not called. This is on-demand rendering designed to save power, not a screen capture defect. Frame generation returns to normal when the screen content changes again, for example, when the user scrolls or an animation plays.

2. **The target window moves to the background or is obscured**: In **OH_CAPTURE_SPECIFIED_WINDOW** mode, when the specified application moves to the background, its window is no longer composed onto the virtual screen, so no new frames are produced. If it briefly moves to the background and then returns to the foreground, the frame rate drops temporarily.

## Differences Between System Privacy and Application Window Privacy

The screen capture service provides two types of privacy protection: **system privacy** and **window privacy**. They differ in their source, how they take effect, and how they are handled.

### System Privacy

**Source**: System privacy is enforced by the system and cannot be bypassed by applications. It primarily protects sensitive system content, such as system popups, keyboards, protected system pages, SMS messages, and the notification panel.

**How it takes effect**: When screen capture starts, users can choose whether to exclude protected content by selecting a checkbox in the authorization dialog. Screen capture skips the protected content, hiding it in the corresponding areas of the captured image.

**Handling**: Users can clear the checkbox to capture the corresponding content. During screen capture, they can also adjust the privacy setting through the live notification in the notification panel.

- When **Screen privacy protection** is selected, screen capture skips protected content, leaving it out of the corresponding areas of the captured image.
- Clear the checkbox to capture the corresponding content.
- During screen capture, users can also adjust the privacy setting through the live notification in the notification panel.

### Window Privacy

**Source**: Window privacy applies to **privacy windows set by the application itself**. The application declares a window as a privacy window through its window properties.

**How it takes effect**: Screen capture cannot capture the content of a privacy window. The system **blacks out** the window area or the screen.

**Handling**: The application is notified through **OH_AVScreenCapture_OnStateChange()** when a privacy window appears or disappears. The blackout area can also be configured through **OH_AVScreenCapture_StrategyForPrivacyMaskMode()**.

- The **SCREEN_CAPTURE_STATE_ENTER_PRIVATE_SCENE** state is reported when a privacy window appears, and **SCREEN_CAPTURE_STATE_EXIT_PRIVATE_SCENE** is reported when it disappears. The application can use these states to determine whether the current image contains a privacy window.
- Configure the blackout area through **OH_AVScreenCapture_StrategyForPrivacyMaskMode()**:
  - `0`: When a privacy window appears, **the entire screen output is black**.
  - `1`: When a privacy window appears, **only the privacy window area is blacked out**, and the rest of the screen is captured normally.

## Screen Capture Application Is Stopped About 5 Seconds After Moving to the Background

### Symptom

Without the user tapping the stop button, the application that initiated screen capture is stopped about 5 seconds after moving to the background, and screen capture stops automatically.

### Possible Causes

**No continuous task has been requested for screen capture**: A screen capture application must request a continuous task to keep running in the background. If it does not request one, or its continuous task is revoked, the system treats it as an ordinary background application and starts suspending or reclaiming it after 5 seconds.

### Solution

Request a continuous task to resolve this issue. For details, see [Continuous Task (ArkTS)](../../task-management/continuous-task.md).