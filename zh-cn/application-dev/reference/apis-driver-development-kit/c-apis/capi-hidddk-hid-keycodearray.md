# Hid_KeyCodeArray

```c
typedef struct Hid_KeyCodeArray {...} Hid_KeyCodeArray
```

## 概述

键值属性编码数组，用于存储HID设备支持的键值编码信息。

<!--Device-struct Hid_KeyCodeArray {...}--><!--Device-struct Hid_KeyCodeArray {...}-End-->

**系统能力：** SystemCapability.Driver.HID.Extension

**起始版本：** 11

**相关模块：** [HidDdk](capi-driver-development-kit-hidddk.md)

**所在头文件：** [hid_ddk_types.h](capi-hid-ddk-types-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| [Hid_KeyCode](capi-hid-ddk-types-h.md#hid_keycode) \*hidKeyCode | 键值属性编码数组的指针，指向调用方预先分配的数组（不允许为空指针），数组大小不小于length。<br><!--Device-Hid_KeyCode *hidKeyCode--><!--Device-Hid_KeyCode *hidKeyCode-End--> |
| uint16_t length | 数组的有效长度，不超过hidKeyCode数组的实际长度。<br><!--Device-uint16_t length--><!--Device-uint16_t length-End--> |


