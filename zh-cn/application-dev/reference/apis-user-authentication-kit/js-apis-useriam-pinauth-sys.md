# @ohos.userIAM.pinAuth (PIN认证管理)(系统接口)

<!--Kit: User Authentication Kit-->
<!--Subsystem: UserIAM-->
<!--Owner: @WALL_EYE-->
<!--Designer: @lichangting518-->
<!--Tester: @jane_lz-->
<!--Adviser: @zengyawen-->

**pinAuth**模块是OpenHarmony用户身份认证和访问控制管理（UserIAM）体系的组成部分，专用于PIN认证管理。本模块提供系统应用配置PIN码认证的安全策略接口。

该模块主要用于以下场景：
- 系统应用需要设置PIN码有效期，当PIN码过期时提示用户重置密码。
- 系统应用需要禁止用户删除PIN码，保证密码凭据始终存在。
- 系统应用需要设置PIN码历史检查范围，限制用户修改的PIN码不得跟最近若干个历史PIN码重复。
- 系统应用需要设置PIN码复杂度检查策略，约束用户创建或修改锁屏密码时必须满足复杂度要求。
- 设置界面需要查询当前已生效的PIN码策略并回显。

**起始版本：** 26.1.0
> **说明：**
>
> - 本模块同时支持ArkTS-Dyn、ArkTS-Sta。
> - 本模块接口为系统接口。
> - 本模块各接口均支持全局配置和个体配置。未传入用户ID（userId）时，配置、查询或清除的是全局配置；传入用户ID时，配置、查询或清除的是该用户的个体配置。个体配置优先于全局配置，不存在个体配置时使用全局配置。

## 关键Class/Interface介绍

### 核心接口类型

