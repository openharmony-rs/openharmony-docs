# @ohos.multimedia.avsession(媒体会话管理)

**起始版本：** 9

<!--Device-unnamed-declare namespace avSession--><!--Device-unnamed-declare namespace avSession-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

## 导入模块

```TypeScript
import { avSession } from '@kit.AVSessionKit';
```

## 汇总

### 函数

| 名称 | 说明 |
| --- | --- |
| [createAVSession](arkts-avsession-avsession-createavsession-f.md#createavsession-1) | 创建会话对象，一个应用程序仅允许存在一个会话，重复创建会失败，结果通过callback异步回调方式返回。 |
| [createAVSession](arkts-avsession-avsession-createavsession-f.md#createavsession-2) | 创建会话对象，一个应用进程仅允许存在一个会话，重复创建会失败，结果通过Promise异步回调方式返回。 |
| [createController](arkts-avsession-avsession-createcontroller-f.md#createcontroller-2) | 根据会话ID创建会话控制器。使用Promise异步回调。 |
| [getAllSessionDescriptors](arkts-avsession-avsession-getallsessiondescriptors-f.md#getallsessiondescriptors-2) | 获取所有设置过媒体信息且注册过控制回调的会话的描述符信息。结果通过Promise异步回调方式返回。 |
| [getAVSession](arkts-avsession-avsession-getavsession-f.md#getavsession-1) | 获取会话对象。使用Promise异步回调。 |
| [isDesktopLyricSupported](arkts-avsession-avsession-isdesktoplyricsupported-f.md#isdesktoplyricsupported-1) | 设备是否支持桌面歌词功能。使用Promise异步回调。 |
| [offSessionCreate](arkts-avsession-avsession-offsessioncreate-f.md#offsessioncreate-1) | Unregister session create callback |
| [offSessionCreateForAudioZone](arkts-avsession-avsession-offsessioncreateforaudiozone-f.md#offsessioncreateforaudiozone-1) | 取消注册特定音区的会话创建回调。 |
| [offSessionDestroy](arkts-avsession-avsession-offsessiondestroy-f.md#offsessiondestroy-1) | 取消会话销毁回调监听 |
| [offSessionDestroyForAudioZone](arkts-avsession-avsession-offsessiondestroyforaudiozone-f.md#offsessiondestroyforaudiozone-1) | 取消注册特定音区的会话销毁回调。 |
| [offTopSessionChange](arkts-avsession-avsession-offtopsessionchange-f.md#offtopsessionchange-1) | Top会话变化回调监听 |
| [offTopSessionChangeForAudioZone](arkts-avsession-avsession-offtopsessionchangeforaudiozone-f.md#offtopsessionchangeforaudiozone-1) | 取消注册特定音区的top会话更改回调。 |
| [onSessionCreate](arkts-avsession-avsession-onsessioncreate-f.md#onsessioncreate-1) | 注册会话创建回调 |
| [onSessionCreateForAudioZone](arkts-avsession-avsession-onsessioncreateforaudiozone-f.md#onsessioncreateforaudiozone-1) | 为特定音区注册会话创建回调。 |
| [onSessionDestroy](arkts-avsession-avsession-onsessiondestroy-f.md#onsessiondestroy-1) | 会话销毁监听回调 |
| [onSessionDestroyForAudioZone](arkts-avsession-avsession-onsessiondestroyforaudiozone-f.md#onsessiondestroyforaudiozone-1) | 注册特定音区的会话销毁回调。 |
| [onTopSessionChange](arkts-avsession-avsession-ontopsessionchange-f.md#ontopsessionchange-1) | Register top session changed callback |
| [onTopSessionChangeForAudioZone](arkts-avsession-avsession-ontopsessionchangeforaudiozone-f.md#ontopsessionchangeforaudiozone-1) | 注册特定音区的top会话更改回调。 |

<!--Del-->
### 函数（系统接口）

| 名称 | 说明 |
| --- | --- |
| [castAudio](arkts-avsession-avsession-castaudio-f-sys.md#castaudio-1) | 投播会话到指定设备列表。结果通过callback异步回调方式返回。 |
| [castAudio](arkts-avsession-avsession-castaudio-f-sys.md#castaudio-2) | 投播会话到指定设备列表。结果通过Promise异步回调方式返回。 |
| [createController](arkts-avsession-avsession-createcontroller-f-sys.md#createcontroller-1) | 根据会话ID创建会话控制器。使用callback异步回调。 |
| [getAllSessionDescriptors](arkts-avsession-avsession-getallsessiondescriptors-f-sys.md#getallsessiondescriptors-1) | 获取所有设置过媒体信息且注册过控制回调的会话的描述符信息。使用callback异步回调。 |
| [getAVCastController](arkts-avsession-avsession-getavcastcontroller-f-sys.md#getavcastcontroller-1) | 设备建立连接后，获取投播控制器。结果通过callback异步回调方式返回。 |
| [getAVCastController](arkts-avsession-avsession-getavcastcontroller-f-sys.md#getavcastcontroller-3) | 设备建立连接后，获取投播控制器。结果通过Promise方式返回。 |
| [getDistributedSessionController](arkts-avsession-avsession-getdistributedsessioncontroller-f-sys.md#getdistributedsessioncontroller-1) | 根据远端会话类型，获取远端分布式会话控制器。结果通过Promise异步回调方式返回。 |
| [getHistoricalAVQueueInfos](arkts-avsession-avsession-gethistoricalavqueueinfos-f-sys.md#gethistoricalavqueueinfos-1) | 获取全部的历史播放歌单。结果通过callback异步回调方式返回。 |
| [getHistoricalAVQueueInfos](arkts-avsession-avsession-gethistoricalavqueueinfos-f-sys.md#gethistoricalavqueueinfos-2) | 获取全部的历史播放歌单。结果通过Promise异步回调方式返回。 |
| [getHistoricalSessionDescriptors](arkts-avsession-avsession-gethistoricalsessiondescriptors-f-sys.md#gethistoricalsessiondescriptors-1) | 获取所有已被销毁的会话相关描述。结果通过callback异步回调方式返回。 |
| [getHistoricalSessionDescriptors](arkts-avsession-avsession-gethistoricalsessiondescriptors-f-sys.md#gethistoricalsessiondescriptors-2) | 获取所有已被销毁的会话相关描述。结果通过Promise异步回调方式返回。 |
| [getSessionDescriptors](arkts-avsession-avsession-getsessiondescriptors-f-sys.md#getsessiondescriptors-1) | 根据不同的会话类别获取对应的会话描述。使用Promise异步回调。 |
| [getSessionDescriptorsForAudioZone](arkts-avsession-avsession-getsessiondescriptorsforaudiozone-f-sys.md#getsessiondescriptorsforaudiozone-1) | 获取根据userid查询对应音区的会话 |
| [off('sessionCreate')](arkts-avsession-avsession-off-f-sys.md#offsessioncreate) | 注销会话创建事件监听。注销后，不再接收该事件。 |
| [off('sessionDestroy')](arkts-avsession-avsession-off-f-sys.md#offsessiondestroy) | 注销会话销毁事件监听。注销后，不再监听该事件。 |
| [off('topSessionChange')](arkts-avsession-avsession-off-f-sys.md#offtopsessionchange) | 注销最新播放会话变更事件监听。注销后，不再进行该事件的监听。 |
| [off('sessionServiceDie')](arkts-avsession-avsession-off-f-sys.md#offsessionservicedie) | 取消会话服务死亡监听，取消后，不再进行服务死亡监听。 |
| [off('distributedSessionChange')](arkts-avsession-avsession-off-f-sys.md#offdistributedsessionchange) | 取消最新分布式远端会话变更的监听事件，取消后，不再进行该事件的监听。 |
| [off('deviceAvailable')](arkts-avsession-avsession-off-f-sys.md#offdeviceavailable) | 取消设备发现回调的监听。 |
| [off('deviceOffline')](arkts-avsession-avsession-off-f-sys.md#offdeviceoffline) | 取消设备下线回调的监听。 |
| [off('deviceLogEvent')](arkts-avsession-avsession-off-f-sys.md#offdevicelogevent) | 取消监听日志事件的回调。 |
| [off('deviceStateChanged')](arkts-avsession-avsession-off-f-sys.md#offdevicestatechanged) | 取消投播设备连接状态的监听。 |
| [offActiveSessionChanged](arkts-avsession-avsession-offactivesessionchanged-f-sys.md#offactivesessionchanged-1) | 取消允许在系统控制入口显示的会话变更事件监听，取消后将不再对该事件进行监听。使用callback异步回调。 |
| [offSystemCommonEvent](arkts-avsession-avsession-offsystemcommonevent-f-sys.md#offsystemcommonevent-1) | 取消注册通用事件回调监听 |
| [on('sessionCreate')](arkts-avsession-avsession-on-f-sys.md#onsessioncreate) | 会话的创建事件监听。 使用callback异步回调。 |
| [on('sessionDestroy')](arkts-avsession-avsession-on-f-sys.md#onsessiondestroy) | 会话的销毁事件监听。使用callback异步回调。 |
| [on('topSessionChange')](arkts-avsession-avsession-on-f-sys.md#ontopsessionchange) | 最新播放会话变更的事件监听。使用callback异步回调。 |
| [on('sessionServiceDie')](arkts-avsession-avsession-on-f-sys.md#onsessionservicedie) | 监听会话的服务死亡事件。通知应用清理资源。 |
| [on('distributedSessionChange')](arkts-avsession-avsession-on-f-sys.md#ondistributedsessionchange) | 最新分布式远端会话变更的监听事件。 |
| [on('deviceAvailable')](arkts-avsession-avsession-on-f-sys.md#ondeviceavailable) | 设备发现回调监听。 |
| [on('deviceOffline')](arkts-avsession-avsession-on-f-sys.md#ondeviceoffline) | 设备下线回调监听。 |
| [on('deviceLogEvent')](arkts-avsession-avsession-on-f-sys.md#ondevicelogevent) | 监听日志事件的回调。 |
| [on('deviceStateChanged')](arkts-avsession-avsession-on-f-sys.md#ondevicestatechanged) | 投播设备连接状态的回调函数。 |
| [onActiveSessionChanged](arkts-avsession-avsession-onactivesessionchanged-f-sys.md#onactivesessionchanged-1) | 允许在系统控制入口显示的会话变更的监听事件。使用callback异步回调。 |
| [onSystemCommonEvent](arkts-avsession-avsession-onsystemcommonevent-f-sys.md#onsystemcommonevent-1) | 监听系统通用事件命令回调 |
| [sendSystemAVKeyEvent](arkts-avsession-avsession-sendsystemavkeyevent-f-sys.md#sendsystemavkeyevent-1) | 发送按键事件给置顶会话。结果通过callback异步回调方式返回。 |
| [sendSystemAVKeyEvent](arkts-avsession-avsession-sendsystemavkeyevent-f-sys.md#sendsystemavkeyevent-2) | 发送按键事件给置顶会话。结果通过Promise异步回调方式返回。 |
| [sendSystemCommonCommand](arkts-avsession-avsession-sendsystemcommoncommand-f-sys.md#sendsystemcommoncommand-1) | 发送通用事件命令 |
| [sendSystemControlCommand](arkts-avsession-avsession-sendsystemcontrolcommand-f-sys.md#sendsystemcontrolcommand-1) | 发送控制命令给置顶会话。结果通过callback异步回调方式返回。 |
| [sendSystemControlCommand](arkts-avsession-avsession-sendsystemcontrolcommand-f-sys.md#sendsystemcontrolcommand-2) | 发送控制命令给置顶会话。结果通过Promise异步回调方式返回。 |
| [setDiscoverable](arkts-avsession-avsession-setdiscoverable-f-sys.md#setdiscoverable-1) | 设置设备是否可被发现，用于投播接收端。结果通过callback异步回调方式返回。 |
| [setDiscoverable](arkts-avsession-avsession-setdiscoverable-f-sys.md#setdiscoverable-2) | 设置设备是否可被发现，用于投播接收端。结果通过Promise异步回调方式返回。 |
| [startAVPlayback](arkts-avsession-avsession-startavplayback-f-sys.md#startavplayback-1) | 启动媒体播放应用程序。结果通过Promise异步回调方式返回。 |
| [startAVPlayback](arkts-avsession-avsession-startavplayback-f-sys.md#startavplayback-2) | 携带启动参数的冷启动应用播放接口 |
| [startAVPlaybackForAudioZone](arkts-avsession-avsession-startavplaybackforaudiozone-f-sys.md#startavplaybackforaudiozone-1) | 使用特定音频区域的命令信息启动媒体播放应用程序。 |
| [startCastDeviceDiscovery](arkts-avsession-avsession-startcastdevicediscovery-f-sys.md#startcastdevicediscovery-1) | 开始设备搜索发现。结果通过callback异步回调方式返回。 |
| [startCastDeviceDiscovery](arkts-avsession-avsession-startcastdevicediscovery-f-sys.md#startcastdevicediscovery-2) | 指定过滤条件，开始设备搜索发现。结果通过callback异步回调方式返回。 |
| [startCastDeviceDiscovery](arkts-avsession-avsession-startcastdevicediscovery-f-sys.md#startcastdevicediscovery-3) | 开始设备搜索发现。结果通过Promise异步回调方式返回。 |
| [startCasting](arkts-avsession-avsession-startcasting-f-sys.md#startcasting-1) | 启动投播。结果通过callback异步回调方式返回。 |
| [startCasting](arkts-avsession-avsession-startcasting-f-sys.md#startcasting-2) | 启动投播。结果通过Promise异步回调方式返回。 |
| [startCasting](arkts-avsession-avsession-startcasting-f-sys.md#startcasting-3) | 对远端设备进行投播。此接口用于支持投播时携带投播服务需要的部分扩展信息。 |
| [startDeviceLogging](arkts-avsession-avsession-startdevicelogging-f-sys.md#startdevicelogging-1) | 开始将设备日志写入文件。结果通过Promise异步回调方式返回。 |
| [stopCastDeviceDiscovery](arkts-avsession-avsession-stopcastdevicediscovery-f-sys.md#stopcastdevicediscovery-1) | 结束设备搜索发现。结果通过callback异步回调方式返回。 |
| [stopCastDeviceDiscovery](arkts-avsession-avsession-stopcastdevicediscovery-f-sys.md#stopcastdevicediscovery-2) | 结束设备搜索发现。结果通过Promise异步回调方式返回。 |
| [stopCasting](arkts-avsession-avsession-stopcasting-f-sys.md#stopcasting-1) | 结束投播。结果通过callback异步回调方式返回。 |
| [stopCasting](arkts-avsession-avsession-stopcasting-f-sys.md#stopcasting-2) | 结束投播。结果通过Promise异步回调方式返回。 |
| [stopDeviceLogging](arkts-avsession-avsession-stopdevicelogging-f-sys.md#stopdevicelogging-1) | 停止当前设备日志写入。结果通过Promise异步回调方式返回。 |
<!--DelEnd-->

### 类

| 名称 | 说明 |
| --- | --- |
| [AVCastPickerHelper](arkts-avsession-avsession-avcastpickerhelper-c.md) | 投播半模态对象，可拉起半模态窗口，选择投播设备。在使用前，需要创建AVCastPickerHelper实例。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [AudioCapabilities](arkts-avsession-avsession-audiocapabilities-i.md) | 表示投播设备支持的音频能力。 |
| [AVCallState](arkts-avsession-avsession-avcallstate-i.md) | 通话状态相关属性。 |
| [AVCastControlCommand](arkts-avsession-avsession-avcastcontrolcommand-i.md) | 投播控制器接受的命令的对象描述。 |
| [AVCastController](arkts-avsession-avsession-avcastcontroller-i.md) | 在投播建立后，调用[avSession.getAVCastController](arkts-avsession-avsession-getavcastcontroller-f-sys.md)后，返回会话控制器实例。控制器可查看会话ID，并可完成对会话发送命令及事件，获取会话元数据，播放状态信息等操作。 |
| [AVCastPickerOptions](arkts-avsession-avsession-avcastpickeroptions-i.md) | 拉起的投播组件包含的配置属性。 |
| [AVControlCommand](arkts-avsession-avsession-avcontrolcommand-i.md) | 会话接受的命令的对象描述。 |
| [AVMediaDescription](arkts-avsession-avsession-avmediadescription-i.md) | 播放列表媒体元数据的相关属性。 |
| [AVMetadata](arkts-avsession-avsession-avmetadata-i.md) | 媒体元数据的相关属性。 |
| [AVPlaybackState](arkts-avsession-avsession-avplaybackstate-i.md) | 媒体播放状态的相关属性。 |
| [AVQueueItem](arkts-avsession-avsession-avqueueitem-i.md) | 播放列表中单项的相关属性。 |
| [AVSession](arkts-avsession-avsession-avsession-i.md) | 调用[avSession.createAVSession](arkts-avsession-avsession-createavsession-f.md)后，返回会话的实例，可以获得会话ID，完成设置元数据，播放状态信息等操作。 |
| [AVSessionController](arkts-avsession-avsession-avsessioncontroller-i.md) | AVSessionController控制器可查看会话ID，并可完成对会话发送命令及事件，获取会话元数据，播放状态信息等操作。 |
| [AVSessionDescriptor](arkts-avsession-avsession-avsessiondescriptor-i.md) | 会话的相关描述信息。 |
| [CallMetadata](arkts-avsession-avsession-callmetadata-i.md) | 通话会话元数据相关属性。 |
| [CastDisplayInfo](arkts-avsession-avsession-castdisplayinfo-i.md) | 扩展屏投播显示设备相关属性。 |
| [CommandInfo](arkts-avsession-avsession-commandinfo-i.md) | 定义要发送到会话的命令信息。 |
| [DesktopLyricState](arkts-avsession-avsession-desktoplyricstate-i.md) | 桌面歌词状态。 |
| [DeviceInfo](arkts-avsession-avsession-deviceinfo-i.md) | 播放设备的相关信息。 |
| [MenuPosition](arkts-avsession-avsession-menuposition-i.md) | 定义可弹出菜单的组件的位置。 |
| [OutputDeviceInfo](arkts-avsession-avsession-outputdeviceinfo-i.md) | 播放设备的相关信息。 |
| [PlaybackPosition](arkts-avsession-avsession-playbackposition-i.md) | 媒体播放位置的相关属性。 |

<!--Del-->
### 接口（系统接口）

| 名称 | 说明 |
| --- | --- |
| [AVCastController](arkts-avsession-avsession-avcastcontroller-i-sys.md) | 在投播建立后，调用[avSession.getAVCastController](arkts-avsession-avsession-getavcastcontroller-f-sys.md)后，返回会话控制器实例。控制器可查看会话ID，并可完成对会话发送命令及事件，获取会话元数据，播放状态信息等操作。 |
| [AVQueueInfo](arkts-avsession-avsession-avqueueinfo-i-sys.md) | 歌单（歌曲列表）的相关属性。 |
| [AVSessionController](arkts-avsession-avsession-avsessioncontroller-i-sys.md) | AVSessionController控制器可查看会话ID，并可完成对会话发送命令及事件，获取会话元数据，播放状态信息等操作。 |
| [AVSessionDescriptor](arkts-avsession-avsession-avsessiondescriptor-i-sys.md) | 会话的相关描述信息。 |
| [DeviceInfo](arkts-avsession-avsession-deviceinfo-i-sys.md) | 播放设备的相关信息。 |
| [DeviceState](arkts-avsession-avsession-devicestate-i-sys.md) | 投播设备的连接状态。 |
| [HiPlayDeviceInfo](arkts-avsession-avsession-hiplaydeviceinfo-i-sys.md) | HiPlay 设备类型定义 |
| [SessionToken](arkts-avsession-avsession-sessiontoken-i-sys.md) | 会话令牌的信息。 |
<!--DelEnd-->

### 类型

| 名称 | 说明 |
| --- | --- |
| [AVCastControlCommandType](arkts-avsession-avsession-avcastcontrolcommandtype-t.md) | 投播控制器可传递的命令。 |
| [AVControlCommandType](arkts-avsession-avsession-avcontrolcommandtype-t.md) | 会话可传递的命令。 |
| [AVMediaCenterControlType](arkts-avsession-avsession-avmediacentercontroltype-t.md) | 应用可选择设置优先级的播控组件类型 |
| [AVSessionType](arkts-avsession-avsession-avsessiontype-t.md) | 当前会话支持的会话类型。 |
| [EventProcess](arkts-avsession-avsession-eventprocess-t.md) | The general process funcation with an event and arguments. |
| [ExtraInfo](arkts-avsession-avsession-extrainfo-t.md) | 媒体提供方设置的自定义媒体数据包对象。 |
| [KeyRequestCallback](arkts-avsession-avsession-keyrequestcallback-t.md) | 许可证请求事件的回调函数。 |
| [NoParamCallback](arkts-avsession-avsession-noparamcallback-t.md) | 设置是否抢占当前AVSession对象。在应用内多个模块复用一个会话时使用该接口进行抢占。 |
| [TwoParamCallback](arkts-avsession-avsession-twoparamcallback-t.md) | 定义包含两个参数的回调类型。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [AVCastCategory](arkts-avsession-avsession-avcastcategory-e.md) | 投播的类别枚举。 |
| [AVSessionErrorCode](arkts-avsession-avsession-avsessionerrorcode-e.md) | 会话发生错误时的错误码。 |
| [BackgroundPlayMode](arkts-avsession-avsession-backgroundplaymode-e.md) | 表示session支持的后台播放模式的枚举。 |
| [CallerType](arkts-avsession-avsession-callertype-e.md) | 表示调用方来源类型的枚举。 |
| [CallState](arkts-avsession-avsession-callstate-e.md) | 表示通话状态的枚举。 |
| [CastDisplayState](arkts-avsession-avsession-castdisplaystate-e.md) | 投播显示设备状态的枚举。 |
| [ConnectionState](arkts-avsession-avsession-connectionstate-e.md) | 连接状态枚举。 |
| [DecoderType](arkts-avsession-avsession-decodertype-e.md) | 枚举，设备所支持的解码格式。 |
| [DeviceType](arkts-avsession-avsession-devicetype-e.md) | 播放设备的类型枚举。 |
| [DisplayTag](arkts-avsession-avsession-displaytag-e.md) | 枚举，表示当前媒体资源的金标，即应用媒体音源的特殊类型标识。 |
| [ExtraKey](arkts-avsession-avsession-extrakey-e.md) | 表示定义在不同场景中使用的额外键的枚举。 |
| [LoopMode](arkts-avsession-avsession-loopmode-e.md) | 表示媒体播放循环模式的枚举。 |
| [PlaybackState](arkts-avsession-avsession-playbackstate-e.md) | 表示媒体播放状态的枚举。 |
| [ProtocolType](arkts-avsession-avsession-protocoltype-e.md) | 远端设备支持的协议类型的枚举。 |
| [ResolutionLevel](arkts-avsession-avsession-resolutionlevel-e.md) | 枚举，设备所支持的分辨率。 |
| [SkipIntervals](arkts-avsession-avsession-skipintervals-e.md) | 表示session支持的快进快退时间间隔的枚举。 |

<!--Del-->
### 枚举（系统接口）

| 名称 | 说明 |
| --- | --- |
| [ConnectionState](arkts-avsession-avsession-connectionstate-e-sys.md) | 连接状态枚举。 |
| [DeviceLogEventCode](arkts-avsession-avsession-devicelogeventcode-e-sys.md) | 设备日志事件返回值的枚举。 |
| [DistributedSessionType](arkts-avsession-avsession-distributedsessiontype-e-sys.md) | 表示远端分布式设备支持的会话类型枚举。 |
| [ExtraKey](arkts-avsession-avsession-extrakey-e-sys.md) | 表示定义在不同场景中使用的额外键的枚举。 |
| [ProtocolType](arkts-avsession-avsession-protocoltype-e-sys.md) | 远端设备支持的协议类型的枚举。 |
| [SessionCategory](arkts-avsession-avsession-sessioncategory-e-sys.md) | 表示不同场景会话类别的枚举。 |
<!--DelEnd-->
