# WebDevicePermissionRequestInfo

```TypeScript
interface WebDevicePermissionRequestInfo
```

设备授权的基本信息。

**起始版本：** 26.1.0

<!--Device-webview-interface WebDevicePermissionRequestInfo--><!--Device-webview-interface WebDevicePermissionRequestInfo-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## 导入模块

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## hardwareType

```TypeScript
hardwareType: WebHardwareType
```

设备授权的硬件设备类型。

**类型：** [WebHardwareType](arkts-arkweb-webview-webhardwaretype-e.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionRequestInfo-hardwareType: WebHardwareType--><!--Device-WebDevicePermissionRequestInfo-hardwareType: WebHardwareType-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## incognito

```TypeScript
incognito: boolean
```

设备授权是否来自无痕模式。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionRequestInfo-incognito: boolean--><!--Device-WebDevicePermissionRequestInfo-incognito: boolean-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## origin

```TypeScript
origin: string
```

触发设备授权的顶层网站。须符合 RFC 6454。最大长度为512。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionRequestInfo-origin: string--><!--Device-WebDevicePermissionRequestInfo-origin: string-End-->

**系统能力：** SystemCapability.Web.Webview.Core
