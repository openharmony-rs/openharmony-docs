# HapModuleInfo (System API)

```TypeScript
interface HapModuleInfo
```

Defines the information about the usage record in the FA model.

**Since:** 9

<!--Device-usageStatistics-interface HapModuleInfo--><!--Device-usageStatistics-interface HapModuleInfo-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { usageStatistics } from '@kit.BackgroundTasksKit';
```

## abilityDescriptionId

```TypeScript
abilityDescriptionId?: number
```

**MainAbility** description ID of the FA.

**Type:** number

**Since:** 9

<!--Device-HapModuleInfo-abilityDescriptionId?: long--><!--Device-HapModuleInfo-abilityDescriptionId?: long-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## abilityIconId

```TypeScript
abilityIconId?: number
```

**MainAbility** icon ID of the FA.

**Type:** number

**Since:** 9

<!--Device-HapModuleInfo-abilityIconId?: long--><!--Device-HapModuleInfo-abilityIconId?: long-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## abilityLableId

```TypeScript
abilityLableId?: number
```

**MainAbility** label ID of the FA.

**Type:** number

**Since:** 9

<!--Device-HapModuleInfo-abilityLableId?: long--><!--Device-HapModuleInfo-abilityLableId?: long-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## abilityName

```TypeScript
abilityName?: string
```

**MainAbility** name of the FA.

**Type:** string

**Since:** 9

<!--Device-HapModuleInfo-abilityName?: string--><!--Device-HapModuleInfo-abilityName?: string-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## appLabelId

```TypeScript
appLabelId?: number
```

Application label ID of the FA.

**Type:** number

**Since:** 9

<!--Device-HapModuleInfo-appLabelId?: long--><!--Device-HapModuleInfo-appLabelId?: long-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## bundleName

```TypeScript
bundleName: string
```

Bundle name.

**Type:** string

**Since:** 9

<!--Device-HapModuleInfo-bundleName: string--><!--Device-HapModuleInfo-bundleName: string-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## descriptionId

```TypeScript
descriptionId?: number
```

Description ID of the application to which the FA belongs.

**Type:** number

**Since:** 9

<!--Device-HapModuleInfo-descriptionId?: long--><!--Device-HapModuleInfo-descriptionId?: long-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## deviceId

```TypeScript
deviceId?: string
```

Device ID.

**Type:** string

**Since:** 9

<!--Device-HapModuleInfo-deviceId?: string--><!--Device-HapModuleInfo-deviceId?: string-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## formRecords

```TypeScript
formRecords: Array<HapFormInfo>
```

Array of widget usage records in the FA.

**Type:** Array&lt;[HapFormInfo](arkts-backgroundtasks-usagestatistics-hapforminfo-i-sys.md)&gt;

**Since:** 9

<!--Device-HapModuleInfo-formRecords: Array<HapFormInfo>--><!--Device-HapModuleInfo-formRecords: Array<HapFormInfo>-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## labelId

```TypeScript
labelId?: number
```

Label ID of the module to which the FA belongs.

**Type:** number

**Since:** 9

<!--Device-HapModuleInfo-labelId?: long--><!--Device-HapModuleInfo-labelId?: long-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## lastModuleUsedTime

```TypeScript
lastModuleUsedTime: number
```

Last time when the FA was used, in milliseconds. <br> Unit:ms

**Type:** number

**Since:** 9

<!--Device-HapModuleInfo-lastModuleUsedTime: long--><!--Device-HapModuleInfo-lastModuleUsedTime: long-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## launchedCount

```TypeScript
launchedCount: number
```

Number of FA startup times.

**Type:** number

**Since:** 9

<!--Device-HapModuleInfo-launchedCount: int--><!--Device-HapModuleInfo-launchedCount: int-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.

## moduleName

```TypeScript
moduleName: string
```

Name of the module to which the FA belongs.

**Type:** string

**Since:** 9

<!--Device-HapModuleInfo-moduleName: string--><!--Device-HapModuleInfo-moduleName: string-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

**System API:** This is a system API.
