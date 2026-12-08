# Print_PropertyList

```c
typedef struct Print_PropertyList {...} Print_PropertyList
```

## Overview

Defines a printer property list, which is used to store and manage printer properties. You can access and operate printer properties in batches by using the property count and the pointer to the property array. **count**<br>indicates the number of properties, and **list** is a pointer to the property array. The two parameters together indicate a complete set of printer properties, which is applicable to scenarios where multiple printer properties need to be queried or set.

<!--Device-typedef struct Print_PropertyList {...} Print_PropertyList--><!--Device-typedef struct Print_PropertyList {...} Print_PropertyList-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 12

**Related module**: [Print](capi-basic-services-kit-print.md)

**Header file**: [ohprint.h](capi-ohprint-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| uint32_t count | Number of properties. The value must be the same as the actual number of elements in the property array to which **list** points.<br><!--Device-uint32_t count--><!--Device-uint32_t count-End--> |
| [Print_Property](capi-print-print-property.md) \*list | Pointer to the property array, which is used to store printer properties. This parameter must be used together with **count**. The array length is specified by **count**.<br><!--Device-Print_Property *list--><!--Device-Print_Property *list-End--> |


