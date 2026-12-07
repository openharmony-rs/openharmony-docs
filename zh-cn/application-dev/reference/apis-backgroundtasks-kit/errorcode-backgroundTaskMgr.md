# backgroundTaskManager错误码

<!--Kit: Background Tasks Kit-->
<!--Subsystem: ResourceSchedule-->
<!--Owner: @xufu7-->
<!--Designer: @zhouben25-->
<!--Tester: @leetestnady-->
<!--Adviser: @HelloCrease-->

> **说明：**
>
> 以下仅介绍本模块特有错误码，通用错误码请参考[通用错误码说明文档](../errorcode-universal.md)。

## 9800001 内存操作失败

**错误信息**

Memory operation failed.

**错误描述**

内存操作失败。

**可能原因**

1. 系统内存泄漏。
2. 系统内存不足。

**处理步骤**

1. 请检查应用代码是否存在内存泄漏问题，如未释放的对象、循环引用等。
2. 检查应用内存使用情况，释放不必要的内存资源。

## 9800002 Parcel读写操作失败

**错误信息**

Failed to write data into parcel. Possible reasons: 1. Invalid parameters; 2. Failed to apply for memory.

**错误描述**

调用长时任务相关接口时，进程间通信，读写操作失败。

**可能原因**

1. 进程间通信的时候，读取或写入数据对象失败。
2. 读写操作申请内存失败。

   在RPC过程中，发送方可以使用MessageParcel提供的写方法，将待发送的数据以特定格式写入该对象。接收方可以使用MessageParcel提供的读方法从该对象中读取特定格式的数据。

**处理步骤**

系统内部工作异常，请稍候重试，或者重启设备尝试。

## 9800003 IPC通信失败

**错误信息**

Internal transaction failed.

**错误描述**

进程间通信失败。

**可能原因**

IPC通信失败。

**处理步骤**

系统内部工作异常，请稍候重试，或者重启设备尝试。

## 9800004 系统服务失败

**错误信息**

System service operation failed.

**错误描述**

调用长时任务相关接口时，客户端进程请求系统服务时操作失败。

**可能原因**

1. 系统服务还未启动。
2. 系统服务异常。

**处理步骤**

系统服务内部工作异常，请稍候重试，或者重启设备尝试。

## 9800005 长时任务校验失败

**错误信息**

Continuous task verification failed.

**错误描述**

长时任务校验失败。

**可能原因**

