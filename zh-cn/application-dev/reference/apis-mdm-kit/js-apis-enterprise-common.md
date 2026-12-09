# @ohos.enterprise.common (Enterprise公共模块)
<!--Kit: MDM Kit-->
<!--Subsystem: Customization-->
<!--Owner: @huanleima; @weizai16-->
<!--Designer: @hp_guo-->
<!--Tester: @lpw_work-->
<!--Adviser: @zhang_yixin13-->

本模块提供MDM Kit中常用的公共能力，包含枚举类型、数据结构以及管控特性查询接口等。

**使用场景**：
在企业设备管理应用开发中，当需要配置设备管控策略、管理应用实例、处理应用安装结果、监听策略变更、查询设备是否支持指定管控特性等场景时，会使用本模块定义的类型和接口。这些类型和接口为MDM Kit中各子模块提供统一的参数和返回值标准。

**收益**：
通过标准化的类型定义，可以简化企业设备管理应用的开发流程，提高代码的可维护性和类型安全性，降低类型相关的运行时错误。

> **说明：**
>
> 本模块首批接口从API version 22开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
>
> 本模块接口仅可在Stage模型下使用。

## 导入模块

```ts
import { common } from '@kit.MDMKit';
```

## ManagedPolicy

企业设备管控策略。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称         | 值 | 说明                            |
| ----------- | -------- | ------------------------------- |
| DEFAULT | 0  | 默认，无管控策略。|
| DISALLOW | 1  | 禁用。|
| FORCE_OPEN | 2  | 强制开启。|

## ApplicationInstance

应用的实例数据。

