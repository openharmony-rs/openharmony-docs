# Video

The **Video** component is used to play a video and control its playback state. It supports playback, pause, progress control, playback speed, full-screen switching, and other functions.

> **NOTE:** 
> 
> 
> The **Video** component provides only simple video playback and cannot support complex video playback control
> scenarios. For complex development scenarios, you are advised to use the
> [AVPlayer](../../apis-media-kit/arkts-apis/arkts-media-media-avplayer-i.md) playback control API and the
> [XComponent](arkts-arkui-xcomponent-comp.md) component.
> <br>
> 
> When the **Video** component uses [expandSafeArea](arkts-arkui-common-comp-commonmethod-c.md#expandsafearea) to expand the safe area, the
> video display content area of the component cannot be expanded.

## Required Permissions

To use online videos, you must apply for the ohos.permission.INTERNET permission. For details about how to apply for a permission, see [Declaring Permissions](../../../security/AccessToken/declare-permissions.md).

## Child Components

Not supported

## Video

```TypeScript
Video(value: VideoOptions)
```

**Since:** 7

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-VideoInterface-(value: VideoOptions): VideoAttribute--><!--Device-VideoInterface-(value: VideoOptions): VideoAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| value | [VideoOptions](arkts-arkui-video-comp-videooptions-i.md) | Yes | Video information. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [VideoAttribute](arkts-arkui-video-comp-attribute.md#videoattribute) | The [universal attributes](arkts-arkui-common-comp-commonmethod-c.md) are supported. |
| [VideoController](arkts-arkui-video-comp-videocontroller-c.md) | A **VideoController** object can control one or more **Video** components. |
| [VideoControllerAsync](arkts-arkui-video-comp-videocontrollerasync-c.md) | **VideoControllerAsync** is the asynchronous version of **VideoController**. It can obtain the results of some playback control commands through a promise. It does not support controlling multiple **Video** components at the same time. |

### Interfaces

| Name | Description |
| --- | --- |
| [FullscreenInfo](arkts-arkui-video-comp-fullscreeninfo-i.md) | Describes whether the video is in full-screen playback mode. |
| [PlaybackInfo](arkts-arkui-video-comp-playbackinfo-i.md) | Describes the current progress of video playback. |
| [PosterOptions](arkts-arkui-video-comp-posteroptions-i.md) | Defines display options for the first frame of the video. |
| [PreparedInfo](arkts-arkui-video-comp-preparedinfo-i.md) | Describes the duration of the video. |
| [VideoOptions](arkts-arkui-video-comp-videooptions-i.md) | Defines the options of the **Video** component. |

### Enums

| Name | Description |
| --- | --- |
| [PlaybackSpeed](arkts-arkui-video-comp-playbackspeed-e.md) | Enumerates video playback speed options. |
| [SeekMode](arkts-arkui-video-comp-seekmode-e.md) | Enumerates video seek modes. |
