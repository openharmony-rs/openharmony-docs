# OH_CloudDisk_DataBuf

```c
typedef struct OH_CloudDisk_DataBuf {...} OH_CloudDisk_DataBuf
```

## 概述

云盘数据缓冲区信息。

<!--Device-struct OH_CloudDisk_DataBuf {...}--><!--Device-struct OH_CloudDisk_DataBuf {...}-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 26.0.1

**相关模块：** [CloudDisk](capi-core-file-kit-clouddisk.md)

**所在头文件：** [oh_cloud_disk_manager.h](capi-oh-cloud-disk-manager-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| uint8_t \*data | 数据缓冲区指针。<br>**起始版本：** 26.0.1<br><!--Device-uint8_t *data--><!--Device-uint8_t *data-End--> |
| uint64_t dataSize | 数据缓冲区大小，以字节为单位。<br>**起始版本：** 26.0.1<br><!--Device-uint64_t dataSize--><!--Device-uint64_t dataSize-End--> |


