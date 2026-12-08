# UsbDdkEndpointDescriptor

```c
typedef struct UsbDdkEndpointDescriptor {...} UsbDdkEndpointDescriptor
```

## 概述

端点描述符，包含标准端点描述符和未做解析的描述符信息。

<!--Device-struct UsbDdkEndpointDescriptor {...}--><!--Device-struct UsbDdkEndpointDescriptor {...}-End-->

**系统能力：** SystemCapability.Driver.USB.Extension

**起始版本：** 10

**相关模块：** [UsbDdk](capi-driver-development-kit-usbddk.md)

**所在头文件：** [usb_ddk_types.h](capi-usb-ddk-types-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| [struct UsbEndpointDescriptor](capi-usbddk-usbendpointdescriptor.md) endpointDescriptor | 标准端点描述符。<br><!--Device-struct UsbEndpointDescriptor endpointDescriptor--><!--Device-struct UsbEndpointDescriptor endpointDescriptor-End--> |
| const uint8_t \*extra | 未做解析的描述符指针，包含特定于类或供应商的描述符。<br><!--Device-const uint8_t *extra--><!--Device-const uint8_t *extra-End--> |
| uint32_t extraLength | 未做解析的描述符长度。<br><!--Device-uint32_t extraLength--><!--Device-uint32_t extraLength-End--> |


