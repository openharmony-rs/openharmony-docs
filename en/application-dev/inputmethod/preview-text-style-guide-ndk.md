# Receiving Preview Text Styles in a Custom Edit Box (C/C++)
<!--Kit: IME Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @codexu62-->
<!--Designer: @zhaolinglan-->
<!--Tester: @murphy84-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=140f17e980bf56e150a0a679f943cfeaa3204866 translatedAt=2026-12-03T06:44:54.368Z nl=1 -->

## When to Use

Since API version 26.1.0, a C/C++ custom edit box can receive preview text and underline styles from the input method and render them itself. For details about how the input method sends text and styles, see [Setting Preview Text Styles](preview-text-style-guide.md).

## How to Develop

Register the preview text style callback after integrating the custom edit box with the input method framework.

The C page in the PreviewTextStyleJS sample project contains a custom edit box and attach/detach buttons. To open it, click **Open C Editor** on the default page. The project links **libohinputmethod.so** and includes the corresponding public header files. For text insertion and deletion callbacks and resource cleanup, see [Using the Input Method in a Custom Edit Box (C/C++)](use-inputmethod-in-custom-edit-box-ndk.md).

> **NOTE**
>
> The input method framework manages the style object passed to the callback. The custom edit box can read this object only within the callback and must not modify or destroy it.

The following function reads the style object passed by the framework. This sample uses the `g_textMutex` mutex to protect updates to the shared text and style state, which the page then reads and renders. The style object is borrowed: do not store its pointer or call [OH_InputMethod_PreviewTextStyle_Destroy](../reference/apis-ime-kit/capi-inputmethod-preview-text-style-capi-h.md#oh_inputmethod_previewtextstyle_destroy). This minimal example displays the current preview text each time, with the cursor fixed at the end. In your custom edit box, update the corresponding text segment based on the `start` and `end` range.

The function first checks the pointers, then reads the underline style and color and checks whether a color has been set. If any step fails, it returns the corresponding result. On success, it copies the text and style values to the shared display state in this sample.

<!-- @[preview_style_c_receive](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/PreviewTextStyleJS/entry/src/main/cpp/napi_init.cpp) -->

```cpp
int32_t SetPreviewTextWithStyleFunc(InputMethod_TextEditorProxy *proxy, const char16_t *text, uint32_t length,
    int32_t start, int32_t end, const OH_InputMethod_PreviewTextStyle *style)
{
    if (text == nullptr || style == nullptr) {
        return IME_ERR_NULL_POINTER;
    }
    OH_InputMethod_UnderlineStyle kind = OH_INPUTMETHOD_UNDERLINE_STYLE_NONE;
    uint32_t color = 0;
    bool hasColor = false;
    // Read the style object passed by the framework, which manages its lifecycle.
    // The C APIs accept non-const pointers, but only read the framework-owned object here.
    auto *readStyle = const_cast<OH_InputMethod_PreviewTextStyle *>(style);
    auto result = OH_InputMethod_PreviewTextStyle_GetUnderlineStyle(readStyle, &kind);
    if (result != IME_ERR_OK) {
        return result;
    }
    result = OH_InputMethod_PreviewTextStyle_GetUnderlineColor(readStyle, &color);
    if (result != IME_ERR_OK) {
        return result;
    }
    result = OH_InputMethod_PreviewTextStyle_HasUnderlineColor(readStyle, &hasColor);
    if (result != IME_ERR_OK) {
        return result;
    }
    std::lock_guard<std::mutex> lock(g_textMutex);
    g_display.ApplyStyled(text, length, static_cast<int32_t>(kind), color, hasColor);
    return IME_ERR_OK;
}
```

The following code is in `ConstructTextEditorProxy`. It runs after the other required editing callbacks are registered and before [OH_InputMethodController_Attach](../reference/apis-ime-kit/capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach) is called. The sample calls both `OH_TextEditorProxy_SetSetPreviewTextFunc` and `OH_InputMethod_TextEditorProxy_SetSetPreviewTextWithStyleFunc` to register callbacks. `SetPreviewTextFunc` does not update the display state. Instead, `SetPreviewTextWithStyleFunc` handles both text and styles to avoid duplicate updates for the same request.

After registration, retrieve the style callback and check the function pointer to verify the registration result. Retain the original preview text and finish preview text callbacks.

<!-- @[preview_style_c_register](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/PreviewTextStyleJS/entry/src/main/cpp/napi_init.cpp) -->

```cpp
auto result = OH_TextEditorProxy_SetSetPreviewTextFunc(textEditorProxy, SetPreviewTextFunc);
if (result != IME_ERR_OK) {
    return result;
}
result = OH_InputMethod_TextEditorProxy_SetSetPreviewTextWithStyleFunc(
    textEditorProxy, SetPreviewTextWithStyleFunc);
if (result != IME_ERR_OK) {
    return result;
}
OH_InputMethod_TextEditorProxy_SetPreviewTextWithStyleFunc registered = nullptr;
result = OH_InputMethod_TextEditorProxy_GetSetPreviewTextWithStyleFunc(textEditorProxy, &registered);
if (result != IME_ERR_OK) {
    return result;
}
if (registered != SetPreviewTextWithStyleFunc) {
    return IME_ERR_UNDEFINED;
}
return OH_TextEditorProxy_SetFinishTextPreviewFunc(textEditorProxy, FinishTextPreviewFunc);
```

[OH_InputMethod_TextEditorProxy_GetSetPreviewTextWithStyleFunc](../reference/apis-ime-kit/capi-inputmethod-text-editor-proxy-capi-h.md#oh_inputmethod_texteditorproxy_getsetpreviewtextwithstylefunc) returns the registered function pointer. It does not send preview text or indicate that rendering is complete. [OH_TextEditorProxy_FinishTextPreviewFunc](../reference/apis-ime-kit/capi-inputmethod-text-editor-proxy-capi-h.md#oh_texteditorproxy_finishtextpreviewfunc) clears the preview text display state. When detaching the input method or leaving the page, call `ReleaseCEditor` to release the input connection and application-owned objects.

The following shows the C edit box running in the same sample.

![Preview text styles in the C edit box](figures/preview-text-style-c.gif)

<!--no_check-->
