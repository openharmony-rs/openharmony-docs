# @ohos.batteryInfo (Battery Information)
<!--Kit: Basic Services Kit-->
<!--Subsystem: PowerManager-->
<!--Owner: @zhang-yinglie; @volcano_wang-->
<!--Designer: @wangyantian0-->
<!--Tester: @alien0208-->
<!--Adviser: @fang-jinxu-->
<!-- md-trans-meta sourceCommit=c4eac15b3ddd4c1da98b367686ebdc2793c6a796 translatedAt=2026-12-03T11:12:41.924Z pushedAt=2026-12-08T12:23:45.421Z nl=1 -->

This module provides APIs for querying the battery status and charging/discharging status, including the remaining battery capacity, charging status, health status, charger type, voltage, current, and temperature. It is applicable to scenarios where app behavior needs to be adjusted based on the battery status, such as reducing power consumption when the battery is low and starting high-power tasks during charging. This module can help you perceive the device battery status in real time, optimize app power consumption strategies, and improve user experience.

> **NOTE**
>
> The initial APIs of this module are supported since API version 6. Newly added APIs will be marked with a superscript to indicate their earliest API version.


## Modules to Import

```js
import { batteryInfo } from '@kit.BasicServicesKit';
```

## Constants

Describes battery information.

**System capability**: SystemCapability.PowerManager.BatteryManager.Core

