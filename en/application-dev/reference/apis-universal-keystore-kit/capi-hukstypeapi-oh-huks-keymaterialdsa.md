# OH_Huks_KeyMaterialDsa

<!--Kit: Universal Keystore Kit-->
<!--Subsystem: Security-->
<!--Owner: @wutiantian-gitee-->
<!--Designer: @HighLowWorld-->
<!--Tester: @wxy1234564846-->
<!--Adviser: @zengyawen-->
<!-- md-trans-meta sourceCommit=468ab5f7accdccdf343564eec4f81dc91e1f23aa translatedAt=2026-11-23T08:20:40.424Z pushedAt=2026-11-27T02:49:40.777Z nl=1 -->

```c
typedef struct OH_Huks_KeyMaterialDsa {...} OH_Huks_KeyMaterialDsa
```

## Overview

Defines the struct for a DSA key.

**Since**: 9

**Related module**: [HuksTypeApi](capi-hukstypeapi.md)

**Header file**: [native_huks_type.h](capi-native-huks-type-h.md)

## Summary

### Member Variables

| Name| Description|
| -- | -- |
| enum [OH_Huks_KeyAlg](capi-native-huks-type-h.md#oh_huks_keyalg) keyAlg | Algorithm of the key.|
| uint32_t keySize | Key length, in bits. |
| uint32_t xSize | x value length, in bytes. |
| uint32_t ySize | y value length, in bytes. |
| uint32_t pSize | p value length, in bytes. |
| uint32_t qSize | q value length, in bytes. |
| uint32_t gSize | g value length, in bytes. |


