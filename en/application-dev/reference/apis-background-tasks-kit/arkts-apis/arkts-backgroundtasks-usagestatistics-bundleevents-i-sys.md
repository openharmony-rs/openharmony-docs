# BundleEvents (System API)

```TypeScript
interface BundleEvents
```

Provides information about an application event.

**Since:** 9

<!--Device-usageStatistics-interface BundleEvents--><!--Device-usageStatistics-interface BundleEvents-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { usageStatistics } from '@kit.BackgroundTasksKit';
```

## appGroup

```TypeScript
appGroup?: number
```

Group of the application by usage priority.

**Type:** number

**Since:** 9

<!--Device-BundleEvents-appGroup?: int--><!--Device-BundleEvents-appGroup?: int-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## bundleName

```TypeScript
bundleName?: string
```

Bundle name of the application.

**Type:** string

**Since:** 9

<!--Device-BundleEvents-bundleName?: string--><!--Device-BundleEvents-bundleName?: string-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## eventId

```TypeScript
eventId?: number
```

Application event type.

**Type:** number

**Since:** 9

<!--Device-BundleEvents-eventId?: int--><!--Device-BundleEvents-eventId?: int-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## eventOccurredTime

```TypeScript
eventOccurredTime?: number
```

Timestamp when the application event occurs, in milliseconds. <br> Unit:ms

**Type:** number

**Since:** 9

<!--Device-BundleEvents-eventOccurredTime?: long--><!--Device-BundleEvents-eventOccurredTime?: long-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## indexOfLink

```TypeScript
indexOfLink?: string
```

Shortcut ID.

**Type:** string

**Since:** 9

<!--Device-BundleEvents-indexOfLink?: string--><!--Device-BundleEvents-indexOfLink?: string-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## nameOfClass

```TypeScript
nameOfClass?: string
```

Class name.

**Type:** string

**Since:** 9

<!--Device-BundleEvents-nameOfClass?: string--><!--Device-BundleEvents-nameOfClass?: string-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.
