# Using the Input Method in a Custom Edit Box (C/C++)
<!--Kit: IME Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @codexu62-->
<!--Designer: @zhaolinglan-->
<!--Tester: @murphy84-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=03c0ba5c0a50842d81f4c1a61c06098e4ef8467e translatedAt=2026-12-03T06:44:54.368Z nl=1 -->

## When to Use

IME Kit allows you to use input method in the custom edit box to interact with input method applications, including displaying and hiding input methods and receiving text editing notifications from input method applications. This document describes how to use C/C++ to develop this function.

## APIs

For details about the APIs, see [API Reference](../reference/apis-ime-kit/capi-inputmethod.md).

## Adding Dynamic Link Libraries

Add the following library to **CMakeLists.txt**.

```txt
libace_napi.z.so
libohinputmethod.so
libhilog_ndk.z.so
```

## Including Header Files

This example uses the following header files:

<!-- @[preview_style_c_headers](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/PreviewTextStyleJS/entry/src/main/cpp/napi_init.cpp) -->

``` C++
#include <algorithm>
#include <mutex>
#include <string>

#include "PreviewDisplayState.h"

#include "hilog/log.h"
#include "inputmethod/inputmethod_text_editor_proxy_capi.h"
#include "inputmethod/inputmethod_preview_text_style_capi.h"
#include "inputmethod/inputmethod_controller_capi.h"
#include "napi/native_api.h"
```

## Binding an Input Method

When the text box is focused, you can call the [OH_InputMethodController_Attach](../reference/apis-ime-kit/capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach) API to bind the input method. After the binding is successful, you can use the input method to enter text.

1. Create an **InputMethod_TextEditorProxy** instance. The sample code is as follows:

   <!-- @[input_case_input_TextEditorProxy](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/PreviewTextStyleJS/entry/src/main/cpp/napi_init.cpp) -->

   ```cpp
   textEditorProxy = OH_TextEditorProxy_Create();
   ```


2. Create an **InputMethod_AttachOptions** instance and set the options for binding the input method. The sample code is as follows:

   <!-- @[input_case_input_attachOptions](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/PreviewTextStyleJS/entry/src/main/cpp/napi_init.cpp) -->

   ```cpp
   attachOptions = OH_AttachOptions_Create(true);
   ```


3. Call **OH_InputMethodController_Attach** to bind the input method service. After the call is successful, you can obtain **InputMethod_InputMethodProxy** used to interact with the input method. The sample code is as follows:

   <!-- @[input_case_input_OH_InputMethodController_Attach](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/PreviewTextStyleJS/entry/src/main/cpp/napi_init.cpp) -->

   ```cpp
   result = OH_InputMethodController_Attach(textEditorProxy, attachOptions, &inputMethodProxy);
   if (result != IME_ERR_OK) {
       inputMethodProxy = nullptr;
       ReleaseCEditor();
   }
   return result;
   ```


## Displaying or Hiding the Panel

After binding succeeds, call **OH_InputMethodProxy_ShowKeyboard** to display the keyboard. In this example, **ShowInputMethodKeyboard** checks whether the proxy exists before calling the API:

<!-- @[preview_style_c_show_keyboard](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/PreviewTextStyleJS/entry/src/main/cpp/napi_init.cpp) -->

``` C++
const auto code = inputMethodProxy == nullptr ? IME_ERR_NULL_POINTER :
    OH_InputMethodProxy_ShowKeyboard(inputMethodProxy);
```

Before unbinding, call **OH_InputMethodProxy_HideKeyboard** to hide the keyboard. In this example, the API is called in **ReleaseCEditor**:

<!-- @[preview_style_c_hide_keyboard](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/PreviewTextStyleJS/entry/src/main/cpp/napi_init.cpp) -->

``` C++
OH_InputMethodProxy_HideKeyboard(inputMethodProxy);
```

## Listening to Requests/Notifications from the Input Method Application

