# native_gesture.h

## 概述

提供NativeGesture接口的类型定义，支持手势识别器、手势事件、手势打断、触摸识别器、手势收集干预以及手势参数查询与设置等能力，适用于应用通过Native接口处理手势识别、手势冲突和手势收集干预等场景。 手势识别管线按优先级和竞争规则进行识别，可通过打断回调拦截手势；手势收集干预机制允许在手势收集阶段动态干预手势的收集流程。

**库：** libace_ndk.z.so

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**相关模块：** [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [ArkUI_NativeGestureAPI_1](capi-arkui-nativemodule-arkui-nativegestureapi-1.md) | ArkUI_NativeGestureAPI_1 | 提供创建敲击、长按、滑动、捏合、旋转、快滑手势及手势组的接口，并支持绑定手势、移除手势、设置手势打断回调和并行内部手势回调，用于配置和管理组件的触控交互识别与事件处理。<br>使用该模块配置手势时，推荐按以下流程操作： 调用[createTapGesture](capi-arkui-nativemodule-arkui-nativegestureapi-1.md#createtapgesture)等接口创建手势识别器，调用[setGestureEventTarget](capi-arkui-nativemodule-arkui-nativegestureapi-1.md#setgestureeventtarget)注册手势事件回调，再调用[addGestureToNode](capi-arkui-nativemodule-arkui-nativegestureapi-1.md#addgesturetonode) 将手势识别器绑定至组件节点；不再使用该手势时，调用[dispose](capi-arkui-nativemodule-arkui-nativegestureapi-1.md#dispose)释放手势资源，如需先解除节点绑定，可在调用dispose()前调用[removeGestureFromNode](capi-arkui-nativemodule-arkui-nativegestureapi-1.md#removegesturefromnode)。对于手势竞争场景， 可通过手势优先级、屏蔽模式或[setGestureInterrupterToNode](capi-arkui-nativemodule-arkui-nativegestureapi-1.md#setgestureinterruptertonode)配置响应策略；对于组件内部手势与外部自定义手势需要并行识别的场景，可调用 [setInnerGestureParallelTo](capi-arkui-nativemodule-arkui-nativegestureapi-1.md#setinnergestureparallelto)设置并行内部手势事件回调。 |
| [ArkUI_NativeGestureAPI_2](capi-arkui-nativemodule-arkui-nativegestureapi-2.md) | ArkUI_NativeGestureAPI_2 | 定义手势模块接口集合，在[ArkUI_NativeGestureAPI_1](capi-arkui-nativemodule-arkui-nativegestureapi-1.md)的基础上扩展提供设置手势打断事件回调函数的能力，用于在手势识别过程中根据回调结果继续或打断手势。开发者可以通过 [gestureApi1](capi-arkui-nativemodule-arkui-nativegestureapi-2.md)访问基础手势接口，配合[setGestureInterrupterToNode](capi-arkui-nativemodule-arkui-nativegestureapi-1.md#setgestureinterruptertonode)处理手势打断。 |
| [ArkUI_NativeGestureAPI_3](capi-arkui-nativemodule-arkui-nativegestureapi-3.md) | ArkUI_NativeGestureAPI_3 | 定义手势模块接口集合，包含[ArkUI_NativeGestureAPI_1](capi-arkui-nativemodule-arkui-nativegestureapi-1.md)、[ArkUI_NativeGestureAPI_2](capi-arkui-nativemodule-arkui-nativegestureapi-2.md)结构体中的手势接口及新增手势接口。<br> 该接口集合支持为ArkUI节点设置并行手势事件回调。回调可从响应链中的冲突手势识别器中选择需要与当前手势并行识别的对象。相关事件数据请参见[ArkUI_ParallelGestureEvent](capi-arkui-nativemodule-arkui-parallelgestureevent.md)。 |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md) | ArkUI_GestureRecognizer | 提供手势组件实例对象定义，用于在ArkUI手势识别接口中表示手势识别器对象。手势识别器绑定到UI组件后监听触摸事件，并在满足对应手势类型的识别条件时通过回调通知开发者；不同类型的识别器可用于敲击、长按、拖动、捏合、 旋转和快滑等手势。详细机制和使用方式请参见[native_gesture.h](capi-native-gesture-h.md)中的手势接口说明。 |
| [ArkUI_GestureInterruptInfo](capi-arkui-nativemodule-arkui-gestureinterruptinfo.md) | ArkUI_GestureInterruptInfo | 定义手势打断事件数据类型，用于向手势打断回调传递手势识别器、响应链手势识别器和触摸识别器等信息。回调可根据这些信息返回继续或拒绝结果。手势打断机制和接口请参见[native_gesture.h](capi-native-gesture-h.md) 中的手势打断接口说明。 |
| [ArkUI_GestureEvent](capi-arkui-nativemodule-arkui-gestureevent.md) | ArkUI_GestureEvent | 提供手势事件数据类型对象定义，用于在手势事件处理过程中承载和传递手势事件相关数据，支持获取手势事件类型、坐标、时间戳等关键信息；适用于需要处理触摸手势交互的场景，如点击、长按、拖动、缩放等手势识别与响应； 开发者可通过相关手势事件接口获取事件信息。 |
| [ArkUI_GestureEventTargetInfo](capi-arkui-nativemodule-arkui-gestureeventtargetinfo.md) | ArkUI_GestureEventTargetInfo | 定义手势事件目标信息类型，用于在手势处理过程中查询手势事件目标对象的滚动开始、滚动结束等状态，主要适用于滚动类容器组件。开发者可通过[OH_ArkUI_GetGestureEventTargetInfo](capi-native-gesture-h.md#oh_arkui_getgestureeventtargetinfo) 从手势识别器中获取该对象，并通过目标信息查询接口读取目标状态。 |
| [ArkUI_ParallelInnerGestureEvent](capi-arkui-nativemodule-arkui-parallelinnergestureevent.md) | ArkUI_ParallelInnerGestureEvent | 定义并行内部手势事件。该结构体作为[setInnerGestureParallelTo](capi-arkui-nativemodule-arkui-nativegestureapi-1.md#setinnergestureparallelto)回调函数的参数传递，包含当前内置手势识别器、响应链中的冲突手势识别器和用户自定义数据， 供回调选择需要与当前内置手势并行识别的对象。 |
| [ArkUI_ParallelGestureEvent](capi-arkui-nativemodule-arkui-parallelgestureevent.md) | ArkUI_ParallelGestureEvent | 定义手势模块接口集合，包含[ArkUI_NativeGestureAPI_1](capi-arkui-nativemodule-arkui-nativegestureapi-1.md)、[ArkUI_NativeGestureAPI_2](capi-arkui-nativemodule-arkui-nativegestureapi-2.md)结构体中的手势接口及新增手势接口。<br> 该接口集合支持为ArkUI节点设置并行手势事件回调。回调可从响应链中的冲突手势识别器中选择需要与当前手势并行识别的对象。相关事件数据请参见[ArkUI_ParallelGestureEvent](capi-arkui-nativemodule-arkui-parallelgestureevent.md)。 |
| [ArkUI_TouchRecognizer](capi-arkui-nativemodule-arkui-touchrecognizer.md) | ArkUI_TouchRecognizer | 定义触摸识别器。触摸识别器用于表示手势打断或手势收集拦截信息中返回的触摸事件处理对象，可通过相关接口获取其节点句柄或取消触摸事件。具体接口请参见[native_gesture.h](capi-native-gesture-h.md)。 |
| [ArkUI_GestureRecognizer\*](capi-arkui-nativemodule-arkui-gesturerecognizer8h.md) | ArkUI_GestureRecognizerHandle | 定义手势识别器句柄类型，是ArkUI_GestureRecognizer指针类型的别名封装，用于在ArkUI原生手势接口中表示手势识别器对象。 |
| [ArkUI_TouchRecognizer\*](capi-arkui-nativemodule-arkui-touchrecognizer8h.md) | ArkUI_TouchRecognizerHandle | 定义触摸识别器句柄，用于表示触摸识别器对象，并在手势打断、手势收集拦截等接口中传递该对象。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [ArkUI_GestureEventActionType](#arkui_gestureeventactiontype) | ArkUI_GestureEventActionType | 定义手势事件类型。 |
| [ArkUI_GesturePriority](#arkui_gesturepriority) | ArkUI_GesturePriority | 定义手势优先级。NORMAL适用于默认手势识别场景；PRIORITY适用于需要确保某个手势优先响应的场景（如优先响应点击而非滑动）；PARALLEL适用于多个手势需要同时独立响应的场景（如同时识别捏合和旋转）。 |
| [ArkUI_GroupGestureMode](#arkui_groupgesturemode) | ArkUI_GroupGestureMode | 定义手势组事件模式。SEQUENTIAL_GROUP适用于需要按步骤依次识别手势的场景（如先长按再滑动）；PARALLEL_GROUP适用于多个手势需要独立同时识别的场景（如同时监听捏合和旋转）； EXCLUSIVE_GROUP适用于多个手势互斥竞争、只需一个成功的场景（如滑动和长按互斥）。 |
| [ArkUI_GestureDirection](#arkui_gesturedirection) | ArkUI_GestureDirection | 定义滑动手势方向。 |
| [ArkUI_GestureMask](#arkui_gesturemask) | ArkUI_GestureMask | 定义手势屏蔽模式。NORMAL_GESTURE_MASK适用于默认场景，子组件手势按正常顺序识别；IGNORE_INTERNAL_GESTURE_MASK适用于父组件需要独占手势控制的场景（ 如全屏滑动时屏蔽子组件的手势干扰），会屏蔽子组件包括系统内置的手势。 |
| [ArkUI_GestureRecognizerType](#arkui_gesturerecognizertype) | ArkUI_GestureRecognizerType | 定义手势类型。 |
| [ArkUI_GestureInterruptResult](#arkui_gestureinterruptresult) | ArkUI_GestureInterruptResult | 定义手势打断结果。 |
| [ArkUI_GestureRecognizerState](#arkui_gesturerecognizerstate) | ArkUI_GestureRecognizerState | 定义手势识别器状态。 |
| [OH_ArkUI_GestureCollectIntervention](#oh_arkui_gesturecollectintervention) | OH_ArkUI_GestureCollectIntervention | 定义手势和事件收集的干预操作类型。 |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [typedef void (\*ArkUI_GestureRecognizerDisposeNotifyCallback)(ArkUI_GestureRecognizer\* recognizer, void\* userData)](#arkui_gesturerecognizerdisposenotifycallback) | ArkUI_GestureRecognizerDisposeNotifyCallback | 定义手势识别器析构通知事件的回调函数类型。 |
| [bool OH_ArkUI_GestureInterruptInfo_GetSystemFlag(const ArkUI_GestureInterruptInfo\* event)](#oh_arkui_gestureinterruptinfo_getsystemflag) | - | 判断是否为系统内置手势。 |
| [ArkUI_GestureRecognizer\* OH_ArkUI_GestureInterruptInfo_GetRecognizer(const ArkUI_GestureInterruptInfo\* event)](#oh_arkui_gestureinterruptinfo_getrecognizer) | - | 返回被打断的手势指针。 |
| [ArkUI_GestureEvent\* OH_ArkUI_GestureInterruptInfo_GetGestureEvent(const ArkUI_GestureInterruptInfo\* event)](#oh_arkui_gestureinterruptinfo_getgestureevent) | - | 返回打断的手势事件数据。 |
| [int32_t OH_ArkUI_GestureInterruptInfo_GetSystemRecognizerType(const ArkUI_GestureInterruptInfo\* event)](#oh_arkui_gestureinterruptinfo_getsystemrecognizertype) | - | 当要触发的是系统内置手势时，使用该方法可返回该系统内置手势的类型。 |
| [int32_t OH_ArkUI_GestureInterruptInfo_GetTouchRecognizers(const ArkUI_GestureInterruptInfo\* info, ArkUI_TouchRecognizerHandleArray\* recognizers, int32_t\* size)](#oh_arkui_gestureinterruptinfo_gettouchrecognizers) | - | 从手势打断信息中获取触摸识别器。 |
| [ArkUI_NodeHandle OH_ArkUI_TouchRecognizer_GetNodeHandle(const ArkUI_TouchRecognizerHandle recognizer)](#oh_arkui_touchrecognizer_getnodehandle) | - | 获取触摸识别器对应的组件句柄。 |
| [int32_t OH_ArkUI_TouchRecognizer_CancelTouch(ArkUI_TouchRecognizerHandle recognizer, ArkUI_GestureInterruptInfo\* info)](#oh_arkui_touchrecognizer_canceltouch) | - | 在手势打断回调中向指定的触摸识别器发送取消触摸的事件。适用于嵌套滚动等场景中，当父组件需要接管滚动控制时，可通过此接口取消子组件触摸识别器的触摸事件，避免手势冲突。 |
| [ArkUI_GestureEventActionType OH_ArkUI_GestureEvent_GetActionType(const ArkUI_GestureEvent\* event)](#oh_arkui_gestureevent_getactiontype) | - | 返回手势事件类型。 |
| [const ArkUI_UIInputEvent\* OH_ArkUI_GestureEvent_GetRawInputEvent(const ArkUI_GestureEvent\* event)](#oh_arkui_gestureevent_getrawinputevent) | - | 返回手势的原始输入事件。 |
| [int32_t OH_ArkUI_LongPress_GetRepeatCount(const ArkUI_GestureEvent\* event)](#oh_arkui_longpress_getrepeatcount) | - | 返回是否为重复触发事件。 |
| [float OH_ArkUI_PanGesture_GetVelocity(const ArkUI_GestureEvent\* event)](#oh_arkui_pangesture_getvelocity) | - | 滑动手势返回手势主方向速度。 |
| [float OH_ArkUI_PanGesture_GetVelocityX(const ArkUI_GestureEvent\* event)](#oh_arkui_pangesture_getvelocityx) | - | 滑动手势返回当前手势的x轴方向速度。 |
| [float OH_ArkUI_PanGesture_GetVelocityY(const ArkUI_GestureEvent\* event)](#oh_arkui_pangesture_getvelocityy) | - | 滑动手势返回当前手势的y轴方向速度。 |
| [float OH_ArkUI_PanGesture_GetOffsetX(const ArkUI_GestureEvent\* event)](#oh_arkui_pangesture_getoffsetx) | - | 滑动手势返回当前手势事件x轴相对偏移量。 |
| [float OH_ArkUI_PanGesture_GetOffsetY(const ArkUI_GestureEvent\* event)](#oh_arkui_pangesture_getoffsety) | - | 滑动手势返回当前手势事件y轴相对偏移量。 |
| [float OH_ArkUI_SwipeGesture_GetAngle(const ArkUI_GestureEvent\* event)](#oh_arkui_swipegesture_getangle) | - | 快滑手势返回当前手势事件角度信息，即手指滑动的瞬时方向与水平正方向的夹角。以水平正方向为基准，滑动方向位于水平正方向顺时针侧时，角度范围为0到180度；位于水平正方向逆时针侧时，角度范围为0到-180度。 |
| [float OH_ArkUI_SwipeGesture_GetVelocity(const ArkUI_GestureEvent\* event)](#oh_arkui_swipegesture_getvelocity) | - | 快滑手势场景中所有手指滑动平均速度。 |
| [float OH_ArkUI_RotationGesture_GetAngle(const ArkUI_GestureEvent\* event)](#oh_arkui_rotationgesture_getangle) | - | 旋转手势返回当前手势事件角度信息。 |
| [float OH_ArkUI_PinchGesture_GetScale(const ArkUI_GestureEvent\* event)](#oh_arkui_pinchgesture_getscale) | - | 捏合手势返回当前手势事件缩放信息。 |
| [float OH_ArkUI_PinchGesture_GetCenterX(const ArkUI_GestureEvent\* event)](#oh_arkui_pinchgesture_getcenterx) | - | 捏合手势中心点相对于当前组件元素左上角x轴坐标。 |
| [float OH_ArkUI_PinchGesture_GetCenterY(const ArkUI_GestureEvent\* event)](#oh_arkui_pinchgesture_getcentery) | - | 捏合手势中心点相对于当前组件元素左上角y轴坐标。 |
| [ArkUI_NodeHandle OH_ArkUI_GestureEvent_GetNode(const ArkUI_GestureEvent\* event)](#oh_arkui_gestureevent_getnode) | - | 获取绑定该手势的ArkUI组件。 |
| [int32_t OH_ArkUI_GetResponseRecognizersFromInterruptInfo(const ArkUI_GestureInterruptInfo\* event, ArkUI_GestureRecognizerHandleArray\* responseChain, int32_t\* count)](#oh_arkui_getresponserecognizersfrominterruptinfo) | - | 获取手势响应链的信息。 |
| [int32_t OH_ArkUI_SetGestureRecognizerEnabled(ArkUI_GestureRecognizer\* recognizer, bool enabled)](#oh_arkui_setgesturerecognizerenabled) | - | 设置手势识别器的使能状态。 |
| [int32_t OH_ArkUI_SetGestureRecognizerLimitFingerCount(ArkUI_GestureRecognizer\* recognizer, bool limitFingerCount)](#oh_arkui_setgesturerecognizerlimitfingercount) | - | 设置是否严格检查触摸手指数量的标志。实际触摸手指数量不等于设置的手指数量的时候，该手势识别不成功。 |
| [bool OH_ArkUI_GetGestureRecognizerEnabled(ArkUI_GestureRecognizer\* recognizer)](#oh_arkui_getgesturerecognizerenabled) | - | 获取手势识别器的使能状态。 |
| [int32_t OH_ArkUI_GetGestureRecognizerState(ArkUI_GestureRecognizer\* recognizer, ArkUI_GestureRecognizerState\* state)](#oh_arkui_getgesturerecognizerstate) | - | 获取手势识别器的状态。 |
| [int32_t OH_ArkUI_GetGestureEventTargetInfo(ArkUI_GestureRecognizer\* recognizer, ArkUI_GestureEventTargetInfo\*\* info)](#oh_arkui_getgestureeventtargetinfo) | - | 获取手势事件目标信息。 |
| [int32_t OH_ArkUI_GestureEventTargetInfo_IsScrollBegin(ArkUI_GestureEventTargetInfo\* info, bool\* ret)](#oh_arkui_gestureeventtargetinfo_isscrollbegin) | - | 当前滚动类容器组件是否在顶部。 |
| [int32_t OH_ArkUI_GestureEventTargetInfo_IsScrollEnd(ArkUI_GestureEventTargetInfo\* info, bool\* ret)](#oh_arkui_gestureeventtargetinfo_isscrollend) | - | 当前滚动类容器组件是否在底部。 |
| [int32_t OH_ArkUI_GetPanGestureDirectionMask(ArkUI_GestureRecognizer\* recognizer, ArkUI_GestureDirectionMask\* directionMask)](#oh_arkui_getpangesturedirectionmask) | - | 获取滑动手势的滑动方向。建议优先使用OH_ArkUI_GetGestureParam_DirectMask（API version 18），该接口为统一参数查询接口； OH_ArkUI_GetPanGestureDirectionMask为早期接口（API version 12），功能与OH_ArkUI_GetGestureParam_DirectMask相同。 |
| [bool OH_ArkUI_IsBuiltInGesture(ArkUI_GestureRecognizer\* recognizer)](#oh_arkui_isbuiltingesture) | - | 当前手势是否为系统内置手势。 |
| [int32_t OH_ArkUI_GetGestureTag(ArkUI_GestureRecognizer\* recognizer, char\* buffer, int32_t bufferSize, int32_t\* result)](#oh_arkui_getgesturetag) | - | 获取手势识别器的标记。 |
| [int32_t OH_ArkUI_GetGestureBindNodeId(ArkUI_GestureRecognizer\* recognizer, char\* nodeId, int32_t size, int32_t\* result)](#oh_arkui_getgesturebindnodeid) | - | 获取手势识别器绑定的组件的ID（字符串形式，即开发者在ArkUI组件上设置的nodeId属性值）。如需获取系统自动分配的整数形式唯一标识，请使用OH_ArkUI_GetGestureBindNodeUniqueId。 |
| [bool OH_ArkUI_IsGestureRecognizerValid(ArkUI_GestureRecognizer\* recognizer)](#oh_arkui_isgesturerecognizervalid) | - | 当前手势识别器是否有效。 |
| [void\* OH_ArkUI_ParallelInnerGestureEvent_GetUserData(ArkUI_ParallelInnerGestureEvent\* event)](#oh_arkui_parallelinnergestureevent_getuserdata) | - | 获取并行内置手势事件中的用户自定义数据。 |
| [ArkUI_GestureRecognizer\* OH_ArkUI_ParallelInnerGestureEvent_GetCurrentRecognizer(ArkUI_ParallelInnerGestureEvent\* event)](#oh_arkui_parallelinnergestureevent_getcurrentrecognizer) | - | 获取并行内置手势事件中的当前手势识别器。 |
| [int32_t OH_ArkUI_ParallelInnerGestureEvent_GetConflictRecognizers(ArkUI_ParallelInnerGestureEvent\* event, ArkUI_GestureRecognizerHandleArray\* array, int32_t\* size)](#oh_arkui_parallelinnergestureevent_getconflictrecognizers) | - | 获取并行内置手势事件中的冲突的手势识别器。 |
| [int32_t OH_ArkUI_SetArkUIGestureRecognizerDisposeNotify(ArkUI_GestureRecognizer\* recognizer, ArkUI_GestureRecognizerDisposeNotifyCallback callback, void\* userData)](#oh_arkui_setarkuigesturerecognizerdisposenotify) | - | 设置手势识别器对象析构通知回调函数。 |
| [int32_t OH_ArkUI_GetGestureParam_DirectMask(ArkUI_GestureRecognizer\* recognizer, ArkUI_GestureDirectionMask\* directMask)](#oh_arkui_getgestureparam_directmask) | - | 获取手势识别器的滑动方向。 |
| [int32_t OH_ArkUI_GetGestureParam_FingerCount(ArkUI_GestureRecognizer\* recognizer, int\* finger)](#oh_arkui_getgestureparam_fingercount) | - | 获取手势识别器的手指数。 |
| [int32_t OH_ArkUI_GetGestureParam_limitFingerCount(ArkUI_GestureRecognizer\* recognizer, bool\* isLimited)](#oh_arkui_getgestureparam_limitfingercount) | - | 获取手势识别器是否有手指数限制。 |
| [int32_t OH_ArkUI_GetGestureParam_repeat(ArkUI_GestureRecognizer\* recognizer, bool\* isRepeat)](#oh_arkui_getgestureparam_repeat) | - | 获取手势识别器是否连续触发事件回调。 |
| [int32_t OH_ArkUI_GetGestureParam_distance(ArkUI_GestureRecognizer\* recognizer, double\* distance)](#oh_arkui_getgestureparam_distance) | - | 获取手势识别器的手指允许的移动距离范围。 |
| [int32_t OH_ArkUI_GetGestureParam_speed(ArkUI_GestureRecognizer\* recognizer, double\* speed)](#oh_arkui_getgestureparam_speed) | - | 获取手势识别器的识别滑动的最小速度。 |
| [int32_t OH_ArkUI_GetGestureParam_duration(ArkUI_GestureRecognizer\* recognizer, int\* duration)](#oh_arkui_getgestureparam_duration) | - | 获取手势识别器的触发长按的最短时间。 |
| [int32_t OH_ArkUI_GetGestureParam_angle(ArkUI_GestureRecognizer\* recognizer, double\* angle)](#oh_arkui_getgestureparam_angle) | - | 获取手势识别器的旋转手势的最小改变度数。 |
| [int32_t OH_ArkUI_GetGestureParam_distanceThreshold(ArkUI_GestureRecognizer\* recognizer, double\* distanceThreshold)](#oh_arkui_getgestureparam_distancethreshold) | - | 获取手势识别器的手势移动阈值。 |
| [ArkUI_ErrorCode OH_ArkUI_LongPressGesture_GetAllowableMovement(ArkUI_GestureRecognizer\* recognizer, double\* allowableMovement)](#oh_arkui_longpressgesture_getallowablemovement) | - | 获取长按手势识别器识别的手势的最大移动距离。 |
| [ArkUI_ErrorCode OH_ArkUI_PanGesture_SetDistanceMap(ArkUI_GestureRecognizer\* recognizer, int size, int\* toolTypeArray, double\* distanceArray)](#oh_arkui_pangesture_setdistancemap) | - | 设置手势最小滑动阈值表，用于需要根据不同输入工具类型配置滑动手势识别阈值的场景。 |
| [ArkUI_ErrorCode OH_ArkUI_PanGesture_GetDistanceByToolType(ArkUI_GestureRecognizer\* recognizer, int toolType, double\* distance)](#oh_arkui_pangesture_getdistancebytooltype) | - | 获取手势识别器的手势移动阈值表。仅支持对通过OH_ArkUI_PanGesture_SetDistanceMap修改过的设备类型的阈值查询。默认滑动阈值可通过查询 [UI_INPUT_EVENT_TOOL_TYPE_UNKNOWN](capi-ui-input-event-h.md#anonymous1)类型获得，其他未设置过的类型不会返回对应的滑动阈值。 |
| [ArkUI_ErrorCode OH_ArkUI_SetTouchTestDoneCallback(ArkUI_NodeHandle node, void\* userData, void (\*touchTestDone)(ArkUI_GestureEvent\* event, ArkUI_GestureRecognizerHandleArray recognizers, int32_t count, void\* userData))](#oh_arkui_settouchtestdonecallback) | - | 注册一个在所有手势识别器收集完成后执行的回调函数。当用户开始触摸屏幕时，系统会进行命中测试并根据触摸位置收集手势识别器。随后，在处理任何移动事件之前，组件可以使用此接口确定将参与识别并相互竞争的手势识别器。 |
| [void\* OH_ArkUI_GestureInterrupter_GetUserData(ArkUI_GestureInterruptInfo\* event)](#oh_arkui_gestureinterrupter_getuserdata) | - | 获取手势中断事件中的用户自定义数据。 |
| [ArkUI_ErrorCode OH_ArkUI_PreventGestureRecognizerBegin(ArkUI_GestureRecognizer\* recognizer)](#oh_arkui_preventgesturerecognizerbegin) | - | 在手指全部抬起前阻止手势识别器参与当前手势识别，适用于需要在手势竞争过程中动态排除指定手势识别器的场景。如果系统已确定该手势识别器的结果（无论成功与否），调用此接口将无效。 |
| [ArkUI_ErrorCode OH_ArkUI_LongPressGesture_SetAllowableMovement(ArkUI_GestureRecognizer\* recognizer, double allowableMovement)](#oh_arkui_longpressgesture_setallowablemovement) | - | 设置长按手势识别器识别的手势的最大移动距离。 |
| [ArkUI_ErrorCode OH_ArkUI_GestureCollectInterceptInfo_GetResponseRecognizers(const ArkUI_GestureCollectInterceptInfo\* info, ArkUI_GestureRecognizerHandleArray\* array, int32_t\* size)](#oh_arkui_gesturecollectinterceptinfo_getresponserecognizers) | - | 从手势收集拦截信息中获取手势识别器。 |
| [ArkUI_ErrorCode OH_ArkUI_GestureCollectInterceptInfo_GetTouchRecognizers(const ArkUI_GestureCollectInterceptInfo\* info, ArkUI_TouchRecognizerHandleArray\* recognizers, int32_t\* size)](#oh_arkui_gesturecollectinterceptinfo_gettouchrecognizers) | - | 从手势收集拦截信息中获取触摸识别器句柄。 |
| [ArkUI_ErrorCode OH_ArkUI_GestureCollectInterceptInfo_SetGestureCollectIntervention(ArkUI_GestureCollectInterceptInfo\* info, OH_ArkUI_GestureCollectIntervention intervention)](#oh_arkui_gesturecollectinterceptinfo_setgesturecollectintervention) | - | 设置手势收集干预模式。 |
| [ArkUI_ErrorCode OH_ArkUI_GetGestureBindNodeUniqueId(const ArkUI_GestureRecognizer\* recognizer, int32_t\* uniqueId)](#oh_arkui_getgesturebindnodeuniqueid) | - | 获取与手势识别器绑定的组件唯一ID。 |
| [bool OH_ArkUI_TouchRecognizer_IsHostBelongsTo(const ArkUI_TouchRecognizerHandle recognizer, int32_t uniqueId)](#oh_arkui_touchrecognizer_ishostbelongsto) | - | 检查当前触摸识别器绑定节点是否为传入组件的后代节点。 |
| [bool OH_ArkUI_GestureRecognizer_IsHostBelongsTo(const ArkUI_GestureRecognizer\* recognizer, int32_t uniqueId)](#oh_arkui_gesturerecognizer_ishostbelongsto) | - | 检查当前手势识别器绑定节点是否为传入组件的后代节点。 |

### 变量

| 名称 | 描述 |
| -- | -- |
| uint32_t ArkUI_GestureEventActionTypeMask | 定义手势事件类型集合。例：ArkUI_GestureEventActionTypeMask actions = GESTURE_EVENT_ACTION_ACCEPT \\| GESTURE_EVENT_ACTION_UPDATE。<br>**起始版本：** 12<br>**系统能力：** SystemCapability.ArkUI.ArkUI.Full<br><!--Device-uint32_t ArkUI_GestureEventActionTypeMask--><!--Device-uint32_t ArkUI_GestureEventActionTypeMask-End--> |
| uint32_t ArkUI_GestureDirectionMask | 定义滑动手势方向集合。 <br>例：ArkUI_GestureDirectionMask directions = GESTURE_DIRECTION_LEFT \\| GESTURE_DIRECTION_RIGHT。 <br>directions 表明支持左右水平方向。<br>**起始版本：** 12<br>**系统能力：** SystemCapability.ArkUI.ArkUI.Full<br><!--Device-uint32_t ArkUI_GestureDirectionMask--><!--Device-uint32_t ArkUI_GestureDirectionMask-End--> |
| ArkUI_GestureRecognizer\* ArkUI_GestureRecognizerHandle | 定义手势识别器句柄类型，是ArkUI_GestureRecognizer指针类型的别名封装，用于在ArkUI原生手势接口中表示手势识别器对象。<br>**起始版本：** 12<br>**系统能力：** SystemCapability.ArkUI.ArkUI.Full<br><!--Device-ArkUI_GestureRecognizer* ArkUI_GestureRecognizerHandle--><!--Device-ArkUI_GestureRecognizer* ArkUI_GestureRecognizerHandle-End--> |
| ArkUI_GestureRecognizerHandle\* ArkUI_GestureRecognizerHandleArray | 定义手势识别器句柄数组类型，用于表示或传递多个手势识别器句柄，例如获取响应链中的手势识别器集合。<br>**起始版本：** 12<br>**系统能力：** SystemCapability.ArkUI.ArkUI.Full<br><!--Device-ArkUI_GestureRecognizerHandle* ArkUI_GestureRecognizerHandleArray--><!--Device-ArkUI_GestureRecognizerHandle* ArkUI_GestureRecognizerHandleArray-End--> |
| ArkUI_TouchRecognizer\* ArkUI_TouchRecognizerHandle | 定义触摸识别器句柄，用于表示触摸识别器对象，并在手势打断、手势收集拦截等接口中传递该对象。<br>**起始版本：** 15<br>**系统能力：** SystemCapability.ArkUI.ArkUI.Full<br><!--Device-ArkUI_TouchRecognizer* ArkUI_TouchRecognizerHandle--><!--Device-ArkUI_TouchRecognizer* ArkUI_TouchRecognizerHandle-End--> |
| ArkUI_TouchRecognizerHandle\* ArkUI_TouchRecognizerHandleArray | 定义触摸识别器句柄数组，用于在批量管理多个触摸识别器时使用，例如从手势打断信息中获取多个触摸识别器句柄。<br>**起始版本：** 15<br>**系统能力：** SystemCapability.ArkUI.ArkUI.Full<br><!--Device-ArkUI_TouchRecognizerHandle* ArkUI_TouchRecognizerHandleArray--><!--Device-ArkUI_TouchRecognizerHandle* ArkUI_TouchRecognizerHandleArray-End--> |
| typedef uint32_t ArkUI_GestureEventActionTypeMask | 定义手势事件类型集合。例：ArkUI_GestureEventActionTypeMask actions = GESTURE_EVENT_ACTION_ACCEPT \\| GESTURE_EVENT_ACTION_UPDATE。<br>**起始版本：** 12<br>**系统能力：** SystemCapability.ArkUI.ArkUI.Full<br><!--Device-typedef uint32_t ArkUI_GestureEventActionTypeMask--><!--Device-typedef uint32_t ArkUI_GestureEventActionTypeMask-End--> |
| typedef uint32_t ArkUI_GestureDirectionMask | 定义滑动手势方向集合。 <br>例：ArkUI_GestureDirectionMask directions = GESTURE_DIRECTION_LEFT \\| GESTURE_DIRECTION_RIGHT。 <br>directions 表明支持左右水平方向。<br>**起始版本：** 12<br>**系统能力：** SystemCapability.ArkUI.ArkUI.Full<br><!--Device-typedef uint32_t ArkUI_GestureDirectionMask--><!--Device-typedef uint32_t ArkUI_GestureDirectionMask-End--> |

## 枚举类型说明

### ArkUI_GestureEventActionType

```c
enum ArkUI_GestureEventActionType
```

**描述：**

定义手势事件类型。

<!--Device-enum ArkUI_GestureEventActionType--><!--Device-enum ArkUI_GestureEventActionType-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| GESTURE_EVENT_ACTION_ACCEPT = 0x01 | 手势事件触发。<br><!--Device-GESTURE_EVENT_ACTION_ACCEPT = 0x01--><!--Device-GESTURE_EVENT_ACTION_ACCEPT = 0x01-End--> |
| GESTURE_EVENT_ACTION_UPDATE = 0x02 | 手势事件更新。<br><!--Device-GESTURE_EVENT_ACTION_UPDATE = 0x02--><!--Device-GESTURE_EVENT_ACTION_UPDATE = 0x02-End--> |
| GESTURE_EVENT_ACTION_END = 0x04 | 手势事件结束。<br><!--Device-GESTURE_EVENT_ACTION_END = 0x04--><!--Device-GESTURE_EVENT_ACTION_END = 0x04-End--> |
| GESTURE_EVENT_ACTION_CANCEL = 0x08 | 手势事件取消。<br><!--Device-GESTURE_EVENT_ACTION_CANCEL = 0x08--><!--Device-GESTURE_EVENT_ACTION_CANCEL = 0x08-End--> |

### ArkUI_GesturePriority

```c
enum ArkUI_GesturePriority
```

**描述：**

定义手势优先级。NORMAL适用于默认手势识别场景；PRIORITY适用于需要确保某个手势优先响应的场景（如优先响应点击而非滑动）；PARALLEL适用于多个手势需要同时独立响应的场景（如同时识别捏合和旋转）。

<!--Device-enum ArkUI_GesturePriority--><!--Device-enum ArkUI_GesturePriority-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| NORMAL = 0 | 正常手势。<br><!--Device-NORMAL = 0--><!--Device-NORMAL = 0-End--> |
| PRIORITY = 1 | 高优先级手势。<br><!--Device-PRIORITY = 1--><!--Device-PRIORITY = 1-End--> |
| PARALLEL = 2 | 并发手势。<br><!--Device-PARALLEL = 2--><!--Device-PARALLEL = 2-End--> |

### ArkUI_GroupGestureMode

```c
enum ArkUI_GroupGestureMode
```

**描述：**

定义手势组事件模式。SEQUENTIAL_GROUP适用于需要按步骤依次识别手势的场景（如先长按再滑动）；PARALLEL_GROUP适用于多个手势需要独立同时识别的场景（如同时监听捏合和旋转）； EXCLUSIVE_GROUP适用于多个手势互斥竞争、只需一个成功的场景（如滑动和长按互斥）。

<!--Device-enum ArkUI_GroupGestureMode--><!--Device-enum ArkUI_GroupGestureMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| SEQUENTIAL_GROUP = 0 | 顺序手势模式，按照注册顺序识别手势，直到所有手势识别成功。若有识别失败，后续识别均失败。仅有最后一个手势响应结束事件。<br><!--Device-SEQUENTIAL_GROUP = 0--><!--Device-SEQUENTIAL_GROUP = 0-End--> |
| PARALLEL_GROUP = 1 | 并发手势模式，注册的手势同时识别，直到所有手势识别结束，手势识别互相不影响。<br><!--Device-PARALLEL_GROUP = 1--><!--Device-PARALLEL_GROUP = 1-End--> |
| EXCLUSIVE_GROUP = 2 | 互斥手势模式，注册的手势同时识别，若有一个手势识别成功，则结束手势识别。<br><!--Device-EXCLUSIVE_GROUP = 2--><!--Device-EXCLUSIVE_GROUP = 2-End--> |

### ArkUI_GestureDirection

```c
enum ArkUI_GestureDirection
```

**描述：**

定义滑动手势方向。

<!--Device-enum ArkUI_GestureDirection--><!--Device-enum ArkUI_GestureDirection-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| GESTURE_DIRECTION_ALL = 0b1111 | 所有方向。<br><!--Device-GESTURE_DIRECTION_ALL = 0b1111--><!--Device-GESTURE_DIRECTION_ALL = 0b1111-End--> |
| GESTURE_DIRECTION_HORIZONTAL = 0b0011 | 水平方向。<br><!--Device-GESTURE_DIRECTION_HORIZONTAL = 0b0011--><!--Device-GESTURE_DIRECTION_HORIZONTAL = 0b0011-End--> |
| GESTURE_DIRECTION_VERTICAL = 0b1100 | 竖直方向。<br><!--Device-GESTURE_DIRECTION_VERTICAL = 0b1100--><!--Device-GESTURE_DIRECTION_VERTICAL = 0b1100-End--> |
| GESTURE_DIRECTION_LEFT = 0b0001 | 向左方向。<br><!--Device-GESTURE_DIRECTION_LEFT = 0b0001--><!--Device-GESTURE_DIRECTION_LEFT = 0b0001-End--> |
| GESTURE_DIRECTION_RIGHT = 0b0010 | 向右方向。<br><!--Device-GESTURE_DIRECTION_RIGHT = 0b0010--><!--Device-GESTURE_DIRECTION_RIGHT = 0b0010-End--> |
| GESTURE_DIRECTION_UP = 0b0100 | 向上方向。<br><!--Device-GESTURE_DIRECTION_UP = 0b0100--><!--Device-GESTURE_DIRECTION_UP = 0b0100-End--> |
| GESTURE_DIRECTION_DOWN = 0b1000 | 向下方向。<br><!--Device-GESTURE_DIRECTION_DOWN = 0b1000--><!--Device-GESTURE_DIRECTION_DOWN = 0b1000-End--> |
| GESTURE_DIRECTION_NONE = 0 | 任何方向都不触发手势事件。<br><!--Device-GESTURE_DIRECTION_NONE = 0--><!--Device-GESTURE_DIRECTION_NONE = 0-End--> |

### ArkUI_GestureMask

```c
enum ArkUI_GestureMask
```

**描述：**

定义手势屏蔽模式。NORMAL_GESTURE_MASK适用于默认场景，子组件手势按正常顺序识别；IGNORE_INTERNAL_GESTURE_MASK适用于父组件需要独占手势控制的场景（ 如全屏滑动时屏蔽子组件的手势干扰），会屏蔽子组件包括系统内置的手势。

<!--Device-enum ArkUI_GestureMask--><!--Device-enum ArkUI_GestureMask-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| NORMAL_GESTURE_MASK = 0 | 不屏蔽子组件的手势，按照默认手势识别顺序进行识别。<br><!--Device-NORMAL_GESTURE_MASK = 0--><!--Device-NORMAL_GESTURE_MASK = 0-End--> |
| IGNORE_INTERNAL_GESTURE_MASK | 屏蔽子组件的手势，包括子组件上系统内置的手势。<br><!--Device-IGNORE_INTERNAL_GESTURE_MASK--><!--Device-IGNORE_INTERNAL_GESTURE_MASK-End--> |

### ArkUI_GestureRecognizerType

```c
enum ArkUI_GestureRecognizerType
```

**描述：**

定义手势类型。

<!--Device-enum ArkUI_GestureRecognizerType--><!--Device-enum ArkUI_GestureRecognizerType-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| TAP_GESTURE = 0 | 敲击手势。<br><!--Device-TAP_GESTURE = 0--><!--Device-TAP_GESTURE = 0-End--> |
| LONG_PRESS_GESTURE | 长按手势。<br><!--Device-LONG_PRESS_GESTURE--><!--Device-LONG_PRESS_GESTURE-End--> |
| PAN_GESTURE | 滑动手势。<br><!--Device-PAN_GESTURE--><!--Device-PAN_GESTURE-End--> |
| PINCH_GESTURE | 捏合手势。<br><!--Device-PINCH_GESTURE--><!--Device-PINCH_GESTURE-End--> |
| ROTATION_GESTURE | 旋转手势。<br><!--Device-ROTATION_GESTURE--><!--Device-ROTATION_GESTURE-End--> |
| SWIPE_GESTURE | 快滑手势。<br><!--Device-SWIPE_GESTURE--><!--Device-SWIPE_GESTURE-End--> |
| GROUP_GESTURE | 手势组合。<br><!--Device-GROUP_GESTURE--><!--Device-GROUP_GESTURE-End--> |
| CLICK_GESTURE | 通过onClick注册的点击手势。<br>**起始版本：** 20<br><!--Device-CLICK_GESTURE--><!--Device-CLICK_GESTURE-End--> |
| DRAG_DROP | 用于拖放的拖拽手势。<br>**起始版本：** 20<br><!--Device-DRAG_DROP--><!--Device-DRAG_DROP-End--> |

### ArkUI_GestureInterruptResult

```c
enum ArkUI_GestureInterruptResult
```

**描述：**

定义手势打断结果。

<!--Device-enum ArkUI_GestureInterruptResult--><!--Device-enum ArkUI_GestureInterruptResult-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| GESTURE_INTERRUPT_RESULT_CONTINUE = 0 | 手势继续。<br><!--Device-GESTURE_INTERRUPT_RESULT_CONTINUE = 0--><!--Device-GESTURE_INTERRUPT_RESULT_CONTINUE = 0-End--> |
| GESTURE_INTERRUPT_RESULT_REJECT | 手势打断。<br><!--Device-GESTURE_INTERRUPT_RESULT_REJECT--><!--Device-GESTURE_INTERRUPT_RESULT_REJECT-End--> |

### ArkUI_GestureRecognizerState

```c
enum ArkUI_GestureRecognizerState
```

**描述：**

定义手势识别器状态。

<!--Device-enum ArkUI_GestureRecognizerState--><!--Device-enum ArkUI_GestureRecognizerState-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_GESTURE_RECOGNIZER_STATE_READY = 0 | 准备状态。<br><!--Device-ARKUI_GESTURE_RECOGNIZER_STATE_READY = 0--><!--Device-ARKUI_GESTURE_RECOGNIZER_STATE_READY = 0-End--> |
| ARKUI_GESTURE_RECOGNIZER_STATE_DETECTING = 1 | 检测状态。<br><!--Device-ARKUI_GESTURE_RECOGNIZER_STATE_DETECTING = 1--><!--Device-ARKUI_GESTURE_RECOGNIZER_STATE_DETECTING = 1-End--> |
| ARKUI_GESTURE_RECOGNIZER_STATE_PENDING = 2 | 等待状态。<br><!--Device-ARKUI_GESTURE_RECOGNIZER_STATE_PENDING = 2--><!--Device-ARKUI_GESTURE_RECOGNIZER_STATE_PENDING = 2-End--> |
| ARKUI_GESTURE_RECOGNIZER_STATE_BLOCKED = 3 | 阻塞状态。<br><!--Device-ARKUI_GESTURE_RECOGNIZER_STATE_BLOCKED = 3--><!--Device-ARKUI_GESTURE_RECOGNIZER_STATE_BLOCKED = 3-End--> |
| ARKUI_GESTURE_RECOGNIZER_STATE_SUCCESSFUL = 4 | 成功状态。<br><!--Device-ARKUI_GESTURE_RECOGNIZER_STATE_SUCCESSFUL = 4--><!--Device-ARKUI_GESTURE_RECOGNIZER_STATE_SUCCESSFUL = 4-End--> |
| ARKUI_GESTURE_RECOGNIZER_STATE_FAILED = 5 | 失败状态。<br><!--Device-ARKUI_GESTURE_RECOGNIZER_STATE_FAILED = 5--><!--Device-ARKUI_GESTURE_RECOGNIZER_STATE_FAILED = 5-End--> |

### OH_ArkUI_GestureCollectIntervention

```c
enum OH_ArkUI_GestureCollectIntervention
```

**描述：**

定义手势和事件收集的干预操作类型。

<!--Device-enum OH_ArkUI_GestureCollectIntervention--><!--Device-enum OH_ArkUI_GestureCollectIntervention-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.0.0

| 枚举项 | 描述 |
| -- | -- |
| OH_ARKUI_GESTURE_COLLECT_INTERVENTION_CONTINUE = 0 | 继续正常的手势和事件收集流程。不进行任何干预。<br>**起始版本：** 26.0.0<br><!--Device-OH_ARKUI_GESTURE_COLLECT_INTERVENTION_CONTINUE = 0--><!--Device-OH_ARKUI_GESTURE_COLLECT_INTERVENTION_CONTINUE = 0-End--> |
| OH_ARKUI_GESTURE_COLLECT_INTERVENTION_DISCARD_LOWER = 1 | 丢弃所有待收集的低优先级手势和事件。 <br>丢弃的部分包括左侧兄弟节点以及祖先节点（父节点及以上）的手势。 <br>仅保留当前节点和更高优先级节点中已收集的手势。<br>**起始版本：** 26.0.0<br><!--Device-OH_ARKUI_GESTURE_COLLECT_INTERVENTION_DISCARD_LOWER = 1--><!--Device-OH_ARKUI_GESTURE_COLLECT_INTERVENTION_DISCARD_LOWER = 1-End--> |
| OH_ARKUI_GESTURE_COLLECT_INTERVENTION_DISCARD_HIGHER = 2 | 丢弃已经收集到的高优先级手势和事件。 <br>会丢弃已收集的右侧兄弟节点和当前节点上的手势。 <br>将继续处理低优先级手势的收集流程（左侧兄弟节点和祖先节点）。<br>**起始版本：** 26.0.0<br><!--Device-OH_ARKUI_GESTURE_COLLECT_INTERVENTION_DISCARD_HIGHER = 2--><!--Device-OH_ARKUI_GESTURE_COLLECT_INTERVENTION_DISCARD_HIGHER = 2-End--> |
| OH_ARKUI_GESTURE_COLLECT_INTERVENTION_DISCARD_SELF = 3 | 丢弃当前节点自身的手势和事件。 <br>当前节点的手势和事件将从手势树中排除。 <br>兄弟节点（左侧和右侧）以及祖先节点的手势仍会继续收集。<br>**起始版本：** 26.0.0<br><!--Device-OH_ARKUI_GESTURE_COLLECT_INTERVENTION_DISCARD_SELF = 3--><!--Device-OH_ARKUI_GESTURE_COLLECT_INTERVENTION_DISCARD_SELF = 3-End--> |
| OH_ARKUI_GESTURE_COLLECT_INTERVENTION_DISCARD_LOWER_PRIORITY_SIBLINGS = 4 | 丢弃左侧兄弟节点中待收集的手势和事件。 <br>当前节点以及已收集的右侧兄弟节点的手势和事件将被保留。 <br>将继续处理父节点以及祖先节点的收集流程。<br>**起始版本：** 26.0.0<br><!--Device-OH_ARKUI_GESTURE_COLLECT_INTERVENTION_DISCARD_LOWER_PRIORITY_SIBLINGS = 4--><!--Device-OH_ARKUI_GESTURE_COLLECT_INTERVENTION_DISCARD_LOWER_PRIORITY_SIBLINGS = 4-End--> |


## 函数说明

### ArkUI_GestureRecognizerDisposeNotifyCallback()

```c
typedef void (*ArkUI_GestureRecognizerDisposeNotifyCallback)(ArkUI_GestureRecognizer* recognizer, void* userData)
```

**描述：**

定义手势识别器析构通知事件的回调函数类型。

<!--Device-typedef void (*ArkUI_GestureRecognizerDisposeNotifyCallback)(ArkUI_GestureRecognizer* recognizer, void* userData)--><!--Device-typedef void (*ArkUI_GestureRecognizerDisposeNotifyCallback)(ArkUI_GestureRecognizer* recognizer, void* userData)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |
| void\* userData | 用户自定义数据。 |

### OH_ArkUI_GestureInterruptInfo_GetSystemFlag()

```c
bool OH_ArkUI_GestureInterruptInfo_GetSystemFlag(const ArkUI_GestureInterruptInfo* event)
```

**描述：**

判断是否为系统内置手势。

<!--Device-bool OH_ArkUI_GestureInterruptInfo_GetSystemFlag(const ArkUI_GestureInterruptInfo* event)--><!--Device-bool OH_ArkUI_GestureInterruptInfo_GetSystemFlag(const ArkUI_GestureInterruptInfo* event)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureInterruptInfo](capi-arkui-nativemodule-arkui-gestureinterruptinfo.md)\* event | 手势打断回调事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | true: 系统内置手势；<br>false: 非系统内置手势。 |

### OH_ArkUI_GestureInterruptInfo_GetRecognizer()

```c
ArkUI_GestureRecognizer* OH_ArkUI_GestureInterruptInfo_GetRecognizer(const ArkUI_GestureInterruptInfo* event)
```

**描述：**

返回被打断的手势指针。

<!--Device-ArkUI_GestureRecognizer* OH_ArkUI_GestureInterruptInfo_GetRecognizer(const ArkUI_GestureInterruptInfo* event)--><!--Device-ArkUI_GestureRecognizer* OH_ArkUI_GestureInterruptInfo_GetRecognizer(const ArkUI_GestureInterruptInfo* event)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureInterruptInfo](capi-arkui-nativemodule-arkui-gestureinterruptinfo.md)\* event | 手势打断回调事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_GestureRecognizer\*](capi-arkui-nativemodule-arkui-gesturerecognizer.md) | 被打断的手势指针。 |

### OH_ArkUI_GestureInterruptInfo_GetGestureEvent()

```c
ArkUI_GestureEvent* OH_ArkUI_GestureInterruptInfo_GetGestureEvent(const ArkUI_GestureInterruptInfo* event)
```

**描述：**

返回打断的手势事件数据。

<!--Device-ArkUI_GestureEvent* OH_ArkUI_GestureInterruptInfo_GetGestureEvent(const ArkUI_GestureInterruptInfo* event)--><!--Device-ArkUI_GestureEvent* OH_ArkUI_GestureInterruptInfo_GetGestureEvent(const ArkUI_GestureInterruptInfo* event)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureInterruptInfo](capi-arkui-nativemodule-arkui-gestureinterruptinfo.md)\* event | 手势打断回调事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_GestureEvent\*](capi-arkui-nativemodule-arkui-gestureevent.md) | 打断的手势事件数据。 |

### OH_ArkUI_GestureInterruptInfo_GetSystemRecognizerType()

```c
int32_t OH_ArkUI_GestureInterruptInfo_GetSystemRecognizerType(const ArkUI_GestureInterruptInfo* event)
```

**描述：**

当要触发的是系统内置手势时，使用该方法可返回该系统内置手势的类型。

<!--Device-int32_t OH_ArkUI_GestureInterruptInfo_GetSystemRecognizerType(const ArkUI_GestureInterruptInfo* event)--><!--Device-int32_t OH_ArkUI_GestureInterruptInfo_GetSystemRecognizerType(const ArkUI_GestureInterruptInfo* event)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureInterruptInfo](capi-arkui-nativemodule-arkui-gestureinterruptinfo.md)\* event | 手势打断回调事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 要触发的系统内置手势对应的手势类型，取值由[ArkUI_GestureRecognizerType](capi-native-gesture-h.md#arkui_gesturerecognizertype)定义。如果当前触发的手势不是系统内置手势，则返回-1。 |

### OH_ArkUI_GestureInterruptInfo_GetTouchRecognizers()

```c
int32_t OH_ArkUI_GestureInterruptInfo_GetTouchRecognizers(const ArkUI_GestureInterruptInfo* info, ArkUI_TouchRecognizerHandleArray* recognizers, int32_t* size)
```

**描述：**

从手势打断信息中获取触摸识别器。

<!--Device-int32_t OH_ArkUI_GestureInterruptInfo_GetTouchRecognizers(const ArkUI_GestureInterruptInfo* info, ArkUI_TouchRecognizerHandleArray* recognizers, int32_t* size)--><!--Device-int32_t OH_ArkUI_GestureInterruptInfo_GetTouchRecognizers(const ArkUI_GestureInterruptInfo* info, ArkUI_TouchRecognizerHandleArray* recognizers, int32_t* size)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureInterruptInfo](capi-arkui-nativemodule-arkui-gestureinterruptinfo.md)\* info | 指向手势打断信息的指针。 |
| ArkUI_TouchRecognizerHandleArray\* recognizers | 指向触摸识别器数组的指针。 |
| int32_t\* size | 触摸识别器数组的大小。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>返回 [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 表示成功。<br>返回 [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 表示参数错误。 |

### OH_ArkUI_TouchRecognizer_GetNodeHandle()

```c
ArkUI_NodeHandle OH_ArkUI_TouchRecognizer_GetNodeHandle(const ArkUI_TouchRecognizerHandle recognizer)
```

**描述：**

获取触摸识别器对应的组件句柄。

<!--Device-ArkUI_NodeHandle OH_ArkUI_TouchRecognizer_GetNodeHandle(const ArkUI_TouchRecognizerHandle recognizer)--><!--Device-ArkUI_NodeHandle OH_ArkUI_TouchRecognizer_GetNodeHandle(const ArkUI_TouchRecognizerHandle recognizer)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const ArkUI_TouchRecognizerHandle recognizer | 触摸识别器的句柄。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| ArkUI_NodeHandle | 触摸识别器对应的组件句柄。 |

### OH_ArkUI_TouchRecognizer_CancelTouch()

```c
int32_t OH_ArkUI_TouchRecognizer_CancelTouch(ArkUI_TouchRecognizerHandle recognizer, ArkUI_GestureInterruptInfo* info)
```

**描述：**

在手势打断回调中向指定的触摸识别器发送取消触摸的事件。适用于嵌套滚动等场景中，当父组件需要接管滚动控制时，可通过此接口取消子组件触摸识别器的触摸事件，避免手势冲突。

<!--Device-int32_t OH_ArkUI_TouchRecognizer_CancelTouch(ArkUI_TouchRecognizerHandle recognizer, ArkUI_GestureInterruptInfo* info)--><!--Device-int32_t OH_ArkUI_TouchRecognizer_CancelTouch(ArkUI_TouchRecognizerHandle recognizer, ArkUI_GestureInterruptInfo* info)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_TouchRecognizerHandle recognizer | 触摸识别器的句柄。 |
| [ArkUI_GestureInterruptInfo](capi-arkui-nativemodule-arkui-gestureinterruptinfo.md)\* info | 指向手势打断信息的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>返回 [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>返回 [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 参数错误。 |

### OH_ArkUI_GestureEvent_GetActionType()

```c
ArkUI_GestureEventActionType OH_ArkUI_GestureEvent_GetActionType(const ArkUI_GestureEvent* event)
```

**描述：**

返回手势事件类型。

<!--Device-ArkUI_GestureEventActionType OH_ArkUI_GestureEvent_GetActionType(const ArkUI_GestureEvent* event)--><!--Device-ArkUI_GestureEventActionType OH_ArkUI_GestureEvent_GetActionType(const ArkUI_GestureEvent* event)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureEvent](capi-arkui-nativemodule-arkui-gestureevent.md)\* event | 手势事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_GestureEventActionType](capi-native-gesture-h.md#arkui_gestureeventactiontype) | 手势事件类型。 |

### OH_ArkUI_GestureEvent_GetRawInputEvent()

```c
const ArkUI_UIInputEvent* OH_ArkUI_GestureEvent_GetRawInputEvent(const ArkUI_GestureEvent* event)
```

**描述：**

返回手势的原始输入事件。

<!--Device-const ArkUI_UIInputEvent* OH_ArkUI_GestureEvent_GetRawInputEvent(const ArkUI_GestureEvent* event)--><!--Device-const ArkUI_UIInputEvent* OH_ArkUI_GestureEvent_GetRawInputEvent(const ArkUI_GestureEvent* event)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureEvent](capi-arkui-nativemodule-arkui-gestureevent.md)\* event | 手势事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [const ArkUI_UIInputEvent\*](capi-arkui-eventmodule-arkui-uiinputevent.md) | 手势事件的原始输入事件。 |

### OH_ArkUI_LongPress_GetRepeatCount()

```c
int32_t OH_ArkUI_LongPress_GetRepeatCount(const ArkUI_GestureEvent* event)
```

**描述：**

返回是否为重复触发事件。

<!--Device-int32_t OH_ArkUI_LongPress_GetRepeatCount(const ArkUI_GestureEvent* event)--><!--Device-int32_t OH_ArkUI_LongPress_GetRepeatCount(const ArkUI_GestureEvent* event)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureEvent](capi-arkui-nativemodule-arkui-gestureevent.md)\* event | 手势事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 是否为重复触发事件。1表示为重复触发事件，0表示为非重复触发事件。 |

### OH_ArkUI_PanGesture_GetVelocity()

```c
float OH_ArkUI_PanGesture_GetVelocity(const ArkUI_GestureEvent* event)
```

**描述：**

滑动手势返回手势主方向速度。

<!--Device-float OH_ArkUI_PanGesture_GetVelocity(const ArkUI_GestureEvent* event)--><!--Device-float OH_ArkUI_PanGesture_GetVelocity(const ArkUI_GestureEvent* event)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureEvent](capi-arkui-nativemodule-arkui-gestureevent.md)\* event | 手势事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| float | 当前手势主方向速度，为xy轴方向速度的平方和的算术平方根，单位px/s。 |

### OH_ArkUI_PanGesture_GetVelocityX()

```c
float OH_ArkUI_PanGesture_GetVelocityX(const ArkUI_GestureEvent* event)
```

**描述：**

滑动手势返回当前手势的x轴方向速度。

<!--Device-float OH_ArkUI_PanGesture_GetVelocityX(const ArkUI_GestureEvent* event)--><!--Device-float OH_ArkUI_PanGesture_GetVelocityX(const ArkUI_GestureEvent* event)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureEvent](capi-arkui-nativemodule-arkui-gestureevent.md)\* event | 手势事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| float | 当前手势的x轴方向速度，单位px/s。 |

### OH_ArkUI_PanGesture_GetVelocityY()

```c
float OH_ArkUI_PanGesture_GetVelocityY(const ArkUI_GestureEvent* event)
```

**描述：**

滑动手势返回当前手势的y轴方向速度。

<!--Device-float OH_ArkUI_PanGesture_GetVelocityY(const ArkUI_GestureEvent* event)--><!--Device-float OH_ArkUI_PanGesture_GetVelocityY(const ArkUI_GestureEvent* event)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureEvent](capi-arkui-nativemodule-arkui-gestureevent.md)\* event | 手势事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| float | 当前手势的y轴方向速度，单位px/s。 |

### OH_ArkUI_PanGesture_GetOffsetX()

```c
float OH_ArkUI_PanGesture_GetOffsetX(const ArkUI_GestureEvent* event)
```

**描述：**

滑动手势返回当前手势事件x轴相对偏移量。

<!--Device-float OH_ArkUI_PanGesture_GetOffsetX(const ArkUI_GestureEvent* event)--><!--Device-float OH_ArkUI_PanGesture_GetOffsetX(const ArkUI_GestureEvent* event)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureEvent](capi-arkui-nativemodule-arkui-gestureevent.md)\* event | 手势事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| float | 当前手势事件x轴相对偏移量，单位为px。 |

### OH_ArkUI_PanGesture_GetOffsetY()

```c
float OH_ArkUI_PanGesture_GetOffsetY(const ArkUI_GestureEvent* event)
```

**描述：**

滑动手势返回当前手势事件y轴相对偏移量。

<!--Device-float OH_ArkUI_PanGesture_GetOffsetY(const ArkUI_GestureEvent* event)--><!--Device-float OH_ArkUI_PanGesture_GetOffsetY(const ArkUI_GestureEvent* event)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureEvent](capi-arkui-nativemodule-arkui-gestureevent.md)\* event | 手势事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| float | 当前手势事件y轴相对偏移量，单位为px。 |

### OH_ArkUI_SwipeGesture_GetAngle()

```c
float OH_ArkUI_SwipeGesture_GetAngle(const ArkUI_GestureEvent* event)
```

**描述：**

快滑手势返回当前手势事件角度信息，即手指滑动的瞬时方向与水平正方向的夹角。以水平正方向为基准，滑动方向位于水平正方向顺时针侧时，角度范围为0到180度；位于水平正方向逆时针侧时，角度范围为0到-180度。

<!--Device-float OH_ArkUI_SwipeGesture_GetAngle(const ArkUI_GestureEvent* event)--><!--Device-float OH_ArkUI_SwipeGesture_GetAngle(const ArkUI_GestureEvent* event)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureEvent](capi-arkui-nativemodule-arkui-gestureevent.md)\* event | 手势事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| float | 快滑手势的角度，即手指滑动的瞬时方向与水平正方向的夹角，单位为deg。 |

### OH_ArkUI_SwipeGesture_GetVelocity()

```c
float OH_ArkUI_SwipeGesture_GetVelocity(const ArkUI_GestureEvent* event)
```

**描述：**

快滑手势场景中所有手指滑动平均速度。

<!--Device-float OH_ArkUI_SwipeGesture_GetVelocity(const ArkUI_GestureEvent* event)--><!--Device-float OH_ArkUI_SwipeGesture_GetVelocity(const ArkUI_GestureEvent* event)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureEvent](capi-arkui-nativemodule-arkui-gestureevent.md)\* event | 手势事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| float | 快滑手势速度，即所有手指滑动的平均速度，单位为px/s。 |

### OH_ArkUI_RotationGesture_GetAngle()

```c
float OH_ArkUI_RotationGesture_GetAngle(const ArkUI_GestureEvent* event)
```

**描述：**

旋转手势返回当前手势事件角度信息。

<!--Device-float OH_ArkUI_RotationGesture_GetAngle(const ArkUI_GestureEvent* event)--><!--Device-float OH_ArkUI_RotationGesture_GetAngle(const ArkUI_GestureEvent* event)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureEvent](capi-arkui-nativemodule-arkui-gestureevent.md)\* event | 手势事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| float | 旋转角度。单位为deg。 |

### OH_ArkUI_PinchGesture_GetScale()

```c
float OH_ArkUI_PinchGesture_GetScale(const ArkUI_GestureEvent* event)
```

**描述：**

捏合手势返回当前手势事件缩放信息。

<!--Device-float OH_ArkUI_PinchGesture_GetScale(const ArkUI_GestureEvent* event)--><!--Device-float OH_ArkUI_PinchGesture_GetScale(const ArkUI_GestureEvent* event)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureEvent](capi-arkui-nativemodule-arkui-gestureevent.md)\* event | 手势事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| float | 捏合手势的缩放比例，值大于1表示放大，小于1表示缩小。 |

### OH_ArkUI_PinchGesture_GetCenterX()

```c
float OH_ArkUI_PinchGesture_GetCenterX(const ArkUI_GestureEvent* event)
```

**描述：**

捏合手势中心点相对于当前组件元素左上角x轴坐标。

<!--Device-float OH_ArkUI_PinchGesture_GetCenterX(const ArkUI_GestureEvent* event)--><!--Device-float OH_ArkUI_PinchGesture_GetCenterX(const ArkUI_GestureEvent* event)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureEvent](capi-arkui-nativemodule-arkui-gestureevent.md)\* event | 手势事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| float | 捏合手势中心点相对于当前组件元素左上角x轴坐标，单位为px。 |

### OH_ArkUI_PinchGesture_GetCenterY()

```c
float OH_ArkUI_PinchGesture_GetCenterY(const ArkUI_GestureEvent* event)
```

**描述：**

捏合手势中心点相对于当前组件元素左上角y轴坐标。

<!--Device-float OH_ArkUI_PinchGesture_GetCenterY(const ArkUI_GestureEvent* event)--><!--Device-float OH_ArkUI_PinchGesture_GetCenterY(const ArkUI_GestureEvent* event)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureEvent](capi-arkui-nativemodule-arkui-gestureevent.md)\* event | 手势事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| float | 捏合手势中心点相对于当前组件元素左上角y轴坐标，单位为px。 |

### OH_ArkUI_GestureEvent_GetNode()

```c
ArkUI_NodeHandle OH_ArkUI_GestureEvent_GetNode(const ArkUI_GestureEvent* event)
```

**描述：**

获取绑定该手势的ArkUI组件。

<!--Device-ArkUI_NodeHandle OH_ArkUI_GestureEvent_GetNode(const ArkUI_GestureEvent* event)--><!--Device-ArkUI_NodeHandle OH_ArkUI_GestureEvent_GetNode(const ArkUI_GestureEvent* event)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureEvent](capi-arkui-nativemodule-arkui-gestureevent.md)\* event | 手势事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| ArkUI_NodeHandle | 绑定该手势的ArkUI组件。若返回Null，则表示event是无效值。 |

### OH_ArkUI_GetResponseRecognizersFromInterruptInfo()

```c
int32_t OH_ArkUI_GetResponseRecognizersFromInterruptInfo(const ArkUI_GestureInterruptInfo* event, ArkUI_GestureRecognizerHandleArray* responseChain, int32_t* count)
```

**描述：**

获取手势响应链的信息。

<!--Device-int32_t OH_ArkUI_GetResponseRecognizersFromInterruptInfo(const ArkUI_GestureInterruptInfo* event, ArkUI_GestureRecognizerHandleArray* responseChain, int32_t* count)--><!--Device-int32_t OH_ArkUI_GetResponseRecognizersFromInterruptInfo(const ArkUI_GestureInterruptInfo* event, ArkUI_GestureRecognizerHandleArray* responseChain, int32_t* count)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureInterruptInfo](capi-arkui-nativemodule-arkui-gestureinterruptinfo.md)\* event | 手势打断回调事件。 |
| ArkUI_GestureRecognizerHandleArray\* responseChain | 响应链组件上的手势识别器。 |
| int32_t\* count | 响应链组件上的手势识别器的数量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) - 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) - 参数错误。 |

### OH_ArkUI_SetGestureRecognizerEnabled()

```c
int32_t OH_ArkUI_SetGestureRecognizerEnabled(ArkUI_GestureRecognizer* recognizer, bool enabled)
```

**描述：**

设置手势识别器的使能状态。

<!--Device-int32_t OH_ArkUI_SetGestureRecognizerEnabled(ArkUI_GestureRecognizer* recognizer, bool enabled)--><!--Device-int32_t OH_ArkUI_SetGestureRecognizerEnabled(ArkUI_GestureRecognizer* recognizer, bool enabled)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |
| bool enabled | 使能状态。true表示使能，false表示禁用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) - 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) - 参数错误。 |

### OH_ArkUI_SetGestureRecognizerLimitFingerCount()

```c
int32_t OH_ArkUI_SetGestureRecognizerLimitFingerCount(ArkUI_GestureRecognizer* recognizer, bool limitFingerCount)
```

**描述：**

设置是否严格检查触摸手指数量的标志。实际触摸手指数量不等于设置的手指数量的时候，该手势识别不成功。

<!--Device-int32_t OH_ArkUI_SetGestureRecognizerLimitFingerCount(ArkUI_GestureRecognizer* recognizer, bool limitFingerCount)--><!--Device-int32_t OH_ArkUI_SetGestureRecognizerLimitFingerCount(ArkUI_GestureRecognizer* recognizer, bool limitFingerCount)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |
| bool limitFingerCount | 表示严格检查触摸手指数量的状态。true表示检查手指数量，false表示不检查手指数量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) - 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) - 参数错误。 |

### OH_ArkUI_GetGestureRecognizerEnabled()

```c
bool OH_ArkUI_GetGestureRecognizerEnabled(ArkUI_GestureRecognizer* recognizer)
```

**描述：**

获取手势识别器的使能状态。

<!--Device-bool OH_ArkUI_GetGestureRecognizerEnabled(ArkUI_GestureRecognizer* recognizer)--><!--Device-bool OH_ArkUI_GetGestureRecognizerEnabled(ArkUI_GestureRecognizer* recognizer)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | true - 使能。<br>false - 禁用。 |

### OH_ArkUI_GetGestureRecognizerState()

```c
int32_t OH_ArkUI_GetGestureRecognizerState(ArkUI_GestureRecognizer* recognizer, ArkUI_GestureRecognizerState* state)
```

**描述：**

获取手势识别器的状态。

<!--Device-int32_t OH_ArkUI_GetGestureRecognizerState(ArkUI_GestureRecognizer* recognizer, ArkUI_GestureRecognizerState* state)--><!--Device-int32_t OH_ArkUI_GetGestureRecognizerState(ArkUI_GestureRecognizer* recognizer, ArkUI_GestureRecognizerState* state)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |
| [ArkUI_GestureRecognizerState](capi-native-gesture-h.md#arkui_gesturerecognizerstate)\* state | 手势识别器的状态。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) - 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) - 参数错误。 |

### OH_ArkUI_GetGestureEventTargetInfo()

```c
int32_t OH_ArkUI_GetGestureEventTargetInfo(ArkUI_GestureRecognizer* recognizer, ArkUI_GestureEventTargetInfo** info)
```

**描述：**

获取手势事件目标信息。

<!--Device-int32_t OH_ArkUI_GetGestureEventTargetInfo(ArkUI_GestureRecognizer* recognizer, ArkUI_GestureEventTargetInfo** info)--><!--Device-int32_t OH_ArkUI_GetGestureEventTargetInfo(ArkUI_GestureRecognizer* recognizer, ArkUI_GestureEventTargetInfo** info)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |
| [ArkUI_GestureEventTargetInfo](capi-arkui-nativemodule-arkui-gestureeventtargetinfo.md)\*\* info | 手势事件目标信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) - 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) - 参数错误。 |

### OH_ArkUI_GestureEventTargetInfo_IsScrollBegin()

```c
int32_t OH_ArkUI_GestureEventTargetInfo_IsScrollBegin(ArkUI_GestureEventTargetInfo* info, bool* ret)
```

**描述：**

当前滚动类容器组件是否在顶部。

<!--Device-int32_t OH_ArkUI_GestureEventTargetInfo_IsScrollBegin(ArkUI_GestureEventTargetInfo* info, bool* ret)--><!--Device-int32_t OH_ArkUI_GestureEventTargetInfo_IsScrollBegin(ArkUI_GestureEventTargetInfo* info, bool* ret)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureEventTargetInfo](capi-arkui-nativemodule-arkui-gestureeventtargetinfo.md)\* info | 手势事件目标信息。 |
| bool\* ret | 当前滚动类容器组件是否在顶部。true表示在顶部，false表示不在顶部。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) - 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) - 参数错误。<br>[ARKUI_ERROR_CODE_NON_SCROLLABLE_CONTAINER](capi-error-code-h.md#arkui_errorcode) - 非滚动类容器。 |

### OH_ArkUI_GestureEventTargetInfo_IsScrollEnd()

```c
int32_t OH_ArkUI_GestureEventTargetInfo_IsScrollEnd(ArkUI_GestureEventTargetInfo* info, bool* ret)
```

**描述：**

当前滚动类容器组件是否在底部。

<!--Device-int32_t OH_ArkUI_GestureEventTargetInfo_IsScrollEnd(ArkUI_GestureEventTargetInfo* info, bool* ret)--><!--Device-int32_t OH_ArkUI_GestureEventTargetInfo_IsScrollEnd(ArkUI_GestureEventTargetInfo* info, bool* ret)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureEventTargetInfo](capi-arkui-nativemodule-arkui-gestureeventtargetinfo.md)\* info | 手势事件目标信息。 |
| bool\* ret | 当前滚动类容器组件是否在底部。true表示在底部，false表示不在底部。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) - 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) - 参数错误。<br>[ARKUI_ERROR_CODE_NON_SCROLLABLE_CONTAINER](capi-error-code-h.md#arkui_errorcode) - 非滚动类容器。 |

### OH_ArkUI_GetPanGestureDirectionMask()

```c
int32_t OH_ArkUI_GetPanGestureDirectionMask(ArkUI_GestureRecognizer* recognizer, ArkUI_GestureDirectionMask* directionMask)
```

**描述：**

获取滑动手势的滑动方向。建议优先使用OH_ArkUI_GetGestureParam_DirectMask（API version 18），该接口为统一参数查询接口； OH_ArkUI_GetPanGestureDirectionMask为早期接口（API version 12），功能与OH_ArkUI_GetGestureParam_DirectMask相同。

<!--Device-int32_t OH_ArkUI_GetPanGestureDirectionMask(ArkUI_GestureRecognizer* recognizer, ArkUI_GestureDirectionMask* directionMask)--><!--Device-int32_t OH_ArkUI_GetPanGestureDirectionMask(ArkUI_GestureRecognizer* recognizer, ArkUI_GestureDirectionMask* directionMask)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |
| ArkUI_GestureDirectionMask\* directionMask | 滑动手势的滑动方向。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) - 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) - 参数错误。 |

### OH_ArkUI_IsBuiltInGesture()

```c
bool OH_ArkUI_IsBuiltInGesture(ArkUI_GestureRecognizer* recognizer)
```

**描述：**

当前手势是否为系统内置手势。

<!--Device-bool OH_ArkUI_IsBuiltInGesture(ArkUI_GestureRecognizer* recognizer)--><!--Device-bool OH_ArkUI_IsBuiltInGesture(ArkUI_GestureRecognizer* recognizer)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | true - 是系统内置手势。<br>false - 不是系统内置手势。 |

### OH_ArkUI_GetGestureTag()

```c
int32_t OH_ArkUI_GetGestureTag(ArkUI_GestureRecognizer* recognizer, char* buffer, int32_t bufferSize, int32_t* result)
```

**描述：**

获取手势识别器的标记。

<!--Device-int32_t OH_ArkUI_GetGestureTag(ArkUI_GestureRecognizer* recognizer, char* buffer, int32_t bufferSize, int32_t* result)--><!--Device-int32_t OH_ArkUI_GetGestureTag(ArkUI_GestureRecognizer* recognizer, char* buffer, int32_t bufferSize, int32_t* result)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |
| char\* buffer | 存储区。 |
| int32_t bufferSize | buffer缓冲区的大小，用于限制可写入的手势识别器标记字符串长度。 |
| int32_t\* result | 拷贝的字符串长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) - 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) - 参数错误。<br>[ARKUI_ERROR_CODE_BUFFER_SIZE_NOT_ENOUGH](capi-error-code-h.md#arkui_errorcode) - 存储区大小不足。 |

### OH_ArkUI_GetGestureBindNodeId()

```c
int32_t OH_ArkUI_GetGestureBindNodeId(ArkUI_GestureRecognizer* recognizer, char* nodeId, int32_t size, int32_t* result)
```

**描述：**

获取手势识别器绑定的组件的ID（字符串形式，即开发者在ArkUI组件上设置的nodeId属性值）。如需获取系统自动分配的整数形式唯一标识，请使用OH_ArkUI_GetGestureBindNodeUniqueId。

<!--Device-int32_t OH_ArkUI_GetGestureBindNodeId(ArkUI_GestureRecognizer* recognizer, char* nodeId, int32_t size, int32_t* result)--><!--Device-int32_t OH_ArkUI_GetGestureBindNodeId(ArkUI_GestureRecognizer* recognizer, char* nodeId, int32_t size, int32_t* result)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |
| char\* nodeId | 组件的ID。 |
| int32_t size | nodeId缓冲区的大小，用于限制可写入的组件ID字符串长度。 |
| int32_t\* result | 拷贝的字符串长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) - 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) - 参数错误。<br>[ARKUI_ERROR_CODE_BUFFER_SIZE_NOT_ENOUGH](capi-error-code-h.md#arkui_errorcode) - 存储区大小不足。 |

### OH_ArkUI_IsGestureRecognizerValid()

```c
bool OH_ArkUI_IsGestureRecognizerValid(ArkUI_GestureRecognizer* recognizer)
```

**描述：**

当前手势识别器是否有效。

<!--Device-bool OH_ArkUI_IsGestureRecognizerValid(ArkUI_GestureRecognizer* recognizer)--><!--Device-bool OH_ArkUI_IsGestureRecognizerValid(ArkUI_GestureRecognizer* recognizer)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | true - 手势识别器有效。<br>false - 手势识别器无效。 |

### OH_ArkUI_ParallelInnerGestureEvent_GetUserData()

```c
void* OH_ArkUI_ParallelInnerGestureEvent_GetUserData(ArkUI_ParallelInnerGestureEvent* event)
```

**描述：**

获取并行内置手势事件中的用户自定义数据。

<!--Device-void* OH_ArkUI_ParallelInnerGestureEvent_GetUserData(ArkUI_ParallelInnerGestureEvent* event)--><!--Device-void* OH_ArkUI_ParallelInnerGestureEvent_GetUserData(ArkUI_ParallelInnerGestureEvent* event)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_ParallelInnerGestureEvent](capi-arkui-nativemodule-arkui-parallelinnergestureevent.md)\* event | 并行内置手势事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| void\* | 用户自定义数据的指针。 |

### OH_ArkUI_ParallelInnerGestureEvent_GetCurrentRecognizer()

```c
ArkUI_GestureRecognizer* OH_ArkUI_ParallelInnerGestureEvent_GetCurrentRecognizer(ArkUI_ParallelInnerGestureEvent* event)
```

**描述：**

获取并行内置手势事件中的当前手势识别器。

<!--Device-ArkUI_GestureRecognizer* OH_ArkUI_ParallelInnerGestureEvent_GetCurrentRecognizer(ArkUI_ParallelInnerGestureEvent* event)--><!--Device-ArkUI_GestureRecognizer* OH_ArkUI_ParallelInnerGestureEvent_GetCurrentRecognizer(ArkUI_ParallelInnerGestureEvent* event)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_ParallelInnerGestureEvent](capi-arkui-nativemodule-arkui-parallelinnergestureevent.md)\* event | 并行内置手势事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_GestureRecognizer\*](capi-arkui-nativemodule-arkui-gesturerecognizer.md) | 当前手势识别器的指针。 |

### OH_ArkUI_ParallelInnerGestureEvent_GetConflictRecognizers()

```c
int32_t OH_ArkUI_ParallelInnerGestureEvent_GetConflictRecognizers(ArkUI_ParallelInnerGestureEvent* event, ArkUI_GestureRecognizerHandleArray* array, int32_t* size)
```

**描述：**

获取并行内置手势事件中的冲突的手势识别器。

<!--Device-int32_t OH_ArkUI_ParallelInnerGestureEvent_GetConflictRecognizers(ArkUI_ParallelInnerGestureEvent* event, ArkUI_GestureRecognizerHandleArray* array, int32_t* size)--><!--Device-int32_t OH_ArkUI_ParallelInnerGestureEvent_GetConflictRecognizers(ArkUI_ParallelInnerGestureEvent* event, ArkUI_GestureRecognizerHandleArray* array, int32_t* size)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_ParallelInnerGestureEvent](capi-arkui-nativemodule-arkui-parallelinnergestureevent.md)\* event | 并行内置手势事件。 |
| ArkUI_GestureRecognizerHandleArray\* array | 冲突的手势识别器数组。 |
| int32_t\* size | 冲突的手势识别器数组的大小。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) - 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) - 参数错误。 |

### OH_ArkUI_SetArkUIGestureRecognizerDisposeNotify()

```c
int32_t OH_ArkUI_SetArkUIGestureRecognizerDisposeNotify(ArkUI_GestureRecognizer* recognizer, ArkUI_GestureRecognizerDisposeNotifyCallback callback, void* userData)
```

**描述：**

设置手势识别器对象析构通知回调函数。

<!--Device-int32_t OH_ArkUI_SetArkUIGestureRecognizerDisposeNotify(ArkUI_GestureRecognizer* recognizer, ArkUI_GestureRecognizerDisposeNotifyCallback callback, void* userData)--><!--Device-int32_t OH_ArkUI_SetArkUIGestureRecognizerDisposeNotify(ArkUI_GestureRecognizer* recognizer, ArkUI_GestureRecognizerDisposeNotifyCallback callback, void* userData)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |
| [ArkUI_GestureRecognizerDisposeNotifyCallback](capi-native-gesture-h.md#arkui_gesturerecognizerdisposenotifycallback) callback | 手势识别器对象析构通知回调函数。 |
| void\* userData | 用户自定义数据，会在手势识别器对象析构通知回调callback中透传给调用方。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) - 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) - 参数错误。 |

### OH_ArkUI_GetGestureParam_DirectMask()

```c
int32_t OH_ArkUI_GetGestureParam_DirectMask(ArkUI_GestureRecognizer* recognizer, ArkUI_GestureDirectionMask* directMask)
```

**描述：**

获取手势识别器的滑动方向。

<!--Device-int32_t OH_ArkUI_GetGestureParam_DirectMask(ArkUI_GestureRecognizer* recognizer, ArkUI_GestureDirectionMask* directMask)--><!--Device-int32_t OH_ArkUI_GetGestureParam_DirectMask(ArkUI_GestureRecognizer* recognizer, ArkUI_GestureDirectionMask* directMask)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |
| ArkUI_GestureDirectionMask\* directMask | 手势识别器的滑动方向。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 参数错误。 |

### OH_ArkUI_GetGestureParam_FingerCount()

```c
int32_t OH_ArkUI_GetGestureParam_FingerCount(ArkUI_GestureRecognizer* recognizer, int* finger)
```

**描述：**

获取手势识别器的手指数。

<!--Device-int32_t OH_ArkUI_GetGestureParam_FingerCount(ArkUI_GestureRecognizer* recognizer, int* finger)--><!--Device-int32_t OH_ArkUI_GetGestureParam_FingerCount(ArkUI_GestureRecognizer* recognizer, int* finger)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |
| int\* finger | 手势识别器的手指数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 参数错误。 |

### OH_ArkUI_GetGestureParam_limitFingerCount()

```c
int32_t OH_ArkUI_GetGestureParam_limitFingerCount(ArkUI_GestureRecognizer* recognizer, bool* isLimited)
```

**描述：**

获取手势识别器是否有手指数限制。

<!--Device-int32_t OH_ArkUI_GetGestureParam_limitFingerCount(ArkUI_GestureRecognizer* recognizer, bool* isLimited)--><!--Device-int32_t OH_ArkUI_GetGestureParam_limitFingerCount(ArkUI_GestureRecognizer* recognizer, bool* isLimited)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |
| bool\* isLimited | 手势识别器是否有手指数限制。true表示有手指数限制，false表示没有手指数限制。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 参数错误。 |

### OH_ArkUI_GetGestureParam_repeat()

```c
int32_t OH_ArkUI_GetGestureParam_repeat(ArkUI_GestureRecognizer* recognizer, bool* isRepeat)
```

**描述：**

获取手势识别器是否连续触发事件回调。

<!--Device-int32_t OH_ArkUI_GetGestureParam_repeat(ArkUI_GestureRecognizer* recognizer, bool* isRepeat)--><!--Device-int32_t OH_ArkUI_GetGestureParam_repeat(ArkUI_GestureRecognizer* recognizer, bool* isRepeat)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |
| bool\* isRepeat | 手势识别器是否连续触发事件回调。true表示连续触发，false表示不连续触发。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_RECOGNIZER_TYPE_NOT_SUPPORTED](capi-error-code-h.md#arkui_errorcode) 不支持手势识别器类型。 |

### OH_ArkUI_GetGestureParam_distance()

```c
int32_t OH_ArkUI_GetGestureParam_distance(ArkUI_GestureRecognizer* recognizer, double* distance)
```

**描述：**

获取手势识别器的手指允许的移动距离范围。

<!--Device-int32_t OH_ArkUI_GetGestureParam_distance(ArkUI_GestureRecognizer* recognizer, double* distance)--><!--Device-int32_t OH_ArkUI_GetGestureParam_distance(ArkUI_GestureRecognizer* recognizer, double* distance)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |
| double\* distance | 手势识别器的手指允许的移动距离范围。单位为px。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_RECOGNIZER_TYPE_NOT_SUPPORTED](capi-error-code-h.md#arkui_errorcode) 不支持手势识别器类型。 |

### OH_ArkUI_GetGestureParam_speed()

```c
int32_t OH_ArkUI_GetGestureParam_speed(ArkUI_GestureRecognizer* recognizer, double* speed)
```

**描述：**

获取手势识别器的识别滑动的最小速度。

<!--Device-int32_t OH_ArkUI_GetGestureParam_speed(ArkUI_GestureRecognizer* recognizer, double* speed)--><!--Device-int32_t OH_ArkUI_GetGestureParam_speed(ArkUI_GestureRecognizer* recognizer, double* speed)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |
| double\* speed | 手势识别器的识别滑动的最小速度。单位为px/s。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_RECOGNIZER_TYPE_NOT_SUPPORTED](capi-error-code-h.md#arkui_errorcode) 不支持手势识别器类型。 |

### OH_ArkUI_GetGestureParam_duration()

```c
int32_t OH_ArkUI_GetGestureParam_duration(ArkUI_GestureRecognizer* recognizer, int* duration)
```

**描述：**

获取手势识别器的触发长按的最短时间。

<!--Device-int32_t OH_ArkUI_GetGestureParam_duration(ArkUI_GestureRecognizer* recognizer, int* duration)--><!--Device-int32_t OH_ArkUI_GetGestureParam_duration(ArkUI_GestureRecognizer* recognizer, int* duration)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |
| int\* duration | 手势识别器的触发长按的最短时间。单位为ms。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_RECOGNIZER_TYPE_NOT_SUPPORTED](capi-error-code-h.md#arkui_errorcode) 不支持手势识别器类型。 |

### OH_ArkUI_GetGestureParam_angle()

```c
int32_t OH_ArkUI_GetGestureParam_angle(ArkUI_GestureRecognizer* recognizer, double* angle)
```

**描述：**

获取手势识别器的旋转手势的最小改变度数。

<!--Device-int32_t OH_ArkUI_GetGestureParam_angle(ArkUI_GestureRecognizer* recognizer, double* angle)--><!--Device-int32_t OH_ArkUI_GetGestureParam_angle(ArkUI_GestureRecognizer* recognizer, double* angle)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |
| double\* angle | 手势识别器的旋转手势的最小改变度数。单位为deg。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_RECOGNIZER_TYPE_NOT_SUPPORTED](capi-error-code-h.md#arkui_errorcode) 不支持手势识别器类型。 |

### OH_ArkUI_GetGestureParam_distanceThreshold()

```c
int32_t OH_ArkUI_GetGestureParam_distanceThreshold(ArkUI_GestureRecognizer* recognizer, double* distanceThreshold)
```

**描述：**

获取手势识别器的手势移动阈值。

<!--Device-int32_t OH_ArkUI_GetGestureParam_distanceThreshold(ArkUI_GestureRecognizer* recognizer, double* distanceThreshold)--><!--Device-int32_t OH_ArkUI_GetGestureParam_distanceThreshold(ArkUI_GestureRecognizer* recognizer, double* distanceThreshold)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |
| double\* distanceThreshold | Movement threshold. |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_RECOGNIZER_TYPE_NOT_SUPPORTED](capi-error-code-h.md#arkui_errorcode) 不支持手势识别器类型。 |

### OH_ArkUI_LongPressGesture_GetAllowableMovement()

```c
ArkUI_ErrorCode OH_ArkUI_LongPressGesture_GetAllowableMovement(ArkUI_GestureRecognizer* recognizer, double* allowableMovement)
```

**描述：**

获取长按手势识别器识别的手势的最大移动距离。

<!--Device-ArkUI_ErrorCode OH_ArkUI_LongPressGesture_GetAllowableMovement(ArkUI_GestureRecognizer* recognizer, double* allowableMovement)--><!--Device-ArkUI_ErrorCode OH_ArkUI_LongPressGesture_GetAllowableMovement(ArkUI_GestureRecognizer* recognizer, double* allowableMovement)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |
| double\* allowableMovement | 指向长按手势识别器识别的手势的最大移动距离的指针，单位为px。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| ArkUI_ErrorCode | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 参数错误。<br>[ARKUI_ERROR_CODE_RECOGNIZER_TYPE_NOT_SUPPORTED](capi-error-code-h.md#arkui_errorcode) 不支持手势识别器类型。 |

### OH_ArkUI_PanGesture_SetDistanceMap()

```c
ArkUI_ErrorCode OH_ArkUI_PanGesture_SetDistanceMap(ArkUI_GestureRecognizer* recognizer, int size, int* toolTypeArray, double* distanceArray)
```

**描述：**

设置手势最小滑动阈值表，用于需要根据不同输入工具类型配置滑动手势识别阈值的场景。

<!--Device-ArkUI_ErrorCode OH_ArkUI_PanGesture_SetDistanceMap(ArkUI_GestureRecognizer* recognizer, int size, int* toolTypeArray, double* distanceArray)--><!--Device-ArkUI_ErrorCode OH_ArkUI_PanGesture_SetDistanceMap(ArkUI_GestureRecognizer* recognizer, int size, int* toolTypeArray, double* distanceArray)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |
| int size | toolTypeArray和distanceArray数组的元素个数，取值需大于0，且需与toolTypeArray和distanceArray的实际元素数一致。 |
| int\* toolTypeArray | 指向输入事件工具类型数组的指针，元素取值为UI_INPUT_EVENT_TOOL_TYPE_XXX；当设置该范围以外的值时，设置不生效。 |
| double\* distanceArray | 指向最小滑动阈值数组的指针，取值范围为(0, +∞)，单位为px。传入0或负数时，设置不生效。distanceArray[i]表示toolTypeArray[i]对应工具类型的最小滑动阈值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| ArkUI_ErrorCode | 错误码。<br>返回 [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>返回 [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 参数错误。<br>返回 [ARKUI_ERROR_CODE_RECOGNIZER_TYPE_NOT_SUPPORTED](capi-error-code-h.md#arkui_errorcode) 不支持手势识别器类型。 |

### OH_ArkUI_PanGesture_GetDistanceByToolType()

```c
ArkUI_ErrorCode OH_ArkUI_PanGesture_GetDistanceByToolType(ArkUI_GestureRecognizer* recognizer, int toolType, double* distance)
```

**描述：**

获取手势识别器的手势移动阈值表。仅支持对通过OH_ArkUI_PanGesture_SetDistanceMap修改过的设备类型的阈值查询。默认滑动阈值可通过查询 [UI_INPUT_EVENT_TOOL_TYPE_UNKNOWN](capi-ui-input-event-h.md#anonymous1)类型获得，其他未设置过的类型不会返回对应的滑动阈值。

<!--Device-ArkUI_ErrorCode OH_ArkUI_PanGesture_GetDistanceByToolType(ArkUI_GestureRecognizer* recognizer, int toolType, double* distance)--><!--Device-ArkUI_ErrorCode OH_ArkUI_PanGesture_GetDistanceByToolType(ArkUI_GestureRecognizer* recognizer, int toolType, double* distance)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |
| int toolType | 输入事件的工具类型，取值为UI_INPUT_EVENT_TOOL_TYPE_XXX。仅支持对通过OH_ArkUI_PanGesture_SetDistanceMap修改过的设备类型及 [UI_INPUT_EVENT_TOOL_TYPE_UNKNOWN](capi-ui-input-event-h.md#anonymous1)类型的阈值查询，其他未设置过的类型不会返回对应阈值。 |
| double\* distance | 手势识别器的手势移动阈值。单位为px。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| ArkUI_ErrorCode | 错误码。<br>返回 [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>返回 [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 参数错误。<br>返回 [ARKUI_ERROR_CODE_RECOGNIZER_TYPE_NOT_SUPPORTED](capi-error-code-h.md#arkui_errorcode) 不支持手势识别器类型。 |

### OH_ArkUI_SetTouchTestDoneCallback()

```c
ArkUI_ErrorCode OH_ArkUI_SetTouchTestDoneCallback(ArkUI_NodeHandle node, void* userData, void (*touchTestDone)(ArkUI_GestureEvent* event, ArkUI_GestureRecognizerHandleArray recognizers, int32_t count, void* userData))
```

**描述：**

注册一个在所有手势识别器收集完成后执行的回调函数。当用户开始触摸屏幕时，系统会进行命中测试并根据触摸位置收集手势识别器。随后，在处理任何移动事件之前，组件可以使用此接口确定将参与识别并相互竞争的手势识别器。

<!--Device-ArkUI_ErrorCode OH_ArkUI_SetTouchTestDoneCallback(ArkUI_NodeHandle node, void* userData, void (*touchTestDone)(ArkUI_GestureEvent* event, ArkUI_GestureRecognizerHandleArray recognizers, int32_t count, void* userData))--><!--Device-ArkUI_ErrorCode OH_ArkUI_SetTouchTestDoneCallback(ArkUI_NodeHandle node, void* userData, void (*touchTestDone)(ArkUI_GestureEvent* event, ArkUI_GestureRecognizerHandleArray recognizers, int32_t count, void* userData))-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_NodeHandle node | 需要设置手势收集完成回调的节点句柄。 |
| void\* userData | 用户自定义数据，会在touchTestDone回调中作为userData参数透传给调用方。 |
| void (\*touchTestDone)(ArkUI_GestureEvent\* event, ArkUI_GestureRecognizerHandleArray recognizers, int32_t count, void\* userData) | 手势收集完成的回调函数。 - event: 手势的基本信息。 - recognizers: 手势识别器数组。 - count: 手势识别器个数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| ArkUI_ErrorCode | 错误码。<br>返回 [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>返回 [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 参数错误。 |

### OH_ArkUI_GestureInterrupter_GetUserData()

```c
void* OH_ArkUI_GestureInterrupter_GetUserData(ArkUI_GestureInterruptInfo* event)
```

**描述：**

获取手势中断事件中的用户自定义数据。

<!--Device-void* OH_ArkUI_GestureInterrupter_GetUserData(ArkUI_GestureInterruptInfo* event)--><!--Device-void* OH_ArkUI_GestureInterrupter_GetUserData(ArkUI_GestureInterruptInfo* event)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureInterruptInfo](capi-arkui-nativemodule-arkui-gestureinterruptinfo.md)\* event | 是指向手势中断信息的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| void\* | 返回指向用户自定义数据的指针。 |

### OH_ArkUI_PreventGestureRecognizerBegin()

```c
ArkUI_ErrorCode OH_ArkUI_PreventGestureRecognizerBegin(ArkUI_GestureRecognizer* recognizer)
```

**描述：**

在手指全部抬起前阻止手势识别器参与当前手势识别，适用于需要在手势竞争过程中动态排除指定手势识别器的场景。如果系统已确定该手势识别器的结果（无论成功与否），调用此接口将无效。

<!--Device-ArkUI_ErrorCode OH_ArkUI_PreventGestureRecognizerBegin(ArkUI_GestureRecognizer* recognizer)--><!--Device-ArkUI_ErrorCode OH_ArkUI_PreventGestureRecognizerBegin(ArkUI_GestureRecognizer* recognizer)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| ArkUI_ErrorCode | 错误码。<br>返回 [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>返回 [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 参数错误。 |

### OH_ArkUI_LongPressGesture_SetAllowableMovement()

```c
ArkUI_ErrorCode OH_ArkUI_LongPressGesture_SetAllowableMovement(ArkUI_GestureRecognizer* recognizer, double allowableMovement)
```

**描述：**

设置长按手势识别器识别的手势的最大移动距离。

<!--Device-ArkUI_ErrorCode OH_ArkUI_LongPressGesture_SetAllowableMovement(ArkUI_GestureRecognizer* recognizer, double allowableMovement)--><!--Device-ArkUI_ErrorCode OH_ArkUI_LongPressGesture_SetAllowableMovement(ArkUI_GestureRecognizer* recognizer, double allowableMovement)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势识别器指针。 |
| double allowableMovement | 长按手势识别器识别的手势的最大移动距离。 <br>单位为px。 <br>取值范围：(0, +∞)，设置小于等于0时，按照默认值15处理。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| ArkUI_ErrorCode | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 参数错误。<br>[ARKUI_ERROR_CODE_RECOGNIZER_TYPE_NOT_SUPPORTED](capi-error-code-h.md#arkui_errorcode) 不支持手势识别器类型。 |

### OH_ArkUI_GestureCollectInterceptInfo_GetResponseRecognizers()

```c
ArkUI_ErrorCode OH_ArkUI_GestureCollectInterceptInfo_GetResponseRecognizers(const ArkUI_GestureCollectInterceptInfo* info, ArkUI_GestureRecognizerHandleArray* array, int32_t* size)
```

**描述：**

从手势收集拦截信息中获取手势识别器。

<!--Device-ArkUI_ErrorCode OH_ArkUI_GestureCollectInterceptInfo_GetResponseRecognizers(const ArkUI_GestureCollectInterceptInfo* info, ArkUI_GestureRecognizerHandleArray* array, int32_t* size)--><!--Device-ArkUI_ErrorCode OH_ArkUI_GestureCollectInterceptInfo_GetResponseRecognizers(const ArkUI_GestureCollectInterceptInfo* info, ArkUI_GestureRecognizerHandleArray* array, int32_t* size)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureCollectInterceptInfo](capi-arkui-nativemodule-arkui-gesturecollectinterceptinfo.md)\* info | 表示指向手势收集拦截信息的指针。 |
| ArkUI_GestureRecognizerHandleArray\* array | 表示响应手势识别器数组的指针。 |
| int32_t\* size | 表示响应手势识别器数组的大小。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| ArkUI_ErrorCode | 返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)表示成功。<br>返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)表示发生参数异常。 |

### OH_ArkUI_GestureCollectInterceptInfo_GetTouchRecognizers()

```c
ArkUI_ErrorCode OH_ArkUI_GestureCollectInterceptInfo_GetTouchRecognizers(const ArkUI_GestureCollectInterceptInfo* info, ArkUI_TouchRecognizerHandleArray* recognizers, int32_t* size)
```

**描述：**

从手势收集拦截信息中获取触摸识别器句柄。

<!--Device-ArkUI_ErrorCode OH_ArkUI_GestureCollectInterceptInfo_GetTouchRecognizers(const ArkUI_GestureCollectInterceptInfo* info, ArkUI_TouchRecognizerHandleArray* recognizers, int32_t* size)--><!--Device-ArkUI_ErrorCode OH_ArkUI_GestureCollectInterceptInfo_GetTouchRecognizers(const ArkUI_GestureCollectInterceptInfo* info, ArkUI_TouchRecognizerHandleArray* recognizers, int32_t* size)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureCollectInterceptInfo](capi-arkui-nativemodule-arkui-gesturecollectinterceptinfo.md)\* info | 表示指向手势收集拦截信息的指针。 |
| ArkUI_TouchRecognizerHandleArray\* recognizers | 表示触摸识别器句柄数组的指针。 |
| int32_t\* size | 表示recognizers数组的大小。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| ArkUI_ErrorCode | 返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)表示成功。<br>返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)表示发生参数异常。 |

### OH_ArkUI_GestureCollectInterceptInfo_SetGestureCollectIntervention()

```c
ArkUI_ErrorCode OH_ArkUI_GestureCollectInterceptInfo_SetGestureCollectIntervention(ArkUI_GestureCollectInterceptInfo* info, OH_ArkUI_GestureCollectIntervention intervention)
```

**描述：**

设置手势收集干预模式。

<!--Device-ArkUI_ErrorCode OH_ArkUI_GestureCollectInterceptInfo_SetGestureCollectIntervention(ArkUI_GestureCollectInterceptInfo* info, OH_ArkUI_GestureCollectIntervention intervention)--><!--Device-ArkUI_ErrorCode OH_ArkUI_GestureCollectInterceptInfo_SetGestureCollectIntervention(ArkUI_GestureCollectInterceptInfo* info, OH_ArkUI_GestureCollectIntervention intervention)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureCollectInterceptInfo](capi-arkui-nativemodule-arkui-gesturecollectinterceptinfo.md)\* info | 手势收集拦截信息指针。 |
| [OH_ArkUI_GestureCollectIntervention](capi-native-gesture-h.md#oh_arkui_gesturecollectintervention) intervention | 手势收集干预模式，类型为[OH_ArkUI_GestureCollectIntervention](capi-native-gesture-h.md#oh_arkui_gesturecollectintervention)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| ArkUI_ErrorCode | 如果成功，则返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>参数异常返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_GetGestureBindNodeUniqueId()

```c
ArkUI_ErrorCode OH_ArkUI_GetGestureBindNodeUniqueId(const ArkUI_GestureRecognizer* recognizer, int32_t* uniqueId)
```

**描述：**

获取与手势识别器绑定的组件唯一ID。

<!--Device-ArkUI_ErrorCode OH_ArkUI_GetGestureBindNodeUniqueId(const ArkUI_GestureRecognizer* recognizer, int32_t* uniqueId)--><!--Device-ArkUI_ErrorCode OH_ArkUI_GetGestureBindNodeUniqueId(const ArkUI_GestureRecognizer* recognizer, int32_t* uniqueId)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 表示指向手势识别器的指针。 |
| int32_t\* uniqueId | 表示与手势识别器绑定的组件唯一ID。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| ArkUI_ErrorCode | 返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)表示成功。<br>返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)表示发生参数异常。 |

### OH_ArkUI_TouchRecognizer_IsHostBelongsTo()

```c
bool OH_ArkUI_TouchRecognizer_IsHostBelongsTo(const ArkUI_TouchRecognizerHandle recognizer, int32_t uniqueId)
```

**描述：**

检查当前触摸识别器绑定节点是否为传入组件的后代节点。

<!--Device-bool OH_ArkUI_TouchRecognizer_IsHostBelongsTo(const ArkUI_TouchRecognizerHandle recognizer, int32_t uniqueId)--><!--Device-bool OH_ArkUI_TouchRecognizer_IsHostBelongsTo(const ArkUI_TouchRecognizerHandle recognizer, int32_t uniqueId)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const ArkUI_TouchRecognizerHandle recognizer | 表示触摸识别器句柄。 |
| int32_t uniqueId | 表示组件的唯一ID，可通过[OH_ArkUI_GetGestureBindNodeUniqueId](capi-native-gesture-h.md#oh_arkui_getgesturebindnodeuniqueid)获取。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | 如果当前触摸识别器绑定节点是传入组件的后代，则返回true，否则返回false。 |

### OH_ArkUI_GestureRecognizer_IsHostBelongsTo()

```c
bool OH_ArkUI_GestureRecognizer_IsHostBelongsTo(const ArkUI_GestureRecognizer* recognizer, int32_t uniqueId)
```

**描述：**

检查当前手势识别器绑定节点是否为传入组件的后代节点。

<!--Device-bool OH_ArkUI_GestureRecognizer_IsHostBelongsTo(const ArkUI_GestureRecognizer* recognizer, int32_t uniqueId)--><!--Device-bool OH_ArkUI_GestureRecognizer_IsHostBelongsTo(const ArkUI_GestureRecognizer* recognizer, int32_t uniqueId)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 表示指向手势识别器的指针。 |
| int32_t uniqueId | 表示组件的唯一ID，可通过[OH_ArkUI_GetGestureBindNodeUniqueId](capi-native-gesture-h.md#oh_arkui_getgesturebindnodeuniqueid)获取。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | 如果当前手势绑定节点是传入组件的后代，则返回true，否则返回false。 |


