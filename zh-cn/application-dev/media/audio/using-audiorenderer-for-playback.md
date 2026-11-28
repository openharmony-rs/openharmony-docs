---
kits: ["Audio Kit / 音频服务"]
description: "指导ArkTS开发者使用AudioRenderer播放PCM音频，包括创建渲染器、写入数据、状态监听等播放全流程。"
keywords: [AudioRenderer, 音频播放, 音频渲染, 音频数据写入, StreamUsage, 音频采样率]
doctype: guide
status: active
---
# 使用AudioRenderer开发音频播放功能(ArkTS)
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @boxwall-->
<!--Designer: @magekkkk-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->

AudioRenderer是音频渲染器，用于播放PCM（Pulse Code Modulation）音频数据，相比[AVPlayer](../media/using-avplayer-for-playback.md)而言，可以在输入前添加数据预处理，更适合有音频开发经验的开发者，以实现更灵活的播放功能。

## 开发指导

使用AudioRenderer播放音频涉及到AudioRenderer实例的创建、音频渲染参数的配置、渲染的开始与停止、资源的释放等。本开发指导将以一次渲染音频数据的过程为例，向开发者讲解如何使用AudioRenderer进行音频渲染，建议搭配[AudioRenderer](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md)的API说明阅读。

下图展示了AudioRenderer的状态变化，在创建实例后，调用对应的方法可以进入指定的状态实现对应的行为。需要注意的是在确定的状态执行不合适的方法可能导致AudioRenderer发生错误，建议开发者在调用状态转换的方法前进行状态检查，避免程序运行产生预期以外的结果。

为保证UI线程不被阻塞，大部分AudioRenderer调用都是异步的。对于每个API均提供了callback函数和Promise函数，以下示例均采用callback函数。

**图1** AudioRenderer状态变化示意图

![AudioRenderer status change](figures/audiorenderer-status-change.png)

