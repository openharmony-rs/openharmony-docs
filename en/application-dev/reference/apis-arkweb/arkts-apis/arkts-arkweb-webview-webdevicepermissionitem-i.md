# WebDevicePermissionItem

```TypeScript
interface WebDevicePermissionItem
```

A device authorization record indicates the authorization relationship between a website and a device. Constructed by the application in reply(); The device field should be copied from the identity provided by ArkWeb and should not be falsified. Many-to-many relationship between websites and devices: A device can be authorized to multiple websites, and a website can access multiple devices.

**Since:** 26.1.0

<!--Device-webview-interface WebDevicePermissionItem--><!--Device-webview-interface WebDevicePermissionItem-End-->

**System capability:** SystemCapability.Web.Webview.Core

## Modules to Import

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## deviceKey

```TypeScript
deviceKey: string
```

Anonymized identifier of a device. It should be copied from the identity provided by ArkWeb and should not be forged. The value contains a maximum of 256 characters. If the record is too long, the record is ignored.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionItem-deviceKey: string--><!--Device-WebDevicePermissionItem-deviceKey: string-End-->

**System capability:** SystemCapability.Web.Webview.Core

## incognito

```TypeScript
incognito?: boolean
```

Whether it is in traceless mode. Default value: false.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionItem-incognito?: boolean--><!--Device-WebDevicePermissionItem-incognito?: boolean-End-->

**System capability:** SystemCapability.Web.Webview.Core

## origin

```TypeScript
origin: string
```

Authorized website. The value must comply with RFC 6454 and contains a maximum of 512 characters. If the record is invalid or too long, the record is ignored.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionItem-origin: string--><!--Device-WebDevicePermissionItem-origin: string-End-->

**System capability:** SystemCapability.Web.Webview.Core

## productId

```TypeScript
productId: number
```

Device product ID. It should be copied from the identity provided by ArkWeb and should not be forged. The record is ignored when it is out of range. The value must be an integer ranging from 0 to 65535.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionItem-productId: number--><!--Device-WebDevicePermissionItem-productId: number-End-->

**System capability:** SystemCapability.Web.Webview.Core

## vendorId

```TypeScript
vendorId: number
```

Indicates the vendor ID of a device. It should be copied from the identity provided by ArkWeb and should not be forged. The record is ignored when it is out of range. The value must be an integer ranging from 0 to 65535.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionItem-vendorId: number--><!--Device-WebDevicePermissionItem-vendorId: number-End-->

**System capability:** SystemCapability.Web.Webview.Core
