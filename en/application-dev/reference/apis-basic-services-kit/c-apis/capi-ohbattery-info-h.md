# ohbattery_info.h

## Overview

Declares the battery APIs that are used to obtain the current battery capacity and power supply type and define common battery events.

**Library**: libohbattery_info.so

**System capability**: SystemCapability.PowerManager.BatteryManager.Core

**Since**: 13

**Related module**: [OH_BatteryInfo](capi-basic-services-kit-oh-batteryinfo.md)

## Summary

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [BatteryInfo_BatteryPluggedType](#batteryinfo_batterypluggedtype) | BatteryInfo_BatteryPluggedType | Enumerates the battery plugged types. |

### Functions

| Name | Description |
| -- | -- |
| [int32_t OH_BatteryInfo_GetCapacity()](#oh_batteryinfo_getcapacity) | Obtains the current battery capacity in percent. |
| [BatteryInfo_BatteryPluggedType OH_BatteryInfo_GetPluggedType()](#oh_batteryinfo_getpluggedtype) | Obtains the battery plugged type. |

### Variables

| Name | Description |
| -- | -- |
| static const char \*COMMON_EVENT_KEY_CAPACITY = "soc" | Defines the common event indicating a battery capacity change.<br>**Since**: 13<br>**System capability**: SystemCapability.PowerManager.BatteryManager.Core<br><!--Device-static const char *COMMON_EVENT_KEY_CAPACITY = "soc"--><!--Device-static const char *COMMON_EVENT_KEY_CAPACITY = "soc"-End--> |
| static const char \*COMMON_EVENT_KEY_CHARGE_STATE = "chargeState" | Defines the common event indicating a charging status change.<br>**Since**: 13<br>**System capability**: SystemCapability.PowerManager.BatteryManager.Core<br><!--Device-static const char *COMMON_EVENT_KEY_CHARGE_STATE = "chargeState"--><!--Device-static const char *COMMON_EVENT_KEY_CHARGE_STATE = "chargeState"-End--> |
| static const char \*COMMON_EVENT_KEY_PLUGGED_TYPE = "pluggedType" | Defines the common event indicating a battery plugged type change.<br>**Since**: 13<br>**System capability**: SystemCapability.PowerManager.BatteryManager.Core<br><!--Device-static const char *COMMON_EVENT_KEY_PLUGGED_TYPE = "pluggedType"--><!--Device-static const char *COMMON_EVENT_KEY_PLUGGED_TYPE = "pluggedType"-End--> |

## Enum type description

### BatteryInfo_BatteryPluggedType

```c
enum BatteryInfo_BatteryPluggedType
```

**Description**

Enumerates the battery plugged types.

<!--Device-enum BatteryInfo_BatteryPluggedType--><!--Device-enum BatteryInfo_BatteryPluggedType-End-->

**System capability**: SystemCapability.PowerManager.BatteryManager.Core

**Since**: 13

| Enum item | Description |
| -- | -- |
| PLUGGED_TYPE_NONE | No power supply.<br>**Since**: 13<br><!--Device-PLUGGED_TYPE_NONE--><!--Device-PLUGGED_TYPE_NONE-End--> |
| PLUGGED_TYPE_AC | AC charging.<br>**Since**: 13<br><!--Device-PLUGGED_TYPE_AC--><!--Device-PLUGGED_TYPE_AC-End--> |
| PLUGGED_TYPE_USB | USB DC charging.<br>**Since**: 13<br><!--Device-PLUGGED_TYPE_USB--><!--Device-PLUGGED_TYPE_USB-End--> |
| PLUGGED_TYPE_WIRELESS | Wireless charging.<br>**Since**: 13<br><!--Device-PLUGGED_TYPE_WIRELESS--><!--Device-PLUGGED_TYPE_WIRELESS-End--> |
| PLUGGED_TYPE_BUTT | Unknown type.<br>**Since**: 13<br><!--Device-PLUGGED_TYPE_BUTT--><!--Device-PLUGGED_TYPE_BUTT-End--> |


## Function description

### OH_BatteryInfo_GetCapacity()

```c
int32_t OH_BatteryInfo_GetCapacity()
```

**Description**

Obtains the current battery capacity in percent.

<!--Device-int32_t OH_BatteryInfo_GetCapacity()--><!--Device-int32_t OH_BatteryInfo_GetCapacity()-End-->

**System capability**: SystemCapability.PowerManager.BatteryManager.Core

**Since**: 13

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | A number in the range from 0 to 100. |

### OH_BatteryInfo_GetPluggedType()

```c
BatteryInfo_BatteryPluggedType OH_BatteryInfo_GetPluggedType()
```

**Description**

Obtains the battery plugged type.

<!--Device-BatteryInfo_BatteryPluggedType OH_BatteryInfo_GetPluggedType()--><!--Device-BatteryInfo_BatteryPluggedType OH_BatteryInfo_GetPluggedType()-End-->

**System capability**: SystemCapability.PowerManager.BatteryManager.Core

**Since**: 13

**Returns**:

| Type | Description |
| -- | -- |
| [BatteryInfo_BatteryPluggedType](capi-ohbattery-info-h.md#batteryinfo_batterypluggedtype) | <ul> <li>[PLUGGED_TYPE_NONE](capi-ohbattery-info-h.md#batteryinfo_batterypluggedtype) if there is no power supply;</li> <li>[PLUGGED_TYPE_AC](capi-ohbattery-info-h.md#batteryinfo_batterypluggedtype) if the power supply is in AC charging mode;</li> <li>[PLUGGED_TYPE_USB](capi-ohbattery-info-h.md#batteryinfo_batterypluggedtype) if the power supply is in USB DC charging mode;</li> <li>[PLUGGED_TYPE_WIRELESS](capi-ohbattery-info-h.md#batteryinfo_batterypluggedtype) if the power supply is in wireless charging mode;</li> <li>[PLUGGED_TYPE_BUTT](capi-ohbattery-info-h.md#batteryinfo_batterypluggedtype) if the battery plugged type is unknown.</li> </ul> |