| Name     | Type       | Read-Only|  Description    |
| --------------- | ------------------- | ---- | ---------------------|
| batterySOC                                | number                                         | Yes  | Battery SOC. The value range is [0, 100].<br>**Atomic service API**: This API can be used in atomic services since API version 12.                           |
| chargingStatus                            | [BatteryChargeState](#batterychargestate)      | Yes  | Charging status of the current device battery.<br>**Atomic service API**: This API can be used in atomic services since API version 12.                               |
| healthStatus                              | [BatteryHealthState](#batteryhealthstate)      | Yes  | Battery health status of the device.                              |
| pluggedType                               | [BatteryPluggedType](#batterypluggedtype)      | Yes  | Charger type of the device.                            |
| voltage                                   | number                                         | Yes  | Battery voltage of the device, in unit of microvolt.                        |
| technology                                | string                                         | Yes  | Battery technology of the device.                              |
| batteryTemperature                        | number                                         | Yes  | Battery temperature of the device, in unit of 0.1°C.                   |
| isBatteryPresent<sup>7+</sup>             | boolean                                        | Yes   | Whether the current device supports a battery and whether the battery is present. The value **true** indicates that the device supports a battery and the battery is present, and **false** indicates that the device does not support a battery or the battery is not present. The default value is **true**. |
| batteryCapacityLevel<sup>9+</sup>         | [BatteryCapacityLevel](#batterycapacitylevel9) | Yes  | Battery level of the device.                             |
| nowCurrent<sup>12+</sup>                  | number                                         | Yes  | Battery current of the device, in unit of mA.                       |

**Example**

  ```ts
  import { batteryInfo } from '@kit.BasicServicesKit';

  let batterySOCInfo: number = batteryInfo.batterySOC;
  console.info('The batterySOCInfo is: ' + batterySOCInfo);

  let chargingStatusInfo = batteryInfo.chargingStatus;
  console.info('The chargingStatusInfo is: ' + chargingStatusInfo);

  let healthStatusInfo = batteryInfo.healthStatus;
  console.info('The healthStatusInfo is: ' + healthStatusInfo);

  let pluggedTypeInfo = batteryInfo.pluggedType;
  console.info('The pluggedTypeInfo is: ' + pluggedTypeInfo);

  let voltageInfo: number = batteryInfo.voltage;
  console.info('The voltageInfo is: ' + voltageInfo);

  let technologyInfo: string = batteryInfo.technology;
  console.info('The technologyInfo is: ' + technologyInfo);

  let batteryTemperatureInfo: number = batteryInfo.batteryTemperature;
  console.info('The batteryTemperatureInfo is: ' + batteryTemperatureInfo);

  let isBatteryPresentInfo: boolean = batteryInfo.isBatteryPresent;
  console.info('The isBatteryPresentInfo is: ' + isBatteryPresentInfo);

  let batteryCapacityLevelInfo = batteryInfo.batteryCapacityLevel;
  console.info('The batteryCapacityLevelInfo is: ' + batteryCapacityLevelInfo);

  let nowCurrentInfo: number = batteryInfo.nowCurrent;
  console.info('The nowCurrentInfo is: ' + nowCurrentInfo);
  ```

## BatteryPluggedType

Enumerates charger types.

**System capability**: SystemCapability.PowerManager.BatteryManager.Core

| Name      | Value | Description             |
| -------- | ---- | ----------------- |
| NONE     | 0    | No charger is connected.      |
| AC       | 1    | AC charger.|
| USB      | 2    | USB charger.  |
| WIRELESS | 3    | Wireless charger.|

## BatteryChargeState

Enumerates charging states.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.PowerManager.BatteryManager.Core

| Name     | Value | Description           |
| ------- | ---- | --------------- |
| NONE    | 0    | The battery is not being charged.    |
| ENABLE  | 1    | Charging enabled.  |
| DISABLE | 2    | Charging disabled.  |
| FULL    | 3    | The battery is fully charged.|

## BatteryHealthState

Enumerates battery health states.

**System capability**: SystemCapability.PowerManager.BatteryManager.Core

| Name         | Value | Description          |
| ----------- | ---- | -------------- |
| UNKNOWN     | 0    | Unknown state.   |
| GOOD        | 1    | The battery is in the healthy state.  |
| OVERHEAT    | 2    | The battery is overheated.  |
| OVERVOLTAGE | 3    | The battery voltage is over high.  |
| COLD        | 4    | The battery temperature is low.  |
| DEAD        | 5    | The battery health status is dead, meaning the battery can no longer be used normally. |

## BatteryCapacityLevel<sup>9+</sup>

Enumerates the battery levels. Differentiated strategies can be used based on the battery level, for example, restricting background tasks and high-power functions at a low battery level (**LEVEL_LOW**) or a critically low battery level (**LEVEL_CRITICAL**), and lifting the restrictions at when the battery level is full (**LEVEL_FULL**).

**System capability**: SystemCapability.PowerManager.BatteryManager.Core

| Name          | Value| Description                      |
| -------------- | ------ | ---------------------------- |
| LEVEL_NONE<sup>23+</sup> | 0      | The battery level is unknown. The system cannot obtain the current battery level. |
| LEVEL_FULL     | 1      | Full battery level.  |
| LEVEL_HIGH     | 2      | High battery level.  |
| LEVEL_NORMAL   | 3      | Normal battery level.|
| LEVEL_LOW      | 4      | Low battery level.  |
| LEVEL_WARNING  | 5      | Alarm battery level.|
| LEVEL_CRITICAL | 6      | Ultra-low battery level.|
| LEVEL_SHUTDOWN | 7      | Power-down battery level.|

## CommonEventBatteryChangedKey<sup>9+</sup>

Enumerates the query keys for the additional information of **COMMON_EVENT_BATTERY_CHANGED**. You need to first subscribe to [COMMON_EVENT_BATTERY_CHANGED](./common_event/commonEventManager-definitions.md#common_event_battery_changed), and then use these query keys in the event callback to extract the corresponding battery status information from the additional event data. For details about how to use it, see [@ohos.commonEventManager (Common Event)](js-apis-commonEventManager.md).

**System capability**: SystemCapability.PowerManager.BatteryManager.Core

| Name                | Value| Description                                            |
| -------------------- | ------ | -------------------------------------------------- |
| EXTRA_SOC            | "soc" | Remaining battery level in percentage.                  |
| EXTRA_CHARGE_STATE   | "chargeState" | Battery charging status of the device.                |
| EXTRA_HEALTH_STATE   | "healthState" | Battery health status of the device.                |
| EXTRA_PLUGGED_TYPE   | "pluggedType" | Type of the charger connected to the device.            |
| EXTRA_VOLTAGE        | "voltage" | Battery voltage of the device.                    |
| EXTRA_TECHNOLOGY     | "technology" | Battery technology of the device.                |
| EXTRA_TEMPERATURE    | "temperature" | Battery temperature of the device.                    |
| EXTRA_PRESENT        | "present" | Whether the battery is supported by the device or installed.|
| EXTRA_CAPACITY_LEVEL | "capacityLevel" | Battery level of the device.                |
