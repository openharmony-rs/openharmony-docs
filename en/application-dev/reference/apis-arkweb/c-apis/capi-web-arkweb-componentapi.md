# ArkWeb_ComponentAPI

```c
typedef struct ArkWeb_ComponentAPI {...} ArkWeb_ComponentAPI
```

## Overview

ArkWeb_ComponentAPI is an API struct provided by ArkWeb on the native side for listening to Web component lifecycle events. It inherits from the base native API type [ArkWeb_AnyNativeAPI](capi-web-arkweb-anynativeapi.md). Developers obtain this struct by calling [OH_ArkWeb_GetNativeAPI](capi-arkweb-interface-h.md#oh_arkweb_getnativeapi) with the `ARKWEB_NATIVE_COMPONENT` type, and then register event callbacks for Web component Controller attached, page load begin, page load end, and component destruction. This struct is suitable for scenarios where you need to perceive key state changes of the Web component in native code (C/ C++), such as initializing native resources, synchronizing page load status, collecting analytics data, or releasing associated resources upon component destruction. The related APIs must be called in the UI thread. Before calling a specific member function, it is recommended to use the [ARKWEB_MEMBER_MISSING](capi-arkweb-type-h.md#macros) macro to check whether the function pointer exists.

<!--Device-typedef struct ArkWeb_ComponentAPI {...} ArkWeb_ComponentAPI--><!--Device-typedef struct ArkWeb_ComponentAPI {...} ArkWeb_ComponentAPI-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 12

**Related module**: [Web](capi-arkweb-web.md)

**Header file**: [arkweb_type.h](capi-arkweb-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| size_t size | Size of the struct.<br><!--Device-size_t size--><!--Device-size_t size-End--> |


### Member functions

| Name | Description |
| -- | -- |
| [void (\*onControllerAttached)(const char\* webTag, ArkWeb_OnComponentCallback callback, void\* userData)](#oncontrollerattached) | Registers a callback listener for the Controller attached event. Note: This callback must be called in the UI thread. Before calling, it is recommended to use the ARKWEB_MEMBER_MISSING macro to check whether the function pointer exists. |
| [void (\*onPageBegin)(const char\* webTag, ArkWeb_OnComponentCallback callback, void\* userData)](#onpagebegin) | This callback is triggered when the web page starts loading. It is triggered only for the main frame, not for iframe or frameset content loading. This callback must be called in the UI thread. Before calling, it is recommended to use the ARKWEB_MEMBER_MISSING macro to check whether the function pointer exists. |
| [void (\*onPageEnd)(const char\* webTag, ArkWeb_OnComponentCallback callback, void\* userData)](#onpageend) | This callback is triggered when the web page finishes loading. It is triggered only for the main frame, not for iframe or frameset content loading. This callback must be called in the UI thread. Before calling, it is recommended to use the ARKWEB_MEMBER_MISSING macro to check whether the function pointer exists. |
| [void (\*onDestroy)(const char\* webTag, ArkWeb_OnComponentCallback callback, void\* userData)](#ondestroy) | Triggered when this **Web** component is destroyed. |

## Member function description

### onControllerAttached()

```c
void (*onControllerAttached)(const char* webTag, ArkWeb_OnComponentCallback callback, void* userData)
```

**Description**

Registers a callback listener for the Controller attached event. Note: This callback must be called in the UI thread. Before calling, it is recommended to use the ARKWEB_MEMBER_MISSING macro to check whether the function pointer exists.

<!--Device-void (*onControllerAttached)(const char* webTag, ArkWeb_OnComponentCallback callback, void* userData)--><!--Device-void (*onControllerAttached)(const char* webTag, ArkWeb_OnComponentCallback callback, void* userData)-End-->

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char\* webTag | [in] Name of the **Web** component. |
| [ArkWeb_OnComponentCallback](capi-arkweb-type-h.md#arkweb_oncomponentcallback) callback | [in] Callback of **onControllerAttached**. |
| void\* userData | [in] User-defined data. |

### onPageBegin()

```c
void (*onPageBegin)(const char* webTag, ArkWeb_OnComponentCallback callback, void* userData)
```

**Description**

This callback is triggered when the web page starts loading. It is triggered only for the main frame, not for iframe or frameset content loading. This callback must be called in the UI thread. Before calling, it is recommended to use the ARKWEB_MEMBER_MISSING macro to check whether the function pointer exists.

<!--Device-void (*onPageBegin)(const char* webTag, ArkWeb_OnComponentCallback callback, void* userData)--><!--Device-void (*onPageBegin)(const char* webTag, ArkWeb_OnComponentCallback callback, void* userData)-End-->

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char\* webTag | [in] Name of the **Web** component. |
| [ArkWeb_OnComponentCallback](capi-arkweb-type-h.md#arkweb_oncomponentcallback) callback | [in] Callback invoked when the web page starts loading, used to handle the business logic at the beginning of the page load. |
| void\* userData | [in] Pointer to the user-defined data. This data is passed to the callback when the callback is triggered, and can be used to save context information or state data. |

### onPageEnd()

```c
void (*onPageEnd)(const char* webTag, ArkWeb_OnComponentCallback callback, void* userData)
```

**Description**

This callback is triggered when the web page finishes loading. It is triggered only for the main frame, not for iframe or frameset content loading. This callback must be called in the UI thread. Before calling, it is recommended to use the ARKWEB_MEMBER_MISSING macro to check whether the function pointer exists.

<!--Device-void (*onPageEnd)(const char* webTag, ArkWeb_OnComponentCallback callback, void* userData)--><!--Device-void (*onPageEnd)(const char* webTag, ArkWeb_OnComponentCallback callback, void* userData)-End-->

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char\* webTag | [in] Name of the **Web** component. |
| [ArkWeb_OnComponentCallback](capi-arkweb-type-h.md#arkweb_oncomponentcallback) callback | [in] Callback triggered when page load completes, used to handle business logic after page load completes. |
| void\* userData | [in] User-defined data pointer. This data is passed to the callback function when the callback is triggered, and can be used to save context information or state data. |

### onDestroy()

```c
void (*onDestroy)(const char* webTag, ArkWeb_OnComponentCallback callback, void* userData)
```

**Description**

Triggered when this **Web** component is destroyed.

<!--Device-void (*onDestroy)(const char* webTag, ArkWeb_OnComponentCallback callback, void* userData)--><!--Device-void (*onDestroy)(const char* webTag, ArkWeb_OnComponentCallback callback, void* userData)-End-->

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char\* webTag | [in] Name of the **Web** component. |
| [ArkWeb_OnComponentCallback](capi-arkweb-type-h.md#arkweb_oncomponentcallback) callback | [in] Callback of **onDestroy**. |
| void\* userData | [in] Pointer to the user-defined data. |


