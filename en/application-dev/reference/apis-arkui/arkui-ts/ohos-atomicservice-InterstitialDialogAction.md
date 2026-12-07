# InterstitialDialogAction

<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @qq_36417014-->
<!--Designer: @autojuan-->
<!--Tester: @tinygreyy-->
<!--Adviser: @zengyawen-->
<!-- md-trans-meta sourceCommit=e1804aa39c10b16fb3eaf5589fb638f5b8eb726e translatedAt=2026-11-26T12:14:59.741Z pushedAt=2026-11-27T09:24:32.934Z nl=1 -->

The **InterstitialDialogAction** component is a dialog box used in atomic services to temporarily display information that requires user attention or actions to be taken while maintaining the current context. Users can trigger corresponding callback actions by clicking different areas of the dialog box.

> **NOTE**
>
> This component is supported since API version 12. Updates will be marked with a superscript to indicate their earliest API version.

## Modules to Import

```ts
import { InterstitialDialogAction, IconStyle, TitlePosition, BottomOffset } from '@kit.ArkUI';
```

## Child Components

Not supported

## Attributes

The [universal attributes](ts-component-general-attributes.md) are not supported.

## Events

The [universal events](ts-component-general-events.md) are not supported.

## InterstitialDialogAction

Implements an **InterstitialDialogAction** instance. For details, see [Examples](#examples).

### constructor

constructor(dialogOptions: DialogOptions)

A constructor used to create an **InterstitialDialogAction** instance.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type| Mandatory| Description|
| - | - | - | - |
| dialogOptions | [DialogOptions](#dialogoptions)| Yes| Attributes specific to the dialog box.|

### openDialog

openDialog(): void

Opens the dialog box.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

### closeDialog

closeDialog(): void

Closes the dialog box.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

## DialogOptions

Defines the attributes specific to the dialog box and custom click actions for the user.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name| Type| Read-Only| Optional| Description|
| - | - | - | - | - |
| uiContext | [UIContext](../arkts-apis-uicontext-uicontext.md) | No| No| UI context.|
| bottomOffsetType | [BottomOffset](#bottomoffset) | No | Yes | Bottom offset type of the dialog box. Select a value based on whether a menu bar exists. Default value: [BottomOffset](#bottomoffset).OFFSET_FOR_NONE. |
| title | [ResourceStr](ts-types.md#resourcestr) | No | Yes | Main title of the dialog box. The default value is an empty string. |
| subtitle | [ResourceStr](ts-types.md#resourcestr) | No| Yes| Subtitle of the dialog box. The default value is an empty string.|
| titleColor | [ResourceStr](ts-types.md#resourcestr) \| [Color](ts-appendix-enums.md#color) | No | Yes | Font color of the main title of the dialog box. <br>Default value: **$r('sys.color.ohos_id_color_text_primary_contrary')**. |
| subtitleColor | [ResourceStr](ts-types.md#resourcestr) \| [Color](ts-appendix-enums.md#color) | No| Yes| Font color of the dialog box subtitle. <br>Default value: **$r('sys.color.ohos_id_color_text_secondary_contrary')**.|
| backgroundImage | [Resource](ts-types.md#resource) | No| Yes| Background image of the dialog box. The default background color is a solid color background with the color value **#EBEEF5**.|
| foregroundImage | [Resource](ts-types.md#resource) | No| Yes| Foreground image of the dialog box. The default value is empty, meaning no foreground image is displayed.|
| iconStyle | [IconStyle](#iconstyle) | No| Yes| Style of the close button icon (light or dark).<br>Default value: [IconStyle](#iconstyle).LIGHT|
| titlePosition | [TitlePosition](#titleposition) | No | Yes | Position of the main title in the dialog box, above or below the subtitle. This parameter takes effect only when the subtitle attribute is set.<br>Default value: [TitlePosition](#titleposition).TOP |
| onDialogClick | Callback\<void\> | No | Yes | Custom action triggered by tapping anywhere in the dialog box. By default, the **closeDialog** method is called to close the dialog box.<br>Note: Tapping the close button area triggers only **onDialogClose**, not this callback. To trigger both, explicitly call the logic of this callback in **onDialogClose**. |
| onDialogClose | Callback\<void\> | No | Yes | Custom action triggered by tapping the close button. By default, the **closeDialog** method is called to close the dialog box. |

## IconStyle

Sets the color tone of the close button. Defaults to light color.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name| Value| Description|
| - | - | - |
| DARK | 0 | The close button is in dark color.|
| LIGHT | 1 | The close button is in light color.<br>Default value.|

## TitlePosition

Sets the vertical position of the title relative to the subtitle in the dialog box. By default, the title is above the subtitle.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name| Value| Description|
| - | - | - |
| TOP | 0 | The title is above the subtitle.<br>Default value.|
| BOTTOM | 1 | The title is below the subtitle. |

## BottomOffset

Sets the distance between the popup and the bottom in different scenario modes, based on the presence or absence of a menu bar, with the default being the distance when there is no menu bar.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name| Value| Description|
| - | - | - |
| OFFSET_FOR_BAR | 0 | Distance from the bottom of the window when there is a menu bar.<br>It sets the dialog box 88 vp away from the bottom of the window. |
| OFFSET_FOR_NONE | 1 | Distance from the bottom of the window when there is no menu bar.<br>Default value. It sets the dialog box 44 vp away from the bottom of the window. |

## Examples

### Example 1

In this example, color values are assigned to the title and subtitle using two different parameter types; the close button is set to dark color; the title is set above the subtitle; and the distance type is set to the distance used when there is no menu bar.

<!--code_no_check-->
```ts
// ../entryability/EntryAbility
import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { window } from '@kit.ArkUI';
import { BusinessError } from '@kit.BasicServicesKit';

let dialogUIContext: UIContext | null = null;

export function getDialogUIContext(): UIContext | null {
  if (dialogUIContext === null) {
    hilog.info(0x0000, 'testTag', '%{public}s', 'dialogUIContext is null');
  }
  return dialogUIContext;
}

export default class EntryAbility extends UIAbility {
  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onCreate');
  }

  onDestroy(): void {
    hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onDestroy');
  }

  onWindowStageCreate(windowStage: window.WindowStage): void {
    // The main window is created. Set the main page for this capability.
    hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onWindowStageCreate');

    windowStage.loadContent('pages/Index', (err) => {
      if (err.code) {
        hilog.error(0x0000, 'testTag', `Failed to load the content, code: ${err.code}, message: ${err.message}`);
        return;
      }
      hilog.info(0x0000, 'testTag', 'Succeeded in loading the content.');
    });

    let windowClass: window.Window | undefined = undefined;
    windowStage.getMainWindow((err: BusinessError, data) => {
      let errCode: number = err.code;
      if (errCode) {
        console.error(`Failed to obtain the main window, code: ${err.code}, message: ${err.message}`);
        return;
      }
      windowClass = data;
      console.info('Succeeded in obtaining the main window. Data: ' + JSON.stringify(data));
      dialogUIContext = windowClass.getUIContext();
    });

    // Obtain the main window.
    windowStage.getMainWindow((err, data) => {
      if (err.code) {
        console.error(`Failed to obtain the main window, code: ${err.code}, message: ${err.message}`);
        return;
      }
      windowClass = data;
      console.info('Succeeded in obtaining the main window. Data: ' + JSON.stringify(data));
      // Set the window to non-full-screen.
      windowClass.setWindowLayoutFullScreen(false);
    })
  }

  onWindowStageDestroy(): void {
    // The main window is destroyed. Release UI-related resources.
    hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onWindowStageDestroy');
  }

  onForeground(): void {
    // The ability returns to the foreground.
    hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onForeground');
  }

  onBackground(): void {
    // The ability returns to the background.
    hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onBackground');
  }
}
```
<!--code_no_check-->
```ts
// Index.ets
import { getDialogUIContext } from '../entryability/EntryAbility';
import { UIContext, InterstitialDialogAction, IconStyle, TitlePosition, BottomOffset } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  build() {
    Row() {
      Column() {
        Text('show dialog')
          .fontSize(50)
          .fontWeight(FontWeight.Bold)
          .onClick(() => {
            let ctx: UIContext | null = getDialogUIContext();
            let interstitialDialogAction: InterstitialDialogAction = new InterstitialDialogAction({
              uiContext: ctx as UIContext,
              title: 'Title',
              subtitle: 'Subtitle',
              titleColor: 'rgb(255, 192, 0)',
              subtitleColor: Color.Red,
              backgroundImage: $r('app.media.testBackgroundImg'),
              foregroundImage: $r('app.media.testForegroundImg'),
              iconStyle: IconStyle.DARK,
              titlePosition: TitlePosition.TOP,
              bottomOffsetType: BottomOffset.OFFSET_FOR_NONE,
              onDialogClick: () => { console.info('outer dialog click action') },
              onDialogClose: () => { console.info('outer close action') }
            });
            interstitialDialogAction.openDialog();
          })
      }
      .width('100%')
    }
    .height('100%')
    .backgroundColor('rgba(0, 0, 0, 0.1)')
  }
}
```

![](figures/InterstitialDialogActionDemo01.png)

### Example 2

In this example, color values are assigned to the title and subtitle using two different parameter types; the close button is set to light color; the title is set below the subtitle; and the distance type is set to the distance used when there is a menu bar.

<!--code_no_check-->
```ts
// ../entryability/EntryAbility
import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { window } from '@kit.ArkUI';
import { BusinessError } from '@kit.BasicServicesKit';

let dialogUIContext: UIContext | null = null;

export function getDialogUIContext(): UIContext | null {
  if (dialogUIContext === null) {
    hilog.info(0x0000, 'testTag', '%{public}s', 'dialogUIContext is null');
  }
  return dialogUIContext;
}

export default class EntryAbility extends UIAbility {
  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onCreate');
  }

  onDestroy(): void {
    hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onDestroy');
  }

  onWindowStageCreate(windowStage: window.WindowStage): void {
    // Main window created. Set the main page for this capability.
    hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onWindowStageCreate');

    windowStage.loadContent('pages/Index', (err) => {
      if (err.code) {
        hilog.error(0x0000, 'testTag', `Failed to load the content, code: ${err.code}, message: ${err.message}`);
        return;
      }
      hilog.info(0x0000, 'testTag', 'Succeeded in loading the content.');
    });

    let windowClass: window.Window | undefined = undefined;
    windowStage.getMainWindow((err: BusinessError, data) => {
      let errCode: number = err.code;
      if (errCode) {
        console.error(`Failed to obtain the main window, code: ${err.code}, message: ${err.message}`);
        return;
      }
      windowClass = data;
      console.info('Succeeded in obtaining the main window. Data: ' + JSON.stringify(data));
      dialogUIContext = windowClass.getUIContext();
    });

    // Obtain the main window.
    windowStage.getMainWindow((err, data) => {
      if (err.code) {
        console.error(`Failed to obtain the main window, code: ${err.code}, message: ${err.message}`);
        return;
      }
      windowClass = data;
      console.info('Succeeded in obtaining the main window. Data: ' + JSON.stringify(data));
      // Set the window to non-full-screen.
      windowClass.setWindowLayoutFullScreen(false);
    })
  }

  onWindowStageDestroy(): void {
    // Main window destruction. Release UI-related resources.
    hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onWindowStageDestroy');
  }

  onForeground(): void {
    // Ability returns to foreground.
    hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onForeground');
  }

  onBackground(): void {
    // Ability returns to background.
    hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onBackground');
  }
}
```
<!--code_no_check-->
```ts
// Index.ets
import { getDialogUIContext } from '../entryability/EntryAbility';
import { UIContext, InterstitialDialogAction, IconStyle, TitlePosition, BottomOffset } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  build() {
    Row() {
      Column() {
        Text('show dialog')
          .fontSize(50)
          .fontWeight(FontWeight.Bold)
          .onClick(() => {
            let ctx: UIContext | null = getDialogUIContext();
            let interstitialDialogAction: InterstitialDialogAction = new InterstitialDialogAction({
              uiContext: ctx as UIContext,
              title: 'Title',
              subtitle: 'Subtitle',
              titleColor: 'rgb(255, 192, 0)',
              subtitleColor: Color.Red,
              backgroundImage: $r('app.media.testBackgroundImg'),
              foregroundImage: $r('app.media.testForegroundImg'),
              iconStyle: IconStyle.LIGHT,
              titlePosition: TitlePosition.BOTTOM,
              bottomOffsetType: BottomOffset.OFFSET_FOR_BAR,
              onDialogClick: () => { console.info('outer dialog click action') },
              onDialogClose: () => { console.info('outer close action') }
            });
            interstitialDialogAction.openDialog();
          })
      }
      .width('100%')
    }
    .height('100%')
    .backgroundColor('rgba(0, 0, 0, 0.1)')
  }
}
```

![](figures/InterstitialDialogActionDemo02.png)