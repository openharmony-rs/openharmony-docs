# DeviceEventStats (System API)

```TypeScript
interface DeviceEventStats
```

Provides statistics about notifications and system events.

**Since:** 9

<!--Device-usageStatistics-interface DeviceEventStats--><!--Device-usageStatistics-interface DeviceEventStats-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { usageStatistics } from '@kit.BackgroundTasksKit';
```

## count

```TypeScript
count: number
```

Number of application notifications or system event triggering times.

**Type:** number

**Since:** 9

<!--Device-DeviceEventStats-count: int--><!--Device-DeviceEventStats-count: int-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## eventId

```TypeScript
eventId: number
```

Type of the notification or system event.

**Type:** number

**Since:** 9

<!--Device-DeviceEventStats-eventId: int--><!--Device-DeviceEventStats-eventId: int-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## name

```TypeScript
name: string
```

Bundle name of the notification sending application or system event name.

**Type:** string

**Since:** 9

<!--Device-DeviceEventStats-name: string--><!--Device-DeviceEventStats-name: string-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.
