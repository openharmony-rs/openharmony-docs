# WebDevicePermissionItem

```TypeScript
interface WebDevicePermissionItem
```

单条设备授权记录，表示一个网站与一个设备的授权关系。由应用在 reply() 中构造；设备字段应从ArkWeb提供的标识中复制，不应伪造。网站与设备为多对多关系：同一设备可授权给多个网站，同一网站也可访问多个设备。

**起始版本：** 26.1.0

<!--Device-webview-interface WebDevicePermissionItem--><!--Device-webview-interface WebDevicePermissionItem-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## 导入模块

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## deviceKey

```TypeScript
deviceKey: string
```

设备的匿名化标识。应从ArkWeb提供的标识中复制，不应伪造。最大长度为256；超长时该记录被忽略。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionItem-deviceKey: string--><!--Device-WebDevicePermissionItem-deviceKey: string-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## incognito

```TypeScript
incognito?: boolean
```

是否处于无痕模式。默认值：false。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionItem-incognito?: boolean--><!--Device-WebDevicePermissionItem-incognito?: boolean-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## origin

```TypeScript
origin: string
```

被授权的网站。须符合 RFC 6454，最大长度为512；非法或超长时该记录被忽略。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionItem-origin: string--><!--Device-WebDevicePermissionItem-origin: string-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## productId

```TypeScript
productId: number
```

设备产品ID。应从ArkWeb提供的标识中复制，不应伪造。超出范围时该记录被忽略。取值应为[0,65535]内的整数。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionItem-productId: number--><!--Device-WebDevicePermissionItem-productId: number-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## vendorId

```TypeScript
vendorId: number
```

设备厂商ID。应从ArkWeb提供的标识中复制，不应伪造。超出范围时该记录被忽略。取值应为[0,65535]内的整数。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionItem-vendorId: number--><!--Device-WebDevicePermissionItem-vendorId: number-End-->

**系统能力：** SystemCapability.Web.Webview.Core
