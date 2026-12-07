# Input Box and Input Method Interaction in Non-Focusable Windows

<!--Kit: IME Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @codexu62-->
<!--Designer: @zhaolinglan-->
<!--Tester: @murphy84-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=12662df83113b738571fb5854f40cfcb217c70ac translatedAt=2026-12-03T06:44:54.368Z nl=1 -->

## When to Use

Before using an input method, its host application must have focus. You need to handle focus correctly to ensure the proper functioning of input methods.

For example, during application development, you can use [setWindowFocusable](../reference/apis-arkui/arkts-apis-window-Window.md#setwindowfocusable9) to set the **focusable** property of the created window (such as floating window and auxiliary interaction window) to **false**, and draw an input box (such as [TextInput](../reference/apis-arkui/arkui-ts/ts-basic-components-textinput.md), [TextArea](../reference/apis-arkui/arkui-ts/ts-basic-components-textarea.md), or a [custom edit box](use-inputmethod-in-custom-edit-box.md)) in the window to launch the system keyboard for inputs.

## System Restrictions

When a window is set to be non-focusable via [setWindowFocusable](../reference/apis-arkui/arkts-apis-window-Window.md#setwindowfocusable9), the system imposes restrictions on it. Since the window is not focusable, input events (such as key information) cannot be correctly received and processed by the window. The input content cannot be synchronized to the input box in the window, resulting in abnormal interaction between the input box and the keyboard.

## Recommended Solution

If you need to draw an input box in a non-focusable window and expect the input box to interact with the keyboard, you are advised to develop the input box in the following way (using [TextInput](../reference/apis-arkui/arkui-ts/ts-basic-components-textinput.md) as an example):

1. Create a subwindow in the main window and set the subwindow to be non-focusable.

   Effect: Tapping the input component in the main window displays the subwindow, while keeping the main window focused.
   <!-- @[input_case_input_create_not_focusable_subwindow](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/KikaInputMethod/entry/src/main/ets/pages/NotFocusableWindowDemo.ets) -->
   
   ``` TypeScript
   // NotFocusableWindowDemo.ets implements the layout of the main window.
   import { window } from '@kit.ArkUI';
   import { BusinessError } from '@ohos.base';
   import Log from '../model/Log';
   
   const TAG: string = 'NotFocusableWindowDemo->';
   
   @Entry
   @Component
   struct NotFocusableWindowDemo {
     private subWindow: window.Window | null = null;
   
     async createSubWindow(): Promise<void> {
       try {
         // Show the subwindow again if it has already been created.
         if (this.subWindow !== null) {
           await this.subWindow.showWindow();
           return;
         }
         // 1. Create a subwindow and set the subwindow ID.
         let windowStage: window.WindowStage | undefined = AppStorage.get<window.WindowStage>('windowStage');
         if (windowStage === undefined) {
           Log.showError(TAG, 'Failed to get windowStage');
           return;
         }
         let title: string | undefined = this.getUIContext().getHostContext()?.resourceManager.getStringSync($r('app.string.subwindow_title').id);
         let options: window.SubWindowOptions = { title: title ? title : '', decorEnabled: true };
         let subWindow: window.Window = await windowStage.createSubWindowWithOptions('mySubWindow', options);
         this.subWindow = subWindow;
         const subWindowId: number = subWindow.getWindowProperties().id;
         AppStorage.setOrCreate('subWindowId', subWindowId);
         // 2. Set the child window as non-focusable. true indicates that focus is allowed, and false indicates that focus is not allowed.
         await subWindow.resize(500, 500);
         await subWindow.setUIContent('pages/SubWindowIndex');
         await subWindow.setWindowFocusable(false);
         // 3. Display the subwindow.
         await subWindow.showWindow();
         Log.showInfo(TAG, 'Succeeded in creating and showing the subWindow.');
       } catch (exception) {
         const err = exception as BusinessError;
         Log.showError(TAG, `Failed to create the subWindow. Cause code: ${err.code}, message: ${err.message}`);
       }
     }
   
     async destroySubWindow(): Promise<void> {
       try {
         if (this.subWindow === null) {
           return;
         }
         await this.subWindow.destroyWindow();
         this.subWindow = null;
         Log.showInfo(TAG, 'Succeeded in destroying the subWindow.');
       } catch (exception) {
         const err = exception as BusinessError;
         Log.showError(TAG, `Failed to destroy the subWindow. Cause code: ${err.code}, message: ${err.message}`);
       }
     }
   
     aboutToDisappear(): void {
       // Destroy the subwindow when leaving the page to avoid leaving it open.
       this.destroySubWindow();
     }
   
     build() {
       Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
         Text($r('app.string.not_focusable_window_title'))
           .fontSize(18)
           .fontWeight(500)
           .margin(20)
         TextInput({ placeholder: $r('app.string.subwindow_placeholder') })
           .width('90%')
           .height(48)
           .margin(10)
           .onClick(() => {
             this.createSubWindow();
           })
         Button($r('app.string.subwindow_destroy'))
           .width('90%')
           .height(48)
           .margin(10)
           .onClick(() => {
             this.destroySubWindow();
           })
       }
       .width('100%')
       .height('100%')
     }
   }
   ```

2. When a user taps the input box component in the subwindow, you can set the subwindow to be focusable via [setWindowFocusable](../reference/apis-arkui/arkts-apis-window-Window.md#setwindowfocusable9), and then switch the focus from the main window to the subwindow using [shiftAppWindowFocus](../reference/apis-arkui/arkts-apis-window-f.md#windowshiftappwindowfocus11). After this, the input method can be used normally in the input box of the subwindow.
   <!-- @[input_case_input_shift_focus_in_not_focusable_window](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/KikaInputMethod/entry/src/main/ets/pages/SubWindowIndex.ets) -->
   
   ``` TypeScript
   async shiftFocusToSubWindow(): Promise<void> {
     try {
       let windowStage: window.WindowStage | undefined = AppStorage.get<window.WindowStage>('windowStage');
       if (windowStage === undefined) {
         Log.showError(TAG, 'Failed to get the windowStage.');
         return;
       }
       let subWindowList: window.Window[] = await windowStage.getSubWindow();
       let subWindow: window.Window = subWindowList[0];
       // 1. Set the subwindow to be focusable.
       await subWindow.setWindowFocusable(true);
       // 2. Switch the focus to the subwindow.
       const mainWindowId: number = AppStorage.get<number>('mainWindowId') ?? 0;
       const subWindowId: number = AppStorage.get<number>('subWindowId') ?? 0;
       await window.shiftAppWindowFocus(mainWindowId, subWindowId);
       Log.showInfo(TAG, 'Succeeded in shifting focus to subWindow.');
     } catch (exception) {
       const err = exception as BusinessError;
       Log.showError(TAG, `Failed to shift focus to subWindow. Cause code: ${err.code}, message: ${err.message}`);
     }
   }
   ```

3. When the user taps a non-input component in the subwindow again, the subwindow can be reset to be non-focusable via [setWindowFocusable](../reference/apis-arkui/arkts-apis-window-Window.md#setwindowfocusable9), and the main window will be focused.
   <!-- @[input_case_input_shift_focus_to_main_window](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/KikaInputMethod/entry/src/main/ets/pages/SubWindowIndex.ets) -->
   
   ``` TypeScript
   async shiftFocusToMainWindow(): Promise<void> {
     try {
       let windowStage: window.WindowStage | undefined = AppStorage.get<window.WindowStage>('windowStage');
       if (windowStage === undefined) {
         Log.showError(TAG, 'Failed to get the windowStage.');
         return;
       }
       let subWindowList: window.Window[] = await windowStage.getSubWindow();
       let subWindow: window.Window = subWindowList[0];
       // Set the child window to non-focusable. true means focus is allowed, and false means it is not.
       await subWindow.setWindowFocusable(false);
       Log.showInfo(TAG, 'Succeeded in shifting focus to main window.');
     } catch (exception) {
       const err = exception as BusinessError;
       Log.showError(TAG, `Failed to shift focus to main window. Cause code: ${err.code}, message: ${err.message}`);
     }
   }
   ```