该接口目前在[addUserNonStopApps](./js-apis-enterprise-applicationManager.md#applicationmanageraddusernonstopapps22)、[removeUserNonStopApps](./js-apis-enterprise-applicationManager.md#applicationmanagerremoveusernonstopapps22)、[addFreezeExemptedApps](./js-apis-enterprise-applicationManager.md#applicationmanageraddfreezeexemptedapps22)、[removeFreezeExemptedApps](./js-apis-enterprise-applicationManager.md#applicationmanagerremovefreezeexemptedapps22)接口中作为入参使用。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称          | 类型                             | 只读 | 可选 | 说明                                                        |
| ------------- | --------------------------------| ---- | -----| ------------------------------------------------------ |
| appIdentifier          | string       | 否   | 否 | 应用[唯一标识符](../apis-ability-kit/js-apis-bundleManager-bundleInfo.md#signatureinfo)，可以通过接口[bundleManager.getBundleInfo](../apis-ability-kit/js-apis-bundleManager.md#bundlemanagergetbundleinfo14-2)获取bundleInfo.signatureInfo.appIdentifier。           |
| accountId        | number       | 否   | 否 | 用户ID。取值范围：大于等于0的整数。<br> accountId可以通过[getOsAccountLocalId](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)接口获取。            |
| appIndex        | number       | 否   | 否 | 应用分身索引。取值范围：大于等于0的整数。<br> appIndex可以通过[getAppCloneIdentity](../apis-ability-kit/js-apis-bundleManager.md#bundlemanagergetappcloneidentity14)接口获取。           |

## InstallationResult

应用安装结果。

该对象目前在[EnterpriseAdminExtensionAbility.onMarketAppInstallResult](./js-apis-EnterpriseAdminExtensionAbility.md#onmarketappinstallresult22)作为回调入参使用。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称          | 类型                             | 只读 | 可选 | 说明                                                        |
| ------------- | --------------------------------| ---- | -----| ------------------------------------------------------ |
| result        | [Result](#result)       | 否   | 否 | 应用安装结果码。SUCCESS表示应用安装成功，应用可正常使用；FAIL表示应用安装失败，应用不可用。            |
| message        | string       | 否   | 否 | 应用安装结果消息。           |

## Result

应用安装结果码。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称         | 值 | 说明                            |
| ----------- | -------- | ------------------------------- |
| SUCCESS | 0  | 应用安装成功。|
| FAIL | -1  | 应用安装失败。|

## EnterpriseAdminExtensionContext<sup>23+</sup>

type EnterpriseAdminExtensionContext = _EnterpriseAdminExtensionContext.default

EnterpriseAdminExtensionContext是[EnterpriseAdminExtensionAbility](js-apis-EnterpriseAdminExtensionAbility.md)的上下文环境，继承自[ExtensionContext](../apis-ability-kit/js-apis-inner-application-extensionContext.md)。

**系统能力**: SystemCapability.Customization.EnterpriseDeviceManager

**模型约束**：此接口仅可在Stage模型下使用。

| 类型 | 说明 |
| --- | --- |
| _EnterpriseAdminExtensionContext.default | EnterpriseAdminExtensionAbility组件的上下文[EnterpriseAdminExtensionContext](js-apis-application-EnterpriseAdminExtensionContext.md)。 |

## StartupScene<sup>24+</sup>

开机向导完成场景。端侧系统在首次切换子用户完成（仅限PC）、OTA升级完成、首次开机完成开机向导时会通过[onStartupGuideCompleted](./js-apis-EnterpriseAdminExtensionAbility.md#onstartupguidecompleted24)回调接口通知设备管理应用。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束**：此接口仅可在Stage模型下使用。

| 名称         | 值 | 说明                            |
| ----------- | -------- | ------------------------------- |
| USER_SETUP | 0  | 子用户被首次切换并完成其开机向导场景（仅限PC）。后续再次切换该子用户不会触发回调。|
| OTA | 1  | OTA升级完成场景。|
| DEVICE_PROVISION | 2  | 首次开机完成开机向导场景。|

## PolicyChangedEvent

策略变更事件。

该接口目前在[onAdminPolicyChanged](./js-apis-EnterpriseAdminExtensionAbility.md#onadminpolicychanged)接口中作为回调入参使用。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称          | 类型                             | 只读 | 可选 | 说明                                                        |
| ------------- | --------------------------------| ---- | -----| ------------------------------------------------------ |
| bundleName          | string       | 否   | 否 | 应用包名。           |
| functionName        | string       | 否   | 否 | 接口名称。例如调用[setPasswordPolicy](./js-apis-enterprise-securityManager.md#securitymanagersetpasswordpolicy)接口时，该字段返回值为setPasswordPolicy。            |
| parameters        | string       | 否   | 否 | 调用接口时传入的参数值（不包含admin参数），JSON格式字符串。例如调用[setPasswordPolicy](./js-apis-enterprise-securityManager.md#securitymanagersetpasswordpolicy)接口，该字段返回值为{"policy":{"complexityRegex":"^(?=.\*[a-zA-Z])(?=.\*\\\\d).{8},$","validityPeriod":1808309786000,"additionalDescription":"至少8个字符，且包含数字和字母。"}}。            |
| time        | number       | 否   | 否 | 调用接口的时间戳，单位：ms。           |

## DiskType

外置存储设备磁盘类型的枚举。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称      | 值   | 说明                   |
| --------- | ---- | ---------------------- |
| SD_CARD   | 1    | SD卡类型。             |
| USB_FLASH | 2    | U盘类型。              |
| CD_DVD_BD | 3    | 光盘类型。             |

## ExternalStorageDeviceInfo

外置存储设备信息。该接口目前在[usbManager.getExternalStorageDeviceInfos](./js-apis-enterprise-usbManager.md#usbmanagergetexternalstoragedeviceinfos)接口中作为返回值使用，在[EnterpriseAdminExtensionAbility.onUnmountExternalStorageDevice](./js-apis-EnterpriseAdminExtensionAbility.md#onunmountexternalstoragedevice)接口中作为回调入参使用。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称        | 类型                  | 只读 | 可选 | 说明                                                         |
| ----------- | --------------------- | ---- | ---- | ------------------------------------------------------------ |
| type        | [DiskType](#disktype) | 否   | 否   | 磁盘类型。                                                   |
| devicePath  | string                | 否   | 否   | 挂载路径。                                                   |
| volumeId    | string                | 否   | 否   | 卷ID。                                                       |
| mountStatus | boolean               | 否   | 否   | 挂载状态。返回true表示已挂载；返回false表示未挂载。         |
| vendorId    | number                | 否   | 否   | 厂商ID。                                                     |
| productId   | number                | 否   | 否   | 产品ID。                                                     |
| serial      | string                | 否   | 否   | 序列号。                                                     |

## SmsReceiveInfo

短信接收信息。当设备接收到短信时，该信息通过[EnterpriseAdminExtensionAbility.onSmsReceived](./js-apis-EnterpriseAdminExtensionAbility.md#onsmsreceived)回调上报给设备管理应用，作为回调入参使用。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称            | 类型   | 只读 | 可选 | 说明           |
| --------------- | ------ | ---- | ---- | -------------- |
| slotId          | number | 否   | 否   | SIM卡槽号，取值范围为0或1，其中0表示卡槽1，1表示卡槽2。    |
| telephoneNumber | string | 否   | 否   | 电话号码。     |
| count           | number | 否   | 否   | 短信条数。单条短信容量固定为140字节，可容纳的字符数因编码方式而异：UCS-2编码下为70个字符（如中文），GSM-7编码下为160个字符（如英文）；内容超出单条容量时拆分为多个分段，每个分段计为一条。        |
| content         | string | 否   | 否   | 短信内容。单条短信长度无限制。    |

## SlotType

通知类型的枚举。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称      | 值   | 说明                                                         |
| --------- | ---- | ------------------------------------------------------------ |
| NORMAL    | 0    | 普通通知。实况窗通知以外的通知均为该类型。 |
| LIVE_VIEW | 1    | 实况窗通知。                                                 |

## NotificationInfo

通知信息。当通知到达时，该信息通过[EnterpriseAdminExtensionAbility.onNotificationReceived](./js-apis-EnterpriseAdminExtensionAbility.md#onnotificationreceived)回调上报给设备管理应用，作为回调入参使用。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称             | 类型                                  | 只读 | 可选 | 说明                                                         |
| ---------------- | ------------------------------------- | ---- | ---- | ------------------------------------------------------------ |
| hashCode         | string                                | 否   | 否   | 通知的唯一标识符。可作为[applicationManager.removeNotification](./js-apis-enterprise-applicationManager.md#applicationmanagerremovenotification)的入参，用于删除该通知。 |
| bundleName       | string                                | 否   | 否   | 通知归属应用的包名。                                         |
| appIndex         | number                                | 否   | 否   | 应用分身索引。取值应大于等于0。                            |
| appName          | string                                | 否   | 否   | 应用名称。                                                   |
| slotType         | [SlotType](#slottype)                 | 否   | 否   | 通知类型。                                                   |

## QueryPolicy

获取策略。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称         | 值 | 说明                            |
| ----------- | -------- | ------------------------------- |
| SELF | 0  | 当前Admin设置的策略。|
| ALL | 1  | 全部Admin设置的策略。|

## UsbDeviceInfo

USB设备信息。该类型目前在[usbManager.getUsbDeviceInfos](./js-apis-enterprise-usbManager.md#usbmanagergetusbdeviceinfos)接口中作为返回值使用，在[EnterpriseAdminExtensionAbility.onUsbDeviceAdded](./js-apis-EnterpriseAdminExtensionAbility.md#onusbdeviceadded)接口中作为回调入参使用。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称             | 类型                                                | 只读 | 可选 | 说明                                                         |
| ---------------- | -------------------------------------------------- | ---- | ---- | ------------------------------------------------------------ |
| busNum           | number                                             | 否   | 否   | 总线编号。                                                   |
| devAddress       | number                                             | 否   | 否   | 设备地址。                                                   |
| serial           | string                                             | 否   | 否   | 序列号。                                                     |
| name             | string                                             | 否   | 否   | 设备名称。                                                   |
| manufacturerName | string                                             | 否   | 否   | 生产厂家名称。                                               |
| productName      | string                                             | 否   | 否   | 产品名称。                                                   |
| version          | string                                             | 否   | 否   | 设备版本。                                                   |
| vendorId         | number                                             | 否   | 否   | 厂商ID。                                                     |
| productId        | number                                             | 否   | 否   | 产品ID。                                                     |
| clazz            | number                                             | 否   | 否   | 设备类别。                                                   |
| subClass         | number                                             | 否   | 否   | 设备子类。                                                   |
| protocol         | number                                             | 否   | 否   | 设备协议。                                                   |
| isMount          | boolean                                            | 否   | 否   | 设备挂载状态。true表示设备已挂载；false表示设备未挂载。          |
| configs          | Array\<[USBConfigurationInfo](#usbconfigurationinfo)> | 否   | 否   | USB配置信息列表。                                            |

## USBDeviceConfigInfo

USB设备配置信息。该类型在[usbManager.setUsbDeviceStates](./js-apis-enterprise-usbManager.md#usbmanagersetusbdevicestates)接口中作为入参使用，通过busNum和devAddress标识USB设备，可选填configId和interfaceId以指定操作生效范围。典型使用场景：企业需要对USB设备接入进行精细化管控时，通过本类型指定目标设备及其配置或接口，调用setUsbDeviceStates启用或禁用。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称         | 类型   | 只读 | 可选 | 说明                                                         |
| ------------ | ------ | ---- | ---- | ------------------------------------------------------------ |
| busNum       | number | 否   | 否   | 总线编号。与devAddress共同标识USB设备，可通过[usbManager.getUsbDeviceInfos](./js-apis-enterprise-usbManager.md#usbmanagergetusbdeviceinfos)或[EnterpriseAdminExtensionAbility.onUsbDeviceAdded](./js-apis-EnterpriseAdminExtensionAbility.md#onusbdeviceadded)获取。仅传入busNum和devAddress时，表示对整个USB设备生效。 |
| devAddress   | number | 否   | 否   | 设备地址。与busNum共同标识USB设备。                          |
| configId     | number | 否   | 是   | 配置ID。不填表示对整个USB设备生效；填写时表示仅对USB设备的指定配置生效。 |
| interfaceId  | number | 否   | 是   | 接口ID，需与configId配合使用。填写时表示对指定配置（configId）下的指定接口生效；单独填写interfaceId不生效。 |

## USBConfigurationInfo

USB配置信息。作为[UsbDeviceInfo](#usbdeviceinfo)的configs属性的元素类型，描述USB设备的配置及挂载状态，包含该配置下的全部[USBInterfaceInfo](#usbinterfaceinfo)。可通过[usbManager.getUsbDeviceInfos](./js-apis-enterprise-usbManager.md#usbmanagergetusbdeviceinfos)接口获取。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称       | 类型                                        | 只读 | 可选 | 说明                                                         |
| ---------- | ------------------------------------------- | ---- | ---- | ------------------------------------------------------------ |
| id         | number                                      | 否   | 否   | 配置ID。                                                     |
| name       | string                                      | 否   | 否   | 配置名称。                                                   |
| isMount    | boolean                                     | 否   | 否   | 配置挂载状态。true表示配置已挂载；false表示配置未挂载。          |
| interfaces | Array\<[USBInterfaceInfo](#usbinterfaceinfo)> | 否   | 否   | USB设备接口信息列表。                                        |

## USBInterfaceInfo

USB设备接口信息。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称      | 类型    | 只读 | 可选 | 说明                                                         |
| --------- | ------- | ---- | ---- | ------------------------------------------------------------ |
| id        | number  | 否   | 否   | 接口ID。                                                     |
| protocol  | number  | 否   | 否   | 接口协议。                                                   |
| clazz     | number  | 否   | 否   | 接口类别。                                                   |
| subClass  | number  | 否   | 否   | 接口子类。                                                   |
| name      | string  | 否   | 否   | 接口名称。                                                   |
| isMount   | boolean | 否   | 否   | 接口挂载状态。true表示接口已挂载；false表示接口未挂载。          |

## ManagedFeature

管控特性。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称                    | 值 | 说明                              |
| ----------------------- | -------- | --------------------------------- |
| LOCAL_HOTA_DOMAIN       | 0  | 本机HOTA（Huawei Over-the-Air）域名。    |
| USER_EXTEND_CREDENTIAL  | 1  | 扩展身份认证凭据。                |
| DEVICE_SECURITY_LEVEL   | 2  | 设备安全等级。              |
| PRINTER_IP_ADDRESS_POLICY | 3 | 打印机IP地址策略。          |
| OPTICAL_DISC_DRIVE_BURN | 4 | 光驱刻录。          |
| EXACT_TIMER | 5 | 精确定时器。          |
| EXEMPTION_RESOURCE | 6 | 资源豁免。          |
| X_KEY | 7 | X键。          |
| SYSTEM_ROLLBACK | 8 | 系统回退。          |
| SUPER_PRIVACY | 9 | 超级隐私模式。          |

## common.isFeatureSupported

isFeatureSupported(feature: ManagedFeature): boolean

查询是否支持某个管控特性。适用于企业设备管理应用在调用与设备形态相关的管控接口前，先确认当前设备是否支持对应特性，再进行差异化的业务处理，避免在不支持的设备上调用相关接口。

**起始版本：** 26.0.1

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名  | 类型                                        | 必填 | 说明           |
| ------- | ------------------------------------------- | ---- | -------------- |
| feature | [ManagedFeature](#managedfeature)           | 是   | 管控特性。     |

**返回值：**

| 类型    | 说明                                       |
| ------- | ------------------------------------------ |
| boolean | true表示支持该特性，false表示不支持该特性。 |

**示例：**

```ts
import { common, systemManager } from '@kit.MDMKit';
import { Want } from '@kit.AbilityKit';

let wantTemp: Want = {
  // 需根据实际情况进行替换
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};
// 需根据实际情况进行替换
let domain: string = "https://www.hotaExample.com";
// 调用接口前，先使用本接口查询设备是否支持本机HOTA域名特性
let isSupported: boolean = common.isFeatureSupported(common.ManagedFeature.LOCAL_HOTA_DOMAIN);
if (isSupported) {
  try {
    systemManager.setLocalHotaDomain(wantTemp, domain);
    console.info('Succeeded in setting local HOTA domain.');
  } catch (err) {
    console.error(`Failed to set local HOTA domain. Code is ${err.code}, message is ${err.message}`);
  }
} else {
  console.info('The local HOTA domain feature is not supported.');
}
```
