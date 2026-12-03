# BundleStatsInfo (System API)

```TypeScript
interface BundleStatsInfo
```

Provides the usage duration information of an application.

**Since:** 9

<!--Device-usageStatistics-interface BundleStatsInfo--><!--Device-usageStatistics-interface BundleStatsInfo-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { usageStatistics } from '@kit.BackgroundTasksKit';
```

## abilityInFgTotalTime

```TypeScript
abilityInFgTotalTime?: number
```

Total time that the application runs in the foreground, in milliseconds. <br> Unit:ms

**Type:** number

**Since:** 9

<!--Device-BundleStatsInfo-abilityInFgTotalTime?: long--><!--Device-BundleStatsInfo-abilityInFgTotalTime?: long-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## abilityPrevAccessTime

```TypeScript
abilityPrevAccessTime?: number
```

Last time when the application was used, in milliseconds. <br> Unit:ms

**Type:** number

**Since:** 9

<!--Device-BundleStatsInfo-abilityPrevAccessTime?: long--><!--Device-BundleStatsInfo-abilityPrevAccessTime?: long-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## abilityPrevSeenTime

```TypeScript
abilityPrevSeenTime?: number
```

Last time when the application was visible in the foreground, in milliseconds. <br> Unit:ms

**Type:** number

**Since:** 9

<!--Device-BundleStatsInfo-abilityPrevSeenTime?: long--><!--Device-BundleStatsInfo-abilityPrevSeenTime?: long-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## abilitySeenTotalTime

```TypeScript
abilitySeenTotalTime?: number
```

Total time that the application is visible in the foreground, in milliseconds. <br> Unit:ms

**Type:** number

**Since:** 9

<!--Device-BundleStatsInfo-abilitySeenTotalTime?: long--><!--Device-BundleStatsInfo-abilitySeenTotalTime?: long-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## appIndex

```TypeScript
appIndex?: number
```

Application index.

**Type:** number

**Since:** 15

<!--Device-BundleStatsInfo-appIndex?: int--><!--Device-BundleStatsInfo-appIndex?: int-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## bundleName

```TypeScript
bundleName?: string
```

Bundle name of the application.

**Type:** string

**Since:** 9

<!--Device-BundleStatsInfo-bundleName?: string--><!--Device-BundleStatsInfo-bundleName?: string-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## fgAbilityAccessTotalTime

```TypeScript
fgAbilityAccessTotalTime?: number
```

Total time that the application accesses the foreground, in milliseconds. <br> Unit:ms

**Type:** number

**Since:** 9

<!--Device-BundleStatsInfo-fgAbilityAccessTotalTime?: long--><!--Device-BundleStatsInfo-fgAbilityAccessTotalTime?: long-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## fgAbilityPrevAccessTime

```TypeScript
fgAbilityPrevAccessTime?: number
```

Last time when the application accessed the foreground, in milliseconds. <br> Unit:ms

**Type:** number

**Since:** 9

<!--Device-BundleStatsInfo-fgAbilityPrevAccessTime?: long--><!--Device-BundleStatsInfo-fgAbilityPrevAccessTime?: long-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## id

```TypeScript
id: number
```

User ID.

**Type:** number

**Since:** 9

<!--Device-BundleStatsInfo-id: int--><!--Device-BundleStatsInfo-id: int-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## infosBeginTime

```TypeScript
infosBeginTime?: number
```

Time logged in the first application usage record in the **BundleActiveInfo** object, in milliseconds. <br> Unit:ms

**Type:** number

**Since:** 9

<!--Device-BundleStatsInfo-infosBeginTime?: long--><!--Device-BundleStatsInfo-infosBeginTime?: long-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## infosEndTime

```TypeScript
infosEndTime?: number
```

Time logged in the last application usage record in the **BundleActiveInfo** object, in milliseconds. <br> Unit:ms

**Type:** number

**Since:** 9

<!--Device-BundleStatsInfo-infosEndTime?: long--><!--Device-BundleStatsInfo-infosEndTime?: long-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.