1. In [napi_init.cpp](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/PreviewTextStyleJS/entry/src/main/cpp/napi_init.cpp), implement callbacks such as **GetTextConfigFunc**, **InsertTextFunc**, and **DeleteForwardFunc**. When the input method framework requests the input box configuration or text insertion or deletion, it calls the corresponding callback. The custom edit box handles the request and updates the text state. The callbacks are implemented as follows:

   In this example, **SendKeyboardStatusFunc** does not update the edit box when a keyboard status notification is received. Text editing callbacks update the display state of the edit box.

   <!-- @[preview_style_c_edit_callbacks](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/PreviewTextStyleJS/entry/src/main/cpp/napi_init.cpp) -->
   
   ``` C++
   void GetTextConfigFunc(InputMethod_TextEditorProxy *proxy, InputMethod_TextConfig *config)
   {
       // Process the request sent by the input method for obtaining the text box configuration.
       auto ret = OH_TextConfig_SetEnterKeyType(config, InputMethod_EnterKeyType::IME_ENTER_KEY_SEND);
       if (ret != IME_ERR_OK) {
           OH_LOG_Print(LOG_APP, LOG_ERROR, 0xF811, "PreviewTextStyleC", "SetEnterKeyType failed, ret=%{public}d", ret);
           return;
       }
   
       ret = OH_TextConfig_SetInputType(config, InputMethod_TextInputType::IME_TEXT_INPUT_TYPE_TEXT);
       if (ret != IME_ERR_OK) {
           OH_LOG_Print(LOG_APP, LOG_ERROR, 0xF811, "PreviewTextStyleC", "SetInputType failed, ret=%{public}d", ret);
           return;
       }
   
       ret = OH_TextConfig_SetPreviewTextSupport(config, true);
       if (ret != IME_ERR_OK) {
           OH_LOG_Print(LOG_APP, LOG_ERROR, 0xF811, "PreviewTextStyleC",
               "SetPreviewTextSupport failed, ret=%{public}d", ret);
       }
   }
   
   void InsertTextFunc(InputMethod_TextEditorProxy *proxy, const char16_t *text, size_t length)
   {
       if (text == nullptr) {
           return;
       }
       std::lock_guard<std::mutex> lock(g_textMutex);
       g_display.text.append(text, length);
       g_display.active = false;
   }
   
   // The framework reverses the input direction for compatibility; backward deletion in the C edit box means backspace.
   void DeleteBackwardFunc(InputMethod_TextEditorProxy *proxy, int32_t length)
   {
       std::lock_guard<std::mutex> lock(g_textMutex);
       if (length <= 0) {
           return;
       }
       size_t count = std::min(static_cast<size_t>(length), g_display.text.size());
       size_t start = g_display.text.size() - count;
       if (start > 0 && start < g_display.text.size() && g_display.text[start] >= 0xDC00 &&
           g_display.text[start] <= 0xDFFF && g_display.text[start - 1] >= 0xD800 &&
           g_display.text[start - 1] <= 0xDBFF) {
           --start;
       }
       g_display.text.erase(start);
       g_display.active = false;
   }
   
   void DeleteForwardFunc(InputMethod_TextEditorProxy *proxy, int32_t length)
   {
       std::lock_guard<std::mutex> lock(g_textMutex);
       // This example keeps the cursor at the end of the text, with no text to its right.
   }
   
   void SendKeyboardStatusFunc(InputMethod_TextEditorProxy *proxy, InputMethod_KeyboardStatus status)
   {
       // No action is required: this example updates the display state through editing callbacks.
   }
   
   void SendEnterKeyFunc(InputMethod_TextEditorProxy *proxy, InputMethod_EnterKeyType type)
   {
       OH_LOG_Print(LOG_APP, LOG_INFO, 0xF811, "PreviewTextStyleC", "C enter action=%{public}d", type);
   }
   
   void MoveCursorFunc(InputMethod_TextEditorProxy *proxy, InputMethod_Direction direction)
   {
       OH_LOG_Print(LOG_APP, LOG_INFO, 0xF811, "PreviewTextStyleC", "C cursor request=%{public}d", direction);
   }
   
   void HandleSetSelectionFunc(InputMethod_TextEditorProxy *proxy, int32_t start, int32_t end)
   {
       OH_LOG_Print(LOG_APP, LOG_INFO, 0xF811, "PreviewTextStyleC",
           "C selection request=%{public}d,%{public}d", start, end);
   }
   
   void HandleExtendActionFunc(InputMethod_TextEditorProxy *proxy, InputMethod_ExtendAction action)
   {
       OH_LOG_Print(LOG_APP, LOG_INFO, 0xF811, "PreviewTextStyleC", "C edit action=%{public}d", action);
   }
   
   void GetLeftTextOfCursorFunc(InputMethod_TextEditorProxy *proxy, int32_t number, char16_t text[], size_t *length)
   {
       if (length == nullptr) {
           return;
       }
       if (text == nullptr || number <= 0) {
           *length = 0;
           return;
       }
       std::lock_guard<std::mutex> lock(g_textMutex);
       const size_t count = std::min(static_cast<size_t>(number), g_display.text.size());
       std::copy(g_display.text.end() - count, g_display.text.end(), text);
       *length = count;
   }
   
   void GetRightTextOfCursorFunc(InputMethod_TextEditorProxy *proxy, int32_t number, char16_t text[], size_t *length)
   {
       if (length != nullptr) {
           *length = 0;
       }
   }
   
   int32_t GetTextIndexAtCursorFunc(InputMethod_TextEditorProxy *proxy)
   {
       std::lock_guard<std::mutex> lock(g_textMutex);
       return static_cast<int32_t>(g_display.text.size());
   }
   
   int32_t ReceivePrivateCommandFunc(InputMethod_TextEditorProxy *proxy, InputMethod_PrivateCommand *privateCommand[],
       size_t size)
   {
       OH_LOG_Print(LOG_APP, LOG_INFO, 0xF811, "PreviewTextStyleC", "C private command received");
       return 0;
   }
   
   // OH_InputMethodController_Attach requires the SetPreviewText callback to be registered; the styled preview text callback handles styles.
   int32_t SetPreviewTextFunc(InputMethod_TextEditorProxy *proxy, const char16_t *text, size_t length,
       int32_t start, int32_t end)
   {
       return text == nullptr ? IME_ERR_NULL_POINTER : IME_ERR_OK;
   }
   ```

