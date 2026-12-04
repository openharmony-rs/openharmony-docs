# Setting Preview Text Styles
<!--Kit: IME Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @codexu62-->
<!--Designer: @zhaolinglan-->
<!--Tester: @murphy84-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=03c0ba5c0a50842d81f4c1a61c06098e4ef8467e translatedAt=2026-12-03T06:44:54.368Z nl=1 -->

## When to Use

Preview text is content that the input method is editing and the user has not yet confirmed. For example, when entering Pinyin, the input method can display the Pinyin being composed in the edit box and underline the range that can still be modified. When preview text ends, the edit box retains the text and clears the underline.

Since API version 26.1.0, an input method can specify no underline, a solid line, a wavy line, or a dashed line when setting preview text, and can choose the underline color. For system edit boxes, the corresponding component handles the style. Custom edit boxes must receive the style information and render it themselves.

For details about how custom edit boxes receive styles, see [Receiving Preview Text Styles in a Custom Edit Box (ArkTS)](preview-text-style-guide-arkts.md) or [Receiving Preview Text Styles in a Custom Edit Box (C/C++)](preview-text-style-guide-ndk.md).

## Constraints

- The current edit box must support preview text. The input method can call `getEditorAttribute()` to obtain [EditorAttribute](../reference/apis-ime-kit/js-apis-inputmethodengine.md#editorattribute) and check `isTextPreviewSupported`. `true` indicates that preview text is supported, and `false` indicates that it is not.
- When setting preview text and styles, the current edit box must have focus and be attached to the input method.
- For the TextInput system editing component, [enablePreviewText](../reference/apis-arkui/arkui-ts/ts-basic-components-textinput.md#enablepreviewtext12) enables preview text by default. If it has been disabled, set this attribute to true.

## Sending Preview Text from the Input Method

Before sending preview text, enable the input method and ensure that the current edit box has focus and is attached to the input method.

1. Open the PreviewTextStyleJS project containing the following sample code in DevEco Studio and install it on the device. Before the first run, enable and switch to the sample input method. With developer mode enabled on the device and HDC connected, run the following commands in sequence.

   ```shell
   # Enable the sample input method.
   hdc shell ime -e com.samples.previewstylejs -f
   # Switch the current input method to the sample input method.
   hdc shell ime -s com.samples.previewstylejs
   # Query the current input method and verify that its bundle name is com.samples.previewstylejs.
   hdc shell ime -g
   ```

   `-f` specifies full access mode, which the device must support. After confirming that the current input method is com.samples.previewstylejs, continue with the following steps.

2. Return to the default edit box page and click **Attach Editor**. The input method listens for successful attachment through [on('inputStart')](../reference/apis-ime-kit/js-apis-inputmethodengine.md#oninputstart9) and obtains the current [InputClient](../reference/apis-ime-kit/js-apis-inputmethodengine.md#inputclient9). The input method extension reads the sample text from `app.string.preview_text` and passes it to `PreviewSender` for storage. `previewSender` is the instance exported by the PreviewSender module in the same project.

   <!-- @[preview_style_js_input_start](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/PreviewTextStyleJS/entry/src/main/ets/keyboard/PreviewInputMethod.ets) -->
   
   ``` TypeScript
   onCreate(): void {
     previewSender.setPreviewText(this.context.resourceManager.getStringSync($r('app.string.preview_text').id));
     this.active = true;
     this.ability.on('inputStart', (_keyboard: inputMethodEngine.KeyboardController,
       client: inputMethodEngine.InputClient): void => {
       previewSender.setClient(client);
     });
     this.ability.on('inputStop', this.inputStopCallback);
     this.createKeyboard();
   }
   ```

3. Click **Send Preview Text** and call [setPreviewTextWithStyle](../reference/apis-ime-kit/js-apis-inputmethodengine.md#setpreviewtextwithstyle) to display a red wavy underline in the current preview text range.

   `underlineStyle` in [PreviewTextStyle](../reference/apis-ime-kit/js-apis-inputmethodengine.md#previewtextstyle) specifies the underline style. `underlineColor` is an optional color value in 0xRRGGBB format. The alpha channel has no effect and is ignored by the edit box. If omitted, the color defaults to the cursor color. Explicitly passing 0 specifies black.

   The method first checks the input connection and sending state, then constructs the range and style and sends them asynchronously. During sending, `busy` prevents duplicate operations and is reset in `finally`. An error code is displayed if the call fails.

   <!-- @[preview_style_js_send](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/PreviewTextStyleJS/entry/src/main/ets/keyboard/PreviewSender.ets) -->

   ```typescript
   async send(): Promise<void> {
     const client = this.client;
     if (client === undefined || this.busy) {
       this.status(this.busy ? $r('app.string.operation_busy') : $r('app.string.bind_editor_first'));
       return;
     }
     this.busy = true;
     const range: inputMethodEngine.Range = { start: -1, end: -1 };
     const style: inputMethodEngine.PreviewTextStyle = {
       underlineStyle: inputMethodEngine.UnderlineStyle.WAVY,
       underlineColor: 0x00FF0000
     };
     // Omit underlineColor to use the edit box theme color; explicitly pass 0 for black.
     try {
       await client.setPreviewTextWithStyle(this.previewText, range, style);
       this.status($r('app.string.preview_displayed'));
     } catch (error) {
       const detail = error as BusinessError;
       this.status($r('app.string.preview_send_failed', detail.code));
     } finally {
       this.busy = false;
     }
   }
   ```

4. To send synchronously, call [setPreviewTextWithStyleSync](../reference/apis-ime-kit/js-apis-inputmethodengine.md#setpreviewtextwithstylesync) to set the preview text and style.

   The synchronous method uses the same range and style and handles call failures through try/catch. This method demonstrates the synchronous API call; the sample page still uses the preceding asynchronous method.

   <!-- @[preview_style_js_send_sync](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/PreviewTextStyleJS/entry/src/main/ets/keyboard/PreviewSender.ets) -->

   ```typescript
   // Equivalent synchronous call. The page uses the asynchronous method above.
   sendSync(): void {
     const client = this.client;
     if (client === undefined || this.busy) {
       this.status(this.busy ? $r('app.string.operation_busy') : $r('app.string.bind_editor_first'));
       return;
     }
     const range: inputMethodEngine.Range = { start: -1, end: -1 };
     const style: inputMethodEngine.PreviewTextStyle = {
       underlineStyle: inputMethodEngine.UnderlineStyle.WAVY,
       underlineColor: 0x00FF0000
     };
     try {
       client.setPreviewTextWithStyleSync(this.previewText, range, style);
       this.status($r('app.string.preview_displayed'));
     } catch (error) {
       const detail = error as BusinessError;
       this.status($r('app.string.preview_send_failed', detail.code));
     }
   }
   ```

5. Click **Finish Preview Text** and call [finishTextPreview](../reference/apis-ime-kit/js-apis-inputmethodengine.md#finishtextpreview12). The edit box retains the text and clears the underline.

   The method first checks the input connection and operation state, then finishes preview text. It updates the status message on success or failure and resets `busy` in `finally`.

   <!-- @[preview_style_js_finish](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/PreviewTextStyleJS/entry/src/main/ets/keyboard/PreviewSender.ets) -->

   ```typescript
   async finish(): Promise<void> {
     const client = this.client;
     if (client === undefined || this.busy) {
       this.status(this.busy ? $r('app.string.operation_busy') : $r('app.string.bind_editor_first'));
       return;
     }
     this.busy = true;
     try {
       await client.finishTextPreview();
       this.status($r('app.string.preview_finished'));
     } catch (error) {
       const detail = error as BusinessError;
       this.status($r('app.string.preview_finish_failed', detail.code));
     } finally {
       this.busy = false;
     }
   }
   ```

<!--no_check-->
