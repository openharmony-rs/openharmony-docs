# BundleStateInfo

```TypeScript
interface BundleStateInfo
```

Provides the usage duration information of an application.

**Since:** 7

**Deprecated since:** 9

<!--Device-bundleState-interface BundleStateInfo--><!--Device-bundleState-interface BundleStateInfo-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

## Modules to Import

```TypeScript
import { bundleState } from '@kit.BackgroundTasksKit';
```

## merge

```TypeScript
merge(toMerge: BundleStateInfo): void
```

Merges the device usage statistics of applications with the same bundle name.

**Since:** 7

**Deprecated since:** 9

<!--Device-BundleStateInfo-merge(toMerge: BundleStateInfo): void--><!--Device-BundleStateInfo-merge(toMerge: BundleStateInfo): void-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| toMerge | [BundleStateInfo](arkts-backgroundtasks-bundlestate-bundlestateinfo-i.md) | Yes | Device usage statistics to merge. |

## abilityInFgTotalTime

```TypeScript
abilityInFgTotalTime?: number
```

Total time that the application runs in the foreground, in milliseconds. <br> Unit:ms

**Type:** number

**Since:** 7

**Deprecated since:** 9

<!--Device-BundleStateInfo-abilityInFgTotalTime?: number--><!--Device-BundleStateInfo-abilityInFgTotalTime?: number-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

## abilityPrevAccessTime

```TypeScript
abilityPrevAccessTime?: number
```

Last time when the application was used, in milliseconds. <br> Unit:ms

**Type:** number

**Since:** 7

**Deprecated since:** 9

<!--Device-BundleStateInfo-abilityPrevAccessTime?: number--><!--Device-BundleStateInfo-abilityPrevAccessTime?: number-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

## abilityPrevSeenTime

```TypeScript
abilityPrevSeenTime?: number
```

Last time when the application was visible in the foreground, in milliseconds. <br> Unit:ms

**Type:** number

**Since:** 7

**Deprecated since:** 9

<!--Device-BundleStateInfo-abilityPrevSeenTime?: number--><!--Device-BundleStateInfo-abilityPrevSeenTime?: number-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

## abilitySeenTotalTime

```TypeScript
abilitySeenTotalTime?: number
```

Total time that the application is visible in the foreground, in milliseconds. <br> Unit:ms

**Type:** number

**Since:** 7

**Deprecated since:** 9

<!--Device-BundleStateInfo-abilitySeenTotalTime?: number--><!--Device-BundleStateInfo-abilitySeenTotalTime?: number-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

## bundleName

```TypeScript
bundleName?: string
```

Bundle name of the application.

**Type:** string

**Since:** 7

**Deprecated since:** 9

<!--Device-BundleStateInfo-bundleName?: string--><!--Device-BundleStateInfo-bundleName?: string-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

## fgAbilityAccessTotalTime

```TypeScript
fgAbilityAccessTotalTime?: number
```

Total time that the application accesses the foreground, in milliseconds. <br> Unit:ms

**Type:** number

**Since:** 7

**Deprecated since:** 9

<!--Device-BundleStateInfo-fgAbilityAccessTotalTime?: number--><!--Device-BundleStateInfo-fgAbilityAccessTotalTime?: number-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

## fgAbilityPrevAccessTime

```TypeScript
fgAbilityPrevAccessTime?: number
```

Last time when the application accessed the foreground, in milliseconds. <br> Unit:ms

**Type:** number

**Since:** 7

**Deprecated since:** 9

<!--Device-BundleStateInfo-fgAbilityPrevAccessTime?: number--><!--Device-BundleStateInfo-fgAbilityPrevAccessTime?: number-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

## id

```TypeScript
id: number
```

User ID.

**Type:** number

**Since:** 7

**Deprecated since:** 9

<!--Device-BundleStateInfo-id: number--><!--Device-BundleStateInfo-id: number-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

## infosBeginTime

```TypeScript
infosBeginTime?: number
```

Time logged in the first application usage record in the **BundleActiveInfo** object, in milliseconds. <br> Unit:ms

**Type:** number

**Since:** 7

**Deprecated since:** 9

<!--Device-BundleStateInfo-infosBeginTime?: number--><!--Device-BundleStateInfo-infosBeginTime?: number-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

## infosEndTime

```TypeScript
infosEndTime?: number
```

Time logged in the last application usage record in the **BundleActiveInfo** object, in milliseconds. <br> Unit:ms

**Type:** number

**Since:** 7

**Deprecated since:** 9

<!--Device-BundleStateInfo-infosEndTime?: number--><!--Device-BundleStateInfo-infosEndTime?: number-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App
