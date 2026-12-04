# NotificationInfo

```TypeScript
export interface NotificationInfo
```

Notification information.

**Since:** 26.1.0

<!--Device-common-export interface NotificationInfo--><!--Device-common-export interface NotificationInfo-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

## Modules to Import

```TypeScript
import { common } from '@kit.MDMKit';
```

## appIndex

```TypeScript
appIndex: number
```

Application clone index. The value must be greater than or equal to 0.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NotificationInfo-appIndex: number--><!--Device-NotificationInfo-appIndex: number-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

## appName

```TypeScript
appName: string
```

Application name.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NotificationInfo-appName: string--><!--Device-NotificationInfo-appName: string-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

## bundleName

```TypeScript
bundleName: string
```

Application bundle name.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NotificationInfo-bundleName: string--><!--Device-NotificationInfo-bundleName: string-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

## hashCode

```TypeScript
hashCode: string
```

Unique identifier.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NotificationInfo-hashCode: string--><!--Device-NotificationInfo-hashCode: string-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

## slotType

```TypeScript
slotType: SlotType
```

Notification type.

**Type:** [SlotType](arkts-mdm-common-slottype-e.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NotificationInfo-slotType: SlotType--><!--Device-NotificationInfo-slotType: SlotType-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager
