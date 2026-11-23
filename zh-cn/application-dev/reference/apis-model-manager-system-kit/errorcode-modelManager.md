# 模型管理错误码

> **说明：**
>
> - 本模块接口为系统接口，错误码在系统应用调用模型管理接口时产生。接口详情参见[@ohos.data.modelManager (模型管理)(系统接口)](js-apis-modelManager-sys.md)。
> - 通用错误码（201、202、401、801）的详细介绍请参见[通用错误码](../errorcode-universal.md)。
> - 本模块业务错误码由syscap编号、两位功能区段和三位区段内错误码组成，格式为999FFEEE，其中999为syscap编号占位，注册后统一回填。功能区段划分：01-内部错误，02-模型配置错误，03-下载执行错误，04-下载授权错误。
> - 99904002、99904003仅通过[onModelStatusChange](js-apis-modelManager-sys.md#modelmanageronmodelstatuschange)事件回调的errorCode字段送达，不作为Promise拒绝结果抛出。

## 99901001 内部服务错误

**错误信息：**

Internal service error.

**错误描述：**

模型管理服务内部错误，例如服务未初始化或已异常退出。

**可能原因：**

1. 模型管理服务未完成初始化。
2. 模型管理服务进程异常退出或正在重启。
3. 服务内部发生内存分配失败、空指针等异常。

**处理步骤：**

1. 稍后重试。
2. 若持续失败，请收集hilog日志并联系系统团队定位。

## 99901002 模型处理失败

**错误信息：**

Model processing failed.

**错误描述：**

模型处理失败，例如模型下载、校验、解压、复制或安装失败。

**可能原因：**

1. 模型包校验失败或哈希不匹配。
2. 模型包解压或复制失败。
3. 模型安装失败。

**处理步骤：**

1. 检查网络连接和磁盘空间后重试。
2. 若持续失败，请收集hilog日志并联系系统团队定位。

## 99901003 请求超时

**错误信息：**

The request has timed out.

**错误描述：**

请求超时，单次IPC请求等待超过30000 ms。模型下载总时长不受该上限约束。

**可能原因：**

1. 模型管理服务负载过高或响应缓慢。
2. 服务进程正在重启。

**处理步骤：**

1. 稍后重试。

## 99902001 模型不存在

**错误信息：**

The model is not found in the configuration.

**错误描述：**

模型不存在于模型配置中。

**可能原因：**

1. 模型名称填写错误。
2. 模型未在系统模型配置表中登记。

**处理步骤：**

1. 检查模型名称是否正确。

## 99902002 模型未预装

**错误信息：**

The model is not preinstalled.

**错误描述：**

模型为ROM模型，但未随系统预装。

**可能原因：**

1. 当前系统版本未预装该模型。

**处理步骤：**

1. 检查系统版本，或升级系统版本后重试。

## 99902003 模型不支持

**错误信息：**

The model is not supported.

**错误描述：**

模型不在系统预置配置的模型支持范围内。

**可能原因：**

1. 模型名称填写错误。
2. 当前系统版本不支持该模型。

**处理步骤：**

1. 检查模型名称是否正确。
2. 升级系统版本后重试。

## 99902004 无可用新版本

**错误信息：**

No new version is available.

**错误描述：**

模型已是最新版本，不存在可下载的新版本。

**可能原因：**

1. 模型已是最新版本。
2. 服务端未发布新版本。

**处理步骤：**

1. 无需处理；可通过checkModelUpdate接口检查更新。

## 99903001 当前模型状态不允许操作

**错误信息：**

The current model status does not allow the operation.

**错误描述：**

当前模型状态不允许执行该操作，例如对处于READY、UNDOWNLOADED或DOWNLOADING状态的模型恢复下载。

**可能原因：**

1. 模型处于不可执行该操作的状态。

**处理步骤：**

1. 通过getInstallModelInfo查询模型当前状态，待状态允许后重试。

## 99903003 模型正在安装

**错误信息：**

The model is installing.

**错误描述：**

模型正处于拷贝（COPYING）、安装（INSTALLING）或编译（COMPILING）过程中，不允许执行暂停、恢复、取消等操作。

**可能原因：**

1. 模型处于COPYING、INSTALLING或COMPILING状态。

**处理步骤：**

1. 等待模型安装或编译完成后再执行相关操作。

## 99903004 网络不可用

**错误信息：**

The network is unavailable.

**错误描述：**

当前网络异常，无法执行模型下载。

**可能原因：**

1. 设备网络异常或未连接网络。

**处理步骤：**

1. 检查网络连接后重试。

## 99903006 WLAN不可用

**错误信息：**

WLAN is unavailable.

**错误描述：**

仅允许WLAN下载的模型在WLAN不可用时无法下载。

**可能原因：**

1. WLAN未连接或不可用。

**处理步骤：**

1. 连接WLAN后重试。

## 99903007 WLAN自动下载开关关闭

**错误信息：**

The WLAN auto-download switch is turned off.

**错误描述：**

系统WLAN自动下载开关未开启，模型不会自动下载。

**可能原因：**

1. WLAN自动下载开关处于关闭状态。

**处理步骤：**

1. 开启WLAN自动下载开关后重试。

## 99904001 等待下载授权

**错误信息：**

The download is waiting for user authorization.

**错误描述：**

允许蜂窝网络下载的模型未获取用户授权即发起下载，系统同时拉起授权弹窗，授权结果由授权处理方通过downloadWithAuthorization回传。

**可能原因：**

1. 允许蜂窝网络下载的模型未获取用户授权。

**处理步骤：**

1. 等待用户在授权弹窗中操作，授权结果由授权处理方通过downloadWithAuthorization回传。

## 99904002 用户拒绝下载授权

**错误信息：**

The user denies the download authorization.

**错误描述：**

用户拒绝下载授权。该错误码仅在onModelStatusChange事件回调的errorCode字段中送达。用户拒绝后，挂起的下载被取消，模型状态恢复为授权前状态。

**可能原因：**

1. 授权处理方通过downloadWithAuthorization回传DENIED。

**处理步骤：**

1. 无需处理；如需下载可重新发起下载请求。

## 99904003 用户同意下载授权

**错误信息：**

The user agrees the download authorization.

**错误描述：**

用户同意下载授权，属于信息性通知，送达后服务自动触发下载。该错误码仅在onModelStatusChange事件回调的errorCode字段中送达。

**可能原因：**

1. 授权处理方通过downloadWithAuthorization回传AUTHORIZED。

**处理步骤：**

1. 无需处理；可通过onModelStatusChange回调观察后续下载进度。
