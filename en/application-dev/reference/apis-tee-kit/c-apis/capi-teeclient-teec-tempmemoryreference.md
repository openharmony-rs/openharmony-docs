# TEEC_TempMemoryReference

```c
typedef struct TEEC_TempMemoryReference {...} TEEC_TempMemoryReference
```

## Overview

Defines a pointer to a temporary buffer.

<!--Device-typedef struct TEEC_TempMemoryReference {...} TEEC_TempMemoryReference--><!--Device-typedef struct TEEC_TempMemoryReference {...} TEEC_TempMemoryReference-End-->

**System capability**: SystemCapability.Tee.TeeClient

**Since**: 20

**Related module**: [TeeClient](capi-tee-kit-teeclient.md)

**Header file**: [tee_client_type.h](capi-tee-client-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| void \*buffer | Pointer to the temporary memory buffer.<br><!--Device-void *buffer--><!--Device-void *buffer-End--> |
| uint32_t size | Size of the temporary memory buffer.<br><!--Device-uint32_t size--><!--Device-uint32_t size-End--> |


