# WebDeviceGuardPolicy

```TypeScript
enum WebDeviceGuardPolicy
```

设备访问防护策略。

**起始版本：** 26.1.0

<!--Device-webview-enum WebDeviceGuardPolicy--><!--Device-webview-enum WebDeviceGuardPolicy-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## ASK

```TypeScript
ASK = 0
```

每次设备访问请求时询问用户意见。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDeviceGuardPolicy-ASK = 0--><!--Device-WebDeviceGuardPolicy-ASK = 0-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## BLOCK

```TypeScript
BLOCK = 1
```

不询问用户意见，直接阻止设备访问。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDeviceGuardPolicy-BLOCK = 1--><!--Device-WebDeviceGuardPolicy-BLOCK = 1-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## DEFAULT

```TypeScript
DEFAULT = 2
```

配置网站策略时，实时跟随全局策略。配置全局策略时，等价于配置 ASK。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDeviceGuardPolicy-DEFAULT = 2--><!--Device-WebDeviceGuardPolicy-DEFAULT = 2-End-->

**系统能力：** SystemCapability.Web.Webview.Core
