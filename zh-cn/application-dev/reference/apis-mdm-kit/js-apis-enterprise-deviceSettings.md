# @ohos.enterprise.deviceSettings (设备设置管理)
<!--Kit: MDM Kit-->
<!--Subsystem: Customization-->
<!--Owner: @huanleima; @weizai16-->
<!--Designer: @hp_guo-->
<!--Tester: @lpw_work-->
<!--Adviser: @zhang_yixin13-->

本模块提供企业设备设置能力，支持设置和获取设备息屏时间、系统时间、电源策略、护眼模式、默认输入法、壁纸、隐藏设置项等。

> **说明：**
>
> 本模块首批接口从API version 12开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
>
> 本模块接口仅可在Stage模型下使用。
>
> 本模块接口仅对设备管理应用开放，且调用接口前需激活设备管理应用，具体请参考[MDM Kit开发指南](../../mdm/mdm-kit-guide.md)。

## 导入模块

```ts
import { deviceSettings } from '@kit.MDMKit';
```

## deviceSettings.setValue

setValue(admin: Want, item: string, value: string): void

设置设备策略。

> **说明：**
>
> 在多个MDM应用场景下，遵循[配置](../../mdm/mdm-kit-multi-mdm.md#规则3配置)规则。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

<!--Table: 10%; 10%; 10%; 70%-->
| 参数名 | 类型                                                    | 必填 | 说明                                                         |
| ------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin  | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | 是   | 企业设备管理扩展组件。Want中必须包含企业设备管理扩展能力的abilityName和所在应用的bundleName。 |
| item   | string                                                  | 是   | 设备设置策略类型。<br/>- screenOff：设备息屏策略。对于PC/2in1设备，支持设置电池和电源供电下的设备息屏策略。<br/>- dateTime：设置系统时间。<br/>- powerPolicy：设备电源策略。该能力仅支持PC/2in1设备，策略设置之后不刷新设置—电源和电池页面，在手机平板设备设置后不生效。<br/>对于PC/2in1设备，仅支持设置电池供电下的设备电源策略。设置设备超时灭屏时睡眠延迟策略，睡眠动作需要在设置—电源和电池页面显示的睡眠时间之后等待设置的delayTime才会生效。<br/>- eyeComfort：从API version 23开始支持，设置护眼模式开关状态，仅支持全天开启和关闭护眼模式。<br/>- defaultInputMethod：从API version 23开始支持，设置默认输入法。 |
| value  | string                                                  | 是   | 策略类型值。<br/>当item为screenOff时，value为设备息屏时间（单位：毫秒）。建议value值和设置页面手动操作下拉框中的可选项保持一致。仅在PC/2in1设备上支持传-1设置永不息屏，其他设备无效。<br/>当item为dateTime时，value为要设置的系统时间（单位：毫秒）。<br/>当item为powerPolicy时，value为JSON字符串，格式：{"powerScene":xx,"powerPolicy":{"powerPolicyAction":xx,"delayTime":xx}}。<br/>powerScene为电源策略场景，可设置参数如下：<br/>- 0：超时灭屏场景。<br/>powerPolicyAction为休眠动作策略场景，可设置参数如下：<br/>- 0：不执行动作。<br/>- 1：自动进入睡眠。<br/>- 2：强制进入睡眠。<br/>- 3：进入休眠，该策略暂不生效。<br/>- 4：关机。<br/>delayTime为延迟时间（单位：毫秒），不支持设置为30000毫秒，其余数值均在允许范围内。<br/>当item为eyeComfort时，value为护眼模式开关状态的字符串。<br/>- on：全天开启护眼模式。<br/>- off：关闭护眼模式。<br/>当item为defaultInputMethod时，value为输入法应用包名字符串。<br/>- 可以通过[getCurrentInputMethod](../apis-ime-kit/js-apis-inputmethod.md#inputmethodgetcurrentinputmethod9)获取当前输入法应用包名。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                                     |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

**示例：**

```ts
import { deviceSettings } from '@kit.MDMKit';
import { Want } from '@kit.AbilityKit';
import { inputMethod } from '@kit.IMEKit';

let wantTemp: Want = {
  // 需根据实际情况进行替换
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};

// 设置设备息屏时间为3秒
try {
  // 需根据实际情况进行替换
  deviceSettings.setValue(wantTemp, 'screenOff', '3000');
  console.info(`Succeeded in setting screen off time.`);
} catch (err) {
  console.error(`Failed to set screen off time. Code: ${err.code}, message: ${err.message}`);
}

// 设置系统时间，value为要设置的系统时间（单位：毫秒）
try {
  // 需根据实际情况进行替换
  deviceSettings.setValue(wantTemp, 'dateTime', '1698768000000');
  console.info(`Succeeded in setting date time.`);
} catch (err) {
  console.error(`Failed to set date time. Code: ${err.code}, message: ${err.message}`);
}

// 设置设备电源策略，超时灭屏后自动进入睡眠，延迟时间为60000毫秒（该能力仅支持PC/2in1设备）
try {
  // 需根据实际情况进行替换
  let powerPolicyString: string = JSON.stringify({
    powerPolicyAction: 1,
    delayTime: 60000
  });
  let value: string = JSON.stringify({
    powerScene: 0,
    powerPolicy: powerPolicyString
  });
  deviceSettings.setValue(wantTemp, 'powerPolicy', value);
  console.info(`Succeeded in setting power policy.`);
} catch (err) {
  console.error(`Failed to set power policy. Code: ${err.code}, message: ${err.message}`);
}

// 设置护眼模式为全天开启，value可设置为on或off
try {
  // 需根据实际情况进行替换
  deviceSettings.setValue(wantTemp, 'eyeComfort', 'on');
  console.info(`Succeeded in setting eye comfort.`);
} catch (err) {
  console.error(`Failed to set eye comfort. Code: ${err.code}, message: ${err.message}`);
}

// 设置默认输入法，value为输入法应用包名
try {
  // 需根据实际情况进行替换
  let currentInputMethod: inputMethod.InputMethodProperty = inputMethod.getCurrentInputMethod();
  deviceSettings.setValue(wantTemp, 'defaultInputMethod', currentInputMethod.name);
  console.info(`Succeeded in setting default input method.`);
} catch (err) {
  console.error(`Failed to set default input method. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceSettings.getValue

getValue(admin: Want, item: string): string

获取设备设置策略。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型                                                    | 必填 | 说明                                                         |
| ------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin  | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | 是   | 企业设备管理扩展组件。Want中必须包含企业设备管理扩展能力的abilityName和所在应用的bundleName。 |
| item   | string                                                  | 是   | 设备设置策略类型。<br/>- screenOff：设备息屏策略，对于PC/2in1设备，支持查询电池供电下的设备息屏策略。<br/>- powerPolicy：设备电源策略，仅对PC/2in1设备生效，仅支持查询电池供电下的设备电源策略。<br/>- eyeComfort：从API version 23开始支持，护眼模式开关状态。 |

**返回值：**

| 类型   | 说明                                                         |
| ------ | ------------------------------------------------------------ |
| string | 策略类型值。<br/>当item为screenOff时，返回设备息屏时间（单位：毫秒），对于PC/2in1设备，返回设备电池供电下的息屏时间（单位：毫秒）。<br/>当item为powerPolicy时，返回电源策略，对于PC/2in1设备，返回设备电池供电下的电源策略，格式为JSON字符串：{"powerScene":xx,"powerPolicy":{"powerPolicyAction":xx,"delayTime":xx}}。powerScene为电源策略场景；delayTime为延迟时间（单位：毫秒）；powerPolicyAction为休眠策略。<br/>电源策略场景：<br/>- 0：超时场景。<br/>休眠策略：<br/>- 0：不执行动作。<br/>- 1：自动进入睡眠。<br/>- 2：强制进入睡眠。<br/>- 3：进入休眠，该策略暂不生效。<br/>- 4：关机。<br/>当item为eyeComfort时，返回的value为护眼模式开关状态的字符串。<br/>- on：全天开启护眼模式。<br/>- off：关闭护眼模式。<br/>- unknown：其他模式。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                                     |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

**示例：**

```ts
import { deviceSettings } from '@kit.MDMKit';
import { Want } from '@kit.AbilityKit';

let wantTemp: Want = {
  // 需根据实际情况进行替换
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};

// 获取设备息屏时间，返回设备息屏时间（单位：毫秒）
try {
  // 参数需根据实际情况进行替换
  let result: string = deviceSettings.getValue(wantTemp, 'screenOff');
  console.info(`Succeeded in getting screen off time, result : ${result}`);
} catch (err) {
  console.error(`Failed to get screen off time. Code: ${err.code}, message: ${err.message}`);
}

// 获取设备电源策略（仅支持PC/2in1设备），返回JSON字符串{"powerScene":xx,"powerPolicy":{"powerPolicyAction":xx,"delayTime":xx}}
try {
  // 参数需根据实际情况进行替换
  let result: string = deviceSettings.getValue(wantTemp, 'powerPolicy');
  console.info(`Succeeded in getting power policy, result : ${result}`);
} catch (err) {
  console.error(`Failed to get power policy. Code: ${err.code}, message: ${err.message}`);
}

// 获取护眼模式开关状态，返回值为on、off或unknown
try {
  // 参数需根据实际情况进行替换
  let result: string = deviceSettings.getValue(wantTemp, 'eyeComfort');
  console.info(`Succeeded in getting eye comfort, result : ${result}`);
} catch (err) {
  console.error(`Failed to get eye comfort. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceSettings.setHomeWallpaper<sup>20+</sup>

setHomeWallpaper(admin: Want, fd: number): Promise&lt;void&gt;

设置桌面壁纸，折叠屏设备只支持设置单屏壁纸，使用Promise异步回调。

> **说明：**
>
> 在多个MDM应用场景下，遵循[配置](../../mdm/mdm-kit-multi-mdm.md#规则3配置)规则。

**需要权限：** ohos.permission.ENTERPRISE_SET_WALLPAPER

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型                                                    | 必填 | 说明                                                         |
| ------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin  | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | 是   | 企业设备管理扩展组件。Want中必须包含企业设备管理扩展能力的abilityName和所在应用的bundleName。 |
| fd     | number                                                  | 是   | 需要设置为桌面壁纸图片的文件描述符，可以通过file.fs的[openSync](../apis-core-file-kit/js-apis-file-fs.md#fileioopensync)接口获取应用沙箱目录下的图片文件描述符。壁纸图片大小不能超过100MB。 |

**返回值：**

| 类型                   | 说明                      |
| --------------------- | ------------------------- |
| Promise&lt;void&gt; | 无返回结果的Promise对象。当设置桌面壁纸失败后会抛出错误对象。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                                     |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200012  | Parameter verification failed.                               |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |

**示例：**

<!--code_no_check-->
```ts
import { deviceSettings } from '@kit.MDMKit';
import { common, Want } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { fileIo } from '@kit.CoreFileKit';

let wantTemp: Want = {
  // 请根据实际情况修改
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};

// 请在组件内获取context，确保this.getUIContext().getHostContext()返回结果为UIAbilityContext
const context = this.getUIContext().getHostContext() as common.UIAbilityContext;
// 参数根据实际情况进行替换
let filename: string = "homewallpaper.jpg";
let filePath: string = context.filesDir + '/' + filename;
let fd: number = fileIo.openSync(filePath, fileIo.OpenMode.READ_WRITE).fd;
deviceSettings.setHomeWallpaper(wantTemp, fd).then(() => {
  console.info('Succeeded in setting home wallpaper');
}).catch((err: BusinessError) => {
  console.error(`Failed to set home wallpaper. Code: ${err.code}, message: ${err.message}`);
}).finally(() => {
  fileIo.closeSync(fd);
});
```
## deviceSettings.setUnlockWallpaper<sup>20+</sup>

setUnlockWallpaper(admin: Want, fd: number): Promise&lt;void&gt;

设置锁屏壁纸，折叠屏设备只支持设置单屏壁纸，使用Promise异步回调。企业设备管理应用可通过此接口统一设置企业设备的锁屏壁纸，用于企业形象展示或安全管控等场景。

> **说明：**
>
> 在多个MDM应用场景下，遵循[配置](../../mdm/mdm-kit-multi-mdm.md#规则3配置)规则。

**需要权限：** ohos.permission.ENTERPRISE_SET_WALLPAPER

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型                                                    | 必填 | 说明                                                         |
| ------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin  | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | 是   | 企业设备管理扩展组件。Want中必须包含企业设备管理扩展能力的abilityName和所在应用的bundleName。 |
| fd     | number                                                  | 是   | 需要设置为锁屏壁纸图片的文件描述符，可以通过file.fs的[openSync](../apis-core-file-kit/js-apis-file-fs.md#fileioopensync)接口获取应用沙箱目录下的图片文件描述符。壁纸图片大小不能超过100MB。 |

**返回值：**

| 类型                   | 说明                      |
| --------------------- | ------------------------- |
| Promise&lt;void&gt; | 无返回结果的Promise对象。当设置锁屏壁纸失败后会抛出错误对象。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                                     |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200012  | Parameter verification failed.                               |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |

**示例：**

<!--code_no_check-->
```ts
import { deviceSettings } from '@kit.MDMKit';
import { common, Want } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { fileIo } from '@kit.CoreFileKit';

let wantTemp: Want = {
  // 需根据实际情况进行替换
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};

// 请在组件内获取context，确保this.getUIContext().getHostContext()返回结果为UIAbilityContext
const context = this.getUIContext().getHostContext() as common.UIAbilityContext;
// 参数根据实际情况进行替换
let filename: string = "lockwallpaper.jpg";
let filePath: string = context.filesDir + '/' + filename;
let fd: number = fileIo.openSync(filePath, fileIo.OpenMode.READ_WRITE).fd;
deviceSettings.setUnlockWallpaper(wantTemp, fd).then(() => {
  console.info('Succeeded in setting lock wallpaper');
}).catch((err: BusinessError) => {
  console.error(`Failed to set lock wallpaper. Code: ${err.code}, message: ${err.message}`);
}).finally(() => {
  fileIo.closeSync(fd);
});
```

## deviceSettings.setValueForAccount<sup>24+</sup>

setValueForAccount(admin: Want, item: SettingsItem, accountId: number, value: string): void

设置指定用户的设备设置策略。该接口可以设置指定用户在设置应用中的某个参数，比如设置用户100的设备名称等。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型                                                    | 必填 | 说明                                                         |
| ------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin  | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | 是   | 企业设备管理扩展组件。Want中必须包含企业设备管理扩展能力的abilityName和所在应用的bundleName。 |
| item   | [SettingsItem](#settingsitem24)                                                  | 是   | 设备设置策略类型。|
| accountId | number                                                 | 是   | 用户ID，取值范围：大于等于0。<br/>accountId可以通过[getOsAccountLocalId](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。                       |
| value  | string                                                  | 是   | 策略类型值。<br/>当item为[SettingsItem.DEVICE_NAME](#settingsitem24)时，value为设备名称的字符串。 字符串长度范围：大于等于1，小于等于100。只允许设置当前用户的设备名称，设置其他用户的设备名称返回9200012错误码。<br/>当item为[SettingsItem.FLOATING_NAVIGATION](#settingsitem24)时，在Phone和Tablet设备中可正常调用，在其他设备中返回801错误码。只允许设置当前用户的三键导航，设置其他用户的三键导航不会生效，value为三键导航的开关状态。<br/>- '0'：表示开启三键导航（通过接口[enterKioskMode](../apis-ability-kit/js-apis-app-ability-kioskManager.md#kioskmanagerenterkioskmode)进入Kiosk模式下，三键导航显示依赖底部手势开启；即三键导航开关和底部手势开关同时开启时，三键导航才会显示。底部手势可通过接口[applicationManager.setKioskFeatures](./js-apis-enterprise-applicationManager.md#applicationmanagersetkioskfeatures20)设置开启或关闭）。<br/>- '1'：表示关闭三键导航。|

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                                     |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200012  | Parameter verification failed.  |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

```ts
import { deviceSettings } from '@kit.MDMKit';
import { Want } from '@kit.AbilityKit';

let wantTemp: Want = {
  // 需根据实际情况进行替换
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};

try {
  // 需根据实际情况进行替换
  let accountId = 100;
  let deviceName: string = "deviceName";
  deviceSettings.setValueForAccount(wantTemp, deviceSettings.SettingsItem.DEVICE_NAME, accountId, deviceName);
  console.info('Succeeded in setting device name.');
} catch (err) {
  console.error(`Failed to set device name. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceSettings.getValueForAccount<sup>24+</sup>

getValueForAccount(admin: Want, item: SettingsItem, accountId: number): string

获取指定用户的设备设置策略。该接口可以获取指定用户在设置应用中的某个参数，比如获取用户100的设备名称等。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型                                                    | 必填 | 说明                                                         |
| ------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin  | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | 是   | 企业设备管理扩展组件。Want中必须包含企业设备管理扩展能力的abilityName和所在应用的bundleName。 |
| item   | [SettingsItem](#settingsitem24)                         | 是   | 设备设置策略类型。支持的策略类型包括：DEVICE_NAME（设备名称）、FLOATING_NAVIGATION（三键导航）。|
| accountId | number                                                 | 是   | 用户ID，取值范围：大于等于0。<br/>accountId可以通过[getOsAccountLocalId](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。  |

**返回值：**

| 类型   | 说明                                                         |
| ------ | ------------------------------------------------------------ |
| string | 策略类型值。<br/>当item为[SettingsItem.DEVICE_NAME](#settingsitem24)时，返回当前用户的设备名称，查询非当前用户的设备名称返回9200012错误码。 <br/>当item为[SettingsItem.FLOATING_NAVIGATION](#settingsitem24)时，返回指定用户的三键导航的开关状态。该特性在Phone和Tablet设备中可正常调用，在其他设备中返回801错误码。|

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                                     |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200012  | Parameter verification failed.  |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

```ts
import { deviceSettings } from '@kit.MDMKit';
import { Want } from '@kit.AbilityKit';

let wantTemp: Want = {
  // 需根据实际情况进行替换
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};

try {
  // 需根据实际情况进行替换
  let accountId = 100;
  let result: string = deviceSettings.getValueForAccount(wantTemp, deviceSettings.SettingsItem.DEVICE_NAME, accountId);
  console.info(`Succeeded in getting device name, result : ${result}`);
} catch (err) {
  console.error(`Failed to get device name. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceSettings.addHiddenSettingsMenu<sup>24+</sup>

addHiddenSettingsMenu(admin: Want, menusToHidden: Array\<SettingsMenu>): void

添加设置项至当前用户下的隐藏设置项列表。添加至隐藏设置项列表的设置项在当前用户的设置菜单中会被隐藏，隐藏后不可以在设置的搜索中搜索到。如果通过某种方式搜索到该设置项，点击后也无法打开。调用接口后即刻生效，无需重启设置应用。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**设备行为差异：** 在API版本26.1.0之前，该接口在Phone和Tablet设备中可正常调用，在其他设备中返回801错误码。<br>从API版本26.1.0开始，该接口在PC/2in1设备，Phone和Tablet设备中可正常调用。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型                                                    | 必填 | 说明                                                         |
| ------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin  | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | 是   | 企业设备管理扩展组件。Want中必须包含企业设备管理扩展能力的abilityName和所在应用的bundleName。 |
| menusToHidden | Array\<[SettingsMenu](#settingsmenu24)>          | 是   | 隐藏的设置项列表。|

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                                     |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200012  | Parameter verification failed.  |
| 9200016  | Service timeout. |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

```ts
import { deviceSettings } from '@kit.MDMKit';
import { Want } from '@kit.AbilityKit';

let wantTemp: Want = {
  // 需根据实际情况进行替换
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};

let menusToHidden: Array<deviceSettings.SettingsMenu> = [
  // 需根据实际情况进行替换或增加
  deviceSettings.SettingsMenu.ACCOUNT_ID,
  deviceSettings.SettingsMenu.WIFI
];

try {
  deviceSettings.addHiddenSettingsMenu(wantTemp, menusToHidden);
  console.info('Succeeded in adding hidden settings menu.');
} catch (err) {
  console.error(`Failed to add hidden settings menu. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceSettings.removeHiddenSettingsMenu<sup>24+</sup>

removeHiddenSettingsMenu(admin: Want, menusToHidden: Array\<SettingsMenu>): void

将设置项从当前用户下的隐藏设置项列表中移除。隐藏设置项列表中的设置项在当前用户的设置菜单中会被隐藏，隐藏后不可以在设置的搜索中搜索到，如果通过某种方式搜索到该设置项，点击后也无法打开。若移除后剩余的隐藏设置项列表为空，则设置项会全部显示。调用接口后即刻生效，无需重启设置应用。

从API版本26.0.0开始，调用[setDisallowedPolicyForAccount](./js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicyforaccount)接口禁用[SUPER_HUB](./js-apis-enterprise-restrictions.md#featureforaccount)后，再调用该接口将中转站从隐藏设置项列表中移除时，会发生策略冲突，抛出9200010错误码。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**设备行为差异：** 在API版本26.1.0之前，该接口在Phone和Tablet设备中可正常调用，在其他设备中返回801错误码。<br>从API版本26.1.0开始，该接口在PC/2in1设备，Phone和Tablet设备中可正常调用。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型                                                    | 必填 | 说明                                                         |
| ------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin  | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | 是   | 企业设备管理扩展组件。Want中必须包含企业设备管理扩展能力的abilityName和所在应用的bundleName。 |
| menusToHidden | Array\<[SettingsMenu](#settingsmenu24)>          | 是   | 隐藏的设置项列表。|

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                                     |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200010  | A conflict policy has been configured. <br>适用版本：26.0.0+ |
| 9200012  | Parameter verification failed.  |
| 9200016  | Service timeout. |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

```ts
import { deviceSettings } from '@kit.MDMKit';
import { Want } from '@kit.AbilityKit';

let wantTemp: Want = {
  // 需根据实际情况进行替换
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};

let menusToHidden: Array<deviceSettings.SettingsMenu> = [
  // 需根据实际情况进行替换或增加
  deviceSettings.SettingsMenu.ACCOUNT_ID,
  deviceSettings.SettingsMenu.WIFI
];

try {
  deviceSettings.removeHiddenSettingsMenu(wantTemp, menusToHidden);
  console.info('Succeeded in removing hidden settings menu.');
} catch (err) {
  console.error(`Failed to remove hidden settings menu. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceSettings.getHiddenSettingsMenu<sup>24+</sup>

getHiddenSettingsMenu(admin: Want): Array\<SettingsMenu>

获取配置在当前用户下被隐藏的设置项列表。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**设备行为差异：** 在API版本26.1.0之前，该接口在Phone和Tablet设备中可正常调用，在其他设备中返回801错误码。<br>从API版本26.1.0开始，该接口在PC/2in1设备，Phone和Tablet设备中可正常调用。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型                                                    | 必填 | 说明                                                         |
| ------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin  | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | 是   | 企业设备管理扩展组件。Want中必须包含企业设备管理扩展能力的abilityName和所在应用的bundleName。 |

**返回值：**

| 类型                                                         | 说明                 |
| ------------------------------------------------------------ | -------------------- |
| Array\<[SettingsMenu](#settingsmenu24)> | 隐藏的设置项列表。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                                     |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

```ts
import { deviceSettings } from '@kit.MDMKit';
import { Want } from '@kit.AbilityKit';

let wantTemp: Want = {
  // 需根据实际情况进行替换
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};

try {
  const rawList: Array<number> = deviceSettings.getHiddenSettingsMenu(wantTemp) as Array<number>;
  for (const item of rawList) {
    const menu: deviceSettings.SettingsMenu = item as deviceSettings.SettingsMenu;
    console.info(`Valid SettingsMenu item: ${item} -> ${menu}`);
  }
  console.info('Succeeded in getting hidden settings menu.');
} catch (err) {
  console.error(`Failed to get hidden settings menu. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceSettings.setSwitchStatus

setSwitchStatus(admin: Want, key: SwitchKey, status: SwitchStatus): void

设置开关的状态。支持设置星闪、蓝牙、Wi-Fi、NFC的状态为开启或关闭，设置完毕后，用户可以手动开关。支持设置蓝牙、NFC的状态为强制开启，设置完毕后，用户不可以手动开关。若已经通过[setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicydeprecated) 接口禁用了某个开关，则通过本接口设置这个开关的状态会抛出错误码203，需通过[setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicydeprecated) 接口解除该开关禁用策略。当设备有多个MDM应用时，各MDM应用设置开关状态不存在冲突，最后设置的策略生效。开启（用户可手动开启、关闭）、关闭（用户可手动开启、关闭）、强制开启（用户不可手动关闭）三个状态可以随意切换，也不存在冲突。

> **说明：**
>
> 在多个MDM应用场景下，遵循[配置](../../mdm/mdm-kit-multi-mdm.md#规则3配置)规则。

**起始版本：** 26.0.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SETTINGS 或 ohos.permission.PERSONAL_MANAGE_RESTRICTIONS

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名   | 类型                                           | 必填   | 说明                                  |
| ------- | ---------------------------------------------- | ---- |------------------------------------------------------------|
| admin   | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | 是   | 企业设备管理扩展组件。Want中必须包含企业设备管理扩展能力的abilityName和所在应用的bundleName。   |
| key     | [SwitchKey](#switchkey)                        | 是      | 开关的名称，应用申请权限 ohos.permission.PERSONAL_MANAGE_RESTRICTIONS 并通过接口[startAdminProvision](./js-apis-enterprise-adminManager.md#adminmanagerstartadminprovision15)激活为自带设备管理应用，可以使用此接口设置以下开关：星闪、蓝牙、Wi-Fi。设置NFC开关时会报错误码9200002。 |
| status  | [SwitchStatus](#switchstatus)                  | 是      | 开关的状态，应用申请权限 ohos.permission.PERSONAL_MANAGE_RESTRICTIONS 并通过接口[startAdminProvision](./js-apis-enterprise-adminManager.md#adminmanagerstartadminprovision15)激活为自带设备管理应用，可以使用此接口设置以下状态：ON、OFF。设置为FORCE_ON状态时会报错误码9200002。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                                     |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200012  | Parameter verification failed.  |
| 9201042  | Failed to toggle the switch state.  |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 203      | This function is prohibited by enterprise management policies. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

```ts
import { deviceSettings } from '@kit.MDMKit';
import { Want } from '@kit.AbilityKit';

let wantTemp: Want = {
  // 需根据实际情况进行替换
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};

try {
  // 需根据实际情况进行替换
  let key: deviceSettings.SwitchKey = deviceSettings.SwitchKey.BLUETOOTH;
  let status: deviceSettings.SwitchStatus  = deviceSettings.SwitchStatus.ON;
  deviceSettings.setSwitchStatus(wantTemp, key, status);
  console.info(`Succeeded in setting switch status.`);
} catch (err) {
  console.error(`Failed to set switch status. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceSettings.setEnterpriseDisplayInfo

setEnterpriseDisplayInfo(displayInfo: DisPlayInfo): void

设置企业展示信息。设置后，锁屏与设置首页按本接口设置的规则展示企业定制文案（企业名称）。可通过[getEnterpriseDisplayInfo](#devicesettingsgetenterprisedisplayinfo)查询当前企业展示信息。

<!--RP1--><!--RP1End-->

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| displayInfo | [DisPlayInfo](#displayinfo) | 是 | 企业展示信息，其中enterpriseName字段为JSON文本，用于定义不同语言下的企业名称，以实现国际化的展示。 |

**错误码：**

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200012  | Parameter verification failed. |
| 9200016  | Service timeout. |

**示例：**

```ts
import { deviceSettings } from '@kit.MDMKit';

try {
  let displayInfo: deviceSettings.DisPlayInfo = {
    enterpriseName: '{"default":"zh-Hans","zh-Hans":"有限公司","zh-Hant":"範例企業","en":"ExampleCorp","bo":"ExampleBo","ug":"ExampleUg"}'
  };
  deviceSettings.setEnterpriseDisplayInfo(displayInfo);
  console.info(`Succeeded in setting enterprise display info.`);
} catch (err) {
  console.error(`Failed to set enterprise display info. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceSettings.getEnterpriseDisplayInfo

getEnterpriseDisplayInfo(): DisPlayInfo

获取企业展示信息，即锁屏与设置首页展示的企业定制文案（企业名称）。可通过[setEnterpriseDisplayInfo](#devicesettingssetenterprisedisplayinfo)设置企业展示信息。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| [DisPlayInfo](#displayinfo) | 企业展示信息，enterpriseName字段为JSON文本，用于获取企业信息。 |

**错误码：**

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200016  | Service timeout. |

**示例：**

```ts
import { deviceSettings } from '@kit.MDMKit';

try {
  let displayInfo: deviceSettings.DisPlayInfo = deviceSettings.getEnterpriseDisplayInfo();
  console.info(`Succeeded in getting enterprise display info, info: ${JSON.stringify(displayInfo)}`);
} catch (err) {
  console.error(`Failed to get enterprise display info. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceSettings.setValueForAccount

setValueForAccount(item: SettingsItem, accountId: number, value: string): void

设置指定用户的设备设置策略，设置后可通过[getValueForAccount](#devicesettingsgetvalueforaccount)查询指定用户的设备设置策略。

> **说明：**
>
> 在多个MDM应用场景下，遵循[配置](../../mdm/mdm-kit-multi-mdm.md#规则3配置)规则。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| item | [SettingsItem](#settingsitem24) | 是 | 设备设置策略类型。 |
| accountId | number | 是 | 用户ID，取值范围：大于等于0。<br/>accountId可以通过[getOsAccountLocalId](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。 |
| value | string | 是 | 策略类型值。不同策略项对应的value取值范围和格式请参考[SettingsItem](#settingsitem24)。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| -------- | ------------------------------------------------------------ |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 801 | Capability not supported. Possible causes: 1. The hardware does not support the capability; 2. The chip does not support the capability; 3. A dependent service feature is not supported. |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9200006 | The specified account ID is invalid. |
| 9200012 | Parameter verification failed. |
| 9200016 | Service timeout. |
| 9200020 | Cross-user configuration is not supported. |

**示例：**

```ts
import { deviceSettings } from '@kit.MDMKit';

// 需根据实际情况进行替换
let accountId: number = 100;

// 设置电池供电场景下指定用户的息屏时间为15秒
try {
  deviceSettings.setValueForAccount(deviceSettings.SettingsItem.SCREEN_OFF_DC, accountId, '15000');
  console.info('Succeeded in setting screen off time for battery power supply scenario.');
} catch (err) {
  console.error(`Failed to set screen off time for battery power supply scenario. Code: ${err.code}, message: ${err.message}`);
}

// 设置交流供电场景下指定用户的息屏时间为5分钟
try {
  deviceSettings.setValueForAccount(deviceSettings.SettingsItem.SCREEN_OFF_AC, accountId, '300000');
  console.info('Succeeded in setting screen off time for AC power supply scenario.');
} catch (err) {
  console.error(`Failed to set screen off time for AC power supply scenario. Code: ${err.code}, message: ${err.message}`);
}

// 设置电池供电场景下指定用户的电源策略，超时灭屏后自动进入睡眠，延迟时间为60000毫秒
try {
  let powerPolicyValue: string = JSON.stringify({
    powerScene: 0,
    powerPolicy: {
      powerPolicyAction: 1,
      delayTime: 60000
    }
  });
  deviceSettings.setValueForAccount(deviceSettings.SettingsItem.POWER_POLICY_DC, accountId, powerPolicyValue);
  console.info('Succeeded in setting power policy for battery power supply scenario.');
} catch (err) {
  console.error(`Failed to set power policy for battery power supply scenario. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceSettings.getValueForAccount

getValueForAccount(item: SettingsItem, accountId: number): string

获取指定用户的设备设置策略。可通过[setValueForAccount](#devicesettingssetvalueforaccount)设置指定用户的设备设置策略。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| item | [SettingsItem](#settingsitem24) | 是 | 设备设置策略类型。 |
| accountId | number | 是 | 用户ID，取值范围：大于等于0。<br/>accountId可以通过[getOsAccountLocalId](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。 |

**返回值：**

| 类型 | 说明 |
| ------ | ------------------------------------------------------------ |
| string | 策略类型值。如果指定用户从未设置过该策略项，返回系统默认值。不同策略项对应的返回值说明请参考[SettingsItem](#settingsitem24)。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| -------- | ------------------------------------------------------------ |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9200006 | The specified account ID is invalid. |
| 9200012 | Parameter verification failed. |
| 9200016 | Service timeout. |
| 9200020 | Cross-user configuration is not supported. |

**示例：**

```ts
import { deviceSettings } from '@kit.MDMKit';

// 需根据实际情况进行替换
let accountId: number = 100;

// 查询电池供电场景下指定用户的息屏时间，返回息屏时间（单位：毫秒）
try {
  let result: string = deviceSettings.getValueForAccount(deviceSettings.SettingsItem.SCREEN_OFF_DC, accountId);
  console.info(`Succeeded in getting screen off time for battery power supply scenario, result: ${result}`);
} catch (err) {
  console.error(`Failed to get screen off time for battery power supply scenario. Code: ${err.code}, message: ${err.message}`);
}

// 查询交流供电场景下指定用户的电源策略，返回JSON字符串{"powerScene":xx,"powerPolicy":{"powerPolicyAction":xx,"delayTime":xx}}
try {
  let result: string = deviceSettings.getValueForAccount(deviceSettings.SettingsItem.POWER_POLICY_AC, accountId);
  console.info(`Succeeded in getting power policy for AC power supply scenario, result: ${result}`);
} catch (err) {
  console.error(`Failed to get power policy for AC power supply scenario. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceSettings.setControlPanelRestricted

setControlPanelRestricted(restricted: boolean): Promise\<void\>

设置是否启用控制中心图标裁剪管控模式。启用后，控制中心仅显示可用名单中的开关项，未配置可用名单时，控制中心所有可裁剪图标均隐藏。关闭后，可用名单不生效。设置后立即生效，无需重启。可用名单通过[setControlPanelTopToggleListForAccount](#devicesettingssetcontrolpaneltoptogglelistforaccount)和[setControlPanelQuickToggleListForAccount](#devicesettingssetcontrolpanelquicktogglelistforaccount)配置。可通过[getControlPanelRestricted](#devicesettingsgetcontrolpanelrestricted)查询当前管控状态，或下拉控制中心查看图标裁剪效果。

> **说明：**
>
> 在多个MDM应用场景下，遵循[从严管控](../../mdm/mdm-kit-multi-mdm.md#规则1从严管控)规则。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名| 类型| 必填| 说明|
| --- | --- | --- | --- |
| restricted | boolean | 是 | 是否启用控制中心图标裁剪管控模式。true表示启用；false表示关闭。|

**返回值：**

| 类型| 说明|
| --- | --- |
| Promise\<void\> | Promise对象，无返回结果。|

**错误码：**

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID| 错误信息|
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API.|
| 9200001 | The application is not an administrator application of the device.|
| 9200002 | The administrator application does not have permission to manage the device.|
| 9200016 | Service timeout.|

**示例：**

```ts
import { deviceSettings } from '@kit.MDMKit';

async function setControlPanelRestricted(): Promise<void> {
  try {
    await deviceSettings.setControlPanelRestricted(true);
    console.info('Succeeded in enabling the control panel restricted mode.');
  } catch (err) {
    console.error(`Failed to set the control panel restricted mode. Code: ${err.code}, message: ${err.message}`);
  }
}
```

## deviceSettings.getControlPanelRestricted

getControlPanelRestricted(): Promise\<boolean\>

查询是否启用控制中心图标裁剪管控模式。未设置过该策略时返回false。可通过[setControlPanelRestricted](#devicesettingssetcontrolpanelrestricted)设置管控模式。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**返回值：**

| 类型| 说明|
| --- | --- |
| Promise\<boolean\> | Promise对象。返回true表示已启用管控；返回false表示未启用管控。|

**错误码：**

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID| 错误信息|
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API.|
| 9200001 | The application is not an administrator application of the device.|
| 9200002 | The administrator application does not have permission to manage the device.|
| 9200016 | Service timeout.|

**示例：**

```ts
import { deviceSettings } from '@kit.MDMKit';

async function getControlPanelRestricted(): Promise<void> {
  try {
    const restricted: boolean = await deviceSettings.getControlPanelRestricted();
    console.info(`Succeeded in getting the control panel restricted mode. Restricted: ${restricted}`);
  } catch (err) {
    console.error(`Failed to get the control panel restricted mode. Code: ${err.code}, message: ${err.message}`);
  }
}
```

## deviceSettings.setControlPanelTopToggleListForAccount

setControlPanelTopToggleListForAccount(toggleList: Array\<ControlPanelTopToggleType\>, accountId: number): Promise\<void\>

设置控制中心1×2区域开关项可用名单，对指定用户生效。管控模式启用时，可用名单设置后会立即生效。管控模式未启用时可用名单仍会保存，但不会生效。可以调用[setControlPanelRestricted](#devicesettingssetcontrolpanelrestricted)启用管控模式。可通过[getControlPanelTopToggleListForAccount](#devicesettingsgetcontrolpaneltoptogglelistforaccount)查询已配置的可用名单。

> **说明：**
>
> 在多个MDM应用场景下，遵循[配置](../../mdm/mdm-kit-multi-mdm.md#规则3配置)规则。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名| 类型| 必填| 说明|
| --- | --- | --- | --- |
| toggleList | Array\<[ControlPanelTopToggleType](#controlpaneltoptoggletype)\> | 是 | 1×2区域开关项可用名单。新列表会覆盖原有列表，空数组表示该区域所有可裁剪图标均隐藏。|
| accountId | number | 是 | 用户ID，取值范围：大于等于0。<br/>accountId可以通过[getOsAccountLocalId](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。|

**返回值：**

| 类型| 说明|
| --- | --- |
| Promise\<void\> | Promise对象，无返回结果。|

**错误码：**

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID| 错误信息|
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API.|
| 9200001 | The application is not an administrator application of the device.|
| 9200002 | The administrator application does not have permission to manage the device.|
| 9200006 | The specified account ID is invalid.|
| 9200012 | Parameter verification failed.|
| 9200016 | Service timeout.|

**示例：**

```ts
import { deviceSettings } from '@kit.MDMKit';

async function setTopToggleList(): Promise<void> {
  try {
    await deviceSettings.setControlPanelTopToggleListForAccount([
      deviceSettings.ControlPanelTopToggleType.BRIGHTNESS,
      deviceSettings.ControlPanelTopToggleType.VOLUME
    ], 100);
    console.info('Succeeded in setting the control panel top toggle list.');
  } catch (err) {
    console.error(`Failed to set the control panel top toggle list. Code: ${err.code}, message: ${err.message}`);
  }
}
```

## deviceSettings.getControlPanelTopToggleListForAccount

getControlPanelTopToggleListForAccount(accountId: number): Promise\<Array\<ControlPanelTopToggleType\>\>

查询指定用户控制中心1×2区域开关项可用名单。返回值为已保存的可用名单，可用名单通过[setControlPanelTopToggleListForAccount](#devicesettingssetcontrolpaneltoptogglelistforaccount)设置。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名| 类型| 必填| 说明|
| --- | --- | --- | --- |
| accountId | number | 是 | 用户ID，取值范围：大于等于0。<br/>accountId可以通过[getOsAccountLocalId](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。|

**返回值：**

| 类型| 说明|
| --- | --- |
| Promise\<Array\<[ControlPanelTopToggleType](#controlpaneltoptoggletype)\>\> | Promise对象，返回1×2区域开关项可用名单。空数组表示未配置可用名单或该区域所有可裁剪图标均隐藏。|

**错误码：**

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID| 错误信息|
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API.|
| 9200001 | The application is not an administrator application of the device.|
| 9200002 | The administrator application does not have permission to manage the device.|
| 9200006 | The specified account ID is invalid.|
| 9200016 | Service timeout.|

**示例：**

```ts
import { deviceSettings } from '@kit.MDMKit';

async function getTopToggleList(): Promise<void> {
  try {
    const topList: Array<deviceSettings.ControlPanelTopToggleType> =
      await deviceSettings.getControlPanelTopToggleListForAccount(100);
    console.info(`Succeeded in getting the control panel top toggle list. Size: ${topList.length}`);
  } catch (err) {
    console.error(`Failed to get the control panel top toggle list. Code: ${err.code}, message: ${err.message}`);
  }
}
```

## deviceSettings.setControlPanelQuickToggleListForAccount

setControlPanelQuickToggleListForAccount(toggleList: Array\<ControlPanelQuickToggleType\>, accountId: number): Promise\<void\>

设置控制中心1×1区域开关项可用名单，对指定用户生效。管控模式启用时，可用名单设置后会立即生效。管控模式未启用时可用名单仍会保存，但不会生效。可以调用[setControlPanelRestricted](#devicesettingssetcontrolpanelrestricted)启用管控模式。可通过[getControlPanelQuickToggleListForAccount](#devicesettingsgetcontrolpanelquicktogglelistforaccount)查询已配置的可用名单。

> **说明：**
>
> 在多个MDM应用场景下，遵循[配置](../../mdm/mdm-kit-multi-mdm.md#规则3配置)规则。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名| 类型| 必填| 说明|
| --- | --- | --- | --- |
| toggleList | Array\<[ControlPanelQuickToggleType](#controlpanelquicktoggletype)\> | 是 | 1×1区域开关项可用名单。新列表会覆盖原有列表，空数组表示该区域所有可裁剪图标均隐藏。|
| accountId | number | 是 | 用户ID，取值范围：大于等于0。<br/>accountId可以通过[getOsAccountLocalId](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。|

**返回值：**

| 类型| 说明|
| --- | --- |
| Promise\<void\> | Promise对象，无返回结果。|

**错误码：**

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID| 错误信息|
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API.|
| 9200001 | The application is not an administrator application of the device.|
| 9200002 | The administrator application does not have permission to manage the device.|
| 9200006 | The specified account ID is invalid.|
| 9200012 | Parameter verification failed.|
| 9200016 | Service timeout.|

**示例：**

```ts
import { deviceSettings } from '@kit.MDMKit';

async function setQuickToggleList(): Promise<void> {
  try {
    await deviceSettings.setControlPanelQuickToggleListForAccount([
      deviceSettings.ControlPanelQuickToggleType.FLASHLIGHT,
      deviceSettings.ControlPanelQuickToggleType.RING_MODE
    ], 100);
    console.info('Succeeded in setting the control panel quick toggle list.');
  } catch (err) {
    console.error(`Failed to set the control panel quick toggle list. Code: ${err.code}, message: ${err.message}`);
  }
}
```

## deviceSettings.getControlPanelQuickToggleListForAccount

getControlPanelQuickToggleListForAccount(accountId: number): Promise\<Array\<ControlPanelQuickToggleType\>\>

查询指定用户控制中心1×1区域开关项可用名单。返回值为已保存的可用名单，可用名单通过[setControlPanelQuickToggleListForAccount](#devicesettingssetcontrolpanelquicktogglelistforaccount)设置。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名| 类型| 必填| 说明|
| --- | --- | --- | --- |
| accountId | number | 是 | 用户ID，取值范围：大于等于0。<br/>accountId可以通过[getOsAccountLocalId](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。|

**返回值：**

| 类型| 说明|
| --- | --- |
| Promise\<Array\<[ControlPanelQuickToggleType](#controlpanelquicktoggletype)\>\> | Promise对象，返回1×1区域开关项可用名单。空数组表示未配置可用名单或该区域所有可裁剪图标均隐藏。|

**错误码：**

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID| 错误信息|
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API.|
| 9200001 | The application is not an administrator application of the device.|
| 9200002 | The administrator application does not have permission to manage the device.|
| 9200006 | The specified account ID is invalid.|
| 9200016 | Service timeout.|

**示例：**

```ts
import { deviceSettings } from '@kit.MDMKit';

async function getQuickToggleList(): Promise<void> {
  try {
    const quickList: Array<deviceSettings.ControlPanelQuickToggleType> =
      await deviceSettings.getControlPanelQuickToggleListForAccount(100);
    console.info(`Succeeded in getting the control panel quick toggle list. Size: ${quickList.length}`);
  } catch (err) {
    console.error(`Failed to get the control panel quick toggle list. Code: ${err.code}, message: ${err.message}`);
  }
}
```

## SettingsItem<sup>24+</sup>

设置的策略类型。

> **说明：**
>
> [setValueForAccount<sup>24+</sup>](#devicesettingssetvalueforaccount24)和[getValueForAccount<sup>24+</sup>](#devicesettingsgetvalueforaccount24)接口，仅支持设置SettingsItem.DEVICE_NAME和SettingsItem.FLOATING_NAVIGATION，设置其他枚举值均返回801错误码。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称 | 值   | 说明           |
| ---- | ---- | -------------- |
| DEVICE_NAME   | 0    | 设备名称。 |
| FLOATING_NAVIGATION   | 1   | 三键导航。 |
| SCREEN_OFF_DC   | 2   | 电池供电场景下的息屏策略，用于设置或查询电池供电场景下指定用户的设备息屏时间。<br>取值需大于等于15000，传入-1表示永不息屏，传入其他值时返回9200012错误码。<br/>设置成功后，指定用户在电池供电场景下将按照下发的息屏时间息屏，策略立即生效。<br>台式机没有电池供电，调用接口设置熄屏和睡眠延迟策略不会报错，实际不会生效。<br>仅PC支持。<br>**起始版本**：26.1.0 |
| SCREEN_OFF_AC   | 3   | 交流供电场景下的息屏策略，用于设置或查询交流供电场景下指定用户的设备息屏时间。<br>取值需大于等于15000，传入-1表示永不息屏，传入其他值时返回9200012错误码。<br/>设置成功后，指定用户在交流供电场景下将按照下发的息屏时间息屏，策略立即生效。<br>仅PC支持。<br>**起始版本**：26.1.0 |
| POWER_POLICY_DC   | 4   | 电池供电场景下的电源策略，用于设置或查询电池供电场景下指定用户的设备电源策略。<br/>设备电源策略，为JSON字符串，格式为{"powerScene":xx,"powerPolicy":{"powerPolicyAction":xx,"delayTime":xx}}。<br>powerScene为电源策略场景：<br>- 0：超时灭屏场景。<br>powerPolicyAction为休眠动作策略：<br>- 0：不执行动作。<br>- 1：自动进入睡眠。<br>- 2：强制进入睡眠。<br>- 3：进入休眠，该策略暂不生效。<br>- 4：关机。<br>delayTime为延迟时间（单位：毫秒），delayTime不支持设置为30000毫秒，其他取值均在允许范围内。<br>台式机没有电池供电，调用接口设置熄屏和睡眠延迟策略不会报错，实际不会生效。<br>仅PC支持。<br>**起始版本**：26.1.0 |
| POWER_POLICY_AC   | 5   | 交流供电场景下的电源策略，用于设置或查询交流供电场景下指定用户的设备电源策略。<br/>设备电源策略，为JSON字符串，格式为{"powerScene":xx,"powerPolicy":{"powerPolicyAction":xx,"delayTime":xx}}。<br>powerScene为电源策略场景：<br>- 0：超时灭屏场景。<br>powerPolicyAction为休眠动作策略：<br>- 0：不执行动作。<br>- 1：自动进入睡眠。<br>- 2：强制进入睡眠。<br>- 3：进入休眠，该策略暂不生效。<br>- 4：关机。<br>delayTime为延迟时间（单位：毫秒），delayTime不支持设置为30000毫秒，其他取值均在允许范围内。<br>仅PC支持。<br>**起始版本**：26.1.0 |

## SettingsMenu<sup>24+</sup>

设置项列表。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称   | 值 | 说明         |
| ------ | ------ | ----------- |
| ACCOUNT_ID                  | 0      | 账号。 |
| WIFI                        | 1      | WLAN。 |
| WIFI_PROXY_SETTINGS         | 2      | WLAN 代理。 |
| WIFI_IP_SETTINGS            | 3      | WLAN IP 。 |
| BLUETOOTH                   | 4      | 星闪和蓝牙/蓝牙。 |
| NETWORK                     | 5      | 网络。 当前仅支持PC/2in1设备使用。|
| MOBILE_NETWORK              | 6      | 移动网络。 当前仅支持手机、平板设备使用。|
| SUPER_DEVICE                | 7      | 多设备协同-超级终端。 当前仅支持手机、平板设备使用。|
| MORE_CONNECTIVITY_OPTIONS   | 8      | 多设备协同。 当前仅支持手机、平板设备使用。|
| HOME_SCREEN_STYLE           | 9      | 桌面和个性化。 |
| DISPLAY_BRIGHTNESS          | 10     | 显示和亮度。 |
| SOUND_VIBRATION             | 11     | 声音和振动。 |
| NOTIFICATIONS               | 12     | 通知和状态栏。 |
| BIOMETRICS_PASSWORD         | 13     | 生物识别和密码。 |
| APPS_AND_SERVICES           | 14     | 应用和元服务。 |
| BATTERY                     | 15     | 电池。 |
| STORAGE                     | 16     | 存储。 |
| PRIVACY_AND_SECURITY        | 17     | 隐私和安全。 |
| DIGITAL_BALANCE             | 18     | 健康使用设备。 |
| SMART_ASSISTANT             | 19     | 智能助手。 |
| ACCESSIBILITY               | 20     | 关怀和无障碍。 当前仅支持手机、平板设备使用。|
| SYSTEM                      | 21     | 系统。 |
| ABOUT_DEVICE                | 22     | 关于本机。 当前仅支持手机、平板设备使用。|
| SYSTEM_NAVIGATION           | 23     | 系统-系统导航。 当前仅支持手机、平板设备使用。|
| LANGUAGE_REGION             | 24     | 系统-语言和地区。 |
| INPUT_METHODS               | 25     | 系统-输入法。 当前仅支持手机、平板设备使用。|
| DATE_TIME                   | 26     | 系统-日期和时间。 |
| DATA_CLONE                  | 27     | 系统-数据克隆。 |
| BACKUP_SETTINGS             | 28     | 系统-备份和恢复。 |
| RESET                       | 29     | 系统-重置。 |
| SUPERHUB                    | 30     | 系统-中转站。 当前仅支持手机、平板设备使用。|
| USER_EXPERIENCE             | 31     | 系统-用户体验改进计划。 |
| SCREEN_CAST                 | 32     | 多设备协同-无线投屏。 当前仅支持手机、平板设备使用。|
| PRINTERS_SCANNERS           | 33     | 打印机和扫描仪。 当前仅支持PC/2in1设备使用。|
| MOBILE_DATA                 | 34     | 移动网络-移动数据。 当前仅支持手机、平板设备使用。|
| PERSONAL_HOTSPOT            | 35     | 移动网络-个人热点。 当前仅支持手机、平板设备使用。|
| SIM_MANAGEMENT              | 36     | 移动网络-SIM卡管理。 当前仅支持手机、平板设备使用。|
| AIRPLANE_MODE               | 37     | 移动网络-飞行模式。 在PC/2in1设备上为 网络-飞行模式。|
| MANAGE_DATA_USAGE           | 38     | 移动网络-流量管理。 当前仅支持手机、平板设备使用。|
| VPN_SETTINGS                | 39     | 移动网络-VPN。 在PC/2in1设备上为 网络-VPN。|
| TEXT_DISPLAY_SIZE           | 40     | 显示和亮度-字体大小和界面缩放。 当前仅支持手机、平板设备使用。|
| APP_DUPLICATOR              | 41     | 系统-应用分身。 |
| SEARCH                      | 42     | 搜索。 当前仅支持手机、平板设备使用。|
| FONT_MANAGE                 | 43     | 系统-字体安装和管理。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| USER                        | 44     | 用户。 当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| WIFI_SWITCH                 | 45     | WLAN-WLAN。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| WLAN_SECURITY_CHECK         | 46     | WLAN-WLAN安全检测。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| BLUETOOTH_NEARLINK          | 47     | 星闪和蓝牙-星闪。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| BLUETOOTH_SWITCH            | 48     | 星闪和蓝牙-蓝牙。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| SYSTEM_LOCAL_AI_MANAGER     | 49     | 系统-本地AI模型管理。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| SYSTEM_ENTERPRISE_DEVICES_APPS | 50  | 系统-企业设备和应用管理。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| SYSTEM_MANAGE_ENTERPRISE_SPACES | 51 | 系统-企业空间管理。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| SYSTEM_SMART_TEXT_SELECTION | 52     | 系统-智慧划词。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| SYSTEM_SHORTCUTS_GESTURES   | 53     | 系统-快捷启动和手势。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| SYSTEM_DEVELOPER_OPTIONS    | 54     | 系统-开发者选项。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| SYSTEM_CERTIFICATION_LOGOS  | 55     | 系统-认证标志。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| WALLET_PAY                  | 56     | 钱包和支付。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| MEETIME_COMMUNICATIONS      | 57     | 畅连通信。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| KEYBOARD                    | 58     | 键盘。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| MOUSE                       | 59     | 鼠标。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| TOUCHPAD                    | 60     | 触摸板。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| STYLUS                      | 61     | 手写笔。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| WLAN_NETWORK_WLAN           | 62     | 网络-WLAN。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| WLAN_ETHERNET               | 63     | 网络-以太网。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| WLAN_PROXY_SETTING          | 64     | 网络-代理。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| WLAN_VPN                    | 65     | 网络-VPN。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| USER_SETTINGS               | 66     | 用户-用户设置。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| USER_ADD_USER_BUTTON_KEY    | 67     | 用户-添加电脑用户。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |
| USER_ADD_DOMAIN_USER_BUTTON_KEY | 68 | 用户-添加企业服务器。当前仅支持PC/2in1设备使用。 <br>**起始版本**：26.1.0 |

## SwitchKey

开关名称的枚举。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称       | 值   | 说明       | 需要权限 |
| ---------- | --- | -----------|----------|
| NEARLINK  | 0    | 星闪开关。 | ohos.permission.ENTERPRISE_MANAGE_SETTINGS 或 ohos.permission.PERSONAL_MANAGE_RESTRICTIONS |
| BLUETOOTH | 1    | 蓝牙开关。 | ohos.permission.ENTERPRISE_MANAGE_SETTINGS 或 ohos.permission.PERSONAL_MANAGE_RESTRICTIONS |
| WIFI      | 2    | Wi-Fi开关。 | ohos.permission.ENTERPRISE_MANAGE_SETTINGS 或 ohos.permission.PERSONAL_MANAGE_RESTRICTIONS |
| NFC       | 3    | NFC开关。  | ohos.permission.ENTERPRISE_MANAGE_SETTINGS |

## SwitchStatus

开关状态的枚举。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 值   | 说明      | 需要权限 |
| ----| ---- | ----------|----------|
| ON  | 0    | 开启状态。 | ohos.permission.ENTERPRISE_MANAGE_SETTINGS 或 ohos.permission.PERSONAL_MANAGE_RESTRICTIONS |
| OFF | 1    | 关闭状态。 | ohos.permission.ENTERPRISE_MANAGE_SETTINGS 或 ohos.permission.PERSONAL_MANAGE_RESTRICTIONS |
| FORCE_ON  | 2    | 强制开启状态。 | ohos.permission.ENTERPRISE_MANAGE_SETTINGS |

## ControlPanelTopToggleType

控制中心1×2区域可裁剪开关项枚举。

> **说明：**
>
> 若设备不具备对应能力，设置后不生效，控制中心不会显示该开关。当前设备实际支持的开关列表可在控制中心编辑菜单中查看。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称| 值| 说明|
| --- | --- | --- |
| SUPER_DEVICE | 0 | 超级终端。 |
| BRIGHTNESS | 1 | 屏幕亮度。当前仅支持手机、平板设备使用。 |
| SCENARIO_MODE | 2 | 情景模式。 |
| VOLUME | 3 | 音量。当前仅支持手机、平板设备使用。 |
| VOLUME_BRIGHTNESS_SLIDER | 4 | 音量亮度竖向滑块。当前仅支持手机、平板设备使用。 |
| HOTSPOT | 5 | 个人热点。当前仅支持手机、平板设备使用。 |
| MOBILE_DATA | 6 | 移动数据。当前仅支持手机、平板设备使用。 |
| HARMONY_SHARE | 7 | 鸿蒙分享。当前仅支持平板、PC/2in1设备使用。 |
| WIRELESS_CAST | 8 | 无线投屏。当前仅支持平板、PC/2in1设备使用。 |
| KEYBOARD_MOUSE_SHARING | 9 | 键鼠共享。当前仅支持PC/2in1设备使用。 |

## ControlPanelQuickToggleType

控制中心1×1区域可裁剪开关项枚举。

> **说明：**
>
> 若设备不具备对应能力，设置后不生效，控制中心不会显示该开关。当前设备实际支持的开关列表可在控制中心编辑菜单中查看。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称| 值| 说明|
| --- | --- | --- |
| FLASHLIGHT | 0 | 手电筒。当前仅支持手机、平板设备使用。 |
| RING_MODE | 1 | 响铃模式。当前仅支持手机设备使用。 |
| ROTATION_LOCK | 2 | 旋转锁定。 |
| SCAN | 3 | 扫一扫。当前仅支持手机、平板设备使用。 |
| HARMONY_SHARE | 4 | 鸿蒙分享。当前仅支持手机、平板设备使用。 |
| AIRPLANE_MODE | 5 | 飞行模式。 |
| MOBILE_DATA | 6 | 移动数据。当前仅支持手机、平板设备使用。 |
| PERSONAL_HOTSPOT | 7 | 个人热点。 |
| SCREENSHOT | 8 | 截屏。 |
| SCREEN_RECORDING | 9 | 屏幕录制。 |
| WIRELESS_CAST | 10 | 无线投屏。 |
| LOCATION | 11 | 位置信息。 |
| MUSIC_RECOGNITION | 12 | 音乐识别。当前仅支持手机、平板设备使用。 |
| NFC | 13 | 近场通信（NFC）。当前仅支持手机、平板设备使用。 |
| EYE_COMFORT_MODE | 14 | 护眼模式。 |
| DARK_MODE | 15 | 深色模式。 |
| SUPER_PRIVACY | 16 | 超级隐私。 |
| SUPER_HUB | 17 | 中转站。当前仅支持手机、平板设备使用。 |
| POWER_SAVING_MODE | 18 | 省电模式。 |
| PERFORMANCE_MODE | 19 | 性能模式。 |
| YOUTH_MODE | 20 | 未成年模式。当前仅支持手机、平板设备使用。 |
| EBOOK_MODE | 21 | 电子书模式。当前仅支持手机、平板设备使用。 |
| SOUND_RECORDER | 22 | 录音机。 |
| CALCULATOR | 23 | 计算器。 |
| CLOCK | 24 | 计时器。 |
| REMOTE_CONTROL | 25 | 智能遥控。当前仅支持手机、平板设备使用。 |
| CAMERA | 26 | 相机。 |
| WIRELESS_REVERSE_CHARGING | 27 | 无线反向充电。当前仅支持手机、平板设备使用。 |
| QUICK_REMIND | 28 | 智慧播报。当前仅支持手机、平板设备使用。 |
| CELIA_TRANSLATE | 29 | 小艺翻译。 |
| QUICK_NOTE | 30 | 速记。 |
| MULTI_WINDOW | 31 | 自由多窗。当前仅支持手机、平板设备使用。 |
| EXTREME_COOLING | 32 | 极速散热。当前仅支持手机、平板设备使用。 |
| CELIA_CAPTIONS | 33 | 小艺字幕。当前仅支持手机、平板设备使用。 |
| SINGLE_HAND_MODE | 34 | 单手模式。当前仅支持手机、平板设备使用。 |
| CELIA_MEETING | 35 | 小艺慧记。 |
| EDUCATION_SPACE | 36 | 教育空间。当前仅支持平板设备使用。 |
| COMPUTER_MODE | 37 | 电脑/平板模式。当前仅支持平板、PC/2in1设备使用。 |
| ANTI_PEEPING | 38 | 屏幕防窥。当前仅支持手机、PC/2in1设备使用。 |
| MICROPHONE | 39 | 麦克风。|
| KEYBOARD_MOUSE_SHARING | 40 | 键鼠共享。当前仅支持PC/2in1设备使用。 |
| DISPLAY_MODE | 41 | 显示器模式。当前仅支持PC/2in1设备使用。 |
| PARTIAL_SCREENSHOT | 42 | 区域截屏。当前仅支持PC/2in1设备使用。 |
| CLIPBOARD_HISTORY | 43 | 历史剪贴板。当前仅支持平板、PC/2in1设备使用。 |
| ECG_MEASUREMENT | 44 | 心电测量。当前无设备支持。 |
| HEART_RATE_MEASUREMENT | 45 | 心率测量。当前仅支持手机设备使用。 |
| VIRTUAL_TOUCHPAD | 46 | 虚拟触控板。当前仅支持平板设备使用。 |
| SELECT_TO_SPEAK | 47 | 智慧播报。当前仅支持手机、平板设备使用。 |

## DisPlayInfo

企业展示信息。用于设置/查询锁屏与设置首页展示的企业定制文案（企业名称）。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| enterpriseName | string | 否 | 否 | 企业名称，其值为按语言分别配置的JSON文本。`{"default":"zh-Hans","zh-Hans":"企业","zh-Hant":"企業","en":"ExampleCorp","bo":"ExampleBo","ug":"ExampleUg"}`。<br>当前仅支持上述5种语言，default为必填字段，表示默认语言；zh-Hans表示简体中文，zh-Hant表示繁体中文，en表示英语，bo表示藏语，ug表示维吾尔语。<br>JSON文本最大长度为4096字符，设置的企业名称长度为1~30个字符。 |