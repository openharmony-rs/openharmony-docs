# OH_Huks_PubKeyInfo

<!--Kit: Universal Keystore Kit-->
<!--Subsystem: Security-->
<!--Owner: @wutiantian-gitee-->
<!--Designer: @HighLowWorld-->
<!--Tester: @wxy1234564846-->
<!--Adviser: @zengyawen-->
<!-- md-trans-meta sourceCommit=468ab5f7accdccdf343564eec4f81dc91e1f23aa translatedAt=2026-11-23T08:21:16.376Z pushedAt=2026-11-27T02:49:40.783Z nl=1 -->

```c
typedef struct OH_Huks_PubKeyInfo {...} OH_Huks_PubKeyInfo
```

## Overview

Defines the struct of a public key.

**Since**: 9

**Related module**: [HuksTypeApi](capi-hukstypeapi.md)

**Header file**: [native_huks_type.h](capi-native-huks-type-h.md)

## Summary

### Member Variables

| Name| Description|
| -- | -- |
| enum [OH_Huks_KeyAlg](capi-native-huks-type-h.md#oh_huks_keyalg) keyAlg | Algorithm of the public key.|
| uint32_t keySize | Length of the public key, in bits. |
| uint32_t nOrXSize | Length of the n or X value, in bytes. |
| uint32_t eOrYSize | Length of the e or Y value, in bytes. |
| uint32_t placeHolder | Size of the placeholder, in bytes. |