2. In **ConstructTextEditorProxy**, call setter APIs such as **OH_TextEditorProxy_SetGetTextConfigFunc** and **OH_TextEditorProxy_SetInsertTextFunc** to register these callbacks with [InputMethod_TextEditorProxy](../reference/apis-ime-kit/capi-inputmethod-inputmethod-texteditorproxy.md). Then, **AttachEditor** calls [OH_InputMethodController_Attach](../reference/apis-ime-kit/capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach) to bind the input method. The framework delivers requests or notifications through the registered callbacks. The callback registration code is shown below. For the call sequence in **AttachEditor**, see the second code block in [Sample Code](#sample-code).

   These setter functions save handlers for input configuration, text insertion and deletion, cursor queries, and other operations to **textEditorProxy**. The return values of preview text settings are checked. After the style callback is set, its function pointer is retrieved and verified. After registration is complete, call **OH_InputMethodController_Attach** to bind the input method.

   <!-- @[input_case_input_ConstructTextEditorProxy](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/PreviewTextStyleJS/entry/src/main/cpp/napi_init.cpp) -->

   ``` C++
   OH_TextEditorProxy_SetGetTextConfigFunc(textEditorProxy, GetTextConfigFunc);
   OH_TextEditorProxy_SetInsertTextFunc(textEditorProxy, InsertTextFunc);
   OH_TextEditorProxy_SetDeleteForwardFunc(textEditorProxy, DeleteForwardFunc);
   OH_TextEditorProxy_SetDeleteBackwardFunc(textEditorProxy, DeleteBackwardFunc);
   OH_TextEditorProxy_SetSendKeyboardStatusFunc(textEditorProxy, SendKeyboardStatusFunc);
   OH_TextEditorProxy_SetSendEnterKeyFunc(textEditorProxy, SendEnterKeyFunc);
   OH_TextEditorProxy_SetMoveCursorFunc(textEditorProxy, MoveCursorFunc);
   OH_TextEditorProxy_SetHandleSetSelectionFunc(textEditorProxy, HandleSetSelectionFunc);
   OH_TextEditorProxy_SetHandleExtendActionFunc(textEditorProxy, HandleExtendActionFunc);
   OH_TextEditorProxy_SetGetLeftTextOfCursorFunc(textEditorProxy, GetLeftTextOfCursorFunc);
   OH_TextEditorProxy_SetGetRightTextOfCursorFunc(textEditorProxy, GetRightTextOfCursorFunc);
   OH_TextEditorProxy_SetGetTextIndexAtCursorFunc(textEditorProxy, GetTextIndexAtCursorFunc);
   OH_TextEditorProxy_SetReceivePrivateCommandFunc(textEditorProxy, ReceivePrivateCommandFunc);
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


To use styled preview text, enable preview text support in **GetTextConfigFunc** and register **SetPreviewTextWithStyleFunc**. The legacy preview text callback must still be registered to meet the binding requirements. The styled preview text callback updates the display state. The framework manages the style object passed to the callback. The application reads and copies the required values without destroying the object.

## Unbinding an Input Method

When the edit box is out of focus, you need to stop using the input method and unbind the input method framework by calling [OH_InputMethodController_Detach](../reference/apis-ime-kit/capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_detach).


   <!-- @[input_case_input_OH_InputMethodController_Detach](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/PreviewTextStyleJS/entry/src/main/cpp/napi_init.cpp) -->

   ``` C++
   static int ReleaseCEditor()
   {
       {
           std::lock_guard<std::mutex> lock(g_textMutex);
           g_display.active = false;
       }
       if (g_releaseError != IME_ERR_OK) {
           return g_releaseError;
       }
       if (inputMethodProxy != nullptr) {
           OH_InputMethodProxy_HideKeyboard(inputMethodProxy);
           const int ret = OH_InputMethodController_Detach(inputMethodProxy);
           inputMethodProxy = nullptr;
           if (ret != IME_ERR_OK) {
               g_releaseError = ret;
               return ret;
           }
       }
       if (textEditorProxy != nullptr) {
           OH_TextEditorProxy_Destroy(textEditorProxy);
           textEditorProxy = nullptr;
       }
       if (attachOptions != nullptr) {
           OH_AttachOptions_Destroy(attachOptions);
           attachOptions = nullptr;
       }
       return IME_ERR_OK;
   }
   ```


## Sample Code

The sample code shows how to bind an input method, receive styled preview text callbacks, finish text preview, and unbind the input method. The page contains only a custom edit box, bind and unbind buttons, and status messages.

The entry point is the **AttachEditor** function, which is called by the bind operation on the page. **PreviewTextStyleObjectExample** demonstrates how to create, configure, read, and destroy a style object. The content and styles displayed in the edit box come only from actual callbacks. The project contains JS and C editor pages. On the JS page, tap **Open C Editor** to open the C page. Tap **Back to JS** to return to the JS page.

> **NOTE**
>
> Add dependencies on **libace_napi.z.so**, **libohinputmethod.so**, and **libhilog_ndk.z.so** to **CMakeLists.txt**. The SDK and device runtime libraries must provide the corresponding public APIs. The architecture of the application's native library must match that of the device.

   <!-- @[input_case_input_CPreview016](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/PreviewTextStyleJS/entry/src/main/cpp/napi_init.cpp) -->

   ``` C++
   #include <algorithm>
   #include <mutex>
   #include <string>

   #include "PreviewDisplayState.h"

   #include "hilog/log.h"
   #include "inputmethod/inputmethod_text_editor_proxy_capi.h"
   #include "inputmethod/inputmethod_preview_text_style_capi.h"
   #include "inputmethod/inputmethod_controller_capi.h"
   #include "napi/native_api.h"

   static PreviewDisplayState g_display;
   static std::mutex g_textMutex;
   static InputMethod_TextEditorProxy *textEditorProxy = nullptr;
   static InputMethod_AttachOptions *attachOptions = nullptr;
   static InputMethod_InputMethodProxy *inputMethodProxy = nullptr;

   void GetTextConfigFunc(InputMethod_TextEditorProxy *proxy, InputMethod_TextConfig *config)
   {
       // Process the request sent by the input method for obtaining the text box configuration.
       auto ret = OH_TextConfig_SetEnterKeyType(config, InputMethod_EnterKeyType::IME_ENTER_KEY_SEND);
       if (ret != IME_ERR_OK) {
           OH_LOG_Print(LOG_APP, LOG_ERROR, 0xF811, "PreviewTextStyleC", "SetEnterKeyType failed, ret=%{public}d", ret);
           return;
       }

       ret = OH_TextConfig_SetInputType(config, InputMethod_TextInputType::IME_TEXT_INPUT_TYPE_TEXT);
       if (ret != IME_ERR_OK) {
           OH_LOG_Print(LOG_APP, LOG_ERROR, 0xF811, "PreviewTextStyleC", "SetInputType failed, ret=%{public}d", ret);
           return;
       }

       ret = OH_TextConfig_SetPreviewTextSupport(config, true);
       if (ret != IME_ERR_OK) {
           OH_LOG_Print(LOG_APP, LOG_ERROR, 0xF811, "PreviewTextStyleC",
               "SetPreviewTextSupport failed, ret=%{public}d", ret);
       }
   }

   void InsertTextFunc(InputMethod_TextEditorProxy *proxy, const char16_t *text, size_t length)
   {
       if (text == nullptr) {
           return;
       }
       std::lock_guard<std::mutex> lock(g_textMutex);
       g_display.text.append(text, length);
       g_display.active = false;
   }

   // The framework reverses the input direction for compatibility; backward deletion in the C edit box means backspace.
   void DeleteBackwardFunc(InputMethod_TextEditorProxy *proxy, int32_t length)
   {
       std::lock_guard<std::mutex> lock(g_textMutex);
       if (length <= 0) {
           return;
       }
       size_t count = std::min(static_cast<size_t>(length), g_display.text.size());
       size_t start = g_display.text.size() - count;
       if (start > 0 && start < g_display.text.size() && g_display.text[start] >= 0xDC00 &&
           g_display.text[start] <= 0xDFFF && g_display.text[start - 1] >= 0xD800 &&
           g_display.text[start - 1] <= 0xDBFF) {
           --start;
       }
       g_display.text.erase(start);
       g_display.active = false;
   }

   void DeleteForwardFunc(InputMethod_TextEditorProxy *proxy, int32_t length)
   {
       std::lock_guard<std::mutex> lock(g_textMutex);
       // This example keeps the cursor at the end of the text, with no text to its right.
   }

   void SendKeyboardStatusFunc(InputMethod_TextEditorProxy *proxy, InputMethod_KeyboardStatus status)
   {
       // No action is required: this example updates the display state through editing callbacks.
   }

   void SendEnterKeyFunc(InputMethod_TextEditorProxy *proxy, InputMethod_EnterKeyType type)
   {
       OH_LOG_Print(LOG_APP, LOG_INFO, 0xF811, "PreviewTextStyleC", "C enter action=%{public}d", type);
   }

   void MoveCursorFunc(InputMethod_TextEditorProxy *proxy, InputMethod_Direction direction)
   {
       OH_LOG_Print(LOG_APP, LOG_INFO, 0xF811, "PreviewTextStyleC", "C cursor request=%{public}d", direction);
   }

   void HandleSetSelectionFunc(InputMethod_TextEditorProxy *proxy, int32_t start, int32_t end)
   {
       OH_LOG_Print(LOG_APP, LOG_INFO, 0xF811, "PreviewTextStyleC",
           "C selection request=%{public}d,%{public}d", start, end);
   }

   void HandleExtendActionFunc(InputMethod_TextEditorProxy *proxy, InputMethod_ExtendAction action)
   {
       OH_LOG_Print(LOG_APP, LOG_INFO, 0xF811, "PreviewTextStyleC", "C edit action=%{public}d", action);
   }

   void GetLeftTextOfCursorFunc(InputMethod_TextEditorProxy *proxy, int32_t number, char16_t text[], size_t *length)
   {
       if (length == nullptr) {
           return;
       }
       if (text == nullptr || number <= 0) {
           *length = 0;
           return;
       }
       std::lock_guard<std::mutex> lock(g_textMutex);
       const size_t count = std::min(static_cast<size_t>(number), g_display.text.size());
       std::copy(g_display.text.end() - count, g_display.text.end(), text);
       *length = count;
   }

   void GetRightTextOfCursorFunc(InputMethod_TextEditorProxy *proxy, int32_t number, char16_t text[], size_t *length)
   {
       if (length != nullptr) {
           *length = 0;
       }
   }

   int32_t GetTextIndexAtCursorFunc(InputMethod_TextEditorProxy *proxy)
   {
       std::lock_guard<std::mutex> lock(g_textMutex);
       return static_cast<int32_t>(g_display.text.size());
   }

   int32_t ReceivePrivateCommandFunc(InputMethod_TextEditorProxy *proxy, InputMethod_PrivateCommand *privateCommand[],
       size_t size)
   {
       OH_LOG_Print(LOG_APP, LOG_INFO, 0xF811, "PreviewTextStyleC", "C private command received");
       return 0;
   }

   // OH_InputMethodController_Attach requires the SetPreviewText callback to be registered; the styled preview text callback handles styles.
   int32_t SetPreviewTextFunc(InputMethod_TextEditorProxy *proxy, const char16_t *text, size_t length,
       int32_t start, int32_t end)
   {
       return text == nullptr ? IME_ERR_NULL_POINTER : IME_ERR_OK;
   }


   int32_t SetPreviewTextWithStyleFunc(InputMethod_TextEditorProxy *proxy, const char16_t *text, uint32_t length,
       int32_t start, int32_t end, const OH_InputMethod_PreviewTextStyle *style)
   {
       if (text == nullptr || style == nullptr) {
           return IME_ERR_NULL_POINTER;
       }
       OH_InputMethod_UnderlineStyle kind = OH_INPUTMETHOD_UNDERLINE_STYLE_NONE;
       uint32_t color = 0;
       bool hasColor = false;
       // Read the style object passed by the framework. The input method framework manages its lifecycle.
       // The C API accepts a non-const pointer, but the framework-owned object is only read here.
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


   void FinishTextPreviewFunc(InputMethod_TextEditorProxy *proxy)
   {
       std::lock_guard<std::mutex> lock(g_textMutex);
       g_display.active = false;
   }

   int32_t ConstructTextEditorProxy(InputMethod_TextEditorProxy *textEditorProxy)
   {
       OH_TextEditorProxy_SetGetTextConfigFunc(textEditorProxy, GetTextConfigFunc);
       OH_TextEditorProxy_SetInsertTextFunc(textEditorProxy, InsertTextFunc);
       OH_TextEditorProxy_SetDeleteForwardFunc(textEditorProxy, DeleteForwardFunc);
       OH_TextEditorProxy_SetDeleteBackwardFunc(textEditorProxy, DeleteBackwardFunc);
       OH_TextEditorProxy_SetSendKeyboardStatusFunc(textEditorProxy, SendKeyboardStatusFunc);
       OH_TextEditorProxy_SetSendEnterKeyFunc(textEditorProxy, SendEnterKeyFunc);
       OH_TextEditorProxy_SetMoveCursorFunc(textEditorProxy, MoveCursorFunc);
       OH_TextEditorProxy_SetHandleSetSelectionFunc(textEditorProxy, HandleSetSelectionFunc);
       OH_TextEditorProxy_SetHandleExtendActionFunc(textEditorProxy, HandleExtendActionFunc);
       OH_TextEditorProxy_SetGetLeftTextOfCursorFunc(textEditorProxy, GetLeftTextOfCursorFunc);
       OH_TextEditorProxy_SetGetRightTextOfCursorFunc(textEditorProxy, GetRightTextOfCursorFunc);
       OH_TextEditorProxy_SetGetTextIndexAtCursorFunc(textEditorProxy, GetTextIndexAtCursorFunc);
       OH_TextEditorProxy_SetReceivePrivateCommandFunc(textEditorProxy, ReceivePrivateCommandFunc);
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
   }
   ```


   <!-- @[input_case_input_CPreview208](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/PreviewTextStyleJS/entry/src/main/cpp/napi_init.cpp) -->

   ```cpp
   // If unbinding fails, the native proxy may have been deleted. Stop reusing it before restarting.
   static int g_releaseError = IME_ERR_OK;
   static int ReleaseCEditor()
   {
       {
           std::lock_guard<std::mutex> lock(g_textMutex);
           g_display.active = false;
       }
       if (g_releaseError != IME_ERR_OK) {
           return g_releaseError;
       }
       if (inputMethodProxy != nullptr) {
           OH_InputMethodProxy_HideKeyboard(inputMethodProxy);
           const int ret = OH_InputMethodController_Detach(inputMethodProxy);
           inputMethodProxy = nullptr;
           if (ret != IME_ERR_OK) {
               g_releaseError = ret;
               return ret;
           }
       }
       if (textEditorProxy != nullptr) {
           OH_TextEditorProxy_Destroy(textEditorProxy);
           textEditorProxy = nullptr;
       }
       if (attachOptions != nullptr) {
           OH_AttachOptions_Destroy(attachOptions);
           attachOptions = nullptr;
       }
       return IME_ERR_OK;
   }


   // Demonstrate style object creation and destruction independently of the received preview text.
   static int32_t PreviewTextStyleObjectExample()
   {
       auto *style = OH_InputMethod_PreviewTextStyle_Create();
       if (style == nullptr) {
           return IME_ERR_NULL_POINTER;
       }
       auto result = OH_InputMethod_PreviewTextStyle_SetUnderlineStyle(style, OH_INPUTMETHOD_UNDERLINE_STYLE_WAVY);
       if (result == IME_ERR_OK) {
           result = OH_InputMethod_PreviewTextStyle_SetUnderlineColor(style, 0x00FF0000);
       }
       OH_InputMethod_UnderlineStyle kind = OH_INPUTMETHOD_UNDERLINE_STYLE_NONE;
       uint32_t color = 0;
       bool hasColor = false;
       if (result == IME_ERR_OK) {
           result = OH_InputMethod_PreviewTextStyle_GetUnderlineStyle(style, &kind);
       }
       if (result == IME_ERR_OK) {
           result = OH_InputMethod_PreviewTextStyle_GetUnderlineColor(style, &color);
       }
       if (result == IME_ERR_OK) {
           result = OH_InputMethod_PreviewTextStyle_HasUnderlineColor(style, &hasColor);
       }
       OH_InputMethod_PreviewTextStyle_Destroy(style);
       return result;
   }


   static int32_t AttachEditor()
   {
       auto result = ReleaseCEditor();
       if (result != IME_ERR_OK) {
           return result;
       }
       result = PreviewTextStyleObjectExample();
       if (result != IME_ERR_OK) {
           return result;
       }
       textEditorProxy = OH_TextEditorProxy_Create();
       if (textEditorProxy == nullptr) {
           return IME_ERR_NULL_POINTER;
       }
       {
           std::lock_guard<std::mutex> lock(g_textMutex);
           g_display = PreviewDisplayState{};
       }
       result = ConstructTextEditorProxy(textEditorProxy);
       if (result != IME_ERR_OK) {
           ReleaseCEditor();
           return result;
       }
       attachOptions = OH_AttachOptions_Create(true);
       if (attachOptions == nullptr) {
           ReleaseCEditor();
           return IME_ERR_NULL_POINTER;
       }
       result = OH_InputMethodController_Attach(textEditorProxy, attachOptions, &inputMethodProxy);
       if (result != IME_ERR_OK) {
           inputMethodProxy = nullptr;
           ReleaseCEditor();
       }
       return result;
   }

   static napi_value AttachInputMethod(napi_env env, napi_callback_info info)
   {
       napi_value result;
       napi_create_int32(env, AttachEditor(), &result);
       return result;
   }

   static napi_value InputMethodDestroy(napi_env env, napi_callback_info info)
   {
       napi_value result;
       napi_create_int32(env, ReleaseCEditor(), &result);
       return result;
   }

   static napi_value IsInputMethodAttached(napi_env env, napi_callback_info info)
   {
       napi_value result;
       napi_get_boolean(env, inputMethodProxy != nullptr, &result);
       return result;
   }

   static napi_value ShowInputMethodKeyboard(napi_env env, napi_callback_info info)
   {
       const auto code = inputMethodProxy == nullptr ? IME_ERR_NULL_POINTER :
           OH_InputMethodProxy_ShowKeyboard(inputMethodProxy);
       napi_value result;
       napi_create_int32(env, code, &result);
       return result;
   }

   static napi_value GetCEditorDisplay(napi_env env, napi_callback_info info)
   {
       std::lock_guard<std::mutex> lock(g_textMutex);
       napi_value result;
       napi_value value;
       napi_create_object(env, &result);
       napi_create_string_utf16(env, g_display.text.data(), g_display.text.size(), &value);
       napi_set_named_property(env, result, "text", value);
       napi_get_boolean(env, g_display.active, &value);
       napi_set_named_property(env, result, "active", value);
       napi_create_int32(env, g_display.underlineStyle, &value);
       napi_set_named_property(env, result, "underlineStyle", value);
       napi_create_uint32(env, g_display.underlineColor, &value);
       napi_set_named_property(env, result, "underlineColor", value);
       napi_get_boolean(env, g_display.hasUnderlineColor, &value);
       napi_set_named_property(env, result, "hasUnderlineColor", value);
       return result;
   }

   EXTERN_C_START
   static napi_value Init(napi_env env, napi_value exports)
   {
       napi_property_descriptor desc[] = {
           { "attachInputMethod", nullptr, AttachInputMethod, nullptr, nullptr, nullptr, napi_default, nullptr },
           { "isInputMethodAttached", nullptr, IsInputMethodAttached, nullptr, nullptr, nullptr, napi_default, nullptr },
           { "showInputMethodKeyboard", nullptr, ShowInputMethodKeyboard, nullptr, nullptr,
               nullptr, napi_default, nullptr },
           { "getCEditorDisplay", nullptr, GetCEditorDisplay, nullptr, nullptr, nullptr, napi_default, nullptr },
           { "inputMethodDestroy", nullptr, InputMethodDestroy, nullptr, nullptr, nullptr, napi_default, nullptr },
       };
       napi_define_properties(env, exports, sizeof(desc) / sizeof(desc[0]), desc);
       return exports;
   }
   EXTERN_C_END

   static napi_module sampleModule = {
       .nm_version = 1,
       .nm_flags = 0,
       .nm_filename = nullptr,
       .nm_register_func = Init,
       .nm_modname = "entry",
       .nm_priv = nullptr,
       .reserved = { 0 },
   };

   extern "C" __attribute__((constructor)) void RegisterEntryModule(void)
   {
       napi_module_register(&sampleModule);
   }
   ```
