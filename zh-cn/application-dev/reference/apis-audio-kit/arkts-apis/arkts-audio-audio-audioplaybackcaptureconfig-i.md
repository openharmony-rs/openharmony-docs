# AudioPlaybackCaptureConfig

```TypeScript
interface AudioPlaybackCaptureConfig
```

音频内录的配置信息。

> **说明：** 
> 
> 从API version 10开始支持，从API version 12开始废弃，建议使用
> [录屏接口AVScreenCapture](../../apis-media-kit/c-apis/capi-media-kit-avscreencapture.md)替代。

**起始版本：** 10

**废弃版本：** 12

**替代接口：** OH_AVScreenCapture in native interface.

<!--Device-audio-interface AudioPlaybackCaptureConfig--><!--Device-audio-interface AudioPlaybackCaptureConfig-End-->

**系统能力：** SystemCapability.Multimedia.Audio.PlaybackCapture

## 导入模块

```TypeScript
import { audio } from '@kit.AudioKit';
```

## filterOptions

```TypeScript
filterOptions: CaptureFilterOptions
```

需要录制的播放音频流的筛选信息。

**类型：** [CaptureFilterOptions](arkts-audio-audio-capturefilteroptions-i.md)

**起始版本：** 10

**废弃版本：** 12

**替代接口：** OH_AVScreenCapture in native interface.

<!--Device-AudioPlaybackCaptureConfig-filterOptions: CaptureFilterOptions--><!--Device-AudioPlaybackCaptureConfig-filterOptions: CaptureFilterOptions-End-->

**系统能力：** SystemCapability.Multimedia.Audio.PlaybackCapture
