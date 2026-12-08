# ohbattery_info.h

## 概述

声明电池API以获取设备当前剩余的电池电量百分比和连接的充电器类型，定义电池相关常见事件等。

**库：** libohbattery_info.so

**系统能力：** SystemCapability.PowerManager.BatteryManager.Core

**起始版本：** 13

**相关模块：** [OH_BatteryInfo](capi-basic-services-kit-oh-batteryinfo.md)

## 汇总

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [BatteryInfo_BatteryPluggedType](#batteryinfo_batterypluggedtype) | BatteryInfo_BatteryPluggedType | 定义连接的充电器类型。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [int32_t OH_BatteryInfo_GetCapacity()](#oh_batteryinfo_getcapacity) | 返回当前电池电量百分比。可用于电池监控应用显示电量信息、低电量提醒功能判断是否需要提示用户、省电模式触发判断等场景。 |
| [BatteryInfo_BatteryPluggedType OH_BatteryInfo_GetPluggedType()](#oh_batteryinfo_getpluggedtype) | 返回连接的充电器类型。可用于充电状态检测应用判断当前充电方式、充电提醒功能展示充电类型图标、省电策略根据充电类型调整等场景。 |

### 变量

| 名称 | 描述 |
| -- | -- |
| static const char \*COMMON_EVENT_KEY_CAPACITY = "soc" | 标识剩余电池电量百分比变化后发送的常见事件。<br>**起始版本：** 13<br>**系统能力：** SystemCapability.PowerManager.BatteryManager.Core<br><!--Device-static const char *COMMON_EVENT_KEY_CAPACITY = "soc"--><!--Device-static const char *COMMON_EVENT_KEY_CAPACITY = "soc"-End--> |
| static const char \*COMMON_EVENT_KEY_CHARGE_STATE = "chargeState" | 标识充电状态更改后发送的常见事件。<br>**起始版本：** 13<br>**系统能力：** SystemCapability.PowerManager.BatteryManager.Core<br><!--Device-static const char *COMMON_EVENT_KEY_CHARGE_STATE = "chargeState"--><!--Device-static const char *COMMON_EVENT_KEY_CHARGE_STATE = "chargeState"-End--> |
| static const char \*COMMON_EVENT_KEY_PLUGGED_TYPE = "pluggedType" | 标识连接的充电器类型更改后发送的常见事件。<br>**起始版本：** 13<br>**系统能力：** SystemCapability.PowerManager.BatteryManager.Core<br><!--Device-static const char *COMMON_EVENT_KEY_PLUGGED_TYPE = "pluggedType"--><!--Device-static const char *COMMON_EVENT_KEY_PLUGGED_TYPE = "pluggedType"-End--> |

## 枚举类型说明

### BatteryInfo_BatteryPluggedType

```c
enum BatteryInfo_BatteryPluggedType
```

**描述：**

定义连接的充电器类型。

<!--Device-enum BatteryInfo_BatteryPluggedType--><!--Device-enum BatteryInfo_BatteryPluggedType-End-->

**系统能力：** SystemCapability.PowerManager.BatteryManager.Core

**起始版本：** 13

| 枚举项 | 描述 |
| -- | -- |
| PLUGGED_TYPE_NONE | 电源已拔下。<br>**起始版本：** 13<br><!--Device-PLUGGED_TYPE_NONE--><!--Device-PLUGGED_TYPE_NONE-End--> |
| PLUGGED_TYPE_AC | 电源是交流充电。<br>**起始版本：** 13<br><!--Device-PLUGGED_TYPE_AC--><!--Device-PLUGGED_TYPE_AC-End--> |
| PLUGGED_TYPE_USB | 电源是USB充电。<br>**起始版本：** 13<br><!--Device-PLUGGED_TYPE_USB--><!--Device-PLUGGED_TYPE_USB-End--> |
| PLUGGED_TYPE_WIRELESS | 电源是无线充电。<br>**起始版本：** 13<br><!--Device-PLUGGED_TYPE_WIRELESS--><!--Device-PLUGGED_TYPE_WIRELESS-End--> |
| PLUGGED_TYPE_BUTT | 未知类型。<br>**起始版本：** 13<br><!--Device-PLUGGED_TYPE_BUTT--><!--Device-PLUGGED_TYPE_BUTT-End--> |


## 函数说明

### OH_BatteryInfo_GetCapacity()

```c
int32_t OH_BatteryInfo_GetCapacity()
```

**描述：**

返回当前电池电量百分比。可用于电池监控应用显示电量信息、低电量提醒功能判断是否需要提示用户、省电模式触发判断等场景。

<!--Device-int32_t OH_BatteryInfo_GetCapacity()--><!--Device-int32_t OH_BatteryInfo_GetCapacity()-End-->

**系统能力：** SystemCapability.PowerManager.BatteryManager.Core

**起始版本：** 13

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 表示当前电池电量百分比，取值范围为0到100之间的整数（包含0和100），返回-1则表示获取电池电量百分比失败。 |

### OH_BatteryInfo_GetPluggedType()

```c
BatteryInfo_BatteryPluggedType OH_BatteryInfo_GetPluggedType()
```

**描述：**

返回连接的充电器类型。可用于充电状态检测应用判断当前充电方式、充电提醒功能展示充电类型图标、省电策略根据充电类型调整等场景。

<!--Device-BatteryInfo_BatteryPluggedType OH_BatteryInfo_GetPluggedType()--><!--Device-BatteryInfo_BatteryPluggedType OH_BatteryInfo_GetPluggedType()-End-->

**系统能力：** SystemCapability.PowerManager.BatteryManager.Core

**起始版本：** 13

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [BatteryInfo_BatteryPluggedType](capi-ohbattery-info-h.md#batteryinfo_batterypluggedtype) | <ul> <li>[PLUGGED_TYPE_NONE](capi-ohbattery-info-h.md#batteryinfo_batterypluggedtype) 如果电源被拔下。</li> <li>[PLUGGED_TYPE_AC](capi-ohbattery-info-h.md#batteryinfo_batterypluggedtype) 如果电源是交流充电。</li> <li>[PLUGGED_TYPE_USB](capi-ohbattery-info-h.md#batteryinfo_batterypluggedtype) 如果电源是USB充电。</li> <li>[PLUGGED_TYPE_WIRELESS](capi-ohbattery-info-h.md#batteryinfo_batterypluggedtype) 如果电源是无线充电。</li> <li>[PLUGGED_TYPE_BUTT](capi-ohbattery-info-h.md#batteryinfo_batterypluggedtype) 如果电源类型未知。</li> </ul> |


