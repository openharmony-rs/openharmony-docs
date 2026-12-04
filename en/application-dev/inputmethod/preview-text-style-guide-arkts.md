# Receiving Preview Text Styles in a Custom Edit Box (ArkTS)
<!--Kit: IME Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @codexu62-->
<!--Designer: @zhaolinglan-->
<!--Tester: @murphy84-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=03c0ba5c0a50842d81f4c1a61c06098e4ef8467e translatedAt=2026-12-03T06:44:54.368Z nl=1 -->

## When to Use

Since API version 26.1.0, an ArkTS custom edit box can receive preview text and underline styles from the input method and render them itself. For details about how the input method sends text and styles, see [Setting Preview Text Styles](preview-text-style-guide.md).

## Constraints

- Styled preview text events can be subscribed to only in the stage model.
- The custom edit box must support preview text. Subscribe to the styled preview text and finish preview text events before attaching the input method. When receiving preview text and styles, the edit box must have focus and be attached to the input method.
- The custom edit box must update its content and draw underlines based on the text, range, and style provided by the callback, while retaining its existing text editing and finish preview text handling.

## How to Develop

First integrate the input method framework as described in [Using the Input Method in a Custom Edit Box (ArkTS)](use-inputmethod-in-custom-edit-box.md).

The custom edit box stores the text, range, and style, and draws underlines on the UI. Use the RGB value of `underlineColor` only when it is provided. Otherwise, the edit box determines the color, which defaults to the cursor color. If you subscribe to both [on('setPreviewText')](../reference/apis-ime-kit/js-apis-inputmethod.md#onsetpreviewtext17) and [onSetPreviewTextWithStyle](../reference/apis-ime-kit/js-apis-inputmethod.md#onsetpreviewtextwithstyle), both callbacks are triggered. Avoid processing the preview text content twice.

`styledCallback` stores the text, range, and underline style, and updates the UI state through `runScopedTask`. `legacyCallback` handles the `setPreviewText` event and compares the text and range to prevent the same request from inserting text twice or overwriting a style that has already been received.

<!-- @[preview_style_js_receive](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/PreviewTextStyleJS/entry/src/main/ets/components/PreviewEditor.ets) -->

``` TypeScript
// Retain the same callback object to unsubscribe this edit box when detaching.
private styledCallback: inputMethod.SetPreviewTextWithStyleCallback =
  (text: string, range: inputMethod.Range, style: inputMethod.PreviewTextStyle): void => {
    if (!this.alive || !this.listening) {
      return;
    }
    this.getUIContext().runScopedTask((): void => {
      this.applyPreview(text, range);
      this.underline = style.underlineStyle;
      this.color = style.underlineColor === undefined ? $r('app.color.accent') :
        0xFF000000 + (style.underlineColor & 0x00FFFFFF);
      this.styledText = text;
      this.styledRangeStart = range.start;
      this.styledRangeEnd = range.end;
      this.status = $r('app.string.preview_displayed');
    });
  };

private legacyCallback: inputMethod.SetPreviewTextCallback = (text: string, range: inputMethod.Range): void => {
  if (!this.alive || !this.legacyListening) {
    return;
  }
  this.getUIContext().runScopedTask((): void => {
    // Do not overwrite the style already received for the same request in the setPreviewText callback.
    if (text === this.styledText && range.start === this.styledRangeStart &&
      range.end === this.styledRangeEnd && this.previewStart >= 0) {
      return;
    }
    this.applyPreview(text, range);
    this.underline = inputMethod.UnderlineStyle.SOLID;
    this.color = $r('app.color.accent');
  });
};
```

Call [onSetPreviewTextWithStyle](../reference/apis-ime-kit/js-apis-inputmethod.md#onsetpreviewtextwithstyle) before [attach](../reference/apis-ime-kit/js-apis-inputmethod.md#attach10) to register the style callback. When detaching the input method or destroying the page, call [offSetPreviewTextWithStyle](../reference/apis-ime-kit/js-apis-inputmethod.md#offsetpreviewtextwithstyle) with the same callback object used for registration to unsubscribe.

`listening` records whether the style event has been subscribed to, preventing duplicate registrations. Pass the saved `styledCallback` when unsubscribing.

<!-- @[preview_style_js_subscribe](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/PreviewTextStyleJS/entry/src/main/ets/components/PreviewEditor.ets) -->

``` TypeScript
private subscribeStyle(): void {
  if (!this.listening) {
    this.controller.onSetPreviewTextWithStyle(this.styledCallback);
    this.listening = true;
  }
}

private unsubscribeStyle(): void {
  if (this.listening) {
    this.controller.offSetPreviewTextWithStyle(this.styledCallback);
    this.listening = false;
  }
}
```

In this project, `connectEditor()` registers the preview text and finish preview text callbacks before attaching the input method, and subscribes to `getTextIndexAtCursor`, `insertText`, and `deleteLeft` after attachment succeeds. When leaving the page, it removes listeners, detaches the input method, and discards stale updates. When preview text ends, the text is retained and the underline in the preview range is cleared.

Register the preview text and finish preview text events before calling `attach`. `getTextIndexAtCursor` provides the cursor position, while `insertText` and `deleteLeft` handle text insertion and deletion to the left, respectively. If the page is destroyed during attachment, detach the input method immediately.

<!-- @[preview_style_js_attach](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/PreviewTextStyleJS/entry/src/main/ets/components/PreviewEditor.ets) -->

``` TypeScript
private async connectEditor(): Promise<void> {
  this.controller.on('setPreviewText', this.legacyCallback);
  this.legacyListening = true;
  this.subscribeStyle();
  this.controller.on('finishTextPreview', this.finishCallback);
  this.finishListening = true;
  await this.controller.attach(true, {
    inputAttribute: { textInputType: inputMethod.TextInputType.TEXT, enterKeyType: inputMethod.EnterKeyType.DONE }
  });
  this.attached = true;
  if (!this.alive) {
    await this.disconnectEditor();
    return;
  }
  // Register the following editing callbacks after the edit box is successfully attached.
  this.controller.on('getTextIndexAtCursor', this.cursorCallback);
  this.cursorListening = true;
  this.controller.on('insertText', this.insertCallback);
  this.insertListening = true;
  this.controller.on('deleteLeft', this.deleteCallback);
  this.deleteListening = true;
  this.status = $r('app.string.editor_connected_hint');
}
```

The following shows the edit box in the sample after it receives preview text and styles.

![Preview text styles in the edit box](figures/preview-text-style-js.gif)

<!--no_check-->
