# crypto_rand.h

## 概述

定义随机数生成器接口。

**引用文件：** <CryptoArchitectureKit/crypto_rand.h>

**库：** libohcrypto.so

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 20

**相关模块：** [CryptoRandApi](capi-crypto-architecture-kit-cryptorandapi.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_CryptoRand](capi-cryptorandapi-oh-cryptorand.md) | OH_CryptoRand | 随机数生成器结构体，表示随机数生成器上下文。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [OH_Crypto_ErrCode OH_CryptoRand_Create(OH_CryptoRand \*\*ctx)](#oh_cryptorand_create) | 创建随机数生成器上下文。 |
| [OH_Crypto_ErrCode OH_CryptoRand_GenerateRandom(OH_CryptoRand \*ctx, int len, Crypto_DataBlob \*out)](#oh_cryptorand_generaterandom) | 生成随机数。 |
| [const char \*OH_CryptoRand_GetAlgoName(OH_CryptoRand \*ctx)](#oh_cryptorand_getalgoname) | 获取随机数生成器的算法名称。 |
| [OH_Crypto_ErrCode OH_CryptoRand_SetSeed(OH_CryptoRand \*ctx, Crypto_DataBlob \*seed)](#oh_cryptorand_setseed) | 设置随机数生成器的种子。 |
| [OH_Crypto_ErrCode OH_CryptoRand_EnableHardwareEntropy(OH_CryptoRand \*ctx)](#oh_cryptorand_enablehardwareentropy) | 启用硬件熵源。 |
| [void OH_CryptoRand_Destroy(OH_CryptoRand \*ctx)](#oh_cryptorand_destroy) | 销毁随机数生成器上下文。 |

## 函数说明

### OH_CryptoRand_Create()

```c
OH_Crypto_ErrCode OH_CryptoRand_Create(OH_CryptoRand **ctx)
```

**描述：**

创建随机数生成器上下文。

<!--Device-OH_Crypto_ErrCode OH_CryptoRand_Create(OH_CryptoRand **ctx)--><!--Device-OH_Crypto_ErrCode OH_CryptoRand_Create(OH_CryptoRand **ctx)-End-->

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 20

**资源释放：** [OH_CryptoRand_Destroy](#oh_cryptorand_destroy)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_CryptoRand](capi-cryptorandapi-oh-cryptorand.md) \*\*ctx | [out] 指向随机数生成器上下文指针的指针。ctx不能为NULL，*ctx必须为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) 操作成功。</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) ctx为NULL。</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) 不支持的操作或算法。</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 内存操作失败。</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 密码操作失败。</li> </ul> |

### OH_CryptoRand_GenerateRandom()

```c
OH_Crypto_ErrCode OH_CryptoRand_GenerateRandom(OH_CryptoRand *ctx, int len, Crypto_DataBlob *out)
```

**描述：**

生成随机数。

<!--Device-OH_Crypto_ErrCode OH_CryptoRand_GenerateRandom(OH_CryptoRand *ctx, int len, Crypto_DataBlob *out)--><!--Device-OH_Crypto_ErrCode OH_CryptoRand_GenerateRandom(OH_CryptoRand *ctx, int len, Crypto_DataBlob *out)-End-->

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 20

**资源释放：** [OH_Crypto_FreeDataBlob](capi-crypto-common-h.md#oh_crypto_freedatablob)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_CryptoRand](capi-cryptorandapi-oh-cryptorand.md) \*ctx | [in] 随机数生成器上下文。不能为NULL。 |
| int len | [in] 随机数的字节长度。 |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*out | [out] 指向用于存储随机数的Crypto_DataBlob结构体的指针。不能为NULL。调用前需将out初始化为{0}，不要预分配out->data内存。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) 操作成功。</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) ctx或out为NULL，或len小于等于0。</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) 不支持的操作或算法。</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 内存操作失败。</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 密码操作失败。</li> </ul> |

### OH_CryptoRand_GetAlgoName()

```c
const char *OH_CryptoRand_GetAlgoName(OH_CryptoRand *ctx)
```

**描述：**

获取随机数生成器的算法名称。

<!--Device-const char *OH_CryptoRand_GetAlgoName(OH_CryptoRand *ctx)--><!--Device-const char *OH_CryptoRand_GetAlgoName(OH_CryptoRand *ctx)-End-->

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_CryptoRand](capi-cryptorandapi-oh-cryptorand.md) \*ctx | [in] 随机数生成器上下文。不能为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| const char \* | 返回随机数生成器的算法名称，不需要调用者释放，上下文销毁后不可使用。 |

### OH_CryptoRand_SetSeed()

```c
OH_Crypto_ErrCode OH_CryptoRand_SetSeed(OH_CryptoRand *ctx, Crypto_DataBlob *seed)
```

**描述：**

设置随机数生成器的种子。

<!--Device-OH_Crypto_ErrCode OH_CryptoRand_SetSeed(OH_CryptoRand *ctx, Crypto_DataBlob *seed)--><!--Device-OH_Crypto_ErrCode OH_CryptoRand_SetSeed(OH_CryptoRand *ctx, Crypto_DataBlob *seed)-End-->

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_CryptoRand](capi-cryptorandapi-oh-cryptorand.md) \*ctx | [in] 随机数生成器上下文。不能为NULL。 |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*seed | [in] 种子数据。本接口会对seed中的数据进行深拷贝，调用者在接口返回后可立即释放seed。不能为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) 操作成功。</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) ctx为NULL，或seed无效（seed为NULL、seed->data为NULL、seed->len为0、或seed->len超过INT_MAX）。</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) 不支持的操作或算法。</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 内存操作失败。</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 密码操作失败。</li> </ul> |

### OH_CryptoRand_EnableHardwareEntropy()

```c
OH_Crypto_ErrCode OH_CryptoRand_EnableHardwareEntropy(OH_CryptoRand *ctx)
```

**描述：**

启用硬件熵源。

<!--Device-OH_Crypto_ErrCode OH_CryptoRand_EnableHardwareEntropy(OH_CryptoRand *ctx)--><!--Device-OH_Crypto_ErrCode OH_CryptoRand_EnableHardwareEntropy(OH_CryptoRand *ctx)-End-->

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_CryptoRand](capi-cryptorandapi-oh-cryptorand.md) \*ctx | [in] 随机数生成器上下文。不能为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) 操作成功。</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) ctx为NULL。</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) 不支持的操作或算法。</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 内存操作失败。</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 密码操作失败。</li> </ul> |

### OH_CryptoRand_Destroy()

```c
void OH_CryptoRand_Destroy(OH_CryptoRand *ctx)
```

**描述：**

销毁随机数生成器上下文。

<!--Device-void OH_CryptoRand_Destroy(OH_CryptoRand *ctx)--><!--Device-void OH_CryptoRand_Destroy(OH_CryptoRand *ctx)-End-->

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_CryptoRand](capi-cryptorandapi-oh-cryptorand.md) \*ctx | [in] 随机数生成器上下文。 |


