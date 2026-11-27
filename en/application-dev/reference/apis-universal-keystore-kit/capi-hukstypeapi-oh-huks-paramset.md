# OH_Huks_ParamSet

<!--Kit: Universal Keystore Kit-->
<!--Subsystem: Security-->
<!--Owner: @wutiantian-gitee-->
<!--Designer: @HighLowWorld-->
<!--Tester: @wxy1234564846-->
<!--Adviser: @zengyawen-->
<!-- md-trans-meta sourceCommit=468ab5f7accdccdf343564eec4f81dc91e1f23aa translatedAt=2026-11-23T08:21:07.890Z pushedAt=2026-11-27T02:49:40.782Z nl=1 -->

```c
typedef struct OH_Huks_ParamSet {...} OH_Huks_ParamSet
```

## Overview

Defines the struct of a parameter set.

**Since**: 9

**Related module**: [HuksTypeApi](capi-hukstypeapi.md)

**Header file**: [native_huks_type.h](capi-native-huks-type-h.md)

## Summary

### Member Variables

| Name| Description|
| -- | -- |
| uint32_t paramSetSize | Memory size of the parameter set.|
| uint32_t paramsCnt | Number of parameters in the parameter set.|
| struct [OH_Huks_Param](capi-hukstypeapi-oh-huks-param.md) params[] | Array of parameters.|


