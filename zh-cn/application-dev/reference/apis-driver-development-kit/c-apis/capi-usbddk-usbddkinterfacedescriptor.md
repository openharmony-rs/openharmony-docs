# UsbDdkInterfaceDescriptor

```c
typedef struct UsbDdkInterfaceDescriptor {...} UsbDdkInterfaceDescriptor
```

## 概述

接口描述符，包含标准接口描述符和端点描述符等信息。

<!--Device-struct UsbDdkInterfaceDescriptor {...}--><!--Device-struct UsbDdkInterfaceDescriptor {...}-End-->

**系统能力：** SystemCapability.Driver.USB.Extension

**起始版本：** 10

**相关模块：** [UsbDdk](capi-driver-development-kit-usbddk.md)

**所在头文件：** [usb_ddk_types.h](capi-usb-ddk-types-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| [struct UsbInterfaceDescriptor](capi-usbddk-usbinterfacedescriptor.md) interfaceDescriptor | 标准接口描述符。<br><!--Device-struct UsbInterfaceDescriptor interfaceDescriptor--><!--Device-struct UsbInterfaceDescriptor interfaceDescriptor-End--> |
| [struct UsbDdkEndpointDescriptor](capi-usbddk-usbddkendpointdescriptor.md) \*endPoint | 该接口所包含的端点描述符，可为空指针表示无端点（不包含控制端点0）。<br><!--Device-struct UsbDdkEndpointDescriptor *endPoint--><!--Device-struct UsbDdkEndpointDescriptor *endPoint-End--> |
| const uint8_t \*extra | 未做解析的描述符指针，包含特定于类或供应商的描述符。<br><!--Device-const uint8_t *extra--><!--Device-const uint8_t *extra-End--> |
| uint32_t extraLength | 未做解析的描述符长度。<br><!--Device-uint32_t extraLength--><!--Device-uint32_t extraLength-End--> |


