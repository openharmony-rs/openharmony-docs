# HapFormInfo (System API)

```TypeScript
interface HapFormInfo
```

Defines the information about the usage record of FA widgets.

**Since:** 9

<!--Device-usageStatistics-interface HapFormInfo--><!--Device-usageStatistics-interface HapFormInfo-End-->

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

Number of clicks on the widget.

**Type:** number

**Since:** 9

<!--Device-HapFormInfo-count: int--><!--Device-HapFormInfo-count: int-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## formDimension

```TypeScript
formDimension: number
```

Widget dimensions.

**Type:** number

**Since:** 9

<!--Device-HapFormInfo-formDimension: int--><!--Device-HapFormInfo-formDimension: int-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## formId

```TypeScript
formId: number
```

Widget ID.

**Type:** number

**Since:** 9

<!--Device-HapFormInfo-formId: long--><!--Device-HapFormInfo-formId: long-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## formLastUsedTime

```TypeScript
formLastUsedTime: number
```

Last time when the widget was clicked, in milliseconds. <br> Unit:ms

**Type:** number

**Since:** 9

<!--Device-HapFormInfo-formLastUsedTime: long--><!--Device-HapFormInfo-formLastUsedTime: long-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## formName

```TypeScript
formName: string
```

Widget name.

**Type:** string

**Since:** 9

<!--Device-HapFormInfo-formName: string--><!--Device-HapFormInfo-formName: string-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.
