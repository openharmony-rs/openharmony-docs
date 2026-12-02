---
kits: ["Audio Kit / 音频服务"]
description: "通过ArkTS配置PCM采集、权限与数据回调，管理录制状态，并处理过载、静音和回声消除。"
keywords: [AudioCapturer, 麦克风权限, readData, 录音状态变化, 录音缓冲区过载, 静音打断模式, 录音流静音提示, 回声消除]
doctype: guide
status: active
---

# 使用AudioCapturer开发音频录制功能(ArkTS)
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @zyy0412-->
<!--Designer: @weixin_41398971-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->

AudioCapturer是音频采集器，用于录制PCM（Pulse Code Modulation）音频数据，适合有音频开发经验的开发者实现更灵活的录制功能。

## 开发指导

使用AudioCapturer录制音频涉及AudioCapturer实例的创建、音频采集参数的配置、采集的开始与停止、资源的释放等。本开发指导将以一次录制音频数据的过程为例，向开发者讲解如何使用AudioCapturer进行音频录制，建议搭配[AudioCapturer](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md)的API说明阅读。

下图展示了AudioCapturer的状态变化，在创建实例后，调用对应的方法可以进入指定的状态实现对应的行为。需要注意的是，在确定的状态执行不合适的方法可能导致AudioCapturer发生错误，建议开发者在调用状态转换的方法前进行状态检查，避免程序运行产生预期以外的结果。

**图1** AudioCapturer状态变化示意图

![AudioCapturer status change](figures/audiocapturer-status-change.png)