- **[PinComplexityPolicy](#pincomplexitypolicy)**：PIN码复杂度检查策略接口，包含复杂度检查正则表达式和策略说明。

### 核心函数类型

- **[pinAuth.setPinValidityPeriod](#pinauthsetpinvalidityperiod)**：设置PIN码有效期。
- **[pinAuth.getPinValidityPeriod](#pinauthgetpinvalidityperiod)**：查询PIN码有效期。
- **[pinAuth.clearPinValidityPeriod](#pinauthclearpinvalidityperiod)**：清除PIN码有效期策略。
- **[pinAuth.setPinDeletionDisabledState](#pinauthsetpindeletiondisabledstate)**：设置PIN码删除功能的禁用状态。
- **[pinAuth.getPinDeletionDisabledState](#pinauthgetpindeletiondisabledstate)**：查询PIN码删除功能的禁用状态。
- **[pinAuth.clearPinDeletionDisabledState](#pinauthclearpindeletiondisabledstate)**：清除PIN码删除功能的禁用状态。
- **[pinAuth.setPinHistoryCheckRange](#pinauthsetpinhistorycheckrange)**：设置PIN码历史检查范围。
- **[pinAuth.getPinHistoryCheckRange](#pinauthgetpinhistorycheckrange)**：查询PIN码历史检查范围。
- **[pinAuth.clearPinHistoryCheckRange](#pinauthclearpinhistorycheckrange)**：清除PIN码历史检查范围策略。
- **[pinAuth.setPinComplexityPolicy](#pinauthsetpincomplexitypolicy)**：设置PIN码复杂度检查策略。
- **[pinAuth.getPinComplexityPolicy](#pinauthgetpincomplexitypolicy)**：查询PIN码复杂度检查策略。
- **[pinAuth.clearPinComplexityPolicy](#pinauthclearpincomplexitypolicy)**：清除PIN码复杂度检查策略。

## API组合使用关系说明

使用pinAuth模块的典型流程如下：

```ts
// 以下为阐述调用逻辑的伪代码，仅提供步骤说明，不提供详细的可执行代码。
// 1. 设置PIN码有效期（例如7天）。
pinAuth.setPinValidityPeriod(7 * 24 * 60 * 60 * 1000, userId);

// 2. 设置PIN码复杂度检查策略。
pinAuth.setPinComplexityPolicy({
  complexityReg: '^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[^\\w]).{8,}$',
  policyDescription: '密码长度至少8位，且需包含大写字母、小写字母、数字和特殊字符'
}, userId);

// 3. 禁止用户删除PIN码。
pinAuth.setPinDeletionDisabledState(true, userId);

// 4. 设置PIN码历史检查范围（例如最近5次）。
pinAuth.setPinHistoryCheckRange(5, userId);

// 5. 清除PIN码历史检查范围策略。
pinAuth.clearPinHistoryCheckRange(userId);

// 6. 清除PIN码有效期策略。
pinAuth.clearPinValidityPeriod(userId);

// 7. 清除PIN码删除功能的禁用状态。
pinAuth.clearPinDeletionDisabledState(userId);

// 8. 清除PIN码复杂度检查策略。
pinAuth.clearPinComplexityPolicy(userId);

// 9. 查询当前生效的策略，供设置界面回显。
let validityPeriod = pinAuth.getPinValidityPeriod(userId);
let deletionDisabled = pinAuth.getPinDeletionDisabledState(userId);
let historyRange = pinAuth.getPinHistoryCheckRange(userId);
let complexityPolicy = pinAuth.getPinComplexityPolicy(userId);
```

## 导入模块

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
```

## PinComplexityPolicy

PIN码复杂度检查策略及说明。用于定义用户新注册或修改锁屏PIN码时必须满足的复杂度规则，以及该规则的说明信息。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| complexityReg | string | 否 | 否 | PIN码复杂度检查正则表达式。策略设置成功后，用户新注册和修改的PIN码必须匹配该正则表达式，否则检查不通过。 |
| policyDescription | string | 否 | 否 | PIN码复杂度策略说明。用于说明该复杂度规则的具体要求，便于向用户或管理员展示。 |

## pinAuth.setPinValidityPeriod

ArkTS-Dyn: setPinValidityPeriod(validityPeriod: number, userId?: number): void

ArkTS-Sta: setPinValidityPeriod(validityPeriod: long, userId?: int): void

设置PIN码有效期。设置策略后，当PIN码过期时，会弹出安全提示要求用户重置PIN码。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**需要权限：** ohos.permission.USE_USER_ACCESS_MANAGER

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| validityPeriod | ArkTS-Dyn: number<br>ArkTS-Sta: long | 是 | PIN码有效时间。合法有效值为大于0并且小于2的50次方。<br>单位：毫秒。 |
| userId | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 |  用户ID。如果该参数未传入，则为全局配置；否则为指定用户的个体配置。个体配置优先于全局配置；不存在个体配置时，使用全局配置。<br>取值限定为整数。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息 |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**示例：**

ArkTS-Dyn示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

// PIN有效期，单位为毫秒，此处设置为7天。
let validityPeriod: number = 7 * 24 * 60 * 60 * 1000;
// 用户ID，策略对该用户生效；不传入该参数时配置全局策略。
let userId: number = 100;

try {
  pinAuth.setPinValidityPeriod(validityPeriod, userId);
  console.info('set pin validity period successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to set pin validity period. Code: ${err.code}, message: ${err.message}`);
}
```

ArkTS-Sta示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@ohos.base';

// PIN有效期，单位为毫秒，此处设置为7天。
let validityPeriod: long = 604800000;
// 用户ID，策略对该用户生效；不传入该参数时配置全局策略。
let userId: int = 100;

try {
  pinAuth.setPinValidityPeriod(validityPeriod, userId);
  console.info('set pin validity period successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to set pin validity period. Code: ${err.code}, message: ${err.message}`);
}
```

## pinAuth.getPinValidityPeriod

ArkTS-Dyn: getPinValidityPeriod(userId?: number): number | undefined

ArkTS-Sta: getPinValidityPeriod(userId?: int): long | undefined

获取PIN码有效期。如果存在指定用户的个体配置，则返回个体配置；否则返回全局配置。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**需要权限：** ohos.permission.USE_USER_ACCESS_MANAGER

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| userId | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 用户ID。如果该参数未传入，则查询全局配置；否则查询指定用户的个体配置。个体配置优先于全局配置；不存在个体配置时，使用全局配置。<br>取值限定为整数。 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| ArkTS-Dyn: number \| undefined<br>ArkTS-Sta: long \| undefined | 用户ID。如果该参数未传入，则查询全局配置；否则查询指定用户的个体配置。个体配置优先于全局配置；不存在个体配置时，使用全局配置。<br>取值限定为整数。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息 |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**示例：**

ArkTS-Dyn示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userId: number = 100;

try {
  let validityPeriod: number | undefined = pinAuth.getPinValidityPeriod(userId);
  if (validityPeriod === undefined) {
    console.info('pin validity period is not set.');
  } else {
    console.info(`pin validity period is ${validityPeriod} ms.`);
  }
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to get pin validity period. Code: ${err.code}, message: ${err.message}`);
}
```

ArkTS-Sta示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@ohos.base';

let userId: int = 100;

try {
  let validityPeriod: long | undefined = pinAuth.getPinValidityPeriod(userId);
  if (validityPeriod === undefined) {
    console.info('pin validity period is not set.');
  } else {
    console.info(`pin validity period is ${validityPeriod} ms.`);
  }
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to get pin validity period. Code: ${err.code}, message: ${err.message}`);
}
```

## pinAuth.clearPinValidityPeriod

ArkTS-Dyn: clearPinValidityPeriod(userId?: number): void

ArkTS-Sta: clearPinValidityPeriod(userId?: int): void

清除PIN有效期策略。策略清除后，PIN将不再过期。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**需要权限：** ohos.permission.USE_USER_ACCESS_MANAGER

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| userId | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 用户ID。如果该参数未传入，则清除全局配置；否则清除指定用户的个体配置。<br>取值限定为整数。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息 |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**示例：**

ArkTS-Dyn示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userId: number = 100;

try {
  pinAuth.clearPinValidityPeriod(userId);
  console.info('clear pin validity period successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to clear pin validity period. Code: ${err.code}, message: ${err.message}`);
}
```

ArkTS-Sta示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@ohos.base';

let userId: int = 100;

try {
  pinAuth.clearPinValidityPeriod(userId);
  console.info('clear pin validity period successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to clear pin validity period. Code: ${err.code}, message: ${err.message}`);
}
```

## pinAuth.setPinDeletionDisabledState

ArkTS-Dyn: setPinDeletionDisabledState(isDisabled: boolean, userId?: number): void

ArkTS-Sta: setPinDeletionDisabledState(isDisabled: boolean, userId?: int): void

设置PIN码删除功能的禁用状态。设置策略后，功能禁用时用户无法删除PIN码。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**需要权限：** ohos.permission.USE_USER_ACCESS_MANAGER

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| isDisabled | boolean | 是 | 是否禁用PIN码删除功能。true表示禁止使用PIN码删除功能。false表示允许使用PIN码删除功能。 |
| userId | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 用户ID。如果该参数未传入，则为全局配置；否则为指定用户的个体配置。个体配置优先于全局配置；不存在个体配置时，使用全局配置。<br>取值限定为整数。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息 |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**示例：**

ArkTS-Dyn示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userId: number = 100;

try {
  // 禁止用户删除PIN。
  pinAuth.setPinDeletionDisabledState(true, userId);
  console.info('set pin deletion disabled state successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to set pin deletion disabled state. Code: ${err.code}, message: ${err.message}`);
}
```

ArkTS-Sta示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@ohos.base';

let userId: int = 100;

try {
  // 禁止用户删除PIN。
  pinAuth.setPinDeletionDisabledState(true, userId);
  console.info('set pin deletion disabled state successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to set pin deletion disabled state. Code: ${err.code}, message: ${err.message}`);
}
```

## pinAuth.getPinDeletionDisabledState

ArkTS-Dyn: getPinDeletionDisabledState(userId?: number): boolean | undefined

ArkTS-Sta: getPinDeletionDisabledState(userId?: int): boolean | undefined

获取PIN码删除功能的禁用状态。如果存在指定用户的个体配置，则返回个体配置；否则返回全局配置。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**需要权限：** ohos.permission.USE_USER_ACCESS_MANAGER

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| userId | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 用户ID。如果该参数未传入，则查询全局配置；否则查询指定用户的个体配置。个体配置优先于全局配置；不存在个体配置时，使用全局配置。<br>取值限定为整数。 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| boolean \| undefined | 如果禁用PIN码删除功能，则返回true；否则返回false。如果个体配置和全局配置均未设置，则返回undefined。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息 |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**示例：**

ArkTS-Dyn示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userId: number = 100;

try {
  let isDisabled: boolean | undefined = pinAuth.getPinDeletionDisabledState(userId);
  if (isDisabled === undefined) {
    console.info('pin deletion disabled state is not set.');
  } else {
    console.info(`pin deletion disabled state is ${isDisabled}.`);
  }
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to get pin deletion disabled state. Code: ${err.code}, message: ${err.message}`);
}
```

ArkTS-Sta示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@ohos.base';

let userId: int = 100;

try {
  let isDisabled: boolean | undefined = pinAuth.getPinDeletionDisabledState(userId);
  if (isDisabled === undefined) {
    console.info('pin deletion disabled state is not set.');
  } else {
    console.info(`pin deletion disabled state is ${isDisabled}.`);
  }
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to get pin deletion disabled state. Code: ${err.code}, message: ${err.message}`);
}
```

## pinAuth.clearPinDeletionDisabledState

ArkTS-Dyn: clearPinDeletionDisabledState(userId?: number): void

ArkTS-Sta: clearPinDeletionDisabledState(userId?: int): void

清除PIN码删除功能的禁用状态。清除策略后，用户可以重新删除PIN码。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**需要权限：** ohos.permission.USE_USER_ACCESS_MANAGER

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| userId | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 用户ID。如果该参数未传入，则清除全局配置；否则清除指定用户的个体配置。<br>取值限定为整数。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息 |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**示例：**

ArkTS-Dyn示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userId: number = 100;

try {
  pinAuth.clearPinDeletionDisabledState(userId);
  console.info('clear pin deletion disabled state successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to clear pin deletion disabled state. Code: ${err.code}, message: ${err.message}`);
}
```

ArkTS-Sta示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@ohos.base';

let userId: int = 100;

try {
  pinAuth.clearPinDeletionDisabledState(userId);
  console.info('clear pin deletion disabled state successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to clear pin deletion disabled state. Code: ${err.code}, message: ${err.message}`);
}
```

## pinAuth.setPinHistoryCheckRange

ArkTS-Dyn: setPinHistoryCheckRange(historyRange: number, userId?: number): void

ArkTS-Sta: setPinHistoryCheckRange(historyRange: int, userId?: int): void

设置更改PIN码时要检查的最近历史PIN码数。设置策略后，用户更改PIN码时不能重用指定数量的最近历史PIN码。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**需要权限：** ohos.permission.USE_USER_ACCESS_MANAGER

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| historyRange | ArkTS-Dyn: number<br>ArkTS-Sta: int | 是 | 要检查的最近历史PIN码的数量。取值范围为1~5。<br>取值限定为整数。 |
| userId | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 用户ID。如果该参数未传入，则为全局配置；否则为指定用户的个体配置。个体配置优先于全局配置；不存在个体配置时，使用全局配置。<br>取值限定为整数。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息 |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**示例：**

ArkTS-Dyn示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userId: number = 100;
// PIN历史校验范围，设置为5表示用户修改PIN时不能重复使用最近5次的历史PIN。
let historyRange: number = 5;

try {
  pinAuth.setPinHistoryCheckRange(historyRange, userId);
  console.info('set pin history check range successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to set pin history check range. Code: ${err.code}, message: ${err.message}`);
}
```

ArkTS-Sta示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@ohos.base';

let userId: int = 100;
// PIN历史校验范围，设置为5表示用户修改PIN时不能重复使用最近5次的历史PIN。
let historyRange: int = 5;

try {
  pinAuth.setPinHistoryCheckRange(historyRange, userId);
  console.info('set pin history check range successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to set pin history check range. Code: ${err.code}, message: ${err.message}`);
}
```

## pinAuth.getPinHistoryCheckRange

ArkTS-Dyn: getPinHistoryCheckRange(userId?: number): number | undefined

ArkTS-Sta: getPinHistoryCheckRange(userId?: int): int | undefined

获取更改PIN码时要检查的最近历史PIN码数。如果存在指定用户的个体配置，则返回个体配置；否则返回全局配置。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**需要权限：** ohos.permission.USE_USER_ACCESS_MANAGER

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| userId | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 用户ID。如果该参数未传入，则查询全局配置；否则查询指定用户的个体配置。个体配置优先于全局配置；不存在个体配置时，使用全局配置。<br>取值限定为整数。 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| ArkTS-Dyn: number \| undefined<br>ArkTS-Sta: int \| undefined | 要检查的最近历史PIN码数。如果个体配置和全局配置均未设置，则返回undefined。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息 |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**示例：**

ArkTS-Dyn示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userId: number = 100;

try {
  let historyRange: number | undefined = pinAuth.getPinHistoryCheckRange(userId);
  if (historyRange === undefined) {
    console.info('pin history check range is not set.');
  } else {
    console.info(`pin history check range is ${historyRange}.`);
  }
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to get pin history check range. Code: ${err.code}, message: ${err.message}`);
}
```

ArkTS-Sta示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@ohos.base';

let userId: int = 100;

try {
  let historyRange: int | undefined = pinAuth.getPinHistoryCheckRange(userId);
  if (historyRange === undefined) {
    console.info('pin history check range is not set.');
  } else {
    console.info(`pin history check range is ${historyRange}.`);
  }
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to get pin history check range. Code: ${err.code}, message: ${err.message}`);
}
```

## pinAuth.clearPinHistoryCheckRange

ArkTS-Dyn: clearPinHistoryCheckRange(userId?: number): void

ArkTS-Sta: clearPinHistoryCheckRange(userId?: int): void

清除PIN码历史检查范围策略。清除策略后，用户在更改PIN码时可以重用任何历史PIN码。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**需要权限：** ohos.permission.USE_USER_ACCESS_MANAGER

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| userId | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 用户ID。如果该参数未传入，则清除全局配置；否则清除指定用户的个体配置。<br>取值限定为整数。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息 |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**示例：**

ArkTS-Dyn示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userId: number = 100;

try {
  pinAuth.clearPinHistoryCheckRange(userId);
  console.info('clear pin history check range successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to clear pin history check range. Code: ${err.code}, message: ${err.message}`);
}
```

ArkTS-Sta示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@ohos.base';

let userId: int = 100;

try {
  pinAuth.clearPinHistoryCheckRange(userId);
  console.info('clear pin history check range successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to clear pin history check range. Code: ${err.code}, message: ${err.message}`);
}
```

## pinAuth.setPinComplexityPolicy

ArkTS-Dyn: setPinComplexityPolicy(policy: PinComplexityPolicy, userId?: number): void

ArkTS-Sta: setPinComplexityPolicy(policy: PinComplexityPolicy, userId?: int): void

设置PIN码复杂度检查策略和描述信息。设置策略后，用户新注册和修改的PIN码必须匹配指定的复杂度正则表达式。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**需要权限：** ohos.permission.USE_USER_ACCESS_MANAGER

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| policy | [PinComplexityPolicy](#pincomplexitypolicy) | 是 | PIN码复杂度检查策略及说明。policy中的complexityReg和policyDescription不能为空。 |
| userId | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 用户ID。如果该参数未传入，则为全局配置；否则为指定用户的个体配置。个体配置优先于全局配置；不存在个体配置时，使用全局配置。<br>取值限定为整数。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息 |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**示例：**

ArkTS-Dyn示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userId: number = 100;
let policy: pinAuth.PinComplexityPolicy = {
  complexityReg: '^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[^\\w]).{8,}$',
  policyDescription: '密码长度至少8位，且需包含大写字母、小写字母、数字和特殊字符'
};

try {
  pinAuth.setPinComplexityPolicy(policy, userId);
  console.info('set pin complexity policy successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to set pin complexity policy. Code: ${err.code}, message: ${err.message}`);
}
```

ArkTS-Sta示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@ohos.base';

let userId: int = 100;
let policy: pinAuth.PinComplexityPolicy = {
  complexityReg: '^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[^\\w]).{8,}$',
  policyDescription: '密码长度至少8位，且需包含大写字母、小写字母、数字和特殊字符'
};

try {
  pinAuth.setPinComplexityPolicy(policy, userId);
  console.info('set pin complexity policy successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to set pin complexity policy. Code: ${err.code}, message: ${err.message}`);
}
```

## pinAuth.getPinComplexityPolicy

ArkTS-Dyn: getPinComplexityPolicy(userId?: number): PinComplexityPolicy | undefined

ArkTS-Sta: getPinComplexityPolicy(userId?: int): PinComplexityPolicy | undefined

获取PIN码复杂度检查策略和描述。如果存在指定用户的个体配置，则返回个体配置；否则返回全局配置。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**需要权限：** ohos.permission.USE_USER_ACCESS_MANAGER

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| userId | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 用户ID。如果该参数未传入，则查询全局配置；否则查询指定用户的个体配置。个体配置优先于全局配置；不存在个体配置时，使用全局配置。<br>取值限定为整数。 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| [PinComplexityPolicy](#pincomplexitypolicy) \| undefined | PIN码复杂度检查策略及说明。如果个体配置和全局配置均未设置，则返回undefined。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息 |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**示例：**

ArkTS-Dyn示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userId: number = 100;

try {
  let policy: pinAuth.PinComplexityPolicy | undefined = pinAuth.getPinComplexityPolicy(userId);
  if (policy === undefined) {
    console.info('pin complexity policy is not set.');
  } else {
    console.info(`pin complexity policy is ${policy.complexityReg}, description: ${policy.policyDescription}.`);
  }
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to get pin complexity policy. Code: ${err.code}, message: ${err.message}`);
}
```

ArkTS-Sta示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@ohos.base';

let userId: int = 100;

try {
  let policy: pinAuth.PinComplexityPolicy | undefined = pinAuth.getPinComplexityPolicy(userId);
  if (policy === undefined) {
    console.info('pin complexity policy is not set.');
  } else {
    console.info(`pin complexity policy is ${policy.complexityReg}, description: ${policy.policyDescription}.`);
  }
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to get pin complexity policy. Code: ${err.code}, message: ${err.message}`);
}
```

## pinAuth.clearPinComplexityPolicy

ArkTS-Dyn: clearPinComplexityPolicy(userId?: number): void

ArkTS-Sta: clearPinComplexityPolicy(userId?: int): void

清除PIN码复杂度检查策略。清除策略后，将不再进行PIN码复杂度检查。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**需要权限：** ohos.permission.USE_USER_ACCESS_MANAGER

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| userId | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 用户ID。如果该参数未传入，则清除全局配置；否则清除指定用户的个体配置。<br>取值限定为整数。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息 |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**示例：**

ArkTS-Dyn示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userId: number = 100;

try {
  pinAuth.clearPinComplexityPolicy(userId);
  console.info('clear pin complexity policy successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to clear pin complexity policy. Code: ${err.code}, message: ${err.message}`);
}
```

ArkTS-Sta示例：

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@ohos.base';

let userId: int = 100;

try {
  pinAuth.clearPinComplexityPolicy(userId);
  console.info('clear pin complexity policy successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to clear pin complexity policy. Code: ${err.code}, message: ${err.message}`);
}
```