1. 应用重复申请长时任务。
2. 应用重复取消长时任务。
3. bgMode无效，应用配置文件属性backgroundModes没有配置任何长时任务类型。
4. API version 20及之前版本，只有PC/2in1设备才能申请长时任务[TASK_KEEPING](./js-apis-resourceschedule-backgroundTaskManager.md#backgroundmode)。
5. 未配置长时任务主类型或者长时任务子类型。
6. 长时任务主类型和长时任务子类型的长度不一致或者类型不匹配。
7. 长时任务主类型或者长时任务子类型未定义。
8. 传入的continuousTaskId参数无效。
9. 数据传输类型不支持通知合并。
10. 长时任务通知不存在，无法合并。
11. 当前长时任务或者被合并的长时任务不支持通知合并。
12. 合并通知的长时任务类型不一致。
13. 应用申请[TASK_KEEPING](./js-apis-resourceschedule-backgroundTaskManager.md#backgroundmode)长时任务时，未申请ACL授权。
14. 长时任务在后台运行期间，待更新的长时任务或指定的更新类型中包含数据传输类型，不支持新增录音、定位或VOIP类型。
15. 在后台申请除播音外新的长时任务类型。
16. 应用申请[MODE_SPECIAL_SCENARIO_PROCESSING](./js-apis-resourceschedule-backgroundTaskManager.md#backgroundtaskmode21)类型的长时任务时，未申请ACL授权。

**处理步骤**

1. 请检查应用代码与日志，确认是否存在重复申请操作，参考：[数量限制](../../task-management/continuous-task.md#约束与限制)。
2. 请检查应用代码与日志，确认是否存在重复取消操作。
3. 请检查应用配置属性backgroundModes是否已配置申请的长时任务类型，是否配置在申请长时任务所属的UIAbility配置项，参考：[声明后台模式类型](../../task-management/continuous-task.md#stage模型)。
4. 请检查应用所在设备类型。
5. 请检查长时任务主类型和子类型是否已配置。
6. 请检查长时任务主类型和子类型的长度是否一致或者类型是否匹配。
7. 请检查长时任务主类型和子类型是否超出范围。
8. 请检查传入的continuousTaskId参数是否有效。
9. 请检查合并通知时，申请的长时任务类型是否包含数据传输类型。
10. 请检查合并通知时，长时任务通知是否存在。
11. 请检查合并通知时，当前长时任务或者被合并的长时任务是否支持合并。
12. 请检查合并通知时，长时任务类型是否一致。
13. 请检查申请[TASK_KEEPING](./js-apis-resourceschedule-backgroundTaskManager.md#backgroundmode)长时任务时，是否申请了[ohos.permission.KEEP_BACKGROUND_RUNNING_SYSTEM](../../security/AccessToken/restricted-permissions.md#ohospermissionkeep_background_running_system)的ACL授权。
14. 更新长时任务时，请检查待更新类型相比原类型是否新增录音、定位或VOIP类型。
15. 请检查除了播音和已经在前台申请过的长时任务类型，是否在后台申请了其他长时任务类型。
16. 请检查申请[MODE_SPECIAL_SCENARIO_PROCESSING](./js-apis-resourceschedule-backgroundTaskManager.md#backgroundtaskmode21)类型的长时任务时，是否申请了[ohos.permission.KEEP_BACKGROUND_RUNNING_SPECIAL_SCENARIO](../../security/AccessToken/restricted-permissions.md#ohospermissionkeep_background_running_special_scenario)或者[ohos.permission.KEEP_BACKGROUND_RUNNING_SYSTEM](../../security/AccessToken/restricted-permissions.md#ohospermissionkeep_background_running_system)的ACL授权。

## 9800006 长时任务通知信息校验失败

**错误信息**

Notification verification failed for a continuous task.

**错误描述**

长时任务发送通知信息校验失败。

**可能原因**

1. 缓存在资源子系统的长时任务通知信息资源加载失败。
2. 通知子系统服务异常。
3. 更新长时任务通知时，长时任务Id、通知进度信息不正确。
4. 更新长时任务通知时，长时任务未包含数据传输类型。
5. 在[updateBackgroundRunning](./js-apis-resourceschedule-backgroundTaskManager.md#backgroundtaskmanagerupdatebackgroundrunning21)接口中使用[ProgressInfo](./js-apis-resourceschedule-backgroundTaskManager.md#progressinfo)属性。

**处理步骤**

1. 请检查系统长时任务资源"ohos.backgroundtaskmgr.resources"是否存在。
2. 系统服务内部工作异常，请稍候重试，或者重启设备尝试。
3. 请检查更新长时任务通知时，长时任务Id、通知进度信息是否正确，重新传入正确的参数。
4. 请检查更新长时任务通知时，长时任务是否包含“数据传输”类型。若未包含，请重新申请或者更新长时任务。
5. 请使用[startBackgroundRunning](./js-apis-resourceschedule-backgroundTaskManager.md#backgroundtaskmanagerstartbackgroundrunning21)接口申请长时任务。

## 9800007 长时任务信息存储失败

**错误信息**

Continuous task storage failed.

**错误描述**

长时任务信息存储失败。

**可能原因**

1. 创建存储任务文件失败。
2. 获取真实文件路径失败。
3. 打开存储任务文件失败。

**处理步骤**

1. 请检查文件/data/service/el1/public/background_task_mgr/running_task。
2. 系统内部工作异常，请稍候重试，或者重启设备尝试。

## 9800008 请求的长时任务不支持此设备类型
 
**错误信息**
 
The requested continuous task is not supported on this device type.
 
**错误描述**
 
请求的长时任务不支持此设备类型。
 
**可能原因**
 
请求的长时任务类型在当前设备不支持。
 
**处理步骤**
 
修改申请的长时任务类型。

## 9900001 短时任务调用方信息校验失败

**错误信息**

Caller information verification failed for a transient task.

**错误描述**

短时任务调用方信息校验失败。

**可能原因**

1. 获取调用方的uid或pid错误，导致校验失败。
2. 获取调用方的bundleName错误，导致校验失败。
3. 取消短时任务时传入的requestId无效，在申请短时任务的列表中找不到对应的requestId。

**处理步骤**

1. 请检查应用uid是否存在。
2. 请检查应用是否申请了短时任务。
3. 系统服务内部工作异常，请稍候重试，或者重启设备尝试。

## 9900002 短时任务校验失败

**错误信息**

Transient task verification failed.

**错误描述**

短时任务校验失败。

**可能原因**

1. 调用[requestSuspendDelay](./js-apis-resourceschedule-backgroundTaskManager.md#backgroundtaskmanagerrequestsuspenddelay)方法传递的callback对象已存在。
2. 调用[cancelSuspendDelay](./js-apis-resourceschedule-backgroundTaskManager.md#backgroundtaskmanagercancelsuspenddelay)方法传递的callback对象不存在。
3. 应用退入后台后5s内允许申请短时任务，超过此时间限制会导致校验失败。
4. 应用申请短时任务数量不能超过3个。
5. 应用申请短时任务每日剩余配额不足。

**处理步骤**

1. 请检查调用[requestSuspendDelay](./js-apis-resourceschedule-backgroundTaskManager.md#backgroundtaskmanagerrequestsuspenddelay)时，是否传递了已存在的callback对象。
2. 请检查调用[cancelSuspendDelay](./js-apis-resourceschedule-backgroundTaskManager.md#backgroundtaskmanagercancelsuspenddelay)时，是否传递了不存在的callback对象。
3. 请检查应用是否在退入后台5s后申请短时任务。
4. 请检查应用申请的短时任务数量是否超过3个。
5. 请检查应用每日短时任务剩余配额是否充足。

## 9900003 Parcel读写操作失败

**错误信息**

Failed to write data into parcel. Possible reasons: 1. Invalid parameters; 2. Failed to apply for memory.

**错误描述**

调用短时任务相关接口时，进程间通信，读写操作失败。

**可能原因**

1. 进程间通信的时候，读取或写入数据对象失败。
2. 读写操作申请内存失败。

   在RPC过程中，发送方可以使用MessageParcel提供的写方法，将待发送的数据以特定格式写入该对象。接收方可以使用MessageParcel提供的读方法从该对象中读取特定格式的数据。

**处理步骤**

系统内部工作异常，请稍候重试，或者重启设备尝试。

## 9900004 系统服务失败

**错误信息**

System service operation failed.

**错误描述**

调用短时任务相关接口时，客户端进程请求系统服务时操作失败。

**可能原因**

1. 系统服务还未启动。
2. 系统服务异常。

**处理步骤**

系统服务内部工作异常，请稍候重试，或者重启设备尝试。
<!--Del-->
## 18700001 资源申请接口信息校验失败

**错误信息**

Caller information verification failed for an energy resource request.

**错误描述**

资源申请接口信息校验失败。

**可能原因**

1. 获取调用方的uid或pid错误。
2. 申请资源的resourceTypes超过上限。

**处理步骤**

1. 请检查应用的uid或pid是否正确。
2. 请检查申请资源的resourceTypes是否超过上限。

## 18700002 Parcel读写操作失败

**错误信息**

Failed to write data into parcel. Possible reasons: 1. Invalid parameters; 2. Failed to apply for memory.

**错误描述**

调用能效资源相关接口时，进程间通信，读写操作失败。

**可能原因**

1. 进程间通信的时候，读取或写入数据对象失败。
2. 读写操作申请内存失败。

   在RPC过程中，发送方可以使用MessageParcel提供的写方法，将待发送的数据以特定格式写入该对象。接收方可以使用MessageParcel提供的读方法从该对象中读取特定格式的数据。

**处理步骤**

系统内部工作异常，请稍候重试，或者重启设备尝试。

## 18700004 系统服务失败

**错误信息**

System service operation failed.

**错误描述**

调用能效资源相关接口时，客户端进程请求能效资源系统服务进程，请求系统服务操作失败。

**可能原因**

1. 系统服务还未启动。
2. 系统服务异常。

**处理步骤**

系统服务内部工作异常，请稍候重试，或者重启设备尝试。
<!--DelEnd-->