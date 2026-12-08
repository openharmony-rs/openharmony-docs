# ArkUI_AttributeItem

```c
typedef struct ArkUI_AttributeItem {...} ArkUI_AttributeItem
```

## 概述

定义节点属性接口的通用入参结构。

<!--Device-typedef struct ArkUI_AttributeItem {...} ArkUI_AttributeItem--><!--Device-typedef struct ArkUI_AttributeItem {...} ArkUI_AttributeItem-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**相关模块：** [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

**所在头文件：** [common_type.h](capi-common-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| [const ArkUI_NumberValue\*](capi-arkui-nativemodule-arkui-numbervalue.md) value | 数值数组。<br>**起始版本：** 12<br><!--Device-const ArkUI_NumberValue* value--><!--Device-const ArkUI_NumberValue* value-End--> |
| int32_t size | 数值数组长度。<br>**起始版本：** 12<br><!--Device-int32_t size--><!--Device-int32_t size-End--> |
| const char\* string | 字符串参数。<br>**起始版本：** 12<br><!--Device-const char* string--><!--Device-const char* string-End--> |
| void\* object | 对象参数。<br>**起始版本：** 12<br><!--Device-void* object--><!--Device-void* object-End--> |


