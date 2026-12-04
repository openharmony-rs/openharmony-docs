# @ohos.enterprise.common(Common Module)

The module provides pure type definitions for common capabilities within MDM Kit, including enum types and data structs. It exports type declarations only and does not include any implementation logic or executable code.

**Use cases:** In enterprise device administrator application development, the types defined in this module are used in scenarios such as configuring device management and control policies, managing application instances, handling application installation results, and listening for policy changes. These types provide unified parameter and return value standards for the APIs of various sub-modules within MDM Kit.

**Benefits:** Standardized type definitions simplify the development process of enterprise device administrator applications, improve code maintainability and type safety, and reduce type-related runtime errors.

**Since:** 22

**Model restriction:** This API can be used only in the stage model.

<!--Device-unnamed-declare namespace common--><!--Device-unnamed-declare namespace common-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

## Modules to Import

```TypeScript
import { common } from '@kit.MDMKit';
```

## Summary

### Functions

| Name | Description |
| --- | --- |
| [isFeatureSupported](arkts-mdm-common-isfeaturesupported-f.md#isfeaturesupported-1) | Checks whether a specified feature is supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [ApplicationInstance](arkts-mdm-common-applicationinstance-i.md) | Defines application instance data. |
| [ExternalStorageDeviceInfo](arkts-mdm-common-externalstoragedeviceinfo-i.md) | External storage device information. |
| [InstallationResult](arkts-mdm-common-installationresult-i.md) | An object that holds the application installation result. |
| [NotificationInfo](arkts-mdm-common-notificationinfo-i.md) | Notification information. |
| [PolicyChangedEvent](arkts-mdm-common-policychangedevent-i.md) | Defines the policy change event. |
| [SmsReceiveInfo](arkts-mdm-common-smsreceiveinfo-i.md) | SMS received information. |
| [USBConfigurationInfo](arkts-mdm-common-usbconfigurationinfo-i.md) | Indicates the USB configuration information. |
| [USBDeviceConfigInfo](arkts-mdm-common-usbdeviceconfiginfo-i.md) | Indicates the USB device configuration information. |
| [UsbDeviceInfo](arkts-mdm-common-usbdeviceinfo-i.md) | Indicates the USB device information. |
| [USBInterfaceInfo](arkts-mdm-common-usbinterfaceinfo-i.md) | Indicates the USB interface information. |

### Types

| Name | Description |
| --- | --- |
| [EnterpriseAdminExtensionContext](arkts-mdm-common-enterpriseadminextensioncontext-t.md) | **EnterpriseAdminExtensionContext** is the context of [EnterpriseAdminExtensionAbility](arkts-mdm-enterprise-enterpriseadminextensionability-enterpriseadminextensionability-c.md) and inherits from [ExtensionContext](../../apis-ability-kit/arkts-apis/arkts-ability-extensioncontext-c.md). |

### Enums

| Name | Description |
| --- | --- |
| [DiskType](arkts-mdm-common-disktype-e.md) | Disk type. |
| [ManagedFeature](arkts-mdm-common-managedfeature-e.md) | The managed feature. |
| [ManagedPolicy](arkts-mdm-common-managedpolicy-e.md) | Enumerates enterprise device management policies. |
| [QueryPolicy](arkts-mdm-common-querypolicy-e.md) | The policy of query enterprise device management policy. |
| [Result](arkts-mdm-common-result-e.md) | Enumerates application installation results. |
| [SlotType](arkts-mdm-common-slottype-e.md) | Notification type. |
| [StartupScene](arkts-mdm-common-startupscene-e.md) | Startup wizard completion scenario. When the initial switch to a sub-user (only on PCs), OTA upgrade, and first- time startup wizard are complete, the device system calls the [onStartupGuideCompleted](arkts-mdm-enterprise-enterpriseadminextensionability-enterpriseadminextensionability-c.md#onstartupguidecompleted) API to notify the device administrator application. |
