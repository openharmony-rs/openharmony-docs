# createAuthProvider（系统接口）

## 导入模块

```TypeScript
import { securityGuard } from '@ohos.security.securityGuard';
```

## createAuthProvider

```TypeScript
function createAuthProvider(callback: AuthProviderCallback, serviceId: string): AuthProvider
```

创建 AuthProvider 会话。同一进程最多 1 个 Provider 实例，全局最多 16 个。成功后 onClientStatusChanged 回调可收到已有客户端的信息。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.AUTH_SERVICE_ACCESS

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-securityGuard-function createAuthProvider(callback: AuthProviderCallback, serviceId: string): AuthProvider--><!--Device-securityGuard-function createAuthProvider(callback: AuthProviderCallback, serviceId: string): AuthProvider-End-->

**系统能力：** SystemCapability.Security.SecurityGuard

**系统接口：** 此接口为系统接口。

**参见：** [destroyAuthProvider](arkts-securityguardsystem-securityguard-destroyauthprovider-f-sys.md) 销毁 AuthProvider 会话。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [AuthProviderCallback](arkts-securityguardsystem-securityguard-authprovidercallback-i-sys.md) | 是 | Provider 回调接口。 |
| serviceId | string | 是 | 服务标识。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [AuthProvider](arkts-securityguardsystem-securityguard-authprovider-i-sys.md) | AuthProvider 实例。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [27000001](../../apis-security-guard-kit/errorcode-securityguard-sys.md#27000001-内部系统错误) | Internal system error. <br>The possible causes are as follows: <br>1. The inter-process IPC call fails. <br>2. The system service process is faulty. |
| [27000002](../../apis-security-guard-kit/errorcode-securityguard-sys.md#27000002-同进程阻断服务提供者实例数达上限) | Provider count of the current process has reached the upper limit. |
| [27000003](../../apis-security-guard-kit/errorcode-securityguard-sys.md#27000003-全局阻断服务提供者实例数达上限) | Global provider count has reached the upper limit. |