在进行应用开发的过程中，建议开发者通过[on('stateChange')](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#onstatechange8)方法订阅AudioRenderer的状态变更。因为针对AudioRenderer的某些操作，仅在音频播放器在固定状态时才能执行。如果应用在音频播放器处于错误状态时执行操作，系统可能会抛出异常或生成其他未定义的行为。

- prepared状态：通过调用[audio.createAudioRenderer](../../reference/apis-audio-kit/arkts-apis-audio-f.md#audiocreateaudiorenderer8)方法进入到该状态。
- running状态：正在进行音频数据播放，可以在prepared状态通过调用[start](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#start8)方法进入此状态，也可以在paused状态和stopped状态通过调用[start](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#start8)方法进入此状态。
- paused状态：在running状态可以通过调用[pause](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#pause8)方法暂停音频数据的播放并进入paused状态，暂停播放之后可以通过调用[start](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#start8)方法继续音频数据播放。
- stopped状态：在paused/running状态可以通过[stop](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#stop8)方法停止音频数据的播放。
- released状态：在prepared、paused、stopped等状态，用户均可通过[release](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#release8)方法释放掉所有占用的硬件和软件资源，并且不会再进入其他任何状态。

当音频流处于工作状态（非released状态）时，需要占用系统的音频流资源。由于系统对音频流数量有限制，所以当客户端暂时不使用音频流时，调用release()回收音频资源，做好资源利用，避免后续创建音频流失败。

### 开发步骤及注意事项

以下各步骤示例为代码片段，可通过示例代码右下方链接获取[完整示例](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleJS)。

1. 配置音频渲染参数并创建AudioRenderer实例，音频渲染参数的详细信息可以查看[AudioRendererOptions](../../reference/apis-audio-kit/arkts-apis-audio-i.md#audiorendereroptions8)。

   ArkTS-Dyn示例：

   <!-- @[create_audiorender](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleJS/entry/src/main/ets/pages/renderer.ets) --> 
   
   ``` TypeScript
   import { audio } from '@kit.AudioKit';
   // ...
   // 从API版本26.0.0开始，参数samplingRate支持number类型。
   // 音频渲染扩展支持8000Hz到384000Hz范围内以10Hz为步长的采样率值。具体设备支持的采样率规格会存在差异。
   let audioStreamInfo: audio.AudioStreamInfo = {
     samplingRate: audio.AudioSamplingRate.SAMPLE_RATE_48000, // 采样率。
     channels: audio.AudioChannel.CHANNEL_2, // 通道。
     sampleFormat: audio.AudioSampleFormat.SAMPLE_FORMAT_S16LE, // 采样格式。
     encodingType: audio.AudioEncodingType.ENCODING_TYPE_RAW // 编码格式。
   };
   let audioRendererInfo: audio.AudioRendererInfo = {
     usage: audio.StreamUsage.STREAM_USAGE_MUSIC, // 音频流使用类型：音乐。根据业务场景配置，参考StreamUsage。
     rendererFlags: 0 // 音频渲染器标志。
   };
   let audioRendererOptions: audio.AudioRendererOptions = {
     streamInfo: audioStreamInfo,
     rendererInfo: audioRendererInfo
   };
   // ...
     audio.createAudioRenderer(audioRendererOptions, (err, renderer) => { // 创建AudioRenderer实例。
       if (!err) {
         console.info('Succeeded in creating audio renderer.');
         // ...
         audioRenderer = renderer;
         if (audioRenderer !== undefined) {
           audioRenderer.on('writeData', writeDataCallback);
           // ...
         }
       } else {
         console.error(`Failed to create audio renderer. Code: ${err.code}, message: ${err.message}`);
         globalLogUpdate(`Failed to create audio renderer. Code: ${err.code}, message: ${err.message}`, false);
       }
     });
   ```

   ArkTS-Sta示例：

   <!-- @[create_audiorender](https://gitcode.com/openharmony/applications_app_samples/blob/OpenHarmony_feature_sta_20260331/code/DocsSample/Media/Audio/AudioRendererAndHapticSampleJS-Sta/entry/src/main/ets/pages/renderer.ets) -->
   
   ``` TypeScript
   import { audio } from '@kit.AudioKit';
   // ...
   let audioStreamInfo: audio.AudioStreamInfo = {
     samplingRate: audio.AudioSamplingRate.SAMPLE_RATE_48000, // 采样率。
     channels: audio.AudioChannel.CHANNEL_2, // 通道。
     sampleFormat: audio.AudioSampleFormat.SAMPLE_FORMAT_S16LE, // 采样格式。
     encodingType: audio.AudioEncodingType.ENCODING_TYPE_RAW // 编码格式。
   };
   let audioRendererInfo: audio.AudioRendererInfo = {
     usage: audio.StreamUsage.STREAM_USAGE_MUSIC, // 音频流使用类型：音乐。根据业务场景配置，参考StreamUsage。
     rendererFlags: 0 // 音频渲染器标志。
   };
   let audioRendererOptions: audio.AudioRendererOptions = {
     streamInfo: audioStreamInfo,
     rendererInfo: audioRendererInfo
   };
   // ...
     try {
       let renderer: audio.AudioRenderer | null = await audio.createAudioRenderer(audioRendererOptions);
       console.info('Succeeded in creating audio renderer.');
       // ...
       if (renderer != null) {
         audioRenderer = renderer;
         audioRenderer!.onWriteData(writeDataCallback);
         // ...
       }
     } catch (err) {
       let e = err as BusinessError;
       console.info(`Failed to create audio renderer. Code: ${e.code}, message: ${e.message}`);
       globalLogUpdate(`Failed to create audio renderer. Code: ${e.code}, message: ${e.message}`, false);
     }
   ```

2. 调用[on('writeData')](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#onwritedata11)方法，订阅监听音频数据写入回调，推荐使用API version 12支持返回回调结果的方式。

   - API version 12开始该方法支持返回回调结果，系统可以根据开发者返回的值来决定此次回调中的数据是否播放。

     > **注意：**
     > 
     > - 能填满回调所需长度数据的情况下，返回audio.AudioDataCallbackResult.VALID，系统会取用完整长度的数据缓冲进行播放。请不要在未填满数据的情况下返回audio.AudioDataCallbackResult.VALID，否则会导致杂音、卡顿等现象。
     > - 在无法填满回调所需长度数据的情况下，建议开发者返回audio.AudioDataCallbackResult.INVALID，系统不会处理该段音频数据，然后会再次向应用请求数据，确认数据填满后返回audio.AudioDataCallbackResult.VALID。
     > - 回调函数结束后，音频服务会把缓冲中数据放入队列里等待播放，因此请勿在回调外再次更改缓冲中的数据。对于最后一帧，如果数据不够填满缓冲长度，开发者需要使用剩余数据拼接空数据的方式，将缓冲填满，避免缓冲内的历史脏数据对播放效果产生不良的影响。

     ArkTS-Dyn示例：

     <!-- @[init_oncallback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleJS/entry/src/main/ets/pages/renderer.ets) -->  
     
     ``` TypeScript
     import { audio } from '@kit.AudioKit';
     import { BusinessError } from '@kit.BasicServicesKit';
     import { fileIo } from '@kit.CoreFileKit';
     import { common } from '@kit.AbilityKit';
     // ...
     class Options {
       public offset?: number;
       public length?: number;
     }
     // ...
       let bufferSize: number = 0;
       let file = await context.resourceManager.getRawFd('S16LE_2_48000.pcm');
       writeDataCallback = (buffer: ArrayBuffer) => {
         let options: Options = {
           offset: bufferSize + file.offset,
           length: buffer.byteLength
         };
         if (bufferSize > file.length) {
           return audio.AudioDataCallbackResult.INVALID;
         }
         try {
           let bufferLength = fileIo.readSync(file.fd, buffer, options);
           bufferSize += buffer.byteLength;
           // 系统会判定buffer有效，正常播放。
           // ...
           return audio.AudioDataCallbackResult.VALID;
         } catch (error) {
           console.error(`Failed to read file. Code: ${error.code}, message: ${error.message}`);
           // 系统会判定buffer无效，不播放。
           // ...
           return audio.AudioDataCallbackResult.INVALID;
         }
       };
       // ...
             audioRenderer.on('writeData', writeDataCallback);
     ```

     ArkTS-Sta示例：

     <!-- @[init_oncallback](https://gitcode.com/openharmony/applications_app_samples/blob/OpenHarmony_feature_sta_20260331/code/DocsSample/Media/Audio/AudioRendererAndHapticSampleJS-Sta/entry/src/main/ets/pages/renderer.ets) --> 
     
     ``` TypeScript
     import { audio } from '@kit.AudioKit';
     import { BusinessError } from '@kit.BasicServicesKit';
     import { fileIo as fs } from '@kit.CoreFileKit';
     import { common } from '@kit.AbilityKit';
     // ...
     // ...
       let bufferSize: long = 0;
       let file = await context.resourceManager.getRawFd('S16LE_2_48000.pcm');
       writeDataCallback = (buffer: ArrayBuffer) => {
         let options: ReadOptions = {
           offset: bufferSize + file.offset,
           length: buffer.byteLength
         };
         if (bufferSize > file.length) {
           return audio.AudioDataCallbackResult.INVALID;
         }
         try {
           let bufferLength = fs.readSync(file.fd, buffer, options);
           bufferSize += buffer.byteLength;
           // 系统会判定buffer有效，正常播放。
           // ...
           return audio.AudioDataCallbackResult.VALID;
         } catch (error) {
           console.error(`Failed to read file. Code: ${error.code}, message: ${error.message}`);
           // 系统会判定buffer无效，不播放。
           // ...
           return audio.AudioDataCallbackResult.INVALID;
         }
       };
       // ...
           audioRenderer!.onWriteData(writeDataCallback);
     ```

   - API version 11该方法不支持返回回调结果，系统默认回调中的数据均为有效数据。

     > **注意：**
     >
     > - 开发者应避免在主线程中注册回调，以免被其他业务阻塞导致响应回调不及时造成卡顿。建议使用独立的异步线程池处理回调。
     > - 请确保填满回调所需长度数据，否则会导致杂音、卡顿等现象。
     > - 在无法填满回调所需长度数据的情况下，建议开发者选择暂时停止写入数据（不暂停音频流），阻塞回调函数，等待数据充足时，再继续写入数据，确保数据填满。在阻塞回调函数后，如需调用AudioRenderer相关接口，需先解阻塞。
     > - 开发者如果不希望播放本次回调中的音频数据，可以主动将回调中的数据块置空（置空后，也会被系统统计到已写入的数据，播放静音帧）。
     > - 回调函数结束后，音频服务会把缓冲中数据放入队列里等待播放，因此请勿在回调外再次更改缓冲中的数据。对于最后一帧，如果数据不够填满缓冲长度，开发者需要使用剩余数据拼接空数据的方式，将缓冲填满，避免缓冲内的历史脏数据对播放效果产生不良的影响。
     > - 在写数据回调中，避免与耗时业务耦合或等待其他业务操作，例如写数据时不要等待UI绘制。否则，可能会导致数据传输不及时，从而产生卡顿现象。

     ArkTS-Dyn示例：

     <!-- @[init_callback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleJS/entry/src/main/ets/pages/renderer.ets) -->  
     
     ``` TypeScript
     import { BusinessError } from '@kit.BasicServicesKit';
     import { fileIo } from '@kit.CoreFileKit';
     import { common } from '@kit.AbilityKit';
     // ...
     class Options {
       public offset?: number;
       public length?: number;
     }
     // ...
       let bufferSize: number = 0;
       let file = await context.resourceManager.getRawFd('S16LE_2_48000.pcm');
       writeDataCallback = (buffer: ArrayBuffer) => {
         let options: Options = {
           offset: bufferSize + file.offset,
           length: buffer.byteLength
         };
         // ...
             audioRenderer.on('writeData', writeDataCallback);
     ```

     ArkTS-Sta示例：

     <!-- @[init_callback](https://gitcode.com/openharmony/applications_app_samples/blob/OpenHarmony_feature_sta_20260331/code/DocsSample/Media/Audio/AudioRendererAndHapticSampleJS-Sta/entry/src/main/ets/pages/renderer.ets) -->  
     
     ``` TypeScript
     import { BusinessError } from '@kit.BasicServicesKit';
     import { fileIo as fs } from '@kit.CoreFileKit';
     import { common } from '@kit.AbilityKit';
     // ...
     // ...
       let bufferSize: long = 0;
       let file = await context.resourceManager.getRawFd('S16LE_2_48000.pcm');
       writeDataCallback = (buffer: ArrayBuffer) => {
         let options: ReadOptions = {
           offset: bufferSize + file.offset,
           length: buffer.byteLength
         };
         // ...
           audioRenderer!.onWriteData(writeDataCallback);
     ```

3. 调用[start](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#start8)方法进入running状态，开始渲染音频。

   ArkTS-Dyn示例：

   <!-- @[render_start](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleJS/entry/src/main/ets/pages/renderer.ets) -->
   
   ``` TypeScript
   import { BusinessError } from '@kit.BasicServicesKit';
   // ...
       audioRenderer.start((err: BusinessError) => {
         if (err) {
           console.error(`Failed to start audio renderer. Code: ${err.code}, message: ${err.message}`);
           // ...
         } else {
           console.info('Succeeded in starting audio renderer.');
           // ...
         }
       });
   ```

   ArkTS-Sta示例：

   <!-- @[render_start](https://gitcode.com/openharmony/applications_app_samples/blob/OpenHarmony_feature_sta_20260331/code/DocsSample/Media/Audio/AudioRendererAndHapticSampleJS-Sta/entry/src/main/ets/pages/renderer.ets) -->
   
   ``` TypeScript
   import { BusinessError } from '@kit.BasicServicesKit';
   // ...
       audioRenderer!.start().then(() => {
         console.info('Succeeded in starting audio renderer.');
         // ...
       }).catch((err: Error) => {
         console.error(`Failed to start audio renderer. Code: ${err.code}, message: ${err.message}`);
         // ...
       });
   ```

4. 调用[stop](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#stop8)方法停止渲染。

   ArkTS-Dyn示例：

   <!-- @[render_stop](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleJS/entry/src/main/ets/pages/renderer.ets) -->
   
   ``` TypeScript
   import { BusinessError } from '@kit.BasicServicesKit';
   // ...
       audioRenderer.stop((err: BusinessError) => {
         if (err) {
           console.error(`Failed to stop audio renderer. Code: ${err.code}, message: ${err.message}`);
           // ...
         } else {
           console.info('Succeeded in stopping audio renderer.');
           // ...
         }
       });
   ```

   ArkTS-Sta示例：

   <!-- @[render_stop](https://gitcode.com/openharmony/applications_app_samples/blob/OpenHarmony_feature_sta_20260331/code/DocsSample/Media/Audio/AudioRendererAndHapticSampleJS-Sta/entry/src/main/ets/pages/renderer.ets) -->
   
   ``` TypeScript
   import { BusinessError } from '@kit.BasicServicesKit';
   // ...
       audioRenderer!.stop().then(() => {
         console.info('Succeeded in stopping audio renderer.');
         // ...
       }).catch((err: Error) => {
         console.error(`Failed to stop audio renderer. Code: ${err.code}, message: ${err.message}`);
         // ...
       });
   ```

5. 调用[release](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#release8)方法销毁实例，释放资源。

   应用需根据实际业务需求合理使用AudioRenderer实例，按需创建并及时释放，避免占用过多音频资源导致异常。

   ArkTS-Dyn示例：

   <!-- @[render_release](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleJS/entry/src/main/ets/pages/renderer.ets) --> 
   
   ``` TypeScript
   import { BusinessError } from '@kit.BasicServicesKit';
   // ...
       audioRenderer.release((err: BusinessError) => {
         if (err) {
           console.error(`Failed to release audio renderer. Code: ${err.code}, message: ${err.message}`);
           // ...
         } else {
           console.info('Succeeded in releasing audio renderer.');
           // ...
         }
       });
       // 关闭沙箱文件。
       await context.resourceManager.closeRawFd('S16LE_2_48000.pcm');
   ```

   ArkTS-Sta示例：

   <!-- @[render_release](https://gitcode.com/openharmony/applications_app_samples/blob/OpenHarmony_feature_sta_20260331/code/DocsSample/Media/Audio/AudioRendererAndHapticSampleJS-Sta/entry/src/main/ets/pages/renderer.ets) -->
   
   ``` TypeScript
   import { BusinessError } from '@kit.BasicServicesKit';
   // ...
       audioRenderer!.release().then(() => {
         // 关闭沙箱文件。
         console.info('Succeeded in releasing audio renderer.');
         // ...
       }).catch((err: Error) => {
         console.error(`Failed to release audio renderer. Code: ${err.code}, message: ${err.message}`);
         // ...
       });
   ```

### 等待音频数据场景的处理建议

在音频播放过程中，应用可能因网络下载等待等原因暂时无法提供音频数据。从API版本26.1.0开始，应用可以调用[standby](../../reference/apis-audio-kit/arkts-apis-audio-AudioRenderer.md#standby)接口让音频流进入standby状态，暂停数据回调，避免空转。已写入系统的缓存数据会继续播放完毕。退出standby后，数据回调恢复。仅STREAM_USAGE_MUSIC、STREAM_USAGE_MOVIE、STREAM_USAGE_GAME、STREAM_USAGE_AUDIOBOOK类型的播放流支持standby。

**进入standby状态：**

<!-- @[render_standby_enter](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleJS/entry/src/main/ets/pages/renderer.ets) --> 

``` TypeScript
async function enterStandby() {
  if (audioRenderer !== undefined) {
    // 进入standby状态。仅在STATE_RUNNING状态下可调用。
    audioRenderer.standby(true).then(() => {
      console.info('Succeeded in entering standby.');
      // 数据回调已暂停，已写入的缓存继续播放。
    }).catch((err: BusinessError) => {
      console.error(`Failed to enter standby. Code: ${err.code}, message: ${err.message}`);
    });
  }
}
```

**退出standby状态：**

<!-- @[render_standby_exit](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleJS/entry/src/main/ets/pages/renderer.ets) --> 

``` TypeScript
async function exitStandby() {
  if (audioRenderer !== undefined) {
    // 退出standby状态。仅在standby状态下可调用。
    audioRenderer.standby(false).then(() => {
      console.info('Succeeded in exiting standby.');
      // 数据回调恢复。
    }).catch((err: BusinessError) => {
      console.error(`Failed to exit standby. Code: ${err.code}, message: ${err.message}`);
    });
  }
}
```

### 选择正确的StreamUsage

创建AudioRenderer实例时，开发者需要根据应用场景指定播放器的`StreamUsage`，选择正确的`StreamUsage`可以避免用户遇到不符合预期的行为。

在音频API文档[StreamUsage](../../reference/apis-audio-kit/arkts-apis-audio-e.md#streamusage)介绍中，列举了每一种类型推荐的应用场景。例如音乐场景推荐使用`STREAM_USAGE_MUSIC`，电影或者视频场景推荐使用`STREAM_USAGE_MOVIE`，游戏场景推荐使用`STREAM_USAGE_GAME`，等等。

如果开发者配置了不正确的`StreamUsage`，可能带来一些不符合预期的行为。例如以下场景。

- 游戏场景错误使用`STREAM_USAGE_MUSIC`类型，游戏应用将无法和其他音乐应用并发播放，而游戏场景通常可以与其他音乐应用并发播放。
- 导航场景错误使用`STREAM_USAGE_MUSIC`类型，导航应用播报时会导致正在播放的音乐停止播放，而导航场景我们通常期望正在播放的音乐仅降低音量播放。

### 配置合适的音频采样率

采样率：指音频每秒单个声道样点数，单位为Hz。

重采样：根据输入输出音频采样率的差异，进行上采样（通过插值增加样点数）或下采样（通过抽取减少样点数）。

AudioRenderer支持枚举类型[AudioSamplingRate](../../reference/apis-audio-kit/arkts-apis-audio-e.md#audiosamplingrate8)中定义的所有采样率。

若通过AudioRenderer设置的输入音频采样率与设备输出采样率不一致，系统会将输入音频重采样为设备输出采样率。

若为减少重采样功耗，可使用采样率与输出设备采样率一致的输入音频。推荐使用48k采样率。

### 适配屏幕投射

> **注意：**
>
> 投射VoIP（Voice over IP，网络语音通话）类音频可能涉及通话内容等个人信息，开发者需要结合业务场景做好用户授权与隐私保护。

屏幕投射（无线投屏）场景可以将手机上的声音和画面远程投到PC等设备上，直播业务可以基于系统无线投屏能力获取手机侧音频数据。音频数据按照“应用→音频系统→隐私类型管控→远程投到对端”的链路传递。

媒体类音频默认不受隐私类型管控，通话、语音会议、游戏类语音等隐私场景的音频默认不会被捕获并投送到直播中；如果业务将隐私类型设置为`PRIVACY_TYPE_SHARED`，这些音频将会被投送到直播中。

音频流[StreamUsage](../../reference/apis-audio-kit/arkts-apis-audio-e.md#streamusage)的用途与隐私类型[AudioPrivacyType](../../reference/apis-audio-kit/arkts-apis-audio-e.md#audioprivacytype10)会影响两类行为：其他应用直接录制本应用播放的音频，以及音频随屏幕投射输出到远端设备。内录和投射在音频系统侧均按隐私类型进行管控。下文以使用AudioRenderer播放音频为例说明。

使用AudioRenderer时，可以通过[AudioRendererOptions](../../reference/apis-audio-kit/arkts-apis-audio-i.md#audiorendereroptions8)中的`privacyType`字段设置隐私类型。该字段为可选字段，默认值为`PRIVACY_TYPE_PUBLIC`，需要在调用[audio.createAudioRenderer](../../reference/apis-audio-kit/arkts-apis-audio-f.md#audiocreateaudiorenderer8)创建实例时通过`options`参数进行配置。媒体场景无需关注`privacyType`字段，使用默认值即可。需要投射VoIP类音频的场景，将隐私类型设置为`PRIVACY_TYPE_SHARED`；需要同时禁止音频被录制和投射的场景，设置为`PRIVACY_TYPE_PRIVATE`。

在默认隐私类型`PRIVACY_TYPE_PUBLIC`下：

- 媒体类音频流（例如`STREAM_USAGE_MUSIC`、`STREAM_USAGE_MOVIE`、`STREAM_USAGE_GAME`、`STREAM_USAGE_AUDIOBOOK`）可以被其他应用录制，也可以被屏幕投射。
- 出于隐私安全考虑，非系统应用不支持录制其他应用的VoIP类音频流（例如`STREAM_USAGE_VOICE_COMMUNICATION`、`STREAM_USAGE_VIDEO_COMMUNICATION`），这些音频流也不会被屏幕投射。

`PRIVACY_TYPE_SHARED`主要用于VoIP类音频投射。从API版本21开始，如需投射VoIP类音频，开发者需要将隐私类型设置为`PRIVACY_TYPE_SHARED`。设置后，VoIP类音频可以被投射，但音频流不可以被其他应用录制。

各隐私类型的录制与投射行为如下。

| 隐私类型 | 是否可被其他应用录制 | 是否允许屏幕投射 | 说明 |
| --- | --- | --- | --- |
| PRIVACY_TYPE_PUBLIC | 是 | 是 | 默认隐私类型。媒体类音频可以被其他应用录制，也可以被屏幕投射；出于隐私安全考虑，非系统应用不支持录制其他应用的VoIP类音频（如`STREAM_USAGE_VOICE_COMMUNICATION`、`STREAM_USAGE_VIDEO_COMMUNICATION`），这些音频流不会被投射。 |
| PRIVACY_TYPE_PRIVATE | 否 | 否 | 音频流不可以被其他应用录制或屏幕投射。 |
| PRIVACY_TYPE_SHARED | 否 | 是 | 媒体类音频和VoIP类音频均可被投射，但音频流不可以被其他应用录制。适用于游戏直播中的语音通话、语音通话投射、会议投射等场景。<br>从API版本21开始支持。 |

典型场景与推荐配置如下。

- 游戏直播：游戏自身的媒体类音频默认可被投射。若游戏内的语音通话音频需要一并投射，应将通话音频流的隐私类型设置为`PRIVACY_TYPE_SHARED`。
- 语音通话投射：将通话音频流的隐私类型设置为`PRIVACY_TYPE_SHARED`，通话音频即可通过屏幕投射输出到远端设备。
- 会议投射：将会议音频流的隐私类型设置为`PRIVACY_TYPE_SHARED`，会议音频即可通过屏幕投射输出到远端设备。

### 完整示例

下面展示了使用AudioRenderer渲染音频文件的示例代码。

ArkTS-Dyn示例：

<!-- @[render_process](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleJS/entry/src/main/ets/pages/renderer.ets) -->   

``` TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { fileIo } from '@kit.CoreFileKit';
import { common } from '@kit.AbilityKit';
// ...
class Options {
  public offset?: number;
  public length?: number;
}
// ...

let audioRenderer: audio.AudioRenderer | undefined = undefined;
// 从API版本26.0.0开始，参数samplingRate支持number类型。
// 音频渲染扩展支持8000Hz到384000Hz范围内以10Hz为步长的采样率值。具体设备支持的采样率规格会存在差异。
let audioStreamInfo: audio.AudioStreamInfo = {
  samplingRate: audio.AudioSamplingRate.SAMPLE_RATE_48000, // 采样率。
  channels: audio.AudioChannel.CHANNEL_2, // 通道。
  sampleFormat: audio.AudioSampleFormat.SAMPLE_FORMAT_S16LE, // 采样格式。
  encodingType: audio.AudioEncodingType.ENCODING_TYPE_RAW // 编码格式。
};
let audioRendererInfo: audio.AudioRendererInfo = {
  usage: audio.StreamUsage.STREAM_USAGE_MUSIC, // 音频流使用类型：音乐。根据业务场景配置，参考StreamUsage。
  rendererFlags: 0 // 音频渲染器标志。
};
let audioRendererOptions: audio.AudioRendererOptions = {
  streamInfo: audioStreamInfo,
  rendererInfo: audioRendererInfo
};
let writeDataCallback: audio.AudioRendererWriteDataCallback;

async function initArguments(context: common.UIAbilityContext) {
  let bufferSize: number = 0;
  let file = await context.resourceManager.getRawFd('S16LE_2_48000.pcm');
  writeDataCallback = (buffer: ArrayBuffer) => {
    let options: Options = {
      offset: bufferSize + file.offset,
      length: buffer.byteLength
    };
    if (bufferSize > file.length) {
      return audio.AudioDataCallbackResult.INVALID;
    }
    try {
      let bufferLength = fileIo.readSync(file.fd, buffer, options);
      bufferSize += buffer.byteLength;
      // 系统会判定buffer有效，正常播放。
      if (bufferSize > file.length) {
        let view = new DataView(buffer);
        for (let i = bufferSize - file.length; i < buffer.byteLength; i++) {
          // 空白区域填充静音数据。当使用音频采样格式为SAMPLE_FORMAT_U8时0x80为静音数据，使用其他采样格式时0为静音数据。
          view.setUint8(i, 0);
        }
      }
      // API version 11不支持返回回调结果，从API version 12开始支持返回回调结果。
      // 如果开发者不希望播放某段buffer，返回audio.AudioDataCallbackResult.INVALID即可。
      return audio.AudioDataCallbackResult.VALID;
    } catch (error) {
      console.error(`Failed to read file. Code: ${error.code}, message: ${error.message}`);
      // ...
      // API version 11不支持返回回调结果，从API version 12开始支持返回回调结果。
      return audio.AudioDataCallbackResult.INVALID;
    }
  };
}

// 初始化，创建实例，设置监听事件。
async function init() {
  audio.createAudioRenderer(audioRendererOptions, (err, renderer) => { // 创建AudioRenderer实例。
    if (!err) {
      console.info('Succeeded in creating audio renderer.');
      // ...
      audioRenderer = renderer;
      if (audioRenderer !== undefined) {
        audioRenderer.on('writeData', writeDataCallback);
        // ...
      }
    } else {
      console.error(`Failed to create audio renderer. Code: ${err.code}, message: ${err.message}`);
      // ...
    }
  });
}

// 开始一次音频渲染。
async function start() {
  if (audioRenderer !== undefined) {
    let stateGroup = [audio.AudioState.STATE_PREPARED, audio.AudioState.STATE_PAUSED, audio.AudioState.STATE_STOPPED];
    if (stateGroup.indexOf(audioRenderer.state.valueOf()) === -1) { // 当且仅当状态为prepared、paused和stopped之一时才能启动渲染。
      console.error('Audio renderer state is invalid.');
      // ...
      return;
    }
    // 启动渲染。
    audioRenderer.start((err: BusinessError) => {
      if (err) {
        console.error(`Failed to start audio renderer. Code: ${err.code}, message: ${err.message}`);
        // ...
      } else {
        console.info('Succeeded in starting audio renderer.');
        // ...
      }
    });
  }
}

async function pause() {
  // 暂停渲染。
  if (audioRenderer !== undefined) {
    // 只有渲染器状态为running的时候才能暂停。
    if (audioRenderer.state.valueOf() !== audio.AudioState.STATE_RUNNING) {
      console.info('Audio renderer state is not running.');
      // ...
      return;
    }
    // 暂停渲染。
    audioRenderer.pause((err: BusinessError) => {
      if (err) {
        console.error(`Failed to pause audio renderer. Code: ${err.code}, message: ${err.message}`);
        // ...
      } else {
        console.info('Succeeded in pausing audio renderer.');
        // ...
      }
    });
  }
}

// 停止渲染。
async function stop() {
  if (audioRenderer !== undefined) {
    // 只有渲染器状态为running或paused的时候才可以停止。
    if (audioRenderer.state.valueOf() !== audio.AudioState.STATE_RUNNING &&
      audioRenderer.state.valueOf() !== audio.AudioState.STATE_PAUSED) {
      console.info('Audio renderer state is not running or paused.');
      // ...
      return;
    }
    // 停止渲染。
    audioRenderer.stop((err: BusinessError) => {
      if (err) {
        console.error(`Failed to stop audio renderer. Code: ${err.code}, message: ${err.message}`);
        // ...
      } else {
        console.info('Succeeded in stopping audio renderer.');
        // ...
      }
    });
  }
}

// 销毁实例，释放资源。
async function release(context: common.UIAbilityContext) {
  if (audioRenderer !== undefined) {
    // 渲染器状态不是released状态，才能release。
    if (audioRenderer.state.valueOf() === audio.AudioState.STATE_RELEASED) {
      console.info('Audio renderer state is released.');
      // ...
      return;
    }

    // ...

    // 释放资源。
    audioRenderer.release((err: BusinessError) => {
      if (err) {
        console.error(`Failed to release audio renderer. Code: ${err.code}, message: ${err.message}`);
        // ...
      } else {
        console.info('Succeeded in releasing audio renderer.');
        // ...
      }
    });
    // 关闭沙箱文件。
    await context.resourceManager.closeRawFd('S16LE_2_48000.pcm');
  }
}
```

ArkTS-Sta示例：

<!-- @[render_process](https://gitcode.com/openharmony/applications_app_samples/blob/OpenHarmony_feature_sta_20260331/code/DocsSample/Media/Audio/AudioRendererAndHapticSampleJS-Sta/entry/src/main/ets/pages/renderer.ets) --> 

``` TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { fileIo as fs } from '@kit.CoreFileKit';
import { common } from '@kit.AbilityKit';
// ...
// ...

let audioRenderer: audio.AudioRenderer | undefined = undefined;
let audioStreamInfo: audio.AudioStreamInfo = {
  samplingRate: audio.AudioSamplingRate.SAMPLE_RATE_48000, // 采样率。
  channels: audio.AudioChannel.CHANNEL_2, // 通道。
  sampleFormat: audio.AudioSampleFormat.SAMPLE_FORMAT_S16LE, // 采样格式。
  encodingType: audio.AudioEncodingType.ENCODING_TYPE_RAW // 编码格式。
};
let audioRendererInfo: audio.AudioRendererInfo = {
  usage: audio.StreamUsage.STREAM_USAGE_MUSIC, // 音频流使用类型：音乐。根据业务场景配置，参考StreamUsage。
  rendererFlags: 0 // 音频渲染器标志。
};
let audioRendererOptions: audio.AudioRendererOptions = {
  streamInfo: audioStreamInfo,
  rendererInfo: audioRendererInfo
};
let writeDataCallback: audio.AudioRendererWriteDataCallback = (buffer: ArrayBuffer) => audio.AudioDataCallbackResult.INVALID;

async function initArguments(context: common.UIAbilityContext) {
  let bufferSize: long = 0;
  let file = await context.resourceManager.getRawFd('S16LE_2_48000.pcm');
  writeDataCallback = (buffer: ArrayBuffer) => {
    let options: ReadOptions = {
      offset: bufferSize + file.offset,
      length: buffer.byteLength
    };
    if (bufferSize > file.length) {
      return audio.AudioDataCallbackResult.INVALID;
    }
    try {
      let bufferLength = fs.readSync(file.fd, buffer, options);
      bufferSize += buffer.byteLength;
      // 系统会判定buffer有效，正常播放。
      if (bufferSize > file.length) {
        let view = new DataView(buffer);
        for (let i: int = (bufferSize - file.length).toInt(); i < buffer.byteLength.toInt(); i++) {
          // 空白区域填充静音数据。当使用音频采样格式为SAMPLE_FORMAT_U8时0x80为静音数据，使用其他采样格式时0为静音数据。本示例采样格式为SAMPLE_FORMAT_S16LE，因此静音数据填充0。
          view.setUint8(i, 0);
        }
      }
      // API version 11不支持返回回调结果，从API version 12开始支持返回回调结果。
      // 如果开发者不希望播放某段buffer，返回audio.AudioDataCallbackResult.INVALID即可。
      return audio.AudioDataCallbackResult.VALID;
    } catch (error) {
      console.error(`Failed to read file. Code: ${error.code}, message: ${error.message}`);
      // ...
      // API version 11不支持返回回调结果，从API version 12开始支持返回回调结果。
      return audio.AudioDataCallbackResult.INVALID;
    }
  };
}

// 初始化，创建实例，设置监听事件。
async function init() {
  try {
    let renderer: audio.AudioRenderer | null = await audio.createAudioRenderer(audioRendererOptions);
    console.info('Succeeded in creating audio renderer.');
    // ...
    if (renderer != null) {
      audioRenderer = renderer;
      audioRenderer!.onWriteData(writeDataCallback);
      // ...
    }
  } catch (err) {
    let e = err as BusinessError;
    console.info(`Failed to create audio renderer. Code: ${e.code}, message: ${e.message}`);
    // ...
  }
}

// 开始一次音频渲染。
async function start() {
  if (audioRenderer !== undefined) {
    let state = audioRenderer!.state;
    if (state !== audio.AudioState.STATE_PREPARED && state !== audio.AudioState.STATE_PAUSED && state !== audio.AudioState.STATE_STOPPED) { // 当且仅当状态为prepared、paused和stopped之一时才能启动渲染。
      console.error('Audio renderer state is invalid.');
      // ...
      return;
    }
    // 启动渲染。
    audioRenderer!.start().then(() => {
      console.info('Succeeded in starting audio renderer.');
      // ...
    }).catch((err: Error) => {
      console.error(`Failed to start audio renderer. Code: ${err.code}, message: ${err.message}`);
      // ...
    });
  }
}

async function pause() {
  // 暂停渲染。
  if (audioRenderer !== undefined) {
    // 只有渲染器状态为running的时候才能暂停。
    if (audioRenderer!.state.valueOf() !== audio.AudioState.STATE_RUNNING) {
      console.info('Audio renderer state is not running.');
      // ...
      return;
    }
    // 暂停渲染。
    audioRenderer!.pause().then(() => {
      console.info('Succeeded in pausing audio renderer.');
      // ...
    }).catch((err: Error) => {
      console.error(`Failed to pause audio renderer. Code: ${err.code}, message: ${err.message}`);
      // ...
    });
  }
}

// 停止渲染。
async function stop() {
  if (audioRenderer !== undefined) {
    // 只有渲染器状态为running或paused的时候才可以停止。
    if (audioRenderer!.state.valueOf() !== audio.AudioState.STATE_RUNNING &&
      audioRenderer!.state.valueOf() !== audio.AudioState.STATE_PAUSED) {
      console.info('Audio renderer state is not running or paused.');
      // ...
      return;
    }
    // 停止渲染。
    audioRenderer!.stop().then(() => {
      console.info('Succeeded in stopping audio renderer.');
      // ...
    }).catch((err: Error) => {
      console.error(`Failed to stop audio renderer. Code: ${err.code}, message: ${err.message}`);
      // ...
    });
  }
}

// 销毁实例，释放资源。
async function release() {
  if (audioRenderer !== undefined) {
    // 渲染器状态不是released状态，才能release。
    if (audioRenderer!.state.valueOf() === audio.AudioState.STATE_RELEASED) {
      console.info('Audio renderer state is released.');
      // ...
      return;
    }

    // ...

    // 释放资源。
    audioRenderer!.release().then(() => {
      // 关闭沙箱文件。
      console.info('Succeeded in releasing audio renderer.');
      // ...
    }).catch((err: Error) => {
      console.error(`Failed to release audio renderer. Code: ${err.code}, message: ${err.message}`);
      // ...
    });
  }
}
```

当同优先级或高优先级音频流要使用输出设备时，当前音频流会被中断，应用可以自行响应中断事件并做出处理。具体的音频并发处理方式可参考[处理音频焦点事件](audio-playback-concurrency.md)。
