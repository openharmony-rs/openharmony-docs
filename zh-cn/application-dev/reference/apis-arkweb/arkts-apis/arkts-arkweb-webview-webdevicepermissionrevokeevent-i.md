# WebDevicePermissionRevokeEvent

```TypeScript
interface WebDevicePermissionRevokeEvent
```

撤销设备权限时的事件数据。

**起始版本：** 26.1.0

<!--Device-webview-interface WebDevicePermissionRevokeEvent--><!--Device-webview-interface WebDevicePermissionRevokeEvent-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## 导入模块

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## device

```TypeScript
device: WebDeviceIdentifier
```

被撤销权限的设备标识。

**类型：** [WebDeviceIdentifier](arkts-arkweb-webview-webdeviceidentifier-i.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionRevokeEvent-device: WebDeviceIdentifier--><!--Device-WebDevicePermissionRevokeEvent-device: WebDeviceIdentifier-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## hardwareType

```TypeScript
hardwareType: WebHardwareType
```

硬件设备类型。

**类型：** [WebHardwareType](arkts-arkweb-webview-webhardwaretype-e.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionRevokeEvent-hardwareType: WebHardwareType--><!--Device-WebDevicePermissionRevokeEvent-hardwareType: WebHardwareType-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## incognito

```TypeScript
incognito: boolean
```

是否处于无痕模式。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionRevokeEvent-incognito: boolean--><!--Device-WebDevicePermissionRevokeEvent-incognito: boolean-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## origin

```TypeScript
origin: string
```

被撤销权限的网站。最大长度为512。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionRevokeEvent-origin: string--><!--Device-WebDevicePermissionRevokeEvent-origin: string-End-->

**系统能力：** SystemCapability.Web.Webview.Core
