# oh_preferences_value.h

## Overview

Provides APIs, enums, and structs for accessing the **PreferencesValue** object.

**Library**: libohpreferences.so

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 13

**Related module**: [Preferences](capi-arkdata-preferences.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_PreferencesPair](capi-preferences-oh-preferencespair.md) | OH_PreferencesPair | Defines a struct for the **Preferences** data in KV format. |
| [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) | OH_PreferencesValue | Defines the struct for a **PreferencesValue** object. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [Preference_ValueType](#preference_valuetype) | Preference_ValueType | Enumerates the data types of **PreferencesValue**. |

### Functions

| Name | Description |
| -- | -- |
| [const char \*OH_PreferencesPair_GetKey(const OH_PreferencesPair \*pairs, uint32_t index)](#oh_preferencespair_getkey) | Obtains the key based on the specified index from the KV data. |
| [const OH_PreferencesValue \*OH_PreferencesPair_GetPreferencesValue(const OH_PreferencesPair \*pairs, uint32_t index)](#oh_preferencespair_getpreferencesvalue) | Obtains the value based on the specified index from the KV pairs. |
| [void OH_PreferencesPair_Destroy(OH_PreferencesPair \*pairs, uint32_t count)](#oh_preferencespair_destroy) | Destroys an [OH_PreferencesPair](capi-preferences-oh-preferencespair.md) instance. |
| [Preference_ValueType OH_PreferencesValue_GetValueType(const OH_PreferencesValue \*object)](#oh_preferencesvalue_getvaluetype) | Obtains the data type of a **PreferencesValue** instance. |
| [int OH_PreferencesValue_GetInt(const OH_PreferencesValue \*object, int \*value)](#oh_preferencesvalue_getint) | Obtains an integer from an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [int OH_PreferencesValue_GetBool(const OH_PreferencesValue \*object, bool \*value)](#oh_preferencesvalue_getbool) | Obtains a Boolean value from an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [int OH_PreferencesValue_GetString(const OH_PreferencesValue \*object, char \*\*value, uint32_t \*valueLen)](#oh_preferencesvalue_getstring) | Obtains a string from an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [OH_PreferencesValue\* OH_PreferencesValue_Create(void)](#oh_preferencesvalue_create) | Creates an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [void OH_PreferencesValue_Destroy(OH_PreferencesValue \*value)](#oh_preferencesvalue_destroy) | Destroys an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [int OH_PreferencesValue_SetInt(const OH_PreferencesValue \*object, int value)](#oh_preferencesvalue_setint) | Sets an integer value for an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [int OH_PreferencesValue_SetBool(const OH_PreferencesValue \*object, bool value)](#oh_preferencesvalue_setbool) | Sets a boolean value for an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [int OH_PreferencesValue_SetString(const OH_PreferencesValue \*object, const char \*value)](#oh_preferencesvalue_setstring) | Sets a string value for an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [int OH_PreferencesValue_SetInt64(const OH_PreferencesValue \*object, int64_t value)](#oh_preferencesvalue_setint64) | Sets an int64 value for an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [int OH_PreferencesValue_GetInt64(const OH_PreferencesValue \*object, int64_t \*value)](#oh_preferencesvalue_getint64) | Obtains an int64 value from an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [int OH_PreferencesValue_SetDouble(const OH_PreferencesValue \*object, double value)](#oh_preferencesvalue_setdouble) | Sets a double value for an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [int OH_PreferencesValue_GetDouble(const OH_PreferencesValue \*object, double \*value)](#oh_preferencesvalue_getdouble) | Obtains a double value from an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [int OH_PreferencesValue_SetIntArray(const OH_PreferencesValue \*object, const int \*value, uint32_t count)](#oh_preferencesvalue_setintarray) | Sets an integer array for an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [int OH_PreferencesValue_GetIntArray(const OH_PreferencesValue \*object, int \*\*value, uint32_t \*count)](#oh_preferencesvalue_getintarray) | Obtains an integer array from an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [int OH_PreferencesValue_SetBoolArray(const OH_PreferencesValue \*object, const bool \*value, uint32_t count)](#oh_preferencesvalue_setboolarray) | Sets a boolean array for an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [int OH_PreferencesValue_GetBoolArray(const OH_PreferencesValue \*object, bool \*\*value, uint32_t \*count)](#oh_preferencesvalue_getboolarray) | Obtains a boolean array from an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [int OH_PreferencesValue_SetStringArray(const OH_PreferencesValue \*object, const char \*\*value, uint32_t count)](#oh_preferencesvalue_setstringarray) | Sets a string array for an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [int OH_PreferencesValue_GetStringArray(const OH_PreferencesValue \*object, char \*\*\*value, uint32_t \*count)](#oh_preferencesvalue_getstringarray) | Obtains a string array of an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [int OH_PreferencesValue_SetInt64Array(const OH_PreferencesValue \*object, const int64_t \*value, uint32_t count)](#oh_preferencesvalue_setint64array) | Sets an int64 array for an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [int OH_PreferencesValue_GetInt64Array(const OH_PreferencesValue \*object, int64_t \*\*value, uint32_t \*count)](#oh_preferencesvalue_getint64array) | Obtains an int64 array from an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [int OH_PreferencesValue_SetDoubleArray(const OH_PreferencesValue \*object, const double \*value, uint32_t count)](#oh_preferencesvalue_setdoublearray) | Sets a double array for an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [int OH_PreferencesValue_GetDoubleArray(const OH_PreferencesValue \*object, double \*\*value, uint32_t \*count)](#oh_preferencesvalue_getdoublearray) | Obtains a double array of an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [int OH_PreferencesValue_SetBlob(const OH_PreferencesValue \*object, const uint8_t \*value, uint32_t count)](#oh_preferencesvalue_setblob) | Sets a blob value for an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| [int OH_PreferencesValue_GetBlob(const OH_PreferencesValue \*object, uint8_t \*\*value, uint32_t \*count)](#oh_preferencesvalue_getblob) | Obtains a blob value from an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |

## Enum type description

### Preference_ValueType

```c
enum Preference_ValueType
```

**Description**

Enumerates the data types of **PreferencesValue**.

<!--Device-enum Preference_ValueType--><!--Device-enum Preference_ValueType-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 13

| Enum item | Description |
| -- | -- |
| PREFERENCE_TYPE_NULL = 0 | Null.<br><!--Device-PREFERENCE_TYPE_NULL = 0--><!--Device-PREFERENCE_TYPE_NULL = 0-End--> |
| PREFERENCE_TYPE_INT | Integer.<br><!--Device-PREFERENCE_TYPE_INT--><!--Device-PREFERENCE_TYPE_INT-End--> |
| PREFERENCE_TYPE_BOOL | Boolean.<br><!--Device-PREFERENCE_TYPE_BOOL--><!--Device-PREFERENCE_TYPE_BOOL-End--> |
| PREFERENCE_TYPE_STRING | String.<br><!--Device-PREFERENCE_TYPE_STRING--><!--Device-PREFERENCE_TYPE_STRING-End--> |
| PREFERENCE_TYPE_INT64 | 64-bit integer.<br>**Since**: 23<br><!--Device-PREFERENCE_TYPE_INT64--><!--Device-PREFERENCE_TYPE_INT64-End--> |
| PREFERENCE_TYPE_DOUBLE | Double.<br>**Since**: 23<br><!--Device-PREFERENCE_TYPE_DOUBLE--><!--Device-PREFERENCE_TYPE_DOUBLE-End--> |
| PREFERENCE_TYPE_INT_ARRAY | Integer array.<br>**Since**: 23<br><!--Device-PREFERENCE_TYPE_INT_ARRAY--><!--Device-PREFERENCE_TYPE_INT_ARRAY-End--> |
| PREFERENCE_TYPE_BOOL_ARRAY | Boolean array.<br>**Since**: 23<br><!--Device-PREFERENCE_TYPE_BOOL_ARRAY--><!--Device-PREFERENCE_TYPE_BOOL_ARRAY-End--> |
| PREFERENCE_TYPE_STRING_ARRAY | String array.<br>**Since**: 23<br><!--Device-PREFERENCE_TYPE_STRING_ARRAY--><!--Device-PREFERENCE_TYPE_STRING_ARRAY-End--> |
| PREFERENCE_TYPE_INT64_ARRAY | 64-bit integer array.<br>**Since**: 23<br><!--Device-PREFERENCE_TYPE_INT64_ARRAY--><!--Device-PREFERENCE_TYPE_INT64_ARRAY-End--> |
| PREFERENCE_TYPE_DOUBLE_ARRAY | Double array.<br>**Since**: 23<br><!--Device-PREFERENCE_TYPE_DOUBLE_ARRAY--><!--Device-PREFERENCE_TYPE_DOUBLE_ARRAY-End--> |
| PREFERENCE_TYPE_BLOB | Blob.<br>**Since**: 23<br><!--Device-PREFERENCE_TYPE_BLOB--><!--Device-PREFERENCE_TYPE_BLOB-End--> |
| PREFERENCE_TYPE_BUTT | End type.<br><!--Device-PREFERENCE_TYPE_BUTT--><!--Device-PREFERENCE_TYPE_BUTT-End--> |


## Function description

### OH_PreferencesPair_GetKey()

```c
const char *OH_PreferencesPair_GetKey(const OH_PreferencesPair *pairs, uint32_t index)
```

**Description**

Obtains the key based on the specified index from the KV data.

<!--Device-const char *OH_PreferencesPair_GetKey(const OH_PreferencesPair *pairs, uint32_t index)--><!--Device-const char *OH_PreferencesPair_GetKey(const OH_PreferencesPair *pairs, uint32_t index)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesPair](capi-preferences-oh-preferencespair.md) \*pairs | Pointer to the target [OH_PreferencesPair](capi-preferences-oh-preferencespair.md). |
| uint32_t index | Index of the target [OH_PreferencesPair](capi-preferences-oh-preferencespair.md). |

**Returns**:

| Type | Description |
| -- | -- |
| const char \* | Returns the pointer to the key obtained if the operation is successful; returns a null pointer if the operation fails or invalid parameters are specified. |

**Reference**:

OH_PreferencesPair


### OH_PreferencesPair_GetPreferencesValue()

```c
const OH_PreferencesValue *OH_PreferencesPair_GetPreferencesValue(const OH_PreferencesPair *pairs, uint32_t index)
```

**Description**

Obtains the value based on the specified index from the KV pairs.

<!--Device-const OH_PreferencesValue *OH_PreferencesPair_GetPreferencesValue(const OH_PreferencesPair *pairs, uint32_t index)--><!--Device-const OH_PreferencesValue *OH_PreferencesPair_GetPreferencesValue(const OH_PreferencesPair *pairs, uint32_t index)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesPair](capi-preferences-oh-preferencespair.md) \*pairs | Pointer to the target [OH_PreferencesPair](capi-preferences-oh-preferencespair.md). |
| uint32_t index | Index of the target [OH_PreferencesPair](capi-preferences-oh-preferencespair.md). |

**Returns**:

| Type | Description |
| -- | -- |
| [const OH_PreferencesValue \*](capi-preferences-oh-preferencesvalue.md) | Returns the pointer to the value obtained if the operation is successful; returns a null pointer if the operation fails or invalid parameters are specified. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesPair_Destroy()

```c
void OH_PreferencesPair_Destroy(OH_PreferencesPair *pairs, uint32_t count)
```

**Description**

Destroys an [OH_PreferencesPair](capi-preferences-oh-preferencespair.md) instance.

<!--Device-void OH_PreferencesPair_Destroy(OH_PreferencesPair *pairs, uint32_t count)--><!--Device-void OH_PreferencesPair_Destroy(OH_PreferencesPair *pairs, uint32_t count)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PreferencesPair](capi-preferences-oh-preferencespair.md) \*pairs | Pointer to the target [OH_PreferencesPair](capi-preferences-oh-preferencespair.md) instance. |
| uint32_t count | Size of the KV array to be destroyed. |

**Reference**:

OH_PreferencesPair


### OH_PreferencesValue_GetValueType()

```c
Preference_ValueType OH_PreferencesValue_GetValueType(const OH_PreferencesValue *object)
```

**Description**

Obtains the data type of a **PreferencesValue** instance.

<!--Device-Preference_ValueType OH_PreferencesValue_GetValueType(const OH_PreferencesValue *object)--><!--Device-Preference_ValueType OH_PreferencesValue_GetValueType(const OH_PreferencesValue *object)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [Preference_ValueType](capi-oh-preferences-value-h.md#preference_valuetype) | Returns the obtained data type. If **PREFERENCE_TYPE_NULL** is returned, invalid parameters are passed in. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_GetInt()

```c
int OH_PreferencesValue_GetInt(const OH_PreferencesValue *object, int *value)
```

**Description**

Obtains an integer from an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-int OH_PreferencesValue_GetInt(const OH_PreferencesValue *object, int *value)--><!--Device-int OH_PreferencesValue_GetInt(const OH_PreferencesValue *object, int *value)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| int \*value | Pointer to the integer value obtained. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns an error code. **PREFERENCES_OK** indicates the operation is successful. **PREFERENCES_ERROR_INVALID_PARAM** indicates invalid parameters are specified. **PREFERENCES_ERROR_STORAGE** indicates a storage exception. **PREFERENCES_ERROR_MALLOC** indicates a failure in memory allocation. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_GetBool()

```c
int OH_PreferencesValue_GetBool(const OH_PreferencesValue *object, bool *value)
```

**Description**

Obtains a Boolean value from an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-int OH_PreferencesValue_GetBool(const OH_PreferencesValue *object, bool *value)--><!--Device-int OH_PreferencesValue_GetBool(const OH_PreferencesValue *object, bool *value)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| bool \*value | Pointer to the Boolean value obtained. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns an error code. **PREFERENCES_OK** indicates the operation is successful. **PREFERENCES_ERROR_INVALID_PARAM** indicates invalid parameters are specified. **PREFERENCES_ERROR_STORAGE** indicates a storage exception. **PREFERENCES_ERROR_MALLOC** indicates a failure in memory allocation. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_GetString()

```c
int OH_PreferencesValue_GetString(const OH_PreferencesValue *object, char **value, uint32_t *valueLen)
```

**Description**

Obtains a string from an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-int OH_PreferencesValue_GetString(const OH_PreferencesValue *object, char **value, uint32_t *valueLen)--><!--Device-int OH_PreferencesValue_GetString(const OH_PreferencesValue *object, char **value, uint32_t *valueLen)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| char \*\*value | Double pointer to the string obtained. If the string is not required, you can use [OH_Preferences_FreeString](capi-oh-preferences-h.md#oh_preferences_freestring) to free the string (release the memory occupied by the string). |
| uint32_t \*valueLen | Pointer to the length of the string obtained. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns an error code. **PREFERENCES_OK** indicates the operation is successful. **PREFERENCES_ERROR_INVALID_PARAM** indicates invalid parameters are specified. **PREFERENCES_ERROR_STORAGE** indicates a storage exception. **PREFERENCES_ERROR_MALLOC** indicates a failure in memory allocation. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_Create()

```c
OH_PreferencesValue* OH_PreferencesValue_Create(void)
```

**Description**

Creates an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-OH_PreferencesValue* OH_PreferencesValue_Create(void)--><!--Device-OH_PreferencesValue* OH_PreferencesValue_Create(void)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 23

**Returns**:

| Type | Description |
| -- | -- |
| [OH_PreferencesValue\*](capi-preferences-oh-preferencesvalue.md) | Returns the pointer to the [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) object; returns a null pointer otherwise. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_Destroy()

```c
void OH_PreferencesValue_Destroy(OH_PreferencesValue *value)
```

**Description**

Destroys an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-void OH_PreferencesValue_Destroy(OH_PreferencesValue *value)--><!--Device-void OH_PreferencesValue_Destroy(OH_PreferencesValue *value)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*value | Pointer to the target [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_SetInt()

```c
int OH_PreferencesValue_SetInt(const OH_PreferencesValue *object, int value)
```

**Description**

Sets an integer value for an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-int OH_PreferencesValue_SetInt(const OH_PreferencesValue *object, int value)--><!--Device-int OH_PreferencesValue_SetInt(const OH_PreferencesValue *object, int value)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the target [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| int value | Integer value to be set. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns an error code. **PREFERENCES_OK** indicates the operation is successful. **PREFERENCES_ERROR_INVALID_PARAM** indicates invalid parameters are specified. **PREFERENCES_ERROR_STORAGE** indicates a storage exception. **PREFERENCES_ERROR_MALLOC** indicates a failure in memory allocation. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_SetBool()

```c
int OH_PreferencesValue_SetBool(const OH_PreferencesValue *object, bool value)
```

**Description**

Sets a boolean value for an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-int OH_PreferencesValue_SetBool(const OH_PreferencesValue *object, bool value)--><!--Device-int OH_PreferencesValue_SetBool(const OH_PreferencesValue *object, bool value)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the target [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| bool value | Boolean value to be set. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns an error code. **PREFERENCES_OK** indicates the operation is successful. **PREFERENCES_ERROR_INVALID_PARAM** indicates invalid parameters are specified. **PREFERENCES_ERROR_STORAGE** indicates a storage exception. **PREFERENCES_ERROR_MALLOC** indicates a failure in memory allocation. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_SetString()

```c
int OH_PreferencesValue_SetString(const OH_PreferencesValue *object, const char *value)
```

**Description**

Sets a string value for an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-int OH_PreferencesValue_SetString(const OH_PreferencesValue *object, const char *value)--><!--Device-int OH_PreferencesValue_SetString(const OH_PreferencesValue *object, const char *value)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the target [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| const char \*value | String value to be set. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns an error code. **PREFERENCES_OK** indicates the operation is successful. **PREFERENCES_ERROR_INVALID_PARAM** indicates invalid parameters are specified. **PREFERENCES_ERROR_STORAGE** indicates a storage exception. **PREFERENCES_ERROR_MALLOC** indicates a failure in memory allocation. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_SetInt64()

```c
int OH_PreferencesValue_SetInt64(const OH_PreferencesValue *object, int64_t value)
```

**Description**

Sets an int64 value for an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-int OH_PreferencesValue_SetInt64(const OH_PreferencesValue *object, int64_t value)--><!--Device-int OH_PreferencesValue_SetInt64(const OH_PreferencesValue *object, int64_t value)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the target [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| int64_t value | Int64 value to be set. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns an error code. **PREFERENCES_OK** indicates the operation is successful. **PREFERENCES_ERROR_INVALID_PARAM** indicates invalid parameters are specified. **PREFERENCES_ERROR_STORAGE** indicates a storage exception. **PREFERENCES_ERROR_MALLOC** indicates a failure in memory allocation. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_GetInt64()

```c
int OH_PreferencesValue_GetInt64(const OH_PreferencesValue *object, int64_t *value)
```

**Description**

Obtains an int64 value from an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-int OH_PreferencesValue_GetInt64(const OH_PreferencesValue *object, int64_t *value)--><!--Device-int OH_PreferencesValue_GetInt64(const OH_PreferencesValue *object, int64_t *value)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the target [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| int64_t \*value | Pointer to the obtained int64 value. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns an error code. **PREFERENCES_OK** indicates the operation is successful. **PREFERENCES_ERROR_INVALID_PARAM** indicates invalid parameters are specified. **PREFERENCES_ERROR_STORAGE** indicates a storage exception. **PREFERENCES_ERROR_MALLOC** indicates a failure in memory allocation. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_SetDouble()

```c
int OH_PreferencesValue_SetDouble(const OH_PreferencesValue *object, double value)
```

**Description**

Sets a double value for an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-int OH_PreferencesValue_SetDouble(const OH_PreferencesValue *object, double value)--><!--Device-int OH_PreferencesValue_SetDouble(const OH_PreferencesValue *object, double value)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the target [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| double value | Double value to be set. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns an error code. **PREFERENCES_OK** indicates the operation is successful. **PREFERENCES_ERROR_INVALID_PARAM** indicates invalid parameters are specified. **PREFERENCES_ERROR_STORAGE** indicates a storage exception. **PREFERENCES_ERROR_MALLOC** indicates a failure in memory allocation. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_GetDouble()

```c
int OH_PreferencesValue_GetDouble(const OH_PreferencesValue *object, double *value)
```

**Description**

Obtains a double value from an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-int OH_PreferencesValue_GetDouble(const OH_PreferencesValue *object, double *value)--><!--Device-int OH_PreferencesValue_GetDouble(const OH_PreferencesValue *object, double *value)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the target [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| double \*value | Pointer to the obtained double value. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns an error code. **PREFERENCES_OK** indicates the operation is successful. **PREFERENCES_ERROR_INVALID_PARAM** indicates invalid parameters are specified. **PREFERENCES_ERROR_STORAGE** indicates a storage exception. **PREFERENCES_ERROR_MALLOC** indicates a failure in memory allocation. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_SetIntArray()

```c
int OH_PreferencesValue_SetIntArray(const OH_PreferencesValue *object, const int *value, uint32_t count)
```

**Description**

Sets an integer array for an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-int OH_PreferencesValue_SetIntArray(const OH_PreferencesValue *object, const int *value, uint32_t count)--><!--Device-int OH_PreferencesValue_SetIntArray(const OH_PreferencesValue *object, const int *value, uint32_t count)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the target [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| const int \*value | Integer array to be set. |
| uint32_t count | Pointer to the size of the array to be set. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns an error code. **PREFERENCES_OK** indicates the operation is successful. **PREFERENCES_ERROR_INVALID_PARAM** indicates invalid parameters are specified. **PREFERENCES_ERROR_STORAGE** indicates a storage exception. **PREFERENCES_ERROR_MALLOC** indicates a failure in memory allocation. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_GetIntArray()

```c
int OH_PreferencesValue_GetIntArray(const OH_PreferencesValue *object, int **value, uint32_t *count)
```

**Description**

Obtains an integer array from an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-int OH_PreferencesValue_GetIntArray(const OH_PreferencesValue *object, int **value, uint32_t *count)--><!--Device-int OH_PreferencesValue_GetIntArray(const OH_PreferencesValue *object, int **value, uint32_t *count)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the target [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| int \*\*value | Double pointer to the obtained integer array. |
| uint32_t \*count | Pointer to the size of the array obtained. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns an error code. **PREFERENCES_OK** indicates the operation is successful. **PREFERENCES_ERROR_INVALID_PARAM** indicates invalid parameters are specified. **PREFERENCES_ERROR_STORAGE** indicates a storage exception. **PREFERENCES_ERROR_MALLOC** indicates a failure in memory allocation. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_SetBoolArray()

```c
int OH_PreferencesValue_SetBoolArray(const OH_PreferencesValue *object, const bool *value, uint32_t count)
```

**Description**

Sets a boolean array for an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-int OH_PreferencesValue_SetBoolArray(const OH_PreferencesValue *object, const bool *value, uint32_t count)--><!--Device-int OH_PreferencesValue_SetBoolArray(const OH_PreferencesValue *object, const bool *value, uint32_t count)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the target [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| const bool \*value | Boolean array to be set. |
| uint32_t count | Pointer to the size of the array to be set. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns an error code. **PREFERENCES_OK** indicates the operation is successful. **PREFERENCES_ERROR_INVALID_PARAM** indicates invalid parameters are specified. **PREFERENCES_ERROR_STORAGE** indicates a storage exception. **PREFERENCES_ERROR_MALLOC** indicates a failure in memory allocation. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_GetBoolArray()

```c
int OH_PreferencesValue_GetBoolArray(const OH_PreferencesValue *object, bool **value, uint32_t *count)
```

**Description**

Obtains a boolean array from an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-int OH_PreferencesValue_GetBoolArray(const OH_PreferencesValue *object, bool **value, uint32_t *count)--><!--Device-int OH_PreferencesValue_GetBoolArray(const OH_PreferencesValue *object, bool **value, uint32_t *count)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the target [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| bool \*\*value | Double pointer to the obtained boolean array. |
| uint32_t \*count | Pointer to the size of the array obtained. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns an error code. **PREFERENCES_OK** indicates the operation is successful. **PREFERENCES_ERROR_INVALID_PARAM** indicates invalid parameters are specified. **PREFERENCES_ERROR_STORAGE** indicates a storage exception. **PREFERENCES_ERROR_MALLOC** indicates a failure in memory allocation. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_SetStringArray()

```c
int OH_PreferencesValue_SetStringArray(const OH_PreferencesValue *object, const char **value, uint32_t count)
```

**Description**

Sets a string array for an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-int OH_PreferencesValue_SetStringArray(const OH_PreferencesValue *object, const char **value, uint32_t count)--><!--Device-int OH_PreferencesValue_SetStringArray(const OH_PreferencesValue *object, const char **value, uint32_t count)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the target [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| const char \*\*value | String array to be set. |
| uint32_t count | Pointer to the size of the array to be set. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns an error code. **PREFERENCES_OK** indicates the operation is successful. **PREFERENCES_ERROR_INVALID_PARAM** indicates invalid parameters are specified. **PREFERENCES_ERROR_STORAGE** indicates a storage exception. **PREFERENCES_ERROR_MALLOC** indicates a failure in memory allocation. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_GetStringArray()

```c
int OH_PreferencesValue_GetStringArray(const OH_PreferencesValue *object, char ***value, uint32_t *count)
```

**Description**

Obtains a string array of an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-int OH_PreferencesValue_GetStringArray(const OH_PreferencesValue *object, char ***value, uint32_t *count)--><!--Device-int OH_PreferencesValue_GetStringArray(const OH_PreferencesValue *object, char ***value, uint32_t *count)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the target [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| char \*\*\*value | Double pointer to the obtained string array. |
| uint32_t \*count | Pointer to the size of the array obtained. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns an error code. **PREFERENCES_OK** indicates the operation is successful. **PREFERENCES_ERROR_INVALID_PARAM** indicates invalid parameters are specified. **PREFERENCES_ERROR_STORAGE** indicates a storage exception. **PREFERENCES_ERROR_MALLOC** indicates a failure in memory allocation. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_SetInt64Array()

```c
int OH_PreferencesValue_SetInt64Array(const OH_PreferencesValue *object, const int64_t *value, uint32_t count)
```

**Description**

Sets an int64 array for an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-int OH_PreferencesValue_SetInt64Array(const OH_PreferencesValue *object, const int64_t *value, uint32_t count)--><!--Device-int OH_PreferencesValue_SetInt64Array(const OH_PreferencesValue *object, const int64_t *value, uint32_t count)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the target [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| const int64_t \*value | Int64 array to be set. |
| uint32_t count | Pointer to the size of the array to be set. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns an error code. **PREFERENCES_OK** indicates the operation is successful. **PREFERENCES_ERROR_INVALID_PARAM** indicates invalid parameters are specified. **PREFERENCES_ERROR_STORAGE** indicates a storage exception. **PREFERENCES_ERROR_MALLOC** indicates a failure in memory allocation. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_GetInt64Array()

```c
int OH_PreferencesValue_GetInt64Array(const OH_PreferencesValue *object, int64_t **value, uint32_t *count)
```

**Description**

Obtains an int64 array from an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-int OH_PreferencesValue_GetInt64Array(const OH_PreferencesValue *object, int64_t **value, uint32_t *count)--><!--Device-int OH_PreferencesValue_GetInt64Array(const OH_PreferencesValue *object, int64_t **value, uint32_t *count)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the target [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| int64_t \*\*value | Double pointer to the obtained int64 array. |
| uint32_t \*count | Pointer to the size of the array obtained. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns an error code. **PREFERENCES_OK** indicates the operation is successful. **PREFERENCES_ERROR_INVALID_PARAM** indicates invalid parameters are specified. **PREFERENCES_ERROR_STORAGE** indicates a storage exception. **PREFERENCES_ERROR_MALLOC** indicates a failure in memory allocation. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_SetDoubleArray()

```c
int OH_PreferencesValue_SetDoubleArray(const OH_PreferencesValue *object, const double *value, uint32_t count)
```

**Description**

Sets a double array for an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-int OH_PreferencesValue_SetDoubleArray(const OH_PreferencesValue *object, const double *value, uint32_t count)--><!--Device-int OH_PreferencesValue_SetDoubleArray(const OH_PreferencesValue *object, const double *value, uint32_t count)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the target [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| const double \*value | Double array to be set. |
| uint32_t count | Pointer to the size of the array to be set. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns an error code. **PREFERENCES_OK** indicates the operation is successful. **PREFERENCES_ERROR_INVALID_PARAM** indicates invalid parameters are specified. **PREFERENCES_ERROR_STORAGE** indicates a storage exception. **PREFERENCES_ERROR_MALLOC** indicates a failure in memory allocation. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_GetDoubleArray()

```c
int OH_PreferencesValue_GetDoubleArray(const OH_PreferencesValue *object, double **value, uint32_t *count)
```

**Description**

Obtains a double array of an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-int OH_PreferencesValue_GetDoubleArray(const OH_PreferencesValue *object, double **value, uint32_t *count)--><!--Device-int OH_PreferencesValue_GetDoubleArray(const OH_PreferencesValue *object, double **value, uint32_t *count)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the target [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| double \*\*value | Double pointer to the obtained double array. |
| uint32_t \*count | Pointer to the size of the array obtained. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns an error code. **PREFERENCES_OK** indicates the operation is successful. **PREFERENCES_ERROR_INVALID_PARAM** indicates invalid parameters are specified. **PREFERENCES_ERROR_STORAGE** indicates a storage exception. **PREFERENCES_ERROR_MALLOC** indicates a failure in memory allocation. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_SetBlob()

```c
int OH_PreferencesValue_SetBlob(const OH_PreferencesValue *object, const uint8_t *value, uint32_t count)
```

**Description**

Sets a blob value for an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-int OH_PreferencesValue_SetBlob(const OH_PreferencesValue *object, const uint8_t *value, uint32_t count)--><!--Device-int OH_PreferencesValue_SetBlob(const OH_PreferencesValue *object, const uint8_t *value, uint32_t count)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the target [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| const uint8_t \*value | Blob value to be set. |
| uint32_t count | Pointer to the size of the blob value to be set. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns an error code. **PREFERENCES_OK** indicates the operation is successful. **PREFERENCES_ERROR_INVALID_PARAM** indicates invalid parameters are specified. **PREFERENCES_ERROR_STORAGE** indicates a storage exception. **PREFERENCES_ERROR_MALLOC** indicates a failure in memory allocation. |

**Reference**:

OH_PreferencesValue


### OH_PreferencesValue_GetBlob()

```c
int OH_PreferencesValue_GetBlob(const OH_PreferencesValue *object, uint8_t **value, uint32_t *count)
```

**Description**

Obtains a blob value from an [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance.

<!--Device-int OH_PreferencesValue_GetBlob(const OH_PreferencesValue *object, uint8_t **value, uint32_t *count)--><!--Device-int OH_PreferencesValue_GetBlob(const OH_PreferencesValue *object, uint8_t **value, uint32_t *count)-End-->

**System capability**: SystemCapability.DistributedDataManager.Preferences.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | Pointer to the target [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) instance. |
| uint8_t \*\*value | Double pointer to the obtained blob value. |
| uint32_t \*count | Pointer to the size of the blob value obtained. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns an error code. **PREFERENCES_OK** indicates the operation is successful. **PREFERENCES_ERROR_INVALID_PARAM** indicates invalid parameters are specified. **PREFERENCES_ERROR_STORAGE** indicates a storage exception. **PREFERENCES_ERROR_MALLOC** indicates a failure in memory allocation. |

**Reference**:

OH_PreferencesValue



