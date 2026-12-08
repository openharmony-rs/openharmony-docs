# OH_CM_CredentialDetailList

```c
typedef struct OH_CM_CredentialDetailList {...} OH_CM_CredentialDetailList
```

## Overview

Defines a struct for the certificate credential detail list.

<!--Device-typedef struct OH_CM_CredentialDetailList {...} OH_CM_CredentialDetailList--><!--Device-typedef struct OH_CM_CredentialDetailList {...} OH_CM_CredentialDetailList-End-->

**System capability**: SystemCapability.Security.CertificateManager

**Since**: 22

**Related module**: [CertManagerType](capi-device-certificate-kit-certmanagertype.md)

**Header file**: [cm_native_type.h](capi-cm-native-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| uint32_t credentialCount | Number of certificate credential details.<br><!--Device-uint32_t credentialCount--><!--Device-uint32_t credentialCount-End--> |
| [OH_CM_Credential](capi-certmanagertype-oh-cm-credential.md) \*credential | Indicates the credential data.<br><!--Device-OH_CM_Credential *credential--><!--Device-OH_CM_Credential *credential-End--> |


