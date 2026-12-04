# @ohos.enterprise.common(Enterprise公共模块)

本模块提供MDM Kit中常用公共能力的纯类型定义，包含枚举类型和数据结构。本模块仅导出类型声明，不包含具体实现逻辑或可执行代码。

**使用场景**：在企业设备管理应用开发中，当需要配置设备管控策略、管理应用实例、处理应用安装结果、监听策略变更等场景时，会使用本模块定义的类型。这些类型为MDM Kit中各子模块的接口提供统一的参数和返回值标准。

**收益**：通过标准化的类型定义，可以简化企业设备管理应用的开发流程，提高代码的可维护性和类型安全性，降低类型相关的运行时错误。

**起始版本：** 22

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-unnamed-declare namespace common--><!--Device-unnamed-declare namespace common-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

## 导入模块

```TypeScript
import { common } from '@kit.MDMKit';
```

## 汇总

### 函数

| 名称 | 说明 |
| --- | --- |
| [isFeatureSupported](arkts-mdm-common-isfeaturesupported-f.md#isfeaturesupported-1) | 查询是否支持某个管控特性 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [ApplicationInstance](arkts-mdm-common-applicationinstance-i.md) | 应用的实例数据。 |
| [ExternalStorageDeviceInfo](arkts-mdm-common-externalstoragedeviceinfo-i.md) | 外置存储设备信息。 |
| [InstallationResult](arkts-mdm-common-installationresult-i.md) | 应用安装结果。 |
| [NotificationInfo](arkts-mdm-common-notificationinfo-i.md) | 通知信息。 |
| [PolicyChangedEvent](arkts-mdm-common-policychangedevent-i.md) | 策略变更事件。 |
| [SmsReceiveInfo](arkts-mdm-common-smsreceiveinfo-i.md) | 短信接收信息。 |
| [USBConfigurationInfo](arkts-mdm-common-usbconfigurationinfo-i.md) | USB配置信息。 |
| [USBDeviceConfigInfo](arkts-mdm-common-usbdeviceconfiginfo-i.md) | USB设备配置信息。 |
| [UsbDeviceInfo](arkts-mdm-common-usbdeviceinfo-i.md) | USB设备信息。 |
| [USBInterfaceInfo](arkts-mdm-common-usbinterfaceinfo-i.md) | USB接口信息。 |

### 类型

| 名称 | 说明 |
| --- | --- |
| [EnterpriseAdminExtensionContext](arkts-mdm-common-enterpriseadminextensioncontext-t.md) | EnterpriseAdminExtensionContext是[EnterpriseAdminExtensionAbility](arkts-mdm-enterprise-enterpriseadminextensionability-enterpriseadminextensionability-c.md)的上下文环境，继承自[ExtensionContext](../../apis-ability-kit/arkts-apis/arkts-ability-extensioncontext-c.md)。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [DiskType](arkts-mdm-common-disktype-e.md) | 磁盘类型 |
| [ManagedFeature](arkts-mdm-common-managedfeature-e.md) | 管控特性。 |
| [ManagedPolicy](arkts-mdm-common-managedpolicy-e.md) | 企业设备管控策略。 |
| [QueryPolicy](arkts-mdm-common-querypolicy-e.md) | 查询企业设备管理策略 |
| [Result](arkts-mdm-common-result-e.md) | 应用安装结果码。 |
| [SlotType](arkts-mdm-common-slottype-e.md) | 通知类型。 |
| [StartupScene](arkts-mdm-common-startupscene-e.md) | 开机向导完成场景。端侧系统在首次切换子用户完成（仅限PC）、OTA升级完成、首次开机完成开机向导时会通过[onStartupGuideCompleted](arkts-mdm-enterprise-enterpriseadminextensionability-enterpriseadminextensionability-c.md#onstartupguidecompleted)回调接口通知设备管理应用。 |
