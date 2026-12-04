# WebDeviceListUpdateEvent

```TypeScript
interface WebDeviceListUpdateEvent
```

在设备授权显示期间设备列表更新的事件数据。

**起始版本：** 26.1.0

<!--Device-webview-interface WebDeviceListUpdateEvent--><!--Device-webview-interface WebDeviceListUpdateEvent-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## 导入模块

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## action

```TypeScript
action: WebDeviceListUpdateAction
```

更新类型。

**类型：** [WebDeviceListUpdateAction](arkts-arkweb-webview-webdevicelistupdateaction-e.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDeviceListUpdateEvent-action: WebDeviceListUpdateAction--><!--Device-WebDeviceListUpdateEvent-action: WebDeviceListUpdateAction-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## devices

```TypeScript
devices: Array<WebDeviceIdentifier>
```

本次变化的增量设备列表。数组最大长度为256。

**类型：** Array&lt;[WebDeviceIdentifier](arkts-arkweb-webview-webdeviceidentifier-i.md)&gt;

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDeviceListUpdateEvent-devices: Array<WebDeviceIdentifier>--><!--Device-WebDeviceListUpdateEvent-devices: Array<WebDeviceIdentifier>-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## requestId

```TypeScript
requestId: string
```

与设备授权匹配的唯一请求ID。最大长度为64。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDeviceListUpdateEvent-requestId: string--><!--Device-WebDeviceListUpdateEvent-requestId: string-End-->

**系统能力：** SystemCapability.Web.Webview.Core
