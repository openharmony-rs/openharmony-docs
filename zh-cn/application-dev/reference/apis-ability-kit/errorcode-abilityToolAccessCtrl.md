# 安全访问围栏服务错误码

<!--Kit: Ability Kit-->
<!--Subsystem: Security-->
<!--Owner: @gcw_3MIoLA9y-->
<!--Designer: @wkr321_ent-->
<!--Tester: @nacyli-->
<!--Adviser: @zengyawen-->

安全访问围栏服务模块提供了CLI工具执行认证ticket的获取能力，以及应用控制权限的查询与请求能力，适用于需要获取CLI工具执行认证ticket或管控应用控制权限的场景。

> **说明：**
>
> 以下仅介绍本模块特有错误码，通用错误码请参考[通用错误码说明文档](../errorcode-universal.md)。

## 24010000 入参错误

**错误信息**

Invalid Parameter. Error message: messageInfo.

**错误描述**

当入参错误时，将返回该错误码。

**可能原因**

1. CLI命令名称或子命令名称为空。
2. ticketExpireTimeMs超过60秒（60000毫秒）。
3. cliCmdInfos列表为空或长度超过300。
4. appInfo列表为空。
5. bundleName取值非法。
6. context参数无效（仅[requestControlAppPermissionFromUser()](js-apis-abilityToolAccessCtrl.md#abilitytoolaccessctrlrequestcontrolapppermissionfromuser)接口）。
7. callback参数无效（仅[registerControlComponentResultCallback()](js-apis-abilityToolAccessCtrl.md#abilitytoolaccessctrlregistercontrolcomponentresultcallback)接口）。

**处理步骤**

检查入参，修正参数值为有效值，有效值请参考各接口参数说明[@ohos.abilityToolAccessCtrl](js-apis-abilityToolAccessCtrl.md)。

## 24010001 系统服务工作异常

**错误信息**

The service is abnormal.

**错误描述**

当系统服务异常时，将返回该错误码。

**可能原因**

1. IPC通信失败。
2. 工具管理服务无法正常启动。

**处理步骤**

1. 稍后重试。该异常可能由临时性IPC通信失败导致，重试即可恢复。
2. 若问题持续，检查系统日志确认工具管理服务已正常启动。
3. 如服务启动失败，重启设备后重试。

## 24010002 服务内部错误

**错误信息**

Common internal error.

**错误描述**

当安全访问围栏服务内部发生错误（如依赖的系统服务不可用、资源访问失败）时，接口将返回该错误码，表示服务端处理失败，接口调用未成功执行。

**可能原因**

1. 系统内存不足，导致内部上下文对象创建失败。
2. 在服务切换或重启的窗口期调用接口，底层 IPC 链路或依赖的服务尚未就绪。
3. 请求包含的命令对应权限本应用没有配置。

**处理步骤**

1. 确认系统内存充足可用。若内存不足，需关闭不必要的后台进程释放内存后重试。
2. 若错误为偶发，确认调用时机是否处于服务切换或重启窗口期。可间隔1~2秒后重试。
3. 在应用的module.json5的requestPermissions配置缺少权限。

## 24010006 设备处于锁屏状态时不允许执行操作

**错误信息**

The requested operation is not allowed to be executed while the device is locked.

**错误描述**

当设备处于锁屏状态时，请求锁屏下不可执行的操作，将返回该错误码。

**可能原因**

设备处于锁屏状态时，请求了锁屏下不可执行的操作。

**处理步骤**

确认设备处于解锁状态后再发起操作请求。
