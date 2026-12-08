# native_huks_param.h

## 概述

提供参数集构造、使用和销毁的API。

**引用文件：** <huks/native_huks_param.h>

**库：** libhuks_ndk.z.so

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**相关模块：** [HuksParamSetApi](capi-universal-keystore-kit-huksparamsetapi.md)

## 汇总

### 函数

| 名称 | 描述 |
| -- | -- |
| [struct OH_Huks_Result OH_Huks_InitParamSet(struct OH_Huks_ParamSet \*\*paramSet)](#oh_huks_initparamset) | 初始化参数集，无参数信息，分配参数集默认可用内存空间。初始化后的参数集需要通过[OH_Huks_FreeParamSet](capi-native-huks-param-h.md#oh_huks_freeparamset)释放。 添加参数的参数集需要使用[OH_Huks_AddParams](capi-native-huks-param-h.md#oh_huks_addparams)并且必须使用[OH_Huks_BuildParamSet](capi-native-huks-param-h.md#oh_huks_buildparamset)构造参数集。 |
| [struct OH_Huks_Result OH_Huks_AddParams(struct OH_Huks_ParamSet \*paramSet, const struct OH_Huks_Param \*params, uint32_t paramCnt)](#oh_huks_addparams) | 添加参数到参数集里面。添加完成之后需要使用[OH_Huks_BuildParamSet](capi-native-huks-param-h.md#oh_huks_buildparamset)构造参数集。 |
| [struct OH_Huks_Result OH_Huks_BuildParamSet(struct OH_Huks_ParamSet \*\*paramSet)](#oh_huks_buildparamset) | 构造参数集，在调用[OH_Huks_InitParamSet](capi-native-huks-param-h.md#oh_huks_initparamset)初始化参数集和[OH_Huks_AddParams](capi-native-huks-param-h.md#oh_huks_addparams)添加参数操作之后，序列化参数集， 将blob类型的数据拷贝到paramSet结构尾部相邻内存区域。 |
| [void OH_Huks_FreeParamSet(struct OH_Huks_ParamSet \*\*paramSet)](#oh_huks_freeparamset) | 销毁参数集。销毁由[OH_Huks_InitParamSet](capi-native-huks-param-h.md#oh_huks_initparamset)分配的内存空间。 |
| [struct OH_Huks_Result OH_Huks_CopyParamSet(const struct OH_Huks_ParamSet \*fromParamSet, uint32_t fromParamSetSize, struct OH_Huks_ParamSet \*\*paramSet)](#oh_huks_copyparamset) | 复制参数集（深拷贝）。 |
| [struct OH_Huks_Result OH_Huks_GetParam(const struct OH_Huks_ParamSet \*paramSet, uint32_t tag, struct OH_Huks_Param \*\*param)](#oh_huks_getparam) | 从参数集中获取参数。 |
| [struct OH_Huks_Result OH_Huks_FreshParamSet(struct OH_Huks_ParamSet \*paramSet, bool isCopy)](#oh_huks_freshparamset) | 刷新参数集内[OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md)类型的数据。 |
| [struct OH_Huks_Result OH_Huks_IsParamSetTagValid(const struct OH_Huks_ParamSet \*paramSet)](#oh_huks_isparamsettagvalid) | 检查参数集中的参数是否有效、是否有重复。 |
| [struct OH_Huks_Result OH_Huks_IsParamSetValid(const struct OH_Huks_ParamSet \*paramSet, uint32_t size)](#oh_huks_isparamsetvalid) | 检查参数集大小是否有效。 |
| [struct OH_Huks_Result OH_Huks_CheckParamMatch(const struct OH_Huks_Param \*baseParam, const struct OH_Huks_Param \*param)](#oh_huks_checkparammatch) | 比较两个参数是否相同。 |
| [void OH_Huks_FreeKeyAliasSet(struct OH_Huks_KeyAliasSet \*keyAliasSet)](#oh_huks_freekeyaliasset) | 销毁密钥别名的参数集。 |

## 函数说明

### OH_Huks_InitParamSet()

```c
struct OH_Huks_Result OH_Huks_InitParamSet(struct OH_Huks_ParamSet **paramSet)
```

**描述：**

初始化参数集，无参数信息，分配参数集默认可用内存空间。初始化后的参数集需要通过[OH_Huks_FreeParamSet](capi-native-huks-param-h.md#oh_huks_freeparamset)释放。 添加参数的参数集需要使用[OH_Huks_AddParams](capi-native-huks-param-h.md#oh_huks_addparams)并且必须使用[OH_Huks_BuildParamSet](capi-native-huks-param-h.md#oh_huks_buildparamset)构造参数集。

<!--Device-struct OH_Huks_Result OH_Huks_InitParamSet(struct OH_Huks_ParamSet **paramSet)--><!--Device-struct OH_Huks_Result OH_Huks_InitParamSet(struct OH_Huks_ParamSet **paramSet)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*\*paramSet | 指向要初始化的参数集的指针地址。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS = 0 ：初始化操作成功。<br>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY = 12000014 ：内存不足。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT = 401：参数paramSet无效。 |

### OH_Huks_AddParams()

```c
struct OH_Huks_Result OH_Huks_AddParams(struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Param *params, uint32_t paramCnt)
```

**描述：**

添加参数到参数集里面。添加完成之后需要使用[OH_Huks_BuildParamSet](capi-native-huks-param-h.md#oh_huks_buildparamset)构造参数集。

<!--Device-struct OH_Huks_Result OH_Huks_AddParams(struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Param *params, uint32_t paramCnt)--><!--Device-struct OH_Huks_Result OH_Huks_AddParams(struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Param *params, uint32_t paramCnt)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | 指向要被添加参数的参数集的指针，需要通过[OH_Huks_InitParamSet](capi-native-huks-param-h.md#oh_huks_initparamset)初始化。 |
| [const struct OH_Huks_Param](capi-hukstypeapi-oh-huks-param.md) \*params | 指向要添加的参数数组的指针。 |
| uint32_t paramCnt | 待添加参数数组的参数个数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS = 0 ：操作成功。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT = 401：params为null或者paramSet无效。 |

### OH_Huks_BuildParamSet()

```c
struct OH_Huks_Result OH_Huks_BuildParamSet(struct OH_Huks_ParamSet **paramSet)
```

**描述：**

构造参数集，在调用[OH_Huks_InitParamSet](capi-native-huks-param-h.md#oh_huks_initparamset)初始化参数集和[OH_Huks_AddParams](capi-native-huks-param-h.md#oh_huks_addparams)添加参数操作之后，序列化参数集， 将blob类型的数据拷贝到paramSet结构尾部相邻内存区域。

<!--Device-struct OH_Huks_Result OH_Huks_BuildParamSet(struct OH_Huks_ParamSet **paramSet)--><!--Device-struct OH_Huks_Result OH_Huks_BuildParamSet(struct OH_Huks_ParamSet **paramSet)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*\*paramSet | 指向要被正式构造的参数集的指针地址。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS = 0 ：操作成功。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT = 401：参数paramSet无效。<br>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY = 12000014 ：内存不足。 |

### OH_Huks_FreeParamSet()

```c
void OH_Huks_FreeParamSet(struct OH_Huks_ParamSet **paramSet)
```

**描述：**

销毁参数集。销毁由[OH_Huks_InitParamSet](capi-native-huks-param-h.md#oh_huks_initparamset)分配的内存空间。

<!--Device-void OH_Huks_FreeParamSet(struct OH_Huks_ParamSet **paramSet)--><!--Device-void OH_Huks_FreeParamSet(struct OH_Huks_ParamSet **paramSet)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*\*paramSet | 指向要被销毁的参数集的指针地址。 |

### OH_Huks_CopyParamSet()

```c
struct OH_Huks_Result OH_Huks_CopyParamSet(const struct OH_Huks_ParamSet *fromParamSet, uint32_t fromParamSetSize, struct OH_Huks_ParamSet **paramSet)
```

**描述：**

复制参数集（深拷贝）。

<!--Device-struct OH_Huks_Result OH_Huks_CopyParamSet(const struct OH_Huks_ParamSet *fromParamSet, uint32_t fromParamSetSize, struct OH_Huks_ParamSet **paramSet)--><!--Device-struct OH_Huks_Result OH_Huks_CopyParamSet(const struct OH_Huks_ParamSet *fromParamSet, uint32_t fromParamSetSize, struct OH_Huks_ParamSet **paramSet)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*fromParamSet | 指向要被复制的参数集的指针。 |
| uint32_t fromParamSetSize | 被复制的参数集占用内存的大小，单位：Byte。 |
| [struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*\*paramSet | 指向生成新的参数集的指针地址。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS = 0 ：操作成功。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT = 401：参数fromParamSet、fromParamSetSize、paramSet有一个无效。<br>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY = 12000014 ：内存不足。 |

### OH_Huks_GetParam()

```c
struct OH_Huks_Result OH_Huks_GetParam(const struct OH_Huks_ParamSet *paramSet, uint32_t tag, struct OH_Huks_Param **param)
```

**描述：**

从参数集中获取参数。

<!--Device-struct OH_Huks_Result OH_Huks_GetParam(const struct OH_Huks_ParamSet *paramSet, uint32_t tag, struct OH_Huks_Param **param)--><!--Device-struct OH_Huks_Result OH_Huks_GetParam(const struct OH_Huks_ParamSet *paramSet, uint32_t tag, struct OH_Huks_Param **param)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | 指向参数集的指针。 |
| uint32_t tag | 要获取的对应参数的值。 |
| [struct OH_Huks_Param](capi-hukstypeapi-oh-huks-param.md) \*\*param | 指向获取到的参数的指针地址。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS = 0 ：操作成功。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT = 401：参数paramSet或者param无效，或者参数param不在paramSet里面。 |

### OH_Huks_FreshParamSet()

```c
struct OH_Huks_Result OH_Huks_FreshParamSet(struct OH_Huks_ParamSet *paramSet, bool isCopy)
```

**描述：**

刷新参数集内[OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md)类型的数据。

<!--Device-struct OH_Huks_Result OH_Huks_FreshParamSet(struct OH_Huks_ParamSet *paramSet, bool isCopy)--><!--Device-struct OH_Huks_Result OH_Huks_FreshParamSet(struct OH_Huks_ParamSet *paramSet, bool isCopy)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | 指向参数集的指针。 |
| bool isCopy | 如果为true，刷新[OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md)类型数据的地址并复制到参数集。如果为false，只会刷新[OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md)类型数据的地址。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS = 0 ：操作成功。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT = 401：参数paramSet无效。<br>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY = 12000014 ：内存不足。 |

### OH_Huks_IsParamSetTagValid()

```c
struct OH_Huks_Result OH_Huks_IsParamSetTagValid(const struct OH_Huks_ParamSet *paramSet)
```

**描述：**

检查参数集中的参数是否有效、是否有重复。

<!--Device-struct OH_Huks_Result OH_Huks_IsParamSetTagValid(const struct OH_Huks_ParamSet *paramSet)--><!--Device-struct OH_Huks_Result OH_Huks_IsParamSetTagValid(const struct OH_Huks_ParamSet *paramSet)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | 指向参数集的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS = 0 ：paramSet中的参数都有效。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT = 401：参数paramSet无效或者参数集中有无效、重复、不正确的标签。 |

### OH_Huks_IsParamSetValid()

```c
struct OH_Huks_Result OH_Huks_IsParamSetValid(const struct OH_Huks_ParamSet *paramSet, uint32_t size)
```

**描述：**

检查参数集大小是否有效。

<!--Device-struct OH_Huks_Result OH_Huks_IsParamSetValid(const struct OH_Huks_ParamSet *paramSet, uint32_t size)--><!--Device-struct OH_Huks_Result OH_Huks_IsParamSetValid(const struct OH_Huks_ParamSet *paramSet, uint32_t size)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | 指向参数集的指针。 |
| uint32_t size | 参数集占用的内存大小，单位：Byte。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS = 0 ：参数集大小合法。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT = 401：参数paramSet无效。 |

### OH_Huks_CheckParamMatch()

```c
struct OH_Huks_Result OH_Huks_CheckParamMatch(const struct OH_Huks_Param *baseParam, const struct OH_Huks_Param *param)
```

**描述：**

比较两个参数是否相同。

<!--Device-struct OH_Huks_Result OH_Huks_CheckParamMatch(const struct OH_Huks_Param *baseParam, const struct OH_Huks_Param *param)--><!--Device-struct OH_Huks_Result OH_Huks_CheckParamMatch(const struct OH_Huks_Param *baseParam, const struct OH_Huks_Param *param)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_Param](capi-hukstypeapi-oh-huks-param.md) \*baseParam | 指向被比较的参数的指针。 |
| [const struct OH_Huks_Param](capi-hukstypeapi-oh-huks-param.md) \*param | 指向比较的参数的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS = 0 ：比较的两个参数相同。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT = 401：其中一个参数集是无效的，或者参数不匹配，<br>或者内部有无效标签。 |

### OH_Huks_FreeKeyAliasSet()

```c
void OH_Huks_FreeKeyAliasSet(struct OH_Huks_KeyAliasSet *keyAliasSet)
```

**描述：**

销毁密钥别名的参数集。

<!--Device-void OH_Huks_FreeKeyAliasSet(struct OH_Huks_KeyAliasSet *keyAliasSet)--><!--Device-void OH_Huks_FreeKeyAliasSet(struct OH_Huks_KeyAliasSet *keyAliasSet)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct OH_Huks_KeyAliasSet](capi-hukstypeapi-oh-huks-keyaliasset.md) \*keyAliasSet | 指向要被销毁的密钥别名的参数集的指针地址。 |


