# OH_Huks_KeyInfo

<!--Kit: Universal Keystore Kit-->
<!--Subsystem: Security-->
<!--Owner: @wutiantian-gitee-->
<!--Designer: @HighLowWorld-->
<!--Tester: @wxy1234564846-->
<!--Adviser: @zengyawen-->
<!-- md-trans-meta sourceCommit=468ab5f7accdccdf343564eec4f81dc91e1f23aa translatedAt=2026-11-23T08:20:34.965Z pushedAt=2026-11-27T02:49:40.772Z nl=1 -->

```c
typedef struct OH_Huks_KeyInfo {...} OH_Huks_KeyInfo
```

## Overview

Defines the struct of key information.

**Since**: 9

**Related module**: [HuksTypeApi](capi-hukstypeapi.md)

**Header file**: [native_huks_type.h](capi-native-huks-type-h.md)

## Summary

### Member Variables

| Name| Description|
| -- | -- |
| struct [OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) alias | Alias of the key.|
| struct [OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) *paramSet | Pointer to the key parameter set.|


