# ExtensionAbility Component
<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @xialiangwei-->
<!--Designer: @jsjzju-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=556722674c4dacd2a3b1e7f63dd94728429dfa5f translatedAt=2026-12-01T03:41:57.781Z pushedAt=2026-12-02T10:46:23.022Z nl=1 -->


[ExtensionAbility](../reference/apis-ability-kit/js-apis-app-ability-extensionAbility.md) components are application components for specific scenarios. Each ExtensionAbility component corresponds to a specific real-world scenario. For example, [FormExtensionAbility](../reference/apis-form-kit/js-apis-app-form-formExtensionAbility.md) is used for widget scenarios, [InputMethodExtensionAbility](../reference/apis-ime-kit/js-apis-inputmethod-extension-ability.md) is used for input method scenarios, and [WorkSchedulerExtensionAbility](../reference/apis-backgroundtasks-kit/js-apis-WorkSchedulerExtensionAbility.md) is used for deferred task scenarios. You can use ExtensionAbility components of different types in your application to add new capabilities and interact more deeply with the system or other applications.

Different types of ExtensionAbility components are all defined by the system and are usually managed by the corresponding system service (for example, the [InputMethodExtensionAbility](../reference/apis-ime-kit/js-apis-inputmethod-extension-ability.md) component is managed by the input method management service). Developers cannot directly inherit the ExtensionAbility component; they can only use (including implement or access) the defined [ExtensionAbilityType](../reference/apis-ability-kit/js-apis-bundleManager.md#extensionabilitytype).

## ExtensionAbility Types

The table below lists the ExtensionAbility types defined in the system.

> **NOTE**
> 
> - The column **Allow Third-Party Apps to Implement** specifies whether third-party applications can inherit from this ExtensionAbility to implement their own service logic.
> - The column **Allow Independent ExtensionAbility Sandbox** specifies whether this ExtensionAbility runs in a sandbox separate from the main application's, preventing direct access between them.

<!--Table: 20%; 50%; 15%; 15%-->
| ExtensionAbility Type                 | Description | Whether Third-Party Applications Are Allowed to Implement                  | Whether It Has an Independent Extension Sandbox |
|--------------------------------------|---------|-------------------------------------------|-----------------------|
| [FormExtensionAbility](../reference/apis-form-kit/js-apis-app-form-formExtensionAbility.md)  | Card extension capability, used to provide capabilities related to [service cards](../form/formkit-overview.md).|  Yes | No |
| [WorkSchedulerExtensionAbility](../reference/apis-backgroundtasks-kit/js-apis-WorkSchedulerExtensionAbility.md) | Delayed task extension capability, used to provide capabilities related to [delayed tasks](../task-management/work-scheduler.md).      | Yes | No |
| [InputMethodExtensionAbility](../reference/apis-ime-kit/js-apis-inputmethod-extension-ability.md) | Input method extension capability, used to implement the development of [input method applications](../inputmethod/ime-kit-intro.md).      | Yes | Yes |
| <!--Del-->[<!--DelEnd-->ServiceExtensionAbility<!--Del-->](../reference/apis-ability-kit/js-apis-app-ability-serviceExtensionAbility-sys.md)<!--DelEnd-->| Background service extension capability, which runs in the background and provides corresponding capabilities externally.<br/>Third-party applications can connect to this ExtensionAbility and communicate with it. |No| No |
| [AccessibilityExtensionAbility](../reference/apis-accessibility-kit/js-apis-application-accessibilityExtensionAbility.md)|Accessibility service extension capability, which supports accessing and operating the foreground UI.| Yes| No |
| <!--Del-->[<!--DelEnd-->DataShareExtensionAbility<!--Del-->](../reference/apis-arkdata/js-apis-application-dataShareExtensionAbility-sys.md)<!--DelEnd-->| Data sharing extension capability, used to provide data read/write services externally.| No| No |
|<!--DelRow-->[StaticSubscriberExtensionAbility](../reference/apis-basic-services-kit/js-apis-application-staticSubscriberExtensionAbility-sys.md)|Static broadcast extension capability, used to process static events, such as the boot event. Third-party applications cannot access it.|No| No |
|<!--DelRow-->[WallpaperExtensionAbility](../reference/apis-basic-services-kit/js-apis-WallpaperExtensionAbility-sys.md)|Wallpaper extension capability, used to implement the home screen wallpaper. Third-party applications cannot access it.|No| No |
| [BackupExtensionAbility](../reference/apis-core-file-kit/js-apis-application-backupExtensionAbility.md) | Data backup extension capability, used to provide the capability of [backing up and restoring application data](../file-management/app-file-backup-overview.md).      | Yes | No |
|<!--DelRow-->[WindowExtensionAbility](../reference/apis-arkui/js-apis-application-windowExtensionAbility-sys.md)|UI composition extension capability, which allows system applications to launch and embed UIs across applications. Third-party applications cannot access it.| No| No |
| [EnterpriseAdminExtensionAbility](../reference/apis-mdm-kit/js-apis-EnterpriseAdminExtensionAbility.md)|[Enterprise device management extension capability](../mdm/mdm-kit-admin.md), which provides the capability to process management events during enterprise management,<br/>such as application installation events on devices and events of excessive incorrect lock screen password attempts.|Yes| No |
| [PrintExtensionAbility](../reference/apis-basic-services-kit/js-apis-app-ability-PrintExtensionAbility.md)|File [printing extension capability](../basic-services/print/printExtensionAbilityGuide.md), which provides office scenarios such as printing photos and documents in applications.|Yes| No |
| [ShareExtensionAbility](../reference/apis-ability-kit/js-apis-app-ability-shareExtensionAbility.md) | Sharing extension component, used to provide the capability of extending the sharing template service. | Yes | No |
| [DriverExtensionAbility](../reference/apis-driverdevelopment-kit/js-apis-app-ability-driverExtensionAbility.md)   | Driver extension capability, used to provide the [driver-related extension framework](../device/driver/driverextensionability.md).      | Yes | No |
| [ActionExtensionAbility](../reference/apis-ability-kit/js-apis-app-ability-actionExtensionAbility.md)| Custom service extension capability, which provides developers with a custom operation business template based on UIExtension.|Yes| No |
| <!--RP3-->[AdsServiceExtensionAbility](../reference/apis-ads-kit/js-apis-adsserviceextensionability.md)<!--RP3End-->| Advertising service extension capability, which provides custom advertising business services in the background externally.|Yes| No |
| [EmbeddedUIExtensionAbility](../reference/apis-ability-kit/js-apis-app-ability-embeddedUIExtensionAbility.md) | Embedded UI extension capability, which provides the capability of [embedding UIs across processes](embeddeduiextensionability.md). | Yes | No |
| [FenceExtensionAbility](../reference/apis-location-kit/js-apis-app-ability-FenceExtensionAbility.md) | Geofence extension capability, used to provide the capability of <!--RP1-->geofence<!--RP1End--> extension. | Yes | No |
| [DistributedExtensionAbility](../reference/apis-distributedservice-kit/js-apis-distributedExtensionAbility.md)|Distributed extension capability, which provides lifecycle callbacks for distributed creation, destruction, and connection.|Yes| No |
| [AppServiceExtensionAbility](../reference/apis-ability-kit/js-apis-app-ability-appServiceExtensionAbility.md) | Application background service extension capability, which provides lifecycle callbacks such as creation, destruction, connection, and disconnection of application background services. | Yes | No |
| [SelectionExtensionAbility](../reference/apis-basic-services-kit/js-apis-selectionInput-selectionExtensionAbility.md) | Text selection extension capability, which provides lifecycle callbacks such as connection and disconnection of system application background services.| Yes | No |
| [FaultLogExtensionAbility](../reference/apis-performance-analysis-kit/js-apis-hiviewdfx-FaultLogExtensionAbility.md) | Provides the capability of delayed fault notification.| Yes | No |
| [WebNativeMessagingExtensionAbility](../reference/apis-arkweb/arkts-apis-web-webNativeMessagingExtensionAbility.md) | Web plugin integration capability, which provides the capability of integrating plugins with native applications. | Yes | No |
| [NotificationSubscriberExtensionAbility](../reference/apis-notification-kit/js-apis-notificationSubscriberExtensionAbility.md) | Notification subscription extension capability, used to send notification data to third-party wearable devices. | Yes | No |
| [PartnerAgentExtensionAbility](../reference/apis-connectivity-kit/js-apis-fusionConnectivity-partnerAgentExtensionAbility.md) | Based on Bluetooth communication technology, provides notification functions for device discovery and device offline. | Yes | No |
| [PhotoEditorExtensionAbility](../reference/apis-ability-kit/js-apis-app-ability-photoEditorExtensionAbility.md) | Photo editing extension capability, which provides applications with the function of implementing image editing. | Yes | No |
|<!--DelRow-->[AutoFillExtensionAbility](../reference/apis-ability-kit/js-apis-app-ability-autoFillExtensionAbility-sys.md)| Auto-fill extension capability, which provides auto-fill and save functions. | No | No |
| [VpnExtensionAbility](../reference/apis-network-kit/js-apis-VpnExtensionAbility.md) | VPN extension capability, which provides lifecycle callbacks such as creation and destruction of third-party VPNs. | Yes | No |
| [FormEditExtensionAbility](../reference/apis-form-kit/js-apis-app-form-formEditExtensionAbility.md) | Card editing extension capability, which provides card page editing capabilities and supports implementing user-defined card content, for example, editing contact cards, modifying the contacts displayed on cards, and editing weather cards. | Yes | No |
| [LiveFormExtensionAbility](../reference/apis-form-kit/js-apis-app-form-LiveFormExtensionAbility.md) | Card animation extension capability, which provides card animation capabilities, such as card frame-breaking animation, enriching information reminders and shallow interaction functions, and significantly improving user experience. | Yes | No |
|<!--DelRow-->[UIServiceExtensionAbility](../reference/apis-ability-kit/js-apis-app-ability-uiServiceExtensionAbility-sys.md)| UI service extension capability, which provides services with foreground windows on PCs/2-in-1 devices. | No | No |
<!--RP2--><!--RP2End-->

> **NOTE**
> 
> Usually, all ExtensionAbility components of the same type in an application (with the same bundle name) run in the same independent process. The following are exceptional scenarios:
>
> - ServiceExtensionAbility (involved only in system applications), DataShareExtensionAbility (involved only in system applications), and all UIAbilities run in the same independent process (the main process).
> - UIExtensionAbility and the ExtensionAbility components that inherit this type can configure the process running mode through the [extensionProcessMode](../quick-start/module-configuration-file.md#extensionabilities) field in the module.json5 configuration file.
> - AppServiceExtensionAbility can configure the process running mode through the [extensionProcessMode](../quick-start/module-configuration-file.md#extensionabilities) field in the module.json5 configuration file.

## Accessing ExtensionAbility of the Specified Type

Each type of [ExtensionAbility](../reference/apis-ability-kit/js-apis-app-ability-extensionAbility.md) component is started by the corresponding system management service, rather than applications, so that its lifecycle is under system control. The caller of the ExtensionAbility component does not need to care about its lifecycle.

  The following uses [InputMethodExtensionAbility](../reference/apis-ime-kit/js-apis-inputmethod-extension-ability.md) as an example. As shown in the figure below, when an application calls the InputMethodExtensionAbility component, the input method management service is called first. The input method management service starts the InputMethodExtensionAbility component, returns the component to the application, and starts to manage its lifecycle.

**Figure 1** Using the InputMethodExtensionAbility component

![ExtensionAbility-start](figures/ExtensionAbility-start.png)


## Implementing ExtensionAbility of the Specified Type

The following uses [FormExtensionAbility](../reference/apis-form-kit/js-apis-app-form-formExtensionAbility.md) as an example. The widget framework provides the base class **FormExtensionAbility**. You can derive this base class to create your own class (for example, **MyFormExtensionAbility**) and implement the callbacks, such as **onCreate()** and [onUpdateForm()](../reference/apis-form-kit/js-apis-app-form-formExtensionAbility.md#formextensionabilityonupdateform), to provide specific widget features. For details, see [Service Widget](../form/formkit-overview.md).

You do not need to care when to add or delete a widget. The lifecycle of the FormExtensionAbility instance and the lifecycle of the [ExtensionAbility](../reference/apis-ability-kit/js-apis-app-ability-extensionAbility.md) process where the FormExtensionAbility instance is located are scheduled and managed by FormManagerService.

![form_extension](figures/form_extension.png)
