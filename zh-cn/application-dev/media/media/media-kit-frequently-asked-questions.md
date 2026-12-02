# Media Kit常见问题
<!--Kit: Media Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @chennotfound-->
<!--Designer: @chennotfound-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
 
## 常见问题

### AVPlayer播放RTSP视频流时，修改播放地址并重建Surface导致画面黑屏。

**问题现象**

AVPlayer播放RTSP视频流时，在AVPlayer处于INITIALIZED状态时，修改播放地址并重建Surface导致画面黑屏。

RTSP全称是Real Time Streaming Protocol，中文名叫实时流传输协议，是一种用于控制流媒体服务器传输音视频数据的应用层网络协议。

**可能原因**

当AVPlayer已处于PLAYING状态时，切换页面不会重新进入INITIALIZED状态，页面B的surfaceId无法生效，导致视频渲染到无效Surface，出现黑屏现象。

**解决措施**

在页面切换时主动更新surfaceId：当切换到带视频的页面时，获取当前页面XComponent的surfaceId，并设置到AVPlayer上。setSurface()必须在播放器处于initialized状态之后、prepared状态之前调用。

[getXComponentSurfaceId](../../reference/apis-arkui/arkui-ts/ts-basic-components-xcomponent.md#getxcomponentsurfaceid9)

### 在模拟器和真机中实现AVPlayer相关功能时直接运行和调试运行出现运行效果不一致的问题

**问题现象**

直接运行时surfaceId赋值经常失败（10次有9次失败），但调试运行（打断点）时能稳定赋值成功。

**可能原因**

这是经典的竞态条件特征：断点暂停了执行流程，恰好给了Surface创建完成的时间窗口。getXComponentSurfaceId需要在Surface实际创建完成后调用才能获取到有效值。

因为onLoad回调触发时机早于onSurfaceCreated，在onLoad回调时可能获取到空值或无效值。直接运行时，onLoad回调触发时Surface可能尚未创建完成，导致获取到空的SurfaceId；而调试模式下断点引发了延迟，Surface有足够时间完成创建。

**解决措施**

在页面切换时主动更新surfaceId：当切换到带视频的页面时，获取当前页面XComponent的surfaceId，并设置到AVPlayer上。setSurface()必须在播放器处于initialized状态之后、prepared状态之前调用。

getXComponentSurfaceId需要在Surface实际创建完成后调用才能获取到有效值。

[getXComponentSurfaceId](../../reference/apis-arkui/arkui-ts/ts-basic-components-xcomponent.md#getxcomponentsurfaceid9)