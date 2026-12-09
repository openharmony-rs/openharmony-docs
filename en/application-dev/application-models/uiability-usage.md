# UIAbility Usage

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @wendel-->
<!--Designer: @wendel-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=4bad8126d6f63924da12d96cf1b3dfae2cb11cb2 translatedAt=2026-12-01T04:04:56.334Z pushedAt=2026-12-03T03:04:59.271Z nl=1 -->

This document mainly describes the basic usage of the [UIAbility](../reference/apis-ability-kit/js-apis-app-ability-uiAbility.md) component, including:
- Specifying the start page of UIAbility.
- Obtaining the context [UIAbilityContext](../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md) of UIAbility.
- Obtaining information of the UIAbility launcher.

## Specifying the Startup Page of UIAbility

During the startup process, the [UIAbility](../reference/apis-ability-kit/js-apis-app-ability-uiAbility.md) in an application needs to specify a start page. Otherwise, a blank screen is displayed after the application starts because no page is loaded by default. You can set the start page through the [loadContent()](../reference/apis-arkui/arkts-apis-window-WindowStage.md#loadcontent9) method of the [WindowStage](../reference/apis-arkui/arkts-apis-window-WindowStage.md) object in the [onWindowStageCreate()](../reference/apis-ability-kit/js-apis-app-ability-uiAbility.md#onwindowstagecreate) lifecycle callback of UIAbility.


<!-- @[onWindowStageCreate](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/UIAbilityUsage/entry/src/main/ets/entryability/EntryAbility.ets) -->  

``` TypeScript
import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
import { window } from '@kit.ArkUI';
// ···

export default class EntryAbility extends UIAbility {
// ···

  onWindowStageCreate(windowStage: window.WindowStage): void {
    // Main window is created. Set a main page for this ability.
    windowStage.loadContent('pages/Index', (err) => {
      // ···
    });
  }

// ···
}
```

> **NOTE**
> When you create UIAbility in DevEco Studio, the UIAbility instance loads the **Index** page as its startup page. Therefore, you only need to replace the **Index** page path with the required startup page path.


## Obtaining the Context of UIAbility

The [UIAbility](../reference/apis-ability-kit/js-apis-app-ability-uiAbility.md) class has its own context, which is an instance of the [UIAbilityContext](../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md) class. The [UIAbilityContext](../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md) class has attributes such as **abilityInfo** and **currentHapModuleInfo**. UIAbilityContext can be used to obtain the UIAbility configuration information, such as the code path, bundle name, ability name, and environment status required by the application. It can also be used to obtain methods to operate the UIAbility instance, such as [startAbility()](../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md#startability), [connectServiceExtensionAbility()](../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md#connectserviceextensionability), and [terminateSelf()](../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md#terminateself).

If you need to obtain the context of the current Ability in the page, call the [getUIContext()](../reference/apis-arkui/arkui-ts/ts-custom-component-api.md#getuicontext) method of the component to obtain the [UIContext](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md) object, and then call the [getHostContext()](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#gethostcontext12) method of the UIContext object to obtain the UIAbilityContext or [ExtensionContext](../reference/apis-ability-kit/js-apis-inner-application-extensionContext.md) associated with the current page.

- You can use **this.context** to obtain the context of a UIAbility instance.

  <!-- @[onCreate](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/UIAbilityUsage/entry/src/main/ets/entryability/EntryAbility.ets) -->
  
  ``` TypeScript
  import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
  // ···
  
  export default class EntryAbility extends UIAbility {
    onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
      // Obtain the context of the UIAbility instance.
      let context = this.context;
    }
  // ···
  }
  ```
  
- Import the context module and define the **context** variable in the component.

  <!-- @[Page_EventHub](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/UIAbilityUsage/entry/src/main/ets/context/EventHubPage.ets) -->
  
  ``` TypeScript
  import { common, Want } from '@kit.AbilityKit';
  
  @Entry
  @Component
  struct EventHubPage {
    private context = this.getUIContext().getHostContext() as common.UIAbilityContext;
  
    startAbilityTest(): void {
      let want: Want = {
        // Want parameter information.
        // ...
      };
      this.context.startAbility(want);
    }
  
    // Page display.
    build() {
      // ...
    }
  }
  ```

  You can also define variables after importing the context module but before using [UIAbilityContext](../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md).

  
  <!-- @[basicUsage](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/UIAbilityUsage/entry/src/main/ets/context/BasicUsage.ets) -->
  
  ``` TypeScript
  import { common, Want } from '@kit.AbilityKit';
  // ...
  
  @Entry
  @Component
  struct BasicUsage {
    startAbilityTest(): void {
      let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
      let want: Want = {
        // Want parameter information.
        // ...
      };
      context.startAbility(want);
    }
  
    // Page display.
    build() {
      // ...
    }
  }
  ```

- To stop the [UIAbility](../reference/apis-ability-kit/js-apis-app-ability-uiAbility.md) instance after the service is not needed, call [terminateSelf()](../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md#terminateself).

  <!-- @[terminateSelf](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/UIAbilityUsage/entry/src/main/ets/context/BasicUsage.ets) -->
  
  ``` TypeScript
  import { common, Want } from '@kit.AbilityKit';
  import { BusinessError } from '@kit.BasicServicesKit';
  import { hilog } from '@kit.PerformanceAnalysisKit';
  
  const DOMAIN = 0x0000;
  
  @Entry
  @Component
  struct BasicUsage {
    // ...
  
    // Page display.
    build() {
      Column() {
        // ...
  
        Button('FuncAbilityB')
          .onClick(() => {
            let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
            try {
              context.terminateSelf((err: BusinessError) => {
                if (err.code) {
                  // Process service logic errors.
                  hilog.error(DOMAIN, 'terminateSelf', `terminateSelf failed, code is ${err.code}, message is ${err.message}.`);
                  return;
                }
                // Carry out normal service processing.
                hilog.info(DOMAIN, 'terminateSelf', `terminateSelf succeed.`);
              });
            } catch (err) {
              // Capture the synchronization parameter error.
              let code = (err as BusinessError).code;
              let message = (err as BusinessError).message;
              hilog.error(DOMAIN, 'terminateSelf', `terminateSelf failed, code is ${code}, message is ${message}.`);
            }
          })
          // ...
      }
      // ...
    }
  }
  ```


## Obtaining Information About the UIAbility Launcher

When the launcher (UIAbilityA) starts the callee (UIAbilityB) through startAbility, UIAbilityB can obtain information such as the Pid, BundleName, and AbilityName of UIAbilityA through the parameters parameter in [@ohos.app.ability.Want](../reference/apis-ability-kit/js-apis-app-ability-want.md).


1. Tap the **Start UIAbilityB** button in UIAbilityA to start UIAbilityB.

    <!-- @[Index](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/UIAbilityUsage/entry/src/main/ets/pages/Index.ets) -->  
    
    ``` TypeScript
    import { common, Want } from '@kit.AbilityKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    
    @Entry
    @Component
    struct Index {
      @State context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
    
      build() {
        List({ space: 4 }) {
          ListItem() {
            Button('terminateSelf').onClick(() => {
              this.context.terminateSelf()
            })
              .width('100%')
    
          }
    
          ListItem() {
            // Replace $r('app.string.Start_UIAbilityB') with the actual resource file. In this example, the value in the resource file is "Start UIAbilityB".
            Button($r('app.string.Start_UIAbilityB'))
              .onClick((event: ClickEvent) => {
                let want: Want = {
                  bundleName: this.context.abilityInfo.bundleName,
                  abilityName: 'UIAbilityB',
                };
    
                this.context.startAbility(want, (err: BusinessError) => {
                  if (err.code) {
                    console.error(`Failed to startAbility. Code: ${err.code}, message: ${err.message}.`);
                  }
                });
            })
              .width('100%')
          }
        }
        .listDirection(Axis.Vertical)
        .backgroundColor(0xDCDCDC).padding(20)
        .margin({top:250})
      }
    }
    ```

2. In the [onCreate()](../reference/apis-ability-kit/js-apis-app-ability-uiAbility.md#oncreate) lifecycle of UIAbilityB, obtain the Pid, BundleName, and AbilityName of UIAbilityA, and output them through logs.

    <!-- @[UIAbilityB](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/UIAbilityUsage/entry/src/main/ets/entryability/UIAbilityB.ets) -->

    ``` TypeScript
    import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
    import { window } from '@kit.ArkUI';
    import { hilog } from '@kit.PerformanceAnalysisKit';

    const DOMAIN = 0x0000;

    export default class UIAbilityB extends UIAbility {
      onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
        // The caller does not need to manually pass parameters. The system automatically passes the caller's information to the Want object.
        hilog.info(DOMAIN, 'UIAbilityB', `onCreate, callerPid: ${want.parameters?.['ohos.aafwk.param.callerPid']}.`);
        hilog.info(DOMAIN, 'UIAbilityB', `onCreate, callerBundleName: ${want.parameters?.['ohos.aafwk.param.callerBundleName']}.`);
        hilog.info(DOMAIN, 'UIAbilityB', `onCreate, callerAbilityName: ${want.parameters?.['ohos.aafwk.param.callerAbilityName']}.`);
      }

      onDestroy(): void {
        hilog.info(DOMAIN, 'UIAbilityB', `UIAbilityB onDestroy.`);
      }

      onWindowStageCreate(windowStage: window.WindowStage): void {
        hilog.info(DOMAIN, 'UIAbilityB', `Ability onWindowStageCreate.`);

        windowStage.loadContent('context/BasicUsage', (err) => {
          if (err.code) {
            hilog.error(DOMAIN, 'UIAbilityB', `Failed to load the content, error code: ${err.code}, error msg: ${err.message}.`);
            return;
          }
          hilog.info(DOMAIN, 'UIAbilityB', `Succeeded in loading the content.`);
        });
      }
    }
    ```