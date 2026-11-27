# OH_Huks_KeyMaterialDh

<!--Kit: Universal Keystore Kit-->
<!--Subsystem: Security-->
<!--Owner: @wutiantian-gitee-->
<!--Designer: @HighLowWorld-->
<!--Tester: @wxy1234564846-->
<!--Adviser: @zengyawen-->
<!-- md-trans-meta sourceCommit=468ab5f7accdccdf343564eec4f81dc91e1f23aa translatedAt=2026-11-23T08:20:38.137Z pushedAt=2026-11-27T02:49:40.775Z nl=1 -->

```c
typedef struct OH_Huks_KeyMaterialDh {...} OH_Huks_KeyMaterialDh
```

## Overview

Defines the struct for a DH key.

**Since**: 9

**Related module**: [HuksTypeApi](capi-hukstypeapi.md)

**Header file**: [native_huks_type.h](capi-native-huks-type-h.md)

## Summary

### Member Variables

| Name| Description|
| -- | -- |
| enum [OH_Huks_KeyAlg](capi-native-huks-type-h.md#oh_huks_keyalg) keyAlg | Algorithm of the key.|
| uint32_t keySize | Length of the DH key, in bits. |
| uint32_t pubKeySize | Length of the public key, in bytes. |
| uint32_t priKeySize | Length of the private key, in bytes. |
| uint32_t reserved | Reserved field.|


