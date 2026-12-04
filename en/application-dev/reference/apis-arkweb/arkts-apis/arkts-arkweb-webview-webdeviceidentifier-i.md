# WebDeviceIdentifier

```TypeScript
interface WebDeviceIdentifier
```

Indicates a specific hardware device. Its type is one of WebHardwareType. Forged app identifiers cannot match real devices, and related operations will be ignored.

**Since:** 26.1.0

<!--Device-webview-interface WebDeviceIdentifier--><!--Device-webview-interface WebDeviceIdentifier-End-->

**System capability:** SystemCapability.Web.Webview.Core

## Modules to Import

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## deviceKey

```TypeScript
deviceKey: string
```

Anonymized identifier of a device. It should be copied from the identity provided by ArkWeb and should not be forged. The value contains a maximum of 256 characters.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDeviceIdentifier-deviceKey: string--><!--Device-WebDeviceIdentifier-deviceKey: string-End-->

**System capability:** SystemCapability.Web.Webview.Core

## deviceName

```TypeScript
deviceName: string
```

Indicates the device name, which is reported by the device. It should be copied from the identity provided by ArkWeb and should not be forged. The value contains a maximum of 256 characters.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDeviceIdentifier-deviceName: string--><!--Device-WebDeviceIdentifier-deviceName: string-End-->

**System capability:** SystemCapability.Web.Webview.Core

## productId

```TypeScript
productId: number
```

Device product ID. It should be copied from the identity provided by ArkWeb and should not be forged. The value must be an integer ranging from 0 to 65535.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDeviceIdentifier-productId: number--><!--Device-WebDeviceIdentifier-productId: number-End-->

**System capability:** SystemCapability.Web.Webview.Core

## vendorId

```TypeScript
vendorId: number
```

Indicates the vendor ID of a device. It should be copied from the identity provided by ArkWeb and should not be forged. The value must be an integer ranging from 0 to 65535.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDeviceIdentifier-vendorId: number--><!--Device-WebDeviceIdentifier-vendorId: number-End-->

**System capability:** SystemCapability.Web.Webview.Core
