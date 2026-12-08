# Rdb_ProgressObserver

```c
typedef struct Rdb_ProgressObserver {...} Rdb_ProgressObserver
```

## Overview

The observer of progress.

<!--Device-struct Rdb_ProgressObserver {...}--><!--Device-struct Rdb_ProgressObserver {...}-End-->

**System capability**: SystemCapability.DistributedDataManager.RelationalStore.Core

**Since**: 11

**Related module**: [RDB](capi-arkdata-rdb.md)

**Header file**: [relational_store.h](capi-relational-store-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| void \*context | The context of progress observer.<br><!--Device-void *context--><!--Device-void *context-End--> |
| [Rdb_ProgressCallback](capi-relational-store-h.md#rdb_progresscallback) callback | The callback function of progress observer.<br><!--Device-Rdb_ProgressCallback callback--><!--Device-Rdb_ProgressCallback callback-End--> |


