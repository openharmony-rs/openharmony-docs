# Application Preloading
<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @SKY2001-->
<!--Designer: @ccllee1-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=203d27b0d77d50f00109119e85c23ff4f735d38f translatedAt=2026-12-01T03:50:19.776Z pushedAt=2026-12-03T02:42:19.571Z nl=2 -->

 

## Overview

Starting from API version 20, the application preloading feature is provided. This feature preloads applications to a specific stage when system resources are sufficient, based on user usage patterns. When a user launches an application, the startup time is reduced because part of the application has already been loaded, which helps enhance user experience and the competitiveness of the application.

This feature is particularly suitable for applications that take a long time to start due to the loading of large amounts of resources, such as large gaming applications and large office applications.

## Constraints

- Preloading is supported only for the AbilityStage and UIAbility of the entry module. Regardless of the preloading stage, the entry module must be configured with an entry UIAbility. For details, see step 2 in [How to Develop](#how-to-develop).

- After an application is configured for preloading, whether preloading actually occurs and the specific timing of preloading are determined by the system based on user habits and other information. You cannot intervene in this process.

## Working Principles

When system resources are sufficient, the system preloads the application to a specific stage to improve startup speed. Currently, three preloading stages are supported. You can choose one based on the time-consuming stages of the application's cold start.

> **NOTE** 
>
> During application preloading, no UI is displayed. Therefore, no operations related to UI display, interaction, or user visibility should be included at any preloading stage. It is also essential to ensure that all functions operate normally and user experience is not affected when the user officially launches the application.

- **processCreated**: preloads the application to the stage where the process is created. When this stage is configured, the preloading feature creates an empty process and initializes the application, but no lifecycle callbacks are triggered.

- **abilityStageCreated**: preloads the application to the stage where the [AbilityStage](../reference/apis-ability-kit/js-apis-app-ability-abilityStage.md) is created. When this stage is configured, the preloading feature creates an empty process and initializes the application, and then triggers the [onCreate](../reference/apis-ability-kit/js-apis-app-ability-abilityStage.md#oncreate) callback of the [AbilityStage](../reference/apis-ability-kit/js-apis-app-ability-abilityStage.md) of the entry module.

- **windowStageCreated**: preloads the application to the stage where the [WindowStage](../reference/apis-arkui/arkts-apis-window-WindowStage.md) is created. When this stage is configured, the preload mechanism creates an empty process and initializes the Application, and then triggers the [onCreate](../reference/apis-ability-kit/js-apis-app-ability-abilityStage.md#oncreate) callback of the entry module's [AbilityStage](../reference/apis-ability-kit/js-apis-app-ability-abilityStage.md). It then starts the entry module's entry UIAbility and triggers its [onCreate](../reference/apis-ability-kit/js-apis-app-ability-uiAbility.md#oncreate) and [onWindowStageCreate](../reference/apis-ability-kit/js-apis-app-ability-uiAbility.md#onwindowstagecreate) callbacks. In the [onCreate](../reference/apis-ability-kit/js-apis-app-ability-uiAbility.md#oncreate) callback of the UIAbility, developers can obtain the startup reason through the enumeration value of [launchParam.launchReason](../reference/apis-ability-kit/js-apis-app-ability-abilityConstant.md#launchreason). A value of CALL indicates that the current UIAbility is started through the [startAbilityByCall](../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md#startabilitybycall) interface. At this time, combined with the preload type obtained by [application.getAppPreloadType()](../reference/apis-ability-kit/js-apis-app-ability-application.md#applicationgetapppreloadtype22), developers can determine whether the current UIAbility is started by the preload mechanism.

![preload-application-procedure](figures/preload-application-procedure.png)

## Identifying and Determining the Application Preload Status

Starting from API version 22, an application can identify and determine the preload status of the current process during startup.

After the application is preloaded, developers can call [application.getAppPreloadType()](../reference/apis-ability-kit/js-apis-app-ability-application.md#applicationgetapppreloadtype22) in the [onCreate](../reference/apis-ability-kit/js-apis-app-ability-abilityStage.md#oncreate) lifecycle callback of [AbilityStage](../reference/apis-ability-kit/js-apis-app-ability-abilityStage.md) to obtain the preload type of the current process (the return value is [AppPreloadType](../reference/apis-ability-kit/js-apis-app-ability-application.md#apppreloadtype22)). This determines whether the current startup is triggered by preload and identifies the preload phase the application is currently in.

> **NOTE**
>
> - The real preload type can be returned only when the [application.getAppPreloadType()](../reference/apis-ability-kit/js-apis-app-ability-application.md#applicationgetapppreloadtype22) interface is called before the first execution of the [onCreate](../reference/apis-ability-kit/js-apis-app-ability-abilityStage.md#oncreate) callback of [AbilityStage](../reference/apis-ability-kit/js-apis-app-ability-abilityStage.md) is complete.
> - After the AbilityStage is created, the application's preload data is cleared. At this time, calling [application.getAppPreloadType()](../reference/apis-ability-kit/js-apis-app-ability-application.md#applicationgetapppreloadtype22) returns UNSPECIFIED, and the real preload type cannot be obtained.

```ts
import { AbilityStage, application } from '@kit.AbilityKit';

export default class MyAbilityStage extends AbilityStage {
  onCreate() {
    // Determine the preload type of the current process according to the value of appPreloadType.
    let appPreloadType = application.getAppPreloadType();
  }
}
```

In addition to determining the process-level preload type in AbilityStage, if the preload phase configured for the application is windowStageCreated, developers can also perform the determination in the [onCreate](../reference/apis-ability-kit/js-apis-app-ability-uiAbility.md#oncreate) lifecycle callback of UIAbility. By checking whether [launchParam.launchReason](../reference/apis-ability-kit/js-apis-app-ability-abilityConstant.md#launchreason) equals CALL and combining it with the preload type obtained through [application.getAppPreloadType()](../reference/apis-ability-kit/js-apis-app-ability-application.md#applicationgetapppreloadtype22), developers can identify whether the current UIAbility instance is started by the preload mechanism. For the specific implementation, see step 3 in [How to Develop](#how-to-develop).

<!--RP1--><!--RP1End-->

## How to Develop

1. Declare the preloading stage supported by the application.

    For example, to preload the application to the **windowStageCreated** stage, configure the [appPreloadPhase](../quick-start/app-configuration-file.md#tags-in-the-configuration-file) tag in the [app.json5](../quick-start/app-configuration-file.md) file.

    ```json
    {
      "app": {
        "bundleName": "com.demo.preloadtest",
        "vendor": "example",
        "versionCode": 1000000,
        "versionName": "1.0.0",
        "icon": "$media:layered_image",
        "label": "$string:app_name",
        "appPreloadPhase": "windowStageCreated"
      }
    }
    ```

2. Configure the entry UIAbility (automatically configured by default when you create a project).

    1. For example, for an EntryAbility, in the [module.json5](../quick-start/module-configuration-file.md) file of the entry module, set **mainElement** to **EntryAbility**, and add **"entity.system.home"** to **entities** and **"ohos.want.action.home"** to **actions** in the **skills** tag of **EntryAbility**.

    2. If [appPreloadPhase](../quick-start/app-configuration-file.md#tags-in-the-configuration-file) in the [app.json5](../quick-start/app-configuration-file.md) file is set to **windowStageCreated**, set **launchType** of the EntryAbility in the entry module's [module.json5](../quick-start/module-configuration-file.md) file to [singleton](uiability-launch-type.md#singleton) or [specified](uiability-launch-type.md#specified).

    ```json5
    {
      "module": {
        "name": "entry",
        "type": "entry",
        "mainElement": "EntryAbility",
        // ...
        "abilities": [
          {
            "name": "EntryAbility",
            "srcEntry": "./ets/entryability/EntryAbility.ets",
            "launchType": "singleton",
            "skills": [
              {
                "entities": [
                  "entity.system.home"
                ],
                "actions": [
                  "ohos.want.action.home"
                ]
              }
            ]
            // ...
          }
        ]
      }
    }
    ```

3. (Optional) Obtain the launch reason of the UIAbility.

    Only when appPreloadPhase is configured as windowStageCreated can developers obtain the startup reason through [launchParam.launchReason](../reference/apis-ability-kit/js-apis-app-ability-abilityConstant.md#launchreason) in the [onCreate](../reference/apis-ability-kit/js-apis-app-ability-uiAbility.md#oncreate) lifecycle callback of UIAbility. When launchReason is CALL, combine it with the preload type (not UNSPECIFIED) returned by [application.getAppPreloadType()](../reference/apis-ability-kit/js-apis-app-ability-application.md#applicationgetapppreloadtype22) to determine whether the current UIAbility instance is started by the preload mechanism.

    ```ts
    import { AbilityConstant, UIAbility, Want, application } from '@kit.AbilityKit';

    export default class EntryAbility extends UIAbility {
      onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
        console.info(`EntryAbility onCreate, LaunchReason:${launchParam.launchReason}`);
        // Determine whether it is a preload startup: launchReason is CALL and the preload type is not UNSPECIFIED.
        let isPreloadStart = launchParam.launchReason === AbilityConstant.LaunchReason.CALL &&
          application.getAppPreloadType() !== application.AppPreloadType.UNSPECIFIED;
        // ...
      }
    }
    ```

<!--RP2--><!--RP2End-->