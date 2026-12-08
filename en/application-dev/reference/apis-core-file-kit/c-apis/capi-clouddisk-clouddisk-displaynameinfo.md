# CloudDisk_DisplayNameInfo

```c
typedef struct CloudDisk_DisplayNameInfo {...} CloudDisk_DisplayNameInfo
```

## Overview

A struct that encapsulates the display name of the sync root path.

<!--Device-struct CloudDisk_DisplayNameInfo {...}--><!--Device-struct CloudDisk_DisplayNameInfo {...}-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 21

**Related module**: [CloudDisk](capi-core-file-kit-clouddisk.md)

**Header file**: [oh_cloud_disk_manager.h](capi-oh-cloud-disk-manager-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| uint32_t displayNameResId | Static resource ID corresponding to the display name of the application's sync root path.<br>**Since**: 21<br><!--Device-uint32_t displayNameResId--><!--Device-uint32_t displayNameResId-End--> |
| char \*customAlias | <!--Device-char *customAlias--><!--Device-char *customAlias-End--> |
| size_t customAliasLength | Length of the custom alias. Value range: [0, 255].<br>**Since**: 21<br><!--Device-size_t customAliasLength--><!--Device-size_t customAliasLength-End--> |


