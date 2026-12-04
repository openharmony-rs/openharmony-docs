# Adapting to a Detached Keyboard
<!--Kit: IME Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @codexu62-->
<!--Designer: @zhaolinglan-->
<!--Tester: @murphy84-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=7d7c71898185063fadbefd7341f5f93062e652bb translatedAt=2026-12-03T06:44:54.368Z nl=1 -->

## When to Use

On large-screen devices, such as unfolded foldable devices and tablets, a conventional keyboard fixed at the bottom of the screen does not provide a comfortable typing experience when users hold both sides of the device. A detached keyboard (`FLAG_DETACHED`) splits the soft keyboard into left and right halves with an open area in the middle. This layout lets users rest their hands naturally on the keyboard halves while displaying more application content in the middle.

This topic assumes that you have implemented an input method application. It describes how to adapt the application to a detached keyboard, including switching the panel to the detached state, configuring its UI layout and hot zones, dragging the detached keyboard, and switching back to the fixed state.

## Constraints

Detached keyboards are supported since API version 26.1.0. After an input method application creates a panel, it can switch the panel to the detached state. In this state, the keyboard panel width automatically adjusts to the screen width, and the panel can move only vertically.

## Working Principles

- An input method application can call [changeFlag](../reference/apis-ime-kit/js-apis-inputmethodengine.md#changeflag10) or [updatePanelRectSync](../reference/apis-ime-kit/js-apis-inputmethodengine.md#updatepanelrectsync) to switch the panel to the detached state.
- In the detached state, the panel width is forced to match the screen width, and the panel can move only vertically (only `y` takes effect in [moveTo](../reference/apis-ime-kit/js-apis-inputmethodengine.md#moveto10)). The panel supports dragging through [startMoving](../reference/apis-ime-kit/js-apis-inputmethodengine.md#startmoving15).
- Call [updatePanelRect](../reference/apis-ime-kit/js-apis-inputmethodengine.md#updatepanelrect) or [updatePanelRectSync](../reference/apis-ime-kit/js-apis-inputmethodengine.md#updatepanelrectsync) to set the position and height of the detached panel. The width parameter is silently ignored.
- Call [updateRegion](../reference/apis-ime-kit/js-apis-inputmethodengine.md#updateregion15) to set the left and right areas as hot zones. The open area in the middle does not receive touch events; these events pass through to the application underneath.

## Prerequisites

Before adapting your application to a detached keyboard, ensure that you have:

- Created an input method application project and successfully created a panel of the `SOFT_KEYBOARD` type.
- Understood the basic concepts of the [PanelFlag](../reference/apis-ime-kit/js-apis-inputmethodengine.md#panelflag10) enum.

## How to Develop

### Switching the Panel to the Detached State

After implementing an input method application and creating a panel of the `SOFT_KEYBOARD` type, call [changeFlag](../reference/apis-ime-kit/js-apis-inputmethodengine.md#changeflag10) or [updatePanelRectSync](../reference/apis-ime-kit/js-apis-inputmethodengine.md#updatepanelrectsync) to switch the panel to the detached state. After the switch succeeds, the panel width automatically matches the screen width, with no manual configuration required. You are advised to use `updatePanelRectSync` to change `PanelFlag` and set the keyboard window height in a single call.

<!-- @[input_case_detached_switchToDetachedPanel](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/DetachedKeyboard/entry/src/main/ets/InputMethodExtensionAbility/model/KeyboardController.ets) -->

``` TypeScript
public switchToDetachedPanel(): void {
  if (this.mPanel === undefined) {
    this.addLog('switchToDetachedPanel panel is undefined');
    return;
  }
  let dis: display.Display | undefined = undefined;
  try {
    dis = display.getPrimaryDisplaySync();
  } catch (err) {
    let error = err as BusinessError;
    this.addLog(`switchToDetachedPanel get display catch error: ${error.code} ${error.message}`);
    return;
  }
  if (dis === undefined) {
    this.addLog('switchToDetachedPanel display is undefined');
    return;
  }
  let screenWidth = dis.width;
  let screenHeight = dis.height;
  if (dis.width > dis.height) {
    screenWidth = dis.height;
    screenHeight = dis.width;
  }
  let detachedHeight = Math.floor(screenHeight * KEYBOARD_DETACHED_HEIGHT_RATE);
  let landHeight = Math.floor(screenWidth * KEYBOARD_DETACHED_HEIGHT_RATE)
  let landscapeRect: window.Rect = {
    left: 0,
    top: screenWidth - landHeight,
    width: screenHeight,
    height: landHeight
  };
  let portraitRect: window.Rect = {
    left: 0,
    top: screenHeight - detachedHeight,
    width: screenWidth,
    height: detachedHeight
  };
  let panelRect: inputMethodEngine.PanelRect = {
    landscapeRect: landscapeRect,
    portraitRect: portraitRect
  };
  try {
    this.mPanel.updatePanelRectSync(inputMethodEngine.PanelFlag.FLAG_DETACHED, panelRect);
    this.mPanelWidth = dis.width;
    this.mPanelHeight = dis.width > dis.height ? landHeight : detachedHeight;
    this.addLog(`switchToDetachedPanel success, width = ${dis.width}, height = ${detachedHeight}`);
  } catch (err) {
    let error = err as BusinessError;
    this.addLog(`switchToDetachedPanel catch error: ${error.code} ${error.message}`);
  }
  // Set the left and right keyboard halves as hot zones. The transparent area in the middle does not receive input events.
  this.refreshSplitHotZone(dis.width, detachedHeight);
}
```

### Configuring the Detached UI Layout

In the detached state, switch the keyboard UI layout based on `isSplitKeyboard`: two keyboard halves on the left and right, with a transparent open area in the middle. Set the background of the keyboard root component to transparent in the detached state so that the application content underneath is visible through the open area.

<!-- @[input_case_detached_detached_ui](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/DetachedKeyboard/entry/src/main/ets/components/KeyMenu.ets) -->

``` TypeScript
// Left half of the detached keyboard.
@Builder
splitLeft() {
  Column({ space: this.inputStyle.keyGap }) {
    Row({ space: this.inputStyle.keyGap }) {
      ForEach(this.keyList.slice(0, 5), (item: keySourceListType) => {
        KeyItemNumber({ keyValue: item })
      }, (item: keySourceListType) => item.content)
    }
    .width('100%')
    .layoutWeight(1)

    Row({ space: this.inputStyle.keyGap }) {
      ForEach(this.keyList.slice(10, 15), (item: keySourceListType) => {
        KeyItemNumber({ keyValue: item })
      }, (item: keySourceListType) => item.content)
    }
    .width('100%')
    .layoutWeight(1)

    Row({ space: this.inputStyle.keyGap }) {
      Stack() {
        Image($rawfile(this.keyState === KeyState.ONCE_UPPER_CASE ? 'shift light.svg' : this.keyState === KeyState.UPPER_CASE ? 'shift light long.svg' : 'shift.svg'))
          .width(this.inputStyle.featurePicSize)
          .height(this.inputStyle.featurePicSize)
      }
      .backgroundColor($r('app.color.key_item_gray'))
      .borderRadius(4)
      .onClick(() => {
        if (this.keyState === KeyState.LOWER_CASE) {
          this.keyState = KeyState.ONCE_UPPER_CASE;
        } else if (this.keyState === KeyState.ONCE_UPPER_CASE) {
          this.keyState = KeyState.UPPER_CASE;
        } else if (this.keyState === KeyState.UPPER_CASE) {
          this.keyState = KeyState.LOWER_CASE;
        }
      })
      .height('100%')
      .layoutWeight(1.5)
      .shadow({ radius: 1, color: $r('app.color.shadow'), offsetY: 3 })
      .stateStyles({
        normal: normalStyles, pressed: pressedStyles
      })

      ForEach(this.keyList.slice(19, 23), (item: keySourceListType) => {
        KeyItemNumber({ keyValue: item })
      }, (item: keySourceListType) => item.content)
    }
    .width('100%')
    .layoutWeight(1)

    Row({ space: this.inputStyle.keyGap }) {
      KeyItem({ keyValue: { content: ',', title: ',', upperContent: ',' } })
      SpaceItem({ spaceWeight: 2.5 })
    }
    .width('100%')
    .layoutWeight(1)
  }
  .width('40%')
  .height('100%')
  .backgroundColor(this.styleMode === 1 ? '#D5D8DD' : '#ffffff')
  .borderRadius(16)
  .padding(this.inputStyle.keyGap)
}

// Right half of the detached keyboard.
@Builder
splitRight() {
  Column({ space: this.inputStyle.keyGap }) {
    Row({ space: this.inputStyle.keyGap }) {
      ForEach(this.keyList.slice(5, 10), (item: keySourceListType) => {
        KeyItemNumber({ keyValue: item })
      }, (item: keySourceListType) => item.content)
    }
    .width('100%')
    .layoutWeight(1)

    Row({ space: this.inputStyle.keyGap }) {
      ForEach(this.keyList.slice(15, 19), (item: keySourceListType) => {
        KeyItemNumber({ keyValue: item })
      }, (item: keySourceListType) => item.content)
    }
    .width('100%')
    .layoutWeight(1)

    Row({ space: this.inputStyle.keyGap }) {
      ForEach(this.keyList.slice(23), (item: keySourceListType) => {
        KeyItemNumber({ keyValue: item })
      }, (item: keySourceListType) => item.content)
      DeleteItem()
    }
    .width('100%')
    .layoutWeight(1)

    Row({ space: this.inputStyle.keyGap }) {
      KeyItem({ keyValue: { content: '.', title: '.', upperContent: '.' } })
      ReturnItem({ returnWeight: 2 })
    }
    .width('100%')
    .layoutWeight(1)
  }
  .width('40%')
  .height('100%')
  .backgroundColor(this.styleMode === 1 ? '#D5D8DD' : '#ffffff')
  .borderRadius(16)
  .padding(this.inputStyle.keyGap)
}

build() {
  if (this.isSplitKeyboard) {
    Column() {
      Row() {
        this.splitLeft()
        Column()
          .layoutWeight(1)
          .height('100%')
        this.splitRight()
      }
      .width('100%')
      .layoutWeight(1)
      .padding({
        left: this.inputStyle.paddingLeftRight,
        right: this.inputStyle.paddingLeftRight
      })
    }
    .width('100%')
    .height('100%')
  } else {
    Column() {
      Column({ space: this.inputStyle.keyGap }) {
      Row({ space: this.inputStyle.keyGap }) {
        ForEach(this.keyList.slice(0, 10), (item: keySourceListType) => {
          KeyItemNumber({ keyValue: item })
        }, (item: keySourceListType) => item.content)
      }
      .width('100%')
      .layoutWeight(1)

      Row({ space: this.inputStyle.keyGap }) {
        Stack() {
        }.layoutWeight(0.5)

        ForEach(this.keyList.slice(10, 19), (item: keySourceListType) => {
          KeyItemNumber({ keyValue: item })
        }, (item: keySourceListType) => item.content)
        Stack() {
        }.layoutWeight(0.5)
      }
      .width('100%')
      .layoutWeight(1)

      Row({ space: this.inputStyle.keyGap }) {
        Stack() {
          Image($rawfile(this.keyState === KeyState.ONCE_UPPER_CASE ? 'shift light.svg' : this.keyState === KeyState.UPPER_CASE ? 'shift light long.svg' : 'shift.svg'))
            .width(this.inputStyle.featurePicSize)
            .height(this.inputStyle.featurePicSize)
        }
        .backgroundColor($r('app.color.key_item_gray'))
        .borderRadius(4)
        .onClick(() => {
          if (this.keyState === KeyState.LOWER_CASE) {
            this.keyState = KeyState.ONCE_UPPER_CASE;
          } else if (this.keyState === KeyState.ONCE_UPPER_CASE) {
            this.keyState = KeyState.UPPER_CASE;
          } else if (this.keyState === KeyState.UPPER_CASE) {
            this.keyState = KeyState.LOWER_CASE;
          }
        })
        .height('100%')
        .layoutWeight(1.5)
        .shadow({ radius: 1, color: $r('app.color.shadow'), offsetY: 3 })
        .stateStyles({
          normal: normalStyles, pressed: pressedStyles
        })

        ForEach(this.keyList.slice(19), (item: keySourceListType) => {
          KeyItemNumber({ keyValue: item })
        }, (item: keySourceListType) => item.content)
        DeleteItem()
      }
      .width('100%')
      .layoutWeight(1)

      Row({ space: this.inputStyle.keyGap }) {
        KeyItem({ keyValue: { content: ',', title: ',', upperContent: ',' } })
        SpaceItem({ spaceWeight: 5 })
        KeyItem({ keyValue: { content: '.', title: '.', upperContent: '.' } })
        ReturnItem({ returnWeight: 2.5 })
      }
      .width('100%')
      .layoutWeight(1)

    }
    .width('100%')
    .layoutWeight(1)
    .padding({
      left: this.inputStyle.paddingLeftRight,
      right: this.inputStyle.paddingLeftRight,
      top: this.inputStyle.keyGap,
      bottom: this.inputStyle.keyGap
    })
    .backgroundColor(this.styleMode === 1 ? '' : '#ffffff')
    }
    .width('100%')
    .height('100%')
  }
}
```

### Configuring Hot Zones in the Detached State

The left and right halves of the detached keyboard are valid input areas. The open area in the middle does not receive touch events. Call [updateRegion](../reference/apis-ime-kit/js-apis-inputmethodengine.md#updateregion15) to configure custom hot zones.

<!-- @[input_case_detached_refreshSplitHotZone](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/DetachedKeyboard/entry/src/main/ets/InputMethodExtensionAbility/model/KeyboardController.ets) -->

``` TypeScript
// Refresh the left and right hot zones based on the detached panel size. The transparent area in the middle does not receive input events.
public refreshSplitHotZone(width: number, height: number): void {
  if (this.mPanel === undefined) {
    this.addLog('refreshSplitHotZone panel is undefined');
    return;
  }
  if (width <= 0 || height <= 0) {
    this.addLog(`refreshSplitHotZone invalid size, width = ${width}, height = ${height}`);
    return;
  }
  let halfWidth = Math.floor(width * KEYBOARD_SPLIT_WIDTH_RATE);
  let inputRegion: window.Rect[] = [
    { left: 0, top: 0, width: halfWidth, height: height },
    { left: width - halfWidth, top: 0, width: halfWidth, height: height }
  ];
  try {
    this.mPanel.updateRegion(inputRegion);
    this.addLog(`refreshSplitHotZone success, width = ${width}, height = ${height}`);
  } catch (err) {
    let error = err as BusinessError;
    this.addLog(`refreshSplitHotZone catch error: ${error.code} ${error.message}`);
  }
}
```

### Dragging the Detached Keyboard

Call [startMoving](../reference/apis-ime-kit/js-apis-inputmethodengine.md#startmoving15) to enable dragging for a panel in the detached state.

After `startMoving` enables dragging, users can drag the keyboard with a finger to adjust its position. When dragging ends, call [moveTo](../reference/apis-ime-kit/js-apis-inputmethodengine.md#moveto10) to synchronize the position and refresh the hot zones.

<!-- @[input_case_detached_startMovingPanel](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/DetachedKeyboard/entry/src/main/ets/InputMethodExtensionAbility/model/KeyboardController.ets) -->

``` TypeScript
public startMovingPanel(): void {
  if (this.mPanel === undefined) {
    this.addLog('startMovingPanel panel is undefined');
    return;
  }
  try {
    this.mPanel.startMoving();
    this.addLog('startMovingPanel success');
  } catch (err) {
    let error = err as BusinessError;
    this.addLog(`startMovingPanel catch error: ${error.code} ${error.message}`);
  }
}
```

### Switching Back to the Fixed State

To switch from the detached state back to the fixed state, call `updatePanelRectSync` to set `FLG_FIXED` and restore the hot zone to cover the entire panel.

<!-- @[input_case_detached_switchToFixedPanel](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/DetachedKeyboard/entry/src/main/ets/InputMethodExtensionAbility/model/KeyboardController.ets) -->

``` TypeScript
public switchToFixedPanel(): void {
  if (this.mPanel === undefined) {
    this.addLog('switchToFixedPanel panel is undefined');
    return;
  }
  let dis: display.Display | undefined = undefined;
  try {
    dis = display.getPrimaryDisplaySync();
  } catch (err) {
    let error = err as BusinessError;
    this.addLog(`switchToFixedPanel get display catch error: ${error.code} ${error.message}`);
    return;
  }
  if (dis === undefined) {
    this.addLog('switchToFixedPanel display is undefined');
    return;
  }
  let screenWidth = dis.width;
  let screenHeight = dis.height;
  if (dis.width > dis.height) {
    screenWidth = dis.height;
    screenHeight = dis.width;
  }
  let keyHeight = Math.floor(screenHeight * KEYBOARD_HEIGHT_RATE_PHONE);
  let landHeight = Math.floor(screenWidth * KEYBOARD_HEIGHT_RATE_PHONE)
  let landscapeRect: window.Rect = {
    left: 0,
    top: screenWidth - landHeight,
    width: screenHeight,
    height: landHeight
  };
  let portraitRect: window.Rect = {
    left: 0,
    top: screenHeight - keyHeight,
    width: screenWidth,
    height: keyHeight
  };
  let panelRect: inputMethodEngine.PanelRect = {
    landscapeRect: landscapeRect,
    portraitRect: portraitRect
  };
  try {
    this.mPanel.updatePanelRectSync(inputMethodEngine.PanelFlag.FLG_FIXED, panelRect);
    this.addLog(`switchToFixedPanel success`);
  } catch (err) {
    let error = err as BusinessError;
    this.addLog(`switchToFixedPanel catch error: ${error.code} ${error.message}`);
  }
  // After restoring the standard keyboard, reset the hot zone to cover the entire panel.
  let inputRegion: window.Rect[] = [
    { left: 0, top: 0, width: dis.width, height: keyHeight }
  ];
  try {
    this.mPanel.updateRegion(inputRegion);
    this.addLog('switchToFixedPanel updateRegion success');
  } catch (err) {
    let error = err as BusinessError;
    this.addLog(`switchToFixedPanel updateRegion catch error: ${error.code} ${error.message}`);
  }
}
```

## Result

![Detached keyboard](./figures/detached_keyboard.jpeg)

<!--no_check-->
