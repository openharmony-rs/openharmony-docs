# UsbDdkConfigDescriptor

```c
typedef struct UsbDdkConfigDescriptor {...} UsbDdkConfigDescriptor
```

## 概述

配置描述符，包含标准配置描述符和接口描述符等信息。

<!--Device-struct UsbDdkConfigDescriptor {...}--><!--Device-struct UsbDdkConfigDescriptor {...}-End-->

**系统能力：** SystemCapability.Driver.USB.Extension

**起始版本：** 10

**相关模块：** [UsbDdk](capi-driver-development-kit-usbddk.md)

**所在头文件：** [usb_ddk_types.h](capi-usb-ddk-types-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| [struct UsbConfigDescriptor](capi-usbddk-usbconfigdescriptor.md) configDescriptor | 标准配置描述符。<br><!--Device-struct UsbConfigDescriptor configDescriptor--><!--Device-struct UsbConfigDescriptor configDescriptor-End--> |
| [struct UsbDdkInterface](capi-usbddk-usbddkinterface.md) \*interface | 该配置所包含的接口。<br><!--Device-struct UsbDdkInterface *interface--><!--Device-struct UsbDdkInterface *interface-End--> |
| const uint8_t \*extra | 未做解析的描述符指针，包含特定于类或供应商的描述符。<br><!--Device-const uint8_t *extra--><!--Device-const uint8_t *extra-End--> |
| uint32_t extraLength | 未做解析的描述符长度。<br><!--Device-uint32_t extraLength--><!--Device-uint32_t extraLength-End--> |


