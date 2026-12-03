# Video

Video组件用于播放视频文件并控制其播放状态，支持播放、暂停、进度控制、倍速播放、全屏切换等功能。

> **说明：** 
> 
> 该组件从API version 7开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
> <br>
> 
> Video组件只提供简单的视频播放功能，无法支撑复杂的视频播控场景。复杂开发场景推荐使用[AVPlayer](../../apis-media-kit/arkts-apis/arkts-media-media-avplayer-i.md)播控API和
> [XComponent](arkts-arkui-xcomponent-comp.md)组件开发。
> <br>
> 
> Video组件在使用[expandSafeArea](arkts-arkui-common-comp-commonmethod-c.md#expandsafearea)扩展安全区域时，组件视频显示内容区域不支持扩展。

## 权限列表

使用网络视频时，需要申请权限ohos.permission.INTERNET。具体申请方式请参考[声明权限](../../../security/AccessToken/declare-permissions.md)。

## 子组件

不支持子组件。

## Video

```TypeScript
Video(value: VideoOptions)
```

**起始版本：** 7

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-VideoInterface-(value: VideoOptions): VideoAttribute--><!--Device-VideoInterface-(value: VideoOptions): VideoAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [VideoOptions](arkts-arkui-video-comp-videooptions-i.md) | 是 | 视频信息。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [VideoAttribute](arkts-arkui-video-comp-attribute.md) | 支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)。 |
| [VideoController](arkts-arkui-video-comp-videocontroller-c.md) | 一个VideoController对象可以控制一个或多个Video。 |
| [VideoControllerAsync](arkts-arkui-video-comp-videocontrollerasync-c.md) | VideoControllerAsync是VideoController的异步版本，可以通过Promise获取部分播控命令的结果。不支持同时控制多个Video。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [FullscreenInfo](arkts-arkui-video-comp-fullscreeninfo-i.md) | 用于描述当前视频是否进入全屏播放状态。 |
| [PlaybackInfo](arkts-arkui-video-comp-playbackinfo-i.md) | 用于描述当前视频播放的进度。 |
| [PosterOptions](arkts-arkui-video-comp-posteroptions-i.md) | 用于描述当前视频是否配置首帧送显。 |
| [PreparedInfo](arkts-arkui-video-comp-preparedinfo-i.md) | 用于描述当前视频的时长。 |
| [VideoOptions](arkts-arkui-video-comp-videooptions-i.md) | 定义Video的具体配置参数。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [PlaybackSpeed](arkts-arkui-video-comp-playbackspeed-e.md) | 视频播放倍速选项。 |
| [SeekMode](arkts-arkui-video-comp-seekmode-e.md) | 视频跳转模式选项。 |
