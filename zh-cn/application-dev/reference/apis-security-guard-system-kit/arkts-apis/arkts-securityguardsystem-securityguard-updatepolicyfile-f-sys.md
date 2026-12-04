# updatePolicyFile（系统接口）

## 导入模块

```TypeScript
import { securityGuard } from '@ohos.security.securityGuard';
```

## updatePolicyFile

```TypeScript
function updatePolicyFile(policyFile: PolicyFile): Promise<void>
```

Update the policy file.

**起始版本：** 12

**需要权限：** ohos.permission.MANAGE_SECURITY_GUARD_CONFIG

<!--Device-securityGuard-function updatePolicyFile(policyFile: PolicyFile): Promise<void>--><!--Device-securityGuard-function updatePolicyFile(policyFile: PolicyFile): Promise<void>-End-->

**系统能力：** SystemCapability.Security.SecurityGuard

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| policyFile | [PolicyFile](arkts-securityguardsystem-securityguard-policyfile-i-sys.md) | 是 | Indicates the policy file information. |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | the promise returned by the function. |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | check permission fail. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | non-system application uses the system API. |
| [401](../../errorcode-universal.md#401-函数参数数量或参数类型不匹配) | invalid parameters. Possible causes:     1. Mandatory parameters are left unspecified.     2. Incorrect parameter types.     3. Parameter verification failed. |
