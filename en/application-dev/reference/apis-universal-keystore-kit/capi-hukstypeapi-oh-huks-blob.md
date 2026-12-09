# OH_Huks_Blob

<!--Kit: Universal Keystore Kit-->
<!--Subsystem: Security-->
<!--Owner: @wutiantian-gitee-->
<!--Designer: @HighLowWorld-->
<!--Tester: @wxy1234564846-->
<!--Adviser: @zengyawen-->
<!-- md-trans-meta sourceCommit=468ab5f7accdccdf343564eec4f81dc91e1f23aa translatedAt=2026-11-23T08:20:17.145Z pushedAt=2026-11-27T02:49:40.770Z nl=1 -->

```c
typedef struct OH_Huks_Blob {...} OH_Huks_Blob
```

## Overview

Defines the struct of a binary large object (BLOB).

**Since**: 9

**Related module:** [HuksTypeApi](capi-hukstypeapi.md)

**Header file**: [native_huks_type.h](capi-native-huks-type-h.md)

## Summary

### Member Variables

| Name| Description|
| -- | -- |
| uint32_t size | Data size.|
| uint8_t *data | Pointer to the data.|


