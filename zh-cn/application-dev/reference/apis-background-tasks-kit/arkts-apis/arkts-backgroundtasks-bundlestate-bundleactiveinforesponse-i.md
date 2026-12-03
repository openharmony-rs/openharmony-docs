# BundleActiveInfoResponse

```TypeScript
interface BundleActiveInfoResponse
```

提供应用使用时长的具体信息。

**起始版本：** 7

**废弃版本：** 9

<!--Device-bundleState-interface BundleActiveInfoResponse--><!--Device-bundleState-interface BundleActiveInfoResponse-End-->

**系统能力：** SystemCapability.ResourceSchedule.UsageStatistics.App

## 导入模块

```TypeScript
import { bundleState } from '@kit.BackgroundTasksKit';
```

## [key: string]

```TypeScript
[key: string]: BundleStateInfo
```

不同应用的使用时长统计信息。

**类型：** [BundleStateInfo](arkts-backgroundtasks-bundlestate-bundlestateinfo-i.md)

**起始版本：** 7

**废弃版本：** 9

<!--Device-BundleActiveInfoResponse-[key: string]: BundleStateInfo--><!--Device-BundleActiveInfoResponse-[key: string]: BundleStateInfo-End-->

**系统能力：** SystemCapability.ResourceSchedule.UsageStatistics.App
