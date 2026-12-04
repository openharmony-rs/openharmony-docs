# BundleStateInfo

```TypeScript
interface BundleStateInfo
```

提供应用使用时长的具体信息。

**起始版本：** 7

**废弃版本：** 9

<!--Device-bundleState-interface BundleStateInfo--><!--Device-bundleState-interface BundleStateInfo-End-->

**系统能力：** SystemCapability.ResourceSchedule.UsageStatistics.App

## 导入模块

```TypeScript
import { bundleState } from '@kit.BackgroundTasksKit';
```

## merge

```TypeScript
merge(toMerge: BundleStateInfo): void
```

合并相同包名的应用使用信息。

**起始版本：** 7

**废弃版本：** 9

<!--Device-BundleStateInfo-merge(toMerge: BundleStateInfo): void--><!--Device-BundleStateInfo-merge(toMerge: BundleStateInfo): void-End-->

**系统能力：** SystemCapability.ResourceSchedule.UsageStatistics.App

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| toMerge | [BundleStateInfo](arkts-backgroundtasks-bundlestate-bundlestateinfo-i.md) | 是 | 相同包名的应用使用统计信息。 |

## abilityInFgTotalTime

```TypeScript
abilityInFgTotalTime?: number
```

应用在前台使用的总时间，单位：ms。

**类型：** number

**起始版本：** 7

**废弃版本：** 9

<!--Device-BundleStateInfo-abilityInFgTotalTime?: number--><!--Device-BundleStateInfo-abilityInFgTotalTime?: number-End-->

**系统能力：** SystemCapability.ResourceSchedule.UsageStatistics.App

## abilityPrevAccessTime

```TypeScript
abilityPrevAccessTime?: number
```

应用最后一次使用的时间，单位：ms。

**类型：** number

**起始版本：** 7

**废弃版本：** 9

<!--Device-BundleStateInfo-abilityPrevAccessTime?: number--><!--Device-BundleStateInfo-abilityPrevAccessTime?: number-End-->

**系统能力：** SystemCapability.ResourceSchedule.UsageStatistics.App

## abilityPrevSeenTime

```TypeScript
abilityPrevSeenTime?: number
```

应用最后一次在前台可见的时间，单位：ms。

**类型：** number

**起始版本：** 7

**废弃版本：** 9

<!--Device-BundleStateInfo-abilityPrevSeenTime?: number--><!--Device-BundleStateInfo-abilityPrevSeenTime?: number-End-->

**系统能力：** SystemCapability.ResourceSchedule.UsageStatistics.App

## abilitySeenTotalTime

```TypeScript
abilitySeenTotalTime?: number
```

应用在前台可见的总时间，单位：ms。

**类型：** number

**起始版本：** 7

**废弃版本：** 9

<!--Device-BundleStateInfo-abilitySeenTotalTime?: number--><!--Device-BundleStateInfo-abilitySeenTotalTime?: number-End-->

**系统能力：** SystemCapability.ResourceSchedule.UsageStatistics.App

## bundleName

```TypeScript
bundleName?: string
```

应用包名。

**类型：** string

**起始版本：** 7

**废弃版本：** 9

<!--Device-BundleStateInfo-bundleName?: string--><!--Device-BundleStateInfo-bundleName?: string-End-->

**系统能力：** SystemCapability.ResourceSchedule.UsageStatistics.App

## fgAbilityAccessTotalTime

```TypeScript
fgAbilityAccessTotalTime?: number
```

应用访问前台的总时间，单位：ms。

**类型：** number

**起始版本：** 7

**废弃版本：** 9

<!--Device-BundleStateInfo-fgAbilityAccessTotalTime?: number--><!--Device-BundleStateInfo-fgAbilityAccessTotalTime?: number-End-->

**系统能力：** SystemCapability.ResourceSchedule.UsageStatistics.App

## fgAbilityPrevAccessTime

```TypeScript
fgAbilityPrevAccessTime?: number
```

应用最后一次访问前台的时间，单位：ms。

**类型：** number

**起始版本：** 7

**废弃版本：** 9

<!--Device-BundleStateInfo-fgAbilityPrevAccessTime?: number--><!--Device-BundleStateInfo-fgAbilityPrevAccessTime?: number-End-->

**系统能力：** SystemCapability.ResourceSchedule.UsageStatistics.App

## id

```TypeScript
id: number
```

用户id。

**类型：** number

**起始版本：** 7

**废弃版本：** 9

<!--Device-BundleStateInfo-id: number--><!--Device-BundleStateInfo-id: number-End-->

**系统能力：** SystemCapability.ResourceSchedule.UsageStatistics.App

## infosBeginTime

```TypeScript
infosBeginTime?: number
```

BundleActiveInfo对象中第一条应用使用统计的记录时间，单位：ms。

**类型：** number

**起始版本：** 7

**废弃版本：** 9

<!--Device-BundleStateInfo-infosBeginTime?: number--><!--Device-BundleStateInfo-infosBeginTime?: number-End-->

**系统能力：** SystemCapability.ResourceSchedule.UsageStatistics.App

## infosEndTime

```TypeScript
infosEndTime?: number
```

BundleActiveInfo对象中最后一条应用使用统计的记录时间，单位：ms。

**类型：** number

**起始版本：** 7

**废弃版本：** 9

<!--Device-BundleStateInfo-infosEndTime?: number--><!--Device-BundleStateInfo-infosEndTime?: number-End-->

**系统能力：** SystemCapability.ResourceSchedule.UsageStatistics.App
