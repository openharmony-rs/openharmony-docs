# native_interface_arkweb.h

## Overview

native_interface_arkweb.h is the core entry header file of ArkWeb Native API. It defines the enums, structs, and NDK function interfaces required for interaction between apps and the ArkWeb engine, covering features such as JavaScript execution and proxy injection, cookie management, blankless loading control, and kernel version selection. This module is suitable for scenarios that require deep interaction with the **Web** component through native methods. It addresses the technical challenge that complex capabilities of the ArkWeb component (such as JavaScript bidirectional communication, cookie persistence, and kernel version switching) cannot be directly called at the ArkTS layer, providing developers with complete low-level control to implement high-performance, customizable **Web**<br>component features.

**Library**: libohweb.so

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 11

**Related module**: [Web](capi-arkweb-web.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [ArkWeb_BlanklessInfo](capi-web-arkweb-blanklessinfo.md) | ArkWeb_BlanklessInfo | Describes the first-screen loading prediction information, including the predicted first-screen similarity value, predicted first-screen loading time, and error code. The app uses this information to decide whether to enable the blankless loading frame insertion solution, which reduces the blank screen time by inserting pre-rendered frames during page loading. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [ArkWebEngineVersion](#arkwebengineversion) | ArkWebEngineVersion | For ArkWeb kernel versions, see Adaptation Guide for the M114 Kernel on OpenHarmony 6.0 and Adaptation Guide for the M132 Kernel on OpenHarmony 7.0. |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef void (\*NativeArkWeb_OnJavaScriptCallback)(const char\*)](#nativearkweb_onjavascriptcallback) | NativeArkWeb_OnJavaScriptCallback | Called to return the result after the JavaScript code is executed. |
| [typedef char\* (\*NativeArkWeb_OnJavaScriptProxyCallback)(const char\*\* argv, int32_t argc)](#nativearkweb_onjavascriptproxycallback) | NativeArkWeb_OnJavaScriptProxyCallback | Called when a JavaScript proxy is registered. |
| [typedef void (\*NativeArkWeb_OnValidCallback)(const char\*)](#nativearkweb_onvalidcallback) | NativeArkWeb_OnValidCallback | Called when a **Web** component is valid. |
| [typedef void (\*NativeArkWeb_OnDestroyCallback)(const char\*)](#nativearkweb_ondestroycallback) | NativeArkWeb_OnDestroyCallback | Called when a **Web** component is destroyed. |
| [typedef void (\*OH_ArkWeb_OnCookieSaveCallback)(ArkWeb_ErrorCode errorCode)](#oh_arkweb_oncookiesavecallback) | OH_ArkWeb_OnCookieSaveCallback | Called when a cookie is saved. |
| [typedef void (\*OH_ArkWeb_OnCookieFetchCallback)(ArkWeb_ErrorCode errorCode, char\* cookieValue)](#oh_arkweb_oncookiefetchcallback) | OH_ArkWeb_OnCookieFetchCallback | Defines a pointer to the callback invoked when the cookie fetch operation is complete. |
| [void OH_NativeArkWeb_RunJavaScript(const char\* webTag, const char\* jsCode, NativeArkWeb_OnJavaScriptCallback callback)](#oh_nativearkweb_runjavascript) | - | Loads and asynchronously executes a piece of JavaScript code in the context of the current page. This function must be called in the main thread. **Use case**: Used when you need to dynamically modify page content, obtain page runtime information, or interact with page JavaScript at the native layer, for example, obtaining form data or executing custom scripts. |
| [void OH_NativeArkWeb_RegisterJavaScriptProxy(const char\* webTag, const char\* objName, const char\*\* methodList, NativeArkWeb_OnJavaScriptProxyCallback\* callback, int32_t size, bool needRefresh)](#oh_nativearkweb_registerjavascriptproxy) | - | Registers a list of object and function names, used to inject native objects into web pages and implement bidirectional communication between the app side and the frontend page. This is used in scenarios such as web pages calling native functions, native code controlling web page behavior, and cross-layer interaction in hybrid apps. |
| [void OH_NativeArkWeb_UnregisterJavaScriptProxy(const char\* webTag, const char\* objName)](#oh_nativearkweb_unregisterjavascriptproxy) | - | Deletes a registered object and its callback functions, used to clean up JavaScript injection objects that are no longer needed. Typical use cases: cleaning up injected objects when a page is destroyed, removing corresponding native interfaces when a function module is unloaded, and preventing memory leaks. |
| [void OH_NativeArkWeb_SetJavaScriptProxyValidCallback(const char\* webTag, NativeArkWeb_OnValidCallback callback)](#oh_nativearkweb_setjavascriptproxyvalidcallback) | - | Sets the callback invoked when an object can be registered. Used when specific logic needs to be executed after a JavaScript proxy object is successfully registered, for example, notifying the page or logging after successful registration. |
| [NativeArkWeb_OnValidCallback OH_NativeArkWeb_GetJavaScriptProxyValidCallback(const char\* webTag)](#oh_nativearkweb_getjavascriptproxyvalidcallback) | - | Obtains the callback used when a registered object is valid. |
| [void OH_NativeArkWeb_SetDestroyCallback(const char\* webTag, NativeArkWeb_OnDestroyCallback callback)](#oh_nativearkweb_setdestroycallback) | - | Sets the callback invoked when the **Web** component is destroyed. Typical use cases: releasing resources, cleaning up states, or performing finalization operations when the **Web** component is destroyed, for example, releasing JavaScript proxy objects, canceling network requests, or closing file handles. |
| [NativeArkWeb_OnDestroyCallback OH_NativeArkWeb_GetDestroyCallback(const char\* webTag)](#oh_nativearkweb_getdestroycallback) | - | Obtains the registered callback invoked when the **Web** component is destroyed. |
| [ArkWeb_ErrorCode OH_NativeArkWeb_LoadData(const char\* webTag, const char\* data, const char\* mimeType, const char\* encoding, const char\* baseUrl, const char\* historyUrl)](#oh_nativearkweb_loaddata) | - | Loads data or a URL. This function must be called in the main thread. Typical use cases: loading page content from the network or local files, dynamically generating and displaying HTML content, implementing offline page display, and custom page rendering. |
| [void OH_NativeArkWeb_RegisterAsyncThreadJavaScriptProxy(const char\* webTag, const ArkWeb_ProxyObjectWithResult\* proxyObject, const char\* permission)](#oh_nativearkweb_registerasyncthreadjavascriptproxy) | - | Registers a JavaScript object that contains callback methods with return values. The object is injected into all frames of the current page, including all iframes, and can be accessed by the name specified in ArkWeb_ProxyObjectWithResult. The object takes effect in JavaScript only after the next page load or reload. These methods are executed in the worker thread of ArkWeb. Typical use cases: processing JavaScript calls and returning results in the worker thread, for example, performing time-consuming computations, asynchronous task processing, and complex business logic processing, to avoid blocking the main thread. |
| [ArkWeb_BlanklessErrorCode OH_NativeArkWeb_SetBlanklessLoadingWithKey(const char\* webTag, const char\* key, bool isStarted)](#oh_nativearkweb_setblanklessloadingwithkey) | - | Sets whether blankless loading is enabled. This API must be used together with OH_NativeArkWeb_GetBlanklessInfoWithKey.<br> > **NOTE**<br>> > - This API must be called after the page loading API is triggered. Other constraints are the same as those of > [OH_NativeArkWeb_GetBlanklessInfoWithKey](capi-native-interface-arkweb-h.md#oh_nativearkweb_getblanklessinfowithkey). > - The page must be loaded in the component that calls this set of APIs. > - When the similarity is low, the system will deem the scene change too abrupt and frame insertion will fail. |
| [void OH_NativeArkWeb_ClearBlanklessLoadingCache(const char\* key[], uint32_t size)](#oh_nativearkweb_clearblanklessloadingcache) | - | Clears the blankless loading cache of the page with a specified key value. <br>In an applet or web application, when the content changes significantly during page loading, an obvious scene change may occur. If you are concerned about this change, you can use this API to clear the page cache. |
| [ArkWeb_BlanklessInfo OH_NativeArkWeb_GetBlanklessInfoWithKey(const char\* webTag, const char\* key)](#oh_nativearkweb_getblanklessinfowithkey) | - | Obtains the first screen loading prediction information, and starts to generate the loading transition frame. The application determines whether to enable blankless loading based on the information. For details, see [ArkWeb_BlanklessInfo](capi-web-arkweb-blanklessinfo.md) . This API must be used together with the [OH_NativeArkWeb_SetBlanklessLoadingWithKey](capi-native-interface-arkweb-h.md#oh_nativearkweb_setblanklessloadingwithkey) API and must be called before the page loading API is triggered and after **WebViewController** is bound to the **Web** component.<br> > **NOTE**<br>> > - The default size of the persistent cache capacity is 30 MB (about 30 pages). You can set the cache capacity by > calling [OH_NativeArkWeb_SetBlanklessLoadingCacheCapacity](capi-native-interface-arkweb-h.md#oh_nativearkweb_setblanklessloadingcachecapacity). For details, see the description of this API. > When the maximum capacity is exceeded, the cache is updated based on the Least Recently Used (LRU) mechanism. The > persistent cache data that has been stored for more than seven days is automatically cleared. After the cache is > cleared, the optimization effect appears when the page is loaded for the third time. > - If the value of **similarity** in [ArkWeb_BlanklessInfo](capi-web-arkweb-blanklessinfo.md) is extremely low, check whether the key value is > correctly passed. > - After this API is called, page loading snapshot detection and transition frame generation calculation are enabled > , which generates certain resource overhead. > - Blankless loading consumes resources, which depends on the resolution of the **Web** component. It is assumed > that a width and a height of the resolution are respectively **w** and **h**. When a page is opened, the peak > memory usage increases by about **12×w×h** B. After the page is opened, the memory is reclaimed, which does not > affect the stable memory usage. When the size of the solid-state application cache is increased, the increased > cache of each page is about **w×h/10** B and the cache is located in the application cache. |
| [uint32_t OH_NativeArkWeb_SetBlanklessLoadingCacheCapacity(uint32_t capacity)](#oh_nativearkweb_setblanklessloadingcachecapacity) | - | Sets the persistent cache capacity for the blankless loading solution and returns the actual effective value. The default cache capacity is 30 MB, and the maximum value is 100 MB. When the actual cache exceeds the capacity, infrequently used transition frames are evicted for cleanup. Typical use cases: adjusting the cache size based on the app memory usage, optimizing storage space usage, and balancing the blankless effect with system resource consumption. |
| [ArkWeb_ErrorCode OH_ArkWebCookieManager_SaveCookieSync()](#oh_arkwebcookiemanager_savecookiesync) | - | Persists all cookies currently accessible through the CookieManager API to the disk. If this API is used in a non-UI thread, you need to initialize the CookieManager API using [OH_ArkWeb_GetNativeAPI](capi-arkweb-interface-h.md#oh_arkweb_getnativeapi) first. Typical use cases: saving cookie states when the app exits or at specific times, for example, saving user login states, app configuration information, and session data, to ensure that the previous state can be restored after the app restarts. |
| [void OH_ArkWebCookieManager_SaveCookieAsync(OH_ArkWeb_OnCookieSaveCallback callback)](#oh_arkwebcookiemanager_savecookieasync) | - | Persists all cookies currently accessible through the CookieManager API to the disk. If this API is used in a non-UI thread, you need to initialize the CookieManager API using [OH_ArkWeb_GetNativeAPI](capi-arkweb-interface-h.md#oh_arkweb_getnativeapi) first. Without initializing the CookieManager API, this API is automatically executed on the UI thread. Typical use cases: asynchronously saving cookie states, for example, saving cookies asynchronously after page loading is complete or after a user operation, to avoid blocking the main thread. |
| [void OH_NativeArkWeb_SetActiveWebEngineVersion(ArkWebEngineVersion webEngineVersion)](#oh_nativearkweb_setactivewebengineversion) | - | Sets the ArkWeb kernel version. If the system does not support the specified version, the setting is invalid and the system default kernel is used (see Constraints). Used when a specific kernel version needs to be selected based on app compatibility requirements, for example, when an app depends on features of an older kernel version or needs to maintain compatibility on a newer system version, a specific legacy kernel version can be specified.<br> This API is a global static method and must be called before **initializeWebEngine** is called. If any **Web** component has been loaded, the setting of this API is invalid. |
| [ArkWebEngineVersion OH_NativeArkWeb_GetActiveWebEngineVersion()](#oh_nativearkweb_getactivewebengineversion) | - | Obtains the current ArkWeb kernel version. |
| [void OH_NativeArkWeb_LazyInitializeWebEngineInCookieManager(bool lazy)](#oh_nativearkweb_lazyinitializewebengineincookiemanager) | - | Sets whether to defer the initialization of the ArkWeb kernel. If this method is not called, the ArkWeb kernel is not deferred for initialization by default. Typical use cases: the **Web** function is not needed immediately at app startup, and you want to delay kernel initialization to save startup resources; the app only needs to use CookieManager without **Web** component rendering for the time being.<br> > **NOTE**<br>> > - This API is a global static method and must be called before using the **Web** component and initializing > the ArkWeb kernel; otherwise, the setting is invalid. > - This API applies only to APIs that initialize CookieManager when called, such as those in the > [ArkWeb_CookieManagerAPI](capi-web-arkweb-cookiemanagerapi.md) module. After this API is called, calling the applicable APIs skips the > initialization of the ArkWeb kernel when initializing CookieManager, and you need to initialize the ArkWeb > kernel later. > - Starting from API version 26.0.1, when calling this interface and setting it to true, the interface in the > [ArkWeb_CookieManagerAPI](capi-web-arkweb-cookiemanagerapi.md) module supports non-UI thread usage. |
| [bool OH_NativeArkWeb_IsActiveWebEngineEvergreen()](#oh_nativearkweb_isactivewebengineevergreen) | - | Checks whether the ArkWeb kernel used by the application is the evergreen kernel, that is, the latest kernel of the system. |
| [ArkWeb_ErrorCode OH_ArkWebCookieManager_FetchCookieSync(const char\* url, bool incognito, bool includeHttpOnly, bool includePartitionedCookies, char\*\* cookieValue)](#oh_arkwebcookiemanager_fetchcookiesync) | - | Obtains the cookies corresponding to the specified URL. If this API is used in a non-UI thread, you need to initialize the CookieManager API using [OH_ArkWeb_GetNativeAPI](capi-arkweb-interface-h.md#oh_arkweb_getnativeapi) first. |
| [void OH_ArkWebCookieManager_FetchCookieAsync(const char\* url, bool incognito, bool includeHttpOnly, bool includePartitionedCookies, OH_ArkWeb_OnCookieFetchCallback callback)](#oh_arkwebcookiemanager_fetchcookieasync) | - | Asynchronously obtains the cookies corresponding to the specified URL. Without initializing the CookieManager API, this API is automatically executed on the UI thread. |

## Enum type description

### ArkWebEngineVersion

```c
enum ArkWebEngineVersion
```

**Description**

For ArkWeb kernel versions, see Adaptation Guide for the M114 Kernel on OpenHarmony 6.0 and Adaptation Guide for the M132 Kernel on OpenHarmony 7.0.

<!--Device-enum ArkWebEngineVersion--><!--Device-enum ArkWebEngineVersion-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 20

| Enum item | Description |
| -- | -- |
| SYSTEM_DEFAULT = 0 | System default kernel (see Constraints). The default kernel is M132 for OpenHarmony 6.0 and M144 for OpenHarmony 7.0.<br>**Since**: 20<br><!--Device-SYSTEM_DEFAULT = 0--><!--Device-SYSTEM_DEFAULT = 0-End--> |
| ARKWEB_M114 = 1 | Legacy kernel of OpenHarmony 6.0. Developers can select this legacy kernel. If this kernel does not exist on the system version, the setting does not take effect and the system default kernel is used.<br>**Since**: 20<br><!--Device-ARKWEB_M114 = 1--><!--Device-ARKWEB_M114 = 1-End--> |
| ARKWEB_M132 = 2 | Evergreen kernel of OpenHarmony 6.0 (legacy kernel of OpenHarmony 7.0). M132 is the default kernel of OpenHarmony 6.0. If this kernel does not exist on the system version, the setting does not take effect and the system default kernel is used.<br>**Since**: 20<br><!--Device-ARKWEB_M132 = 2--><!--Device-ARKWEB_M132 = 2-End--> |
| ARKWEB_M144 = 3 | Evergreen kernel of OpenHarmony 7.0. M144 is the default kernel of OpenHarmony 7.0. If this kernel does not exist on the system version, the setting does not take effect and the system default kernel is used.<br>**Since**: 26.0.0<br><!--Device-ARKWEB_M144 = 3--><!--Device-ARKWEB_M144 = 3-End--> |
| ARKWEB_EVERGREEN = 99999 | Latest kernel of the system (evergreen kernel). Developers can select to use the latest kernel on each system version.<br>**Since**: 23<br><!--Device-ARKWEB_EVERGREEN = 99999--><!--Device-ARKWEB_EVERGREEN = 99999-End--> |


## Function description

### NativeArkWeb_OnJavaScriptCallback()

```c
typedef void (*NativeArkWeb_OnJavaScriptCallback)(const char*)
```

**Description**

Called to return the result after the JavaScript code is executed.

<!--Device-typedef void (*NativeArkWeb_OnJavaScriptCallback)(const char*)--><!--Device-typedef void (*NativeArkWeb_OnJavaScriptCallback)(const char*)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 11

### NativeArkWeb_OnJavaScriptProxyCallback()

```c
typedef char* (*NativeArkWeb_OnJavaScriptProxyCallback)(const char** argv, int32_t argc)
```

**Description**

Called when a JavaScript proxy is registered.

<!--Device-typedef char* (*NativeArkWeb_OnJavaScriptProxyCallback)(const char** argv, int32_t argc)--><!--Device-typedef char* (*NativeArkWeb_OnJavaScriptProxyCallback)(const char** argv, int32_t argc)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 11

### NativeArkWeb_OnValidCallback()

```c
typedef void (*NativeArkWeb_OnValidCallback)(const char*)
```

**Description**

Called when a **Web** component is valid.

<!--Device-typedef void (*NativeArkWeb_OnValidCallback)(const char*)--><!--Device-typedef void (*NativeArkWeb_OnValidCallback)(const char*)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 11

### NativeArkWeb_OnDestroyCallback()

```c
typedef void (*NativeArkWeb_OnDestroyCallback)(const char*)
```

**Description**

Called when a **Web** component is destroyed.

<!--Device-typedef void (*NativeArkWeb_OnDestroyCallback)(const char*)--><!--Device-typedef void (*NativeArkWeb_OnDestroyCallback)(const char*)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 11

### OH_ArkWeb_OnCookieSaveCallback()

```c
typedef void (*OH_ArkWeb_OnCookieSaveCallback)(ArkWeb_ErrorCode errorCode)
```

**Description**

Called when a cookie is saved.

<!--Device-typedef void (*OH_ArkWeb_OnCookieSaveCallback)(ArkWeb_ErrorCode errorCode)--><!--Device-typedef void (*OH_ArkWeb_OnCookieSaveCallback)(ArkWeb_ErrorCode errorCode)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkWeb_ErrorCode](capi-arkweb-error-code-h.md#arkweb_errorcode) errorCode | [ARKWEB_SUCCESS](capi-arkweb-error-code-h.md#arkweb_errorcode): The cookie is successfully saved. <br>[ARKWEB_COOKIE_SAVE_FAILED](capi-arkweb-error-code-h.md#arkweb_errorcode): Failed to save the cookie. <br>[ARKWEB_COOKIE_MANAGER_INITIALIZE_FAILED](capi-arkweb-error-code-h.md#arkweb_errorcode): The **CookieManager** initialization failed. |

### OH_ArkWeb_OnCookieFetchCallback()

```c
typedef void (*OH_ArkWeb_OnCookieFetchCallback)(ArkWeb_ErrorCode errorCode, char* cookieValue)
```

**Description**

Defines a pointer to the callback invoked when the cookie fetch operation is complete.

<!--Device-typedef void (*OH_ArkWeb_OnCookieFetchCallback)(ArkWeb_ErrorCode errorCode, char* cookieValue)--><!--Device-typedef void (*OH_ArkWeb_OnCookieFetchCallback)(ArkWeb_ErrorCode errorCode, char* cookieValue)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkWeb_ErrorCode](capi-arkweb-error-code-h.md#arkweb_errorcode) errorCode | Error code for the cookie fetch callback. <br>[ARKWEB_SUCCESS](capi-arkweb-error-code-h.md#arkweb_errorcode): The cookie is fetched successfully. <br>[ARKWEB_INVALID_URL](capi-arkweb-error-code-h.md#arkweb_errorcode): Invalid URL. <br>[ARKWEB_LIBRARY_OPEN_FAILURE](capi-arkweb-error-code-h.md#arkweb_errorcode): Failed to open the dynamic link library. <br>[ARKWEB_LIBRARY_SYMBOL_NOT_FOUND](capi-arkweb-error-code-h.md#arkweb_errorcode): The required symbol is not found in the dynamic link library. |
| char\* cookieValue | Cookies corresponding to the URL. The function allocates memory for cookieValue, and the developer must release the string using [OH_ArkWeb_ReleaseString](capi-arkweb-scheme-handler-h.md#oh_arkweb_releasestring). |

### OH_NativeArkWeb_RunJavaScript()

```c
void OH_NativeArkWeb_RunJavaScript(const char* webTag, const char* jsCode, NativeArkWeb_OnJavaScriptCallback callback)
```

**Description**

Loads and asynchronously executes a piece of JavaScript code in the context of the current page. This function must be called in the main thread. **Use case**: Used when you need to dynamically modify page content, obtain page runtime information, or interact with page JavaScript at the native layer, for example, obtaining form data or executing custom scripts.

<!--Device-void OH_NativeArkWeb_RunJavaScript(const char* webTag, const char* jsCode, NativeArkWeb_OnJavaScriptCallback callback)--><!--Device-void OH_NativeArkWeb_RunJavaScript(const char* webTag, const char* jsCode, NativeArkWeb_OnJavaScriptCallback callback)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char\* webTag | Name of the **Web** component. |
| const char\* jsCode | A piece of JavaScript code script. |
| [NativeArkWeb_OnJavaScriptCallback](capi-native-interface-arkweb-h.md#nativearkweb_onjavascriptcallback) callback | Callback for notifying the code execution result. |

### OH_NativeArkWeb_RegisterJavaScriptProxy()

```c
void OH_NativeArkWeb_RegisterJavaScriptProxy(const char* webTag, const char* objName, const char** methodList, NativeArkWeb_OnJavaScriptProxyCallback* callback, int32_t size, bool needRefresh)
```

**Description**

Registers a list of object and function names, used to inject native objects into web pages and implement bidirectional communication between the app side and the frontend page. This is used in scenarios such as web pages calling native functions, native code controlling web page behavior, and cross-layer interaction in hybrid apps.

<!--Device-void OH_NativeArkWeb_RegisterJavaScriptProxy(const char* webTag, const char* objName, const char** methodList, NativeArkWeb_OnJavaScriptProxyCallback* callback, int32_t size, bool needRefresh)--><!--Device-void OH_NativeArkWeb_RegisterJavaScriptProxy(const char* webTag, const char* objName, const char** methodList, NativeArkWeb_OnJavaScriptProxyCallback* callback, int32_t size, bool needRefresh)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char\* webTag | Name of the **Web** component. |
| const char\* objName | Name of the registered object. |
| const char\*\* methodList | Name of the registered method list. |
| [NativeArkWeb_OnJavaScriptProxyCallback](capi-native-interface-arkweb-h.md#nativearkweb_onjavascriptproxycallback)\* callback | Registered callback. |
| int32_t size | Number of registered callbacks. |
| bool needRefresh | Whether a page need to be refreshed. The value **true** indicates that the page needs to be refreshed, and **false** indicates the opposite. |

### OH_NativeArkWeb_UnregisterJavaScriptProxy()

```c
void OH_NativeArkWeb_UnregisterJavaScriptProxy(const char* webTag, const char* objName)
```

**Description**

Deletes a registered object and its callback functions, used to clean up JavaScript injection objects that are no longer needed. Typical use cases: cleaning up injected objects when a page is destroyed, removing corresponding native interfaces when a function module is unloaded, and preventing memory leaks.

<!--Device-void OH_NativeArkWeb_UnregisterJavaScriptProxy(const char* webTag, const char* objName)--><!--Device-void OH_NativeArkWeb_UnregisterJavaScriptProxy(const char* webTag, const char* objName)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char\* webTag | Name of the **Web** component. |
| const char\* objName | Name of the registered object. |

### OH_NativeArkWeb_SetJavaScriptProxyValidCallback()

```c
void OH_NativeArkWeb_SetJavaScriptProxyValidCallback(const char* webTag, NativeArkWeb_OnValidCallback callback)
```

**Description**

Sets the callback invoked when an object can be registered. Used when specific logic needs to be executed after a JavaScript proxy object is successfully registered, for example, notifying the page or logging after successful registration.

<!--Device-void OH_NativeArkWeb_SetJavaScriptProxyValidCallback(const char* webTag, NativeArkWeb_OnValidCallback callback)--><!--Device-void OH_NativeArkWeb_SetJavaScriptProxyValidCallback(const char* webTag, NativeArkWeb_OnValidCallback callback)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char\* webTag | Name of the **Web** component. |
| [NativeArkWeb_OnValidCallback](capi-native-interface-arkweb-h.md#nativearkweb_onvalidcallback) callback | Callback used when an object is valid. |

### OH_NativeArkWeb_GetJavaScriptProxyValidCallback()

```c
NativeArkWeb_OnValidCallback OH_NativeArkWeb_GetJavaScriptProxyValidCallback(const char* webTag)
```

**Description**

Obtains the callback used when a registered object is valid.

<!--Device-NativeArkWeb_OnValidCallback OH_NativeArkWeb_GetJavaScriptProxyValidCallback(const char* webTag)--><!--Device-NativeArkWeb_OnValidCallback OH_NativeArkWeb_GetJavaScriptProxyValidCallback(const char* webTag)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char\* webTag | Name of the **Web** component. |

**Returns**:

| Type | Description |
| -- | -- |
| [NativeArkWeb_OnValidCallback](capi-native-interface-arkweb-h.md#nativearkweb_onvalidcallback) | Callback used when a registered object is valid. If no valid callback function is set for the **webTag** parameter, a null pointer is returned. |

### OH_NativeArkWeb_SetDestroyCallback()

```c
void OH_NativeArkWeb_SetDestroyCallback(const char* webTag, NativeArkWeb_OnDestroyCallback callback)
```

**Description**

Sets the callback invoked when the **Web** component is destroyed. Typical use cases: releasing resources, cleaning up states, or performing finalization operations when the **Web** component is destroyed, for example, releasing JavaScript proxy objects, canceling network requests, or closing file handles.

<!--Device-void OH_NativeArkWeb_SetDestroyCallback(const char* webTag, NativeArkWeb_OnDestroyCallback callback)--><!--Device-void OH_NativeArkWeb_SetDestroyCallback(const char* webTag, NativeArkWeb_OnDestroyCallback callback)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char\* webTag | Name of the **Web** component. |
| [NativeArkWeb_OnDestroyCallback](capi-native-interface-arkweb-h.md#nativearkweb_ondestroycallback) callback | Callback invoked when the Web component is destroyed. |

### OH_NativeArkWeb_GetDestroyCallback()

```c
NativeArkWeb_OnDestroyCallback OH_NativeArkWeb_GetDestroyCallback(const char* webTag)
```

**Description**

Obtains the registered callback invoked when the **Web** component is destroyed.

<!--Device-NativeArkWeb_OnDestroyCallback OH_NativeArkWeb_GetDestroyCallback(const char* webTag)--><!--Device-NativeArkWeb_OnDestroyCallback OH_NativeArkWeb_GetDestroyCallback(const char* webTag)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char\* webTag | Name of the **Web** component. |

**Returns**:

| Type | Description |
| -- | -- |
| [NativeArkWeb_OnDestroyCallback](capi-native-interface-arkweb-h.md#nativearkweb_ondestroycallback) | Returns the registered callback for when the Web component is destroyed. If the destroy callback specified by the **webTag** parameter is not set, a null pointer is returned. |

### OH_NativeArkWeb_LoadData()

```c
ArkWeb_ErrorCode OH_NativeArkWeb_LoadData(const char* webTag, const char* data, const char* mimeType, const char* encoding, const char* baseUrl, const char* historyUrl)
```

**Description**

Loads data or a URL. This function must be called in the main thread. Typical use cases: loading page content from the network or local files, dynamically generating and displaying HTML content, implementing offline page display, and custom page rendering.

<!--Device-ArkWeb_ErrorCode OH_NativeArkWeb_LoadData(const char* webTag, const char* data, const char* mimeType, const char* encoding, const char* baseUrl, const char* historyUrl)--><!--Device-ArkWeb_ErrorCode OH_NativeArkWeb_LoadData(const char* webTag, const char* data, const char* mimeType, const char* encoding, const char* baseUrl, const char* historyUrl)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char\* webTag | Name of the **Web** component. |
| const char\* data | String being base64 or URL encoded, which cannot be empty. |
| const char\* mimeType | Media type, such as **text/html**, which cannot be empty. |
| const char\* encoding | Encoding type, such as **UTF-8**, which cannot be empty. |
| const char\* baseUrl | Specified URL path (using the "http", "https", or "data" protocol), assigned to window.origin by the Web component. |
| const char\* historyUrl | Historical URL. If this parameter is not empty, it can be managed in historical records to implement backward and forward navigation. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkWeb_ErrorCode](capi-arkweb-error-code-h.md#arkweb_errorcode) | Error codes of OH_NativeArkWeb_LoadData. <br>[ARKWEB_SUCCESS](capi-arkweb-error-code-h.md#arkweb_errorcode): data loaded successfully. <br>[ARKWEB_INVALID_PARAM](capi-arkweb-error-code-h.md#arkweb_errorcode): a required parameter is not specified, the parameter type is incorrect, or parameter verification fails. <br>[ARKWEB_INIT_ERROR](capi-arkweb-error-code-h.md#arkweb_errorcode): initialization fails. No valid Web component is found based on the passed "webTag" . <br>[ARKWEB_LIBRARY_OPEN_FAILURE](capi-arkweb-error-code-h.md#arkweb_errorcode): failed to open the dynamic link library. Check whether the library file path is correct, whether the library file is corrupted, and whether you have sufficient access permissions. <br>[ARKWEB_LIBRARY_SYMBOL_NOT_FOUND](capi-arkweb-error-code-h.md#arkweb_errorcode): the required symbol is not found in the dynamic link library. |

### OH_NativeArkWeb_RegisterAsyncThreadJavaScriptProxy()

```c
void OH_NativeArkWeb_RegisterAsyncThreadJavaScriptProxy(const char* webTag, const ArkWeb_ProxyObjectWithResult* proxyObject, const char* permission)
```

**Description**

Registers a JavaScript object that contains callback methods with return values. The object is injected into all frames of the current page, including all iframes, and can be accessed by the name specified in ArkWeb_ProxyObjectWithResult. The object takes effect in JavaScript only after the next page load or reload. These methods are executed in the worker thread of ArkWeb. Typical use cases: processing JavaScript calls and returning results in the worker thread, for example, performing time-consuming computations, asynchronous task processing, and complex business logic processing, to avoid blocking the main thread.

<!--Device-void OH_NativeArkWeb_RegisterAsyncThreadJavaScriptProxy(const char* webTag, const ArkWeb_ProxyObjectWithResult* proxyObject, const char* permission)--><!--Device-void OH_NativeArkWeb_RegisterAsyncThreadJavaScriptProxy(const char* webTag, const ArkWeb_ProxyObjectWithResult* proxyObject, const char* permission)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char\* webTag | Name of the **Web** component. |
| [const ArkWeb_ProxyObjectWithResult](capi-web-arkweb-proxyobjectwithresult.md)\* proxyObject | Object to be registered. |
| const char\* permission | A JSON string used to configure the object and method levels of the JSBridge permission. This value is empty by default. |

### OH_NativeArkWeb_SetBlanklessLoadingWithKey()

```c
ArkWeb_BlanklessErrorCode OH_NativeArkWeb_SetBlanklessLoadingWithKey(const char* webTag, const char* key, bool isStarted)
```

**Description**

Sets whether blankless loading is enabled. This API must be used together with OH_NativeArkWeb_GetBlanklessInfoWithKey.<br>

> **NOTE**
>
> - This API must be called after the page loading API is triggered. Other constraints are the same as those of
> [OH_NativeArkWeb_GetBlanklessInfoWithKey](capi-native-interface-arkweb-h.md#oh_nativearkweb_getblanklessinfowithkey).
> - The page must be loaded in the component that calls this set of APIs.
> - When the similarity is low, the system will deem the scene change too abrupt and frame insertion will fail.

<!--Device-ArkWeb_BlanklessErrorCode OH_NativeArkWeb_SetBlanklessLoadingWithKey(const char* webTag, const char* key, bool isStarted)--><!--Device-ArkWeb_BlanklessErrorCode OH_NativeArkWeb_SetBlanklessLoadingWithKey(const char* webTag, const char* key, bool isStarted)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Required permission**: ohos.permission.INTERNET and ohos.permission.GET_NETWORK_INFO

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char\* webTag | Name of the **Web** component. |
| const char\* key | Unique key that identifies this page. It must be the same as the key value of the [OH_NativeArkWeb_GetBlanklessInfoWithKey](capi-native-interface-arkweb-h.md#oh_nativearkweb_getblanklessinfowithkey) API. <br>Valid value range: non-empty, with a maximum length of 2048 characters. <br>Behavior for invalid values: returns the error code [ArkWeb_BlanklessErrorCode](capi-arkweb-error-code-h.md#arkweb_blanklesserrorcode), and frame insertion does not take effect. |
| bool isStarted | Whether to enable frame insertion. The value **true** means to enable frame insertion. Select this option when the first screen of the page has high similarity and the blank screen time needs to be reduced to improve the loading experience. The value **false** means to disable frame insertion. Select this option when the page transition is too large, resulting in low similarity, or when the loading experience does not need to be optimized. <br>Default value: **false**. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkWeb_BlanklessErrorCode](capi-arkweb-error-code-h.md#arkweb_blanklesserrorcode) | Enumerates the error codes. For details, see [ArkWeb_BlanklessErrorCode](capi-arkweb-error-code-h.md#arkweb_blanklesserrorcode). |

### OH_NativeArkWeb_ClearBlanklessLoadingCache()

```c
void OH_NativeArkWeb_ClearBlanklessLoadingCache(const char* key[], uint32_t size)
```

**Description**

Clears the blankless loading cache of the page with a specified key value. <br>In an applet or web application, when the content changes significantly during page loading, an obvious scene change may occur. If you are concerned about this change, you can use this API to clear the page cache.

<!--Device-void OH_NativeArkWeb_ClearBlanklessLoadingCache(const char* key[], uint32_t size)--><!--Device-void OH_NativeArkWeb_ClearBlanklessLoadingCache(const char* key[], uint32_t size)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char\* key[] | The list of key values of pages cached in the blankless loading solution. These key values are specified in OH_NativeArkWeb_GetBlanklessInfoWithKey.<br>     The default value is the list of key values of all pages cached in the blankless loading solution.<br>     The key length cannot exceed 2048 characters, and the number of keys must be less than or equal to 100. The URL is the same as that input to the Web component during page loading.<br>     When the key length exceeds 2048 characters, the key does not take effect. When the number of keys exceeds 100, the first 100 keys are used. If this parameter is set to NULL, the default value is used. |
| uint32_t size | Size of the keys array. <br>Valid value range: 0 to 100. If the value exceeds 100, the first 100 keys in the array are used. <br>Behavior for invalid values: if the value is greater than 100, the first 100 keys are used. |

### OH_NativeArkWeb_GetBlanklessInfoWithKey()

```c
ArkWeb_BlanklessInfo OH_NativeArkWeb_GetBlanklessInfoWithKey(const char* webTag, const char* key)
```

**Description**

Obtains the first screen loading prediction information, and starts to generate the loading transition frame. The application determines whether to enable blankless loading based on the information. For details, see [ArkWeb_BlanklessInfo](capi-web-arkweb-blanklessinfo.md) . This API must be used together with the [OH_NativeArkWeb_SetBlanklessLoadingWithKey](capi-native-interface-arkweb-h.md#oh_nativearkweb_setblanklessloadingwithkey) API and must be called before the page loading API is triggered and after **WebViewController** is bound to the **Web** component.<br>

> **NOTE**
>
> - The default size of the persistent cache capacity is 30 MB (about 30 pages). You can set the cache capacity by
> calling [OH_NativeArkWeb_SetBlanklessLoadingCacheCapacity](capi-native-interface-arkweb-h.md#oh_nativearkweb_setblanklessloadingcachecapacity). For details, see the description of this API.
> When the maximum capacity is exceeded, the cache is updated based on the Least Recently Used (LRU) mechanism. The
> persistent cache data that has been stored for more than seven days is automatically cleared. After the cache is
> cleared, the optimization effect appears when the page is loaded for the third time.
> - If the value of **similarity** in [ArkWeb_BlanklessInfo](capi-web-arkweb-blanklessinfo.md) is extremely low, check whether the key value is
> correctly passed.
> - After this API is called, page loading snapshot detection and transition frame generation calculation are enabled
> , which generates certain resource overhead.
> - Blankless loading consumes resources, which depends on the resolution of the **Web** component. It is assumed
> that a width and a height of the resolution are respectively **w** and **h**. When a page is opened, the peak
> memory usage increases by about **12×w×h** B. After the page is opened, the memory is reclaimed, which does not
> affect the stable memory usage. When the size of the solid-state application cache is increased, the increased
> cache of each page is about **w×h/10** B and the cache is located in the application cache.

<!--Device-ArkWeb_BlanklessInfo OH_NativeArkWeb_GetBlanklessInfoWithKey(const char* webTag, const char* key)--><!--Device-ArkWeb_BlanklessInfo OH_NativeArkWeb_GetBlanklessInfoWithKey(const char* webTag, const char* key)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Required permission**: ohos.permission.INTERNET and ohos.permission.GET_NETWORK_INFO

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char\* webTag | Name of the **Web** component. |
| const char\* key | Key value that uniquely identifies the page. The value cannot be empty and can contain a maximum of 2048 characters. Invalid values do not take effect. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkWeb_BlanklessInfo](capi-web-arkweb-blanklessinfo.md) | Prediction information about blankless loading, including the first screen similarity and first screen loading duration. The application determines whether to enable blankless loading based on the prediction information. |

### OH_NativeArkWeb_SetBlanklessLoadingCacheCapacity()

```c
uint32_t OH_NativeArkWeb_SetBlanklessLoadingCacheCapacity(uint32_t capacity)
```

**Description**

Sets the persistent cache capacity for the blankless loading solution and returns the actual effective value. The default cache capacity is 30 MB, and the maximum value is 100 MB. When the actual cache exceeds the capacity, infrequently used transition frames are evicted for cleanup. Typical use cases: adjusting the cache size based on the app memory usage, optimizing storage space usage, and balancing the blankless effect with system resource consumption.

<!--Device-uint32_t OH_NativeArkWeb_SetBlanklessLoadingCacheCapacity(uint32_t capacity)--><!--Device-uint32_t OH_NativeArkWeb_SetBlanklessLoadingCacheCapacity(uint32_t capacity)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t capacity | Sets the persistent cache capacity, in MB. The maximum value cannot exceed 100 MB. <br>Default value: 30 MB. <br>Valid range: 0 to 100. When set to 0, there is no cache space and the feature is globally disabled. <br>Invalid value handling: When the value is greater than 100, the effective value is 100. |

**Returns**:

| Type | Description |
| -- | -- |
| uint32_t | Effective capacity value, in MB, ranging from 0 to 100. <br>If the value is greater than 100, the effective value is 100. |

### OH_ArkWebCookieManager_SaveCookieSync()

```c
ArkWeb_ErrorCode OH_ArkWebCookieManager_SaveCookieSync()
```

**Description**

Persists all cookies currently accessible through the CookieManager API to the disk. If this API is used in a non-UI thread, you need to initialize the CookieManager API using [OH_ArkWeb_GetNativeAPI](capi-arkweb-interface-h.md#oh_arkweb_getnativeapi) first. Typical use cases: saving cookie states when the app exits or at specific times, for example, saving user login states, app configuration information, and session data, to ensure that the previous state can be restored after the app restarts.

<!--Device-ArkWeb_ErrorCode OH_ArkWebCookieManager_SaveCookieSync()--><!--Device-ArkWeb_ErrorCode OH_ArkWebCookieManager_SaveCookieSync()-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 20

**Returns**:

| Type | Description |
| -- | -- |
| [ArkWeb_ErrorCode](capi-arkweb-error-code-h.md#arkweb_errorcode) | Error codes of OH_ArkWebCookieManager_SaveCookieSync. Check whether the disk space is sufficient, whether write permission is available, and whether the cookie data format is correct. <br>[ARKWEB_SUCCESS](capi-arkweb-error-code-h.md#arkweb_errorcode): the cookie is saved successfully. <br>[ARKWEB_COOKIE_SAVE_FAILED](capi-arkweb-error-code-h.md#arkweb_errorcode): failed to save the cookie. <br>[ARKWEB_COOKIE_MANAGER_INITIALIZE_FAILED](capi-arkweb-error-code-h.md#arkweb_errorcode): failed to initialize CookieManager. <br>[ARKWEB_COOKIE_MANAGER_NOT_INITIALIZED](capi-arkweb-error-code-h.md#arkweb_errorcode): on a non-UI thread, calling this API without initializing the CookieManager API is not allowed. Use [OH_ArkWeb_GetNativeAPI](capi-arkweb-interface-h.md#oh_arkweb_getnativeapi) to initialize the CookieManager API first. |

### OH_ArkWebCookieManager_SaveCookieAsync()

```c
void OH_ArkWebCookieManager_SaveCookieAsync(OH_ArkWeb_OnCookieSaveCallback callback)
```

**Description**

Persists all cookies currently accessible through the CookieManager API to the disk. If this API is used in a non-UI thread, you need to initialize the CookieManager API using [OH_ArkWeb_GetNativeAPI](capi-arkweb-interface-h.md#oh_arkweb_getnativeapi) first. Without initializing the CookieManager API, this API is automatically executed on the UI thread. Typical use cases: asynchronously saving cookie states, for example, saving cookies asynchronously after page loading is complete or after a user operation, to avoid blocking the main thread.

<!--Device-void OH_ArkWebCookieManager_SaveCookieAsync(OH_ArkWeb_OnCookieSaveCallback callback)--><!--Device-void OH_ArkWebCookieManager_SaveCookieAsync(OH_ArkWeb_OnCookieSaveCallback callback)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkWeb_OnCookieSaveCallback](capi-native-interface-arkweb-h.md#oh_arkweb_oncookiesavecallback) callback | Callback invoked after the cookie is saved successfully or fails. When a callback is passed in, the operation result is received asynchronously using the callback, which is suitable for scenarios requiring asynchronous notification of the save result. When no callback is passed in, the behavior may vary depending on the specific implementation. |

### OH_NativeArkWeb_SetActiveWebEngineVersion()

```c
void OH_NativeArkWeb_SetActiveWebEngineVersion(ArkWebEngineVersion webEngineVersion)
```

**Description**

Sets the ArkWeb kernel version. If the system does not support the specified version, the setting is invalid and the system default kernel is used (see Constraints). Used when a specific kernel version needs to be selected based on app compatibility requirements, for example, when an app depends on features of an older kernel version or needs to maintain compatibility on a newer system version, a specific legacy kernel version can be specified.<br> This API is a global static method and must be called before **initializeWebEngine** is called. If any **Web** component has been loaded, the setting of this API is invalid.

<!--Device-void OH_NativeArkWeb_SetActiveWebEngineVersion(ArkWebEngineVersion webEngineVersion)--><!--Device-void OH_NativeArkWeb_SetActiveWebEngineVersion(ArkWebEngineVersion webEngineVersion)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkWebEngineVersion](capi-native-interface-arkweb-h.md#arkwebengineversion) webEngineVersion | - ArkWeb kernel version. For details, see [ArkWebEngineVersion](capi-native-interface-arkweb-h.md#arkwebengineversion). |

### OH_NativeArkWeb_GetActiveWebEngineVersion()

```c
ArkWebEngineVersion OH_NativeArkWeb_GetActiveWebEngineVersion()
```

**Description**

Obtains the current ArkWeb kernel version.

<!--Device-ArkWebEngineVersion OH_NativeArkWeb_GetActiveWebEngineVersion()--><!--Device-ArkWebEngineVersion OH_NativeArkWeb_GetActiveWebEngineVersion()-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 20

**Returns**:

| Type | Description |
| -- | -- |
| [ArkWebEngineVersion](capi-native-interface-arkweb-h.md#arkwebengineversion) | The current ArkWeb kernel version defined by [ArkWebEngineVersion](capi-native-interface-arkweb-h.md#arkwebengineversion). |

### OH_NativeArkWeb_LazyInitializeWebEngineInCookieManager()

```c
void OH_NativeArkWeb_LazyInitializeWebEngineInCookieManager(bool lazy)
```

**Description**

Sets whether to defer the initialization of the ArkWeb kernel. If this method is not called, the ArkWeb kernel is not deferred for initialization by default. Typical use cases: the **Web** function is not needed immediately at app startup, and you want to delay kernel initialization to save startup resources; the app only needs to use CookieManager without **Web** component rendering for the time being.<br>

> **NOTE**
>
> - This API is a global static method and must be called before using the **Web** component and initializing
> the ArkWeb kernel; otherwise, the setting is invalid.
> - This API applies only to APIs that initialize CookieManager when called, such as those in the
> [ArkWeb_CookieManagerAPI](capi-web-arkweb-cookiemanagerapi.md) module. After this API is called, calling the applicable APIs skips the
> initialization of the ArkWeb kernel when initializing CookieManager, and you need to initialize the ArkWeb
> kernel later.
> - Starting from API version 26.0.1, when calling this interface and setting it to true, the interface in the
> [ArkWeb_CookieManagerAPI](capi-web-arkweb-cookiemanagerapi.md) module supports non-UI thread usage.

<!--Device-void OH_NativeArkWeb_LazyInitializeWebEngineInCookieManager(bool lazy)--><!--Device-void OH_NativeArkWeb_LazyInitializeWebEngineInCookieManager(bool lazy)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| bool lazy | [in] - Controls whether to delay the initialization of the web engine. |

### OH_NativeArkWeb_IsActiveWebEngineEvergreen()

```c
bool OH_NativeArkWeb_IsActiveWebEngineEvergreen()
```

**Description**

Checks whether the ArkWeb kernel used by the application is the evergreen kernel, that is, the latest kernel of the system.

<!--Device-bool OH_NativeArkWeb_IsActiveWebEngineEvergreen()--><!--Device-bool OH_NativeArkWeb_IsActiveWebEngineEvergreen()-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 23

**Returns**:

| Type | Description |
| -- | -- |
| bool | Whether the kernel used by the current app is the Evergreen kernel. The value **true** indicates it is the Evergreen kernel, and **false** indicates it is not. |

### OH_ArkWebCookieManager_FetchCookieSync()

```c
ArkWeb_ErrorCode OH_ArkWebCookieManager_FetchCookieSync(const char* url, bool incognito, bool includeHttpOnly, bool includePartitionedCookies, char** cookieValue)
```

**Description**

Obtains the cookies corresponding to the specified URL. If this API is used in a non-UI thread, you need to initialize the CookieManager API using [OH_ArkWeb_GetNativeAPI](capi-arkweb-interface-h.md#oh_arkweb_getnativeapi) first.

<!--Device-ArkWeb_ErrorCode OH_ArkWebCookieManager_FetchCookieSync(const char* url, bool incognito, bool includeHttpOnly, bool includePartitionedCookies, char** cookieValue)--><!--Device-ArkWeb_ErrorCode OH_ArkWebCookieManager_FetchCookieSync(const char* url, bool incognito, bool includeHttpOnly, bool includePartitionedCookies, char** cookieValue)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char\* url | URL to which the cookies belong. It is recommended to provide the complete URL. |
| bool incognito | Whether to obtain the in-memory cookies of the webview in incognito mode. The value **true**<br>indicates obtaining cookies in incognito mode, and **false** indicates obtaining cookies in non-incognito mode. |
| bool includeHttpOnly | Whether to include cookies marked with the HTTP-Only attribute in cookieValue. The value **true** indicates that they are included, and **false** indicates that they are not. |
| bool includePartitionedCookies | Whether to include first-party partitioned cookies in cookieValue. The value **true** indicates that they are included, and **false** indicates that they are not. |
| char\*\* cookieValue | Cookie value corresponding to the URL. The function allocates memory for cookieValue, and the developer must release the string using [OH_ArkWeb_ReleaseString](capi-arkweb-scheme-handler-h.md#oh_arkweb_releasestring). |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkWeb_ErrorCode](capi-arkweb-error-code-h.md#arkweb_errorcode) | Result code. <br>[ARKWEB_SUCCESS](capi-arkweb-error-code-h.md#arkweb_errorcode): The cookie is obtained successfully. <br>[ARKWEB_INVALID_URL](capi-arkweb-error-code-h.md#arkweb_errorcode): Invalid URL. <br>[ARKWEB_INVALID_PARAM](capi-arkweb-error-code-h.md#arkweb_errorcode): Invalid parameter. <br>[ARKWEB_COOKIE_MANAGER_NOT_INITIALIZED](capi-arkweb-error-code-h.md#arkweb_errorcode): In a non-UI thread, calling this API without initializing the CookieManager API is not allowed. Initialize the CookieManager API using OH_ArkWeb_GetNativeAPI first. <br>[ARKWEB_LIBRARY_OPEN_FAILURE](capi-arkweb-error-code-h.md#arkweb_errorcode): Failed to open the dynamic link library. <br>[ARKWEB_LIBRARY_SYMBOL_NOT_FOUND](capi-arkweb-error-code-h.md#arkweb_errorcode): The required symbol is not found in the dynamic link library. |

### OH_ArkWebCookieManager_FetchCookieAsync()

```c
void OH_ArkWebCookieManager_FetchCookieAsync(const char* url, bool incognito, bool includeHttpOnly, bool includePartitionedCookies, OH_ArkWeb_OnCookieFetchCallback callback)
```

**Description**

Asynchronously obtains the cookies corresponding to the specified URL. Without initializing the CookieManager API, this API is automatically executed on the UI thread.

<!--Device-void OH_ArkWebCookieManager_FetchCookieAsync(const char* url, bool incognito, bool includeHttpOnly, bool includePartitionedCookies, OH_ArkWeb_OnCookieFetchCallback callback)--><!--Device-void OH_ArkWebCookieManager_FetchCookieAsync(const char* url, bool incognito, bool includeHttpOnly, bool includePartitionedCookies, OH_ArkWeb_OnCookieFetchCallback callback)-End-->

**System capability**: SystemCapability.Web.Webview.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char\* url | URL to which the cookies belong. It is recommended to provide the complete URL. |
| bool incognito | Whether to obtain the in-memory cookies of the webview in incognito mode. The value **true**<br>indicates obtaining cookies in incognito mode, and **false** indicates obtaining cookies in non-incognito mode. |
| bool includeHttpOnly | Whether to include cookies marked with the HTTP-Only attribute in cookieValue. The value **true** indicates that they are included, and **false** indicates that they are not. |
| bool includePartitionedCookies | Whether to include first-party partitioned cookies in cookieValue. The value **true** indicates that they are included, and **false** indicates that they are not. |
| [OH_ArkWeb_OnCookieFetchCallback](capi-native-interface-arkweb-h.md#oh_arkweb_oncookiefetchcallback) callback | Callback invoked after the cookies are obtained. |


