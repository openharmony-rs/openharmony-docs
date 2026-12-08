# ArkWeb_ProxyMethodWithResult

```c
typedef struct ArkWeb_ProxyMethodWithResult {...} ArkWeb_ProxyMethodWithResult
```

## Overview

ArkWeb_ProxyMethodWithResult is a JavaScript proxy method struct with a return value. It extends the capabilities of ArkWeb_ProxyMethod and supports obtaining a return value after JavaScript calls a native method. Based on the method name and callback function, this struct adds the return value processing capability, making it suitable for scenarios where execution results need to be returned to the web frontend.

<!--Device-typedef struct ArkWeb_ProxyMethodWithResult {...} ArkWeb_ProxyMethodWithResult--><!--Device-typedef struct ArkWeb_ProxyMethodWithResult {...} ArkWeb_ProxyMethodWithResult-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 18

**Related module**: [Web](capi-arkweb-web.md)

**Header file**: [arkweb_type.h](capi-arkweb-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| const char\* methodName | Name of the native method injected into the JavaScript environment, used for calling the specified native method from the web frontend. This parameter must be a non-null pointer. It is recommended to use a name with clear business semantics to avoid conflicts with existing JavaScript methods.<br><!--Device-const char* methodName--><!--Device-const char* methodName-End--> |
| [ArkWeb_OnJavaScriptProxyCallbackWithResult](capi-arkweb-type-h.md#arkweb_onjavascriptproxycallbackwithresult) callback | Callback invoked when JavaScript calls the native proxy method, used to process the method call and return the execution result. This parameter must be a valid function pointer and cannot be NULL.<br><!--Device-ArkWeb_OnJavaScriptProxyCallbackWithResult callback--><!--Device-ArkWeb_OnJavaScriptProxyCallbackWithResult callback-End--> |
| void\* userData | Pointer to the custom data, allocated and released by the caller. It must remain valid during callback execution and is used to pass business context or state objects in the callback. NULL if not passed.<br><!--Device-void* userData--><!--Device-void* userData-End--> |


