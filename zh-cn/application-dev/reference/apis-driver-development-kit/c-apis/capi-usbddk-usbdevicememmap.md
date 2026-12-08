# UsbDeviceMemMap

```c
typedef struct UsbDeviceMemMap {...} UsbDeviceMemMap
```

## 概述

设备内存映射，通过[OH_Usb_CreateDeviceMemMap](capi-usb-ddk-api-h.md#oh_usb_createdevicememmap)创建，使用映射后的缓冲区可提升数据传输性能。

<!--Device-struct UsbDeviceMemMap {...}--><!--Device-struct UsbDeviceMemMap {...}-End-->

**系统能力：** SystemCapability.Driver.USB.Extension

**起始版本：** 10

**相关模块：** [UsbDdk](capi-driver-development-kit-usbddk.md)

**所在头文件：** [usb_ddk_types.h](capi-usb-ddk-types-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| uint8_t \* const address | 映射后的缓冲区地址。<br><!--Device-uint8_t * const address--><!--Device-uint8_t * const address-End--> |
| const size_t size | 缓冲区大小（单位：Byte），必须大于 0。<br><!--Device-const size_t size--><!--Device-const size_t size-End--> |
| uint32_t offset | 所使用的缓冲区的偏移量，默认为0，表示没有偏移。偏移从缓冲区地址address开始计算，offset和bufferLength之和必须小于等于缓冲区大小size。<br><!--Device-uint32_t offset--><!--Device-uint32_t offset-End--> |
| uint32_t bufferLength | 所使用的缓冲区的长度，默认等于缓冲区大小 size，表示使用全部的缓冲区。offset和bufferLength之和必须小于等于缓冲区大小size。<br><!--Device-uint32_t bufferLength--><!--Device-uint32_t bufferLength-End--> |
| uint32_t transferedLength | 实际传输的数据长度（单位：Byte）。<br><!--Device-uint32_t transferedLength--><!--Device-uint32_t transferedLength-End--> |


