# WebDeviceGuardConfig

```TypeScript
interface WebDeviceGuardConfig
```

单个硬件类型的防护策略配置。

**起始版本：** 26.1.0

<!--Device-webview-interface WebDeviceGuardConfig--><!--Device-webview-interface WebDeviceGuardConfig-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## 导入模块

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## globalPolicy

```TypeScript
globalPolicy: WebDeviceGuardPolicy
```

全局防护策略。只能取 ASK 或 BLOCK；取 DEFAULT 时按 ASK 处理。

**类型：** [WebDeviceGuardPolicy](arkts-arkweb-webview-webdeviceguardpolicy-e.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDeviceGuardConfig-globalPolicy: WebDeviceGuardPolicy--><!--Device-WebDeviceGuardConfig-globalPolicy: WebDeviceGuardPolicy-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## sitePolicies

```TypeScript
sitePolicies: Array<WebDeviceSiteGuardPolicy>
```

网站级覆盖策略列表。最大长度为256。同一 origin 只能出现一次；重复时仅采用第一个。

**类型：** Array&lt;[WebDeviceSiteGuardPolicy](arkts-arkweb-webview-webdevicesiteguardpolicy-i.md)&gt;

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDeviceGuardConfig-sitePolicies: Array<WebDeviceSiteGuardPolicy>--><!--Device-WebDeviceGuardConfig-sitePolicies: Array<WebDeviceSiteGuardPolicy>-End-->

**系统能力：** SystemCapability.Web.Webview.Core
