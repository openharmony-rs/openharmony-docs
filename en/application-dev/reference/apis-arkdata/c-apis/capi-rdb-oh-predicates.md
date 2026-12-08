# OH_Predicates

```c
typedef struct OH_Predicates {...} OH_Predicates
```

## Overview

Define the OH_Predicates structure type.

<!--Device-typedef struct OH_Predicates {...} OH_Predicates--><!--Device-typedef struct OH_Predicates {...} OH_Predicates-End-->

**System capability**: SystemCapability.DistributedDataManager.RelationalStore.Core

**Since**: 10

**Related module**: [RDB](capi-arkdata-rdb.md)

**Header file**: [oh_predicates.h](capi-oh-predicates-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| int64_t id | The id used to uniquely identify the OH_Predicates struct.<br><!--Device-int64_t id--><!--Device-int64_t id-End--> |


### Member functions

| Name | Description |
| -- | -- |
| [OH_Predicates \*(\*equalTo)(OH_Predicates \*predicates, const char \*field, OH_VObject \*valueObject)](#equalto) | Function pointer. Restricts the value of the field to be equal to the specified value to the predicates.<br> This method is similar to = of the SQL statement. |
| [OH_Predicates \*(\*notEqualTo)(OH_Predicates \*predicates, const char \*field, OH_VObject \*valueObject)](#notequalto) | Function pointer. Restricts the value of the field to be not equal to the specified value to the predicates.<br> This method is similar to != of the SQL statement. |
| [OH_Predicates \*(\*beginWrap)(OH_Predicates \*predicates)](#beginwrap) | Function pointer. Add left parenthesis to predicate.<br> This method is similar to ( of the SQL statement. |
| [OH_Predicates \*(\*endWrap)(OH_Predicates \*predicates)](#endwrap) | Function pointer. Add right parenthesis to predicate.<br> This method is similar to ) of the SQL statement. |
| [OH_Predicates \*(\*orOperate)(OH_Predicates \*predicates)](#oroperate) | Function pointer. Adds an or condition to the predicates.<br> This method is similar to OR of the SQL statement. |
| [OH_Predicates \*(\*andOperate)(OH_Predicates \*predicates)](#andoperate) | Function pointer. Adds an and condition to the predicates.<br> This method is similar to AND of the SQL statement. |
| [OH_Predicates \*(\*isNull)(OH_Predicates \*predicates, const char \*field)](#isnull) | Function pointer. Restricts the value of the field which is null to the predicates.<br> This method is similar to IS NULL of the SQL statement. |
| [OH_Predicates \*(\*isNotNull)(OH_Predicates \*predicates, const char \*field)](#isnotnull) | Function pointer. Restricts the value of the field which is not null to the predicates.<br> This method is similar to IS NOT NULL of the SQL statement. |
| [OH_Predicates \*(\*like)(OH_Predicates \*predicates, const char \*field, OH_VObject \*valueObject)](#like) | Function pointer. Restricts the value of the field to be like the specified value to the predicates.<br> This method is similar to LIKE of the SQL statement. |
| [OH_Predicates \*(\*between)(OH_Predicates \*predicates, const char \*field, OH_VObject \*valueObject)](#between) | Function pointer. Restricts the value of the field to be between the specified value to the predicates.<br> This method is similar to BETWEEN of the SQL statement. |
| [OH_Predicates \*(\*notBetween)(OH_Predicates \*predicates, const char \*field, OH_VObject \*valueObject)](#notbetween) | Function pointer. Restricts the value of the field to be not between the specified value to the predicates.<br> This method is similar to NOT BETWEEN of the SQL statement. |
| [OH_Predicates \*(\*greaterThan)(OH_Predicates \*predicates, const char \*field, OH_VObject \*valueObject)](#greaterthan) | Function pointer. Restricts the value of the field to be greater than the specified value to the predicates.<br> This method is similar to > of the SQL statement. |
| [OH_Predicates \*(\*lessThan)(OH_Predicates \*predicates, const char \*field, OH_VObject \*valueObject)](#lessthan) | Function pointer. Restricts the value of the field to be less than the specified value to the predicates.<br> This method is similar to < of the SQL statement. |
| [OH_Predicates \*(\*greaterThanOrEqualTo)(OH_Predicates \*predicates, const char \*field, OH_VObject \*valueObject)](#greaterthanorequalto) | Function pointer. Restricts the value of the field to be greater than or equal to the specified value to the predicates.<br> This method is similar to >= of the SQL statement. |
| [OH_Predicates \*(\*lessThanOrEqualTo)(OH_Predicates \*predicates, const char \*field, OH_VObject \*valueObject)](#lessthanorequalto) | Function pointer. Restricts the value of the field to be less than or equal to the specified value to the predicates.<br> This method is similar to <= of the SQL statement. |
| [OH_Predicates \*(\*orderBy)(OH_Predicates \*predicates, const char \*field, OH_OrderType type)](#orderby) | Function pointer. Restricts the ascending or descending order of the return list. When there are several orders, the one close to the head has the highest priority.<br> This method is similar ORDER BY the SQL statement. |
| [OH_Predicates \*(\*distinct)(OH_Predicates \*predicates)](#distinct) | Function pointer. Configure predicates to filter duplicate records and retain only one of them.<br> This method is similar DISTINCT the SQL statement. |
| [OH_Predicates \*(\*limit)(OH_Predicates \*predicates, unsigned int value)](#limit) | Function pointer. Predicate for setting the maximum number of data records.<br> This method is similar LIMIT the SQL statement. |
| [OH_Predicates \*(\*offset)(OH_Predicates \*predicates, unsigned int rowOffset)](#offset) | Function pointer. Configure the predicate to specify the starting position of the returned result.<br> This method is similar OFFSET the SQL statement. |
| [OH_Predicates \*(\*groupBy)(OH_Predicates \*predicates, char const \*const \*fields, int length)](#groupby) | Function pointer. Configure predicates to group query results by specified columns.<br> This method is similar GROUP BY the SQL statement. |
| [OH_Predicates \*(\*in)(OH_Predicates \*predicates, const char \*field, OH_VObject \*valueObject)](#in) | Function pointer. Configure the predicate to match the specified field and the value within the given array range.<br> This method is similar IN the SQL statement. |
| [OH_Predicates \*(\*notIn)(OH_Predicates \*predicates, const char \*field, OH_VObject \*valueObject)](#notin) | Function pointer. Configure the predicate to match the specified field and the value not within the given array range.<br> This method is similar NOT IN the SQL statement. |
| [OH_Predicates \*(\*clear)(OH_Predicates \*predicates)](#clear) | Function pointer. Initialize OH_Predicates object. |
| [int (\*destroy)(OH_Predicates \*predicates)](#destroy) | Destroy the [OH_Predicates](capi-rdb-oh-predicates.md) object and reclaim the memory occupied by the object. |

## Member function description

### equalTo()

```c
OH_Predicates *(*equalTo)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)
```

**Description**

Function pointer. Restricts the value of the field to be equal to the specified value to the predicates.<br> This method is similar to = of the SQL statement.

<!--Device-OH_Predicates *(*equalTo)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)--><!--Device-OH_Predicates *(*equalTo)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |
| const char \*field | Indicates the column name in the database table. |
| [OH_VObject](capi-rdb-oh-vobject.md) \*valueObject | Represents a pointer to an [OH_VObject](capi-rdb-oh-vobject.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

OH_Predicates, OH_VObject


### notEqualTo()

```c
OH_Predicates *(*notEqualTo)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)
```

**Description**

Function pointer. Restricts the value of the field to be not equal to the specified value to the predicates.<br> This method is similar to != of the SQL statement.

<!--Device-OH_Predicates *(*notEqualTo)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)--><!--Device-OH_Predicates *(*notEqualTo)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |
| const char \*field | Indicates the column name in the database table. |
| [OH_VObject](capi-rdb-oh-vobject.md) \*valueObject | Represents a pointer to an [OH_VObject](capi-rdb-oh-vobject.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

OH_Predicates, OH_VObject


### beginWrap()

```c
OH_Predicates *(*beginWrap)(OH_Predicates *predicates)
```

**Description**

Function pointer. Add left parenthesis to predicate.<br> This method is similar to ( of the SQL statement.

<!--Device-OH_Predicates *(*beginWrap)(OH_Predicates *predicates)--><!--Device-OH_Predicates *(*beginWrap)(OH_Predicates *predicates)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

[OH_Predicates](capi-rdb-oh-predicates.md)


### endWrap()

```c
OH_Predicates *(*endWrap)(OH_Predicates *predicates)
```

**Description**

Function pointer. Add right parenthesis to predicate.<br> This method is similar to ) of the SQL statement.

<!--Device-OH_Predicates *(*endWrap)(OH_Predicates *predicates)--><!--Device-OH_Predicates *(*endWrap)(OH_Predicates *predicates)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

[OH_Predicates](capi-rdb-oh-predicates.md)


### orOperate()

```c
OH_Predicates *(*orOperate)(OH_Predicates *predicates)
```

**Description**

Function pointer. Adds an or condition to the predicates.<br> This method is similar to OR of the SQL statement.

<!--Device-OH_Predicates *(*orOperate)(OH_Predicates *predicates)--><!--Device-OH_Predicates *(*orOperate)(OH_Predicates *predicates)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

[OH_Predicates](capi-rdb-oh-predicates.md)


### andOperate()

```c
OH_Predicates *(*andOperate)(OH_Predicates *predicates)
```

**Description**

Function pointer. Adds an and condition to the predicates.<br> This method is similar to AND of the SQL statement.

<!--Device-OH_Predicates *(*andOperate)(OH_Predicates *predicates)--><!--Device-OH_Predicates *(*andOperate)(OH_Predicates *predicates)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

[OH_Predicates](capi-rdb-oh-predicates.md)


### isNull()

```c
OH_Predicates *(*isNull)(OH_Predicates *predicates, const char *field)
```

**Description**

Function pointer. Restricts the value of the field which is null to the predicates.<br> This method is similar to IS NULL of the SQL statement.

<!--Device-OH_Predicates *(*isNull)(OH_Predicates *predicates, const char *field)--><!--Device-OH_Predicates *(*isNull)(OH_Predicates *predicates, const char *field)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |
| const char \*field | Indicates the column name in the database table. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

[OH_Predicates](capi-rdb-oh-predicates.md)


### isNotNull()

```c
OH_Predicates *(*isNotNull)(OH_Predicates *predicates, const char *field)
```

**Description**

Function pointer. Restricts the value of the field which is not null to the predicates.<br> This method is similar to IS NOT NULL of the SQL statement.

<!--Device-OH_Predicates *(*isNotNull)(OH_Predicates *predicates, const char *field)--><!--Device-OH_Predicates *(*isNotNull)(OH_Predicates *predicates, const char *field)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |
| const char \*field | Indicates the column name in the database table. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

[OH_Predicates](capi-rdb-oh-predicates.md)


### like()

```c
OH_Predicates *(*like)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)
```

**Description**

Function pointer. Restricts the value of the field to be like the specified value to the predicates.<br> This method is similar to LIKE of the SQL statement.

<!--Device-OH_Predicates *(*like)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)--><!--Device-OH_Predicates *(*like)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |
| const char \*field | Indicates the column name in the database table. |
| [OH_VObject](capi-rdb-oh-vobject.md) \*valueObject | Represents a pointer to an [OH_VObject](capi-rdb-oh-vobject.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

OH_Predicates, OH_VObject


### between()

```c
OH_Predicates *(*between)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)
```

**Description**

Function pointer. Restricts the value of the field to be between the specified value to the predicates.<br> This method is similar to BETWEEN of the SQL statement.

<!--Device-OH_Predicates *(*between)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)--><!--Device-OH_Predicates *(*between)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |
| const char \*field | Indicates the column name in the database table. |
| [OH_VObject](capi-rdb-oh-vobject.md) \*valueObject | Represents a pointer to an [OH_VObject](capi-rdb-oh-vobject.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

OH_Predicates, OH_VObject


### notBetween()

```c
OH_Predicates *(*notBetween)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)
```

**Description**

Function pointer. Restricts the value of the field to be not between the specified value to the predicates.<br> This method is similar to NOT BETWEEN of the SQL statement.

<!--Device-OH_Predicates *(*notBetween)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)--><!--Device-OH_Predicates *(*notBetween)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |
| const char \*field | Indicates the column name in the database table. |
| [OH_VObject](capi-rdb-oh-vobject.md) \*valueObject | Represents a pointer to an [OH_VObject](capi-rdb-oh-vobject.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

OH_Predicates, OH_VObject


### greaterThan()

```c
OH_Predicates *(*greaterThan)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)
```

**Description**

Function pointer. Restricts the value of the field to be greater than the specified value to the predicates.<br> This method is similar to > of the SQL statement.

<!--Device-OH_Predicates *(*greaterThan)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)--><!--Device-OH_Predicates *(*greaterThan)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |
| const char \*field | Indicates the column name in the database table. |
| [OH_VObject](capi-rdb-oh-vobject.md) \*valueObject | Represents a pointer to an [OH_VObject](capi-rdb-oh-vobject.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

OH_Predicates, OH_VObject


### lessThan()

```c
OH_Predicates *(*lessThan)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)
```

**Description**

Function pointer. Restricts the value of the field to be less than the specified value to the predicates.<br> This method is similar to < of the SQL statement.

<!--Device-OH_Predicates *(*lessThan)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)--><!--Device-OH_Predicates *(*lessThan)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |
| const char \*field | Indicates the column name in the database table. |
| [OH_VObject](capi-rdb-oh-vobject.md) \*valueObject | Represents a pointer to an [OH_VObject](capi-rdb-oh-vobject.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

OH_Predicates, OH_VObject


### greaterThanOrEqualTo()

```c
OH_Predicates *(*greaterThanOrEqualTo)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)
```

**Description**

Function pointer. Restricts the value of the field to be greater than or equal to the specified value to the predicates.<br> This method is similar to >= of the SQL statement.

<!--Device-OH_Predicates *(*greaterThanOrEqualTo)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)--><!--Device-OH_Predicates *(*greaterThanOrEqualTo)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |
| const char \*field | Indicates the column name in the database table. |
| [OH_VObject](capi-rdb-oh-vobject.md) \*valueObject | Represents a pointer to an [OH_VObject](capi-rdb-oh-vobject.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

OH_Predicates, OH_VObject


### lessThanOrEqualTo()

```c
OH_Predicates *(*lessThanOrEqualTo)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)
```

**Description**

Function pointer. Restricts the value of the field to be less than or equal to the specified value to the predicates.<br> This method is similar to <= of the SQL statement.

<!--Device-OH_Predicates *(*lessThanOrEqualTo)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)--><!--Device-OH_Predicates *(*lessThanOrEqualTo)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |
| const char \*field | Indicates the column name in the database table. |
| [OH_VObject](capi-rdb-oh-vobject.md) \*valueObject | Represents a pointer to an [OH_VObject](capi-rdb-oh-vobject.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

OH_Predicates, OH_VObject


### orderBy()

```c
OH_Predicates *(*orderBy)(OH_Predicates *predicates, const char *field, OH_OrderType type)
```

**Description**

Function pointer. Restricts the ascending or descending order of the return list. When there are several orders, the one close to the head has the highest priority.<br> This method is similar ORDER BY the SQL statement.

<!--Device-OH_Predicates *(*orderBy)(OH_Predicates *predicates, const char *field, OH_OrderType type)--><!--Device-OH_Predicates *(*orderBy)(OH_Predicates *predicates, const char *field, OH_OrderType type)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |
| const char \*field | Indicates the column name in the database table. |
| [OH_OrderType](capi-oh-predicates-h.md#oh_ordertype) type | Indicates the sort [OH_OrderType](capi-oh-predicates-h.md#oh_ordertype) type. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

OH_Predicates, OH_OrderType


### distinct()

```c
OH_Predicates *(*distinct)(OH_Predicates *predicates)
```

**Description**

Function pointer. Configure predicates to filter duplicate records and retain only one of them.<br> This method is similar DISTINCT the SQL statement.

<!--Device-OH_Predicates *(*distinct)(OH_Predicates *predicates)--><!--Device-OH_Predicates *(*distinct)(OH_Predicates *predicates)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

[OH_Predicates](capi-rdb-oh-predicates.md)


### limit()

```c
OH_Predicates *(*limit)(OH_Predicates *predicates, unsigned int value)
```

**Description**

Function pointer. Predicate for setting the maximum number of data records.<br> This method is similar LIMIT the SQL statement.

<!--Device-OH_Predicates *(*limit)(OH_Predicates *predicates, unsigned int value)--><!--Device-OH_Predicates *(*limit)(OH_Predicates *predicates, unsigned int value)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |
| unsigned int value | Indicates the maximum number of records. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

[OH_Predicates](capi-rdb-oh-predicates.md)


### offset()

```c
OH_Predicates *(*offset)(OH_Predicates *predicates, unsigned int rowOffset)
```

**Description**

Function pointer. Configure the predicate to specify the starting position of the returned result.<br> This method is similar OFFSET the SQL statement.

<!--Device-OH_Predicates *(*offset)(OH_Predicates *predicates, unsigned int rowOffset)--><!--Device-OH_Predicates *(*offset)(OH_Predicates *predicates, unsigned int rowOffset)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |
| unsigned int rowOffset | Indicates the number of rows to offset from the beginning. The value is a positive integer. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

[OH_Predicates](capi-rdb-oh-predicates.md)


### groupBy()

```c
OH_Predicates *(*groupBy)(OH_Predicates *predicates, char const *const *fields, int length)
```

**Description**

Function pointer. Configure predicates to group query results by specified columns.<br> This method is similar GROUP BY the SQL statement.

<!--Device-OH_Predicates *(*groupBy)(OH_Predicates *predicates, char const *const *fields, int length)--><!--Device-OH_Predicates *(*groupBy)(OH_Predicates *predicates, char const *const *fields, int length)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |
| char const \*const \*fields | Indicates the column names that the grouping depends on. |
| int length | Indicates the length of fields. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

[OH_Predicates](capi-rdb-oh-predicates.md)


### in()

```c
OH_Predicates *(*in)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)
```

**Description**

Function pointer. Configure the predicate to match the specified field and the value within the given array range.<br> This method is similar IN the SQL statement.

<!--Device-OH_Predicates *(*in)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)--><!--Device-OH_Predicates *(*in)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |
| const char \*field | Indicates the column name in the database table. |
| [OH_VObject](capi-rdb-oh-vobject.md) \*valueObject | Represents a pointer to an [OH_VObject](capi-rdb-oh-vobject.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

OH_Predicates, OH_VObject


### notIn()

```c
OH_Predicates *(*notIn)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)
```

**Description**

Function pointer. Configure the predicate to match the specified field and the value not within the given array range.<br> This method is similar NOT IN the SQL statement.

<!--Device-OH_Predicates *(*notIn)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)--><!--Device-OH_Predicates *(*notIn)(OH_Predicates *predicates, const char *field, OH_VObject *valueObject)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |
| const char \*field | Indicates the column name in the database table. |
| [OH_VObject](capi-rdb-oh-vobject.md) \*valueObject | Represents a pointer to an [OH_VObject](capi-rdb-oh-vobject.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

OH_Predicates, OH_VObject


### clear()

```c
OH_Predicates *(*clear)(OH_Predicates *predicates)
```

**Description**

Function pointer. Initialize OH_Predicates object.

<!--Device-OH_Predicates *(*clear)(OH_Predicates *predicates)--><!--Device-OH_Predicates *(*clear)(OH_Predicates *predicates)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \* | Returns the self. |

**Reference**:

[OH_Predicates](capi-rdb-oh-predicates.md)


### destroy()

```c
int (*destroy)(OH_Predicates *predicates)
```

**Description**

Destroy the [OH_Predicates](capi-rdb-oh-predicates.md) object and reclaim the memory occupied by the object.

<!--Device-int (*destroy)(OH_Predicates *predicates)--><!--Device-int (*destroy)(OH_Predicates *predicates)-End-->

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | Represents a pointer to an [OH_Predicates](capi-rdb-oh-predicates.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution.. |

**Reference**:

[OH_Predicates](capi-rdb-oh-predicates.md)



