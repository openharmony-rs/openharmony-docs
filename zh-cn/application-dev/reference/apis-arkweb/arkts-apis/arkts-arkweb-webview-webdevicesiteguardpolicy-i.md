# WebDeviceSiteGuardPolicy

```TypeScript
interface WebDeviceSiteGuardPolicy
```

网站级防护策略。

**起始版本：** 26.1.0

<!--Device-webview-interface WebDeviceSiteGuardPolicy--><!--Device-webview-interface WebDeviceSiteGuardPolicy-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## 导入模块

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## incognito

```TypeScript
incognito?: boolean
```

是否处于无痕模式。默认值：false。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDeviceSiteGuardPolicy-incognito?: boolean--><!--Device-WebDeviceSiteGuardPolicy-incognito?: boolean-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## origin

```TypeScript
origin: string
```

网站。须符合 RFC 6454，最大长度为512；非法或超长时该条策略被忽略。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDeviceSiteGuardPolicy-origin: string--><!--Device-WebDeviceSiteGuardPolicy-origin: string-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## policy

```TypeScript
policy: WebDeviceGuardPolicy
```

该网站的防护策略。取 DEFAULT 表示网站配置实时跟随全局配置。

**类型：** [WebDeviceGuardPolicy](arkts-arkweb-webview-webdeviceguardpolicy-e.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDeviceSiteGuardPolicy-policy: WebDeviceGuardPolicy--><!--Device-WebDeviceSiteGuardPolicy-policy: WebDeviceGuardPolicy-End-->

**系统能力：** SystemCapability.Web.Webview.Core
