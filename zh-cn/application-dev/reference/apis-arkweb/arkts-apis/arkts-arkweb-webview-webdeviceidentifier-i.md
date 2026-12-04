# WebDeviceIdentifier

```TypeScript
interface WebDeviceIdentifier
```

表示一个具体的硬件设备，其类型为 WebHardwareType 之一。应用伪造的标识无法匹配真实设备，相关操作将被忽略。

**起始版本：** 26.1.0

<!--Device-webview-interface WebDeviceIdentifier--><!--Device-webview-interface WebDeviceIdentifier-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## 导入模块

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## deviceKey

```TypeScript
deviceKey: string
```

设备的匿名化标识。应从ArkWeb提供的标识中复制，不应伪造。最大长度为256。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDeviceIdentifier-deviceKey: string--><!--Device-WebDeviceIdentifier-deviceKey: string-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## deviceName

```TypeScript
deviceName: string
```

便于显示的设备名称，由设备上报。应从ArkWeb提供的标识中复制，不应伪造。最大长度为256。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDeviceIdentifier-deviceName: string--><!--Device-WebDeviceIdentifier-deviceName: string-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## productId

```TypeScript
productId: number
```

设备产品ID。应从ArkWeb提供的标识中复制，不应伪造。取值应为[0,65535]内的整数。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDeviceIdentifier-productId: number--><!--Device-WebDeviceIdentifier-productId: number-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## vendorId

```TypeScript
vendorId: number
```

设备厂商ID。应从ArkWeb提供的标识中复制，不应伪造。取值应为[0,65535]内的整数。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDeviceIdentifier-vendorId: number--><!--Device-WebDeviceIdentifier-vendorId: number-End-->

**系统能力：** SystemCapability.Web.Webview.Core
