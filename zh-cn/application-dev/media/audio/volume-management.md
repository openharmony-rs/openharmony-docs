---
kits: ["Audio Kit / 音频服务"]
description: "介绍播放音量管理能力，分别说明系统音量、应用音量与音频流音量的获取、调节与监听方法，并介绍音量面板调节、根据UID调节应用音量及监听活跃流变化等能力。"
keywords: [系统音量, 应用音量, 音频流音量, 媒体音量, 通话音量, AudioVolumeManager, getVolumeByStream, setAppVolumePercentage, 音量面板, 音量键, 静音]
doctype: guide
status: active
---
# 播放音量管理
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @songshenke-->
<!--Designer: @hao-liangfei-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->

本模块提供播放音量管理能力，包括对**系统音量**、**应用音量**和**音频流音量**的管理。

**系统音量**是由OpenHarmony系统全局管理的音量设置，适用于所有应用程序和设备。OpenHarmony系统将音频分为不同的流类型，每种流类型有独立的系统音量控制。

> **说明：**
>
> 系统音量可以通过物理音量按键或系统设置界面调节。在设置界面中，用户可以单独调整上述每种系统音量的大小。

常见的流类型以及对应的系统音量如下所示。

- 媒体音量：用于音乐、视频、游戏等媒体播放。
- 通话音量：用于语音通话。
- 铃声音量：用于来电铃声。
- 闹钟音量：用于闹钟提醒。

**应用音量**是OpenHarmony提供给三方应用用来控制该应用下所有音频流音量的一种音量类型。三方应用设置应用音量之后，该应用中起的所有音频流默认使用该音量大小。另外具有系统应用权限的应用可以通过UID单独调整指定应用的音量。

**音频流音量**是由应用独立控制的音量设置，仅影响该应用中指定的音频流输出音量大小。例如：媒体播放器可以独立控制其播放音量，而不影响系统音量以及该应用中的其他类型流音量。

系统音量、应用音量和音频流音量的关系如下所示。

- 层级关系：系统音量是全局的，应用音量和音频流音量是局部的。

  应用音量和音频流音量的调整范围受系统音量的限制。例如：系统媒体音量设置为50%，应用音量设置为100%，应用程序的最终输出音量只能达到50%（50% * 100%）。<br>
  音频流音量是对应用音量的更精细化控制。设置了应用音量的三方应用，还可以继续通过音频流音量对指定的音频流进行更加精细化的控制。
- 协同关系：应用最终的输出音量是由系统音量、应用音量和音频流音量共同决定的。例如：系统媒体音量设置为50%，应用音量设置为50%，应用程序中对媒体音频流设置音频流音量为100%，则该音频流最终输出的音量为25%（50% * 50% * 100%）。

OpenHarmony通过系统音量，应用音量和音频流音量协同的方式实现应用对音量的精确控制。

以下各步骤示例为片段代码，可通过示例代码右下方链接获取[完整示例](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRoutingAndVolumeSample)。

## 系统音量

