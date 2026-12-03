# @ohos.userIAM.pinAuth(PIN码认证)

**pinAuth**模块是OpenHarmony用户身份和访问管理（UserIAM）体系的组成部分，专用于PIN认证管理。本模块提供系统应用配置PIN码认证安全策略的接口。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-unnamed-declare namespace pinAuth--><!--Device-unnamed-declare namespace pinAuth-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { pinAuth } from '@kit.UserAuthenticationKit';
```

## 汇总

<!--Del-->
### 函数（系统接口）

| 名称 | 说明 |
| --- | --- |
| [clearPinComplexityPolicy](arkts-userauthentication-pinauth-clearpincomplexitypolicy-f-sys.md#clearpincomplexitypolicy-1) | 清除PIN码复杂度检查策略。清除策略后，将不再进行PIN码复杂度检查。 |
| [clearPinDeletionDisabledState](arkts-userauthentication-pinauth-clearpindeletiondisabledstate-f-sys.md#clearpindeletiondisabledstate-1) | 清除PIN码删除功能的禁用状态。清除策略后，用户可以重新删除PIN码。 |
| [clearPinHistoryCheckRange](arkts-userauthentication-pinauth-clearpinhistorycheckrange-f-sys.md#clearpinhistorycheckrange-1) | 清除PIN码历史检查范围策略。清除策略后，用户在更改PIN码时可以重用任何历史PIN码。 |
| [clearPinValidityPeriod](arkts-userauthentication-pinauth-clearpinvalidityperiod-f-sys.md#clearpinvalidityperiod-1) | 清除PIN码有效期策略。清除策略后，PIN码将不再过期。 |
| [getPinComplexityPolicy](arkts-userauthentication-pinauth-getpincomplexitypolicy-f-sys.md#getpincomplexitypolicy-1) | 获取PIN码复杂度检查策略和描述。如果存在指定用户的个体配置，则返回个体配置；否则返回全局配置。 |
| [getPinDeletionDisabledState](arkts-userauthentication-pinauth-getpindeletiondisabledstate-f-sys.md#getpindeletiondisabledstate-1) | 获取PIN码删除功能的禁用状态。 |
| [getPinHistoryCheckRange](arkts-userauthentication-pinauth-getpinhistorycheckrange-f-sys.md#getpinhistorycheckrange-1) | 获取更改PIN码时要检查的最近历史PIN码数。如果存在指定用户的个体配置，则返回个体配置；否则返回全局配置。 |
| [getPinValidityPeriod](arkts-userauthentication-pinauth-getpinvalidityperiod-f-sys.md#getpinvalidityperiod-1) | 获取PIN码有效期。如果存在指定用户的个体配置，则返回个体配置；否则返回全局配置。 |
| [setPinComplexityPolicy](arkts-userauthentication-pinauth-setpincomplexitypolicy-f-sys.md#setpincomplexitypolicy-1) | 设置PIN码复杂度检查策略和描述信息。设置策略后，用户新注册和修改的PIN码必须匹配指定的复杂度正则表达式。 |
| [setPinDeletionDisabledState](arkts-userauthentication-pinauth-setpindeletiondisabledstate-f-sys.md#setpindeletiondisabledstate-1) | 设置PIN码删除功能的禁用状态。设置策略后，功能禁用时用户无法删除PIN码。 |
| [setPinHistoryCheckRange](arkts-userauthentication-pinauth-setpinhistorycheckrange-f-sys.md#setpinhistorycheckrange-1) | 设置更改PIN码时要检查的最近历史PIN码数。设置策略后，用户更改PIN码时不能重用指定数量的最近历史PIN码。 |
| [setPinValidityPeriod](arkts-userauthentication-pinauth-setpinvalidityperiod-f-sys.md#setpinvalidityperiod-1) | 设置PIN码有效期。设置策略后，当PIN码过期时，会弹出安全提示要求用户重置PIN码。 |
<!--DelEnd-->

<!--Del-->
### 接口（系统接口）

| 名称 | 说明 |
| --- | --- |
| [PinComplexityPolicy](arkts-userauthentication-pinauth-pincomplexitypolicy-i-sys.md) | PIN码复杂度检查策略及说明。 |
<!--DelEnd-->
