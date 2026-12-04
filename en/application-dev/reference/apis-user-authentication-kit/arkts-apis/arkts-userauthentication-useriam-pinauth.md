# @ohos.userIAM.pinAuth(PIN authentication)

The **pinAuth** module is part of the OpenHarmony User Identity and Access Management(UserIAM) system and is dedicated to PIN authentication management. This module provides an interface for system applications to configure PIN authentication security policies.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-unnamed-declare namespace pinAuth--><!--Device-unnamed-declare namespace pinAuth-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { pinAuth } from '@kit.UserAuthenticationKit';
```

## Summary

<!--Del-->
### Functions(System API)

| Name | Description |
| --- | --- |
| [clearPinComplexityPolicy](arkts-userauthentication-pinauth-clearpincomplexitypolicy-f-sys.md#clearpincomplexitypolicy-1) | Clears the PIN complexity check policy. After the policy is cleared, PIN complexity check is not performed. |
| [clearPinDeletionDisabledState](arkts-userauthentication-pinauth-clearpindeletiondisabledstate-f-sys.md#clearpindeletiondisabledstate-1) | Clears the disabled status of the PIN deletion function. After the policy is cleared, the user can delete the PIN again. |
| [clearPinHistoryCheckRange](arkts-userauthentication-pinauth-clearpinhistorycheckrange-f-sys.md#clearpinhistorycheckrange-1) | This command is used to clear the historical PIN check range policy. After the policy is cleared, users can reuse any historical PIN when changing PINs. |
| [clearPinValidityPeriod](arkts-userauthentication-pinauth-clearpinvalidityperiod-f-sys.md#clearpinvalidityperiod-1) | Clears the PIN validity period policy. After the policy is cleared, the PIN will no longer expire. |
| [getPinComplexityPolicy](arkts-userauthentication-pinauth-getpincomplexitypolicy-f-sys.md#getpincomplexitypolicy-1) | Obtains the PIN complexity check policy and description. If the individual configuration of the specified user exists, the individual configuration is returned. Otherwise, the global configuration is returned. |
| [getPinDeletionDisabledState](arkts-userauthentication-pinauth-getpindeletiondisabledstate-f-sys.md#getpindeletiondisabledstate-1) | Obtains the disabling status of the PIN deletion function. |
| [getPinHistoryCheckRange](arkts-userauthentication-pinauth-getpinhistorycheckrange-f-sys.md#getpinhistorycheckrange-1) | Gets the number of recent historical PINs to check when changing PINs. If the individual configuration of the specified user exists, the individual configuration is returned. Otherwise, the global configuration is returned. |
| [getPinValidityPeriod](arkts-userauthentication-pinauth-getpinvalidityperiod-f-sys.md#getpinvalidityperiod-1) | Obtains the validity period of the PIN. If the individual configuration of the specified user exists, the individual configuration is returned. Otherwise, the global configuration is returned. |
| [setPinComplexityPolicy](arkts-userauthentication-pinauth-setpincomplexitypolicy-f-sys.md#setpincomplexitypolicy-1) | Set the PIN complexity check policy and description. After the policy is set, the new registered and modified PINs must match the specified complexity regular expression. |
| [setPinDeletionDisabledState](arkts-userauthentication-pinauth-setpindeletiondisabledstate-f-sys.md#setpindeletiondisabledstate-1) | Disables the PIN deletion function. After the policy is set, the user cannot delete the PIN code when the feature is disabled. |
| [setPinHistoryCheckRange](arkts-userauthentication-pinauth-setpinhistorycheckrange-f-sys.md#setpinhistorycheckrange-1) | Sets the number of recent history PINs to check when changing PINs. After the policy is set, users cannot reuse the specified number of recent history PINs when changing PINs. |
| [setPinValidityPeriod](arkts-userauthentication-pinauth-setpinvalidityperiod-f-sys.md#setpinvalidityperiod-1) | Set the validity period of the PIN. After the policy is set, when the PIN expires, a security message is displayed, asking the user to reset the PIN. |
<!--DelEnd-->

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [PinComplexityPolicy](arkts-userauthentication-pinauth-pincomplexitypolicy-i-sys.md) | PIN complexity check policy and description. |
<!--DelEnd-->
