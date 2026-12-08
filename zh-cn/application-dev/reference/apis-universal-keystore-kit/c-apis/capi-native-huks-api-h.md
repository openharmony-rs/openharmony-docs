# native_huks_api.h

## 概述

声明用于访问通用密钥库（Universal KeyStore，HUKS）的API。

**引用文件：** <huks/native_huks_api.h>

**库：** libhuks_ndk.z.so

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**相关模块：** [HuksKeyApi](capi-universal-keystore-kit-hukskeyapi.md)

## 汇总

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [struct OH_Huks_Result OH_Huks_GetSdkVersion(struct OH_Huks_Blob \*sdkVersion)](#oh_huks_getsdkversion) | - | 获取当前HUKS SDK版本号。 |
| [struct OH_Huks_Result OH_Huks_GenerateKeyItem(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSetIn, struct OH_Huks_ParamSet \*paramSetOut)](#oh_huks_generatekeyitem) | - | 生成密钥。 |
| [struct OH_Huks_Result OH_Huks_ImportKeyItem(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSet, const struct OH_Huks_Blob \*key)](#oh_huks_importkeyitem) | - | 导入明文密钥。 |
| [struct OH_Huks_Result OH_Huks_ImportWrappedKeyItem(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_Blob \*wrappingKeyAlias, const struct OH_Huks_ParamSet \*paramSet, const struct OH_Huks_Blob \*wrappedKeyData)](#oh_huks_importwrappedkeyitem) | - | 导入密文密钥。 |
| [struct OH_Huks_Result OH_Huks_ExportPublicKeyItem(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSet, struct OH_Huks_Blob \*key)](#oh_huks_exportpublickeyitem) | - | 导出公钥。 |
| [struct OH_Huks_Result OH_Huks_DeleteKeyItem(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSet)](#oh_huks_deletekeyitem) | - | 删除密钥。 |
| [struct OH_Huks_Result OH_Huks_GetKeyItemParamSet(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSetIn, struct OH_Huks_ParamSet \*paramSetOut)](#oh_huks_getkeyitemparamset) | - | 获取密钥的属性集。 |
| [struct OH_Huks_Result OH_Huks_IsKeyItemExist(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSet)](#oh_huks_iskeyitemexist) | - | 判断密钥是否存在。 |
| [struct OH_Huks_Result OH_Huks_AttestKeyItem(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSet, struct OH_Huks_CertChain \*certChain)](#oh_huks_attestkeyitem) | - | 获取密钥证书链。该API仅面向系统应用开放。 |
| [struct OH_Huks_Result OH_Huks_AnonAttestKeyItemOffline(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSet, struct OH_Huks_CertChain \*certChain)](#oh_huks_anonattestkeyitemoffline) | - | 离线获取匿名密钥证书。离线密钥证明依赖于网络,用户需要定期连接网络使用该接口更新离线证书。 离线匿名密钥证明要求本地时间准确。否则，可能导致对端验证证书过期无法正常工作。 |
| [struct OH_Huks_Result OH_Huks_AnonAttestKeyItem(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSet, struct OH_Huks_CertChain \*certChain)](#oh_huks_anonattestkeyitem) | - | 获取密钥证书链。这是一个涉及网络的耗时接口，调用方可以通过异步线程获取证书链。 |
| [typedef void (\*OH_Huks_AsyncAnonAttestCallback)(void \*outOwnedCtxData, int32_t result, const struct OH_Huks_CertChain \*outBorrowedCertChain)](#oh_huks_asyncanonattestcallback) | OH_Huks_AsyncAnonAttestCallback | 接收异步匿名证明结果的回调函数指针。 |
| [struct OH_Huks_Result OH_Huks_AsyncAnonAttestKeyItem(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSet, const OH_Huks_AsyncAnonAttestCallback callback, void \*ctxData)](#oh_huks_asyncanonattestkeyitem) | - | 获取密钥的证书链。异步对指定密钥执行匿名证明。 这是一个涉及网络的耗时接口。 |
| [struct OH_Huks_Result OH_Huks_InitSession(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSet, struct OH_Huks_Blob \*handle, struct OH_Huks_Blob \*token)](#oh_huks_initsession) | - | 初始化密钥会话接口，并获取一个句柄（必选）和挑战值（可选）。需配合[OH_Huks_UpdateSession](capi-native-huks-api-h.md#oh_huks_updatesession)、 [OH_Huks_FinishSession](capi-native-huks-api-h.md#oh_huks_finishsession)接口使用，如果操作失败则调用[OH_Huks_AbortSession](capi-native-huks-api-h.md#oh_huks_abortsession)接口中止会话。 |
| [struct OH_Huks_Result OH_Huks_UpdateSession(const struct OH_Huks_Blob \*handle, const struct OH_Huks_ParamSet \*paramSet, const struct OH_Huks_Blob \*inData, struct OH_Huks_Blob \*outData)](#oh_huks_updatesession) | - | 分段添加密钥操作的数据并进行相应的密钥操作，输出处理数据。需要使用[OH_Huks_InitSession](capi-native-huks-api-h.md#oh_huks_initsession)接口生成的句柄来标识会话， 操作完成需要调用[OH_Huks_FinishSession](capi-native-huks-api-h.md#oh_huks_finishsession)接口结束会话，如果操作失败则调用[OH_Huks_AbortSession](capi-native-huks-api-h.md#oh_huks_abortsession)接口中止会话。 |
| [struct OH_Huks_Result OH_Huks_FinishSession(const struct OH_Huks_Blob \*handle, const struct OH_Huks_ParamSet \*paramSet, const struct OH_Huks_Blob \*inData, struct OH_Huks_Blob \*outData)](#oh_huks_finishsession) | - | 结束密钥会话并进行相应的密钥操作，输出处理数据。需要使用[OH_Huks_InitSession](capi-native-huks-api-h.md#oh_huks_initsession)接口生成的句柄来标识会话， 如果操作失败则调用[OH_Huks_AbortSession](capi-native-huks-api-h.md#oh_huks_abortsession)接口中止会话。 |
| [struct OH_Huks_Result OH_Huks_AbortSession(const struct OH_Huks_Blob \*handle, const struct OH_Huks_ParamSet \*paramSet)](#oh_huks_abortsession) | - | 取消密钥会话。需要使用[OH_Huks_InitSession](capi-native-huks-api-h.md#oh_huks_initsession)接口生成的句柄来标识会话。当[OH_Huks_InitSession](capi-native-huks-api-h.md#oh_huks_initsession)、 [OH_Huks_UpdateSession](capi-native-huks-api-h.md#oh_huks_updatesession)、[OH_Huks_FinishSession](capi-native-huks-api-h.md#oh_huks_finishsession)接口操作失败时，需要调用该接口中止会话。 |
| [struct OH_Huks_Result OH_Huks_ListAliases(const struct OH_Huks_ParamSet \*paramSet, struct OH_Huks_KeyAliasSet \*\*outData)](#oh_huks_listaliases) | - | 获取密钥别名集。 |
| [struct OH_Huks_Result OH_Huks_WrapKey(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSet, struct OH_Huks_Blob \*wrappedKey)](#oh_huks_wrapkey) | - | 导出由特定密钥加密的封装密钥。 |
| [struct OH_Huks_Result OH_Huks_UnwrapKey(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSet, struct OH_Huks_Blob \*wrappedKey)](#oh_huks_unwrapkey) | - | 导入由特定密钥加密的封装密钥。 |

## 函数说明

### OH_Huks_GetSdkVersion()

```c
struct OH_Huks_Result OH_Huks_GetSdkVersion(struct OH_Huks_Blob *sdkVersion)
```

**描述：**

获取当前HUKS SDK版本号。

<!--Device-struct OH_Huks_Result OH_Huks_GetSdkVersion(struct OH_Huks_Blob *sdkVersion)--><!--Device-struct OH_Huks_Result OH_Huks_GetSdkVersion(struct OH_Huks_Blob *sdkVersion)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*sdkVersion | 用于存放获取到的版本信息（字符串格式）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS = 0 ：操作成功。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401：sdkVersion或者sdkVersion->data是null，或者sdkVersion->size太小。 |

### OH_Huks_GenerateKeyItem()

```c
struct OH_Huks_Result OH_Huks_GenerateKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSetIn, struct OH_Huks_ParamSet *paramSetOut)
```

**描述：**

生成密钥。

<!--Device-struct OH_Huks_Result OH_Huks_GenerateKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSetIn, struct OH_Huks_ParamSet *paramSetOut)--><!--Device-struct OH_Huks_Result OH_Huks_GenerateKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSetIn, struct OH_Huks_ParamSet *paramSetOut)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | 给要生成的密钥的别名，需要保证业务所在进程内唯一，否则会发生覆盖。 |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSetIn | 生成密钥的属性信息的参数集。 |
| [struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSetOut | 若生成的是临时密钥，此参数存放密钥数据；若生成的是非临时密钥，此参数可为空。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS 0：操作成功。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401：参数keyAlias、paramSetIn、paramSetOut存在无效参数。<br>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001：暂不支持该功能。<br>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002：获取密钥参数失败。<br>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003：密钥参数无效。<br>OH_HUKS_ERR_CODE_FILE_OPERATION_FAIL 12000004：删除或者写文件失败。<br>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005：IPC通信失败。<br>OH_HUKS_ERR_CODE_CRYPTO_FAIL 12000006：加密引擎失败。<br>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011：基础密钥文件不存在。<br>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012：设备环境或输入参数异常。<br>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014：内存不足。<br>OH_HUKS_ERR_CODE_CALL_SERVICE_FAILED 12000015：连接用户IAM失败。<br>OH_HUKS_ERR_CODE_DEVICE_PASSWORD_UNSET 12000016：需要设备密码但没有设置。<br>OH_HUKS_ERR_CODE_KEY_ALREADY_EXIST 12000017：（API 20新增）同名密钥已存在。<br>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018：（API 23新增）通过访问群组标签指定的群组名无效。 |

### OH_Huks_ImportKeyItem()

```c
struct OH_Huks_Result OH_Huks_ImportKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *key)
```

**描述：**

导入明文密钥。

<!--Device-struct OH_Huks_Result OH_Huks_ImportKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *key)--><!--Device-struct OH_Huks_Result OH_Huks_ImportKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *key)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | 待导入密钥的别名，需要保证业务所在进程内唯一，否则会发生覆盖。 |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | 待导入密钥的属性参数。 |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*key | 待导入密钥数据，需符合HUKS的格式要求。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS 0：操作成功。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401：参数keyAlias、paramSet、key存在无效参数。<br>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001：暂不支持该功能。<br>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002：获取密钥参数失败。<br>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003：密钥参数无效。<br>OH_HUKS_ERR_CODE_FILE_OPERATION_FAIL 12000004：删除或者写文件失败。<br>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005：IPC通信失败。<br>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012：设备环境或输入参数异常。<br>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014：内存不足。<br>OH_HUKS_ERR_CODE_CALL_SERVICE_FAILED 12000015：连接用户IAM失败。<br>OH_HUKS_ERR_CODE_KEY_ALREADY_EXIST 12000017：（API 20新增）同名密钥已存在。<br>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018：（API 23新增）通过访问群组标签指定的群组名无效。 |

### OH_Huks_ImportWrappedKeyItem()

```c
struct OH_Huks_Result OH_Huks_ImportWrappedKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_Blob *wrappingKeyAlias, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *wrappedKeyData)
```

**描述：**

导入密文密钥。

<!--Device-struct OH_Huks_Result OH_Huks_ImportWrappedKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_Blob *wrappingKeyAlias, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *wrappedKeyData)--><!--Device-struct OH_Huks_Result OH_Huks_ImportWrappedKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_Blob *wrappingKeyAlias, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *wrappedKeyData)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | 待导入密钥的别名，需要保证业务所在进程内唯一，否则会发生覆盖。 |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*wrappingKeyAlias | 密钥别名，该别名对应的密钥必须已存在，用于执行密钥协商或解密数字信封，协商或解密出的密钥进而用于解密待导入密钥。 |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | 待导入加密密钥的属性参数。 |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*wrappedKeyData | 需要导入的加密的密钥数据，需要符合HUKS定义的格式，具体见[OH_Huks_AlgSuite](capi-native-huks-type-h.md#oh_huks_algsuite)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS 0：操作成功。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401：参数keyAlias、wrappingKeyAlias、paramSet、wrappedKeyData存在无效参数。<br>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001：暂不支持该功能。<br>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002：获取密钥参数失败。<br>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003：密钥参数无效。<br>OH_HUKS_ERR_CODE_FILE_OPERATION_FAIL 12000004：删除或者写文件失败。<br>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005：IPC通信失败。<br>OH_HUKS_ERR_CODE_CRYPTO_FAIL 12000006：加密引擎失败。<br>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012：设备环境或输入参数异常。<br>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014：内存不足。<br>OH_HUKS_ERR_CODE_CALL_SERVICE_FAILED 12000015：连接用户IAM失败。<br>OH_HUKS_ERR_CODE_KEY_ALREADY_EXIST 12000017：（API 20新增）同名密钥已存在。<br>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018：（API 23新增）通过访问群组标签指定的群组名无效。 |

### OH_Huks_ExportPublicKeyItem()

```c
struct OH_Huks_Result OH_Huks_ExportPublicKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *key)
```

**描述：**

导出公钥。

<!--Device-struct OH_Huks_Result OH_Huks_ExportPublicKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *key)--><!--Device-struct OH_Huks_Result OH_Huks_ExportPublicKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *key)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | 待导出公钥的密钥别名，应与所用密钥生成时使用的别名相同。 |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | 导出公钥需要的属性参数。 |
| [struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*key | 存放导出的公钥。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS 0：操作成功。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401：参数keyAlias、paramSet、key存在无效参数。<br>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001：暂不支持该功能。<br>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002：获取密钥参数失败。<br>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003：密钥参数无效。<br>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005：IPC通信失败。<br>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011：密钥文件不存在。<br>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012：设备环境或输入参数异常。<br>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014：内存不足。<br>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018：（API 23新增）通过访问群组标签指定的群组名无效。 |

### OH_Huks_DeleteKeyItem()

```c
struct OH_Huks_Result OH_Huks_DeleteKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet)
```

**描述：**

删除密钥。

<!--Device-struct OH_Huks_Result OH_Huks_DeleteKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet)--><!--Device-struct OH_Huks_Result OH_Huks_DeleteKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | 待删除密钥的别名，应与密钥生成时使用的别名相同。 |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | 删除密钥需要属性参数（默认传空）。若不指定则默认要删除的密钥存储等级为[OH_HUKS_AUTH_STORAGE_LEVEL_CE](capi-native-huks-type-h.md#oh_huks_authstoragelevel)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS 0：操作成功。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401：参数keyAlias、paramSet存在无效参数。<br>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002：获取密钥参数失败。<br>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003：密钥参数无效。<br>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005：IPC通信失败。<br>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011：密钥文件不存在。<br>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012：设备环境或输入参数异常。<br>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014：内存不足。<br>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018：（API 23新增）通过访问群组标签指定的群组名无效。 |

### OH_Huks_GetKeyItemParamSet()

```c
struct OH_Huks_Result OH_Huks_GetKeyItemParamSet(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSetIn, struct OH_Huks_ParamSet *paramSetOut)
```

**描述：**

获取密钥的属性集。

<!--Device-struct OH_Huks_Result OH_Huks_GetKeyItemParamSet(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSetIn, struct OH_Huks_ParamSet *paramSetOut)--><!--Device-struct OH_Huks_Result OH_Huks_GetKeyItemParamSet(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSetIn, struct OH_Huks_ParamSet *paramSetOut)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | 要获取参数集的密钥别名。 |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSetIn | 要获取参数集需要的属性TAG（默认传空）。 |
| [struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSetOut | 获取到的输出参数集。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS 0：操作成功。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401：参数keyAlias、paramSetIn、paramSetOut存在无效参数。<br>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001：暂不支持该功能。<br>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002：获取密钥参数失败。<br>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003：密钥参数无效。<br>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005：IPC通信失败。<br>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011：密钥文件不存在。<br>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012：设备环境或输入参数异常。<br>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014：内存不足。<br>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018：（API 23新增）通过访问群组标签指定的群组名无效。 |

### OH_Huks_IsKeyItemExist()

```c
struct OH_Huks_Result OH_Huks_IsKeyItemExist(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet)
```

**描述：**

判断密钥是否存在。

<!--Device-struct OH_Huks_Result OH_Huks_IsKeyItemExist(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet)--><!--Device-struct OH_Huks_Result OH_Huks_IsKeyItemExist(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | 要查找的密钥的别名。 |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | 查询密钥需要的属性TAG（默认传空）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS 0：操作成功。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401：参数keyAlias、paramSet存在无效参数。<br>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002：获取密钥参数失败。<br>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003：密钥参数无效。<br>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005：IPC通信失败。<br>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011：密钥文件不存在。<br>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012：设备环境或输入参数异常。<br>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014：内存不足。<br>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018：（API 23新增）通过访问群组标签指定的群组名无效。 |

### OH_Huks_AttestKeyItem()

```c
struct OH_Huks_Result OH_Huks_AttestKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_CertChain *certChain)
```

**描述：**

获取密钥证书链。该API仅面向系统应用开放。

<!--Device-struct OH_Huks_Result OH_Huks_AttestKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_CertChain *certChain)--><!--Device-struct OH_Huks_Result OH_Huks_AttestKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_CertChain *certChain)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**需要权限：** ohos.permission.ATTEST_KEY

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | 要获取证书的密钥的别名。 |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | 获取密钥证书需要的参数。 |
| [struct OH_Huks_CertChain](capi-hukstypeapi-oh-huks-certchain.md) \*certChain | 存放输出的密钥证书链。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS 0：操作成功。<br>OH_HUKS_ERR_CODE_PERMISSION_FAIL 201：权限检查失败，请先申请请求权限。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401：参数keyAlias、paramSet、certChain存在无效参数。<br>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001：暂不支持该功能。<br>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002：获取密钥参数失败。<br>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003：密钥参数无效。<br>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005：IPC通信失败。<br>OH_HUKS_ERR_CODE_CRYPTO_FAIL 12000006：加密引擎失败。<br>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011：密钥文件不存在。<br>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012：设备环境或输入参数异常。<br>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014：内存不足。<br>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018：（API 23新增）通过访问群组标签指定的群组名无效。 |

### OH_Huks_AnonAttestKeyItemOffline()

```c
struct OH_Huks_Result OH_Huks_AnonAttestKeyItemOffline(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_CertChain *certChain)
```

**描述：**

离线获取匿名密钥证书。离线密钥证明依赖于网络,用户需要定期连接网络使用该接口更新离线证书。 离线匿名密钥证明要求本地时间准确。否则，可能导致对端验证证书过期无法正常工作。

<!--Device-struct OH_Huks_Result OH_Huks_AnonAttestKeyItemOffline(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_CertChain *certChain)--><!--Device-struct OH_Huks_Result OH_Huks_AnonAttestKeyItemOffline(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_CertChain *certChain)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | 指向密钥别名的指针。 |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | 获取证书链参数指针。 |
| [struct OH_Huks_CertChain](capi-hukstypeapi-oh-huks-certchain.md) \*certChain | 获取到的证书链指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的错误代码(**errorCode**):<ul> <li>OH_HUKS_SUCCESS 0：操作成功。</li> <li>OH_HUKS_ERR_CODE_NOT_SUPPORTED_API 801：不支持的功能。可能原因：1.硬件不支持该能力。2.芯片不支持该能力。3.不支持依赖的服务特性。</li> <li>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001：算法模式不支持。</li> <li>OH_HUKS_ERR_CODE_FILE_OPERATION_FAIL 12000004：文件操作失败。</li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005：IPC通信失败。</li> <li>OH_HUKS_ERR_CODE_CRYPTO_FAIL 12000006：加密引擎故障。</li> <li>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011：密钥文件不存在。</li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012：设备环境或输入参数异常。</li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014：内存不足。</li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018：参数错误。可能原因：1.必填参数为空。2.参数类型错误。3.参数校验失败。4.访问组标记指定的组ID无效。</li> <li>OH_HUKS_ERR_CODE_BUSY 12000024：操作超时，可能是网络抖动造成的。</li> <li>OH_HUKS_ERR_CODE_NETWORK_UNAVAILABLE 12000027：网络不可用，请检查网络连接。</li> </ul> |

### OH_Huks_AnonAttestKeyItem()

```c
struct OH_Huks_Result OH_Huks_AnonAttestKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_CertChain *certChain)
```

**描述：**

获取密钥证书链。这是一个涉及网络的耗时接口，调用方可以通过异步线程获取证书链。

<!--Device-struct OH_Huks_Result OH_Huks_AnonAttestKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_CertChain *certChain)--><!--Device-struct OH_Huks_Result OH_Huks_AnonAttestKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_CertChain *certChain)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | 要获取证书的密钥的别名。 |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | 获取密钥证书需要的参数。 |
| [struct OH_Huks_CertChain](capi-hukstypeapi-oh-huks-certchain.md) \*certChain | 存放输出的密钥证书链。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS 0：操作成功。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401：参数keyAlias、paramSet、certChain存在无效参数。<br>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001：暂不支持该功能。<br>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002：获取密钥参数失败。<br>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003：密钥参数无效。<br>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005：IPC通信失败。<br>OH_HUKS_ERR_CODE_CRYPTO_FAIL 12000006：加密引擎失败。<br>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011：密钥文件不存在。<br>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012：设备环境或输入参数异常。<br>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014：内存不足。<br>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018：（API 23新增）通过访问群组标签指定的群组名无效。 |

### OH_Huks_AsyncAnonAttestCallback()

```c
typedef void (*OH_Huks_AsyncAnonAttestCallback)(void *outOwnedCtxData, int32_t result, const struct OH_Huks_CertChain *outBorrowedCertChain)
```

**描述：**

接收异步匿名证明结果的回调函数指针。

<!--Device-typedef void (*OH_Huks_AsyncAnonAttestCallback)(void *outOwnedCtxData, int32_t result, const struct OH_Huks_CertChain *outBorrowedCertChain)--><!--Device-typedef void (*OH_Huks_AsyncAnonAttestCallback)(void *outOwnedCtxData, int32_t result, const struct OH_Huks_CertChain *outBorrowedCertChain)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| void \*outOwnedCtxData | [出参] 指向用户定义的上下文数据的指针，在调用回调时传回。 |
| int32_t result | [出参] 表示异步操作执行结果的状态码。 |
| [const struct OH_Huks_CertChain](capi-hukstypeapi-oh-huks-certchain.md) \*outBorrowedCertChain | [出参] 指向异步生成的返回证书链结构的指针。 |

### OH_Huks_AsyncAnonAttestKeyItem()

```c
struct OH_Huks_Result OH_Huks_AsyncAnonAttestKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, const OH_Huks_AsyncAnonAttestCallback callback, void *ctxData)
```

**描述：**

获取密钥的证书链。异步对指定密钥执行匿名证明。 这是一个涉及网络的耗时接口。

<!--Device-struct OH_Huks_Result OH_Huks_AsyncAnonAttestKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, const OH_Huks_AsyncAnonAttestCallback callback, void *ctxData)--><!--Device-struct OH_Huks_Result OH_Huks_AsyncAnonAttestKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, const OH_Huks_AsyncAnonAttestCallback callback, void *ctxData)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | [入参] 指向目标密钥别名的指针。 |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | [入参] 获取证书链参数指针。 |
| [const OH_Huks_AsyncAnonAttestCallback](capi-native-huks-api-h.md#oh_huks_asyncanonattestcallback) callback | [入参] 异步操作完成时调用的回调函数指针。 |
| void \*ctxData | [入参] 指向用户定义的上下文数据的指针，直接传递给回调函数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的错误码（**errorCode**）：<br>OH_HUKS_SUCCESS 0：操作成功。<br>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001：该特性暂不支持。<br>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002：获取密钥参数失败。<br>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003：密钥参数非法。<br>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC通信失败。<br>OH_HUKS_ERR_CODE_CRYPTO_FAIL 12000006：加密引擎故障。<br>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011：密钥文件不存在。<br>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012：设备环境或输入参数异常。<br>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMOR 12000014：内存不足。<br>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018：访问组标签指定的组名无效.（API 23版本新增） |

### OH_Huks_InitSession()

```c
struct OH_Huks_Result OH_Huks_InitSession(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *handle, struct OH_Huks_Blob *token)
```

**描述：**

初始化密钥会话接口，并获取一个句柄（必选）和挑战值（可选）。需配合[OH_Huks_UpdateSession](capi-native-huks-api-h.md#oh_huks_updatesession)、 [OH_Huks_FinishSession](capi-native-huks-api-h.md#oh_huks_finishsession)接口使用，如果操作失败则调用[OH_Huks_AbortSession](capi-native-huks-api-h.md#oh_huks_abortsession)接口中止会话。

<!--Device-struct OH_Huks_Result OH_Huks_InitSession(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *handle, struct OH_Huks_Blob *token)--><!--Device-struct OH_Huks_Result OH_Huks_InitSession(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *handle, struct OH_Huks_Blob *token)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | 操作的密钥的别名。 |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | 初始化操作的密钥参数集合。 |
| [struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*handle | 密钥会话的句柄，后续其他操作时传入该句柄，包括[OH_Huks_UpdateSession](capi-native-huks-api-h.md#oh_huks_updatesession)，[OH_Huks_FinishSession](capi-native-huks-api-h.md#oh_huks_finishsession)， [OH_Huks_AbortSession](capi-native-huks-api-h.md#oh_huks_abortsession)。 |
| [struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*token | 存放安全访问控制时传回的token。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS 0：操作成功。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401：参数 keyAlias、paramSet、handle、token存在无效参数。<br>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001：暂不支持该功能。<br>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002：获取密钥参数失败。<br>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003：密钥参数无效。<br>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005：IPC通信失败。<br>OH_HUKS_ERR_CODE_CRYPTO_FAIL 12000006：加密引擎失败。<br>OH_HUKS_ERR_CODE_SESSION_LIMIT 12000010：已达最大会话限制。<br>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011：密钥文件不存在。<br>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012：设备环境或输入参数异常。<br>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014：内存不足。<br>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018：（API 22新增）指定的aead长度无效或者通过访问群组标签指定的群组名无效。<br>OH_HUKS_ERR_CODE_EXTERNAL_MODULE 12000020：（API 22新增）提供者或Ukey内部执行失败。<br>OH_HUKS_ERR_CODE_PIN_LOCKED 12000021：（API 22新增）PIN码被锁定。<br>OH_HUKS_ERR_CODE_PIN_NO_AUTH 12000023：（API 22新增）PIN码未认证通过。<br>OH_HUKS_ERR_CODE_BUSY 12000024：（API 22新增）提供者或Ukey中的资源正在被使用。 |

**参考：**

[OH_Huks_UpdateSession](capi-native-huks-api-h.md#oh_huks_updatesession)
[OH_Huks_FinishSession](capi-native-huks-api-h.md#oh_huks_finishsession)
[OH_Huks_AbortSession](capi-native-huks-api-h.md#oh_huks_abortsession)


### OH_Huks_UpdateSession()

```c
struct OH_Huks_Result OH_Huks_UpdateSession(const struct OH_Huks_Blob *handle, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *inData, struct OH_Huks_Blob *outData)
```

**描述：**

分段添加密钥操作的数据并进行相应的密钥操作，输出处理数据。需要使用[OH_Huks_InitSession](capi-native-huks-api-h.md#oh_huks_initsession)接口生成的句柄来标识会话， 操作完成需要调用[OH_Huks_FinishSession](capi-native-huks-api-h.md#oh_huks_finishsession)接口结束会话，如果操作失败则调用[OH_Huks_AbortSession](capi-native-huks-api-h.md#oh_huks_abortsession)接口中止会话。

<!--Device-struct OH_Huks_Result OH_Huks_UpdateSession(const struct OH_Huks_Blob *handle, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *inData, struct OH_Huks_Blob *outData)--><!--Device-struct OH_Huks_Result OH_Huks_UpdateSession(const struct OH_Huks_Blob *handle, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *inData, struct OH_Huks_Blob *outData)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*handle | 密钥会话句柄，通过[OH_Huks_InitSession](capi-native-huks-api-h.md#oh_huks_initsession)接口生成。 |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | 密钥操作对应的输入参数集。 |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*inData | 要处理的输入数据，如果数据过大，可分片多次调用。 |
| [struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*outData | 经过对应的密钥操作后输出的数据。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS 0：操作成功。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401：参数handle、paramSet、inData、outData存在无效参数。<br>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001：暂不支持该功能。<br>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002：获取密钥参数失败。<br>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003：密钥参数无效。<br>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005：IPC通信失败。<br>OH_HUKS_ERR_CODE_CRYPTO_FAIL 12000006：加密引擎失败。<br>OH_HUKS_ERR_CODE_KEY_AUTH_PERMANENTLY_INVALIDATED 12000007：认证令牌信息校验失败。<br>OH_HUKS_ERR_CODE_KEY_AUTH_VERIFY_FAILED 12000008：认证令牌校验失败。<br>OH_HUKS_ERR_CODE_KEY_AUTH_TIME_OUT 12000009：认证令牌超时。<br>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011：密钥文件不存在，或handle不存在。<br>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012：设备环境或输入参数异常。<br>OH_HUKS_ERR_CODE_CREDENTIAL_NOT_EXIST 12000013：证书不存在。<br>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014：内存不足。<br>OH_HUKS_ERR_CODE_DEVICE_PASSWORD_UNSET 12000016：需要设备密码但没有设置。<br>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018：（API 23新增）通过访问群组标签指定的群组名无效。<br>OH_HUKS_ERR_CODE_EXTERNAL_MODULE 12000020：（API 22新增）提供者或Ukey内部执行失败。<br>OH_HUKS_ERR_CODE_PIN_LOCKED 12000021：（API 22新增）PIN码被锁定。<br>OH_HUKS_ERR_CODE_PIN_NO_AUTH 12000023：（API 22新增）PIN码未认证通过。<br>OH_HUKS_ERR_CODE_BUSY 12000024：（API 22新增）提供者或Ukey中的资源正在被使用。 |

**参考：**

[OH_Huks_InitSession](capi-native-huks-api-h.md#oh_huks_initsession)
[OH_Huks_FinishSession](capi-native-huks-api-h.md#oh_huks_finishsession)
[OH_Huks_AbortSession](capi-native-huks-api-h.md#oh_huks_abortsession)


### OH_Huks_FinishSession()

```c
struct OH_Huks_Result OH_Huks_FinishSession(const struct OH_Huks_Blob *handle, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *inData, struct OH_Huks_Blob *outData)
```

**描述：**

结束密钥会话并进行相应的密钥操作，输出处理数据。需要使用[OH_Huks_InitSession](capi-native-huks-api-h.md#oh_huks_initsession)接口生成的句柄来标识会话， 如果操作失败则调用[OH_Huks_AbortSession](capi-native-huks-api-h.md#oh_huks_abortsession)接口中止会话。

<!--Device-struct OH_Huks_Result OH_Huks_FinishSession(const struct OH_Huks_Blob *handle, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *inData, struct OH_Huks_Blob *outData)--><!--Device-struct OH_Huks_Result OH_Huks_FinishSession(const struct OH_Huks_Blob *handle, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *inData, struct OH_Huks_Blob *outData)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*handle | 密钥会话句柄，通过[OH_Huks_InitSession](capi-native-huks-api-h.md#oh_huks_initsession)接口生成。 |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | 密钥操作对应的输入参数集。 |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*inData | 要处理的输入数据。 |
| [struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*outData | 经过对应的密钥操作后输出的数据。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS 0：操作成功。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401：参数handle、paramSet、inData、outData存在无效参数。<br>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001：暂不支持该功能。<br>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002：获取密钥参数失败。<br>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003：密钥参数无效。<br>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005：IPC通信失败。<br>OH_HUKS_ERR_CODE_CRYPTO_FAIL 12000006：加密引擎失败。<br>OH_HUKS_ERR_CODE_KEY_AUTH_PERMANENTLY_INVALIDATED 12000007：认证令牌信息校验失败。<br>OH_HUKS_ERR_CODE_KEY_AUTH_VERIFY_FAILED 12000008：认证令牌校验失败。<br>OH_HUKS_ERR_CODE_KEY_AUTH_TIME_OUT 12000009：认证令牌超时。<br>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011：密钥文件不存在，或handle不存在。<br>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012：设备环境或输入参数异常。<br>OH_HUKS_ERR_CODE_CREDENTIAL_NOT_EXIST 12000013：证书不存在。<br>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014：内存不足。<br>OH_HUKS_ERR_CODE_DEVICE_PASSWORD_UNSET 12000016：需要设备密码但没有设置。<br>OH_HUKS_ERR_CODE_KEY_ALREADY_EXIST 12000017：（API 20新增）同名密钥已存在。<br>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018：（API 23新增）通过访问群组标签指定的群组名无效。<br>OH_HUKS_ERR_CODE_EXTERNAL_MODULE 12000020：（API 22新增）提供者或Ukey内部执行失败。<br>OH_HUKS_ERR_CODE_PIN_LOCKED 12000021：（API 22新增）PIN码被锁定。<br>OH_HUKS_ERR_CODE_PIN_NO_AUTH 12000023：（API 22新增）PIN码未认证通过。<br>OH_HUKS_ERR_CODE_BUSY 12000024：（API 22新增）提供者或Ukey中的资源正在被使用。 |

**参考：**

[OH_Huks_InitSession](capi-native-huks-api-h.md#oh_huks_initsession)
[OH_Huks_UpdateSession](capi-native-huks-api-h.md#oh_huks_updatesession)
[OH_Huks_AbortSession](capi-native-huks-api-h.md#oh_huks_abortsession)


### OH_Huks_AbortSession()

```c
struct OH_Huks_Result OH_Huks_AbortSession(const struct OH_Huks_Blob *handle, const struct OH_Huks_ParamSet *paramSet)
```

**描述：**

取消密钥会话。需要使用[OH_Huks_InitSession](capi-native-huks-api-h.md#oh_huks_initsession)接口生成的句柄来标识会话。当[OH_Huks_InitSession](capi-native-huks-api-h.md#oh_huks_initsession)、 [OH_Huks_UpdateSession](capi-native-huks-api-h.md#oh_huks_updatesession)、[OH_Huks_FinishSession](capi-native-huks-api-h.md#oh_huks_finishsession)接口操作失败时，需要调用该接口中止会话。

<!--Device-struct OH_Huks_Result OH_Huks_AbortSession(const struct OH_Huks_Blob *handle, const struct OH_Huks_ParamSet *paramSet)--><!--Device-struct OH_Huks_Result OH_Huks_AbortSession(const struct OH_Huks_Blob *handle, const struct OH_Huks_ParamSet *paramSet)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*handle | 密钥会话句柄，通过[OH_Huks_InitSession](capi-native-huks-api-h.md#oh_huks_initsession)接口生成。 |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | 取消密钥会话需要的输入参数集（默认传空）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS 0：操作成功。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401：参数handle、paramSet存在无效参数。<br>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002：获取密钥参数失败。<br>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003：密钥参数无效。<br>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005：IPC通信失败。<br>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011：密钥文件不存在，或handle不存在。<br>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012：设备环境或输入参数异常。<br>OH_HUKS_ERR_CODE_CREDENTIAL_NOT_EXIST 12000013：证书不存在。<br>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014：内存不足。<br>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018：（API 23新增）通过访问群组标签指定的群组名无效。<br>OH_HUKS_ERR_CODE_EXTERNAL_MODULE 12000020：（API 22新增）提供者或Ukey内部执行失败。<br>OH_HUKS_ERR_CODE_BUSY 12000024：（API 22新增）提供者或Ukey中的资源正在被使用。 |

**参考：**

[OH_Huks_InitSession](capi-native-huks-api-h.md#oh_huks_initsession)
[OH_Huks_UpdateSession](capi-native-huks-api-h.md#oh_huks_updatesession)
[OH_Huks_FinishSession](capi-native-huks-api-h.md#oh_huks_finishsession)


### OH_Huks_ListAliases()

```c
struct OH_Huks_Result OH_Huks_ListAliases(const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_KeyAliasSet **outData)
```

**描述：**

获取密钥别名集。

<!--Device-struct OH_Huks_Result OH_Huks_ListAliases(const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_KeyAliasSet **outData)--><!--Device-struct OH_Huks_Result OH_Huks_ListAliases(const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_KeyAliasSet **outData)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | 获取密钥别名集需要的输入参数集（默认传空）。 |
| [struct OH_Huks_KeyAliasSet](capi-hukstypeapi-oh-huks-keyaliasset.md) \*\*outData | 获取的密钥别名集，使用之后需要使用[OH_Huks_FreeKeyAliasSet](capi-native-huks-param-h.md#oh_huks_freekeyaliasset)释放系统分配的内存。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS 0：操作成功。<br>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401：参数paramSet、outData存在无效参数。<br>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005：IPC通信失败。<br>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012：设备环境或输入参数异常。<br>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014：内存不足。<br>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018：（API 23新增）通过访问群组标签指定的群组名无效。 |

### OH_Huks_WrapKey()

```c
struct OH_Huks_Result OH_Huks_WrapKey(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *wrappedKey)
```

**描述：**

导出由特定密钥加密的封装密钥。

<!--Device-struct OH_Huks_Result OH_Huks_WrapKey(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *wrappedKey)--><!--Device-struct OH_Huks_Result OH_Huks_WrapKey(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *wrappedKey)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | 表示要导出的密钥别名。 |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | 表示加密导出密钥的参数集。 |
| [struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*wrappedKey | 表示要导出的封装好的密钥。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS 0：操作成功。<br>OH_HUKS_ERR_CODE_NOT_SUPPORTED_API 801：接口不支持。<br>OH_HUKS_ERR_CODE_FILE_OPERATION_FAIL 12000004：删除或者写文件失败。<br>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005：IPC通信失败。<br>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011：密钥文件不存在。<br>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012：设备环境或输入参数异常。<br>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014：内存不足。<br>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018：密钥别名、参数集或者封装密钥不合法。 |

### OH_Huks_UnwrapKey()

```c
struct OH_Huks_Result OH_Huks_UnwrapKey(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *wrappedKey)
```

**描述：**

导入由特定密钥加密的封装密钥。

<!--Device-struct OH_Huks_Result OH_Huks_UnwrapKey(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *wrappedKey)--><!--Device-struct OH_Huks_Result OH_Huks_UnwrapKey(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *wrappedKey)-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | 表示要导入的密钥别名。在服务进程中，别名必须唯一。否则，密钥将被覆盖。 |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | 表示加密导入密钥的参数集。 |
| [struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*wrappedKey | 表示要导入的封装好的密钥。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | 可能的返回码（errorCode）：<br>OH_HUKS_SUCCESS 0：操作成功。<br>OH_HUKS_ERR_CODE_NOT_SUPPORTED_API 801：接口不支持。<br>OH_HUKS_ERR_CODE_FILE_OPERATION_FAIL 12000004：删除或者写文件失败。<br>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005：IPC通信失败。<br>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012：设备环境或输入参数异常。<br>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014：内存不足。<br>OH_HUKS_ERR_CODE_CALL_SERVICE_FAILED 12000015：连接用户IAM失败。<br>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018：密钥别名、参数集或者封装密钥不合法。 |


