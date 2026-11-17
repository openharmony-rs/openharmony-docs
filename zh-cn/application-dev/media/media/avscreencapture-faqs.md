---
kits: ["Media Kit / 媒体服务"]
description: "汇总AVScreenCapture录屏过程中常见问题及处理建议，包括实例数量超限报错、通话中无法启动录屏等问题及解决方案。"
keywords: [AVScreenCapture, 通话保持录屏, 状态回调]
doctype: faq
status: active
---

# 录屏常见问题

<!--Kit: Media Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @chenkun613227-->
<!--Designer: @yxc2-->
<!--Tester: @xdlinc-->
<!--Adviser: @zzs911-->

## 录屏启动报错AV_SCREEN_CAPTURE_ERR_OPERATE_NOT_PERMIT

### 问题现象

录屏设置参数或启动失败。

### 可能原因

1. 实例数量超出当前规格限制，即每种数据格式最多两个实例。

2. 未设置通话中保持录屏策略，无法启动录屏。

3. 录屏超过规格限制时，无法启动录屏。

### 解决措施

1. 在录屏过程中因为状态改变导致的录屏停止，需要在[OH_AVScreenCapture_SetStateCallback()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_setstatecallback)（状态回调）中，对录屏资源进行异步释放。

   录屏会话限制策略：

   - 客户端应用数量上限4个，比如会议屏幕共享、会议投屏、后台听歌识曲、系统录屏同时存在。

   - 单应用单模式（存为文件或存为码流）可创建实例上限2个。 典型场景：在线上会议共享屏幕时，需要同步录制会议内容。

2. 从API版本20开始，如需在通话中保持录屏，可使用[OH_AVScreenCapture_StrategyForKeepCaptureDuringCall()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_strategyforkeepcaptureduringcall)设置“蜂窝通话时保持录屏”策略。

3. 录屏写文件模式启动时会对视频编码参数进行规格校验。视频码率（videoBitrate）的取值范围为[1, 30000000]，单位为比特每秒（bit/s），如果超出此限制将导致启动失败，请重新检查并调整录屏配置参数。

## 如何单独录制视频或者音频

屏幕录制时，[OH_AVScreenCaptureConfig](../../reference/apis-media-kit/capi-avscreencapture-oh-avscreencaptureconfig.md)中同时包含了音频录制参数（[OH_AudioInfo](../../reference/apis-media-kit/capi-avscreencapture-oh-audioinfo.md)）与视频录制参数（[OH_VideoInfo](../../reference/apis-media-kit/capi-avscreencapture-oh-videoinfo.md)）。如果只需录制音频，配置OH_AudioInfo即可；如果只需录制视频，配置OH_VideoInfo即可。

> **说明：**
>
> AVScreenCapture在屏幕录制过程中无法动态调整参数。若要实现动态调整参数，可以通过配置编码器来完成（适用于录屏取码流场景）。
