# @ohos.resourceschedule.usageStatistics(Device Usage Statistics)

The **usageStatistics** module provides APIs for collecting statistics on device usage. For example, you can use the APIs to query whether an application is commonly used and an application's priority group, usage duration, system events (hibernation, wakeup, unlocking, and screen locking), application events (foreground, background, and start and end of continuous tasks), and the number of notifications.

**Since:** 9

<!--Device-unnamed-declare namespace usageStatistics--><!--Device-unnamed-declare namespace usageStatistics-End-->

**System capability:** SystemCapability.ResourceSchedule.UsageStatistics.App

## Modules to Import

```TypeScript
import { usageStatistics } from '@kit.BackgroundTasksKit';
```

## Summary

<!--Del-->
### Functions(System API)

| Name | Description |
| --- | --- |
| [isIdleState](arkts-backgroundtasks-usagestatistics-isidlestate-f-sys.md#isidlestate-1) | Checks whether an application is commonly used (with the value of **GroupType** being less than or equal to 30). This API uses an asynchronous callback to return the result. |
| [isIdleState](arkts-backgroundtasks-usagestatistics-isidlestate-f-sys.md#isidlestate-2) | Checks whether an application is commonly used (with the value of **GroupType** being less than or equal to 30). This API uses a promise to return the result. |
| [isIdleStateSync](arkts-backgroundtasks-usagestatistics-isidlestatesync-f-sys.md#isidlestatesync-1) | Checks whether an application is commonly used (with the value of **GroupType** being less than or equal to 30). This API returns the result synchronously. |
| [queryAppGroup](arkts-backgroundtasks-usagestatistics-queryappgroup-f-sys.md#queryappgroup-1) | Queries the priority group of this application. This API uses an asynchronous callback to return the result. |
| [queryAppGroup](arkts-backgroundtasks-usagestatistics-queryappgroup-f-sys.md#queryappgroup-2) | Queries the priority group of this application. This API uses a promise to return the result. |
| [queryAppGroup](arkts-backgroundtasks-usagestatistics-queryappgroup-f-sys.md#queryappgroup-3) | Queries the priority group of the application specified by **bundleName**. This API uses an asynchronous callback to return the result. |
| [queryAppGroup](arkts-backgroundtasks-usagestatistics-queryappgroup-f-sys.md#queryappgroup-4) | Queries the priority group of the application specified by **bundleName**. This API uses a promise to return the result. |
| [queryAppGroupSync](arkts-backgroundtasks-usagestatistics-queryappgroupsync-f-sys.md#queryappgroupsync-1) | Queries the priority group of this application. This API returns the result synchronously. |
| [queryAppGroupSync](arkts-backgroundtasks-usagestatistics-queryappgroupsync-f-sys.md#queryappgroupsync-2) | Queries the priority group of the application specified by **bundleName**. This API returns the result synchronously. |
| [queryAppStatsInfos](arkts-backgroundtasks-usagestatistics-queryappstatsinfos-f-sys.md#queryappstatsinfos-1) | Queries the usage duration of an application (including cloned applications) based on the specified start time and end time, with the minimum granularity of a day. This API uses a promise to return the result. |
| [queryBundleEvents](arkts-backgroundtasks-usagestatistics-querybundleevents-f-sys.md#querybundleevents-1) | Queries events of all applications based on the specified start time and end time. This API uses an asynchronous callback to return the result. |
| [queryBundleEvents](arkts-backgroundtasks-usagestatistics-querybundleevents-f-sys.md#querybundleevents-2) | Queries events of all applications based on the specified start time and end time. This API uses a promise to return the result. |
| [queryBundleEvents](arkts-backgroundtasks-usagestatistics-querybundleevents-f-sys.md#querybundleevents-3) | Queries events of all applications in a specified period based on the specified start time, end time, and maximum number of events to be returned. If the number of events is greater than the value of **maxNum**, the events are sorted in descending order of occurrence time and the first **maxNum** events are returned. Otherwise, all events are returned. This API uses a promise to return the result. |
| [queryBundleStatsInfoByInterval](arkts-backgroundtasks-usagestatistics-querybundlestatsinfobyinterval-f-sys.md#querybundlestatsinfobyinterval-1) | Queries the application usage duration statistics in the specified time frame at the specified interval (daily, weekly, monthly, or annually). This API uses an asynchronous callback to return the result. |
| [queryBundleStatsInfoByInterval](arkts-backgroundtasks-usagestatistics-querybundlestatsinfobyinterval-f-sys.md#querybundlestatsinfobyinterval-2) | Queries the application usage duration statistics in the specified time frame at the specified interval (daily, weekly, monthly, or annually). This API uses a promise to return the result. |
| [queryBundleStatsInfos](arkts-backgroundtasks-usagestatistics-querybundlestatsinfos-f-sys.md#querybundlestatsinfos-1) | Queries the application usage duration statistics based on the specified start time and end time, with the minimum granularity of a day. This API uses an asynchronous callback to return the result. |
| [queryBundleStatsInfos](arkts-backgroundtasks-usagestatistics-querybundlestatsinfos-f-sys.md#querybundlestatsinfos-2) | Queries the application usage duration statistics based on the specified start time and end time, with the minimum granularity of a day. This API uses a promise to return the result. |
| [queryCurrentBundleEvents](arkts-backgroundtasks-usagestatistics-querycurrentbundleevents-f-sys.md#querycurrentbundleevents-1) | Queries events of this application based on the specified start time and end time. This API uses an asynchronous callback to return the result. |
| [queryCurrentBundleEvents](arkts-backgroundtasks-usagestatistics-querycurrentbundleevents-f-sys.md#querycurrentbundleevents-2) | Queries events of this app based on the specified start time and end time. This API uses a promise to return the result. |
| [queryCurrentBundleEvents](arkts-backgroundtasks-usagestatistics-querycurrentbundleevents-f-sys.md#querycurrentbundleevents-3) | Queries events of all applications in a specified period based on the specified start time, end time, and maximum number of events to be returned. If the number of events is greater than the value of **maxNum**, the events are sorted in descending order of occurrence time and the first **maxNum** events are returned. Otherwise, all events are returned. This API uses a promise to return the result. |
| [queryDeviceEventStats](arkts-backgroundtasks-usagestatistics-querydeviceeventstats-f-sys.md#querydeviceeventstats-1) | Queries statistics about system events (hibernation, wakeup, unlocking, and locking) that occur between the specified start time and end time. This API uses an asynchronous callback to return the result. |
| [queryDeviceEventStats](arkts-backgroundtasks-usagestatistics-querydeviceeventstats-f-sys.md#querydeviceeventstats-2) | Queries statistics about system events (hibernation, wakeup, unlocking, and locking) that occur between the specified start time and end time. This API uses a promise to return the result. |
| [queryLastUseTime](arkts-backgroundtasks-usagestatistics-querylastusetime-f-sys.md#querylastusetime-1) | Queries application usage details based on the specified bundle name and application index. The minimum granularity is day. This API uses a promise to return the result. |
| [queryModuleUsageRecords](arkts-backgroundtasks-usagestatistics-querymoduleusagerecords-f-sys.md#querymoduleusagerecords-1) | Queries a given number of usage records of different HAP files for each app in the FA model based on **maxNum**. If the HAP file contains FA widgets, the usage records also contain the widget information. This API uses an asynchronous callback to return the result. |
| [queryModuleUsageRecords](arkts-backgroundtasks-usagestatistics-querymoduleusagerecords-f-sys.md#querymoduleusagerecords-2) | Queries a given number of usage records of different HAP files for each app in the FA model based on **maxNum**. If the HAP file contains FA widgets, the usage records also contain the widget information. This API uses a promise to return the result. |
| [queryModuleUsageRecords](arkts-backgroundtasks-usagestatistics-querymoduleusagerecords-f-sys.md#querymoduleusagerecords-3) | Queries the usage records of different HAP files for each app in the FA model (no more than 1000 records). If the HAP file contains FA widgets, the usage records also contain the widget information. This API uses an asynchronous callback to return the result. |
| [queryModuleUsageRecords](arkts-backgroundtasks-usagestatistics-querymoduleusagerecords-f-sys.md#querymoduleusagerecords-4) | Queries the usage records of different HAP files for each app in the FA model (no more than 1000 records). If the HAP file contains FA widgets, the usage records also contain the widget information. This API uses a promise to return the result. |
| [queryNotificationEventStats](arkts-backgroundtasks-usagestatistics-querynotificationeventstats-f-sys.md#querynotificationeventstats-1) | Queries the number of notifications from all applications based on the specified start time and end time. This API uses an asynchronous callback to return the result. |
| [queryNotificationEventStats](arkts-backgroundtasks-usagestatistics-querynotificationeventstats-f-sys.md#querynotificationeventstats-2) | Queries the number of notifications from all applications based on the specified start time and end time. This API uses a promise to return the result. |
| [registerAppGroupCallBack](arkts-backgroundtasks-usagestatistics-registerappgroupcallback-f-sys.md#registerappgroupcallback-1) | Registers a callback for application group changes. When an application group of the user changes, an [AppGroupCallbackInfo](arkts-backgroundtasks-usagestatistics-appgroupcallbackinfo-i-sys.md) instance is returned to all applications that have registered the callback. This API uses an asynchronous callback to return the result. |
| [registerAppGroupCallBack](arkts-backgroundtasks-usagestatistics-registerappgroupcallback-f-sys.md#registerappgroupcallback-2) | Registers a callback for application group changes. When an application group of the user changes, an [AppGroupCallbackInfo](arkts-backgroundtasks-usagestatistics-appgroupcallbackinfo-i-sys.md) instance is returned to all applications that have registered the callback. This API uses a promise to return the result. |
| [setAppGroup](arkts-backgroundtasks-usagestatistics-setappgroup-f-sys.md#setappgroup-1) | Sets a new group for the app specified by **bundleName**. This API uses an asynchronous callback to return the result. It can be called only by the current app. |
| [setAppGroup](arkts-backgroundtasks-usagestatistics-setappgroup-f-sys.md#setappgroup-2) | Sets a new group for the application specified by **bundleName**. This API uses a promise to return the result. It can be called only by the current application. |
| [unregisterAppGroupCallBack](arkts-backgroundtasks-usagestatistics-unregisterappgroupcallback-f-sys.md#unregisterappgroupcallback-1) | Unregisters the callback for app group changes. This API uses an asynchronous callback to return the result. |
| [unregisterAppGroupCallBack](arkts-backgroundtasks-usagestatistics-unregisterappgroupcallback-f-sys.md#unregisterappgroupcallback-2) | Unregisters the callback for application group changes. This API uses a promise to return the result. |
<!--DelEnd-->

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [AppGroupCallbackInfo](arkts-backgroundtasks-usagestatistics-appgroupcallbackinfo-i-sys.md) | Provides the application group changes returned through a callback. |
| [BundleEvents](arkts-backgroundtasks-usagestatistics-bundleevents-i-sys.md) | Provides information about an application event. |
| [BundleStatsInfo](arkts-backgroundtasks-usagestatistics-bundlestatsinfo-i-sys.md) | Provides the usage duration information of an application. |
| [DeviceEventStats](arkts-backgroundtasks-usagestatistics-deviceeventstats-i-sys.md) | Provides statistics about notifications and system events. |
| [HapFormInfo](arkts-backgroundtasks-usagestatistics-hapforminfo-i-sys.md) | Defines the information about the usage record of FA widgets. |
| [HapModuleInfo](arkts-backgroundtasks-usagestatistics-hapmoduleinfo-i-sys.md) | Defines the information about the usage record in the FA model. |
<!--DelEnd-->

<!--Del-->
### Types(System API)

| Name | Description |
| --- | --- |
| [AppStatsMap](arkts-backgroundtasks-usagestatistics-appstatsmap-t-sys.md) | Provides the detailed usage information of an application (including application clones). |
| [BundleStatsMap](arkts-backgroundtasks-usagestatistics-bundlestatsmap-t-sys.md) | Provides the usage duration information of an application. |
<!--DelEnd-->

<!--Del-->
### Enums(System API)

| Name | Description |
| --- | --- |
| [GroupType](arkts-backgroundtasks-usagestatistics-grouptype-e-sys.md) | Enumerates the application group types. |
| [IntervalType](arkts-backgroundtasks-usagestatistics-intervaltype-e-sys.md) | Enumerates the interval types for querying the application usage duration. |
<!--DelEnd-->
