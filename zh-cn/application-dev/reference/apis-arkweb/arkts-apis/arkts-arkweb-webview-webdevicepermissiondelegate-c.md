# WebDevicePermissionDelegate

```TypeScript
class WebDevicePermissionDelegate
```

Web设备权限委托类，用于处理 ArkWeb 与应用之间的设备权限交互。委托方法在 UI 线程同步执行，应用须及时应答，请勿执行耗时操作。

**起始版本：** 26.1.0

<!--Device-webview-class WebDevicePermissionDelegate--><!--Device-webview-class WebDevicePermissionDelegate-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## 导入模块

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## onDeviceListUpdate

```TypeScript
onDeviceListUpdate(event: Callback<WebDeviceListUpdateEvent>): void
```

ArkWeb 需要通知设备列表更新时调用。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionDelegate-onDeviceListUpdate(event: Callback<WebDeviceListUpdateEvent>): void--><!--Device-WebDevicePermissionDelegate-onDeviceListUpdate(event: Callback<WebDeviceListUpdateEvent>): void-End-->

**系统能力：** SystemCapability.Web.Webview.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[WebDeviceListUpdateEvent](arkts-arkweb-webview-webdevicelistupdateevent-i.md)&gt; | 是 | 本次设备列表更新事件。 |

## onDevicePermissionRevoke

```TypeScript
onDevicePermissionRevoke(event: Callback<WebDevicePermissionRevokeEvent>): void
```

ArkWeb 需要撤销设备权限时调用。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionDelegate-onDevicePermissionRevoke(event: Callback<WebDevicePermissionRevokeEvent>): void--><!--Device-WebDevicePermissionDelegate-onDevicePermissionRevoke(event: Callback<WebDevicePermissionRevokeEvent>): void-End-->

**系统能力：** SystemCapability.Web.Webview.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[WebDevicePermissionRevokeEvent](arkts-arkweb-webview-webdevicepermissionrevokeevent-i.md)&gt; | 是 | 本次权限撤销事件。 |

## onDeviceSelect

```TypeScript
onDeviceSelect(request: Callback<WebDevicePermissionRequest>): void
```

ArkWeb 请求应用让用户授权设备时调用。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionDelegate-onDeviceSelect(request: Callback<WebDevicePermissionRequest>): void--><!--Device-WebDevicePermissionDelegate-onDeviceSelect(request: Callback<WebDevicePermissionRequest>): void-End-->

**系统能力：** SystemCapability.Web.Webview.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| request | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[WebDevicePermissionRequest](arkts-arkweb-webview-webdevicepermissionrequest-i.md)&gt; | 是 | 本次设备授权。 |

## onQueryDevicePermission

```TypeScript
onQueryDevicePermission(query: Callback<WebDevicePermissionQuery>): void
```

ArkWeb 需要获取完整设备权限配置时调用。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionDelegate-onQueryDevicePermission(query: Callback<WebDevicePermissionQuery>): void--><!--Device-WebDevicePermissionDelegate-onQueryDevicePermission(query: Callback<WebDevicePermissionQuery>): void-End-->

**系统能力：** SystemCapability.Web.Webview.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| query | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[WebDevicePermissionQuery](arkts-arkweb-webview-webdevicepermissionquery-i.md)&gt; | 是 | 本次查询的设备权限配置。 |
