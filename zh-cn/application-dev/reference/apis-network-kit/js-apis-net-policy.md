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