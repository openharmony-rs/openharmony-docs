# WebDevicePermissionConfig

```TypeScript
interface WebDevicePermissionConfig
```

单个硬件类型的完整设备权限配置。

**起始版本：** 26.1.0

<!--Device-webview-interface WebDevicePermissionConfig--><!--Device-webview-interface WebDevicePermissionConfig-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## 导入模块

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## guard

```TypeScript
guard: WebDeviceGuardConfig
```

该硬件类型的防护策略配置。

**类型：** [WebDeviceGuardConfig](arkts-arkweb-webview-webdeviceguardconfig-i.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionConfig-guard: WebDeviceGuardConfig--><!--Device-WebDevicePermissionConfig-guard: WebDeviceGuardConfig-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## hardwareType

```TypeScript
hardwareType: WebHardwareType
```

硬件设备类型。同一 hardwareType 只允许出现一次；非法枚举值时该配置项被忽略。

**类型：** [WebHardwareType](arkts-arkweb-webview-webhardwaretype-e.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionConfig-hardwareType: WebHardwareType--><!--Device-WebDevicePermissionConfig-hardwareType: WebHardwareType-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## permissionList

```TypeScript
permissionList: Array<WebDevicePermissionItem>
```

该硬件类型下的授权记录列表。最大长度为1024。

**类型：** Array&lt;[WebDevicePermissionItem](arkts-arkweb-webview-webdevicepermissionitem-i.md)&gt;

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionConfig-permissionList: Array<WebDevicePermissionItem>--><!--Device-WebDevicePermissionConfig-permissionList: Array<WebDevicePermissionItem>-End-->

**系统能力：** SystemCapability.Web.Webview.Core
