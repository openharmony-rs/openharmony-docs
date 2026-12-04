# @ohos.enterprise.applicationManager(Application Management)

This module provides application management capabilities, including managing the application running blocklist, application running trustlist, auto-startup application list, keep-alive application list, non-stoppable application list, background freeze-exempt application list, notification trustlist, and cross-device application trustlist. It is suitable for enterprise device management scenarios, enabling control over application running permissions, auto- startup management, keep-alive application management, and more, thereby enhancing enterprise device security and compliance.

> **NOTE:** 
> 
> The APIs of this module can be called only by a device administrator application that is enabled. For details, see
> [MDM Kit Development](../../../mdm/mdm-kit-guide.md). The
> [applicationManager.isAppKioskAllowed](arkts-mdm-applicationmanager-isappkioskallowed-f.md) API is available to all
> applications.

**Since:** 12

<!--Device-unnamed-declare namespace applicationManager--><!--Device-unnamed-declare namespace applicationManager-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

## Modules to Import

```TypeScript
import { applicationManager } from '@kit.MDMKit';
```

## Summary

### Functions

| Name | Description |
| --- | --- |
| [addAllowedDistributeAbilityConnBundles](arkts-mdm-applicationmanager-addalloweddistributeabilityconnbundles-f.md#addalloweddistributeabilityconnbundles-1) | Adds the cross-device application trustlist for a specific distributed service for a specified user. Applications in the trustlist can use the specific distributed service to transfer data across devices without being subject to the restrictions imposed by [setDisallowedPolicyForAccount](arkts-mdm-restrictions-setdisallowedpolicyforaccount-f.md). |
| [addAllowedNotificationBundles](arkts-mdm-applicationmanager-addallowednotificationbundles-f.md#addallowednotificationbundles-1) | Adds applications to the notification trustlist. After the notification trustlist is set, applications not in the trustlist cannot send notifications. |
| [addAllowedRunningBundles](arkts-mdm-applicationmanager-addallowedrunningbundles-f.md#addallowedrunningbundles-1) | Adds applications to the application running trustlist. Only applications in the trustlist are allowed to run under the specified user. |
| [addAutoStartApps](arkts-mdm-applicationmanager-addautostartapps-f.md#addautostartapps-1) | Adds the auto-start applications for the current user. Applications added to the auto-start list via this API cannot be manually disabled for auto-start by users on the device. However, they can be removed from the auto-start list using the [removeAutoStartApps](arkts-mdm-applicationmanager-removeautostartapps-f.md) API. |
| [addAutoStartApps](arkts-mdm-applicationmanager-addautostartapps-f.md#addautostartapps-2) | Adds a list of applications that automatically start upon device startup for a specified user, and sets whether to prohibit the user from manually canceling application auto-start. |
| [addDisallowedRunningBundlesSync](arkts-mdm-applicationmanager-adddisallowedrunningbundlessync-f.md#adddisallowedrunningbundlessync-1) | Adds applications to the application running blocklist. Applications added to the blocklist are not allowed to run under the current or specified user. Since API version 21, if the application running trustlist [addAllowedRunningBundles](arkts-mdm-applicationmanager-addallowedrunningbundles-f.md) is not empty, the application running blocklist cannot be added via this API. Otherwise, the error code 9200010 is reported. |
| [addDockApp](arkts-mdm-applicationmanager-adddockapp-f.md#adddockapp-1) | Adds an application to the bottom shortcut bar of a PC/2-in-1 device based on the location index. Then users can tap the application icon in the shortcut bar to directly launch the application. The application icon is the default icon displayed on the home screen. |
| [addEnabledNotificationBundles](arkts-mdm-applicationmanager-addenablednotificationbundles-f.md#addenablednotificationbundles-1) | Add the app to the list of enabled notifications. |
| [addFreezeExemptedApps](arkts-mdm-applicationmanager-addfreezeexemptedapps-f.md#addfreezeexemptedapps-1) | Adds applications to the background freeze-exempt application list for a specified user. This policy applies only to installed applications. If the parameter list contains uninstalled applications, error code 9200012 will be returned. If an application in the list is uninstalled after the policy is set, the uninstalled application will be removed from the list. Adding an application that already exists in the list will return success, but the application will not be added repeatedly to the policy list. |
| [addHideLauncherIcon](arkts-mdm-applicationmanager-addhidelaunchericon-f.md#addhidelaunchericon-1) | Adds applications to the home screen icon hide list. |
| [addKeepAliveApps](arkts-mdm-applicationmanager-addkeepaliveapps-f.md#addkeepaliveapps-1) | Adds applications to the keep-alive list; once added, the application processes will be kept alive automatically. After the device is powered on or the application is killed, the system will proactively restart these application processes. |
| [addKeepAliveApps](arkts-mdm-applicationmanager-addkeepaliveapps-f.md#addkeepaliveapps-2) | Adds applications to the keep-alive list; once added, the application processes will be kept alive automatically. You can also set whether to disable manual keep-alive cancellation. After the device is powered on or the application is killed, the system will proactively restart these application processes. |
| [addOptimizationBatteryExclusionApps](arkts-mdm-applicationmanager-addoptimizationbatteryexclusionapps-f.md#addoptimizationbatteryexclusionapps-1) | Adds applications to the battery optimization exclusion list. This API uses an asynchronous callback to return the result. |
| [addUserNonStopApps](arkts-mdm-applicationmanager-addusernonstopapps-f.md#addusernonstopapps-1) | Adds applications to the non-stoppable application list for a specified user. This policy only applies to installed applications. If the parameter list contains uninstalled applications, error code 9200012 will be returned. If an application in the list is uninstalled after the policy is set, the uninstalled application will be removed from the list. Adding an application that already exists in the list will return success, but the application will not be added repeatedly to the policy list. |
| [clearUpApplicationData](arkts-mdm-applicationmanager-clearupapplicationdata-f.md#clearupapplicationdata-1) | Clears all application data. |
| [getAllMainWindowStates](arkts-mdm-applicationmanager-getallmainwindowstates-f.md#getallmainwindowstates-1) | Obtains the states of all main windows. |
| [getAllowedDistributeAbilityConnBundles](arkts-mdm-applicationmanager-getalloweddistributeabilityconnbundles-f.md#getalloweddistributeabilityconnbundles-1) | Obtains the cross-device application trustlist for a specific distributed service under a specified user. |
| [getAllowedKioskApps](arkts-mdm-applicationmanager-getallowedkioskapps-f.md#getallowedkioskapps-1) | Obtains the applications allowed to run in kiosk mode. |
| [getAllowedKioskApps](arkts-mdm-applicationmanager-getallowedkioskapps-f.md#getallowedkioskapps-2) | Obtains the applications allowed to run in kiosk mode. |
| [getAllowedNotificationBundles](arkts-mdm-applicationmanager-getallowednotificationbundles-f.md#getallowednotificationbundles-1) | Obtains the list of applications that are allowed to send notifications. |
| [getAllowedRunningBundles](arkts-mdm-applicationmanager-getallowedrunningbundles-f.md#getallowedrunningbundles-1) | Obtains the list of applications allowed to run by a specified user. |
| [getAllowedRunningBundles](arkts-mdm-applicationmanager-getallowedrunningbundles-f.md#getallowedrunningbundles-2) | Obtains the application running trustlist of a specified user. |
| [getApplicationIconData](arkts-mdm-applicationmanager-getapplicationicondata-f.md#getapplicationicondata-1) | Obtains the icon data of an application. |
| [getApplicationWindowStates](arkts-mdm-applicationmanager-getapplicationwindowstates-f.md#getapplicationwindowstates-1) | Queries the window state information list of the specified application. It can retrieve information such as whether the application is in the bottom dock and whether the application window is currently displayed in the foreground. |
| [getAutoStartApps](arkts-mdm-applicationmanager-getautostartapps-f.md#getautostartapps-1) | Checks the auto-start applications for the current user. |
| [getAutoStartApps](arkts-mdm-applicationmanager-getautostartapps-f.md#getautostartapps-2) | Checks the auto-start applications for the current user. |
| [getAutoStartApps](arkts-mdm-applicationmanager-getautostartapps-f.md#getautostartapps-3) | Checks the auto-start applications for the specified user. |
| [getAutoStartApps](arkts-mdm-applicationmanager-getautostartapps-f.md#getautostartapps-4) | Checks the auto-start applications for the specified user. |
| [getDisallowedRunningBundlesSync](arkts-mdm-applicationmanager-getdisallowedrunningbundlessync-f.md#getdisallowedrunningbundlessync-1) | Obtains applications that are not allowed to run by the current user or specified user. |
| [getDisallowedRunningBundlesSync](arkts-mdm-applicationmanager-getdisallowedrunningbundlessync-f.md#getdisallowedrunningbundlessync-2) | Obtains the application running blocklist of the current user or specified user. |
| [getDockApps](arkts-mdm-applicationmanager-getdockapps-f.md#getdockapps-1) | Obtains the list of applications in the shortcut bar currently. |
| [getEnabledNotificationBundles](arkts-mdm-applicationmanager-getenablednotificationbundles-f.md#getenablednotificationbundles-1) | Obtains the enabled notification list. |
| [getFreezeExemptedApps](arkts-mdm-applicationmanager-getfreezeexemptedapps-f.md#getfreezeexemptedapps-1) | Obtains the background freeze-exempt application list of all users on the current device. |
| [getFreezeExemptedApps](arkts-mdm-applicationmanager-getfreezeexemptedapps-f.md#getfreezeexemptedapps-2) | Obtains the background freeze-exempt application list of all users on the current device. |
| [getHideLauncherIcon](arkts-mdm-applicationmanager-gethidelaunchericon-f.md#gethidelaunchericon-1) | Queries the list of applications whose home screen icons are hidden for the current user. |
| [getKeepAliveApps](arkts-mdm-applicationmanager-getkeepaliveapps-f.md#getkeepaliveapps-1) | Obtains the bundle name of the keep-alive application. |
| [getKeepAliveApps](arkts-mdm-applicationmanager-getkeepaliveapps-f.md#getkeepaliveapps-2) | Obtains the bundle name of the keep-alive application. |
| [getOptimizationBatteryExclusionApps](arkts-mdm-applicationmanager-getoptimizationbatteryexclusionapps-f.md#getoptimizationbatteryexclusionapps-1) | Obtains the battery optimization exclusion list. |
| [getUserNonStopApps](arkts-mdm-applicationmanager-getusernonstopapps-f.md#getusernonstopapps-1) | Obtains the non-stoppable application list of all users on the current device. |
| [getUserNonStopApps](arkts-mdm-applicationmanager-getusernonstopapps-f.md#getusernonstopapps-2) | Obtains the non-stoppable application list of all users on the current device. |
| [isAbilityDisabled](arkts-mdm-applicationmanager-isabilitydisabled-f.md#isabilitydisabled-1) | Checks whether the Ability component of a specified application (system application or third-party application) is disabled. |
| [isAbilityDisabled](arkts-mdm-applicationmanager-isabilitydisabled-f.md#isabilitydisabled-2) | Checks whether the Ability component of a specified application (system application or third-party application) is disabled. |
| [isAppKioskAllowed](arkts-mdm-applicationmanager-isappkioskallowed-f.md#isappkioskallowed-1) | Checks whether an application is allowed to run in kiosk mode. |
| [isModifyAutoStartAppsDisallowed](arkts-mdm-applicationmanager-ismodifyautostartappsdisallowed-f.md#ismodifyautostartappsdisallowed-1) | Checks whether a specified user is prohibited from canceling application auto-start. |
| [isModifyKeepAliveAppsDisallowed](arkts-mdm-applicationmanager-ismodifykeepaliveappsdisallowed-f.md#ismodifykeepaliveappsdisallowed-1) | Checks whether the application is forbidden to cancel the keep-alive status. |
| [publishFormToDesktop](arkts-mdm-applicationmanager-publishformtodesktop-f.md#publishformtodesktop-1) | Publishes the form to the desktop. |
| [queryBundleStatsInfos](arkts-mdm-applicationmanager-querybundlestatsinfos-f.md#querybundlestatsinfos-1) | Queries the accumulated foreground runtime statistics of applications under a specified user account within a given time period. The minimum query granularity is one day. The API requires the start time (**startTime**), end time (**endTime**), and target user account ID (**accountId**) to be passed in. **startTime** and **endTime** are millisecond-level timestamps. The caller can pass custom values. The default value of **startTime** is 00:00:00.000 of the current day, and the default of **endTime** is 24:00:00.000 of the current day (that is, 00:00:00 of the following day). The API returns an array of **BundleStatsInfo**, where each element contains the bundle name of an application, its clone index, and the foreground usage duration (in milliseconds) within the specified time period. If **startTime** is set to **0**, the query starts from the device's first boot time. If **startTime** is later than **endTime**, the API returns error code 9200012. |
| [queryTrafficStats](arkts-mdm-applicationmanager-querytrafficstats-f.md#querytrafficstats-1) | Queries the data usage of a specified application within a specified period for the current user. This API uses a promise to return the result. |
| [releaseExemptionResource](arkts-mdm-applicationmanager-releaseexemptionresource-f.md#releaseexemptionresource-1) | Releases a standby resource exemption for a specified application. |
| [removeAllNotifications](arkts-mdm-applicationmanager-removeallnotifications-f.md#removeallnotifications-1) | Delete all notifications of a specified user. |
| [removeAllowedDistributeAbilityConnBundles](arkts-mdm-applicationmanager-removealloweddistributeabilityconnbundles-f.md#removealloweddistributeabilityconnbundles-1) | Removes the cross-device application trustlist for a specific distributed service for a specified user. After the trustlist is removed, if there are still remaining applications in the list, only those applications can use the specific distributed service to transmit data across devices without being subject to the restrictions imposed by [setDisallowedPolicyForAccount](arkts-mdm-restrictions-setdisallowedpolicyforaccount-f.md). If the list has been removed and there are no remaining applications, no applications under the specified user are allowed to use the specific distributed service for cross-device data transmission. |
| [removeAllowedNotificationBundles](arkts-mdm-applicationmanager-removeallowednotificationbundles-f.md#removeallowednotificationbundles-1) | Removes applications from the notification trustlist. |
| [removeAllowedRunningBundles](arkts-mdm-applicationmanager-removeallowedrunningbundles-f.md#removeallowedrunningbundles-1) | Removes applications from the application running trustlist of the specified user. After an application is removed, it is not allowed to run under the current or specified user. |
| [removeAutoStartApps](arkts-mdm-applicationmanager-removeautostartapps-f.md#removeautostartapps-1) | Removes the auto-start applications for the current user. After the deletion, the applications will no longer automatically start upon system boot. |
| [removeAutoStartApps](arkts-mdm-applicationmanager-removeautostartapps-f.md#removeautostartapps-2) | Removes the specified application from the auto-start application list of a specified user. |
| [removeDisallowedRunningBundlesSync](arkts-mdm-applicationmanager-removedisallowedrunningbundlessync-f.md#removedisallowedrunningbundlessync-1) | Removes applications from the application running blocklist of the current or specified user. After an application is removed, it is allowed to run under the current or specified user. |
| [removeDockApp](arkts-mdm-applicationmanager-removedockapp-f.md#removedockapp-1) | Removes an application from the shortcut bar. |
| [removeEnabledNotificationBundles](arkts-mdm-applicationmanager-removeenablednotificationbundles-f.md#removeenablednotificationbundles-1) | Remove the application from the list of enabled notifications. |
| [removeFreezeExemptedApps](arkts-mdm-applicationmanager-removefreezeexemptedapps-f.md#removefreezeexemptedapps-1) | Removes the background freeze-exempt application list for a specified user. After the removal, the applications can be frozen by the system. If the parameter list includes uninstalled applications, the removal will still succeed. Installed applications will be removed from the list, while uninstalled ones will not impact the removal process. |
| [removeHideLauncherIcon](arkts-mdm-applicationmanager-removehidelaunchericon-f.md#removehidelaunchericon-1) | Removes applications from the home screen icon hide list. |
| [removeKeepAliveApps](arkts-mdm-applicationmanager-removekeepaliveapps-f.md#removekeepaliveapps-1) | Removes a specified application from the keep-alive list. |
| [removeNotification](arkts-mdm-applicationmanager-removenotification-f.md#removenotification-1) | Removes a notification. This API can be called only by a super device administrator application, and only removes a notification that the management channel is allowed to delete. |
| [removeOptimizationBatteryExclusionApps](arkts-mdm-applicationmanager-removeoptimizationbatteryexclusionapps-f.md#removeoptimizationbatteryexclusionapps-1) | Removes applications from the battery optimization exclusion list. This API uses an asynchronous callback to return the result. |
| [removeUserNonStopApps](arkts-mdm-applicationmanager-removeusernonstopapps-f.md#removeusernonstopapps-1) | Removes the non-stoppable application list for a specified user. After the removal, the user can stop the applications on the device. If the parameter list includes uninstalled applications, the removal will still succeed. Installed applications will be removed from the list, while uninstalled ones will not impact the removal process. |
| [requestExemptionResource](arkts-mdm-applicationmanager-requestexemptionresource-f.md#requestexemptionresource-1) | Applies for a standby resource exemption for a specified application. After a successful application, the specified application can use the exempted resources (such as network access) even when the device enters standby mode. |
| [setAbilityDisabled](arkts-mdm-applicationmanager-setabilitydisabled-f.md#setabilitydisabled-1) | Sets whether to disable the Ability component of a specified application (system application or third-party application). Currently, only the UIAbility type is supported. After the UIAbility type is disabled, the UI of the Ability component cannot be started. |
| [setAllowedKioskApps](arkts-mdm-applicationmanager-setallowedkioskapps-f.md#setallowedkioskapps-1) | Sets applications allowed to run in kiosk mode. |
| [setKioskFeatures](arkts-mdm-applicationmanager-setkioskfeatures-f.md#setkioskfeatures-1) | Sets the features of the kiosk mode. You can use this API to control whether the notification center and control panel can be accessed in kiosk mode. |

<!--Del-->
### Functions(System API)

| Name | Description |
| --- | --- |
| [addDisallowedRunningBundles](arkts-mdm-applicationmanager-adddisallowedrunningbundles-f-sys.md#adddisallowedrunningbundles-1) | Adds the applications that are not allowed to run under the current user. This API uses an asynchronous callback to return the result. From API version 21, if the allowed application list [addAllowedRunningBundles](arkts-mdm-applicationmanager-addallowedrunningbundles-f.md) is not empty, the prohibited application list cannot be added using this API. Otherwise, the error code 9200010 is reported. |
| [addDisallowedRunningBundles](arkts-mdm-applicationmanager-adddisallowedrunningbundles-f-sys.md#adddisallowedrunningbundles-2) | Adds the applications that are not allowed to run under a specified user (specified by **userId**). This API uses an asynchronous callback to return the result. From API version 21, if the allowed application list [addAllowedRunningBundles](arkts-mdm-applicationmanager-addallowedrunningbundles-f.md) is not empty, the prohibited application list cannot be added using this API. Otherwise, the error code 9200010 is reported. |
| [addDisallowedRunningBundles](arkts-mdm-applicationmanager-adddisallowedrunningbundles-f-sys.md#adddisallowedrunningbundles-3) | Adds the applications that are not allowed to run by the current or specified user. This API uses a promise to return the result. From API version 21, if the allowed application list [addAllowedRunningBundles](arkts-mdm-applicationmanager-addallowedrunningbundles-f.md) is not empty, the prohibited application list cannot be added using this API. Otherwise, the error code 9200010 is reported. |
| [getDisallowedRunningBundles](arkts-mdm-applicationmanager-getdisallowedrunningbundles-f-sys.md#getdisallowedrunningbundles-1) | Obtains applications that are not allowed to run by the current user. This API uses an asynchronous callback to return the result. |
| [getDisallowedRunningBundles](arkts-mdm-applicationmanager-getdisallowedrunningbundles-f-sys.md#getdisallowedrunningbundles-2) | Obtains an application from the applications that are not allowed to run by the current user (specified by **userId**). This API uses an asynchronous callback to return the result. |
| [getDisallowedRunningBundles](arkts-mdm-applicationmanager-getdisallowedrunningbundles-f-sys.md#getdisallowedrunningbundles-3) | Obtains applications that are not allowed to run under the current user or a specified user. This API uses a promise to return the result. |
| [removeDisallowedRunningBundles](arkts-mdm-applicationmanager-removedisallowedrunningbundles-f-sys.md#removedisallowedrunningbundles-1) | Removes an application from the applications that are not allowed to run under the current user. This API uses an asynchronous callback to return the result. |
| [removeDisallowedRunningBundles](arkts-mdm-applicationmanager-removedisallowedrunningbundles-f-sys.md#removedisallowedrunningbundles-2) | Removes an application from the applications that are not allowed to run under the current user (specified by **userId**). This API uses an asynchronous callback to return the result. |
| [removeDisallowedRunningBundles](arkts-mdm-applicationmanager-removedisallowedrunningbundles-f-sys.md#removedisallowedrunningbundles-3) | Removes applications from the applications that are not allowed to run under the current or specified user. This API uses a promise to return the result. |
<!--DelEnd-->

### Interfaces

| Name | Description |
| --- | --- |
| [BundleStatsInfo](arkts-mdm-applicationmanager-bundlestatsinfo-i.md) | Application bundle statistics. |
| [DockInfo](arkts-mdm-applicationmanager-dockinfo-i.md) | Describes information about an application in the shortcut bar. |
| [FormInfo](arkts-mdm-applicationmanager-forminfo-i.md) | Information about a form. |
| [MainWindowStates](arkts-mdm-applicationmanager-mainwindowstates-i.md) | Main window states information. |
| [WindowStateInfo](arkts-mdm-applicationmanager-windowstateinfo-i.md) | Defines the application window state information. |

### Enums

| Name | Description |
| --- | --- |
| [KioskFeature](arkts-mdm-applicationmanager-kioskfeature-e.md) | Defines the features of the kiosk mode. |
| [ServiceType](arkts-mdm-applicationmanager-servicetype-e.md) | Distributed service type. |
| [StandbyResourceType](arkts-mdm-applicationmanager-standbyresourcetype-e.md) | Enumerates the standby resource types. These types represent resources that can be exempted from device standby restrictions. When a device enters standby mode, the system restricts network access and other resources for background applications. By applying for standby resource exemptions, specified applications can continue to use these resources even when the device is in standby mode. |
| [WindowState](arkts-mdm-applicationmanager-windowstate-e.md) | Enumerates application window states. |
