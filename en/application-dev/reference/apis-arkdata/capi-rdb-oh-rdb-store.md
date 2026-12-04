# OH_Rdb_Store
<!--Kit: ArkData-->
<!--Subsystem: DistributedDataManager-->
<!--Owner: @baijidong-->
<!--Designer: @htt1997-->
<!--Tester: @logic42-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=681425e0f7793aea3550e6c6aa7bfb23a1b8e8ff translatedAt=2026-12-01T01:15:02.444Z pushedAt=2026-12-04T08:49:48.789Z nl=1 -->

```c
typedef struct OH_Rdb_Store {...} OH_Rdb_Store
```

## Overview

Represents a database instance, which is obtained through functions such as [OH_Rdb_GetOrOpen](capi-relational-store-h.md#oh_rdb_getoropen) or [OH_Rdb_CreateOrOpen](capi-relational-store-h.md#oh_rdb_createoropen).

**Since**: 10

**Related module**: [RDB](capi-rdb.md)

**Header file**: [relational_store.h](capi-relational-store-h.md)

## Summary

### Member Variables

| Name      | Description                            |
| ---------- | -------------------------------- |
| int64_t id | Unique identifier of the **OH_Rdb_Store** struct.|

