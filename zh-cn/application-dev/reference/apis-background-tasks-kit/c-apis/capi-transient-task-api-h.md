# transient_task_api.h

## 概述

提供短时任务申请、查询、取消功能。<br> 短时任务允许应用在后台获得有限的时间延长以完成关键操作。 系统为每个应用分配每日配额限制，超时前通过回调通知应用，超时后系统会挂起应用。

**引用文件：** <transient_task/transient_task_api.h>

**库：** libtransient_task.so

**系统能力：** SystemCapability.ResourceSchedule.BackgroundTaskManager.TransientTask

**起始版本：** 13

**相关模块：** [TransientTask](capi-background-tasks-kit-transienttask.md)

## 汇总

### 函数

| 名称 | 描述 |
| -- | -- |
| [int32_t OH_BackgroundTaskManager_RequestSuspendDelay(const char\* reason, TransientTask_Callback callback, TransientTask_DelaySuspendInfo \*info)](#oh_backgroundtaskmanager_requestsuspenddelay) | 申请短时任务。用于在应用进入后台或被挂起时，继续执行一些需要短时间的后台操作，如数据同步、状态保存等场景。 |
| [int32_t OH_BackgroundTaskManager_GetRemainingDelayTime(int32_t requestId, int32_t \*delayTime)](#oh_backgroundtaskmanager_getremainingdelaytime) | 获取本次短时任务的剩余时间。 |
| [int32_t OH_BackgroundTaskManager_CancelSuspendDelay(int32_t requestId)](#oh_backgroundtaskmanager_cancelsuspenddelay) | 取消短时任务。 |
| [int32_t OH_BackgroundTaskManager_GetTransientTaskInfo(TransientTask_TransientTaskInfo \*transientTaskInfo)](#oh_backgroundtaskmanager_gettransienttaskinfo) | 获取所有短时任务信息，如当日剩余总配额等。 |

## 函数说明

### OH_BackgroundTaskManager_RequestSuspendDelay()

```c
int32_t OH_BackgroundTaskManager_RequestSuspendDelay(const char* reason, TransientTask_Callback callback, TransientTask_DelaySuspendInfo *info)
```

**描述：**

申请短时任务。用于在应用进入后台或被挂起时，继续执行一些需要短时间的后台操作，如数据同步、状态保存等场景。

<!--Device-int32_t OH_BackgroundTaskManager_RequestSuspendDelay(const char* reason, TransientTask_Callback callback, TransientTask_DelaySuspendInfo *info)--><!--Device-int32_t OH_BackgroundTaskManager_RequestSuspendDelay(const char* reason, TransientTask_Callback callback, TransientTask_DelaySuspendInfo *info)-End-->

**系统能力：** SystemCapability.ResourceSchedule.BackgroundTaskManager.TransientTask

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const char\* reason | 申请短时任务的原因。 |
| [TransientTask_Callback](capi-transient-task-type-h.md#transienttask_callback) callback | 短时任务即将超时的回调，一般在超时前6秒，通过此回调通知应用。 |
| [TransientTask_DelaySuspendInfo](capi-transienttask-transienttask-delaysuspendinfo.md) \*info | 返回短时任务信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回0，表示申请成功。<br>返回401，表示入参错误。<br>返回9800002，表示Parcel读写操作失败。<br>返回9800003，表示IPC通信失败。<br>返回9800004，表示系统服务失败。<br>返回9900001，表示短时任务客户端信息校验失败。<br>返回9900002，表示短时任务服务端校验失败。<br>错误码的具体信息请参考[TransientTask_ErrorCode](capi-transient-task-type-h.md#transienttask_errorcode)。 |

### OH_BackgroundTaskManager_GetRemainingDelayTime()

```c
int32_t OH_BackgroundTaskManager_GetRemainingDelayTime(int32_t requestId, int32_t *delayTime)
```

**描述：**

获取本次短时任务的剩余时间。

<!--Device-int32_t OH_BackgroundTaskManager_GetRemainingDelayTime(int32_t requestId, int32_t *delayTime)--><!--Device-int32_t OH_BackgroundTaskManager_GetRemainingDelayTime(int32_t requestId, int32_t *delayTime)-End-->

**系统能力：** SystemCapability.ResourceSchedule.BackgroundTaskManager.TransientTask

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t requestId | 短时任务的请求ID。 为[OH_BackgroundTaskManager_RequestSuspendDelay][OH_BackgroundTaskManager_RequestSuspendDelay](capi-transient-task-api-h.md#oh_backgroundtaskmanager_requestsuspenddelay)成功返回的requestId。 |
| int32_t \*delayTime | 短时任务的剩余时间，单位：ms。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回0，表示查询成功。<br>返回401，表示入参错误。<br>返回9800002，表示Parcel读写操作失败。<br>返回9800003，表示IPC通信失败。<br>返回9800004，表示系统服务失败。<br>返回9900001，表示短时任务客户端信息校验失败。<br>返回9900002，表示短时任务服务端校验失败。<br>错误码的具体信息请参考[TransientTask_ErrorCode](capi-transient-task-type-h.md#transienttask_errorcode)。 |

### OH_BackgroundTaskManager_CancelSuspendDelay()

```c
int32_t OH_BackgroundTaskManager_CancelSuspendDelay(int32_t requestId)
```

**描述：**

取消短时任务。

<!--Device-int32_t OH_BackgroundTaskManager_CancelSuspendDelay(int32_t requestId)--><!--Device-int32_t OH_BackgroundTaskManager_CancelSuspendDelay(int32_t requestId)-End-->

**系统能力：** SystemCapability.ResourceSchedule.BackgroundTaskManager.TransientTask

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t requestId | 短时任务的请求ID。 为[OH_BackgroundTaskManager_RequestSuspendDelay][OH_BackgroundTaskManager_RequestSuspendDelay](capi-transient-task-api-h.md#oh_backgroundtaskmanager_requestsuspenddelay)成功返回的requestId。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回0，表示取消成功。<br>返回401，表示入参错误。<br>返回9800002，表示Parcel读写操作失败。<br>返回9800003，表示IPC通信失败。<br>返回9800004，表示系统服务失败。<br>返回9900001，表示短时任务客户端信息校验失败。<br>返回9900002，表示短时任务服务端校验失败。<br>错误码的具体信息请参考[TransientTask_ErrorCode](capi-transient-task-type-h.md#transienttask_errorcode)。 |

### OH_BackgroundTaskManager_GetTransientTaskInfo()

```c
int32_t OH_BackgroundTaskManager_GetTransientTaskInfo(TransientTask_TransientTaskInfo *transientTaskInfo)
```

**描述：**

获取所有短时任务信息，如当日剩余总配额等。

<!--Device-int32_t OH_BackgroundTaskManager_GetTransientTaskInfo(TransientTask_TransientTaskInfo *transientTaskInfo)--><!--Device-int32_t OH_BackgroundTaskManager_GetTransientTaskInfo(TransientTask_TransientTaskInfo *transientTaskInfo)-End-->

**系统能力：** SystemCapability.ResourceSchedule.BackgroundTaskManager.TransientTask

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [TransientTask_TransientTaskInfo](capi-transienttask-transienttask-transienttaskinfo.md) \*transientTaskInfo | 所有短时任务信息， 具体请参考[TransientTask_TransientTaskInfo](capi-transienttask-transienttask-transienttaskinfo.md)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回0，表示获取成功。<br>返回9900001，表示短时任务客户端信息校验失败。<br>返回9900003，表示Parcel读写操作失败。<br>返回9900004，表示系统服务失败。<br>错误码的具体信息请参考[TransientTask_ErrorCode](capi-transient-task-type-h.md#transienttask_errorcode)。 |


