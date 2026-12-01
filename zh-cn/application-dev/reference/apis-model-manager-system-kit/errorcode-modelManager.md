# 模型管理错误码
<!--Kit: Model Manager System Kit-->
<!--Subsystem: DistributedDataManager-->
<!--Owner: @sonder66-->
<!--Designer: @sonder66-->
<!--Tester: @logic42-->
<!--Adviser: @ge-yafang-->


> **说明：**
>
> 以下仅介绍本模块特有错误码，通用错误码请参考[通用错误码说明文档](../errorcode-universal.md)。

## 37001001 内部服务错误

**错误信息**

Internal service error.

**错误描述**

模型管理服务内部错误。

**可能原因**

1. 模型管理服务未完成初始化或服务进程异常退出。
2. 服务进程间通信失败。
3. 其他未归类的内部错误。

**处理步骤**

1. 等待服务完成初始化后重试，若持续失败，重启设备后再次尝试。
2. 稍后重试，若持续失败，重启设备后再次尝试。
3. 收集hilog报错日志并联系技术支持。

## 37001002 模型处理失败

**错误信息**

Model processing failed.

**错误描述**

模型处理失败。

**可能原因**

1. 模型包损坏。
2. 模型包解压、安装或复制失败。

**处理步骤**
1. 重新触发下载或更新，确认模型包完整。
2. 检查设备存储空间与模型配置是否正常。

## 37002001 模型不存在

**错误信息**

Model not found.

**错误描述**

指定的模型未在模型配置中登记。该错误码由查询类接口getInstallModelInfo()[getInstallModelInfo](js-apis-modelManager-sys.md#modelmanagergetinstallmodelinfo)、reportModelUsage()[reportModelUsage](js-apis-modelManager-sys.md#modelmanagerreportmodelusage)、checkModelUpdate()[checkModelUpdate](js-apis-modelManager-sys.md#modelmanagercheckmodelupdate)返回。

**可能原因**

模型名称填写错误。

**处理步骤**

确认模型名称是否正确。

## 37002002 模型未安装

**错误信息**

Model not installed.

**错误描述**

模型未安装在设备上。

**可能原因**

模型尚未安装在设备上。

**处理步骤**

调用downloadModel()[downloadModel](js-apis-modelManager-sys.md#modelmanagerdownloadmodel)下载并安装模型后重试。

## 37002003 模型不支持

**错误信息**

Model not supported.

**错误描述**

当前设备不支持指定的模型。该错误码由下载类接口downloadModel()[downloadModel](js-apis-modelManager-sys.md#modelmanagerdownloadmodel)、pauseDownload()[pauseDownload](js-apis-modelManager-sys.md#modelmanagerpausedownload)、resumeDownload()[resumeDownload](js-apis-modelManager-sys.md#modelmanagerresumedownload)、cancelDownload()[cancelDownload](js-apis-modelManager-sys.md#modelmanagercanceldownload)返回。

**可能原因**

模型名称填写错误。

**处理步骤**

检查模型名称是否正确。

## 37002004 无可用新版本

**错误信息**

No new version available.

**错误描述**

模型已是最新版本，不存在可下载的新版本。

**可能原因**

当前已安装版本与服务端最新版本一致。

**处理步骤**

调用下载接口前，通过checkModelUpdate()[checkModelUpdate](js-apis-modelManager-sys.md#modelmanagercheckmodelupdate)接口检查更新。

## 37003001 当前模型状态不允许操作

**错误信息**

Operation not allowed in current state.

**错误描述**

当前模型状态不允许执行该操作。

**可能原因**

模型处于不可执行该操作的状态。

**处理步骤**

通过getInstallModelInfo()[getInstallModelInfo](js-apis-modelManager-sys.md#modelmanagergetinstallmodelinfo)查询模型当前状态，确认状态后重试。

## 37003002 下载任务不存在

**错误信息**

Download task not found.

**错误描述**

指定的模型下载任务不存在，无法执行下载、暂停、恢复或取消操作。

**可能原因**

1. 下载任务已完成、已取消或尚未创建。
2. 下载引擎重启后任务记录丢失，而模型状态尚未同步。

**处理步骤**

1. 通过getInstallModelInfo()[getInstallModelInfo](js-apis-modelManager-sys.md#modelmanagergetinstallmodelinfo)查询模型状态，确认存在进行中的下载任务后重试。
2. 重新调用downloadModel()[downloadModel](js-apis-modelManager-sys.md#modelmanagerdownloadmodel)创建下载任务。

## 37003003 WLAN自动下载关闭

**错误信息**

WLAN auto download disabled.

**错误描述**

模型要求WLAN自动下载，但对应开关已关闭。

**可能原因**

WLAN自动下载开关处于关闭状态。

**处理步骤**

开启WLAN自动下载开关后重试。

## 37003004 网络不可用

**错误信息**

Network unavailable.

**错误描述**

当前网络异常，无法执行模型下载。

**可能原因**

1. 设备网络异常或未连接网络。
2. 模型配置的下载网络类型与当前网络不匹配。

**处理步骤**

1. 检查网络连接后重试。
2. 切换网络后重试。

## 37003005 磁盘空间不足

**错误信息**

Insufficient disk space.

**错误描述**

设备存储空间不足，无法完成模型下载或解压安装。

**可能原因**

设备可用存储空间不足。

**处理步骤**

清理设备存储空间后重试。

## 37003006 WLAN不可用

**错误信息**

WLAN unavailable.

**错误描述**

模型仅允许WLAN下载，但当前WLAN不可用。

**可能原因**

WLAN未连接或不可用。

**处理步骤**

连接可用的WLAN后重试。

## 37004001 等待用户下载授权

**错误信息**

Waiting for download authorization.

**错误描述**

模型允许蜂窝网络下载但尚未获得用户授权，属于信息性通知。该错误码仅在onModelStatusChange()[onModelStatusChange](js-apis-modelManager-sys.md#modelmanageronmodelstatuschange)事件回调的errorCode字段中送达。

**可能原因**

允许蜂窝网络下载的模型未获取用户授权。

**处理步骤**

无需处理。

## 37004002 用户拒绝下载授权

**错误信息**

The user has denied the download.

**错误描述**

用户拒绝下载授权。该错误码仅在onModelStatusChange()[onModelStatusChange](js-apis-modelManager-sys.md#modelmanageronmodelstatuschange)事件回调的errorCode字段中送达。用户拒绝后，挂起的下载被取消，模型状态恢复为授权前状态。

**可能原因**

用户拒绝下载授权。

**处理步骤**

无需处理。

## 37004003 用户同意下载授权

**错误信息**

The user has authorized the download.

**错误描述**

用户同意下载授权，属于信息性通知，送达后服务自动触发下载。该错误码仅在onModelStatusChange()[onModelStatusChange](js-apis-modelManager-sys.md#modelmanageronmodelstatuschange)事件回调的errorCode字段中送达。

**可能原因**

用户同意下载授权。

**处理步骤**

无需处理。
