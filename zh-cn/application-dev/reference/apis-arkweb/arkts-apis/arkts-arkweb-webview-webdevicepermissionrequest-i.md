# WebDevicePermissionRequest

```TypeScript
interface WebDevicePermissionRequest
```

表示来自ArkWeb的设备授权。应用可以调用此对象上的方法来提交用户选择结果。

**起始版本：** 26.1.0

<!--Device-webview-interface WebDevicePermissionRequest--><!--Device-webview-interface WebDevicePermissionRequest-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## 导入模块

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## cancel

```TypeScript
cancel(): void
```

取消设备授权。与 select 互斥，只能调用一次。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionRequest-cancel(): void--><!--Device-WebDevicePermissionRequest-cancel(): void-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## getDeviceList

```TypeScript
getDeviceList(): Array<WebDeviceIdentifier>
```

获取可选设备列表。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionRequest-getDeviceList(): Array<WebDeviceIdentifier>--><!--Device-WebDevicePermissionRequest-getDeviceList(): Array<WebDeviceIdentifier>-End-->

**系统能力：** SystemCapability.Web.Webview.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array&lt;[WebDeviceIdentifier](arkts-arkweb-webview-webdeviceidentifier-i.md)&gt; | 可进行授权的设备列表。<br>数组最大长度为256；无设备时返回空数组。 |

## getRequestId

```TypeScript
getRequestId(): string
```

获取用于匹配后续设备列表更新的唯一请求ID。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionRequest-getRequestId(): string--><!--Device-WebDevicePermissionRequest-getRequestId(): string-End-->

**系统能力：** SystemCapability.Web.Webview.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 唯一的请求标识符。<br>最大长度为64。 |

## getRequestInfo

```TypeScript
getRequestInfo(): WebDevicePermissionRequestInfo
```

获取设备授权的基本信息。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionRequest-getRequestInfo(): WebDevicePermissionRequestInfo--><!--Device-WebDevicePermissionRequest-getRequestInfo(): WebDevicePermissionRequestInfo-End-->

**系统能力：** SystemCapability.Web.Webview.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [WebDevicePermissionRequestInfo](arkts-arkweb-webview-webdevicepermissionrequestinfo-i.md) | 设备授权基本信息。 |

## select

```TypeScript
select(device: WebDeviceIdentifier): void
```

选择设备进行授权。与 cancel 互斥，只能调用一次。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionRequest-select(device: WebDeviceIdentifier): void--><!--Device-WebDevicePermissionRequest-select(device: WebDeviceIdentifier): void-End-->

**系统能力：** SystemCapability.Web.Webview.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| device | [WebDeviceIdentifier](arkts-arkweb-webview-webdeviceidentifier-i.md) | 是 | 用户选择的设备。 |
