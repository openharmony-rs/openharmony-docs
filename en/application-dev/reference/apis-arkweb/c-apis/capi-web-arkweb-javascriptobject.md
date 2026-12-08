# ArkWeb_JavaScriptObject

```c
typedef struct ArkWeb_JavaScriptObject {...} ArkWeb_JavaScriptObject
```

## Overview

The **ArkWeb_JavaScriptObject** struct is used to inject JavaScript code into a web page and obtain the execution result. It is suitable for scenarios where a native app needs to actively call JavaScript functions in a web page, read the web page state, or call web page APIs, simplifying the data interaction flow between the web and native app. Developers can use this struct to specify the JavaScript script content and length to be injected, register an execution completion callback, and pass custom context data through userData, thereby enabling data interaction between the web and native app.

<!--Device-typedef struct ArkWeb_JavaScriptObject {...} ArkWeb_JavaScriptObject--><!--Device-typedef struct ArkWeb_JavaScriptObject {...} ArkWeb_JavaScriptObject-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 12

**Related module**: [Web](capi-arkweb-web.md)

**Header file**: [arkweb_type.h](capi-arkweb-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| const uint8_t\* buffer | JavaScript code to be injected. The buffer length must be consistent with the **size** parameter.<br><!--Device-const uint8_t* buffer--><!--Device-const uint8_t* buffer-End--> |
| size_t size | Length of the JavaScript code, in bytes. Must be consistent with the actual length of **buffer**; otherwise, out- of-bounds access or truncation may occur.<br><!--Device-size_t size--><!--Device-size_t size-End--> |
| [ArkWeb_OnJavaScriptCallback](capi-arkweb-type-h.md#arkweb_onjavascriptcallback) callback | Callback invoked when JavaScript execution is complete. This is a callback function pointer. Passing **NULL** indicates that no callback is needed.<br><!--Device-ArkWeb_OnJavaScriptCallback callback--><!--Device-ArkWeb_OnJavaScriptCallback callback-End--> |
| void\* userData | Custom data to be carried in the callback.<br><!--Device-void* userData--><!--Device-void* userData-End--> |