管理系统音量的接口由AudioVolumeManager提供，在使用之前，需要使用[getVolumeManager](../../reference/apis-audio-kit/arkts-apis-audio-AudioManager.md#getvolumemanager9)获取AudioVolumeManager实例。

通过AudioVolumeManager只能获取音量信息及监听音量变化，不能主动调节系统音量。如果应用需要调节系统音量，可以[使用音量面板调节系统音量](#使用音量面板调节系统音量)。

ArkTS-Dyn示例：

<!-- @[getVolumeManager](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRoutingAndVolumeSample/entry/src/main/ets/pages/VolumeManagement.ets) -->

``` TypeScript
import { audio } from '@kit.AudioKit';
// ...

let audioManager = audio.getAudioManager();
let audioVolumeManager = audioManager.getVolumeManager();
```

ArkTS-Sta示例：

<!-- @[getVolumeManager](https://gitcode.com/openharmony/applications_app_samples/blob/OpenHarmony_feature_sta_20260331/code/DocsSample/Media/Audio/AudioRoutingAndVolumeManagerSample-Sta/entry/src/main/ets/pages/VolumeManagement.ets) -->

``` TypeScript
import { audio } from '@kit.AudioKit';
// ...

let audioManager = audio.getAudioManager();
let audioVolumeManager = audioManager.getVolumeManager();
```

### 获取音量信息

使用[AudioVolumeManager](../../reference/apis-audio-kit/arkts-apis-audio-AudioVolumeManager.md)获取指定流类型的音量信息。

示例代码如下所示：

ArkTS-Dyn示例：

<!-- @[getVolumeByStream](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRoutingAndVolumeSample/entry/src/main/ets/pages/VolumeManagement.ets) -->

``` TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
// ...

  try {
    // 获取指定音频流的音量。
    let volume = audioVolumeManager.getVolumeByStream(audio.StreamUsage.STREAM_USAGE_MUSIC);
    console.info(`Succeeded in getting volume by stream. Volume: ${volume}`);
    // ...
  } catch (err) {
    let error = err as BusinessError;
    console.error(`Failed to get volume by stream. Code: ${error.code}, message: ${error.message}`);
    // ...
  }
  // ...

  try {
    // 获取指定音频流的最小音量。
    let volume = audioVolumeManager.getMinVolumeByStream(audio.StreamUsage.STREAM_USAGE_MUSIC);
    console.info(`Succeeded in getting min volume by stream. Volume: ${volume}`);
    // ...
  } catch (err) {
    let error = err as BusinessError;
    console.error(`Failed to get min volume by stream. Code: ${error.code}, message: ${error.message}`);
    // ...
  }
  // ...

  try {
    // 获取指定音频流的最大音量。
    let volume = audioVolumeManager.getMaxVolumeByStream(audio.StreamUsage.STREAM_USAGE_MUSIC);
    console.info(`Succeeded in getting max volume by stream. Volume: ${volume}`);
    // ...
  } catch (err) {
    let error = err as BusinessError;
    console.error(`Failed to get max volume by stream. Code: ${error.code}, message: ${error.message}`);
    // ...
  }
```

ArkTS-Sta示例：

<!-- @[getVolumeByStream](https://gitcode.com/openharmony/applications_app_samples/blob/OpenHarmony_feature_sta_20260331/code/DocsSample/Media/Audio/AudioRoutingAndVolumeManagerSample-Sta/entry/src/main/ets/pages/VolumeManagement.ets) -->

``` TypeScript
import { audio } from '@kit.AudioKit';
// ...

    // 获取指定音频流的音量。
    let volume = audioVolumeManager.getVolumeByStream(audio.StreamUsage.STREAM_USAGE_MUSIC);
    console.info(`Succeeded in getting volume by stream. Volume: ${volume}`);
    // ...

    // 获取指定音频流的最小音量。
    let volume = audioVolumeManager.getMinVolumeByStream(audio.StreamUsage.STREAM_USAGE_MUSIC);
    console.info(`Succeeded in getting min volume by stream. Volume: ${volume}`);
    // ...

    // 获取指定音频流的最大音量。
    let volume = audioVolumeManager.getMaxVolumeByStream(audio.StreamUsage.STREAM_USAGE_MUSIC);
    console.info(`Succeeded in getting max volume by stream. Volume: ${volume}`);
```

### 监听系统音量变化

通过设置监听事件，可以监听系统音量的变化：

> **说明：**
>
> 不同输出设备的系统音量相互独立。当音频流的输出设备发生变更时，当前设备上该流类型的系统音量可能与原设备不同，应用可[监听最高优先级输出设备变化](audio-output-device-management.md#监听最高优先级输出设备变化)，在设备变化后通过系统音量查询接口[getVolumeByStream](../../reference/apis-audio-kit/arkts-apis-audio-AudioVolumeManager.md#getvolumebystream20)重新获取音量值，以更新应用侧维护的音量状态。

ArkTS-Dyn示例：

<!-- @[onStreamVolumeChange](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRoutingAndVolumeSample/entry/src/main/ets/pages/VolumeManagement.ets) -->

``` TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
// ...

  try {
    audioVolumeManager.on('streamVolumeChange', audio.StreamUsage.STREAM_USAGE_MUSIC, (streamVolumeEvent: audio.StreamVolumeEvent) => {
      console.info(`Succeeded in using on function. StreamVolumeEvent: ${JSON.stringify(streamVolumeEvent)}`);
      // ...
    });
  } catch (err) {
    let error = err as BusinessError;
    console.error(`Failed to use on function. Code: ${error.code}, message: ${error.message}`);
    // ...
  }
```

ArkTS-Sta示例：

<!-- @[onStreamVolumeChange](https://gitcode.com/openharmony/applications_app_samples/blob/OpenHarmony_feature_sta_20260331/code/DocsSample/Media/Audio/AudioRoutingAndVolumeManagerSample-Sta/entry/src/main/ets/pages/VolumeManagement.ets) -->

``` TypeScript
import { audio } from '@kit.AudioKit';
// ...

  audioVolumeManager.onStreamVolumeChange(audio.StreamUsage.STREAM_USAGE_MUSIC, (streamVolumeEvent: audio.StreamVolumeEvent) => {
    console.info(`Succeeded in using on function. StreamVolumeEvent: ${JSON.stringify(streamVolumeEvent)}`);
    // ...
  });
```

<!--Del-->
### 调节系统音量（仅对系统应用开放）

目前调节系统音量主要是靠SystemAPI，具体服务于物理音量按键和设置。通过音量按键可以调节系统音量的大小，根据按下的具体按键调用系统接口，实现系统音量的大小调节。调节的音量类型包括媒体、铃声和通知。
<!--DelEnd-->

### 使用音量面板调节系统音量

应用无法直接调节系统音量，可以通过系统音量面板，让用户通过界面操作来调节音量。当用户通过应用内音量面板调节音量时，系统会展示音量提示界面，显性地提示用户系统音量发生改变。

系统提供了ArkTS组件AVVolumePanel（音量面板），应用可以创建该组件，具体样例和介绍请查看参考文档：[avVolumePanel](../../reference/apis-audio-kit/ohos-multimedia-avvolumepanel.md)。

### PC/2in1设备形态的系统音量映射

同为PC/2in1设备，不同设备形态采用的系统音量策略存在差异：

| 设备形态 | 设备范围 | 音量管理策略 |
| -------- | -------- | -------- |
| 传统PC设备 | 笔记本电脑、台式机 | 媒体（音乐、视频、游戏）、来电、闹钟、通话等音量统一归为播放音量。<br>系统提示音和通知音统一归为提示音量。 |
| 二合一设备 | MateBook Edge等 | 同手机、平板保持一致，不同流类型拥有独立的系统音量，包括媒体（音乐、视频、游戏）、来电、通知、闹钟、通话等音量。 |

应用通过[getVolumeByStream](../../reference/apis-audio-kit/arkts-apis-audio-AudioVolumeManager.md#getvolumebystream20)查询音量时，不同流类型在传统PC设备形态下的映射关系如下：

| 流类型（StreamUsage） | 传统PC设备上对应的系统音量类型 |
| -------- | -------- |
| STREAM_USAGE_MUSIC<br>STREAM_USAGE_MOVIE<br>STREAM_USAGE_GAME<br>STREAM_USAGE_AUDIOBOOK<br>STREAM_USAGE_VOICE_COMMUNICATION<br>STREAM_USAGE_VIDEO_COMMUNICATION<br>STREAM_USAGE_VOICE_MESSAGE<br>STREAM_USAGE_RINGTONE<br>STREAM_USAGE_ALARM<br>STREAM_USAGE_VOICE_ASSISTANT<br>STREAM_USAGE_ACCESSIBILITY | 播放音量 |
| STREAM_USAGE_NOTIFICATION | 提示音量 |

与手机等形态相比，传统PC设备形态的系统音量映射存在以下差异：

- **通话音量与媒体音量合并**：VoIP通话、视频通话、语音消息在传统PC设备上统一使用播放音量，不再有独立的通话音量。
- **来电/闹钟音量合并到播放音量**：来电、闹钟在传统PC设备上使用播放音量，不提供单独的来电、闹钟音量调节入口。
- **通知音量合并到提示音量**：传统PC设备上没有独立的通知音量，系统提示音与通知音统一由提示音量控制。
- **不提供独立的声音模式调节入口**：传统PC设备上来电已合并到播放音量，设置界面不提供独立的声音模式（静音/振动）调节入口。
- **播放静音联动提示音量**：传统PC设备的播放音量静音时，提示音量会跟随一起静音，从而实现整机静音的效果。

> **说明：**
>
> 传统PC设备形态对系统音量类型进行收敛，主要基于以下原因：
> - 传统PC设备没有蜂窝通话能力，通话类音频（VoIP、语音消息）与媒体播放共用一套音量更符合桌面使用习惯，也无需维护与听筒强绑定的通话音量。
> - 传统PC设备作为办公/生产力设备，通知和系统提示音不强调响铃属性，统一归入提示音量即可满足提示需求。
> - 收敛音量类型可简化用户的音量调节入口，与常见桌面操作系统的音量交互方式保持一致。

## 应用音量

管理应用音量的接口由AudioVolumeManager提供，在使用之前，需要使用[getVolumeManager](../../reference/apis-audio-kit/arkts-apis-audio-AudioManager.md#getvolumemanager9)获取AudioVolumeManager实例。

当[音量模式](../../reference/apis-audio-kit/arkts-apis-audio-e.md#audiovolumemode19)设置为APP_INDIVIDUAL时，可通过下面示例接口设置、查询应用音量。

### 调节应用音量

ArkTS-Dyn示例：

<!-- @[setAppVolumePercentage](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRoutingAndVolumeSample/entry/src/main/ets/pages/VolumeManagement.ets) -->

``` TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
// ...

let audioManager = audio.getAudioManager();
let audioVolumeManager = audioManager.getVolumeManager();

let appVolumeChangeCallback = (volumeEvent: audio.VolumeEvent) => {
  console.info(`Succeeded in using on function. VolumeEvent: ${JSON.stringify(volumeEvent)}`);
  // ...
};
// ...

  try {
    // 监听应用音量变化。
    audioVolumeManager.on('appVolumeChange', appVolumeChangeCallback);
  } catch (err) {
    let error = err as BusinessError;
    console.error(`Failed to use on function. Code: ${error.code}, message: ${error.message}`);
    // ...
  }
  // ...

  // 设置应用的音量（范围为0到100）。
  audioVolumeManager.setAppVolumePercentage(20).then(() => {
    console.info('Succeeded in setting app volume percentage.');
    // ...
  }).catch((err: BusinessError) => {
    console.error(`Failed to set app volume percentage. Code: ${err.code}, message: ${err.message}`);
    // ...
  });
  // ...

  // 查询应用音量。
  audioVolumeManager.getAppVolumePercentage().then((volume: number) => {
    console.info(`Succeeded in getting app volume percentage. Volume: ${volume}`);
    // ...
  }).catch((err: BusinessError) => {
    console.error(`Failed to get app volume percentage. Code: ${err.code}, message: ${err.message}`);
    // ...
  });
```

ArkTS-Sta示例：

<!-- @[setAppVolumePercentage](https://gitcode.com/openharmony/applications_app_samples/blob/OpenHarmony_feature_sta_20260331/code/DocsSample/Media/Audio/AudioRoutingAndVolumeManagerSample-Sta/entry/src/main/ets/pages/VolumeManagement.ets) -->

``` TypeScript
import { audio } from '@kit.AudioKit';
// ...

let audioManager = audio.getAudioManager();
let audioVolumeManager = audioManager.getVolumeManager();
// ...

let appVolumeChangeCallback = (volumeEvent: audio.VolumeEvent) => {
  console.info(`Succeeded in using on function. VolumeEvent: ${JSON.stringify(volumeEvent)}`);
  // ...
};
// ...

  audioVolumeManager.onAppVolumeChange(appVolumeChangeCallback);
  // ...

  audioVolumeManager.offAppVolumeChange(appVolumeChangeCallback);
  // ...

  // 设置应用的音量（范围为0到100）。
  audioVolumeManager.setAppVolumePercentage(20).then(() => {
    console.info('Succeeded in setting app volume percentage.');
    // ...
  }).catch((err) => {
    console.error(`Failed to set app volume percentage. Code: ${err.code}, message: ${err.message}`);
    // ...
  });
  // ...

  // 查询应用音量。
  audioVolumeManager.getAppVolumePercentage().then((volume) => {
    console.info(`Succeeded in getting app volume percentage. Volume: ${volume}`);
    // ...
  }).catch((err) => {
    console.error(`Failed to get app volume percentage. Code: ${err.code}, message: ${err.message}`);
    // ...
  });
```

<!--Del-->
### 根据UID调节应用音量（仅对系统应用开放）

``` TypeScript
import { audio } from '@kit.AudioKit';

let uid: number = 20010041; // 应用UID。
let audioManager = audio.getAudioManager();
let audioVolumeManager = audioManager.getVolumeManager();

// 设置指定应用的音量（范围为0到100）。
let volume: number = 20;    // 要设置的音量值。
audioVolumeManager.setAppVolumePercentageForUid(uid, volume).then(() => {
  console.info(`set app volume success.`);
});

// 获取指定应用的音量（范围为0到100）。
audioVolumeManager.getAppVolumePercentageForUid(uid).then((value: number) => {
  console.info(`app volume is ${value}.`);
});

// 查询应用音量是否已静音。
audioVolumeManager.isAppVolumeMutedForUid(uid, true).then((value: boolean) => {
  console.info(`app muted state is ${value}.`);
});

// 设置应用静音状态。
audioVolumeManager.setAppVolumeMutedForUid(uid, true).then(() => {
  console.info(`set app mute state success.`);
});

// 监听应用音量变化，on方法和off方法传入callback参数一致，off方法取消对应on方法订阅的监听。
let appVolumeChangeForUidCallback = (volumeEvent: audio.VolumeEvent) => {
  console.info(`VolumeType of stream: ${volumeEvent.volumeType} `);
  console.info(`Volume level: ${volumeEvent.volume} `);
  console.info(`Whether to updateUI: ${volumeEvent.updateUi} `);
};
audioVolumeManager.on('appVolumeChangeForUid', uid, appVolumeChangeForUidCallback);
audioVolumeManager.off('appVolumeChangeForUid', appVolumeChangeForUidCallback);
```
<!--DelEnd-->

## 音频流音量

应用可使用[AVPlayer](../../reference/apis-media-kit/arkts-apis-media-f.md#mediacreateavplayer9)的[setVolume](../../reference/apis-media-kit/arkts-apis-media-AVPlayer.md#setvolume9)或[AudioRenderer](../../reference/apis-audio-kit/arkts-apis-audio-f.md#audiocreateaudiorenderer8)的[setVolume](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#setvolume9)设置音频流音量。

使用[AudioRenderer](../../reference/apis-audio-kit/arkts-apis-audio-f.md#audiocreateaudiorenderer8)的[setVolume](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#setvolume9)和[getVolume](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#getvolume12)接口分别完成音频流音量的设置和获取。

示例代码如下所示：

ArkTS-Dyn示例：

<!-- @[setVolume](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRoutingAndVolumeSample/entry/src/main/ets/pages/VolumeManagement.ets) -->

``` TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
// ...

    // 设置音频流音量，音量范围为[0.0-1.0]。
    audioRenderer.setVolume(0.1).then(() => {
      console.info('Succeeded in setting volume.');
      // ...
    }).catch((err: BusinessError) => {
      console.error(`Failed to set volume. Code: ${err.code}, message: ${err.message}`);
      // ...
    });
    // ...

    try {
      // 获取音频流音量。
      let volume: number = audioRenderer.getVolume();
      console.info(`Succeeded in getting volume. Volume: ${volume}`);
      // ...
    } catch (err) {
      let error = err as BusinessError;
      console.error(`Failed to get volume. Code: ${error.code}, message: ${error.message}`);
      // ...
    }
```

ArkTS-Sta示例：

<!-- @[setVolume](https://gitcode.com/openharmony/applications_app_samples/blob/OpenHarmony_feature_sta_20260331/code/DocsSample/Media/Audio/AudioRoutingAndVolumeManagerSample-Sta/entry/src/main/ets/pages/VolumeManagement.ets) -->

``` TypeScript
import { BusinessError } from '@kit.BasicServicesKit';
// ...

    (audioRenderer as audio.AudioRenderer).setVolume(0.1).then(() => {
      console.info('Succeeded in setting volume.');
      // ...
    }).catch((err) => {
      console.error(`Failed to set volume. Code: ${err.code}, message: ${err.message}`);
      // ...
    });
    // ...

    try {
      let volume = (audioRenderer as audio.AudioRenderer).getVolume();
      console.info(`Succeeded in getting volume. Volume: ${volume}`);
      // ...
    } catch (err) {
      let error = err as BusinessError;
      console.error(`Failed to get volume. Code: ${error.code}, message: ${error.message}`);
      // ...
    }
```

<!--Del-->
### 监听活跃流变化（仅对系统应用开放）

通过设置监听事件，可以监听活跃流的变化。

``` TypeScript
import { audio } from '@kit.AudioKit';

// 监听活跃流变化，on方法和off方法传入callback参数一致，off方法取消对应on方法订阅的监听。
let activeVolumeTypeChangeCallback = (volumeType: audio.AudioVolumeType) => {
  console.info(`VolumeType of stream: ${volumeType} `);
};
audioVolumeManager.on('activeVolumeTypeChange', activeVolumeTypeChangeCallback);
audioVolumeManager.off('activeVolumeTypeChange', activeVolumeTypeChangeCallback);

// 取消该事件的所有监听。
audioVolumeManager.off('activeVolumeTypeChange');
```
<!--DelEnd-->

## 相关资源

- [音频播放开发概述](audio-playback-overview.md)
- [使用AudioRenderer开发音频播放功能(ArkTS)](using-audiorenderer-for-playback.md)
- [选择合适的播放流类型](using-right-streamusage-for-playback.md)
- [音量变化回调类问题定位指导](audio-stream-volume-callback-debugging.md)