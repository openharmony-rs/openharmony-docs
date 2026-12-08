# @ohos.bluetooth.pan (蓝牙pan模块)（系统接口）

<!--Kit: Connectivity Kit-->
<!--Subsystem: Communication-->
<!--Owner: @enjoy_sunshine-->
<!--Designer: @tangjia15-->
<!--Tester: @wangfeng517-->
<!--Adviser: @zhang_yixin13-->

pan模块提供了访问蓝牙个人区域网（[PAN](../../connectivity/bluetooth/terminology.md#pan)）相关功能的方法，支持[PANU](../../connectivity/bluetooth/terminology.md#panu)（个人区域网用户）和[NAP](../../connectivity/bluetooth/terminology.md#nap)（网络接入点）两种角色，PANU设备可向NAP设备发起连接以实现网络共享。

> **说明：**
>
> 本模块首批接口从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
> 当前页面仅包含本模块的系统接口，其他公开接口参见[@ohos.bluetooth.pan (蓝牙pan模块)](js-apis-bluetooth-pan.md)。


## 导入模块

```js
import { pan } from '@kit.ConnectivityKit';
```

## PanProfile

使用PanProfile方法之前需要创建该类的实例，通过[createPanProfile](js-apis-bluetooth-pan.md#pancreatepanprofile)方法构造此实例。

### connect

connect(deviceId: string): void

本端作为PANU（个人区域网用户）角色时使用，向指定设备发起PAN服务连接请求。需确保对端设备已启用网络共享（NAP）能力才能成功连接。适用于本端需要通过蓝牙PAN连接到远端NAP设备以获取网络访问的场景，例如设备间通过蓝牙共享网络连接。
- 可通过订阅[on('connectionStateChange')](js-apis-bluetooth-baseProfile.md#baseprofileonconnectionstatechange)事件来感知连接是否成功。
- 当不需要连接时需调用[disconnect](#disconnect)断开连接。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.ACCESS_BLUETOOTH

**系统能力**：SystemCapability.Communication.Bluetooth.Core

**模型约束**：此接口仅可在Stage模型下使用。

**ArkTS-Dyn起始版本**：26.0.0

**ArkTS-Sta起始版本**：26.1.0

**参数**：

| 参数名    | 类型     | 必填   | 说明      |
| ------ | ------ | ---- | ------- |
| deviceId | string | 是    | 表示远端设备MAC地址。例如："11:22:33:44:55:66"。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码说明文档](../errorcode-universal.md)和[蓝牙服务子系统错误码](errorcode-bluetoothManager.md)。

| 错误码ID | 错误信息 |
| -------- | ---------------------------- |
|201 | Permission denied.                 |
|202 | Non-system applications are not allowed to use system APIs. |
|801 | Capability not supported. Only can be called on phone, tablet, and 2in1 devices. Failed to call the API when the short-range chip is not inserted on 2in1 device.          |
|2900003 | Bluetooth disabled.                 |
|2900004 | Remote Device profile not supported.                |
|2900099 | Operation failed.                        |

**示例**：

```js
try {
    let panProfile: pan.PanProfile = pan.createPanProfile();
    panProfile.connect('11:22:33:44:55:66');
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```

### disconnect

disconnect(deviceId: string): void

本端作为PANU（个人区域网用户）角色时使用，断开与当前连接设备的PAN服务，并释放相关的资源。适用于不再需要通过蓝牙PAN获取网络服务时主动断开连接的场景。
- 可通过订阅[on('connectionStateChange')](js-apis-bluetooth-baseProfile.md#baseprofileonconnectionstatechange)事件来感知断开是否成功。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.ACCESS_BLUETOOTH

**系统能力**：SystemCapability.Communication.Bluetooth.Core

**模型约束**：此接口仅可在Stage模型下使用。

**ArkTS-Dyn起始版本**：10

**ArkTS-Sta起始版本**：26.1.0

**参数**：

| 参数名    | 类型     | 必填   | 说明      |
| ------ | ------ | ---- | ------- |
| deviceId | string | 是    | 远端设备地址，例如："11:22:33:44:55:66"。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码说明文档](../errorcode-universal.md)和[蓝牙服务子系统错误码](errorcode-bluetoothManager.md)。

| 错误码ID | 错误信息 |
| -------- | ---------------------------- |
|201 | Permission denied.                 |
|202 | Non-system applications are not allowed to use system APIs. |
|401 | Invalid parameter. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed.                 |
|801 | Capability not supported.          |
|2900001 | Service stopped.                         |
|2900003 | Bluetooth disabled.                 |
|2900004 | Profile not supported.                |
|2900099 | Operation failed.                        |

**示例**：

```js
try {
    let panProfile: pan.PanProfile = pan.createPanProfile();
    panProfile.disconnect('11:22:33:44:55:66');
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```

### setTethering

setTethering(enable: boolean): void

本端作为NAP（网络接入点）角色时使用，用于设置网络共享状态。
- 当本端未启用网络共享能力时，作为PANU角色的对端设备无法连接本端的PAN服务。
- 调用该接口前，建议先调用[isTetheringOn](js-apis-bluetooth-pan.md#istetheringon)判断当前的网络共享状态。
- 开启网络共享状态后，可以通过订阅[on('connectionStateChange')](js-apis-bluetooth-baseProfile.md#baseprofileonconnectionstatechange)事件来感知作为PANU角色的对端设备的连接。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.ACCESS_BLUETOOTH 和 ohos.permission.MANAGE_BLUETOOTH

**系统能力**：SystemCapability.Communication.Bluetooth.Core

**模型约束**：此接口仅可在Stage模型下使用。

**ArkTS-Dyn起始版本**：10

**ArkTS-Sta起始版本**：26.1.0

**参数**：

| 参数名    | 类型     | 必填   | 说明      |
| ------ | ------ | ---- | ------- |
| enable | boolean | 是    | 是否启用网络共享。true表示启用网络共享，false表示不启用网络共享。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码说明文档](../errorcode-universal.md)和[蓝牙服务子系统错误码](errorcode-bluetoothManager.md)。

| 错误码ID | 错误信息 |
| -------- | ---------------------------- |
|201 | Permission denied.                 |
|202 | Non-system applications are not allowed to use system APIs. |
|401 | Invalid parameter. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed.                 |
|801 | Capability not supported.          |
|2900001 | Service stopped.                         |
|2900003 | Bluetooth disabled.                 |
|2900004 | Profile not supported.                |
|2900099 | Operation failed.                        |

**示例**：

```js
try {
    let panProfile: pan.PanProfile = pan.createPanProfile();
    panProfile.setTethering(false);
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```