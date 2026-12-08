# external_window.h

## 概述

定义获取和使用NativeWindow的相关函数。

**库：** libnative_window.so

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 8

**相关模块：** [NativeWindow](capi-arkgraphics2d-nativewindow.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [Region](capi-nativewindow-region.md) | Region | 表示本地窗口OHNativeWindow需要更新内容的矩形区域（脏区）。 |
| [OH_NativeWindow_ScreenInfoRect](capi-nativewindow-oh-nativewindow-screeninforect.md) | OH_NativeWindow_ScreenInfoRect | 定义一个包含坐标和尺寸信息的矩形描述屏幕信息<br> 该结构体用于 [OH_NativeWindow_NativeWindowHandleOpt](capi-external-window-h.md#oh_nativewindow_nativewindowhandleopt) 接口的 SET_SCREEN_INFO 和 GET_SCREEN_INFO 操作码， 用来承载当前帧的偏移/尺寸以及 原始内容在屏幕中的偏移/尺寸 |
| [OHHDRMetaData](capi-nativewindow-ohhdrmetadata.md) | OHHDRMetaData | HDR元数据结构体定义。 |
| [OHExtDataHandle](capi-nativewindow-ohextdatahandle.md) | OHExtDataHandle | 扩展数据句柄结构体定义。 |
| [OH_NativeBuffer](capi-nativewindow-oh-nativebuffer.md) | OH_NativeBuffer | 提供对OH_NativeBuffer的访问功能。 |
| [OHIPCParcel](capi-nativewindow-ohipcparcel.md) | OHIPCParcel | 提供对IPC序列化对象的访问功能。 |
| [NativeWindow](capi-nativewindow-nativewindow.md) | - | 提供对OHNativeWindow的访问功能。 |
| [NativeWindowBuffer](capi-nativewindow-nativewindowbuffer.md) | - | 提供对OHNativeWindowBuffer的访问功能。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [NativeWindowOperation](#nativewindowoperation) | NativeWindowOperation | OH_NativeWindow_NativeWindowHandleOpt函数中的操作码。 |
| [OHScalingMode](#ohscalingmode) | OHScalingMode | 表示缩放模式。(已废弃) |
| [OHScalingModeV2](#ohscalingmodev2) | OHScalingModeV2 | 表示缩放模式。 |
| [OHHDRMetadataKey](#ohhdrmetadatakey) | OHHDRMetadataKey | 枚举HDR元数据键。(已废弃) |
| [OHSurfaceSource](#ohsurfacesource) | OHSurfaceSource | 本地窗口内容来源类型枚举。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [OHNativeWindow\* OH_NativeWindow_CreateNativeWindow(void\* pSurface)](#oh_nativewindow_createnativewindow) | 创建OHNativeWindow实例，每次调用都会产生一个新的OHNativeWindow实例。 说明：此接口不可用，可通过OH_NativeImage_AcquireNativeWindow创建，或通过XComponent创建。(已废弃) |
| [void OH_NativeWindow_DestroyNativeWindow(OHNativeWindow\* window)](#oh_nativewindow_destroynativewindow) | 将OHNativeWindow对象的引用计数减1，当引用计数为0的时候，该OHNativeWindow对象会被析构掉。 本接口为非线程安全类型接口。 |
| [OHNativeWindowBuffer\* OH_NativeWindow_CreateNativeWindowBufferFromSurfaceBuffer(void\* pSurfaceBuffer)](#oh_nativewindow_createnativewindowbufferfromsurfacebuffer) | 创建OHNativeWindowBuffer实例，每次调用都会产生一个新的OHNativeWindowBuffer实例。 说明：此接口不可用，使用OH_NativeWindow_CreateNativeWindowBufferFromNativeBuffer替代。(已废弃) |
| [OHNativeWindowBuffer\* OH_NativeWindow_CreateNativeWindowBufferFromNativeBuffer(OH_NativeBuffer\* nativeBuffer)](#oh_nativewindow_createnativewindowbufferfromnativebuffer) | 创建OHNativeWindowBuffer实例，每次调用都会产生一个新的OHNativeWindowBuffer实例。 本接口需要与OH_NativeWindow_DestroyNativeWindowBuffer接口配合使用，否则会存在内存泄露。 本接口为非线程安全类型接口。 |
| [void OH_NativeWindow_DestroyNativeWindowBuffer(OHNativeWindowBuffer\* buffer)](#oh_nativewindow_destroynativewindowbuffer) | 将OHNativeWindowBuffer对象的引用计数减1，当引用计数为0的时候，该OHNativeWindowBuffer对象会被析构掉。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_NativeWindowRequestBuffer(OHNativeWindow \*window, OHNativeWindowBuffer \*\*buffer, int \*fenceFd)](#oh_nativewindow_nativewindowrequestbuffer) | 通过OHNativeWindow对象申请一块OHNativeWindowBuffer，用以内容生产。 在调用本接口前，需要通过SET_BUFFER_GEOMETRY对OHNativeWindow设置宽高。 本接口需要与OH_NativeWindow_NativeWindowFlushBuffer接口配合使用，否则内存会耗尽。 当fenceFd使用完，用户需要将其close。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_NativeWindowFlushBuffer(OHNativeWindow \*window, OHNativeWindowBuffer \*buffer, int fenceFd, Region region)](#oh_nativewindow_nativewindowflushbuffer) | 通过OHNativeWindow将生产好内容的OHNativeWindowBuffer放回到Buffer队列中，用以内容消费。 系统会将fenceFd关闭，无需用户close。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_GetLastFlushedBuffer(OHNativeWindow \*window, OHNativeWindowBuffer \*\*buffer, int \*fenceFd, float matrix[16])](#oh_nativewindow_getlastflushedbuffer) | 从OHNativeWindow获取上次送回到buffer队列中的OHNativeWindowBuffer。(已废弃) |
| [int32_t OH_NativeWindow_NativeWindowAbortBuffer(OHNativeWindow \*window, OHNativeWindowBuffer \*buffer)](#oh_nativewindow_nativewindowabortbuffer) | 通过OHNativeWindow将之前申请出来的OHNativeWindowBuffer返还到Buffer队列中，供下次再申请。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_NativeWindowHandleOpt(OHNativeWindow \*window, int code, ...)](#oh_nativewindow_nativewindowhandleopt) | 设置/获取OHNativeWindow的属性，包括设置/获取宽高、内容格式等。 本接口为非线程安全类型接口。 |
| [BufferHandle \*OH_NativeWindow_GetBufferHandleFromNative(OHNativeWindowBuffer \*buffer)](#oh_nativewindow_getbufferhandlefromnative) | 通过OHNativeWindowBuffer获取该buffer的BufferHandle指针。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_NativeObjectReference(void \*obj)](#oh_nativewindow_nativeobjectreference) | 增加一个NativeObject的引用计数。 本接口需要与OH_NativeWindow_NativeObjectUnreference接口配合使用，否则会存在内存泄露。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_NativeObjectUnreference(void \*obj)](#oh_nativewindow_nativeobjectunreference) | 减少一个NativeObject的引用计数，当引用计数减少为0时，该NativeObject将被析构掉。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_GetNativeObjectMagic(void \*obj)](#oh_nativewindow_getnativeobjectmagic) | 获取NativeObject的MagicId。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_NativeWindowSetScalingMode(OHNativeWindow \*window, uint32_t sequence, OHScalingMode scalingMode)](#oh_nativewindow_nativewindowsetscalingmode) | 设置OHNativeWindow的ScalingMode。(已废弃) |
| [int32_t OH_NativeWindow_NativeWindowSetMetaData(OHNativeWindow \*window, uint32_t sequence, int32_t size, const OHHDRMetaData \*metaData)](#oh_nativewindow_nativewindowsetmetadata) | 设置OHNativeWindow的元数据。(已废弃) |
| [int32_t OH_NativeWindow_NativeWindowSetMetaDataSet(OHNativeWindow \*window, uint32_t sequence, OHHDRMetadataKey key, int32_t size, const uint8_t \*metaData)](#oh_nativewindow_nativewindowsetmetadataset) | 设置OHNativeWindow的元数据集。(已废弃) |
| [int32_t OH_NativeWindow_NativeWindowSetTunnelHandle(OHNativeWindow \*window, const OHExtDataHandle \*handle)](#oh_nativewindow_nativewindowsettunnelhandle) | 设置OHNativeWindow的TunnelHandle。(已废弃) |
| [int32_t OH_NativeWindow_NativeWindowAttachBuffer(OHNativeWindow \*window, OHNativeWindowBuffer \*buffer)](#oh_nativewindow_nativewindowattachbuffer) | 将OHNativeWindowBuffer添加进OHNativeWindow中。 本接口需要与OH_NativeWindow_NativeWindowDetachBuffer接口配合使用，否则会存在内存管理混乱问题。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_NativeWindowDetachBuffer(OHNativeWindow \*window, OHNativeWindowBuffer \*buffer)](#oh_nativewindow_nativewindowdetachbuffer) | 将OHNativeWindowBuffer从OHNativeWindow中分离。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_GetSurfaceId(OHNativeWindow \*window, uint64_t \*surfaceId)](#oh_nativewindow_getsurfaceid) | 通过OHNativeWindow获取对应的surfaceId。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_CreateNativeWindowFromSurfaceId(uint64_t surfaceId, OHNativeWindow \*\*window)](#oh_nativewindow_createnativewindowfromsurfaceid) | 通过surfaceId创建对应的OHNativeWindow。 本接口需要与OH_NativeWindow_DestroyNativeWindow接口配合使用，否则会存在内存泄露。 如果存在并发释放OHNativeWindow的情况，需要通过OH_NativeWindow_NativeObjectReference和 OH_NativeWindow_NativeObjectUnreference对OHNativeWindow进行引用计数加一和减一。 通过surfaceId获取的surface需要是在本进程中创建的，不能跨进程获取surface。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_NativeWindowSetScalingModeV2(OHNativeWindow \*window, OHScalingModeV2 scalingMode)](#oh_nativewindow_nativewindowsetscalingmodev2) | 设置OHNativeWindow的渲染缩放模式。 本接口为非线程安全类型接口。 |
| [void OH_NativeWindow_SetBufferHold(OHNativeWindow \*window)](#oh_nativewindow_setbufferhold) | 启用单帧缓存机制，通过提前缓存一帧buffer并延迟显示，用于平滑帧率波动。 启用后，系统会预留一帧buffer作为缓冲，该帧会延迟一个显示周期才上屏。当后续渲染出现超长帧或帧间不均匀时，可使用该缓存帧填补空白，减少画面卡顿。 建议在预知即将出现渲染高峰前提前调用，以建立缓冲保护；缓存仅生效一次，被消费后自动失效，如需持续保护需重新调用本接口。 适用于游戏、动画、复杂UI渲染等对帧率稳定性要求较高的场景，但会引入一帧显示延迟（比如，在60hz的刷新率下，会延迟16.6ms上屏显示），不建议在高交互实时场景中使用。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_WriteToParcel(OHNativeWindow \*window, OHIPCParcel \*parcel)](#oh_nativewindow_writetoparcel) | 将窗口对象写入IPC序列化对象中。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_ReadFromParcel(OHIPCParcel \*parcel, OHNativeWindow \*\*window)](#oh_nativewindow_readfromparcel) | 从IPC序列化对象中读取窗口对象。 本接口将会创建一个OHNativeWindow，当窗口对象使用完，开发者需要与OH_NativeWindow_DestroyNativeWindow接口配合使用，否则会存在内存泄漏。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_GetLastFlushedBufferV2(OHNativeWindow \*window, OHNativeWindowBuffer \*\*buffer, int \*fenceFd, float matrix[16])](#oh_nativewindow_getlastflushedbufferv2) | 从OHNativeWindow获取上次送回到buffer队列中的OHNativeWindowBuffer，与OH_NativeWindow_GetLastFlushedBuffer的差异在于matrix不同。 本接口需要与OH_NativeWindow_NativeObjectUnreference接口配合使用，否则会存在内存泄露。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_SetColorSpace(OHNativeWindow \*window, OH_NativeBuffer_ColorSpace colorSpace)](#oh_nativewindow_setcolorspace) | 为OHNativeWindow设置颜色空间属性。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_GetColorSpace(OHNativeWindow \*window, OH_NativeBuffer_ColorSpace \*colorSpace)](#oh_nativewindow_getcolorspace) | 获取OHNativeWindow颜色空间属性。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_SetMetadataValue(OHNativeWindow \*window, OH_NativeBuffer_MetadataKey metadataKey, int32_t size, uint8_t \*metadata)](#oh_nativewindow_setmetadatavalue) | 为OHNativeWindow设置元数据属性值。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_GetMetadataValue(OHNativeWindow \*window, OH_NativeBuffer_MetadataKey metadataKey, int32_t \*size, uint8_t \*\*metadata)](#oh_nativewindow_getmetadatavalue) | 获取OHNativeWindow元数据属性值。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_CleanCache(OHNativeWindow \*window)](#oh_nativewindow_cleancache) | 清理OHNativeWindow中的OHNativeWindowBuffer缓存。 使用该接口清理缓存前，需确保已通过OH_NativeWindow_NativeWindowRequestBuffer接口成功申请OHNativeWindowBuffer。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_PreAllocBuffers(OHNativeWindow \*window, uint32_t allocBufferCnt)](#oh_nativewindow_preallocbuffers) | 通过OHNativeWindow对象提前申请多块OHNativeWindowBuffer，用以内容生产。 在调用本接口前，需要通过OH_NativeWindow_NativeWindowHandleOpt对OHNativeWindow设置宽高。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_LockBuffer(OHNativeWindow\* window, Region region, OHNativeWindowBuffer\*\* buffer)](#oh_nativewindow_lockbuffer) | 通过OHNativeWindow对象申请一块OHNativeWindowBuffer，用以内容生产，并对该OHNativeWindowBuffer加锁。 本接口需要和OH_NativeWindow_UnlockAndFlushBuffer接口配合使用。 本接口对OHNativeWindowBuffer加锁后，需要调OH_NativeWindow_UnlockAndFlushBuffer接口解锁后才能重新对OHNativeWindowBuffer加锁。 若用本接口重复对OHNativeWindowBuffer加锁，会返回操作非法错误码。 本接口支持通过CPU上的内存读写直接渲染图像。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_UnlockAndFlushBuffer(OHNativeWindow\* window)](#oh_nativewindow_unlockandflushbuffer) | 通过OHNativeWindow将生产好内容的OHNativeWindowBuffer放回到Buffer队列中，用以内容消费，并对OHNativeWindowBuffer解锁。 本接口需要和OH_NativeWindow_LockBuffer接口配合使用。 若用本接口重复对OHNativeWindowBuffer解锁，会返回操作非法错误码。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_Set3DMetadataValue(OHNativeWindow \*window, OH_NativeBuffer_3D_MetadataKey metadataKey, int32_t size, uint8_t \*metadata)](#oh_nativewindow_set3dmetadatavalue) | 设置OHNativeWindow的3D元数据。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeWindow_Get3DMetadataValue(OHNativeWindow \*window, OH_NativeBuffer_3D_MetadataKey metadataKey, int32_t \*size, uint8_t \*\*metadata)](#oh_nativewindow_get3dmetadatavalue) | 获取OHNativeWindow的3D元数据。 本接口为非线程安全类型接口。 |

## 枚举类型说明

### NativeWindowOperation

```c
enum NativeWindowOperation
```

**描述：**

OH_NativeWindow_NativeWindowHandleOpt函数中的操作码。

<!--Device-enum NativeWindowOperation--><!--Device-enum NativeWindowOperation-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 8

| 枚举项 | 描述 |
| -- | -- |
| SET_BUFFER_GEOMETRY | 设置本地窗口缓冲区几何图形，函数中的可变参数是 [输入] int32_t width, [输入] int32_t height<br><!--Device-SET_BUFFER_GEOMETRY--><!--Device-SET_BUFFER_GEOMETRY-End--> |
| GET_BUFFER_GEOMETRY | 获取本地窗口缓冲区几何图形，函数中的可变参数是 [输出] int32_t *height, [输出] int32_t *width<br><!--Device-GET_BUFFER_GEOMETRY--><!--Device-GET_BUFFER_GEOMETRY-End--> |
| GET_FORMAT | 获取本地窗口缓冲区格式，函数中的可变参数是 [输出] int32_t *format，取值具体可见OH_NativeBuffer_Format枚举值。<br><!--Device-GET_FORMAT--><!--Device-GET_FORMAT-End--> |
| SET_FORMAT | 设置本地窗口缓冲区格式，函数中的可变参数是 [输入] int32_t format，取值具体可见OH_NativeBuffer_Format枚举值。<br><!--Device-SET_FORMAT--><!--Device-SET_FORMAT-End--> |
| GET_USAGE | 获取本地窗口缓冲区使用方式，函数中的可变参数是 [输出] uint64_t *usage，取值具体可见OH_NativeBuffer_Usage枚举值。<br><!--Device-GET_USAGE--><!--Device-GET_USAGE-End--> |
| SET_USAGE | 设置本地窗口缓冲区读写方式，函数中的可变参数是 [输入] uint64_t usage，取值具体可见OH_NativeBuffer_Usage枚举值。<br><!--Device-SET_USAGE--><!--Device-SET_USAGE-End--> |
| SET_STRIDE | 设置本地窗口缓冲区步幅，函数中的可变参数是 [输入] int32_t stride。<br>**废弃版本：** 16<br><!--Device-SET_STRIDE--><!--Device-SET_STRIDE-End--> |
| GET_STRIDE | 获取本地窗口缓冲区步幅，函数中的可变参数是 [输出] int32_t *stride。<br>**废弃版本：** 16<br>**替代接口：** 使用OH_NativeWindow_GetBufferHandleFromNative获取BufferHandle，从中获取stride值。 <br><!--Device-GET_STRIDE--><!--Device-GET_STRIDE-End--> |
| SET_SWAP_INTERVAL | 设置本地窗口缓冲区交换间隔，函数中的可变参数是 [输入] int32_t interval。<br><!--Device-SET_SWAP_INTERVAL--><!--Device-SET_SWAP_INTERVAL-End--> |
| GET_SWAP_INTERVAL | 获取本地窗口缓冲区交换间隔，函数中的可变参数是 [输出] int32_t *interval。<br><!--Device-GET_SWAP_INTERVAL--><!--Device-GET_SWAP_INTERVAL-End--> |
| SET_TIMEOUT | 设置请求本地窗口请求缓冲区的超时等待时间，未手动设置时默认值为3000毫秒， 函数中的可变参数是 [输入] int32_t timeout, 单位为毫秒。<br><!--Device-SET_TIMEOUT--><!--Device-SET_TIMEOUT-End--> |
| GET_TIMEOUT | 获取请求本地窗口请求缓冲区的超时等待时间，未手动设置时默认值为3000毫秒， 函数中的可变参数是 [输出] int32_t *timeout, 单位为毫秒。<br><!--Device-GET_TIMEOUT--><!--Device-GET_TIMEOUT-End--> |
| SET_COLOR_GAMUT | 设置本地窗口缓冲区色彩空间，函数中的可变参数是 [输入] int32_t colorGamut，取值具体可见OH_NativeBuffer_ColorGamut枚举值。<br><!--Device-SET_COLOR_GAMUT--><!--Device-SET_COLOR_GAMUT-End--> |
| GET_COLOR_GAMUT | 获取本地窗口缓冲区色彩空间，函数中的可变参数是 [输出] int32_t *colorGamut，取值具体可见OH_NativeBuffer_ColorGamut枚举值。<br><!--Device-GET_COLOR_GAMUT--><!--Device-GET_COLOR_GAMUT-End--> |
| SET_TRANSFORM | 设置本地窗口缓冲区变换，函数中的可变参数是 [输入] int32_t transform，取值具体可见OH_NativeBuffer_TransformType枚举值。<br><!--Device-SET_TRANSFORM--><!--Device-SET_TRANSFORM-End--> |
| GET_TRANSFORM | 获取本地窗口缓冲区变换，函数中的可变参数是 [输出] int32_t *transform，取值具体可见OH_NativeBuffer_TransformType枚举值。<br><!--Device-GET_TRANSFORM--><!--Device-GET_TRANSFORM-End--> |
| SET_UI_TIMESTAMP | 设置本地窗口缓冲区UI时间戳，函数中的可变参数是 [输入] uint64_t uiTimestamp。<br><!--Device-SET_UI_TIMESTAMP--><!--Device-SET_UI_TIMESTAMP-End--> |
| GET_BUFFERQUEUE_SIZE | 获取内存队列大小，函数中的可变参数是 [输出] int32_t *size。<br>**起始版本：** 12<br><!--Device-GET_BUFFERQUEUE_SIZE--><!--Device-GET_BUFFERQUEUE_SIZE-End--> |
| SET_SOURCE_TYPE | 设置本地窗口内容来源，函数中的可变参数是 [输入] int32_t sourceType，取值具体可见OHSurfaceSource枚举值。<br>**起始版本：** 12<br><!--Device-SET_SOURCE_TYPE--><!--Device-SET_SOURCE_TYPE-End--> |
| GET_SOURCE_TYPE | 获取本地窗口内容来源，函数中的可变参数是 [输出] int32_t *sourceType，取值具体可见OHSurfaceSource枚举值。<br>**起始版本：** 12<br><!--Device-GET_SOURCE_TYPE--><!--Device-GET_SOURCE_TYPE-End--> |
| SET_APP_FRAMEWORK_TYPE | 设置本地窗口应用框架名称，函数中的可变参数是 [输入] char* frameworkType，最大支持64字节。<br>**起始版本：** 12<br><!--Device-SET_APP_FRAMEWORK_TYPE--><!--Device-SET_APP_FRAMEWORK_TYPE-End--> |
| GET_APP_FRAMEWORK_TYPE | 获取本地窗口应用框架名称，函数中的可变参数是 [输出] char** frameworkType。<br>**起始版本：** 12<br><!--Device-GET_APP_FRAMEWORK_TYPE--><!--Device-GET_APP_FRAMEWORK_TYPE-End--> |
| SET_HDR_WHITE_POINT_BRIGHTNESS | 设置HDR白点亮度，函数中的可变参数是 [输入] float brightness，取值范围为0.0f到1.0f。<br>**起始版本：** 12<br><!--Device-SET_HDR_WHITE_POINT_BRIGHTNESS--><!--Device-SET_HDR_WHITE_POINT_BRIGHTNESS-End--> |
| SET_SDR_WHITE_POINT_BRIGHTNESS | 设置SDR白点亮度，函数中的可变参数是 [输入] float brightness，取值范围为0.0f到1.0f。<br>**起始版本：** 12<br><!--Device-SET_SDR_WHITE_POINT_BRIGHTNESS--><!--Device-SET_SDR_WHITE_POINT_BRIGHTNESS-End--> |
| SET_DESIRED_PRESENT_TIMESTAMP = 24 | 设置本地窗口缓冲区期望上屏时间的时间戳。 该时间戳应由std::chrono::steady_clock标准库时钟生成，单位为纳秒。 当且仅当RenderService为本地窗口的消费者时，该时间戳生效。 生产者下一次放入队列的buffer，达到该期望上屏时间后，才会被RenderService消费并上屏。 如果buffer队列中存在多个生产者放入的buffer都设置了desiredPresentTimestamp并已达到期望上屏时间，则较早入队的buffer将被消费者丢弃回队列。 如果期望上屏时间大于消费者提供的时间1秒以上，则该期望上屏时间戳将被忽略。 本操作执行后需要配合调用OH_NativeWindow_NativeWindowFlushBuffer生效。 函数中的可变参数是 [输入] int64_t desiredPresentTimestamp。<br>**起始版本：** 13<br><!--Device-SET_DESIRED_PRESENT_TIMESTAMP = 24--><!--Device-SET_DESIRED_PRESENT_TIMESTAMP = 24-End--> |
| OH_NATIVEWINDOW_SET_DMABUFFER_NAME = 25 | 设置DMA buffer名称，函数中的可变参数是 [输入] const char* name，为DMA buffer名称字符串。名称必须以字母开头， 只能包含字母或数字，且长度不超过64字节。<br>**起始版本：** 26.0.1<br><!--Device-OH_NATIVEWINDOW_SET_DMABUFFER_NAME = 25--><!--Device-OH_NATIVEWINDOW_SET_DMABUFFER_NAME = 25-End--> |
| OH_NATIVEWINDOW_SET_SCREEN_INFO = 26 | 设置本地窗口屏幕信息，函数中的可变参数是 [输入] const OH_NativeWindow_ScreenInfoRect *currentFrameRect, 为当前帧的位置和大小， [输入] const OH_NativeWindow_ScreenInfoRect *originalRect, 为原始屏幕的位置和大小， [输入] float angle。旋转角度，用度表示。 说明：该操作始终向调用方返回GSERROR_OK，IPC远端的错误信息在其回传消息体中。<br>**起始版本：** 26.1.0<br><!--Device-OH_NATIVEWINDOW_SET_SCREEN_INFO = 26--><!--Device-OH_NATIVEWINDOW_SET_SCREEN_INFO = 26-End--> |
| OH_NATIVEWINDOW_GET_SCREEN_INFO = 27 | 获取本地窗口屏幕信息，函数中的可变参数是 [输出] OH_NativeWindow_ScreenInfoRect *currentFrameRect, 为当前帧的位置和大小， [输出] OH_NativeWindow_ScreenInfoRect *originalRect, 为原始屏幕的位置和大小， [输出] float *angle。旋转角度，用度表示。 说明: 和OH_NATIVEWINDOW_SET_SCREEN_INFO有相同的返回值限制。<br>**起始版本：** 26.1.0<br><!--Device-OH_NATIVEWINDOW_GET_SCREEN_INFO = 27--><!--Device-OH_NATIVEWINDOW_GET_SCREEN_INFO = 27-End--> |

### OHScalingMode

```c
enum OHScalingMode
```

**描述：**

表示缩放模式。

<!--Device-enum OHScalingMode--><!--Device-enum OHScalingMode-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 9

**废弃版本：** 10

**替代接口：** OHScalingModeV2

| 枚举项 | 描述 |
| -- | -- |
| OH_SCALING_MODE_FREEZE = 0 | 在收到窗口大小的缓冲区之前，窗口内容不会更新<br><!--Device-OH_SCALING_MODE_FREEZE = 0--><!--Device-OH_SCALING_MODE_FREEZE = 0-End--> |
| OH_SCALING_MODE_SCALE_TO_WINDOW | 缓冲区按两个维度进行缩放以匹配窗口大小<br><!--Device-OH_SCALING_MODE_SCALE_TO_WINDOW--><!--Device-OH_SCALING_MODE_SCALE_TO_WINDOW-End--> |
| OH_SCALING_MODE_SCALE_CROP | 缓冲区等比缩放，使缓冲区较小的边与窗口大小匹配<br><!--Device-OH_SCALING_MODE_SCALE_CROP--><!--Device-OH_SCALING_MODE_SCALE_CROP-End--> |
| OH_SCALING_MODE_NO_SCALE_CROP | 窗口被裁剪为缓冲区裁剪矩形的大小， 裁剪矩形之外的像素被视为完全透明。<br><!--Device-OH_SCALING_MODE_NO_SCALE_CROP--><!--Device-OH_SCALING_MODE_NO_SCALE_CROP-End--> |

### OHScalingModeV2

```c
enum OHScalingModeV2
```

**描述：**

表示缩放模式。

<!--Device-enum OHScalingModeV2--><!--Device-enum OHScalingModeV2-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| OH_SCALING_MODE_FREEZE_V2 = 0 | 在收到窗口大小的缓冲区之前，窗口内容不会更新<br><!--Device-OH_SCALING_MODE_FREEZE_V2 = 0--><!--Device-OH_SCALING_MODE_FREEZE_V2 = 0-End--> |
| OH_SCALING_MODE_SCALE_TO_WINDOW_V2 | 缓冲区按两个维度进行缩放以匹配窗口大小<br><!--Device-OH_SCALING_MODE_SCALE_TO_WINDOW_V2--><!--Device-OH_SCALING_MODE_SCALE_TO_WINDOW_V2-End--> |
| OH_SCALING_MODE_SCALE_CROP_V2 | 缓冲区等比缩放，使缓冲区较小的边与窗口大小匹配<br><!--Device-OH_SCALING_MODE_SCALE_CROP_V2--><!--Device-OH_SCALING_MODE_SCALE_CROP_V2-End--> |
| OH_SCALING_MODE_NO_SCALE_CROP_V2 | 窗口被裁剪为缓冲区裁剪矩形的大小， 裁剪矩形之外的像素被视为完全透明。<br><!--Device-OH_SCALING_MODE_NO_SCALE_CROP_V2--><!--Device-OH_SCALING_MODE_NO_SCALE_CROP_V2-End--> |
| OH_SCALING_MODE_SCALE_FIT_V2 | 适配缓冲区，并按照缓冲区大小等比缩放。优先显示所有缓冲区内容。 如果缓冲区大小与窗口大小不一致，则使用背景色填充窗口中未填充的区域。<br><!--Device-OH_SCALING_MODE_SCALE_FIT_V2--><!--Device-OH_SCALING_MODE_SCALE_FIT_V2-End--> |

### OHHDRMetadataKey

```c
enum OHHDRMetadataKey
```

**描述：**

枚举HDR元数据键。

<!--Device-enum OHHDRMetadataKey--><!--Device-enum OHHDRMetadataKey-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 9

**废弃版本：** 10

| 枚举项 | 描述 |
| -- | -- |
| OH_METAKEY_RED_PRIMARY_X = 0 | <!--Device-OH_METAKEY_RED_PRIMARY_X = 0--><!--Device-OH_METAKEY_RED_PRIMARY_X = 0-End--> |
| OH_METAKEY_RED_PRIMARY_Y = 1 | <!--Device-OH_METAKEY_RED_PRIMARY_Y = 1--><!--Device-OH_METAKEY_RED_PRIMARY_Y = 1-End--> |
| OH_METAKEY_GREEN_PRIMARY_X = 2 | <!--Device-OH_METAKEY_GREEN_PRIMARY_X = 2--><!--Device-OH_METAKEY_GREEN_PRIMARY_X = 2-End--> |
| OH_METAKEY_GREEN_PRIMARY_Y = 3 | <!--Device-OH_METAKEY_GREEN_PRIMARY_Y = 3--><!--Device-OH_METAKEY_GREEN_PRIMARY_Y = 3-End--> |
| OH_METAKEY_BLUE_PRIMARY_X = 4 | <!--Device-OH_METAKEY_BLUE_PRIMARY_X = 4--><!--Device-OH_METAKEY_BLUE_PRIMARY_X = 4-End--> |
| OH_METAKEY_BLUE_PRIMARY_Y = 5 | <!--Device-OH_METAKEY_BLUE_PRIMARY_Y = 5--><!--Device-OH_METAKEY_BLUE_PRIMARY_Y = 5-End--> |
| OH_METAKEY_WHITE_PRIMARY_X = 6 | <!--Device-OH_METAKEY_WHITE_PRIMARY_X = 6--><!--Device-OH_METAKEY_WHITE_PRIMARY_X = 6-End--> |
| OH_METAKEY_WHITE_PRIMARY_Y = 7 | <!--Device-OH_METAKEY_WHITE_PRIMARY_Y = 7--><!--Device-OH_METAKEY_WHITE_PRIMARY_Y = 7-End--> |
| OH_METAKEY_MAX_LUMINANCE = 8 | <!--Device-OH_METAKEY_MAX_LUMINANCE = 8--><!--Device-OH_METAKEY_MAX_LUMINANCE = 8-End--> |
| OH_METAKEY_MIN_LUMINANCE = 9 | <!--Device-OH_METAKEY_MIN_LUMINANCE = 9--><!--Device-OH_METAKEY_MIN_LUMINANCE = 9-End--> |
| OH_METAKEY_MAX_CONTENT_LIGHT_LEVEL = 10 | <!--Device-OH_METAKEY_MAX_CONTENT_LIGHT_LEVEL = 10--><!--Device-OH_METAKEY_MAX_CONTENT_LIGHT_LEVEL = 10-End--> |
| OH_METAKEY_MAX_FRAME_AVERAGE_LIGHT_LEVEL = 11 | <!--Device-OH_METAKEY_MAX_FRAME_AVERAGE_LIGHT_LEVEL = 11--><!--Device-OH_METAKEY_MAX_FRAME_AVERAGE_LIGHT_LEVEL = 11-End--> |
| OH_METAKEY_HDR10_PLUS = 12 | <!--Device-OH_METAKEY_HDR10_PLUS = 12--><!--Device-OH_METAKEY_HDR10_PLUS = 12-End--> |
| OH_METAKEY_HDR_VIVID = 13 | <!--Device-OH_METAKEY_HDR_VIVID = 13--><!--Device-OH_METAKEY_HDR_VIVID = 13-End--> |

### OHSurfaceSource

```c
enum OHSurfaceSource
```

**描述：**

本地窗口内容来源类型枚举。

<!--Device-enum OHSurfaceSource--><!--Device-enum OHSurfaceSource-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| OH_SURFACE_SOURCE_DEFAULT = 0 | 窗口内容默认来源。<br><!--Device-OH_SURFACE_SOURCE_DEFAULT = 0--><!--Device-OH_SURFACE_SOURCE_DEFAULT = 0-End--> |
| OH_SURFACE_SOURCE_UI | 窗口内容来自于UI。<br><!--Device-OH_SURFACE_SOURCE_UI--><!--Device-OH_SURFACE_SOURCE_UI-End--> |
| OH_SURFACE_SOURCE_GAME | 窗口内容来自于游戏。<br><!--Device-OH_SURFACE_SOURCE_GAME--><!--Device-OH_SURFACE_SOURCE_GAME-End--> |
| OH_SURFACE_SOURCE_CAMERA | 窗口内容来自于相机。<br><!--Device-OH_SURFACE_SOURCE_CAMERA--><!--Device-OH_SURFACE_SOURCE_CAMERA-End--> |
| OH_SURFACE_SOURCE_VIDEO | 窗口内容来自于视频。<br><!--Device-OH_SURFACE_SOURCE_VIDEO--><!--Device-OH_SURFACE_SOURCE_VIDEO-End--> |


## 函数说明

### OH_NativeWindow_CreateNativeWindow()

```c
OHNativeWindow* OH_NativeWindow_CreateNativeWindow(void* pSurface)
```

**描述：**

创建OHNativeWindow实例，每次调用都会产生一个新的OHNativeWindow实例。 说明：此接口不可用，可通过OH_NativeImage_AcquireNativeWindow创建，或通过XComponent创建。

<!--Device-OHNativeWindow* OH_NativeWindow_CreateNativeWindow(void* pSurface)--><!--Device-OHNativeWindow* OH_NativeWindow_CreateNativeWindow(void* pSurface)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 8

**废弃版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| void\* pSurface | 一个指向生产者ProduceSurface的指针，类型为sptr<OHOS::Surface>。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OHNativeWindow\*](capi-nativewindow-nativewindow.md) | 返回一个指针，指向OHNativeWindow的结构体实例。 |

### OH_NativeWindow_DestroyNativeWindow()

```c
void OH_NativeWindow_DestroyNativeWindow(OHNativeWindow* window)
```

**描述：**

将OHNativeWindow对象的引用计数减1，当引用计数为0的时候，该OHNativeWindow对象会被析构掉。 本接口为非线程安全类型接口。

<!--Device-void OH_NativeWindow_DestroyNativeWindow(OHNativeWindow* window)--><!--Device-void OH_NativeWindow_DestroyNativeWindow(OHNativeWindow* window)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md)\* window | 一个OHNativeWindow的结构体实例的指针。 |

### OH_NativeWindow_CreateNativeWindowBufferFromSurfaceBuffer()

```c
OHNativeWindowBuffer* OH_NativeWindow_CreateNativeWindowBufferFromSurfaceBuffer(void* pSurfaceBuffer)
```

**描述：**

创建OHNativeWindowBuffer实例，每次调用都会产生一个新的OHNativeWindowBuffer实例。 说明：此接口不可用，使用OH_NativeWindow_CreateNativeWindowBufferFromNativeBuffer替代。

<!--Device-OHNativeWindowBuffer* OH_NativeWindow_CreateNativeWindowBufferFromSurfaceBuffer(void* pSurfaceBuffer)--><!--Device-OHNativeWindowBuffer* OH_NativeWindow_CreateNativeWindowBufferFromSurfaceBuffer(void* pSurfaceBuffer)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 8

**废弃版本：** 12

**替代接口：** OH_NativeWindow_CreateNativeWindowBufferFromNativeBuffer

**参数：**

| 参数项 | 描述 |
| -- | -- |
| void\* pSurfaceBuffer | 一个指向生产者buffer的指针，类型为sptr<OHOS::SurfaceBuffer>。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OHNativeWindowBuffer\*](capi-nativewindow-nativewindowbuffer.md) | 返回一个指针，指向OHNativeWindowBuffer的结构体实例。 |

### OH_NativeWindow_CreateNativeWindowBufferFromNativeBuffer()

```c
OHNativeWindowBuffer* OH_NativeWindow_CreateNativeWindowBufferFromNativeBuffer(OH_NativeBuffer* nativeBuffer)
```

**描述：**

创建OHNativeWindowBuffer实例，每次调用都会产生一个新的OHNativeWindowBuffer实例。 本接口需要与OH_NativeWindow_DestroyNativeWindowBuffer接口配合使用，否则会存在内存泄露。 本接口为非线程安全类型接口。

<!--Device-OHNativeWindowBuffer* OH_NativeWindow_CreateNativeWindowBufferFromNativeBuffer(OH_NativeBuffer* nativeBuffer)--><!--Device-OHNativeWindowBuffer* OH_NativeWindow_CreateNativeWindowBufferFromNativeBuffer(OH_NativeBuffer* nativeBuffer)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBuffer](capi-nativewindow-oh-nativebuffer.md)\* nativeBuffer | 一个指向OH_NativeBuffer的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OHNativeWindowBuffer\*](capi-nativewindow-nativewindowbuffer.md) | 返回一个指针，指向OHNativeWindowBuffer的结构体实例。 |

### OH_NativeWindow_DestroyNativeWindowBuffer()

```c
void OH_NativeWindow_DestroyNativeWindowBuffer(OHNativeWindowBuffer* buffer)
```

**描述：**

将OHNativeWindowBuffer对象的引用计数减1，当引用计数为0的时候，该OHNativeWindowBuffer对象会被析构掉。 本接口为非线程安全类型接口。

<!--Device-void OH_NativeWindow_DestroyNativeWindowBuffer(OHNativeWindowBuffer* buffer)--><!--Device-void OH_NativeWindow_DestroyNativeWindowBuffer(OHNativeWindowBuffer* buffer)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindowBuffer](capi-nativewindow-nativewindowbuffer.md)\* buffer | 一个OHNativeWindowBuffer的结构体实例的指针。 |

### OH_NativeWindow_NativeWindowRequestBuffer()

```c
int32_t OH_NativeWindow_NativeWindowRequestBuffer(OHNativeWindow *window, OHNativeWindowBuffer **buffer, int *fenceFd)
```

**描述：**

通过OHNativeWindow对象申请一块OHNativeWindowBuffer，用以内容生产。 在调用本接口前，需要通过SET_BUFFER_GEOMETRY对OHNativeWindow设置宽高。 本接口需要与OH_NativeWindow_NativeWindowFlushBuffer接口配合使用，否则内存会耗尽。 当fenceFd使用完，用户需要将其close。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_NativeWindowRequestBuffer(OHNativeWindow *window, OHNativeWindowBuffer **buffer, int *fenceFd)--><!--Device-int32_t OH_NativeWindow_NativeWindowRequestBuffer(OHNativeWindow *window, OHNativeWindowBuffer **buffer, int *fenceFd)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个OHNativeWindow的结构体实例的指针。 |
| [OHNativeWindowBuffer](capi-nativewindow-nativewindowbuffer.md) \*\*buffer | 一个指向OHNativeWindowBuffer指针的指针（二级指针）。 通过OH_NativeWindow_GetBufferHandleFromNative可获取BufferHandle结构体，访问缓冲区内存。 |
| int \*fenceFd | 一个文件描述符句柄，用于GPU/CPU同步：不同取值及含义如下：<br>- 返回≥0：缓冲区正被GPU使用，需要等待文件描述符fenceFd就绪。<br>- 返回-1：缓冲区可直接使用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeWindow_NativeWindowFlushBuffer()

```c
int32_t OH_NativeWindow_NativeWindowFlushBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer, int fenceFd, Region region)
```

**描述：**

通过OHNativeWindow将生产好内容的OHNativeWindowBuffer放回到Buffer队列中，用以内容消费。 系统会将fenceFd关闭，无需用户close。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_NativeWindowFlushBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer, int fenceFd, Region region)--><!--Device-int32_t OH_NativeWindow_NativeWindowFlushBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer, int fenceFd, Region region)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个OHNativeWindow的结构体实例的指针。 |
| [OHNativeWindowBuffer](capi-nativewindow-nativewindowbuffer.md) \*buffer | 一个OHNativeWindowBuffer的结构体实例的指针。 |
| int fenceFd | 一个文件描述符句柄，用以同步时序。不同取值及含义如下：<br>- -1：CPU渲染完成，无需同步时序。<br>- ≥0：从GPU同步对象转换 （如EGL的eglDupNativeFenceFDANDROID），对端需要通过此fenceFd同步时序。 |
| [Region](capi-nativewindow-region.md) region | 一个Region结构体，表示一块脏区域，该区域有内容更新。<br>Region.rectNumber限制最大数量为1000， 当rectNumber≤0或者rectNumber>1000时，使用整个buffer作为脏区。<br>Region.rect以buffer左下角为坐标原点。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeWindow_GetLastFlushedBuffer()

```c
int32_t OH_NativeWindow_GetLastFlushedBuffer(OHNativeWindow *window, OHNativeWindowBuffer **buffer, int *fenceFd, float matrix[16])
```

**描述：**

从OHNativeWindow获取上次送回到buffer队列中的OHNativeWindowBuffer。

<!--Device-int32_t OH_NativeWindow_GetLastFlushedBuffer(OHNativeWindow *window, OHNativeWindowBuffer **buffer, int *fenceFd, float matrix[16])--><!--Device-int32_t OH_NativeWindow_GetLastFlushedBuffer(OHNativeWindow *window, OHNativeWindowBuffer **buffer, int *fenceFd, float matrix[16])-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 11

**废弃版本：** 12

**替代接口：** OH_NativeWindow_GetLastFlushedBufferV2

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个OHNativeWindow的结构体实例的指针。 |
| [OHNativeWindowBuffer](capi-nativewindow-nativewindowbuffer.md) \*\*buffer | 一个OHNativeWindowBuffer结构体指针的指针。 |
| int \*fenceFd | 一个文件描述符的指针。 |
| float matrix[16] | 表示检索到的4*4变换矩阵。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeWindow_NativeWindowAbortBuffer()

```c
int32_t OH_NativeWindow_NativeWindowAbortBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer)
```

**描述：**

通过OHNativeWindow将之前申请出来的OHNativeWindowBuffer返还到Buffer队列中，供下次再申请。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_NativeWindowAbortBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer)--><!--Device-int32_t OH_NativeWindow_NativeWindowAbortBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个OHNativeWindow的结构体实例的指针。 |
| [OHNativeWindowBuffer](capi-nativewindow-nativewindowbuffer.md) \*buffer | 一个OHNativeWindowBuffer的结构体实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeWindow_NativeWindowHandleOpt()

```c
int32_t OH_NativeWindow_NativeWindowHandleOpt(OHNativeWindow *window, int code, ...)
```

**描述：**

设置/获取OHNativeWindow的属性，包括设置/获取宽高、内容格式等。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_NativeWindowHandleOpt(OHNativeWindow *window, int code, ...)--><!--Device-int32_t OH_NativeWindow_NativeWindowHandleOpt(OHNativeWindow *window, int code, ...)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个OHNativeWindow的结构体实例的指针。 |
| int code | 表示操作码，详见NativeWindowOperation。 |
| [](capi-nativewindow-nativewindow.md).[](capi-nativewindow-nativewindow.md).[](capi-nativewindow-nativewindow.md).[](capi-nativewindow-nativewindow.md) | 可变参数，必须与操作码对应的数据类型保持一致，且入参数量严格按照操作码提示传入，否则会存在未定义行为。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeWindow_GetBufferHandleFromNative()

```c
BufferHandle *OH_NativeWindow_GetBufferHandleFromNative(OHNativeWindowBuffer *buffer)
```

**描述：**

通过OHNativeWindowBuffer获取该buffer的BufferHandle指针。 本接口为非线程安全类型接口。

<!--Device-BufferHandle *OH_NativeWindow_GetBufferHandleFromNative(OHNativeWindowBuffer *buffer)--><!--Device-BufferHandle *OH_NativeWindow_GetBufferHandleFromNative(OHNativeWindowBuffer *buffer)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindowBuffer](capi-nativewindow-nativewindowbuffer.md) \*buffer | 一个OHNativeWindowBuffer的结构体实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [BufferHandle \*](capi-nativewindow-bufferhandle.md) | 返回一个指针，指向BufferHandle的结构体实例。 |

### OH_NativeWindow_NativeObjectReference()

```c
int32_t OH_NativeWindow_NativeObjectReference(void *obj)
```

**描述：**

增加一个NativeObject的引用计数。 本接口需要与OH_NativeWindow_NativeObjectUnreference接口配合使用，否则会存在内存泄露。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_NativeObjectReference(void *obj)--><!--Device-int32_t OH_NativeWindow_NativeObjectReference(void *obj)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| -- | -- |
| void \*obj | 一个OHNativeWindow或者OHNativeWindowBuffer的结构体实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeWindow_NativeObjectUnreference()

```c
int32_t OH_NativeWindow_NativeObjectUnreference(void *obj)
```

**描述：**

减少一个NativeObject的引用计数，当引用计数减少为0时，该NativeObject将被析构掉。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_NativeObjectUnreference(void *obj)--><!--Device-int32_t OH_NativeWindow_NativeObjectUnreference(void *obj)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| -- | -- |
| void \*obj | 一个OHNativeWindow或者OHNativeWindowBuffer的结构体实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeWindow_GetNativeObjectMagic()

```c
int32_t OH_NativeWindow_GetNativeObjectMagic(void *obj)
```

**描述：**

获取NativeObject的MagicId。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_GetNativeObjectMagic(void *obj)--><!--Device-int32_t OH_NativeWindow_GetNativeObjectMagic(void *obj)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| -- | -- |
| void \*obj | 一个OHNativeWindow或者OHNativeWindowBuffer的结构体实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为魔鬼数字，每个NativeObject唯一。 |

### OH_NativeWindow_NativeWindowSetScalingMode()

```c
int32_t OH_NativeWindow_NativeWindowSetScalingMode(OHNativeWindow *window, uint32_t sequence, OHScalingMode scalingMode)
```

**描述：**

设置OHNativeWindow的ScalingMode。

<!--Device-int32_t OH_NativeWindow_NativeWindowSetScalingMode(OHNativeWindow *window, uint32_t sequence, OHScalingMode scalingMode)--><!--Device-int32_t OH_NativeWindow_NativeWindowSetScalingMode(OHNativeWindow *window, uint32_t sequence, OHScalingMode scalingMode)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 9

**废弃版本：** 10

**替代接口：** OH_NativeWindow_NativeWindowSetScalingModeV2

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个OHNativeWindow的结构体实例的指针。 |
| uint32_t sequence | 生产缓冲区的序列。 |
| [OHScalingMode](capi-external-window-h.md#ohscalingmode) scalingMode | 枚举值OHScalingMode。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeWindow_NativeWindowSetMetaData()

```c
int32_t OH_NativeWindow_NativeWindowSetMetaData(OHNativeWindow *window, uint32_t sequence, int32_t size, const OHHDRMetaData *metaData)
```

**描述：**

设置OHNativeWindow的元数据。

<!--Device-int32_t OH_NativeWindow_NativeWindowSetMetaData(OHNativeWindow *window, uint32_t sequence, int32_t size, const OHHDRMetaData *metaData)--><!--Device-int32_t OH_NativeWindow_NativeWindowSetMetaData(OHNativeWindow *window, uint32_t sequence, int32_t size, const OHHDRMetaData *metaData)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 9

**废弃版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个OHNativeWindow的结构体实例的指针。 |
| uint32_t sequence | 生产缓冲区的序列。 |
| int32_t size | OHHDRMetaData数组的大小，最大支持为3000，超出会返回NATIVE_ERROR_INVALID_ARGUMENTS。 |
| [const OHHDRMetaData](capi-nativewindow-ohhdrmetadata.md) \*metaData | 指向OHHDRMetaData数组的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeWindow_NativeWindowSetMetaDataSet()

```c
int32_t OH_NativeWindow_NativeWindowSetMetaDataSet(OHNativeWindow *window, uint32_t sequence, OHHDRMetadataKey key, int32_t size, const uint8_t *metaData)
```

**描述：**

设置OHNativeWindow的元数据集。

<!--Device-int32_t OH_NativeWindow_NativeWindowSetMetaDataSet(OHNativeWindow *window, uint32_t sequence, OHHDRMetadataKey key, int32_t size, const uint8_t *metaData)--><!--Device-int32_t OH_NativeWindow_NativeWindowSetMetaDataSet(OHNativeWindow *window, uint32_t sequence, OHHDRMetadataKey key, int32_t size, const uint8_t *metaData)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 9

**废弃版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个OHNativeWindow的结构体实例的指针。 |
| uint32_t sequence | 生产缓冲区的序列。 |
| [OHHDRMetadataKey](capi-external-window-h.md#ohhdrmetadatakey) key | 枚举值OHHDRMetadataKey。 |
| int32_t size | uint8_t向量的大小，最大支持为3000，超出会返回NATIVE_ERROR_INVALID_ARGUMENTS。 |
| const uint8_t \*metaData | 指向uint8_t向量的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeWindow_NativeWindowSetTunnelHandle()

```c
int32_t OH_NativeWindow_NativeWindowSetTunnelHandle(OHNativeWindow *window, const OHExtDataHandle *handle)
```

**描述：**

设置OHNativeWindow的TunnelHandle。

<!--Device-int32_t OH_NativeWindow_NativeWindowSetTunnelHandle(OHNativeWindow *window, const OHExtDataHandle *handle)--><!--Device-int32_t OH_NativeWindow_NativeWindowSetTunnelHandle(OHNativeWindow *window, const OHExtDataHandle *handle)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 9

**废弃版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个OHNativeWindow的结构体实例的指针。 |
| [const OHExtDataHandle](capi-nativewindow-ohextdatahandle.md) \*handle | 指向OHExtDataHandle的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeWindow_NativeWindowAttachBuffer()

```c
int32_t OH_NativeWindow_NativeWindowAttachBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer)
```

**描述：**

将OHNativeWindowBuffer添加进OHNativeWindow中。 本接口需要与OH_NativeWindow_NativeWindowDetachBuffer接口配合使用，否则会存在内存管理混乱问题。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_NativeWindowAttachBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer)--><!--Device-int32_t OH_NativeWindow_NativeWindowAttachBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个OHNativeWindow的结构体实例的指针。 |
| [OHNativeWindowBuffer](capi-nativewindow-nativewindowbuffer.md) \*buffer | 一个OHNativeWindowBuffer的结构体实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeWindow_NativeWindowDetachBuffer()

```c
int32_t OH_NativeWindow_NativeWindowDetachBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer)
```

**描述：**

将OHNativeWindowBuffer从OHNativeWindow中分离。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_NativeWindowDetachBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer)--><!--Device-int32_t OH_NativeWindow_NativeWindowDetachBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个OHNativeWindow的结构体实例的指针。 |
| [OHNativeWindowBuffer](capi-nativewindow-nativewindowbuffer.md) \*buffer | 一个OHNativeWindowBuffer的结构体实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeWindow_GetSurfaceId()

```c
int32_t OH_NativeWindow_GetSurfaceId(OHNativeWindow *window, uint64_t *surfaceId)
```

**描述：**

通过OHNativeWindow获取对应的surfaceId。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_GetSurfaceId(OHNativeWindow *window, uint64_t *surfaceId)--><!--Device-int32_t OH_NativeWindow_GetSurfaceId(OHNativeWindow *window, uint64_t *surfaceId)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个OHNativeWindow的结构体实例的指针。 |
| uint64_t \*surfaceId | 一个surface对应ID的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeWindow_CreateNativeWindowFromSurfaceId()

```c
int32_t OH_NativeWindow_CreateNativeWindowFromSurfaceId(uint64_t surfaceId, OHNativeWindow **window)
```

**描述：**

通过surfaceId创建对应的OHNativeWindow。 本接口需要与OH_NativeWindow_DestroyNativeWindow接口配合使用，否则会存在内存泄露。 如果存在并发释放OHNativeWindow的情况，需要通过OH_NativeWindow_NativeObjectReference和 OH_NativeWindow_NativeObjectUnreference对OHNativeWindow进行引用计数加一和减一。 通过surfaceId获取的surface需要是在本进程中创建的，不能跨进程获取surface。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_CreateNativeWindowFromSurfaceId(uint64_t surfaceId, OHNativeWindow **window)--><!--Device-int32_t OH_NativeWindow_CreateNativeWindowFromSurfaceId(uint64_t surfaceId, OHNativeWindow **window)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint64_t surfaceId | 一个surface对应的ID。 |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*\*window | 一个OHNativeWindow的结构体实例的二级指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeWindow_NativeWindowSetScalingModeV2()

```c
int32_t OH_NativeWindow_NativeWindowSetScalingModeV2(OHNativeWindow *window, OHScalingModeV2 scalingMode)
```

**描述：**

设置OHNativeWindow的渲染缩放模式。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_NativeWindowSetScalingModeV2(OHNativeWindow *window, OHScalingModeV2 scalingMode)--><!--Device-int32_t OH_NativeWindow_NativeWindowSetScalingModeV2(OHNativeWindow *window, OHScalingModeV2 scalingMode)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个OHNativeWindow的结构体实例的指针。 |
| [OHScalingModeV2](capi-external-window-h.md#ohscalingmodev2) scalingMode | 一个OHScalingModeV2类型的枚举值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeWindow_SetBufferHold()

```c
void OH_NativeWindow_SetBufferHold(OHNativeWindow *window)
```

**描述：**

启用单帧缓存机制，通过提前缓存一帧buffer并延迟显示，用于平滑帧率波动。 启用后，系统会预留一帧buffer作为缓冲，该帧会延迟一个显示周期才上屏。当后续渲染出现超长帧或帧间不均匀时，可使用该缓存帧填补空白，减少画面卡顿。 建议在预知即将出现渲染高峰前提前调用，以建立缓冲保护；缓存仅生效一次，被消费后自动失效，如需持续保护需重新调用本接口。 适用于游戏、动画、复杂UI渲染等对帧率稳定性要求较高的场景，但会引入一帧显示延迟（比如，在60hz的刷新率下，会延迟16.6ms上屏显示），不建议在高交互实时场景中使用。 本接口为非线程安全类型接口。

<!--Device-void OH_NativeWindow_SetBufferHold(OHNativeWindow *window)--><!--Device-void OH_NativeWindow_SetBufferHold(OHNativeWindow *window)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个OHNativeWindow的结构体实例的指针。 |

### OH_NativeWindow_WriteToParcel()

```c
int32_t OH_NativeWindow_WriteToParcel(OHNativeWindow *window, OHIPCParcel *parcel)
```

**描述：**

将窗口对象写入IPC序列化对象中。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_WriteToParcel(OHNativeWindow *window, OHIPCParcel *parcel)--><!--Device-int32_t OH_NativeWindow_WriteToParcel(OHNativeWindow *window, OHIPCParcel *parcel)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个指向OHNativeWindow的结构体实例的指针。 |
| [OHIPCParcel](capi-nativewindow-ohipcparcel.md) \*parcel | 一个指向OHIPCParcel的结构体实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | NATIVE_ERROR_OK 0 - 成功。\n NATIVE_ERROR_INVALID_ARGUMENTS 40001000 - parcel为空或window为空。 |

### OH_NativeWindow_ReadFromParcel()

```c
int32_t OH_NativeWindow_ReadFromParcel(OHIPCParcel *parcel, OHNativeWindow **window)
```

**描述：**

从IPC序列化对象中读取窗口对象。 本接口将会创建一个OHNativeWindow，当窗口对象使用完，开发者需要与OH_NativeWindow_DestroyNativeWindow接口配合使用，否则会存在内存泄漏。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_ReadFromParcel(OHIPCParcel *parcel, OHNativeWindow **window)--><!--Device-int32_t OH_NativeWindow_ReadFromParcel(OHIPCParcel *parcel, OHNativeWindow **window)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHIPCParcel](capi-nativewindow-ohipcparcel.md) \*parcel | 一个指向OHIPCParcel的结构体实例的指针。 |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*\*window | 一个指向OHNativeWindow的结构体实例的二级指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | NATIVE_ERROR_OK 0 - 成功。\n NATIVE_ERROR_INVALID_ARGUMENTS 40001000 - parcel为空或parcel不包含window。 |

### OH_NativeWindow_GetLastFlushedBufferV2()

```c
int32_t OH_NativeWindow_GetLastFlushedBufferV2(OHNativeWindow *window, OHNativeWindowBuffer **buffer, int *fenceFd, float matrix[16])
```

**描述：**

从OHNativeWindow获取上次送回到buffer队列中的OHNativeWindowBuffer，与OH_NativeWindow_GetLastFlushedBuffer的差异在于matrix不同。 本接口需要与OH_NativeWindow_NativeObjectUnreference接口配合使用，否则会存在内存泄露。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_GetLastFlushedBufferV2(OHNativeWindow *window, OHNativeWindowBuffer **buffer, int *fenceFd, float matrix[16])--><!--Device-int32_t OH_NativeWindow_GetLastFlushedBufferV2(OHNativeWindow *window, OHNativeWindowBuffer **buffer, int *fenceFd, float matrix[16])-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个OHNativeWindow的结构体实例的指针。 |
| [OHNativeWindowBuffer](capi-nativewindow-nativewindowbuffer.md) \*\*buffer | 一个OHNativeWindowBuffer结构体指针的指针。 |
| int \*fenceFd | 一个文件描述符的指针。 |
| float matrix[16] | 表示检索到的4*4变换矩阵。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | NATIVE_ERROR_OK 0 - 成功。\n NATIVE_ERROR_INVALID_ARGUMENTS 40001000 - window为空或buffer为空或fenceFd为空。\n NATIVE_ERROR_BUFFER_STATE_INVALID 41207000 - buffer状态错误。 |

### OH_NativeWindow_SetColorSpace()

```c
int32_t OH_NativeWindow_SetColorSpace(OHNativeWindow *window, OH_NativeBuffer_ColorSpace colorSpace)
```

**描述：**

为OHNativeWindow设置颜色空间属性。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_SetColorSpace(OHNativeWindow *window, OH_NativeBuffer_ColorSpace colorSpace)--><!--Device-int32_t OH_NativeWindow_SetColorSpace(OHNativeWindow *window, OH_NativeBuffer_ColorSpace colorSpace)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个指向OHNativeWindow的结构体实例的指针。 |
| [OH_NativeBuffer_ColorSpace](capi-buffer-common-h.md#oh_nativebuffer_colorspace) colorSpace | 为OHNativeWindow设置的颜色空间，其值从OH_NativeBuffer_ColorSpace获取。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | NATIVE_ERROR_OK 0 - 成功。\n NATIVE_ERROR_INVALID_ARGUMENTS 40001000 - window为空。\n NATIVE_ERROR_BUFFER_STATE_INVALID 41207000 - colorSpace状态错误。 |

### OH_NativeWindow_GetColorSpace()

```c
int32_t OH_NativeWindow_GetColorSpace(OHNativeWindow *window, OH_NativeBuffer_ColorSpace *colorSpace)
```

**描述：**

获取OHNativeWindow颜色空间属性。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_GetColorSpace(OHNativeWindow *window, OH_NativeBuffer_ColorSpace *colorSpace)--><!--Device-int32_t OH_NativeWindow_GetColorSpace(OHNativeWindow *window, OH_NativeBuffer_ColorSpace *colorSpace)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个指向OHNativeWindow的结构体实例的指针。 |
| [OH_NativeBuffer_ColorSpace](capi-buffer-common-h.md#oh_nativebuffer_colorspace) \*colorSpace | OHNativeWindow的颜色空间，值从OH_NativeBuffer_ColorSpace获取。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | NATIVE_ERROR_OK 0 - 成功。\n NATIVE_ERROR_INVALID_ARGUMENTS 40001000 - window为空。\n NATIVE_ERROR_BUFFER_STATE_INVALID 41207000 - colorSpace状态错误。 |

### OH_NativeWindow_SetMetadataValue()

```c
int32_t OH_NativeWindow_SetMetadataValue(OHNativeWindow *window, OH_NativeBuffer_MetadataKey metadataKey, int32_t size, uint8_t *metadata)
```

**描述：**

为OHNativeWindow设置元数据属性值。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_SetMetadataValue(OHNativeWindow *window, OH_NativeBuffer_MetadataKey metadataKey, int32_t size, uint8_t *metadata)--><!--Device-int32_t OH_NativeWindow_SetMetadataValue(OHNativeWindow *window, OH_NativeBuffer_MetadataKey metadataKey, int32_t size, uint8_t *metadata)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个指向OHNativeWindow的结构体实例的指针。 |
| [OH_NativeBuffer_MetadataKey](capi-buffer-common-h.md#oh_nativebuffer_metadatakey) metadataKey | Window的元数据类型，其值从OH_NativeBuffer_MetadataKey获取。 |
| int32_t size | uint8_t向量的大小，其取值范围见OH_NativeBuffer_MetadataKey。 |
| uint8_t \*metadata | 指向uint8_t向量的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | NATIVE_ERROR_OK 0 - 成功。\n NATIVE_ERROR_INVALID_ARGUMENTS 40001000 - window或metadata为空。\n NATIVE_ERROR_BUFFER_STATE_INVALID 41207000 - metadata状态错误。\n NATIVE_ERROR_UNSUPPORTED 50102000 - 不支持的metadata key。 |

### OH_NativeWindow_GetMetadataValue()

```c
int32_t OH_NativeWindow_GetMetadataValue(OHNativeWindow *window, OH_NativeBuffer_MetadataKey metadataKey, int32_t *size, uint8_t **metadata)
```

**描述：**

获取OHNativeWindow元数据属性值。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_GetMetadataValue(OHNativeWindow *window, OH_NativeBuffer_MetadataKey metadataKey, int32_t *size, uint8_t **metadata)--><!--Device-int32_t OH_NativeWindow_GetMetadataValue(OHNativeWindow *window, OH_NativeBuffer_MetadataKey metadataKey, int32_t *size, uint8_t **metadata)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个指向OHNativeWindow的结构体实例的指针。 |
| [OH_NativeBuffer_MetadataKey](capi-buffer-common-h.md#oh_nativebuffer_metadatakey) metadataKey | Window的元数据类型，其值从OH_NativeBuffer_MetadataKey获取。 |
| int32_t \*size | uint8_t向量的大小，其取值范围见OH_NativeBuffer_MetadataKey。 |
| uint8_t \*\*metadata | 指向uint8_t向量的二级指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | NATIVE_ERROR_OK 0 - 成功。\n NATIVE_ERROR_INVALID_ARGUMENTS 40001000 - window、metadata或size为空。\n NATIVE_ERROR_BUFFER_STATE_INVALID 41207000 - metadata状态错误。\n NATIVE_ERROR_UNSUPPORTED 50102000 - 不支持的metadata key。 |

### OH_NativeWindow_CleanCache()

```c
int32_t OH_NativeWindow_CleanCache(OHNativeWindow *window)
```

**描述：**

清理OHNativeWindow中的OHNativeWindowBuffer缓存。 使用该接口清理缓存前，需确保已通过OH_NativeWindow_NativeWindowRequestBuffer接口成功申请OHNativeWindowBuffer。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_CleanCache(OHNativeWindow *window)--><!--Device-int32_t OH_NativeWindow_CleanCache(OHNativeWindow *window)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个指向OHNativeWindow的结构体实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | NATIVE_ERROR_OK 0 - 成功。\n NATIVE_ERROR_INVALID_ARGUMENTS 40001000 - window为空。\n NATIVE_ERROR_CONSUMER_DISCONNECTED 41211000 - consumer断开连接。\n NATIVE_ERROR_BINDER_ERROR 50401000 - ipc发送失败。 |

### OH_NativeWindow_PreAllocBuffers()

```c
int32_t OH_NativeWindow_PreAllocBuffers(OHNativeWindow *window, uint32_t allocBufferCnt)
```

**描述：**

通过OHNativeWindow对象提前申请多块OHNativeWindowBuffer，用以内容生产。 在调用本接口前，需要通过OH_NativeWindow_NativeWindowHandleOpt对OHNativeWindow设置宽高。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_PreAllocBuffers(OHNativeWindow *window, uint32_t allocBufferCnt)--><!--Device-int32_t OH_NativeWindow_PreAllocBuffers(OHNativeWindow *window, uint32_t allocBufferCnt)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个指向OHNativeWindow的结构体实例的指针。 |
| uint32_t allocBufferCnt | 提前申请buffer的数量。当allocBufferCnt大于bufferQueueSize时，只能提前申请bufferQueueSize数量的buffer。 bufferQueueSize可以通过OH_NativeWindow_NativeWindowHandleOpt获取。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeWindow_LockBuffer()

```c
int32_t OH_NativeWindow_LockBuffer(OHNativeWindow* window, Region region, OHNativeWindowBuffer** buffer)
```

**描述：**

通过OHNativeWindow对象申请一块OHNativeWindowBuffer，用以内容生产，并对该OHNativeWindowBuffer加锁。 本接口需要和OH_NativeWindow_UnlockAndFlushBuffer接口配合使用。 本接口对OHNativeWindowBuffer加锁后，需要调OH_NativeWindow_UnlockAndFlushBuffer接口解锁后才能重新对OHNativeWindowBuffer加锁。 若用本接口重复对OHNativeWindowBuffer加锁，会返回操作非法错误码。 本接口支持通过CPU上的内存读写直接渲染图像。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_LockBuffer(OHNativeWindow* window, Region region, OHNativeWindowBuffer** buffer)--><!--Device-int32_t OH_NativeWindow_LockBuffer(OHNativeWindow* window, Region region, OHNativeWindowBuffer** buffer)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md)\* window | 一个指向OHNativeWindow的结构体实例的指针。 |
| [Region](capi-nativewindow-region.md) region | 一个Region结构体，表示一块脏区域，该区域有内容更新。<br>Region.rectNumber限制最大数量为1000， 当rectNumber≤0或者rectNumber>1000时，使用整个buffer作为脏区。<br>Region.rect以buffer左下角为坐标原点。 |
| [OHNativeWindowBuffer](capi-nativewindow-nativewindowbuffer.md)\*\* buffer | 一个指向OHNativeWindowBuffer的二级指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | NATIVE_ERROR_OK 0 - 成功。\n NATIVE_ERROR_INVALID_ARGUMENTS 40001000 - window或buffer为空。\n NATIVE_ERROR_UNKNOWN 50002000 - window的surface成员为空。 |

### OH_NativeWindow_UnlockAndFlushBuffer()

```c
int32_t OH_NativeWindow_UnlockAndFlushBuffer(OHNativeWindow* window)
```

**描述：**

通过OHNativeWindow将生产好内容的OHNativeWindowBuffer放回到Buffer队列中，用以内容消费，并对OHNativeWindowBuffer解锁。 本接口需要和OH_NativeWindow_LockBuffer接口配合使用。 若用本接口重复对OHNativeWindowBuffer解锁，会返回操作非法错误码。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_UnlockAndFlushBuffer(OHNativeWindow* window)--><!--Device-int32_t OH_NativeWindow_UnlockAndFlushBuffer(OHNativeWindow* window)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md)\* window | 一个指向OHNativeWindow的结构体实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | NATIVE_ERROR_OK 0 - 成功。\n NATIVE_ERROR_INVALID_ARGUMENTS 40001000 - window为空。\n NATIVE_ERROR_UNKNOWN 50002000 - window的surface成员为空。 |

### OH_NativeWindow_Set3DMetadataValue()

```c
int32_t OH_NativeWindow_Set3DMetadataValue(OHNativeWindow *window, OH_NativeBuffer_3D_MetadataKey metadataKey, int32_t size, uint8_t *metadata)
```

**描述：**

设置OHNativeWindow的3D元数据。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_Set3DMetadataValue(OHNativeWindow *window, OH_NativeBuffer_3D_MetadataKey metadataKey, int32_t size, uint8_t *metadata)--><!--Device-int32_t OH_NativeWindow_Set3DMetadataValue(OHNativeWindow *window, OH_NativeBuffer_3D_MetadataKey metadataKey, int32_t size, uint8_t *metadata)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个指向OHNativeWindow的结构体实例的指针。 |
| [OH_NativeBuffer_3D_MetadataKey](capi-buffer-common-h.md#oh_nativebuffer_3d_metadatakey) metadataKey | window的3D元数据类型，其值从OH_NativeBuffer_3D_MetadataKey获取。 |
| int32_t size | uint8_t向量的大小。 |
| uint8_t \*metadata | 指向uint8_t向量的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | NATIVE_ERROR_OK 0 - 成功。\n NATIVE_ERROR_INVALID_ARGUMENTS 40001000 - window或metadata为空。\n NATIVE_ERROR_UNKNOWN 50002000 - 设置3D元数据失败。\n NATIVE_ERROR_UNSUPPORTED 50102000 - 不支持的metadata key。 |

### OH_NativeWindow_Get3DMetadataValue()

```c
int32_t OH_NativeWindow_Get3DMetadataValue(OHNativeWindow *window, OH_NativeBuffer_3D_MetadataKey metadataKey, int32_t *size, uint8_t **metadata)
```

**描述：**

获取OHNativeWindow的3D元数据。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeWindow_Get3DMetadataValue(OHNativeWindow *window, OH_NativeBuffer_3D_MetadataKey metadataKey, int32_t *size, uint8_t **metadata)--><!--Device-int32_t OH_NativeWindow_Get3DMetadataValue(OHNativeWindow *window, OH_NativeBuffer_3D_MetadataKey metadataKey, int32_t *size, uint8_t **metadata)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHNativeWindow](capi-nativewindow-nativewindow.md) \*window | 一个指向OHNativeWindow的结构体实例的指针。 |
| [OH_NativeBuffer_3D_MetadataKey](capi-buffer-common-h.md#oh_nativebuffer_3d_metadatakey) metadataKey | window的3D元数据类型，其值从OH_NativeBuffer_3D_MetadataKey获取。 |
| int32_t \*size | uint8_t向量的大小。 |
| uint8_t \*\*metadata | 指向uint8_t向量的二级指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | NATIVE_ERROR_OK 0 - 成功。\n NATIVE_ERROR_INVALID_ARGUMENTS 40001000 - window、metadata或size为空。\n NATIVE_ERROR_UNKNOWN 50002000 - 内存拷贝或分配失败，或者获取3D元数据失败。\n NATIVE_ERROR_UNSUPPORTED 50102000 - 不支持的metadata key。 |


