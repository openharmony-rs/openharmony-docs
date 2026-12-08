# OH_CloudDisk_CallbackResponse

```c
typedef union OH_CloudDisk_CallbackResponse {...} OH_CloudDisk_CallbackResponse
```

## Overview

A union that encapsulates callback response information.

<!--Device-union OH_CloudDisk_CallbackResponse {...}--><!--Device-union OH_CloudDisk_CallbackResponse {...}-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 26.0.1

**Related module**: [CloudDisk](capi-core-file-kit-clouddisk.md)

**Header file**: [oh_cloud_disk_manager.h](capi-oh-cloud-disk-manager-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| [OH_CloudDisk_FetchData](capi-clouddisk-oh-clouddisk-fetchdata.md) \*fetchData | Fetch data response. It takes effect when callbackType is [OH_CLOUD_DISK_CALLBACK_TYPE_FETCH_DATA](capi-oh-cloud-disk-manager-h.md#oh_clouddisk_callbacktype).<br>**Since**: 26.0.1<br><!--Device-OH_CloudDisk_FetchData *fetchData--><!--Device-OH_CloudDisk_FetchData *fetchData-End--> |


