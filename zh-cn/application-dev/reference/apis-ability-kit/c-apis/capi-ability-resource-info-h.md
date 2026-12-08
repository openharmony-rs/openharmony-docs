# ability_resource_info.h

## 概述

提供组件资源信息的接口，用于获取组件的以下信息：包名、模块名、组件名、图标、分身索引、是否为默认应用等。

**库：** libbundle_ndk.z.so

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**起始版本：** 21

**相关模块：** [Native_Bundle](capi-ability-kit-native-bundle.md)

## 汇总

### 结构体

| 名称 | 描述 |
| -- | -- |
| [OH_NativeBundle_AbilityResourceInfo](capi-native-bundle-oh-nativebundle-abilityresourceinfo.md) | 表示Ability资源信息，用于存储和传递Ability的基本配置信息，包括名称、类型等属性，适用于Native层查询和管理Ability资源的场景。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [BundleManager_ErrorCode OH_NativeBundle_GetBundleName(OH_NativeBundle_AbilityResourceInfo\* abilityResourceInfo, char\*\* bundleName)](#oh_nativebundle_getbundlename) | 获取组件的包名。在使用该接口之后，为了防止内存泄漏，需要手动释放接口返回的指针。 |
| [BundleManager_ErrorCode OH_NativeBundle_GetModuleName(OH_NativeBundle_AbilityResourceInfo\* abilityResourceInfo, char\*\* moduleName)](#oh_nativebundle_getmodulename) | 获取组件的模块名。在使用该接口之后，为了防止内存泄漏，需要手动释放接口返回的指针。 |
| [BundleManager_ErrorCode OH_NativeBundle_GetAbilityName(OH_NativeBundle_AbilityResourceInfo\* abilityResourceInfo, char\*\* abilityName)](#oh_nativebundle_getabilityname) | 获取组件名。在使用该接口之后，为了防止内存泄漏，需要手动释放接口返回的指针。 |
| [BundleManager_ErrorCode OH_NativeBundle_GetLabel(OH_NativeBundle_AbilityResourceInfo\* abilityResourceInfo, char\*\* label)](#oh_nativebundle_getlabel) | 获取组件的应用名称。在使用该接口之后，为了防止内存泄漏，需要手动释放接口返回的指针。 |
| [BundleManager_ErrorCode OH_NativeBundle_GetAppIndex(OH_NativeBundle_AbilityResourceInfo\* abilityResourceInfo, int\* appIndex)](#oh_nativebundle_getappindex) | 获取组件的分身索引。 |
| [BundleManager_ErrorCode OH_NativeBundle_CheckDefaultApp(OH_NativeBundle_AbilityResourceInfo\* abilityResourceInfo, bool\* isDefault)](#oh_nativebundle_checkdefaultapp) | 查询组件所属的应用是否为默认应用。 |
| [BundleManager_ErrorCode OH_AbilityResourceInfo_Destroy(OH_NativeBundle_AbilityResourceInfo\* abilityResourceInfo, size_t count)](#oh_abilityresourceinfo_destroy) | 释放组件资源信息的内存。 |
| [int OH_NativeBundle_GetSize()](#oh_nativebundle_getsize) | 获取单个结构体[OH_NativeBundle_AbilityResourceInfo](capi-native-bundle-oh-nativebundle-abilityresourceinfo.md)的大小。 |
| [BundleManager_ErrorCode OH_NativeBundle_GetDrawableDescriptor(OH_NativeBundle_AbilityResourceInfo\* abilityResourceInfo, ArkUI_DrawableDescriptor\*\* drawableIcon)](#oh_nativebundle_getdrawabledescriptor) | 获取组件图标资源对应的DrawableDescriptor对象。在使用该接口之后，为了防止内存泄漏，需要手动调用[OH_AbilityResourceInfo_Destroy](capi-ability-resource-info-h.md#oh_abilityresourceinfo_destroy) 释放接口返回的指针。 |

## 函数说明

### OH_NativeBundle_GetBundleName()

```c
BundleManager_ErrorCode OH_NativeBundle_GetBundleName(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, char** bundleName)
```

**描述：**

获取组件的包名。在使用该接口之后，为了防止内存泄漏，需要手动释放接口返回的指针。

<!--Device-BundleManager_ErrorCode OH_NativeBundle_GetBundleName(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, char** bundleName)--><!--Device-BundleManager_ErrorCode OH_NativeBundle_GetBundleName(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, char** bundleName)-End-->

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBundle_AbilityResourceInfo](capi-native-bundle-oh-nativebundle-abilityresourceinfo.md)\* abilityResourceInfo | [in] 指定组件资源信息。 |
| char\*\* bundleName | [in] 获取的包名。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [BundleManager_ErrorCode](capi-bundle-manager-common-h.md#bundlemanager_errorcode) | 执行结果。<ul><li>如果获取成功，返回[BUNDLE_MANAGER_ERROR_CODE_NO_ERROR](capi-bundle-manager-common-h.md#bundlemanager_errorcode)。</li><li>如果获取失败，返回[BUNDLE_MANAGER_ERROR_CODE_PARAM_INVALID](capi-bundle-manager-common-h.md#bundlemanager_errorcode)，这是由于abilityResourceInfo为空指针所致。</li></ul> |

### OH_NativeBundle_GetModuleName()

```c
BundleManager_ErrorCode OH_NativeBundle_GetModuleName(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, char** moduleName)
```

**描述：**

获取组件的模块名。在使用该接口之后，为了防止内存泄漏，需要手动释放接口返回的指针。

<!--Device-BundleManager_ErrorCode OH_NativeBundle_GetModuleName(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, char** moduleName)--><!--Device-BundleManager_ErrorCode OH_NativeBundle_GetModuleName(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, char** moduleName)-End-->

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBundle_AbilityResourceInfo](capi-native-bundle-oh-nativebundle-abilityresourceinfo.md)\* abilityResourceInfo | [in] 指定组件资源信息。 |
| char\*\* moduleName | [in] 获取的模块名。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [BundleManager_ErrorCode](capi-bundle-manager-common-h.md#bundlemanager_errorcode) | 执行结果。<ul><li>如果获取成功，返回[BUNDLE_MANAGER_ERROR_CODE_NO_ERROR](capi-bundle-manager-common-h.md#bundlemanager_errorcode)。</li><li>如果获取失败，返回[BUNDLE_MANAGER_ERROR_CODE_PARAM_INVALID](capi-bundle-manager-common-h.md#bundlemanager_errorcode)，这是由于abilityResourceInfo为空指针所致。</li></ul> |

### OH_NativeBundle_GetAbilityName()

```c
BundleManager_ErrorCode OH_NativeBundle_GetAbilityName(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, char** abilityName)
```

**描述：**

获取组件名。在使用该接口之后，为了防止内存泄漏，需要手动释放接口返回的指针。

<!--Device-BundleManager_ErrorCode OH_NativeBundle_GetAbilityName(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, char** abilityName)--><!--Device-BundleManager_ErrorCode OH_NativeBundle_GetAbilityName(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, char** abilityName)-End-->

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBundle_AbilityResourceInfo](capi-native-bundle-oh-nativebundle-abilityresourceinfo.md)\* abilityResourceInfo | [in] 指定组件资源信息。 |
| char\*\* abilityName | [in] 获取的组件名。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [BundleManager_ErrorCode](capi-bundle-manager-common-h.md#bundlemanager_errorcode) | 执行结果。<ul><li>如果获取成功，返回[BUNDLE_MANAGER_ERROR_CODE_NO_ERROR](capi-bundle-manager-common-h.md#bundlemanager_errorcode)。</li><li>如果获取失败，返回[BUNDLE_MANAGER_ERROR_CODE_PARAM_INVALID](capi-bundle-manager-common-h.md#bundlemanager_errorcode)，这是由于abilityResourceInfo为空指针所致。</li></ul> |

### OH_NativeBundle_GetLabel()

```c
BundleManager_ErrorCode OH_NativeBundle_GetLabel(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, char** label)
```

**描述：**

获取组件的应用名称。在使用该接口之后，为了防止内存泄漏，需要手动释放接口返回的指针。

<!--Device-BundleManager_ErrorCode OH_NativeBundle_GetLabel(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, char** label)--><!--Device-BundleManager_ErrorCode OH_NativeBundle_GetLabel(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, char** label)-End-->

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBundle_AbilityResourceInfo](capi-native-bundle-oh-nativebundle-abilityresourceinfo.md)\* abilityResourceInfo | [in] 指定组件资源信息。 |
| char\*\* label | [in] 获取的应用名称。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [BundleManager_ErrorCode](capi-bundle-manager-common-h.md#bundlemanager_errorcode) | 执行结果。<ul><li>如果获取成功，返回[BUNDLE_MANAGER_ERROR_CODE_NO_ERROR](capi-bundle-manager-common-h.md#bundlemanager_errorcode)。</li><li>如果获取失败，返回[BUNDLE_MANAGER_ERROR_CODE_PARAM_INVALID](capi-bundle-manager-common-h.md#bundlemanager_errorcode)，这是由于abilityResourceInfo为空指针所致。</li></ul> |

### OH_NativeBundle_GetAppIndex()

```c
BundleManager_ErrorCode OH_NativeBundle_GetAppIndex(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, int* appIndex)
```

**描述：**

获取组件的分身索引。

<!--Device-BundleManager_ErrorCode OH_NativeBundle_GetAppIndex(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, int* appIndex)--><!--Device-BundleManager_ErrorCode OH_NativeBundle_GetAppIndex(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, int* appIndex)-End-->

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBundle_AbilityResourceInfo](capi-native-bundle-oh-nativebundle-abilityresourceinfo.md)\* abilityResourceInfo | [in] 指定组件资源信息。 |
| int\* appIndex | [in] 获取的分身索引。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [BundleManager_ErrorCode](capi-bundle-manager-common-h.md#bundlemanager_errorcode) | 执行结果。<ul><li>如果获取成功，返回[BUNDLE_MANAGER_ERROR_CODE_NO_ERROR](capi-bundle-manager-common-h.md#bundlemanager_errorcode)。</li><li>如果获取失败，返回[BUNDLE_MANAGER_ERROR_CODE_PARAM_INVALID](capi-bundle-manager-common-h.md#bundlemanager_errorcode)，这是由于abilityResourceInfo为空指针所致。</li></ul> |

### OH_NativeBundle_CheckDefaultApp()

```c
BundleManager_ErrorCode OH_NativeBundle_CheckDefaultApp(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, bool* isDefault)
```

**描述：**

查询组件所属的应用是否为默认应用。

<!--Device-BundleManager_ErrorCode OH_NativeBundle_CheckDefaultApp(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, bool* isDefault)--><!--Device-BundleManager_ErrorCode OH_NativeBundle_CheckDefaultApp(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, bool* isDefault)-End-->

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBundle_AbilityResourceInfo](capi-native-bundle-oh-nativebundle-abilityresourceinfo.md)\* abilityResourceInfo | [in] 指定组件资源信息。 |
| bool\* isDefault | [in] 组件所属的应用是否为默认应用，默认应用是指用户为特定文件类型或操作设定的首选应用。取值true为默认应用，false为非默认应用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [BundleManager_ErrorCode](capi-bundle-manager-common-h.md#bundlemanager_errorcode) | 执行结果。<ul><li>如果查询成功，返回[BUNDLE_MANAGER_ERROR_CODE_NO_ERROR](capi-bundle-manager-common-h.md#bundlemanager_errorcode)。</li><li>如果查询失败，返回[BUNDLE_MANAGER_ERROR_CODE_PARAM_INVALID](capi-bundle-manager-common-h.md#bundlemanager_errorcode)，这是由于abilityResourceInfo为空指针所致。</li></ul> |

### OH_AbilityResourceInfo_Destroy()

```c
BundleManager_ErrorCode OH_AbilityResourceInfo_Destroy(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, size_t count)
```

**描述：**

释放组件资源信息的内存。

<!--Device-BundleManager_ErrorCode OH_AbilityResourceInfo_Destroy(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, size_t count)--><!--Device-BundleManager_ErrorCode OH_AbilityResourceInfo_Destroy(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, size_t count)-End-->

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBundle_AbilityResourceInfo](capi-native-bundle-oh-nativebundle-abilityresourceinfo.md)\* abilityResourceInfo | [in] 要释放的组件资源信息。 |
| size_t count | [in] 表示组件资源信息数组的大小。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [BundleManager_ErrorCode](capi-bundle-manager-common-h.md#bundlemanager_errorcode) | 执行结果。<ul><li>如果释放成功，返回[BUNDLE_MANAGER_ERROR_CODE_NO_ERROR](capi-bundle-manager-common-h.md#bundlemanager_errorcode)。</li><li>如果释放失败，返回[BUNDLE_MANAGER_ERROR_CODE_PARAM_INVALID](capi-bundle-manager-common-h.md#bundlemanager_errorcode)，这是由于abilityResourceInfo为空指针所致。</li></ul> |

### OH_NativeBundle_GetSize()

```c
int OH_NativeBundle_GetSize()
```

**描述：**

获取单个结构体[OH_NativeBundle_AbilityResourceInfo](capi-native-bundle-oh-nativebundle-abilityresourceinfo.md)的大小。

<!--Device-int OH_NativeBundle_GetSize()--><!--Device-int OH_NativeBundle_GetSize()-End-->

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**起始版本：** 21

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回单个结构体[OH_NativeBundle_AbilityResourceInfo](capi-native-bundle-oh-nativebundle-abilityresourceinfo.md)的大小。 |

### OH_NativeBundle_GetDrawableDescriptor()

```c
BundleManager_ErrorCode OH_NativeBundle_GetDrawableDescriptor(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, ArkUI_DrawableDescriptor** drawableIcon)
```

**描述：**

获取组件图标资源对应的DrawableDescriptor对象。在使用该接口之后，为了防止内存泄漏，需要手动调用[OH_AbilityResourceInfo_Destroy](capi-ability-resource-info-h.md#oh_abilityresourceinfo_destroy) 释放接口返回的指针。

<!--Device-BundleManager_ErrorCode OH_NativeBundle_GetDrawableDescriptor(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, ArkUI_DrawableDescriptor** drawableIcon)--><!--Device-BundleManager_ErrorCode OH_NativeBundle_GetDrawableDescriptor(OH_NativeBundle_AbilityResourceInfo* abilityResourceInfo, ArkUI_DrawableDescriptor** drawableIcon)-End-->

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBundle_AbilityResourceInfo](capi-native-bundle-oh-nativebundle-abilityresourceinfo.md)\* abilityResourceInfo | [in] 指定组件资源信息。 |
| [ArkUI_DrawableDescriptor](../../apis-arkui/c-apis/capi-arkui-nativemodule-arkui-drawabledescriptor.md)\*\* drawableIcon | [in] 组件图标资源对应的DrawableDescriptor对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [BundleManager_ErrorCode](capi-bundle-manager-common-h.md#bundlemanager_errorcode) | 执行结果。<ul><li>如果获取成功，返回[BUNDLE_MANAGER_ERROR_CODE_NO_ERROR](capi-bundle-manager-common-h.md#bundlemanager_errorcode)。</li><li>如果获取失败，返回[BUNDLE_MANAGER_ERROR_CODE_PARAM_INVALID](capi-bundle-manager-common-h.md#bundlemanager_errorcode)，这是由于abilityResourceInfo为空指针所致。</li></ul> |


