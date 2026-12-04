# setPinValidityPeriod（系统接口）

## 导入模块

```TypeScript
import { pinAuth } from '@kit.UserAuthenticationKit';
```

## setPinValidityPeriod

```TypeScript
function setPinValidityPeriod(validityPeriod: number, userId?: number): void
```

设置PIN码有效期。设置策略后，当PIN码过期时，会弹出安全提示要求用户重置PIN码。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.USE_USER_ACCESS_MANAGER

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-pinAuth-function setPinValidityPeriod(validityPeriod: long, userId?: int): void--><!--Device-pinAuth-function setPinValidityPeriod(validityPeriod: long, userId?: int): void-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| validityPeriod | number | 是 | PIN码有效时间。合法有效值为大于0并且小于2的50次方。<br>单位：毫秒。 |
| userId | number | 否 | 用户ID。如果该参数未传入，则为全局配置；否则为指定用户的个体配置。个体配置优先于全局配置；不存在个体配置时，使用全局配置。<br>取值限定为整数。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [12500002](../errorcode-useriam.md#12500002-身份认证系统通用错误码) | General operation error. |
| [12500008](../errorcode-useriam.md#12500008-参数校验失败) | The parameter is out of range. |
