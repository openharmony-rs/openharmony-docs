# @ohos.net.policy (网络策略管理)

<!--Kit: Network Kit-->
<!--Subsystem: Communication-->
<!--Owner: @wmyao_mm-->
<!--Designer: @guo-min_net-->
<!--Tester: @tongxilin-->
<!--Adviser: @zhang_yixin13-->

本模块提供网络策略管理能力，采用防火墙技术对用户使用数据流量进行控制管理。

> **说明：**
>
> 本模块仅适用于ArkTS-Dyn。
>
> 本模块首批接口从 API version 10 开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。


## 导入模块

```ts
import { policy } from '@kit.NetworkKit';
```

## NetBearType

type NetBearType = connection.NetBearType

网络类型。

**系统能力**：SystemCapability.Communication.NetManager.Core

| 类型   | 说明                                                         |
| ------ | ------------------------------------------------------------ |
| [connection.NetBearType](./js-apis-net-connection.md#netbeartype) | 网络类型。 |

## policy.showAppNetPolicySettings<sup>22+</sup>

showAppNetPolicySettings(context: Context): Promise\<void>

当需要设置当前应用能否使用Wi-Fi/蜂窝联网时，调用该接口可以打开当前应用的联网设置界面，以设置应用的联网权限。使用Promise异步回调。

**系统能力**：SystemCapability.Communication.NetManager.Core

**模型约束：** 此接口仅可在Stage模型下使用。

**设备行为差异**：该接口在Phone和Tablet设备中可正常调用，在其他设备调用不生效。


**参数：**

| 参数名 | 类型   | 必填 | 说明           |
| ------ | ------ | ---- | -------------- |
| context    | [Context](../apis-ability-kit/js-apis-inner-application-context.md) | 是   | Stage模型的应用上下文（仅支持UIAbilityContext和ExtensionContext）。 |

**返回值：**

| 类型                                                    | 说明                          |
| ------------------------------------------------------- | ----------------------------- |
| Promise\<void>  |Promise对象。无返回结果的Promise对象。|

**示例：**

>**说明：** 
>
>在本文档的示例中，通过this.context来获取UIAbilityContext，其中this代表继承自UIAbility的UIAbility实例。如需在页面中使用UIAbilityContext提供的能力，请参见[获取UIAbility的上下文信息](../../application-models/uiability-usage.md#获取uiability的上下文信息)。

<!--code_no_check-->
```ts
import { policy } from '@kit.NetworkKit';
import { common } from '@kit.AbilityKit';

let context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
policy.showAppNetPolicySettings(context).then(() => {
    console.info("showAppNetPolicySettings success");
}).catch(() => {
    console.error("showAppNetPolicySettings failed");
    }
)
```

## policy.getNetAccessPolicy

getNetAccessPolicy(): Promise\<NetAccessPolicy>

查询自身应用的联网策略（是否允许使用蜂窝、Wi-Fi网络上网），可在设备中“设置 > 移动网络 > 流量管理 > 应用联网”中查看。使用Promise异步回调。

**起始版本：** 26.0.0

**系统能力**：SystemCapability.Communication.NetManager.Core

**模型约束：** 此接口仅可在Stage模型下使用。

**返回值：**

| 类型                                                    | 说明                          |
| ------------------------------------------------------- | ----------------------------- |
| Promise\<[NetAccessPolicy](#netaccesspolicy)>  |Promise对象。返回应用自身联网策略。|

**错误码：**

以下错误码的详细介绍参见[策略管理错误码](errorcode-net-policy.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error, such as nullptr.    |


**示例：**
```ts
import { policy } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

policy.getNetAccessPolicy().then((policyInfo: policy.NetAccessPolicy) => {
  console.info(`getNetAccessPolicy success. WiFi: ${policyInfo.allowWiFi}, Cellular: ${policyInfo.allowCellular}`);
}).catch((err: BusinessError) => {
  console.error(`getNetAccessPolicy fail. error info: ${err.code} - ${err.message}`);
});
```

## policy.setAppNetAccessPolicy
 
setAppNetAccessPolicy(policy: NetAccessPolicy): Promise\<void>
 
设置本应用的联网策略（是否允许使用Wi-Fi、蜂窝网络上网）。使用Promise异步回调。
 
> **说明：**
>
> - 本策略与用户设置叠加生效：若用户已在设置中禁止本应用使用对应类型的网络，无论本接口如何设置，本应用仍无法使用该网络。
> - 本策略仅保存在内存中，不会修改用户设置的联网策略，应用进程退出后失效。
> - 本接口设置成功并不代表策略实际生效，实际生效的策略可通过[getAppNetAccessPolicy](#policygetappnetaccesspolicy)查询。
 
**ArkTS-Dyn起始版本：** 26.1.0
 
**ArkTS-Sta起始版本：** 26.1.0
 
**系统能力：** SystemCapability.Communication.NetManager.Core
 
**模型约束：** 此接口仅可在Stage模型下使用。
 
**参数：**
 
| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ------------------------- |
| policy | [NetAccessPolicy](#netaccesspolicy) | 是 | 待设置的联网策略。 |
 
**返回值：**
 
| 类型 | 说明 |
| ------------------------------------------------------- | ----------------------------- |
| Promise\<void>  |Promise对象。无返回结果。|
 
**错误码：**
 
以下错误码的详细介绍请参见[网络策略管理错误码](errorcode-net-policy.md)。
 
| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |
 
**示例：**
```ts
import { policy } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';
 
let policyInfo: policy.NetAccessPolicy = { allowWiFi: true, allowCellular: false };
policy.setAppNetAccessPolicy(policyInfo).then(() => {
  console.info("setAppNetAccessPolicy success");
}).catch((err: BusinessError) => {
  console.error(`setAppNetAccessPolicy fail. error info: ${err.code} - ${err.message}`);
});
```
 
## policy.getAppNetAccessPolicy
 
getAppNetAccessPolicy(): Promise\<NetAccessPolicy>
 
查询本应用当前实际生效的联网策略（用户设置策略与本应用自设策略的叠加结果）。使用Promise异步回调。
 
> **说明：**
>
> - 实际生效策略为用户设置策略与本应用自设策略的叠加：两者均允许使用对应类型的网络时，本应用才可使用该网络。
> - 用户未设置且本应用未调用[setAppNetAccessPolicy](#policysetappnetaccesspolicy)时，默认允许使用对应类型的网络。
 
**ArkTS-Dyn起始版本：** 26.1.0
 
**ArkTS-Sta起始版本：** 26.1.0
 
**系统能力：** SystemCapability.Communication.NetManager.Core
 
**模型约束：** 此接口仅可在Stage模型下使用。
 
**返回值：**
 
| 类型 | 说明 |
| ------------------------------------------------------- | ----------------------------- |
| Promise\<[NetAccessPolicy](#netaccesspolicy)>  |Promise对象，返回本应用当前实际生效的联网策略。|
 
**错误码：**
 
以下错误码的详细介绍请参见[网络策略管理错误码](errorcode-net-policy.md)。
 
| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |
 
**示例：**
```ts
import { policy } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';
 
policy.getAppNetAccessPolicy().then((policyInfo: policy.NetAccessPolicy) => {
  console.info(`getAppNetAccessPolicy success. WiFi: ${policyInfo.allowWiFi}, Cellular: ${policyInfo.allowCellular}`);
}).catch((err: BusinessError) => {
  console.error(`getAppNetAccessPolicy fail. error info: ${err.code} - ${err.message}`);
});
```

## policy.onAppNetAccessPolicyChange

onAppNetAccessPolicyChange(callback: Callback\<[NetAccessPolicy](#netaccesspolicy)>): void

注册应用自身联网访问策略发生改变时的回调，应用仅能感知自身联网访问策略的变化。当用户通过**设置** > **移动网络** > **流量管理** > **应用联网**修改联网权限时触发回调通知，返回应用最新的联网访问策略。每次注册将替换此前注册的回调，同一事件仅最后一次注册的回调生效。注册本事件不会立即回调当前联网访问策略，如需获取当前联网策略，请调用[getNetAccessPolicy()](#policygetnetaccesspolicy)。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名   | 类型                                              | 必填 | 说明                                                         |
| -------- | ------------------------------------------------- | ---- | ------------------------------------------------------------ |
| callback | Callback\<[NetAccessPolicy](#netaccesspolicy)> | 是   | 回调函数，返回应用最新的联网策略。 |

**错误码：**

以下错误码的详细介绍请参见[策略管理错误码](errorcode-net-policy.md)。

| 错误码ID | 错误信息                                 |
| -------- | ---------------------------------------- |
| 2100001  | Invalid parameter value.                 |
| 2100002  | Failed to connect to the service.        |
| 2100003  | System internal error, such as nullptr.  |

**示例：**
```ts
import { policy } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let callback = (data: policy.NetAccessPolicy) => {
  console.info(`allowWiFi: ${data.allowWiFi}, allowCellular: ${data.allowCellular}`);
};

try {
  policy.onAppNetAccessPolicyChange(callback);
} catch (err) {
  console.error(`onAppNetAccessPolicyChange fail. error info: ${error.code} -  ${error.message}`);
}
```

## policy.offAppNetAccessPolicyChange

offAppNetAccessPolicyChange(callback?: Callback\<[NetAccessPolicy](#netaccesspolicy)>): void

注销应用自身联网访问策略发生改变时的回调。若指定callback，仅注销指定的回调；若不指定callback，则注销所有已注册的回调；指定的回调未注册过时，本次操作会被忽略，不产生错误。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名   | 类型                                              | 必填 | 说明                                                         |
| -------- | ------------------------------------------------- | ---- | ------------------------------------------------------------ |
| callback | Callback\<[NetAccessPolicy](#netaccesspolicy)> | 否   | 需注销的回调函数。若指定该参数，仅注销指定的回调；若不指定，则注销所有已注册的回调。 |

**错误码：**

以下错误码的详细介绍请参见[策略管理错误码](errorcode-net-policy.md)。

| 错误码ID | 错误信息                                 |
| -------- | ---------------------------------------- |
| 2100001  | Invalid parameter value.                 |
| 2100002  | Failed to connect to the service.        |
| 2100003  | System internal error, such as nullptr.  |

**示例：**
```ts
import { policy } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let callback = (data: policy.NetAccessPolicy) => {
  console.info(`allowWiFi: ${data.allowWiFi}, allowCellular: ${data.allowCellular}`);
};

try {
  policy.offAppNetAccessPolicyChange(callback); // 注销指定的回调
  policy.offAppNetAccessPolicyChange(); // 注销所有已注册的回调
} catch (err) {
  console.error(`offAppNetAccessPolicyChange fail. error info: ${JSON.stringify(err as BusinessError)}`);
}
```


## NetAccessPolicy

应用联网策略信息。

**ArkTS-Dyn起始版本：** 26.0.0
 
**ArkTS-Sta起始版本：** 26.0.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

| 名称 | 类型   | 只读 | 可选 | 说明 |
| ------ | ------ | --- |---|------------------------- |
| allowWiFi    | boolean | 否 | 否 |是否允许使用Wi-Fi网络上网。<br>true：允许使用Wi-Fi网络上网。<br>false： 不允许使用Wi-Fi网络上网。|
| allowCellular  | boolean | 否 | 否 |是否允许使用蜂窝网络上网。<br>true：允许使用蜂窝网络上网。<br>false： 不允许使用蜂窝网络上网。 |