使用[on('stateChange')](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md#onstatechange8)方法可以监听AudioCapturer的状态变化，每个状态对应值与说明见[AudioState](../../reference/apis-audio-kit/arkts-apis-audio-e.md#audiostate8)。

当音频流处于工作状态（非released状态）时，需要占用系统的音频流资源。由于系统对音频流数量有限制，所以当客户端暂时不使用音频流时，调用release()回收音频资源，做好资源利用，避免后续创建音频流失败。

### 开发步骤及注意事项

以下各步骤示例为片段代码，可通过示例代码右下方链接获取[完整示例](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioCaptureSampleJS)。

完整示例展示了使用AudioCapturer完成录音，并在录音完成后播放所录制音频的实现。

1. 配置音频采集参数并创建AudioCapturer实例，音频采集参数的详细信息可以查看[AudioCapturerOptions](../../reference/apis-audio-kit/arkts-apis-audio-i.md#audiocaptureroptions8)。

   > **说明：**
   >
   > 当设置Mic音频源（即[SourceType](../../reference/apis-audio-kit/arkts-apis-audio-e.md#sourcetype8)为SOURCE_TYPE_MIC、SOURCE_TYPE_VOICE_RECOGNITION、SOURCE_TYPE_VOICE_COMMUNICATION、SOURCE_TYPE_VOICE_MESSAGE、SOURCE_TYPE_LIVE（从API version 20开始支持））时，需要申请麦克风权限ohos.permission.MICROPHONE，申请方式参考：[向用户申请授权](../../security/AccessToken/request-user-authorization.md)。

   ArkTS-Dyn示例：
   <!-- @[create_AudioCapturer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCaptureSampleJS/entry/src/main/ets/pages/AudioCapture.ets) -->    
   
   ``` TypeScript
   import { audio } from '@kit.AudioKit';
   // ...
   let audioStreamInfo: audio.AudioStreamInfo = {
     samplingRate: audio.AudioSamplingRate.SAMPLE_RATE_48000, // 采样率。
     channels: audio.AudioChannel.CHANNEL_2, // 通道。
     sampleFormat: audio.AudioSampleFormat.SAMPLE_FORMAT_S16LE, // 采样格式。
     encodingType: audio.AudioEncodingType.ENCODING_TYPE_RAW // 编码格式。
   };
   let audioCapturerInfo: audio.AudioCapturerInfo = {
     source: audio.SourceType.SOURCE_TYPE_MIC, // 音源类型:Mic音频源。根据业务场景配置,参考SourceType。
     capturerFlags: 0 // 音频采集器标志。
   };
   let audioCapturerOptions: audio.AudioCapturerOptions = {
     streamInfo: audioStreamInfo,
     capturerInfo: audioCapturerInfo
   };
   // ...
     audio.createAudioCapturer(audioCapturerOptions, (err, capturer) => { // 创建AudioCapturer实例。
       if (err) {
         console.error(`${TAG}: Invoke createAudioCapturer failed, code is ${err.code}, message is ${err.message}`);
         // ...
         return;
       }
       console.info(`${TAG}: create AudioCapturer success`);
       // ...
       audioCapturer = capturer;
       if (audioCapturer !== undefined) {
         audioCapturer.on('readData', onReadData);
         // ...
       }
     });
   ```

   ArkTS-Sta示例：
   <!-- @[create_AudioCapturer](https://gitcode.com/openharmony/applications_app_samples/blob/OpenHarmony_feature_sta_20260331/code/DocsSample/Media/Audio/AudioCaptureSampleJS-Sta/entry/src/main/ets/pages/AudioCapture.ets) -->    
   
   ``` TypeScript
   let audioStreamInfo: audio.AudioStreamInfo = {
     samplingRate: audio.AudioSamplingRate.SAMPLE_RATE_48000,
     channels: audio.AudioChannel.CHANNEL_2,
     sampleFormat: audio.AudioSampleFormat.SAMPLE_FORMAT_S16LE,
     encodingType: audio.AudioEncodingType.ENCODING_TYPE_RAW
   };
   
   let audioCapturerInfo: audio.AudioCapturerInfo = {
     source: audio.SourceType.SOURCE_TYPE_MIC,
     capturerFlags: 0
   };
   
   // 使用显式兼容类承载静态接口参数，避免生成包含可选字段的对象字面量。
   class AudioCapturerOptionsCompat implements audio.AudioCapturerOptions {
     streamInfo: audio.AudioStreamInfo;
     capturerInfo: audio.AudioCapturerInfo;
   
     constructor(streamInfo: audio.AudioStreamInfo, capturerInfo: audio.AudioCapturerInfo) {
       this.streamInfo = streamInfo;
       this.capturerInfo = capturerInfo;
     }
   }
   
   class AudioRendererOptionsCompat implements audio.AudioRendererOptions {
     streamInfo: audio.AudioStreamInfo;
     rendererInfo: audio.AudioRendererInfo;
   
     constructor(streamInfo: audio.AudioStreamInfo, rendererInfo: audio.AudioRendererInfo) {
       this.streamInfo = streamInfo;
       this.rendererInfo = rendererInfo;
     }
   }
   
   let audioCapturerOptions: audio.AudioCapturerOptions = {
     streamInfo: audioStreamInfo,
     capturerInfo: audioCapturerInfo
   };
   
   let audioRendererInfo: audio.AudioRendererInfo = {
     usage: audio.StreamUsage.STREAM_USAGE_MUSIC,
     rendererFlags: 0
   };
   
   let audioRendererOptions: audio.AudioRendererOptions = {
     streamInfo: audioStreamInfo,
     rendererInfo: audioRendererInfo
   };
   
   let file: fs.File | undefined = undefined;
   let readDataCallback: Callback<ArrayBuffer> = (_buffer: ArrayBuffer): void => {};
   let writeDataCallback: audio.AudioRendererWriteDataCallback;
   
   async function requestMicrophonePermission(context: common.UIAbilityContext): Promise<boolean> {
     let atManager = abilityAccessCtrl.createAtManager();
     let result: PermissionRequestResult = await atManager
       .requestPermissionsFromUser(context, ['ohos.permission.MICROPHONE']);
     let firstResult = result.authResults.find((value: int, index: int, array: Array<int>): boolean => {
       return index === 0;
     });
     return firstResult === 0;
   }
   
   // 采集回调将麦克风数据写入缓存 PCM 文件，供渲染侧读取。
   async function initArguments(context: common.UIAbilityContext): Promise<void> {
     let bufferSize: long = 0;
     let path = context.cacheDir;
     let filePath = path + '/S16LE_2_48000.pcm';
     file = fs.openSync(filePath, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE);
     readDataCallback = (buffer: ArrayBuffer) => {
       let options: WriteOptions = {
         offset: bufferSize,
         length: Int.toLong(buffer.byteLength)
       }
       let targetFile = file;
       if (targetFile === undefined) {
         return;
       }
       fs.writeSync(targetFile.fd, buffer, options);
       bufferSize += Int.toLong(buffer.byteLength);
     };
   }
   
   // 渲染回调从缓存 PCM 文件读取数据，末尾不足一帧时填充静音。
   async function initRender(context: common.UIAbilityContext) {
     let bufferSize: long = 0;
     let path = context.cacheDir;
     let filePath = path + '/S16LE_2_48000.pcm';
     file = fs.openSync(filePath, fs.OpenMode.READ_ONLY);
     writeDataCallback = (buffer: ArrayBuffer) => {
       let options: ReadOptions = {
         offset: bufferSize,
         length: Int.toLong(buffer.byteLength)
       };
   
       try {
         let sourceFile = file;
         if (sourceFile === undefined) {
           return audio.AudioDataCallbackResult.INVALID;
         }
         let bufferLength: long = fs.readSync(sourceFile.fd, buffer, options);
         let frameLength: int = buffer.byteLength;
         bufferSize += Int.toLong(frameLength);
         if (bufferLength < Int.toLong(frameLength)) {
           // PCM S16LE 静音值为 0x00，补齐未读取到的尾部数据。
           let view = new DataView(buffer);
           for (let i: int = 0; i < frameLength; i++) {
             if (Int.toLong(i) < bufferLength) {
               continue;
             }
             view.setUint8(i, 0);
           }
         }
         return audio.AudioDataCallbackResult.VALID;
       } catch (error) {
         console.error('Error reading file:', error);
         return audio.AudioDataCallbackResult.INVALID;
       }
     };
     try {
       let renderer = await audio.createAudioRenderer(audioRendererOptions);
       if (renderer === null) {
         console.error(`${TAG}: creating AudioRenderer failed, renderer is null`);
         return;
       }
       console.info(`${TAG}: creating AudioRenderer success`);
       audioRenderer = renderer;
       renderer.onWriteData(writeDataCallback);
     } catch (err) {
       let error = err as BusinessError;
       console.error(`${TAG}: creating AudioRenderer failed, error: ${error.message}`);
     }
   }
   
   // 启动音频渲染前先校验渲染器状态。
   async function startRender(updateCallback?: (msg: string, isError: boolean) => void): Promise<void> {
     let renderer = audioRenderer;
     if (renderer !== undefined) {
       let state = renderer.state;
       if (state !== audio.AudioState.STATE_PREPARED && state !== audio.AudioState.STATE_PAUSED &&
         state !== audio.AudioState.STATE_STOPPED) {
         console.error(TAG + 'start failed');
         return;
       }
       try {
         await renderer.start();
         console.info('Renderer start success.');
       } catch (err) {
         console.error('Renderer start failed.');
       }
     }
   }
   
   // 应用级快照：同时写入缓存文件并输出到 Hilog。
   async function printAppSnapshot(context: common.UIAbilityContext,
     updateCallback?: (msg: string, isError: boolean) => void): Promise<void> {
     try {
       let path = context.cacheDir + '/app_snapshot.txt';
       let snapshotFile = fs.openSync(path, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE | fs.OpenMode.TRUNC);
       audio.getAudioManager().getDebuggingManager().printAppInfo(snapshotFile.fd);
       fs.closeSync(snapshotFile);
       audio.getAudioManager().getDebuggingManager().printAppInfo(-1);
       if (updateCallback) {
         updateCallback(`App snapshot printed to system log and ${path}.`, false);
       }
     } catch (err) {
       let error = err as BusinessError;
       if (updateCallback) {
         updateCallback(`Print app snapshot failed: ${error.message}`, true);
       }
     }
   }
   
   // 录音快照：同时写入缓存文件并输出到 Hilog。
   async function printCapturerSnapshot(context: common.UIAbilityContext,
     updateCallback?: (msg: string, isError: boolean) => void): Promise<void> {
     let capturer = audioCapturer;
     if (capturer === undefined) {
       if (updateCallback) {
         updateCallback('AudioCapturer is not created.', true);
       }
       return;
     }
     try {
       let path = context.cacheDir + '/capturer_snapshot.txt';
       let snapshotFile = fs.openSync(path, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE | fs.OpenMode.TRUNC);
       audio.getAudioManager().getDebuggingManager().printCapturerInfo(capturer, snapshotFile.fd);
       fs.closeSync(snapshotFile);
       audio.getAudioManager().getDebuggingManager().printCapturerInfo(capturer, -1);
       if (updateCallback) {
         updateCallback(`Capturer snapshot printed to system log and ${path}.`, false);
       }
     } catch (err) {
       let error = err as BusinessError;
       if (updateCallback) {
         updateCallback(`Print capturer snapshot failed: ${error.message}`, true);
       }
     }
   }
   
   // 播放快照：同时写入缓存文件并输出到 Hilog。
   async function printRendererSnapshot(context: common.UIAbilityContext,
     updateCallback?: (msg: string, isError: boolean) => void): Promise<void> {
     let renderer = audioRenderer;
     if (renderer === undefined) {
       if (updateCallback) {
         updateCallback('AudioRenderer is not created.', true);
       }
       return;
     }
     try {
       let path = context.cacheDir + '/renderer_snapshot.txt';
       let snapshotFile = fs.openSync(path, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE | fs.OpenMode.TRUNC);
       audio.getAudioManager().getDebuggingManager().printRendererInfo(renderer, snapshotFile.fd);
       fs.closeSync(snapshotFile);
       audio.getAudioManager().getDebuggingManager().printRendererInfo(renderer, -1);
       if (updateCallback) {
         updateCallback(`Renderer snapshot printed to system log and ${path}.`, false);
       }
     } catch (err) {
       let error = err as BusinessError;
       if (updateCallback) {
         updateCallback(`Print renderer snapshot failed: ${error.message}`, true);
       }
     }
   }
   
   // 停止音频渲染，文件句柄在 release 阶段统一关闭。
   async function stopRender(updateCallback?: (msg: string, isError: boolean) => void): Promise<void> {
     let renderer = audioRenderer;
     if (renderer !== undefined) {
       let state = renderer.state;
       if (state !== audio.AudioState.STATE_RUNNING && state !== audio.AudioState.STATE_PAUSED) {
         console.error('Renderer is not running or paused.');
         return;
       }
       try {
         await renderer.stop();
         console.info('Renderer stop success.');
       } catch (err) {
         console.error('Renderer stop failed.');
       }
     }
   }
   
   // 释放渲染器和缓存文件句柄。
   async function releaseRender(updateCallback?: (msg: string, isError: boolean) => void): Promise<void> {
     let renderer = audioRenderer;
     if (renderer !== undefined) {
       if (renderer.state === audio.AudioState.STATE_RELEASED) {
         console.error('Renderer already released');
         return;
       }
       try {
         await renderer.release();
         let currentFile = file;
         if (currentFile !== undefined) {
           fs.closeSync(currentFile);
           file = undefined;
         }
         console.info('Renderer release success.');
       } catch (err) {
         console.error('Renderer release failed.');
       }
     }
   }
   
   // 创建采集器并注册读数据、状态变化回调。
   async function init(updateCallback?: (msg: string, isError: boolean) => void, stateCallback?:
     (msg: string) => void): Promise<void> {
     try {
       let capturer = await audio.createAudioCapturer(audioCapturerOptions);
       if (capturer === null) {
         const errorMsg = `Invoke createAudioCapturer failed, capturer is null`;
         console.error(errorMsg);
         if (updateCallback) {
           updateCallback(errorMsg, true);
         }
         return;
       }
       console.info(`${TAG}: create AudioCapturer success`);
       const successMsg = `${TAG}: create AudioCapturer success`;
       if (updateCallback) {
         updateCallback(successMsg, false);
       }
       audioCapturer = capturer;
       capturer.onReadData(readDataCallback);
       // ...
     } catch (err) {
       let error = err as BusinessError;
       console.error(`Invoke createAudioCapturer failed, message is ${error.message}`);
       const errorMsg = `Invoke createAudioCapturer failed, message is ${error.message}`;
       if (updateCallback) {
         updateCallback(errorMsg, true);
       }
     }
   }
   ```

2. 调用[on('readData')](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md#onreaddata11)方法，订阅监听音频数据读入回调。
   > **注意：**
   > 
   > - **主线程阻塞风险**：录音流会持续产生音频数据，对回调响应的及时性要求较高。ArkTS应用的主线程通常负责UI刷新、用户交互和部分业务回调，如果在主线程中执行同步文件读写、复杂计算、频繁日志打印等耗时任务，会导致主线程无法及时处理录音数据回调。对于AudioCapturer，`readData`回调执行不及时会影响音频缓冲区流转，可能造成录音数据缺失、卡顿或杂音。因此，应该避免在主线程中注册回调，以免被其他业务阻塞导致响应回调不及时造成卡顿。录音数据回调中只做必要的轻量处理，例如复制数据、更新少量状态，然后尽快返回。文件保存、编码、网络传输等耗时处理应按业务需要投递到异步任务或Worker中执行。
   > - **高负载阻塞风险**：在高负载场景下，承载回调的ArkTS执行上下文可能被其他业务的任务持续占用，导致回调调度延迟。此类场景会产生和主线程阻塞类似的录音数据缺失、卡顿或杂音问题。处理高负载时，应降低同一执行上下文中非必要任务的执行频率，避免多个定时任务同时运行，必要时暂停其他非关键业务。
   > - **录音过载确认**：录音过程中，系统音频模块将音频输入数据写入与应用侧音频客户端共享的录音缓冲区，应用侧音频客户端从该缓冲区读取数据。应用侧读取数据的速率低于系统音频模块写入速率时，未处理的数据会持续积压。当共享缓冲区剩余可写空间不足以容纳一个完整音频帧时，系统音频模块判定发生过载。此时输入数据不会写入共享缓冲区，应用侧无法读取数据。过载计数用于记录检测到的过载情况，ArkTS应用可调用[getOverflowCount()](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md#getoverflowcount12)或[getOverflowCountSync()](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md#getoverflowcountsync12)查询过载音频帧数量。从API版本26.0.0及以上，使用[printCapturerInfo](../../reference/apis-audio-kit/arkts-apis-audio-AudioDebuggingManager.md#printcapturerinfo)输出录音快照时，也可查看其中的`overflowCount`，用于录音结束后的问题定位。高负载或任务队列积压期间，如果过载计数持续增加，应优先降低任务竞争、限制队列长度或主动停止录音流。
   > - **线程管理**：不建议直接使用多线程处理数据读取。如果需要将数据保存、编码、网络传输等耗时任务投递到异步任务或Worker中处理，要求做好线程管理。
   > - **数据缓存**：`readData`回调返回的ArrayBuffer对应底层音频缓冲区，回调返回后该缓冲区可能被系统复用。如果需要在回调结束后继续处理数据，应先复制ArrayBuffer，再投递到异步任务中处理。
   > - **接口调用**：`readData`回调仅用于获取音频数据，不建议在回调中调用AudioCapturer的start、stop、release、off等接口。注册`readData`回调后，同一个AudioCapturer实例不建议再调用已废弃的read接口读取数据。
   > - **业务静音处理**：当前可通过以下方式实现录音静音。
   >   1. 静音期间仍需保持录音流运行：应用在`readData`回调中复制采集数据，并将副本中的全部采样数据设置为静音值后保存或发送。有符号PCM格式的静音值为`0`；`SAMPLE_FORMAT_U8`格式的静音值为`0x80`。
   >   2. 业务允许静音期间不再采集数据：由应用主动停止录音流，后续需要录音时再重新启动，以停止采集替代静音处理。

   ArkTS-Dyn示例：
   <!-- @[listen_AudioCapturer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCaptureSampleJS/entry/src/main/ets/pages/AudioCapture.ets) -->      
   
   ``` TypeScript
   import { BusinessError } from '@kit.BasicServicesKit';
   import { fileIo } from '@kit.CoreFileKit';
   import { common, abilityAccessCtrl, PermissionRequestResult } from '@kit.AbilityKit';
   
   // ...
   class Options {
     public offset?: number;
     public length?: number;
   }
   
   // ...
     let writtenBytes: number = 0;
     pendingRecordingWrite = Promise.resolve();
     let path = context.cacheDir;
     let filePath = path + '/S16LE_2_48000.pcm';
     recordingFile = fileIo.openSync(filePath, fileIo.OpenMode.READ_WRITE | fileIo.OpenMode.CREATE);
     onReadData = (buffer: ArrayBuffer) => {
       let recordingBuffer = buffer.slice(0);
       let writeOffset = writtenBytes;
       writtenBytes += recordingBuffer.byteLength;
       let options: Options = {
         offset: writeOffset,
         length: recordingBuffer.byteLength
       }
       pendingRecordingWrite = pendingRecordingWrite.then(async () => {
         await fileIo.write(recordingFile.fd, recordingBuffer, options);
       }).catch((error: BusinessError) => {
         console.error(`${TAG}: Write recording data failed, code: ${error.code}, message: ${error.message}`);
       });
     };
     // ...
         audioCapturer.on('readData', onReadData);
   ```

   ArkTS-Sta示例：
   <!-- @[listen_AudioCapturer](https://gitcode.com/openharmony/applications_app_samples/blob/OpenHarmony_feature_sta_20260331/code/DocsSample/Media/Audio/AudioCaptureSampleJS-Sta/entry/src/main/ets/pages/AudioCapture.ets) -->    
   
   ``` TypeScript
   capturer.onReadData(readDataCallback);
   ```


3. 调用[start](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md#start8)方法进入running状态，开始录制音频。

   ArkTS-Dyn示例：
   <!-- @[start_AudioCapturer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCaptureSampleJS/entry/src/main/ets/pages/AudioCapture.ets) -->    
   
   ``` TypeScript
   import { BusinessError } from '@kit.BasicServicesKit';
   // ...
       try {
         await audioCapturer.start();
         // ...
         console.info(`${TAG}: Capturer start success.`);
       } catch (err) {
         let error = err as BusinessError;
         // ...
         console.error(`${TAG}: Capturer start failed, code: ${error.code}, message: ${error.message}`);
       }
   ```

   ArkTS-Sta示例：
   <!-- @[start_AudioCapturer](https://gitcode.com/openharmony/applications_app_samples/blob/OpenHarmony_feature_sta_20260331/code/DocsSample/Media/Audio/AudioCaptureSampleJS-Sta/entry/src/main/ets/pages/AudioCapture.ets) -->    
   
   ``` TypeScript
   async function start(updateCallback?: (msg: string, isError: boolean) => void): Promise<void> {
     let capturer = audioCapturer;
     if (capturer !== undefined) {
       let state = capturer.state;
       if (state !== audio.AudioState.STATE_PREPARED && state !== audio.AudioState.STATE_PAUSED &&
         state !== audio.AudioState.STATE_STOPPED) {
         console.error(`${TAG}: start failed`);
         const errorMsg = `${TAG}: start failed`;
         if (updateCallback) {
           updateCallback(errorMsg, true);
         }
         return;
       }
       try {
         await capturer.start();
         const successMsg = 'Capturer start success.';
         if (updateCallback) {
           updateCallback(successMsg, false);
         }
         console.info('Capturer start success.');
       } catch (err) {
         const errorMsg = 'Capturer start failed.';
         if (updateCallback) {
           updateCallback(errorMsg, true);
         }
         console.error('Capturer start failed.');
       }
   
     }
   }
   ```


4. 调用[stop](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md#stop8)方法停止录制。

   ArkTS-Dyn示例：
   <!-- @[stop_AudioCapturer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCaptureSampleJS/entry/src/main/ets/pages/AudioCapture.ets) -->    
   
   ``` TypeScript
   import { BusinessError } from '@kit.BasicServicesKit';
   // ...
       try {
         await audioCapturer.stop();
         // ...
         console.info(`${TAG}: Capturer stop success.`);
       } catch (err) {
         let error = err as BusinessError;
         // ...
         console.error(`${TAG}: Capturer stop failed, code: ${error.code}, message: ${error.message}`);
       }
   ```

   ArkTS-Sta示例：
   <!-- @[stop_AudioCapturer](https://gitcode.com/openharmony/applications_app_samples/blob/OpenHarmony_feature_sta_20260331/code/DocsSample/Media/Audio/AudioCaptureSampleJS-Sta/entry/src/main/ets/pages/AudioCapture.ets) -->    
   
   ``` TypeScript
   async function stop(updateCallback?: (msg: string, isError: boolean) => void): Promise<void> {
     let capturer = audioCapturer;
     if (capturer !== undefined) {
       let state = capturer.state;
       if (state !== audio.AudioState.STATE_RUNNING && state !== audio.AudioState.STATE_PAUSED) {
         console.error('Capturer is not running or paused');
         const infoMsg = 'Capturer is not running or paused';
         if (updateCallback) {
           updateCallback(infoMsg, false);
         }
         return;
       }
       try {
         await capturer.stop();
         const successMsg = 'Capturer stop success.';
         if (updateCallback) {
           updateCallback(successMsg, false);
         }
         console.info('Capturer stop success.');
       } catch (err) {
         const errorMsg = 'Capturer stop failed.';
         if (updateCallback) {
           updateCallback(errorMsg, true);
         }
         console.error('Capturer stop failed.');
       }
   
     }
   }
   ```

5. 调用[release](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md#release8)方法销毁实例，释放资源。

   ArkTS-Dyn示例：
   <!-- @[release_AudioCapturer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCaptureSampleJS/entry/src/main/ets/pages/AudioCapture.ets) -->     
   
   ``` TypeScript
   import { BusinessError } from '@kit.BasicServicesKit';
   // ...
       try {
         await audioCapturer.release();
         capturerMuteHintEnabledByApp = false;
         console.info(`${TAG}: Capturer release success.`);
         // ...
       } catch (err) {
         let error = err as BusinessError;
         // ...
         console.error(`${TAG}: Capturer release failed, code: ${error.code}, message: ${error.message}`);
       } finally {
         await pendingRecordingWrite;
         fileIo.closeSync(recordingFile.fd);
       }
   ```

   ArkTS-Sta示例：
   <!-- @[release_AudioCapturer](https://gitcode.com/openharmony/applications_app_samples/blob/OpenHarmony_feature_sta_20260331/code/DocsSample/Media/Audio/AudioCaptureSampleJS-Sta/entry/src/main/ets/pages/AudioCapture.ets) -->    
   
   ``` TypeScript
   async function release(updateCallback?: (msg: string, isError: boolean) => void): Promise<void> {
     let capturer = audioCapturer;
     if (capturer !== undefined) {
       let state = capturer.state;
       if (state === audio.AudioState.STATE_RELEASED || state === audio.AudioState.STATE_NEW) {
         console.error('Capturer already released');
         const infoMsg = 'Capturer already released';
         if (updateCallback) {
           updateCallback(infoMsg, false);
         }
         return;
       }
       try {
         await capturer.release();
         let currentFile = file;
         if (currentFile !== undefined) {
           fs.closeSync(currentFile);
           file = undefined;
         }
         console.info('Capturer release success.');
         const successMsg = 'Capturer release success.';
         if (updateCallback) {
           updateCallback(successMsg, false);
         }
       } catch (err) {
         const errorMsg = 'Capturer release failed.';
         if (updateCallback) {
           updateCallback(errorMsg, true);
         }
         console.error('Capturer release failed.');
       }
   
     }
   }
   ```

### 完整示例

下面展示了使用AudioCapturer录制音频的完整示例代码。

ArkTS-Dyn示例：
<!-- @[all_audioCapturer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCaptureSampleJS/entry/src/main/ets/pages/AudioCapture.ets) -->        

``` TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { fileIo } from '@kit.CoreFileKit';
import { common, abilityAccessCtrl, PermissionRequestResult } from '@kit.AbilityKit';

const TAG = 'AudioCapturerDemo';

class Options {
  public offset?: number;
  public length?: number;
}

let audioRenderer: audio.AudioRenderer | undefined = undefined;
let audioCapturer: audio.AudioCapturer | undefined = undefined;
let capturerMuteHintEnabledByApp: boolean = false;
let audioStreamInfo: audio.AudioStreamInfo = {
  samplingRate: audio.AudioSamplingRate.SAMPLE_RATE_48000, // 采样率。
  channels: audio.AudioChannel.CHANNEL_2, // 通道。
  sampleFormat: audio.AudioSampleFormat.SAMPLE_FORMAT_S16LE, // 采样格式。
  encodingType: audio.AudioEncodingType.ENCODING_TYPE_RAW // 编码格式。
};
let audioCapturerInfo: audio.AudioCapturerInfo = {
  source: audio.SourceType.SOURCE_TYPE_MIC, // 音源类型:Mic音频源。根据业务场景配置,参考SourceType。
  capturerFlags: 0 // 音频采集器标志。
};
let audioCapturerOptions: audio.AudioCapturerOptions = {
  streamInfo: audioStreamInfo,
  capturerInfo: audioCapturerInfo
};
let audioRendererInfo: audio.AudioRendererInfo = {
  usage: audio.StreamUsage.STREAM_USAGE_MUSIC, // 音频流使用类型：音乐。根据业务场景配置，参考StreamUsage。
  rendererFlags: 0 // 音频渲染器标志。
};
let audioRendererOptions: audio.AudioRendererOptions = {
  streamInfo: audioStreamInfo,
  rendererInfo: audioRendererInfo
};

let file: fileIo.File;
let recordingFile: fileIo.File;
let onReadData: Callback<ArrayBuffer>;
let writeDataCallback: audio.AudioRendererWriteDataCallback;
let pendingRecordingWrite: Promise<void> = Promise.resolve();

// ...

async function initRecordingResources(context: common.UIAbilityContext): Promise<void> {
  let writtenBytes: number = 0;
  pendingRecordingWrite = Promise.resolve();
  let path = context.cacheDir;
  let filePath = path + '/S16LE_2_48000.pcm';
  recordingFile = fileIo.openSync(filePath, fileIo.OpenMode.READ_WRITE | fileIo.OpenMode.CREATE);
  onReadData = (buffer: ArrayBuffer) => {
    let recordingBuffer = buffer.slice(0);
    let writeOffset = writtenBytes;
    writtenBytes += recordingBuffer.byteLength;
    let options: Options = {
      offset: writeOffset,
      length: recordingBuffer.byteLength
    }
    pendingRecordingWrite = pendingRecordingWrite.then(async () => {
      await fileIo.write(recordingFile.fd, recordingBuffer, options);
    }).catch((error: BusinessError) => {
      console.error(`${TAG}: Write recording data failed, code: ${error.code}, message: ${error.message}`);
    });
  };
}

async function initRender(context: common.UIAbilityContext) {
  let bufferSize: number = 0;
  let path = context.cacheDir;
  // 此处仅作示例，实际使用时需要将文件替换为应用要播放的PCM文件。
  let filePath = path + '/S16LE_2_48000.pcm';
  file = fileIo.openSync(filePath, fileIo.OpenMode.READ_ONLY);
  writeDataCallback = (buffer: ArrayBuffer) => {
    let options: Options = {
      offset: bufferSize,
      length: buffer.byteLength
    };

    try {
      let bufferLength = fileIo.readSync(file.fd, buffer, options);
      bufferSize += buffer.byteLength;
      // 如果当前回调传入的数据不足一帧，空白区域需要使用静音数据填充，否则会导致播放出现杂音。
      if (bufferLength < buffer.byteLength) {
        let view = new DataView(buffer);
        for (let i = bufferLength; i < buffer.byteLength; i++) {
          // 空白区域填充静音数据。当使用音频采样格式为SAMPLE_FORMAT_U8时0x80为静音数据，使用其他采样格式时0为静音数据。本示例采样格式为SAMPLE_FORMAT_S16LE，因此静音数据填充0。
          view.setUint8(i, 0);
        }
      }
      // API version 11不支持返回回调结果，从API version 12开始支持返回回调结果。
      // 如果开发者不希望播放某段buffer，返回audio.AudioDataCallbackResult.INVALID即可。
      return audio.AudioDataCallbackResult.VALID;
    } catch (error) {
      console.error('Error reading file:', error);
      // API version 11不支持返回回调结果，从API version 12开始支持返回回调结果。
      return audio.AudioDataCallbackResult.INVALID;
    }
  };
  audio.createAudioRenderer(audioRendererOptions, (err, renderer) => { // 创建AudioRenderer实例。
    if (!err) {
      console.info(`${TAG}: creating AudioRenderer success`);
      audioRenderer = renderer;
      if (audioRenderer !== undefined) {
        audioRenderer.on('writeData', writeDataCallback);
      }
    } else {
      console.error(`${TAG}: creating AudioRenderer failed, error: ${err.message}`);
    }
  });
}

// 开始一次音频渲染。
async function startRender(updateCallback?: (msg: string, isError: boolean) => void): Promise<void> {
  if (audioRenderer !== undefined) {
    let stateGroup = [audio.AudioState.STATE_PREPARED, audio.AudioState.STATE_PAUSED, audio.AudioState.STATE_STOPPED];
    if (stateGroup.indexOf(audioRenderer.state.valueOf()) === -1) { // 当且仅当状态为prepared、paused和stopped之一时才能启动渲染。
      console.error(TAG + 'start failed');
      return;
    }
    // 启动渲染。
    audioRenderer.start((err: BusinessError) => {
      if (err) {
        console.error('Renderer start failed.');
      } else {
        console.info('Renderer start success.');
      }
    });
  }
}

// 停止渲染。
async function stopRender(updateCallback?: (msg: string, isError: boolean) => void): Promise<void> {
  if (audioRenderer !== undefined) {
    // 只有渲染器状态为running或paused的时候才可以停止。
    if (audioRenderer.state.valueOf() !== audio.AudioState.STATE_RUNNING &&
      audioRenderer.state.valueOf() !== audio.AudioState.STATE_PAUSED) {
      console.error('Renderer is not running or paused.');
      return;
    }
    // 停止渲染。
    audioRenderer.stop((err: BusinessError) => {
      if (err) {
        console.error('Renderer stop failed.');
      } else {
        console.info('Renderer stop success.');
      }
    });
  }
}

// 销毁实例，释放资源。
async function releaseRender(updateCallback?: (msg: string, isError: boolean) => void): Promise<void> {
  if (audioRenderer !== undefined) {
    // 渲染器状态不是released状态，才能release。
    if (audioRenderer.state.valueOf() === audio.AudioState.STATE_RELEASED) {
      console.error('Renderer already released');
      return;
    }
    // 释放资源。
    audioRenderer.release((err: BusinessError) => {
      if (err) {
        console.error('Renderer release failed.');
      } else {
        fileIo.closeSync(file.fd);
        console.info('Renderer release success.');
      }
    });
  }
}

// 初始化,创建实例,设置监听事件。
async function init(updateCallback?: (msg: string, isError: boolean) => void, stateCallback?:
  (msg: string) => void): Promise<void> {
  audio.createAudioCapturer(audioCapturerOptions, (err, capturer) => { // 创建AudioCapturer实例。
    if (err) {
      console.error(`${TAG}: Invoke createAudioCapturer failed, code is ${err.code}, message is ${err.message}`);
      // ...
      return;
    }
    console.info(`${TAG}: create AudioCapturer success`);
    // ...
    audioCapturer = capturer;
    if (audioCapturer !== undefined) {
      audioCapturer.on('readData', onReadData);
      // ...
    }
  });
}

// 开始一次音频采集。
async function start(updateCallback?: (msg: string, isError: boolean) => void): Promise<void> {
  if (audioCapturer !== undefined) {
    let stateGroup = [audio.AudioState.STATE_PREPARED
      , audio.AudioState.STATE_PAUSED, audio.AudioState.STATE_STOPPED];
    // 当且仅当状态为STATE_PREPARED、STATE_PAUSED和STATE_STOPPED之一时才能启动采集。
    if (stateGroup.indexOf(audioCapturer.state.valueOf()) === -1) {
      console.error(`${TAG}: start failed`);
      // ...
      return;
    }

    // 启动采集。
    try {
      await audioCapturer.start();
      // ...
      console.info(`${TAG}: Capturer start success.`);
    } catch (err) {
      let error = err as BusinessError;
      // ...
      console.error(`${TAG}: Capturer start failed, code: ${error.code}, message: ${error.message}`);
    }
  }
}

// 设置或解除录音流静音提示。
async function setAudioCapturerMuteHint(muteHint: boolean, updateCallback?: (msg: string, isError: boolean) => void):
  Promise<boolean> {
  if (audioCapturer === undefined) {
    const errorMsg = 'AudioCapturer has not been created.';
    console.error(errorMsg);
    if (updateCallback) {
      updateCallback(errorMsg, true);
    }
    return false;
  }

  if (audioCapturer.state.valueOf() !== audio.AudioState.STATE_RUNNING) {
    const errorMsg = 'AudioCapturer is not running.';
    console.error(errorMsg);
    if (updateCallback) {
      updateCallback(errorMsg, true);
    }
    return false;
  }

  try {
    await audioCapturer.setMuteHint(muteHint);
    capturerMuteHintEnabledByApp = muteHint;
    console.info(`setMuteHint ${muteHint} success.`);
    if (updateCallback) {
      updateCallback(`setMuteHint ${muteHint} success.`, false);
    }
    return true;
  } catch (err) {
    let error = err as BusinessError;
    console.error(`setMuteHint ${muteHint} failed. Code: ${error.code}, message: ${error.message}`);
    if (updateCallback) {
      updateCallback(`setMuteHint ${muteHint} failed. Code: ${error.code}, message: ${error.message}`, true);
    }
    return false;
  }
}

// 停止采集。
async function stop(updateCallback?: (msg: string, isError: boolean) => void): Promise<void> {
  if (audioCapturer !== undefined) {
    // 只有采集器状态为STATE_RUNNING或STATE_PAUSED的时候才可以停止。
    if (audioCapturer.state.valueOf() !== audio.AudioState.STATE_RUNNING &&
      audioCapturer.state.valueOf() !== audio.AudioState.STATE_PAUSED) {
      console.error(`${TAG}: Capturer is not running or paused`);
      // ...
      return;
    }

    // 停止采集。
    try {
      await audioCapturer.stop();
      // ...
      console.info(`${TAG}: Capturer stop success.`);
    } catch (err) {
      let error = err as BusinessError;
      // ...
      console.error(`${TAG}: Capturer stop failed, code: ${error.code}, message: ${error.message}`);
    }
  }
}

// 销毁实例,释放资源。
async function release(updateCallback?: (msg: string, isError: boolean) => void): Promise<void> {
  if (audioCapturer !== undefined) {
    // 采集器状态不是STATE_RELEASED或STATE_NEW状态,才能release。
    if (audioCapturer.state.valueOf() === audio.AudioState.STATE_RELEASED ||
      audioCapturer.state.valueOf() === audio.AudioState.STATE_NEW) {
      console.error(`${TAG}: Capturer already released`);
      // ...
      return;
    }

    // 释放资源。
    try {
      await audioCapturer.release();
      capturerMuteHintEnabledByApp = false;
      console.info(`${TAG}: Capturer release success.`);
      // ...
    } catch (err) {
      let error = err as BusinessError;
      // ...
      console.error(`${TAG}: Capturer release failed, code: ${error.code}, message: ${error.message}`);
    } finally {
      await pendingRecordingWrite;
      fileIo.closeSync(recordingFile.fd);
    }
  }
}

// ...
```

ArkTS-Sta示例：
<!-- @[all_audioCapturer](https://gitcode.com/openharmony/applications_app_samples/blob/OpenHarmony_feature_sta_20260331/code/DocsSample/Media/Audio/AudioCaptureSampleJS-Sta/entry/src/main/ets/pages/AudioCapture.ets) -->    

``` TypeScript
import audio from '@ohos.multimedia.audio';
import fs from '@ohos.file.fs';
import { ReadOptions, WriteOptions } from '@ohos.file.fs';
import common from '@ohos.app.ability.common';
import abilityAccessCtrl from '@ohos.abilityAccessCtrl';
import { PermissionRequestResult } from '@ohos.abilityAccessCtrl';
import { BusinessError, Callback } from '@ohos.base';
import {
  Entry, Component, State, Scroll, Column, Row, Text, Color, FlexAlign, HorizontalAlign, TextOverflow, ClickEvent
} from '@kit.ArkUI';
const TAG = 'AudioCapturerDemo';
let audioRenderer: audio.AudioRenderer | undefined = undefined;
let audioCapturer: audio.AudioCapturer | undefined = undefined;

let audioStreamInfo: audio.AudioStreamInfo = {
  samplingRate: audio.AudioSamplingRate.SAMPLE_RATE_48000,
  channels: audio.AudioChannel.CHANNEL_2,
  sampleFormat: audio.AudioSampleFormat.SAMPLE_FORMAT_S16LE,
  encodingType: audio.AudioEncodingType.ENCODING_TYPE_RAW
};

let audioCapturerInfo: audio.AudioCapturerInfo = {
  source: audio.SourceType.SOURCE_TYPE_MIC,
  capturerFlags: 0
};

// 使用显式兼容类承载静态接口参数，避免生成包含可选字段的对象字面量。
class AudioCapturerOptionsCompat implements audio.AudioCapturerOptions {
  streamInfo: audio.AudioStreamInfo;
  capturerInfo: audio.AudioCapturerInfo;

  constructor(streamInfo: audio.AudioStreamInfo, capturerInfo: audio.AudioCapturerInfo) {
    this.streamInfo = streamInfo;
    this.capturerInfo = capturerInfo;
  }
}

class AudioRendererOptionsCompat implements audio.AudioRendererOptions {
  streamInfo: audio.AudioStreamInfo;
  rendererInfo: audio.AudioRendererInfo;

  constructor(streamInfo: audio.AudioStreamInfo, rendererInfo: audio.AudioRendererInfo) {
    this.streamInfo = streamInfo;
    this.rendererInfo = rendererInfo;
  }
}

let audioCapturerOptions: audio.AudioCapturerOptions = {
  streamInfo: audioStreamInfo,
  capturerInfo: audioCapturerInfo
};

let audioRendererInfo: audio.AudioRendererInfo = {
  usage: audio.StreamUsage.STREAM_USAGE_MUSIC,
  rendererFlags: 0
};

let audioRendererOptions: audio.AudioRendererOptions = {
  streamInfo: audioStreamInfo,
  rendererInfo: audioRendererInfo
};

let file: fs.File | undefined = undefined;
let readDataCallback: Callback<ArrayBuffer> = (_buffer: ArrayBuffer): void => {};
let writeDataCallback: audio.AudioRendererWriteDataCallback;

// ...

// 采集回调将麦克风数据写入缓存 PCM 文件，供渲染侧读取。
async function initArguments(context: common.UIAbilityContext): Promise<void> {
  let bufferSize: long = 0;
  let path = context.cacheDir;
  let filePath = path + '/S16LE_2_48000.pcm';
  file = fs.openSync(filePath, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE);
  readDataCallback = (buffer: ArrayBuffer) => {
    let options: WriteOptions = {
      offset: bufferSize,
      length: Int.toLong(buffer.byteLength)
    }
    let targetFile = file;
    if (targetFile === undefined) {
      return;
    }
    fs.writeSync(targetFile.fd, buffer, options);
    bufferSize += Int.toLong(buffer.byteLength);
  };
}

// 渲染回调从缓存 PCM 文件读取数据，末尾不足一帧时填充静音。
async function initRender(context: common.UIAbilityContext) {
  let bufferSize: long = 0;
  let path = context.cacheDir;
  let filePath = path + '/S16LE_2_48000.pcm';
  file = fs.openSync(filePath, fs.OpenMode.READ_ONLY);
  writeDataCallback = (buffer: ArrayBuffer) => {
    let options: ReadOptions = {
      offset: bufferSize,
      length: Int.toLong(buffer.byteLength)
    };

    try {
      let sourceFile = file;
      if (sourceFile === undefined) {
        return audio.AudioDataCallbackResult.INVALID;
      }
      let bufferLength: long = fs.readSync(sourceFile.fd, buffer, options);
      let frameLength: int = buffer.byteLength;
      bufferSize += Int.toLong(frameLength);
      if (bufferLength < Int.toLong(frameLength)) {
        // PCM S16LE 静音值为 0x00，补齐未读取到的尾部数据。
        let view = new DataView(buffer);
        for (let i: int = 0; i < frameLength; i++) {
          if (Int.toLong(i) < bufferLength) {
            continue;
          }
          view.setUint8(i, 0);
        }
      }
      return audio.AudioDataCallbackResult.VALID;
    } catch (error) {
      console.error('Error reading file:', error);
      return audio.AudioDataCallbackResult.INVALID;
    }
  };
  try {
    let renderer = await audio.createAudioRenderer(audioRendererOptions);
    if (renderer === null) {
      console.error(`${TAG}: creating AudioRenderer failed, renderer is null`);
      return;
    }
    console.info(`${TAG}: creating AudioRenderer success`);
    audioRenderer = renderer;
    renderer.onWriteData(writeDataCallback);
  } catch (err) {
    let error = err as BusinessError;
    console.error(`${TAG}: creating AudioRenderer failed, error: ${error.message}`);
  }
}

// ...

// 应用级快照：同时写入缓存文件并输出到 Hilog。
async function printAppSnapshot(context: common.UIAbilityContext,
  updateCallback?: (msg: string, isError: boolean) => void): Promise<void> {
  try {
    let path = context.cacheDir + '/app_snapshot.txt';
    let snapshotFile = fs.openSync(path, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE | fs.OpenMode.TRUNC);
    audio.getAudioManager().getDebuggingManager().printAppInfo(snapshotFile.fd);
    fs.closeSync(snapshotFile);
    audio.getAudioManager().getDebuggingManager().printAppInfo(-1);
    if (updateCallback) {
      updateCallback(`App snapshot printed to system log and ${path}.`, false);
    }
  } catch (err) {
    let error = err as BusinessError;
    if (updateCallback) {
      updateCallback(`Print app snapshot failed: ${error.message}`, true);
    }
  }
}

// 录音快照：同时写入缓存文件并输出到 Hilog。
async function printCapturerSnapshot(context: common.UIAbilityContext,
  updateCallback?: (msg: string, isError: boolean) => void): Promise<void> {
  let capturer = audioCapturer;
  if (capturer === undefined) {
    if (updateCallback) {
      updateCallback('AudioCapturer is not created.', true);
    }
    return;
  }
  try {
    let path = context.cacheDir + '/capturer_snapshot.txt';
    let snapshotFile = fs.openSync(path, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE | fs.OpenMode.TRUNC);
    audio.getAudioManager().getDebuggingManager().printCapturerInfo(capturer, snapshotFile.fd);
    fs.closeSync(snapshotFile);
    audio.getAudioManager().getDebuggingManager().printCapturerInfo(capturer, -1);
    if (updateCallback) {
      updateCallback(`Capturer snapshot printed to system log and ${path}.`, false);
    }
  } catch (err) {
    let error = err as BusinessError;
    if (updateCallback) {
      updateCallback(`Print capturer snapshot failed: ${error.message}`, true);
    }
  }
}

// 播放快照：同时写入缓存文件并输出到 Hilog。
async function printRendererSnapshot(context: common.UIAbilityContext,
  updateCallback?: (msg: string, isError: boolean) => void): Promise<void> {
  let renderer = audioRenderer;
  if (renderer === undefined) {
    if (updateCallback) {
      updateCallback('AudioRenderer is not created.', true);
    }
    return;
  }
  try {
    let path = context.cacheDir + '/renderer_snapshot.txt';
    let snapshotFile = fs.openSync(path, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE | fs.OpenMode.TRUNC);
    audio.getAudioManager().getDebuggingManager().printRendererInfo(renderer, snapshotFile.fd);
    fs.closeSync(snapshotFile);
    audio.getAudioManager().getDebuggingManager().printRendererInfo(renderer, -1);
    if (updateCallback) {
      updateCallback(`Renderer snapshot printed to system log and ${path}.`, false);
    }
  } catch (err) {
    let error = err as BusinessError;
    if (updateCallback) {
      updateCallback(`Print renderer snapshot failed: ${error.message}`, true);
    }
  }
}

// ...

// ...

// 创建采集器并注册读数据、状态变化回调。
async function init(updateCallback?: (msg: string, isError: boolean) => void, stateCallback?:
  (msg: string) => void): Promise<void> {
  try {
    let capturer = await audio.createAudioCapturer(audioCapturerOptions);
    if (capturer === null) {
      const errorMsg = `Invoke createAudioCapturer failed, capturer is null`;
      console.error(errorMsg);
      if (updateCallback) {
        updateCallback(errorMsg, true);
      }
      return;
    }
    console.info(`${TAG}: create AudioCapturer success`);
    const successMsg = `${TAG}: create AudioCapturer success`;
    if (updateCallback) {
      updateCallback(successMsg, false);
    }
    audioCapturer = capturer;
    capturer.onReadData(readDataCallback);
    await listenAudioCapturerState(stateCallback);
  } catch (err) {
    let error = err as BusinessError;
    console.error(`Invoke createAudioCapturer failed, message is ${error.message}`);
    const errorMsg = `Invoke createAudioCapturer failed, message is ${error.message}`;
    if (updateCallback) {
      updateCallback(errorMsg, true);
    }
  }
}

// 启动音频采集前先校验采集器状态。
async function start(updateCallback?: (msg: string, isError: boolean) => void): Promise<void> {
  let capturer = audioCapturer;
  if (capturer !== undefined) {
    let state = capturer.state;
    if (state !== audio.AudioState.STATE_PREPARED && state !== audio.AudioState.STATE_PAUSED &&
      state !== audio.AudioState.STATE_STOPPED) {
      console.error(`${TAG}: start failed`);
      const errorMsg = `${TAG}: start failed`;
      if (updateCallback) {
        updateCallback(errorMsg, true);
      }
      return;
    }
    try {
      await capturer.start();
      const successMsg = 'Capturer start success.';
      if (updateCallback) {
        updateCallback(successMsg, false);
      }
      console.info('Capturer start success.');
    } catch (err) {
      const errorMsg = 'Capturer start failed.';
      if (updateCallback) {
        updateCallback(errorMsg, true);
      }
      console.error('Capturer start failed.');
    }

  }
}

// 停止音频采集。
async function stop(updateCallback?: (msg: string, isError: boolean) => void): Promise<void> {
  let capturer = audioCapturer;
  if (capturer !== undefined) {
    let state = capturer.state;
    if (state !== audio.AudioState.STATE_RUNNING && state !== audio.AudioState.STATE_PAUSED) {
      console.error('Capturer is not running or paused');
      const infoMsg = 'Capturer is not running or paused';
      if (updateCallback) {
        updateCallback(infoMsg, false);
      }
      return;
    }
    try {
      await capturer.stop();
      const successMsg = 'Capturer stop success.';
      if (updateCallback) {
        updateCallback(successMsg, false);
      }
      console.info('Capturer stop success.');
    } catch (err) {
      const errorMsg = 'Capturer stop failed.';
      if (updateCallback) {
        updateCallback(errorMsg, true);
      }
      console.error('Capturer stop failed.');
    }

  }
}

// 释放采集器和缓存文件句柄。
async function release(updateCallback?: (msg: string, isError: boolean) => void): Promise<void> {
  let capturer = audioCapturer;
  if (capturer !== undefined) {
    let state = capturer.state;
    if (state === audio.AudioState.STATE_RELEASED || state === audio.AudioState.STATE_NEW) {
      console.error('Capturer already released');
      const infoMsg = 'Capturer already released';
      if (updateCallback) {
        updateCallback(infoMsg, false);
      }
      return;
    }
    try {
      await capturer.release();
      let currentFile = file;
      if (currentFile !== undefined) {
        fs.closeSync(currentFile);
        file = undefined;
      }
      console.info('Capturer release success.');
      const successMsg = 'Capturer release success.';
      if (updateCallback) {
        updateCallback(successMsg, false);
      }
    } catch (err) {
      const errorMsg = 'Capturer release failed.';
      if (updateCallback) {
        updateCallback(errorMsg, true);
      }
      console.error('Capturer release failed.');
    }

  }
}

// ...

// ...
```

### 设置静音打断模式

如果需要实现录音全程不被系统基于焦点并发规则打断的效果，提供将打断策略从停止录音切换为静音录制的功能，录音过程中也不影响其他应用启动录音。开发者在创建AudioCapturer实例时，调用[setWillMuteWhenInterrupted](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md#setwillmutewheninterrupted20)接口设置是否开启静音打断模式。默认不开启，此时由音频焦点策略管理并发音频流的执行顺序。开启后，被其他应用打断导致停止或暂停录制时会进入静音录制状态，在此状态下录制的音频没有声音。

### 设置录音流静音提示

从API版本24开始，当应用已在业务侧将某条录音流静音时，可以调用[setMuteHint](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md#setmutehint24)接口将该状态上报给系统音频模块，系统音频模块会基于上报的状态调整策略以降低功耗。注意，此功能当前仅在部分PC/2in1设备上生效。该接口不会实际触发静音，也不会对录音数据做静音处理。它只是告知系统音频模块，应用已将当前录音流进行过静音。应用仍需自行处理录音数据，例如不发送采集数据或发送静音数据。

该接口仅允许在AudioCapturer处于running状态时调用，否则会返回错误码`6800103`。如果同一录音流同时设置了流级静音提示和会话级静音提示[setCapturerMuteHint](../../reference/apis-audio-kit/arkts-apis-audio-AudioSessionManager.md#setcapturermutehint24)，流级静音提示优先级更高，以流级设置值为准。当前未提供系统查询接口，如需在界面展示静音提示状态，应用需要自行维护最近一次设置成功的状态。以下示例中，`muteHint`为`true`表示上报静音提示，`false`表示解除静音提示；`capturerMuteHintEnabledByApp`为应用本地维护的状态，记录当前设置的muteHint的值。

<!-- @[set_mute_hint](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCaptureSampleJS/entry/src/main/ets/pages/AudioCapture.ets) --> 

``` TypeScript
try {
  await audioCapturer.setMuteHint(muteHint);
  capturerMuteHintEnabledByApp = muteHint;
  console.info(`setMuteHint ${muteHint} success.`);
  // ...
} catch (err) {
  let error = err as BusinessError;
  console.error(`setMuteHint ${muteHint} failed. Code: ${error.code}, message: ${error.message}`);
  // ...
}
```

### 回声消除功能

回声消除功能可在支持的设备上有效消除录音过程中的回声干扰，提升音频采集质量。开发者可通过指定特定的Mic音频源[SourceType](../../reference/apis-audio-kit/arkts-apis-audio-e.md#sourcetype8)（SOURCE_TYPE_VOICE_COMMUNICATION、SOURCE_TYPE_LIVE）来启用该功能，系统将会自动对采集的音频信号进行回声消除处理。

在启用前，建议先调用[isAcousticEchoCancelerSupported](../../reference/apis-audio-kit/arkts-apis-audio-AudioStreamManager.md#isacousticechocancelersupported20)接口（从API version 20开始支持）查询当前设备对音频输入源类型[SourceType](../../reference/apis-audio-kit/arkts-apis-audio-e.md#sourcetype8)是否支持回声消除功能，以确保功能的可用性。若支持，则可在创建音频录制构造器时设置相应的Mic音频源，从而激活回声消除处理流程。

### 降噪模式设置与感知

从API版本26.0.0开始，AudioCapturer支持降噪模式设置；从API版本26.1.0开始，支持降噪模式变更回调。录音降噪能力由系统内音频服务下发到HAL执行，应用无需额外设计降噪算法。

**降噪模式介绍**

降噪模式共有三种：

| 降噪模式 | 值 | 说明 |
| -------- | -- | ---- |
| FIDELITY | 0 | 保真模式，不做降噪，默认值。 |
| PURE_VOCALS | 1 | 纯人声模式，强降噪。 |
| STANDARD | 2 | 标准模式，弱降噪。 |

不同音源类型支持的降噪能力不同：

| 音源类型 | 降噪能力 |
| -------- | -------- |
| SOURCE_TYPE_VOICE_MESSAGE | 应用可主动设置降噪模式，查询完整能力集。 |
| SOURCE_TYPE_LIVE、SOURCE_TYPE_VOICE_COMMUNICATION | 由系统录音面板控制，应用通过回调感知。 |
| SOURCE_TYPE_MIC、SOURCE_TYPE_CAMCORDER | 当前不支持降噪，查询到的能力集仅包含FIDELITY。 |

**降噪模式感知**

降噪模式感知有两种方式：主动查询获取当前状态，回调监听实时感知变更。

**主动查询**

1. 调用[getSupportedNoiseReductionModes()](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md#getsupportednoisereductionmodes)查询当前支持的降噪模式。返回结果与设备平台有关，不同设备平台具备的降噪能力不同。

   > **说明：**
   >
   > 收到reason为DEVICE_CHANGE的降噪模式变更回调后，应重新查询能力集，避免继续使用已失效的能力集。

   <!-- @[getSupportedNoiseReductionModes](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/BasicFeature/Media/AudioNoiseReduction/entry/src/main/ets/pages/NoiseReductionSimpleExample.ets) -->
   
   ``` TypeScript
   import { audio } from '@kit.AudioKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   
   // ...
   let supportedModes: audio.NoiseReductionMode[] = [];
   
   // ...
   function refreshSupportedModes(capturer: audio.AudioCapturer): void {
     try {
       supportedModes = capturer.getSupportedNoiseReductionModes();
       console.info(`Supported noise reduction modes: ${supportedModes}`);
     } catch (err) {
       let error = err as BusinessError;
       console.error(`Failed to getSupportedNoiseReductionModes. Code: ${error.code}, message: ${error.message}`);
       supportedModes = [audio.NoiseReductionMode.FIDELITY];
     }
   }
   ```

2. 调用[getNoiseReductionMode()](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md#getnoisereductionmode)获取当前实际生效的降噪效果。该返回值反映当前实际生效的降噪效果，会因输入设备变更或流并发等情况发生改变，不应缓存长期使用。

   <!-- @[getNoiseReductionMode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/BasicFeature/Media/AudioNoiseReduction/entry/src/main/ets/pages/NoiseReductionSimpleExample.ets) -->
   
   ``` TypeScript
   import { audio } from '@kit.AudioKit';
   // ...
   
   // ...
   let currentMode: audio.NoiseReductionMode = audioCapturer.getNoiseReductionMode();
   console.info(`Current noise reduction mode: ${currentMode}`);
   ```

**回调监听**

录音过程中实际生效的降噪效果可能被系统改变，开发者可通过注册回调感知变化并调整业务处理。使用场景包括：

- 用户在系统录音面板上切换降噪效果时，应用需要同步更新界面显示或提示文案。
- 音频输入设备变更（如插入或拔出耳机）后，设备具备的降噪能力可能不同，实际生效的降噪模式可能随之改变。
- 多个录音流并发时，系统会仲裁降噪效果，当前录音流的降噪模式可能被改变或回退为FIDELITY。
- 应用调用[setNoiseReductionMode()](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md#setnoisereductionmode)设置降噪模式后，可通过回调确认设置是否已实际生效。

1. 调用[onNoiseReductionModeChanged()](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md#onnoisereductionmodechanged)方法，订阅降噪模式变更回调。回调参数为[NoiseReductionModeChangeInfo](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md#noisereductionmodechangeinfo)，包含变更原因reason与变更后的降噪模式noiseReductionMode。

   > **说明：**
   >
   > 建议在创建AudioCapturer实例后立即订阅，避免遗漏录音开始前的模式变更。需保存回调引用，用于后续取消订阅。

   <!-- @[onNoiseReductionModeChanged](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/BasicFeature/Media/AudioNoiseReduction/entry/src/main/ets/pages/NoiseReductionSimpleExample.ets) -->
   
   ``` TypeScript
   import { audio } from '@kit.AudioKit';
   // ...
   
   // ...
   let noiseReductionCallback = (changeInfo: audio.NoiseReductionModeChangeInfo) => {
     console.info(`Noise reduction changed, mode: ${changeInfo.noiseReductionMode}, reason: ${changeInfo.reason}`);
     if (changeInfo.reason === audio.NoiseReductionModeChangeReason.USER_SETTING_BY_SYSTEM_RECORD_CONTROLLER) {
       // 用户在系统录音面板切换了降噪效果，更新界面显示。
     } else if (changeInfo.reason === audio.NoiseReductionModeChangeReason.DEVICE_CHANGE) {
       // 输入设备变更，能力集可能变化，需重新查询。
     } else if (changeInfo.reason === audio.NoiseReductionModeChangeReason.STREAM_CONCURRENCY) {
       // 并发录音流冲突导致模式被仲裁改变。
     }
   };
   
   if (audioCapturer !== undefined) {
     audioCapturer.onNoiseReductionModeChanged(noiseReductionCallback);
   } else {
     console.error('audioCapturer is not initialized.');
   }
   ```

2. 在回调中根据reason区分变更来源，并做对应业务处理。各变更原因取值如下。

   | 变更原因 | 值 | 说明 |
   | -------- | -- | ---- |
   | USER_SETTING_BY_SYSTEM_RECORD_CONTROLLER | 0 | 用户通过系统录音控制面板手动切换降噪模式，导致降噪模式变化。 |
   | APP_SETTING | 1 | 应用调用[setNoiseReductionMode()](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md#setnoisereductionmode)接口设置降噪模式，导致降噪模式变化。 |
   | DEVICE_CHANGE | 2 | 音频输入设备变更导致降噪模式变化。 |
   | STREAM_CONCURRENCY | 3 | 并发录音流冲突导致降噪模式变化。 |

3. 录音结束、销毁实例前，调用[offNoiseReductionModeChanged()](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md#offnoisereductionmodechanged)方法取消订阅。

   <!-- @[offNoiseReductionModeChanged](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/BasicFeature/Media/AudioNoiseReduction/entry/src/main/ets/pages/NoiseReductionSimpleExample.ets) -->
   
   ``` TypeScript
   // audioCapturer与noiseReductionCallback需使用onNoiseReductionModeChanged示例中创建并保存的实例和回调引用，
   // 且audioCapturer需已通过createAudioCapturer初始化。
   if (audioCapturer !== undefined) {
     audioCapturer.offNoiseReductionModeChanged(noiseReductionCallback);
   }
   ```

**降噪模式设置**

仅SOURCE_TYPE_VOICE_MESSAGE音源类型支持应用主动设置降噪模式。只能在STATE_PREPARED或STATE_STOPPED状态设置，设置的降噪模式必须在[getSupportedNoiseReductionModes()](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md#getsupportednoisereductionmodes)的返回列表中。

<!-- @[setNoiseReductionMode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/BasicFeature/Media/AudioNoiseReduction/entry/src/main/ets/pages/NoiseReductionSimpleExample.ets) -->

``` TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';

try {
  audioCapturer.setNoiseReductionMode(audio.NoiseReductionMode.PURE_VOCALS);
} catch (err) {
  let error = err as BusinessError;
  console.error(`Failed to setNoiseReductionMode. Code: ${error.code}, message: ${error.message}`);
}
```

**完整示例**

下面展示了使用AudioCapturer进行降噪模式设置与感知的完整示例代码：

<!-- @[all_noiseReductionRecording](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/BasicFeature/Media/AudioNoiseReduction/entry/src/main/ets/pages/NoiseReductionSimpleExample.ets) -->

``` TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';

// ...
let audioCapturer: audio.AudioCapturer | undefined = undefined;
let supportedModes: audio.NoiseReductionMode[] = [];

// 创建AudioCapturer实例。
let audioCapturerOptions: audio.AudioCapturerOptions = {
  streamInfo: {
    samplingRate: audio.AudioSamplingRate.SAMPLE_RATE_48000,
    channels: audio.AudioChannel.CHANNEL_2,
    sampleFormat: audio.AudioSampleFormat.SAMPLE_FORMAT_S16LE,
    encodingType: audio.AudioEncodingType.ENCODING_TYPE_RAW
  },
  capturerInfo: {
    source: audio.SourceType.SOURCE_TYPE_VOICE_MESSAGE,
    capturerFlags: 0
  }
};

audio.createAudioCapturer(audioCapturerOptions, (err, capturer) => {
  if (err) {
    console.error(`Failed to createAudioCapturer. Code: ${err.code}, message: ${err.message}`);
    return;
  }
  audioCapturer = capturer;
  // 查询支持的降噪模式。
  refreshSupportedModes(audioCapturer as audio.AudioCapturer);
  // 查询当前实际生效的降噪模式。
  let currentMode: audio.NoiseReductionMode = (audioCapturer as audio.AudioCapturer).getNoiseReductionMode();
  console.info(`Current noise reduction mode: ${currentMode}`);
  // 订阅降噪模式变更回调。
  (audioCapturer as audio.AudioCapturer).onNoiseReductionModeChanged(noiseReductionCallback);
  // 设置降噪模式。
  try {
    (audioCapturer as audio.AudioCapturer).setNoiseReductionMode(audio.NoiseReductionMode.PURE_VOCALS);
  } catch (err) {
    let error = err as BusinessError;
    console.error(`Failed to setNoiseReductionMode. Code: ${error.code}, message: ${error.message}`);
  }
});

// 查询支持的降噪模式。
function refreshSupportedModes(capturer: audio.AudioCapturer): void {
  try {
    supportedModes = capturer.getSupportedNoiseReductionModes();
    console.info(`Supported noise reduction modes: ${supportedModes}`);
  } catch (err) {
    let error = err as BusinessError;
    console.error(`Failed to getSupportedNoiseReductionModes. Code: ${error.code}, message: ${error.message}`);
    supportedModes = [audio.NoiseReductionMode.FIDELITY];
  }
}

// 降噪模式变更回调。
let noiseReductionCallback = (changeInfo: audio.NoiseReductionModeChangeInfo) => {
  console.info(`Noise reduction changed, mode: ${changeInfo.noiseReductionMode}, reason: ${changeInfo.reason}`);
  if (changeInfo.reason === audio.NoiseReductionModeChangeReason.DEVICE_CHANGE) {
    if (audioCapturer !== undefined) {
      refreshSupportedModes(audioCapturer as audio.AudioCapturer);
    }
  }
};

// ...
// 销毁实例时取消订阅。
function release(): void {
  if (audioCapturer !== undefined) {
    (audioCapturer as audio.AudioCapturer).offNoiseReductionModeChanged(noiseReductionCallback);
    (audioCapturer as audio.AudioCapturer).release((err: BusinessError) => {
      if (err) {
        console.error(`Failed to release. Code: ${err.code}, message: ${err.message}`);
      }
    });
  }
}
```

## 相关资源
 
- [选择合适的录制流类型](using-right-sourcetype-for-recording.md)
- [判断麦克风是否被占用](audio-recording-stream-management.md#判断麦克风是否被占用)
