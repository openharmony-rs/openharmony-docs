# ui_info_collection.h

## Overview

Declares the APIs used by in-app intelligent agents and UI automation to observe UI interaction events and hit nodes.<br> Status-returning functions report errors through ArkUI_ErrorCode. Asynchronous execution results are reported through the documented completion callback. errno is not an error-reporting channel for these APIs; its value after a call is unspecified and must not be used to determine success or failure.

**File to Include**: <arkui/ui_info_collection.h>

**Library**: libace_ndk.z.so

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Related module**: [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_ArkUI_NativeModule_UIAgentTreeRequest](capi-arkui-nativemodule-oh-arkui-nativemodule-uiagenttreerequest.md) | OH_ArkUI_NativeModule_UIAgentTreeRequest | Declare a UI tree collection request structure. |
| [OH_ArkUI_NativeModule_UIContentChangeEvent](capi-arkui-nativemodule-oh-arkui-nativemodule-uicontentchangeevent.md) | OH_ArkUI_NativeModule_UIContentChangeEvent | Declare the ArkUI content change event structure. |
| [OH_ArkUI_NativeModule_ImageCollection](capi-arkui-nativemodule-oh-arkui-nativemodule-imagecollection.md) | OH_ArkUI_NativeModule_ImageCollection | Declares the ArkUI image acquisition result structure. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_ArkUI_NativeModule_UIInfoCollection_InteractionEventType](#oh_arkui_nativemodule_uiinfocollection_interactioneventtype) | OH_ArkUI_NativeModule_UIInfoCollection_InteractionEventType | Defines the types of UI interaction events that can be listened for.<br> Each enumerated value is a bit flag used to construct **eventMask** passed to [OH_ArkUI_NativeModule_UIInfoCollectionRegisterInteractionObserver](capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiinfocollectionregisterinteractionobserver). |
| [OH_ArkUI_NativeModule_UIAgentTreeType](#oh_arkui_nativemodule_uiagenttreetype) | OH_ArkUI_NativeModule_UIAgentTreeType | Enumeration of the collection type of the UI tree. |
| [OH_ArkUI_NativeModule_UIContentChangeEventCategory](#oh_arkui_nativemodule_uicontentchangeeventcategory) | OH_ArkUI_NativeModule_UIContentChangeEventCategory | UI Content Change Event Type Enumeration |
| [OH_ArkUI_NativeModule_UIContentChangeIgnoreType](#oh_arkui_nativemodule_uicontentchangeignoretype) | OH_ArkUI_NativeModule_UIContentChangeIgnoreType | UI Content Change Event Ignore Enumeration |
| [OH_ArkUI_NativeModule_UIContentChangeEventType](#oh_arkui_nativemodule_uicontentchangeeventtype) | OH_ArkUI_NativeModule_UIContentChangeEventType | Enumerates ArkUI state change event types. |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef void (\*OH_ArkUI_NativeModule_UIInfoCollectionInteractionJsonCallback)(const OH_ArkUI_NativeModule_UIJsonWrapper \*json, void \*userData)](#oh_arkui_nativemodule_uiinfocollectioninteractionjsoncallback) | OH_ArkUI_NativeModule_UIInfoCollectionInteractionJsonCallback | Defines the callback type for receiving perceived interaction events.<br> The callback receives event data through the borrowed [OH_ArkUI_NativeModule_UIJsonWrapper](capi-arkui-nativemodule-oh-arkui-nativemodule-uijsonwrapper.md) object without obtaining the ownership of the object. The object is valid only during the callback execution. The callback must not retain or destroy the object. All position coordinates in the event data are relative to the screen (display), in physical pixels (px). The top layer of the event data always contains the **schemaVersion** field. The top layer structure is { "schemaVersion": 1, "type": "<event type>", ... }.<br> The following table lists the fields corresponding to each event type. - Tap gesture or tap event: **id**, **point**, **count**, and **fingers**. - Long press gesture: **id**, **point**, **actualDuration** (in milliseconds), and **action** (**"end"**). - Pan gesture: **id**, **point**, **direction**, and **action** (**"start"*\| **"end"*\| **"cancel"**). - Pinch gesture: **id**, **point** (an array consisting of [x, y]), **fingers**, and **action** (**"start"*\| **"end"*\| **"cancel"**). The **scale** field is included only when **action** is set to **"end"**. - Rotation gesture: **id**, **point** (an array consisting of [x, y]), **fingers**, and **action** (**"start"*\| **"end"*\| **"cancel"**). The **angle** field is included only when **action** is set to **"end"**. The unit is degree. - Swipe gesture: **id**, **downPoint** (an array consisting of [x, y]), **upPoint** (an array consisting of [x, y]), **direction**, **speed**, and **actualSpeed**. - Drag event: **action**(**"start"*\| **"end"**); When **action** is set to **"start"**, **id**, **point**, **hostName**, and **actualDuration** are included. When **action** is set to **"end"**, **point**, **dropResult**(**"success"*\| **"fail"**), **id**(ID of the target node, included only when the operation is successful), and **hostName** are included. - Touch event: **action**(**"down"*\| **"up"**), **fingerId**, and **point**; When **action** is set to **"down"**, **id**(ID of the hit node) is also included. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_UIInfoCollectionRegisterInteractionObserver(ArkUI_ContextHandle uiContext, uint32_t eventMask, uint32_t \*registerID, OH_ArkUI_NativeModule_UIInfoCollectionInteractionJsonCallback callback, void \*userData)](#oh_arkui_nativemodule_uiinfocollectionregisterinteractionobserver) | - | Registers an observer for UI interaction events.<br> The observer receives only the event callbacks of the types specified by **eventMask**. Multiple observers can be registered for the same UI instance. If the same combination of **callback** and **userData** is used for repeated registration, a new independent observer is created and a new registration ID is allocated.<br> When the observer is no longer needed, you must call [OH_ArkUI_NativeModule_UIInfoCollectionUnregisterInteractionObserver](capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiinfocollectionunregisterinteractionobserver) to unregister the callback. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_UIInfoCollectionUnregisterInteractionObserver(uint32_t registerID)](#oh_arkui_nativemodule_uiinfocollectionunregisterinteractionobserver) | - | Unregisters an observer for interaction events.<br> After this call is complete, the corresponding callback will not be called.<br> This function is not thread-safe and cannot be called in a non-main thread. |
| [typedef void (\*OH_ArkUI_NativeModule_UIAgentJsonCallback)(ArkUI_ContextHandle context, uint64_t requestId, ArkUI_ErrorCode errorCode, OH_ArkUI_NativeModule_UIJsonWrapper \*json, void \*userData)](#oh_arkui_nativemodule_uiagentjsoncallback) | OH_ArkUI_NativeModule_UIAgentJsonCallback | Defines the type of a callback called when an asynchronous JSON tree collection request is complete.<br> Each accepted request triggers the callback only once on the UI thread. The callback receives a non-null JSON object and takes ownership of it only when **errorCode** is set to **ARKUI_ERROR_CODE_NO_ERROR**. The caller must call **OH_ArkUI_NativeModule_UIJsonWrapperDestroy** to release the object. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestCreate(OH_ArkUI_NativeModule_UIAgentTreeType treeType, OH_ArkUI_NativeModule_UIAgentTreeRequest \*\*request)](#oh_arkui_nativemodule_uiagenttreerequestcreate) | - | Creates a UI tree collection request. |
| [void OH_ArkUI_NativeModule_UIAgentTreeRequestDestroy(OH_ArkUI_NativeModule_UIAgentTreeRequest \*request)](#oh_arkui_nativemodule_uiagenttreerequestdestroy) | - | Destroys a UI tree collection request object.<br> If **NULL** is passed, no operation is performed. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterPureLayoutNodes(OH_ArkUI_NativeModule_UIAgentTreeRequest \*request, bool enabled)](#oh_arkui_nativemodule_uiagenttreerequestsetfilterpurelayoutnodes) | - | Sets whether to filter pure layout nodes from the returned UI tree.<br> By default, filtering is disabled. After this option is enabled, the descendant nodes that need to be retained under the filtered node are mounted to the nearest ancestor node that is still retained, and the original relative order is retained. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterOccludedNodes(OH_ArkUI_NativeModule_UIAgentTreeRequest \*request, bool enabled)](#oh_arkui_nativemodule_uiagenttreerequestsetfilteroccludednodes) | - | Sets whether to filter completely occluded nodes from the returned UI tree.<br> By default, filtering is disabled and this option can be enabled only for visible tree collection requests. Enabling occlusion filtering may cause a significant increase in the additional computation required for collection. Use this option based on the complexity of the UI. Disabling this option does not disable visibility filtering, clipping filtering, off-screen node filtering, or fully transparent node filtering.<br> The opacity threshold that the occluding node must meet is set by [OH_ArkUI_NativeModule_UIAgentTreeRequestSetOcclusionOpacityThreshold](capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetocclusionopacitythreshold). Modifying this option does not change the threshold. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetOcclusionOpacityThreshold(OH_ArkUI_NativeModule_UIAgentTreeRequest \*request, float threshold)](#oh_arkui_nativemodule_uiagenttreerequestsetocclusionopacitythreshold) | - | Sets the minimum value of the final opacity that a node must reach when it is used as an occluder in occlusion determination.<br> The default value is **1.0**. This option is supported only for visible tree collection requests. The target node is removed only when the union of the areas of the occluding nodes that meet the threshold condition completely covers the valid visible area of the target node.<br> If occlusion filtering is not enabled using [OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterOccludedNodes](capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetfilteroccludednodes), this threshold does not take effect. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetInteractionInfo(OH_ArkUI_NativeModule_UIAgentTreeRequest \*request, bool enabled)](#oh_arkui_nativemodule_uiagenttreerequestsetinteractioninfo) | - | Sets whether to collect additional interaction information.<br> By default, collection is disabled. After this option is enabled, the result will contain supported interaction information, such as whether a node is clickable, focusable, or editable. This option does not register an event observer or change the interaction behavior of any node.<br> Disabling this option does not remove the existing fields in the default simplified result. This option is not implicitly enabled for advanced attribute collection, and fields specific to this option are not collected. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetAccessibilityInfo(OH_ArkUI_NativeModule_UIAgentTreeRequest \*request, bool enabled)](#oh_arkui_nativemodule_uiagenttreerequestsetaccessibilityinfo) | - | Sets whether to collect additional accessibility information.<br> By default, collection is disabled. After this option is enabled, the result will contain supported accessibility information, such as accessibility content. This option does not enable the accessibility service or change the behavior of nodes.<br> Disabling this option does not remove the existing fields in the default simplified result. This option is not implicitly enabled for advanced attribute collection, and fields specific to this option are not collected. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetCollectVisualProperties(OH_ArkUI_NativeModule_UIAgentTreeRequest \*request, bool enabled)](#oh_arkui_nativemodule_uiagenttreerequestsetcollectvisualproperties) | - | Sets whether to collect advanced visual attributes.<br> By default, collection is disabled. After this option is enabled, the result will additionally contain supported attributes that describe the appearance that can be directly perceived, for example, visual style and display status.<br> By default, existing attributes in the simplified result will not be collected again. Regardless of whether the interaction information and accessibility information collection options are enabled, the dedicated fields of these two types of information do not belong to this group of attributes. Internal diagnostic attributes are never included.<br> This option is independent of the advanced functional attribute collection option and does not change the nodes retained in the UI tree. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetCollectFunctionalProperties(OH_ArkUI_NativeModule_UIAgentTreeRequest \*request, bool enabled)](#oh_arkui_nativemodule_uiagenttreerequestsetcollectfunctionalproperties) | - | Sets whether to collect advanced functional attributes.<br> By default, collection is disabled. After this option is enabled, the result will additionally contain supported attributes that describe the component behavior and functional capabilities configured by developers.<br> By default, existing attributes in the simplified result will not be collected again. Regardless of whether the interaction information and accessibility information collection options are enabled, the dedicated fields of these two types of information do not belong to this group of attributes. Internal diagnostic attributes are never included.<br> This option is independent of the advanced visual attribute collection option and does not change the nodes retained in the UI tree. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentGetTreeJson(ArkUI_ContextHandle context, const OH_ArkUI_NativeModule_UIAgentTreeRequest \*request, OH_ArkUI_NativeModule_UIJsonFormat format, OH_ArkUI_NativeModule_UIJsonWrapper \*\*json)](#oh_arkui_nativemodule_uiagentgettreejson) | - | Collects the UI tree synchronously and returns the result in JSON format.<br> This function must be called on the UI thread. The result can contain a maximum of 5,000 nodes and cannot exceed 5 MiB. The size limit is subject to the standard compact format JSON. If the formatted output with indentation and line breaks exceeds 5 MiB, the request fails. Partial JSON data will not be returned. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentGetTreeJsonAsync(ArkUI_ContextHandle context, const OH_ArkUI_NativeModule_UIAgentTreeRequest \*request, OH_ArkUI_NativeModule_UIJsonFormat format, OH_ArkUI_NativeModule_UIAgentJsonCallback callback, void \*userData, uint64_t \*requestId)](#oh_arkui_nativemodule_uiagentgettreejsonasync) | - | Initiates an asynchronous UI tree collection request and receives the collection result through an asynchronous callback.<br> This function must be called on the UI thread. Before the function returns a result, the request and format are copied. Therefore, the caller can destroy or reuse the request object immediately after the call returns. Each accepted request is completed only once on the UI thread. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentGetPageText(ArkUI_ContextHandle uiContext, OH_ArkUI_NativeModule_UIJsonWrapper\*\* pageText)](#oh_arkui_nativemodule_uiagentgetpagetext) | - | Collects the text on the current ArkUI page synchronously and outputs the result in JSON format.<br> Each JSON item contains **id** that indicates the integer to identify the control, **rect** that indicates the rectangular area relative to the target window, and **content** that indicates the string representing the text content. After using this function, you must call **OH_ArkUI_NativeModule_UIJsonWrapperDestroy** to release the memory occupied by the result. This function must be called on the UI thread. |
| [typedef void (\*OH_ArkUI_NativeModule_UIContentChangeEventCallback)(const OH_ArkUI_NativeModule_UIContentChangeEvent\* event, void\* userData)](#oh_arkui_nativemodule_uicontentchangeeventcallback) | OH_ArkUI_NativeModule_UIContentChangeEventCallback | Defines the type of the callback called when a registered ArkUI status change event is triggered.<br> The callback is executed on the UI thread associated with the UI context specified during registration. The event snapshot cannot be modified and is valid only before the callback returns. ArkUI only borrows **userData** and does not obtain its ownership. ArkUI will not access or release the data pointed to by **userData**. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_RegisterUIContentChangeEvent(ArkUI_ContextHandle uiContext, bool withStart, uint32_t eventMask, uint32_t ignoreMask, void\* userData, OH_ArkUI_NativeModule_UIContentChangeEventCallback callback, uint64_t\* subscriptionId)](#oh_arkui_nativemodule_registeruicontentchangeevent) | - | Subscribes to ArkUI status change events of the selected class for a specified UI context.<br> Each successful call creates an independent subscription. The returned subscription ID is non-zero and unique within the UI context. The callback is executed synchronously on the UI thread associated with the UI context. ArkUI only borrows **uiContext** and **userData** and does not release them. If the operation fails, the value pointed to by **subscriptionId** is not changed. This function must be called on the UI thread. Calling it from a non-UI thread will cause the process to terminate. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_UnRegisterUIContentChangeEvent(ArkUI_ContextHandle uiContext, uint64_t subscriptionId)](#oh_arkui_nativemodule_unregisteruicontentchangeevent) | - | Unsubscribes from the ArkUI status change events that are still valid in a specified UI context.<br> After this function is successfully called, subsequent events will not trigger the callback of the removed subscription, and the caller can then release its **userdata**. Canceling the subscription in the callback does not change the batch of callbacks that are currently being distributed. This function must be called on the UI thread. Calling it from a non-UI thread will cause the process to terminate. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_UIContentChangeEventGetType(const OH_ArkUI_NativeModule_UIContentChangeEvent\* event, OH_ArkUI_NativeModule_UIContentChangeEventType\* type)](#oh_arkui_nativemodule_uicontentchangeeventgettype) | - | Obtains the event type from the ArkUI status change event snapshot. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_UIContentChangeEventGetTimestamp(const OH_ArkUI_NativeModule_UIContentChangeEvent\* event, uint64_t\* nanoTimestamp)](#oh_arkui_nativemodule_uicontentchangeeventgettimestamp) | - | Obtains the monotonic timestamp of the ArkUI status change event snapshot.<br> The timestamp is recorded when the event is complete. The unit is nanosecond. The monotonic clock is used, which does not represent the calendar time. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_UIContentChangeEventGetContext(const OH_ArkUI_NativeModule_UIContentChangeEvent\* event, ArkUI_ContextHandle\* uiContext)](#oh_arkui_nativemodule_uicontentchangeeventgetcontext) | - | Obtains the UI context associated with the ArkUI status change event snapshot.<br> The returned handle is a borrowed handle. The caller does not have the ownership of the handle and must not release it or use it after the callback returns. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_UIContentChangeEventGetContentChangeEventJson(const OH_ArkUI_NativeModule_UIContentChangeEvent\* event, const OH_ArkUI_NativeModule_UIJsonWrapper\*\* json)](#oh_arkui_nativemodule_uicontentchangeeventgetcontentchangeeventjson) | - | Obtains the content change event details from the ArkUI status change event snapshot and returns the details as a JSON object.<br> The top layer of the JSON output contains the **schemaVersion** field, as well as the content change type, trigger node, target node, and floating layer type, and specifies whether to contain subtree dump information based on the event type.<br> A page event identifies the target page, a scrolling event identifies the node where scrolling occurs, and a floating layer event identifies the floating layer node and provides the floating layer type, for example, **dialog**. A trigger node is the node that causes the content change and is available in floating layer events and common start and end scenarios. For page events and scrolling events, if the trigger node cannot be provided, the node is **NULL**. If the target node cannot be provided, the operation is still successful, and the returned JSON still contains the **schemaVersion** field. The handles referenced in the JSON object are borrowed handles and must not be released or used after the callback returns. |
| [typedef void (\*OH_ArkUI_NativeModule_ImageCollectionCallback)(ArkUI_ErrorCode errorCode, OH_ArkUI_NativeModule_ImageCollection\* collection, void\* userData)](#oh_arkui_nativemodule_imagecollectioncallback) | OH_ArkUI_NativeModule_ImageCollectionCallback | Defines the type of the callback used to return the ArkUI node image collection result.<br> For each accepted request, the framework calls this callback only once on the UI thread. Each non-null **collection** is transferred to the caller. The collection is returned even if some result items fail. The caller must call **OH_ArkUI_NativeModule_ImageCollectionDestroy** to release each non-null collection.<br> The framework returns **userData** as it is without dereferencing the pointer or copying or releasing the object it points to. The caller must ensure that the object remains valid until the callback is complete. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_GetImagesByNodeIdAsync(ArkUI_ContextHandle context, const int32_t\* nodeIds, uint32_t count, OH_ArkUI_NativeModule_ImageCollectionCallback callback, void\* userData)](#oh_arkui_nativemodule_getimagesbynodeidasync) | - | Asynchronously collects the image corresponding to the specified ArkUI node ID.<br> A single request can contain 1 to 20 unique node IDs. The framework copies the **nodeIds** array before this function returns. If the value of **count** is less than or equal to **0** or greater than **20**, this function returns [ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode).<br> Each accepted node ID has a corresponding result item in the result collection, even if the node is not found or its image cannot be captured. For an **Image** node, if the source **PixelMap** can be obtained, the complete source **PixelMap** is returned. Otherwise, a snapshot of the rendered content within the node boundary is taken. For a non-**Image** node, a snapshot of the rendered content within the node boundary is also taken. The node does not need to be visible.<br> If the ArkUI node corresponding to the requested node ID cannot be found, the corresponding result item reports <b>ARKUI_ERROR_CODE_NODE_NOT_FOUND</b>. The caller should check the node ID. If the snapshot times out, the corresponding result item reports **<b>ARKUI_ERROR_CODE_COMPONENT_SNAPSHOT_TIMEOUT</b>**. The caller can retry the request. When a result item in the collection is consumed, the error code of the result item can be obtained. If any result item fails, the callback reports [ARKUI_ERROR_CODE_COLLECTION_PARTIAL_FAILED](capi-error-code-h.md#arkui_errorcode), but the collection is still returned.<br> The caller can call this function from any thread. For each accepted request, the framework calls **callback** only once on the UI thread associated with **context**. If the previous request is not complete, this function returns [ARKUI_ERROR_CODE_COMMAND_UNFINISHED](capi-error-code-h.md#arkui_errorcode). The caller must wait until the request is complete before submitting the next request. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_ImageCollectionTakeItemByNodeId(OH_ArkUI_NativeModule_ImageCollection\* collection, int32_t nodeId, OH_PixelmapNative\*\* outPixelmap, ArkUI_ErrorCode\* outItemError)](#oh_arkui_nativemodule_imagecollectiontakeitembynodeid) | - | Obtains the result corresponding to a specified node ID.<br> For a successful image collection result item, this function transfers the ownership of **PixelMap** to the caller. The caller must call **OH_PixelmapNative_Destroy** to release the object. This function can also obtain the result item for a failed image collection operation. In this case, **outPixelmap**<br>is set to **NULL**, and the error code of the result item is written to **outItemError**. The result corresponding to each node ID in the collection can be obtained only once.<br> When destroying a collection, only the **PixelMap** instances that have not been obtained by the caller are released. The **PixelMap** instances that have been transferred to the caller will not become invalid.<br> The caller must not call this function and other collection operation APIs concurrently for the same collection. |
| [void OH_ArkUI_NativeModule_ImageCollectionDestroy(OH_ArkUI_NativeModule_ImageCollection\* collection)](#oh_arkui_nativemodule_imagecollectiondestroy) | - | Destroys an image collection and releases the **PixelMap** instances that have not been obtained.<br> The caller must destroy each non-null collection returned by the callback, even if all result items in the collection have been obtained. This function does not release the **PixelMap** instances obtained through **OH_ArkUI_NativeModule_ImageCollectionTakeItemByNodeId**, nor invalidate these instances.<br> The caller must not call this function and other collection operation APIs concurrently for the same collection. |

## Enum type description

### OH_ArkUI_NativeModule_UIInfoCollection_InteractionEventType

```c
enum OH_ArkUI_NativeModule_UIInfoCollection_InteractionEventType
```

**Description**

Defines the types of UI interaction events that can be listened for.<br> Each enumerated value is a bit flag used to construct **eventMask** passed to [OH_ArkUI_NativeModule_UIInfoCollectionRegisterInteractionObserver](capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiinfocollectionregisterinteractionobserver).

<!--Device-enum OH_ArkUI_NativeModule_UIInfoCollection_InteractionEventType--><!--Device-enum OH_ArkUI_NativeModule_UIInfoCollection_InteractionEventType-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_NONE = 0 | No event.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_NONE = 0--><!--Device-OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_NONE = 0-End--> |
| OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_TAP = 1 << 0 | Tap gesture.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_TAP = 1 << 0--><!--Device-OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_TAP = 1 << 0-End--> |
| OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_CLICK = 1 << 1 | Click.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_CLICK = 1 << 1--><!--Device-OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_CLICK = 1 << 1-End--> |
| OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_LONG_PRESS = 1 << 2 | Long press gesture.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_LONG_PRESS = 1 << 2--><!--Device-OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_LONG_PRESS = 1 << 2-End--> |
| OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_PAN = 1 << 3 | Pan gesture.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_PAN = 1 << 3--><!--Device-OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_PAN = 1 << 3-End--> |
| OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_PINCH = 1 << 4 | Pinch gesture.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_PINCH = 1 << 4--><!--Device-OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_PINCH = 1 << 4-End--> |
| OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_ROTATION = 1 << 5 | Rotation gesture.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_ROTATION = 1 << 5--><!--Device-OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_ROTATION = 1 << 5-End--> |
| OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_SWIPE = 1 << 6 | Swipe gesture.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_SWIPE = 1 << 6--><!--Device-OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_SWIPE = 1 << 6-End--> |
| OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_DRAG = 1 << 7 | Unified drag and drop.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_DRAG = 1 << 7--><!--Device-OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_DRAG = 1 << 7-End--> |
| OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_TOUCH = 1 << 8 | Raw touch down or up.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_TOUCH = 1 << 8--><!--Device-OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_TOUCH = 1 << 8-End--> |

### OH_ArkUI_NativeModule_UIAgentTreeType

```c
enum OH_ArkUI_NativeModule_UIAgentTreeType
```

**Description**

Enumeration of the collection type of the UI tree.

<!--Device-enum OH_ArkUI_NativeModule_UIAgentTreeType--><!--Device-enum OH_ArkUI_NativeModule_UIAgentTreeType-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_ARKUI_NATIVE_MODULE_UI_AGENT_TREE_FULL = 0 | Collects the full UI tree, including invisible, transparent, off-screen, and blocked nodes.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVE_MODULE_UI_AGENT_TREE_FULL = 0--><!--Device-OH_ARKUI_NATIVE_MODULE_UI_AGENT_TREE_FULL = 0-End--> |
| OH_ARKUI_NATIVE_MODULE_UI_AGENT_TREE_VISIBLE = 1 | Collects the visible tree after visibility, clipping, off-screen, and occlusion filtering.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVE_MODULE_UI_AGENT_TREE_VISIBLE = 1--><!--Device-OH_ARKUI_NATIVE_MODULE_UI_AGENT_TREE_VISIBLE = 1-End--> |

### OH_ArkUI_NativeModule_UIContentChangeEventCategory

```c
enum OH_ArkUI_NativeModule_UIContentChangeEventCategory
```

**Description**

UI Content Change Event Type Enumeration

<!--Device-enum OH_ArkUI_NativeModule_UIContentChangeEventCategory--><!--Device-enum OH_ArkUI_NativeModule_UIContentChangeEventCategory-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_PAGE = 1U << 0 | Page switch events, including Navigation, Router, Swiper, and Tabs switchover events.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_PAGE = 1U << 0--><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_PAGE = 1U << 0-End--> |
| OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_SCROLL = 1U << 1 | Scroll event.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_SCROLL = 1U << 1--><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_SCROLL = 1U << 1-End--> |
| OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_OVERLAY = 1U << 2 | Overlay events, such as events for modals, menus, or popups.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_OVERLAY = 1U << 2--><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_OVERLAY = 1U << 2-End--> |
| OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_ALL = ~0U | All supported event categories.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_ALL = ~0U--><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_ALL = ~0U-End--> |

### OH_ArkUI_NativeModule_UIContentChangeIgnoreType

```c
enum OH_ArkUI_NativeModule_UIContentChangeIgnoreType
```

**Description**

UI Content Change Event Ignore Enumeration

<!--Device-enum OH_ArkUI_NativeModule_UIContentChangeIgnoreType--><!--Device-enum OH_ArkUI_NativeModule_UIContentChangeIgnoreType-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_SCROLLBY = 1U << 0 | Scroll by events.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_SCROLLBY = 1U << 0--><!--Device-OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_SCROLLBY = 1U << 0-End--> |
| OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_SCROLLTO = 1U << 1 | Scroll to events.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_SCROLLTO = 1U << 1--><!--Device-OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_SCROLLTO = 1U << 1-End--> |
| OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_TOAST = 1U << 2 | Toast events.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_TOAST = 1U << 2--><!--Device-OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_TOAST = 1U << 2-End--> |

### OH_ArkUI_NativeModule_UIContentChangeEventType

```c
enum OH_ArkUI_NativeModule_UIContentChangeEventType
```

**Description**

Enumerates ArkUI state change event types.

<!--Device-enum OH_ArkUI_NativeModule_UIContentChangeEventType--><!--Device-enum OH_ArkUI_NativeModule_UIContentChangeEventType-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_ARKUI_NATIVEMODULE_EVENT_PAGE_CHANGE_START = 0 | Start of page change.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_PAGE_CHANGE_START = 0--><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_PAGE_CHANGE_START = 0-End--> |
| OH_ARKUI_NATIVEMODULE_EVENT_PAGE_CHANGE_END = 1 | End of page change<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_PAGE_CHANGE_END = 1--><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_PAGE_CHANGE_END = 1-End--> |
| OH_ARKUI_NATIVEMODULE_EVENT_SCROLL_START = 2 | Start of scrolling events<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_SCROLL_START = 2--><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_SCROLL_START = 2-End--> |
| OH_ARKUI_NATIVEMODULE_EVENT_SCROLL_END = 3 | A scroll interaction and any following inertial scrolling have ended.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_SCROLL_END = 3--><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_SCROLL_END = 3-End--> |
| OH_ARKUI_NATIVEMODULE_EVENT_OVERLAY_SHOW = 4 | An overlay has finished appearing.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_OVERLAY_SHOW = 4--><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_OVERLAY_SHOW = 4-End--> |
| OH_ARKUI_NATIVEMODULE_EVENT_OVERLAY_HIDE = 5 | An overlay has finished disappearing.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_OVERLAY_HIDE = 5--><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_OVERLAY_HIDE = 5-End--> |
| OH_ARKUI_NATIVEMODULE_EVENT_SWIPER_START = 6 | A Swiper transition has started.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_SWIPER_START = 6--><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_SWIPER_START = 6-End--> |
| OH_ARKUI_NATIVEMODULE_EVENT_SWIPER_END = 7 | A Swiper transition has completed, including its transition animation, if any.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_SWIPER_END = 7--><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_SWIPER_END = 7-End--> |
| OH_ARKUI_NATIVEMODULE_EVENT_SWIPER_CANCEL = 8 | The Swiper transition is interrupted, and Swiper springs back to the starting index.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_SWIPER_CANCEL = 8--><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_SWIPER_CANCEL = 8-End--> |
| OH_ARKUI_NATIVEMODULE_EVENT_TABS_START = 9 | Tabs Start Event<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_TABS_START = 9--><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_TABS_START = 9-End--> |
| OH_ARKUI_NATIVEMODULE_EVENT_TABS_END = 10 | Tabs End Event<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_TABS_END = 10--><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_TABS_END = 10-End--> |
| OH_ARKUI_NATIVEMODULE_EVENT_TABS_CANCEL = 11 | Cancel the event after the Tabs switch starts. Rebound to the index after the start<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_TABS_CANCEL = 11--><!--Device-OH_ARKUI_NATIVEMODULE_EVENT_TABS_CANCEL = 11-End--> |


## Function description

### OH_ArkUI_NativeModule_UIInfoCollectionInteractionJsonCallback()

```c
typedef void (*OH_ArkUI_NativeModule_UIInfoCollectionInteractionJsonCallback)(const OH_ArkUI_NativeModule_UIJsonWrapper *json, void *userData)
```

**Description**

Defines the callback type for receiving perceived interaction events.<br> The callback receives event data through the borrowed [OH_ArkUI_NativeModule_UIJsonWrapper](capi-arkui-nativemodule-oh-arkui-nativemodule-uijsonwrapper.md) object without obtaining the ownership of the object. The object is valid only during the callback execution. The callback must not retain or destroy the object. All position coordinates in the event data are relative to the screen (display), in physical pixels (px). The top layer of the event data always contains the **schemaVersion** field. The top layer structure is { "schemaVersion": 1, "type": "<event type>", ... }.<br> The following table lists the fields corresponding to each event type.

- Tap gesture or tap event: **id**, **point**, **count**, and **fingers**.
- Long press gesture: **id**, **point**, **actualDuration** (in milliseconds), and **action** (**"end"**).
- Pan gesture: **id**, **point**, **direction**, and **action** (**"start"*| **"end"*| **"cancel"**).
- Pinch gesture: **id**, **point** (an array consisting of [x, y]), **fingers**, and **action** (**"start"*| **"end"*| **"cancel"**). The **scale** field is included only when **action** is set to **"end"**.
- Rotation gesture: **id**, **point** (an array consisting of [x, y]), **fingers**, and **action** (**"start"*| **"end"*| **"cancel"**). The **angle** field is included only when **action** is set to **"end"**. The unit is degree.
- Swipe gesture: **id**, **downPoint** (an array consisting of [x, y]), **upPoint** (an array consisting of [x, y]), **direction**, **speed**, and **actualSpeed**.
- Drag event: **action**(**"start"*| **"end"**); When **action** is set to **"start"**, **id**, **point**, **hostName**, and **actualDuration** are included. When **action** is set to **"end"**, **point**, **dropResult**(**"success"*| **"fail"**), **id**(ID of the target node, included only when the operation is successful), and **hostName** are included.
- Touch event: **action**(**"down"*| **"up"**), **fingerId**, and **point**; When **action** is set to **"down"**, **id**(ID of the hit node) is also included.

<!--Device-typedef void (*OH_ArkUI_NativeModule_UIInfoCollectionInteractionJsonCallback)(const OH_ArkUI_NativeModule_UIJsonWrapper *json, void *userData)--><!--Device-typedef void (*OH_ArkUI_NativeModule_UIInfoCollectionInteractionJsonCallback)(const OH_ArkUI_NativeModule_UIJsonWrapper *json, void *userData)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_ArkUI_NativeModule_UIJsonWrapper](capi-arkui-nativemodule-oh-arkui-nativemodule-uijsonwrapper.md) \*json | [Input parameter] Borrowed JSON object, which is valid only during the execution of this callback. |
| void \*userData | [Input parameter] Custom user data passed during registration, which can be **NULL**. The framework does not obtain the ownership of the pointer, or dereference or release the pointer. |

### OH_ArkUI_NativeModule_UIInfoCollectionRegisterInteractionObserver()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_UIInfoCollectionRegisterInteractionObserver(ArkUI_ContextHandle uiContext, uint32_t eventMask, uint32_t *registerID, OH_ArkUI_NativeModule_UIInfoCollectionInteractionJsonCallback callback, void *userData)
```

**Description**

Registers an observer for UI interaction events.<br> The observer receives only the event callbacks of the types specified by **eventMask**. Multiple observers can be registered for the same UI instance. If the same combination of **callback** and **userData** is used for repeated registration, a new independent observer is created and a new registration ID is allocated.<br> When the observer is no longer needed, you must call [OH_ArkUI_NativeModule_UIInfoCollectionUnregisterInteractionObserver](capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiinfocollectionunregisterinteractionobserver) to unregister the callback.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIInfoCollectionRegisterInteractionObserver(ArkUI_ContextHandle uiContext, uint32_t eventMask, uint32_t *registerID, OH_ArkUI_NativeModule_UIInfoCollectionInteractionJsonCallback callback, void *userData)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIInfoCollectionRegisterInteractionObserver(ArkUI_ContextHandle uiContext, uint32_t eventMask, uint32_t *registerID, OH_ArkUI_NativeModule_UIInfoCollectionInteractionJsonCallback callback, void *userData)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ContextHandle](capi-arkui-nativemodule-arkui-context8h.md) uiContext | [Input parameter] Pointer to the UI instance. The value cannot be **NULL**. |
| uint32_t eventMask | [Input parameter] Bit mask of the event type to listen for. The value is a bitwise OR combination of the enumerated values of [OH_ArkUI_NativeModule_UIInfoCollection_InteractionEventType](capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiinfocollection_interactioneventtype). The supported flag bits range from OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_TAP to OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_TOUCH. Bits beyond the range will be ignored. If no supported flag bit is set, [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) is returned. |
| uint32_t \*registerID | [Output parameter] Pointer to the observer registration ID. The value cannot be **NULL**. The value pointed to by this parameter does not need to be initialized. When the registration is successful, the registration ID is written. When the registration fails, the value is set to **0**. |
| [OH_ArkUI_NativeModule_UIInfoCollectionInteractionJsonCallback](capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiinfocollectioninteractionjsoncallback) callback | [Input parameter] Callback called when a matching event occurs. The value cannot be **NULL**. |
| void \*userData | [Input parameter] Custom user data passed to the callback, the value of which can be **NULL**. The framework does not obtain the ownership of the pointer. The caller must ensure that the data remains valid until the observer is unregistered. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) Operations succeeded. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) The mandatory pointer parameter is set to **NULL**, or **eventMask** does not contain any supported flag bits. </li> <li>[ARKUI_ERROR_CODE_UI_CONTEXT_INVALID](capi-error-code-h.md#arkui_errorcode) The UI context is invalid. </li> </ul> |

### OH_ArkUI_NativeModule_UIInfoCollectionUnregisterInteractionObserver()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_UIInfoCollectionUnregisterInteractionObserver(uint32_t registerID)
```

**Description**

Unregisters an observer for interaction events.<br> After this call is complete, the corresponding callback will not be called.<br> This function is not thread-safe and cannot be called in a non-main thread.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIInfoCollectionUnregisterInteractionObserver(uint32_t registerID)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIInfoCollectionUnregisterInteractionObserver(uint32_t registerID)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t registerID | [Input parameter] Registration ID returned when the registration is successful. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) Operations succeeded. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) Invalid registration ID. </li> </ul> |

### OH_ArkUI_NativeModule_UIAgentJsonCallback()

```c
typedef void (*OH_ArkUI_NativeModule_UIAgentJsonCallback)(ArkUI_ContextHandle context, uint64_t requestId, ArkUI_ErrorCode errorCode, OH_ArkUI_NativeModule_UIJsonWrapper *json, void *userData)
```

**Description**

Defines the type of a callback called when an asynchronous JSON tree collection request is complete.<br> Each accepted request triggers the callback only once on the UI thread. The callback receives a non-null JSON object and takes ownership of it only when **errorCode** is set to **ARKUI_ERROR_CODE_NO_ERROR**. The caller must call **OH_ArkUI_NativeModule_UIJsonWrapperDestroy** to release the object.

<!--Device-typedef void (*OH_ArkUI_NativeModule_UIAgentJsonCallback)(ArkUI_ContextHandle context, uint64_t requestId, ArkUI_ErrorCode errorCode, OH_ArkUI_NativeModule_UIJsonWrapper *json, void *userData)--><!--Device-typedef void (*OH_ArkUI_NativeModule_UIAgentJsonCallback)(ArkUI_ContextHandle context, uint64_t requestId, ArkUI_ErrorCode errorCode, OH_ArkUI_NativeModule_UIJsonWrapper *json, void *userData)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Resource release**: OH_ArkUI_NativeModule_UIJsonWrapperDestroy {json}.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ContextHandle](capi-arkui-nativemodule-arkui-context8h.md) context | [Input parameter] UI context used for initiating a request. |
| uint64_t requestId | [Input parameter] Identifier assigned to the accepted request. |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) errorCode | [Input parameter] Request processing result. |
| [OH_ArkUI_NativeModule_UIJsonWrapper](capi-arkui-nativemodule-oh-arkui-nativemodule-uijsonwrapper.md) \*json | [Input parameter] Immutable JSON result. If the request fails, the value is **NULL**. If the request is successful, the value contains the control tree represented in the JSON structure. The top layer of the JSON object contains the **schemaVersion** field. You must release the object after use. |
| void \*userData | [Input parameter] Data passed by the caller to **OH_ArkUI_NativeModule_UIAgentGetTreeJsonAsync**. The value can be **NULL**, indicating that no custom context is provided. The pointer is returned as it is, and the framework does not dereference or release the data it points to. The ownership of the data remains with the caller, which must ensure that the data remains valid until this callback returns. |

### OH_ArkUI_NativeModule_UIAgentTreeRequestCreate()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestCreate(OH_ArkUI_NativeModule_UIAgentTreeType treeType, OH_ArkUI_NativeModule_UIAgentTreeRequest **request)
```

**Description**

Creates a UI tree collection request.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestCreate(OH_ArkUI_NativeModule_UIAgentTreeType treeType, OH_ArkUI_NativeModule_UIAgentTreeRequest **request)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestCreate(OH_ArkUI_NativeModule_UIAgentTreeType treeType, OH_ArkUI_NativeModule_UIAgentTreeRequest **request)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Resource release**: [OH_ArkUI_NativeModule_UIAgentTreeRequestDestroy](#oh_arkui_nativemodule_uiagenttreerequestdestroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_NativeModule_UIAgentTreeType](capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreetype) treeType | [Input parameter] UI tree type. The value must be an enumerated value of **OH_ArkUI_NativeModule_UIAgentTreeType**. |
| [OH_ArkUI_NativeModule_UIAgentTreeRequest](capi-arkui-nativemodule-oh-arkui-nativemodule-uiagenttreerequest.md) \*\*request | [Output parameter] Address of the pointer to the created request object. The value cannot be **NULL**. If the creation is successful, the request is dereferenced to a non-null pointer that points to a valid [OH_ArkUI_NativeModule_UIAgentTreeRequest](capi-arkui-nativemodule-oh-arkui-nativemodule-uiagenttreerequest.md) object. The caller has the ownership of the object and must call [OH_ArkUI_NativeModule_UIAgentTreeRequestDestroy](capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestdestroy) to release the object after use. If the creation fails, the request is dereferenced to **NULL** and the caller does not need to release it. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) The request is successfully created. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) The value of **request** is **NULL**, or the value of **treeType** is not an enumerated value of [OH_ArkUI_NativeModule_UIAgentTreeType](capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreetype). </li> <li>[ARKUI_ERROR_CODE_RESOURCE_EXHAUSTED](capi-error-code-h.md#arkui_errorcode) Memory allocation fails. </li> </ul> |

### OH_ArkUI_NativeModule_UIAgentTreeRequestDestroy()

```c
void OH_ArkUI_NativeModule_UIAgentTreeRequestDestroy(OH_ArkUI_NativeModule_UIAgentTreeRequest *request)
```

**Description**

Destroys a UI tree collection request object.<br> If **NULL** is passed, no operation is performed.

<!--Device-void OH_ArkUI_NativeModule_UIAgentTreeRequestDestroy(OH_ArkUI_NativeModule_UIAgentTreeRequest *request)--><!--Device-void OH_ArkUI_NativeModule_UIAgentTreeRequestDestroy(OH_ArkUI_NativeModule_UIAgentTreeRequest *request)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_NativeModule_UIAgentTreeRequest](capi-arkui-nativemodule-oh-arkui-nativemodule-uiagenttreerequest.md) \*request | [Input parameter] Request object to be destroyed. |

### OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterPureLayoutNodes()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterPureLayoutNodes(OH_ArkUI_NativeModule_UIAgentTreeRequest *request, bool enabled)
```

**Description**

Sets whether to filter pure layout nodes from the returned UI tree.<br> By default, filtering is disabled. After this option is enabled, the descendant nodes that need to be retained under the filtered node are mounted to the nearest ancestor node that is still retained, and the original relative order is retained.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterPureLayoutNodes(OH_ArkUI_NativeModule_UIAgentTreeRequest *request, bool enabled)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterPureLayoutNodes(OH_ArkUI_NativeModule_UIAgentTreeRequest *request, bool enabled)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_NativeModule_UIAgentTreeRequest](capi-arkui-nativemodule-oh-arkui-nativemodule-uiagenttreerequest.md) \*request | [Input parameter] Request object to be configured. |
| bool enabled | [Input parameter] Indicates whether to filter pure layout nodes. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) The option is set successfully. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) The value of **request** is **NULL**. </li> </ul> |

### OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterOccludedNodes()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterOccludedNodes(OH_ArkUI_NativeModule_UIAgentTreeRequest *request, bool enabled)
```

**Description**

Sets whether to filter completely occluded nodes from the returned UI tree.<br> By default, filtering is disabled and this option can be enabled only for visible tree collection requests. Enabling occlusion filtering may cause a significant increase in the additional computation required for collection. Use this option based on the complexity of the UI. Disabling this option does not disable visibility filtering, clipping filtering, off-screen node filtering, or fully transparent node filtering.<br> The opacity threshold that the occluding node must meet is set by [OH_ArkUI_NativeModule_UIAgentTreeRequestSetOcclusionOpacityThreshold](capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetocclusionopacitythreshold). Modifying this option does not change the threshold.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterOccludedNodes(OH_ArkUI_NativeModule_UIAgentTreeRequest *request, bool enabled)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterOccludedNodes(OH_ArkUI_NativeModule_UIAgentTreeRequest *request, bool enabled)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_NativeModule_UIAgentTreeRequest](capi-arkui-nativemodule-oh-arkui-nativemodule-uiagenttreerequest.md) \*request | [Input parameter] Request object to be configured, the value of which cannot be **NULL**. |
| bool enabled | [Input parameter] The value **true** indicates that occlusion filtering is enabled, and **false**<br>indicates that occlusion filtering is disabled. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) The option is set successfully. Setting this parameter to **false** for a complete tree collection request will also succeed. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) The value of **request** is **NULL**. </li> <li>[ARKUI_ERROR_CODE_ATTRIBUTE_OR_EVENT_NOT_SUPPORTED](capi-error-code-h.md#arkui_errorcode) **enabled** is set to **true** for a complete tree collection request. In this case, the request object remains unchanged. To enable this option, use a visible tree collection request. </li> </ul> |

### OH_ArkUI_NativeModule_UIAgentTreeRequestSetOcclusionOpacityThreshold()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetOcclusionOpacityThreshold(OH_ArkUI_NativeModule_UIAgentTreeRequest *request, float threshold)
```

**Description**

Sets the minimum value of the final opacity that a node must reach when it is used as an occluder in occlusion determination.<br> The default value is **1.0**. This option is supported only for visible tree collection requests. The target node is removed only when the union of the areas of the occluding nodes that meet the threshold condition completely covers the valid visible area of the target node.<br> If occlusion filtering is not enabled using [OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterOccludedNodes](capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetfilteroccludednodes), this threshold does not take effect.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetOcclusionOpacityThreshold(OH_ArkUI_NativeModule_UIAgentTreeRequest *request, float threshold)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetOcclusionOpacityThreshold(OH_ArkUI_NativeModule_UIAgentTreeRequest *request, float threshold)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_NativeModule_UIAgentTreeRequest](capi-arkui-nativemodule-oh-arkui-nativemodule-uiagenttreerequest.md) \*request | [Input parameter] UI tree collection request. |
| float threshold | [Input parameter] Threshold of opacity. The value range is [0.0, 1.0]. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) The threshold is set successfully. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) The value of **request** is **NULL**. </li> <li>[ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) The threshold is out of the valid range. </li> <li>[ARKUI_ERROR_CODE_ATTRIBUTE_OR_EVENT_NOT_SUPPORTED](capi-error-code-h.md#arkui_errorcode) The request is a complete tree collection request. </li> </ul> |

### OH_ArkUI_NativeModule_UIAgentTreeRequestSetInteractionInfo()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetInteractionInfo(OH_ArkUI_NativeModule_UIAgentTreeRequest *request, bool enabled)
```

**Description**

Sets whether to collect additional interaction information.<br> By default, collection is disabled. After this option is enabled, the result will contain supported interaction information, such as whether a node is clickable, focusable, or editable. This option does not register an event observer or change the interaction behavior of any node.<br> Disabling this option does not remove the existing fields in the default simplified result. This option is not implicitly enabled for advanced attribute collection, and fields specific to this option are not collected.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetInteractionInfo(OH_ArkUI_NativeModule_UIAgentTreeRequest *request, bool enabled)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetInteractionInfo(OH_ArkUI_NativeModule_UIAgentTreeRequest *request, bool enabled)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_NativeModule_UIAgentTreeRequest](capi-arkui-nativemodule-oh-arkui-nativemodule-uiagenttreerequest.md) \*request | [Input parameter] Request object to be configured, the value of which cannot be **NULL**. |
| bool enabled | [Input parameter] The value **true** indicates that interaction information is collected, and **false** indicates that interaction information is not collected. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) The option is set successfully. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) The value of **request** is **NULL**. </li> </ul> |

### OH_ArkUI_NativeModule_UIAgentTreeRequestSetAccessibilityInfo()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetAccessibilityInfo(OH_ArkUI_NativeModule_UIAgentTreeRequest *request, bool enabled)
```

**Description**

Sets whether to collect additional accessibility information.<br> By default, collection is disabled. After this option is enabled, the result will contain supported accessibility information, such as accessibility content. This option does not enable the accessibility service or change the behavior of nodes.<br> Disabling this option does not remove the existing fields in the default simplified result. This option is not implicitly enabled for advanced attribute collection, and fields specific to this option are not collected.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetAccessibilityInfo(OH_ArkUI_NativeModule_UIAgentTreeRequest *request, bool enabled)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetAccessibilityInfo(OH_ArkUI_NativeModule_UIAgentTreeRequest *request, bool enabled)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_NativeModule_UIAgentTreeRequest](capi-arkui-nativemodule-oh-arkui-nativemodule-uiagenttreerequest.md) \*request | [Input parameter] Request object to be configured, the value of which cannot be **NULL**. |
| bool enabled | [Input parameter] The value **true** indicates that accessibility information is collected, and **false** indicates that accessibility information is not collected. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) The option is set successfully. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) The value of **request** is **NULL**. </li> </ul> |

### OH_ArkUI_NativeModule_UIAgentTreeRequestSetCollectVisualProperties()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetCollectVisualProperties(OH_ArkUI_NativeModule_UIAgentTreeRequest *request, bool enabled)
```

**Description**

Sets whether to collect advanced visual attributes.<br> By default, collection is disabled. After this option is enabled, the result will additionally contain supported attributes that describe the appearance that can be directly perceived, for example, visual style and display status.<br> By default, existing attributes in the simplified result will not be collected again. Regardless of whether the interaction information and accessibility information collection options are enabled, the dedicated fields of these two types of information do not belong to this group of attributes. Internal diagnostic attributes are never included.<br> This option is independent of the advanced functional attribute collection option and does not change the nodes retained in the UI tree.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetCollectVisualProperties(OH_ArkUI_NativeModule_UIAgentTreeRequest *request, bool enabled)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetCollectVisualProperties(OH_ArkUI_NativeModule_UIAgentTreeRequest *request, bool enabled)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_NativeModule_UIAgentTreeRequest](capi-arkui-nativemodule-oh-arkui-nativemodule-uiagenttreerequest.md) \*request | [Input parameter] Request object to be configured, the value of which cannot be **NULL**. |
| bool enabled | [Input parameter] The value **true** indicates that advanced visual attributes are collected, and **false** indicates that advanced visual attributes are not collected. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) The option is set successfully. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) The value of **request** is **NULL**. </li> </ul> |

### OH_ArkUI_NativeModule_UIAgentTreeRequestSetCollectFunctionalProperties()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetCollectFunctionalProperties(OH_ArkUI_NativeModule_UIAgentTreeRequest *request, bool enabled)
```

**Description**

Sets whether to collect advanced functional attributes.<br> By default, collection is disabled. After this option is enabled, the result will additionally contain supported attributes that describe the component behavior and functional capabilities configured by developers.<br> By default, existing attributes in the simplified result will not be collected again. Regardless of whether the interaction information and accessibility information collection options are enabled, the dedicated fields of these two types of information do not belong to this group of attributes. Internal diagnostic attributes are never included.<br> This option is independent of the advanced visual attribute collection option and does not change the nodes retained in the UI tree.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetCollectFunctionalProperties(OH_ArkUI_NativeModule_UIAgentTreeRequest *request, bool enabled)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentTreeRequestSetCollectFunctionalProperties(OH_ArkUI_NativeModule_UIAgentTreeRequest *request, bool enabled)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_NativeModule_UIAgentTreeRequest](capi-arkui-nativemodule-oh-arkui-nativemodule-uiagenttreerequest.md) \*request | [Input parameter] Request object to be configured, the value of which cannot be **NULL**. |
| bool enabled | [Input parameter] The value **true** indicates that advanced functional attributes are collected, and **false** indicates that advanced functional attributes are not collected. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) The option is set successfully. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) The value of **request** is **NULL**. </li> </ul> |

### OH_ArkUI_NativeModule_UIAgentGetTreeJson()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentGetTreeJson(ArkUI_ContextHandle context, const OH_ArkUI_NativeModule_UIAgentTreeRequest *request, OH_ArkUI_NativeModule_UIJsonFormat format, OH_ArkUI_NativeModule_UIJsonWrapper **json)
```

**Description**

Collects the UI tree synchronously and returns the result in JSON format.<br> This function must be called on the UI thread. The result can contain a maximum of 5,000 nodes and cannot exceed 5 MiB. The size limit is subject to the standard compact format JSON. If the formatted output with indentation and line breaks exceeds 5 MiB, the request fails. Partial JSON data will not be returned.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentGetTreeJson(ArkUI_ContextHandle context, const OH_ArkUI_NativeModule_UIAgentTreeRequest *request, OH_ArkUI_NativeModule_UIJsonFormat format, OH_ArkUI_NativeModule_UIJsonWrapper **json)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentGetTreeJson(ArkUI_ContextHandle context, const OH_ArkUI_NativeModule_UIAgentTreeRequest *request, OH_ArkUI_NativeModule_UIJsonFormat format, OH_ArkUI_NativeModule_UIJsonWrapper **json)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Resource release**: [OH_ArkUI_NativeModule_UIJsonWrapperDestroy](capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrapperdestroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ContextHandle](capi-arkui-nativemodule-arkui-context8h.md) context | [Input parameter] UI context to which the UI tree to be collected belongs. |
| [const OH_ArkUI_NativeModule_UIAgentTreeRequest](capi-arkui-nativemodule-oh-arkui-nativemodule-uiagenttreerequest.md) \*request | [Input parameter] Collection request. |
| [OH_ArkUI_NativeModule_UIJsonFormat](capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonformat) format | [Input parameter] JSON output format. |
| [OH_ArkUI_NativeModule_UIJsonWrapper](capi-arkui-nativemodule-oh-arkui-nativemodule-uijsonwrapper.md) \*\*json | [Output parameter] Output parameter used to receive the immutable JSON result object. The value cannot be **NULL**, and must point to writable storage that is valid throughout the call. The caller does not need to initialize **json** in advance. On success, the value of **json** is not **NULL**, and the top layer of the result object contains the **schemaVersion** field. The caller has the ownership of the result object, and must call [OH_ArkUI_NativeModule_UIJsonWrapperDestroy](capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrapperdestroy) to release the object. In case of any failure, as long as **json** points to a valid writable storage space, **json** is set to **NULL**, and the caller does not need to release the result object. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode). The collection is successful. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode). The parameter or output format is invalid. </li> <li>[ARKUI_ERROR_CODE_UI_CONTEXT_INVALID](capi-error-code-h.md#arkui_errorcode) The UI context is invalid. </li> <li>[ARKUI_ERROR_CODE_NODE_ON_INVALID_THREAD](capi-error-code-h.md#arkui_errorcode). The method is called on a non-UI thread. </li> <li>[ARKUI_ERROR_CODE_RESULT_TOO_LARGE](capi-error-code-h.md#arkui_errorcode). The result exceeds the node quantity or size limit. </li> <li>[ARKUI_ERROR_CODE_RESOURCE_EXHAUSTED](capi-error-code-h.md#arkui_errorcode) Memory allocation fails. </li> <li>[ARKUI_ERROR_CODE_INTERNAL_ERROR](capi-error-code-h.md#arkui_errorcode) Other internal errors occur. </li> </ul> |

### OH_ArkUI_NativeModule_UIAgentGetTreeJsonAsync()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentGetTreeJsonAsync(ArkUI_ContextHandle context, const OH_ArkUI_NativeModule_UIAgentTreeRequest *request, OH_ArkUI_NativeModule_UIJsonFormat format, OH_ArkUI_NativeModule_UIAgentJsonCallback callback, void *userData, uint64_t *requestId)
```

**Description**

Initiates an asynchronous UI tree collection request and receives the collection result through an asynchronous callback.<br> This function must be called on the UI thread. Before the function returns a result, the request and format are copied. Therefore, the caller can destroy or reuse the request object immediately after the call returns. Each accepted request is completed only once on the UI thread.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentGetTreeJsonAsync(ArkUI_ContextHandle context, const OH_ArkUI_NativeModule_UIAgentTreeRequest *request, OH_ArkUI_NativeModule_UIJsonFormat format, OH_ArkUI_NativeModule_UIAgentJsonCallback callback, void *userData, uint64_t *requestId)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentGetTreeJsonAsync(ArkUI_ContextHandle context, const OH_ArkUI_NativeModule_UIAgentTreeRequest *request, OH_ArkUI_NativeModule_UIJsonFormat format, OH_ArkUI_NativeModule_UIAgentJsonCallback callback, void *userData, uint64_t *requestId)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ContextHandle](capi-arkui-nativemodule-arkui-context8h.md) context | [Input parameter] UI context to which the UI tree to be collected belongs. |
| [const OH_ArkUI_NativeModule_UIAgentTreeRequest](capi-arkui-nativemodule-oh-arkui-nativemodule-uiagenttreerequest.md) \*request | [Input parameter] Collection request. |
| [OH_ArkUI_NativeModule_UIJsonFormat](capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonformat) format | [Input parameter] JSON output format. |
| [OH_ArkUI_NativeModule_UIAgentJsonCallback](capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentjsoncallback) callback | [Input parameter] Callback called when the request is complete. When the request is successful, the callback obtains the ownership of the JSON object. You must call **OH_ArkUI_NativeModule_UIJsonWrapperDestroy** to release the object. The top layer of the JSON object contains the **schemaVersion** field. |
| void \*userData | [Input parameter] Data provided by the caller and passed to the callback. The value can be **NULL**, indicating that no custom context is provided. The framework only stores the pointer value until the request is complete and returns it as it is. The framework does not copy, dereference, or release the data pointed to by the pointer. The data is owned by the caller, which must ensure that the data remains valid until the completion callback returns. The pointer is not retained if the request is synchronously rejected. |
| uint64_t \*requestId | [Output parameter] Output parameter for receiving the identifier of an accepted request. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) The request has been accepted. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode). The parameter or output format is invalid. </li> <li>[ARKUI_ERROR_CODE_UI_CONTEXT_INVALID](capi-error-code-h.md#arkui_errorcode) The UI context is invalid. </li> <li>[ARKUI_ERROR_CODE_NODE_ON_INVALID_THREAD](capi-error-code-h.md#arkui_errorcode). The method is called on a non-UI thread. </li> <li>[ARKUI_ERROR_CODE_COMMAND_UNFINISHED](capi-error-code-h.md#arkui_errorcode) The previous request has not been completed. </li> </ul> |

### OH_ArkUI_NativeModule_UIAgentGetPageText()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentGetPageText(ArkUI_ContextHandle uiContext, OH_ArkUI_NativeModule_UIJsonWrapper** pageText)
```

**Description**

Collects the text on the current ArkUI page synchronously and outputs the result in JSON format.<br> Each JSON item contains **id** that indicates the integer to identify the control, **rect** that indicates the rectangular area relative to the target window, and **content** that indicates the string representing the text content. After using this function, you must call **OH_ArkUI_NativeModule_UIJsonWrapperDestroy** to release the memory occupied by the result. This function must be called on the UI thread.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentGetPageText(ArkUI_ContextHandle uiContext, OH_ArkUI_NativeModule_UIJsonWrapper** pageText)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIAgentGetPageText(ArkUI_ContextHandle uiContext, OH_ArkUI_NativeModule_UIJsonWrapper** pageText)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Resource release**: [OH_ArkUI_NativeModule_UIJsonWrapperDestroy](capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrapperdestroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ContextHandle](capi-arkui-nativemodule-arkui-context8h.md) uiContext | [Input parameter] Context of the target UI instance whose text is to be collected. |
| [OH_ArkUI_NativeModule_UIJsonWrapper](capi-arkui-nativemodule-oh-arkui-nativemodule-uijsonwrapper.md)\*\* pageText | [Output parameter] Address of the output pointer for receiving the result object. The value cannot be **NULL**. The caller must initialize the pointer to **NULL**. If the call is successful, the address to which the output pointer points is a valid [OH_ArkUI_NativeModule_UIJsonWrapper](capi-arkui-nativemodule-oh-arkui-nativemodule-uijsonwrapper.md) object. The top layer of the JSON object contains the **schemaVersion** field used for compatibility check. After using this object, the caller must call [OH_ArkUI_NativeModule_UIJsonWrapperDestroy](capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrapperdestroy) to release it. If the call fails, the object pointer is null. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) Operations succeeded. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) The value of **pageText** is **NULL**. </li> <li>[ARKUI_ERROR_CODE_UI_CONTEXT_INVALID](capi-error-code-h.md#arkui_errorcode) The value of **uiContext** is **NULL** or invalid. </li> <li>[ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) The native implementation is unavailable. </li> <li>[ARKUI_ERROR_CODE_INTERNAL_ERROR](capi-error-code-h.md#arkui_errorcode) The current page does not exist, the size of the JSON data cannot be represented by uint32_t, or the collection or serialization fails. </li> </ul> |

### OH_ArkUI_NativeModule_UIContentChangeEventCallback()

```c
typedef void (*OH_ArkUI_NativeModule_UIContentChangeEventCallback)(const OH_ArkUI_NativeModule_UIContentChangeEvent* event, void* userData)
```

**Description**

Defines the type of the callback called when a registered ArkUI status change event is triggered.<br> The callback is executed on the UI thread associated with the UI context specified during registration. The event snapshot cannot be modified and is valid only before the callback returns. ArkUI only borrows **userData** and does not obtain its ownership. ArkUI will not access or release the data pointed to by **userData**.

<!--Device-typedef void (*OH_ArkUI_NativeModule_UIContentChangeEventCallback)(const OH_ArkUI_NativeModule_UIContentChangeEvent* event, void* userData)--><!--Device-typedef void (*OH_ArkUI_NativeModule_UIContentChangeEventCallback)(const OH_ArkUI_NativeModule_UIContentChangeEvent* event, void* userData)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_ArkUI_NativeModule_UIContentChangeEvent](capi-arkui-nativemodule-oh-arkui-nativemodule-uicontentchangeevent.md)\* event | [Input parameter] Pointer to the immutable event snapshot. |
| void\* userData | [Input parameter] Pointer passed during callback registration, the value of which can be **NULL**. |

### OH_ArkUI_NativeModule_RegisterUIContentChangeEvent()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_RegisterUIContentChangeEvent(ArkUI_ContextHandle uiContext, bool withStart, uint32_t eventMask, uint32_t ignoreMask, void* userData, OH_ArkUI_NativeModule_UIContentChangeEventCallback callback, uint64_t* subscriptionId)
```

**Description**

Subscribes to ArkUI status change events of the selected class for a specified UI context.<br> Each successful call creates an independent subscription. The returned subscription ID is non-zero and unique within the UI context. The callback is executed synchronously on the UI thread associated with the UI context. ArkUI only borrows **uiContext** and **userData** and does not release them. If the operation fails, the value pointed to by **subscriptionId** is not changed. This function must be called on the UI thread. Calling it from a non-UI thread will cause the process to terminate.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_RegisterUIContentChangeEvent(ArkUI_ContextHandle uiContext, bool withStart, uint32_t eventMask, uint32_t ignoreMask, void* userData, OH_ArkUI_NativeModule_UIContentChangeEventCallback callback, uint64_t* subscriptionId)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_RegisterUIContentChangeEvent(ArkUI_ContextHandle uiContext, bool withStart, uint32_t eventMask, uint32_t ignoreMask, void* userData, OH_ArkUI_NativeModule_UIContentChangeEventCallback callback, uint64_t* subscriptionId)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ContextHandle](capi-arkui-nativemodule-arkui-context8h.md) uiContext | [Input parameter] UI context to be listened for. This handle must remain valid throughout the subscription period. |
| bool withStart | [Input parameter] Indicates whether to report the start event. **true**: The start event is reported, for example, page switching starts or scrolling starts. **false**: Only the end event is reported. |
| uint32_t eventMask | [Input parameter] Type of the event to be subscribed to. The value is a bitwise OR combination of the enumerated values of [OH_ArkUI_NativeModule_UIContentChangeEventCategory](capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventcategory) and cannot be **0**. [OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_SCROLL](capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventcategory) does not distinguish scrolling subtypes. To ignore a specific scrolling event, set the corresponding flag bit corresponding to [OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_SCROLLTO](capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeignoretype) or [OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_SCROLLBY](capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeignoretype) in **ignoreMask**. |
| uint32_t ignoreMask | [Input parameter] Type of the event to be ignored. The value is a bitwise OR combination of the enumerated values of [OH_ArkUI_NativeModule_UIContentChangeIgnoreType](capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeignoretype). |
| void\* userData | [Input parameter] Custom user data passed to the callback. This pointer can be null. The data ownership belongs to the caller. |
| [OH_ArkUI_NativeModule_UIContentChangeEventCallback](capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventcallback) callback | [Input parameter] Callback called when a matching event occurs. The value cannot be **NULL**. |
| uint64_t\* subscriptionId | [Output parameter] Pointer to the subscription ID. A non-zero subscription ID is written when the operation is successful. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) Operations succeeded. </li> <li>[ARKUI_ERROR_CODE_UI_CONTEXT_INVALID](capi-error-code-h.md#arkui_errorcode) **uiContext** is set to **NULL** or is no longer active. </li> <li>[ARKUI_ERROR_CODE_CALLBACK_INVALID](capi-error-code-h.md#arkui_errorcode) The value of **callback** is **NULL**. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) **eventMask** or **subscriptionId** is invalid. </li> <li>[ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) The native module has not been initialized. </li> </ul> |

### OH_ArkUI_NativeModule_UnRegisterUIContentChangeEvent()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_UnRegisterUIContentChangeEvent(ArkUI_ContextHandle uiContext, uint64_t subscriptionId)
```

**Description**

Unsubscribes from the ArkUI status change events that are still valid in a specified UI context.<br> After this function is successfully called, subsequent events will not trigger the callback of the removed subscription, and the caller can then release its **userdata**. Canceling the subscription in the callback does not change the batch of callbacks that are currently being distributed. This function must be called on the UI thread. Calling it from a non-UI thread will cause the process to terminate.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UnRegisterUIContentChangeEvent(ArkUI_ContextHandle uiContext, uint64_t subscriptionId)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UnRegisterUIContentChangeEvent(ArkUI_ContextHandle uiContext, uint64_t subscriptionId)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ContextHandle](capi-arkui-nativemodule-arkui-context8h.md) uiContext | [Input parameter] UI context to which the subscription belongs. |
| uint64_t subscriptionId | [Input parameter] ID of a subscription that belongs to the specified UI context and is still valid. The value must be a non-zero value. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) Operations succeeded. </li> <li>[ARKUI_ERROR_CODE_UI_CONTEXT_INVALID](capi-error-code-h.md#arkui_errorcode) **uiContext** is set to **NULL** or is no longer active. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) **subscriptionId** is set to **0**, cannot be identified, or the corresponding subscription has been removed. </li> <li>[ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) The native C API has not been initialized. </li> </ul> |

### OH_ArkUI_NativeModule_UIContentChangeEventGetType()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_UIContentChangeEventGetType(const OH_ArkUI_NativeModule_UIContentChangeEvent* event, OH_ArkUI_NativeModule_UIContentChangeEventType* type)
```

**Description**

Obtains the event type from the ArkUI status change event snapshot.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIContentChangeEventGetType(const OH_ArkUI_NativeModule_UIContentChangeEvent* event, OH_ArkUI_NativeModule_UIContentChangeEventType* type)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIContentChangeEventGetType(const OH_ArkUI_NativeModule_UIContentChangeEvent* event, OH_ArkUI_NativeModule_UIContentChangeEventType* type)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_ArkUI_NativeModule_UIContentChangeEvent](capi-arkui-nativemodule-oh-arkui-nativemodule-uicontentchangeevent.md)\* event | [Input parameter] Pointer to the event snapshot. This parameter is valid only during callback execution. |
| [OH_ArkUI_NativeModule_UIContentChangeEventType](capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventtype)\* type | [Output parameter] Pointer to the event type, which is written when operations are successful. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) Operations succeeded. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) The value of **event** or **type** is NULL. </li> </ul> |

### OH_ArkUI_NativeModule_UIContentChangeEventGetTimestamp()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_UIContentChangeEventGetTimestamp(const OH_ArkUI_NativeModule_UIContentChangeEvent* event, uint64_t* nanoTimestamp)
```

**Description**

Obtains the monotonic timestamp of the ArkUI status change event snapshot.<br> The timestamp is recorded when the event is complete. The unit is nanosecond. The monotonic clock is used, which does not represent the calendar time.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIContentChangeEventGetTimestamp(const OH_ArkUI_NativeModule_UIContentChangeEvent* event, uint64_t* nanoTimestamp)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIContentChangeEventGetTimestamp(const OH_ArkUI_NativeModule_UIContentChangeEvent* event, uint64_t* nanoTimestamp)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_ArkUI_NativeModule_UIContentChangeEvent](capi-arkui-nativemodule-oh-arkui-nativemodule-uicontentchangeevent.md)\* event | [Input parameter] Pointer to the event snapshot. This parameter is valid only during callback execution. |
| uint64_t\* nanoTimestamp | [Output parameter] Pointer to the monotonic timestamp, which is written when operations are successful. The unit is nanosecond. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) Operations succeeded. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) The value of **event** or **nanoTimestamp** is **NULL**. </li> </ul> |

### OH_ArkUI_NativeModule_UIContentChangeEventGetContext()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_UIContentChangeEventGetContext(const OH_ArkUI_NativeModule_UIContentChangeEvent* event, ArkUI_ContextHandle* uiContext)
```

**Description**

Obtains the UI context associated with the ArkUI status change event snapshot.<br> The returned handle is a borrowed handle. The caller does not have the ownership of the handle and must not release it or use it after the callback returns.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIContentChangeEventGetContext(const OH_ArkUI_NativeModule_UIContentChangeEvent* event, ArkUI_ContextHandle* uiContext)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIContentChangeEventGetContext(const OH_ArkUI_NativeModule_UIContentChangeEvent* event, ArkUI_ContextHandle* uiContext)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_ArkUI_NativeModule_UIContentChangeEvent](capi-arkui-nativemodule-oh-arkui-nativemodule-uicontentchangeevent.md)\* event | [Input parameter] Pointer to the event snapshot. This parameter is valid only during callback execution. |
| [ArkUI_ContextHandle](capi-arkui-nativemodule-arkui-context8h.md)\* uiContext | [Output parameter] Pointer to the borrowed UI context handle, which is written when operations are successful. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) Operations succeeded. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) The value of **event** or **uiContext** is NULL. </li> </ul> |

### OH_ArkUI_NativeModule_UIContentChangeEventGetContentChangeEventJson()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_UIContentChangeEventGetContentChangeEventJson(const OH_ArkUI_NativeModule_UIContentChangeEvent* event, const OH_ArkUI_NativeModule_UIJsonWrapper** json)
```

**Description**

Obtains the content change event details from the ArkUI status change event snapshot and returns the details as a JSON object.<br> The top layer of the JSON output contains the **schemaVersion** field, as well as the content change type, trigger node, target node, and floating layer type, and specifies whether to contain subtree dump information based on the event type.<br> A page event identifies the target page, a scrolling event identifies the node where scrolling occurs, and a floating layer event identifies the floating layer node and provides the floating layer type, for example, **dialog**. A trigger node is the node that causes the content change and is available in floating layer events and common start and end scenarios. For page events and scrolling events, if the trigger node cannot be provided, the node is **NULL**. If the target node cannot be provided, the operation is still successful, and the returned JSON still contains the **schemaVersion** field. The handles referenced in the JSON object are borrowed handles and must not be released or used after the callback returns.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIContentChangeEventGetContentChangeEventJson(const OH_ArkUI_NativeModule_UIContentChangeEvent* event, const OH_ArkUI_NativeModule_UIJsonWrapper** json)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIContentChangeEventGetContentChangeEventJson(const OH_ArkUI_NativeModule_UIContentChangeEvent* event, const OH_ArkUI_NativeModule_UIJsonWrapper** json)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_ArkUI_NativeModule_UIContentChangeEvent](capi-arkui-nativemodule-oh-arkui-nativemodule-uicontentchangeevent.md)\* event | [Input parameter] Pointer to the event snapshot. This parameter is valid only during callback execution. |
| [const OH_ArkUI_NativeModule_UIJsonWrapper](capi-arkui-nativemodule-oh-arkui-nativemodule-uijsonwrapper.md)\*\* json | [Output parameter] Output parameter used to receive the [OH_ArkUI_NativeModule_UIJsonWrapper](capi-arkui-nativemodule-oh-arkui-nativemodule-uijsonwrapper.md) object that contains the content change event details. The lifecycle is managed by the framework. The caller must not release this object or continue to use it after the callback exits. If the operation fails, the pointer is null. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) Operations succeeded. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) The value of **event** or **json** is **NULL**. </li> </ul> |

### OH_ArkUI_NativeModule_ImageCollectionCallback()

```c
typedef void (*OH_ArkUI_NativeModule_ImageCollectionCallback)(ArkUI_ErrorCode errorCode, OH_ArkUI_NativeModule_ImageCollection* collection, void* userData)
```

**Description**

Defines the type of the callback used to return the ArkUI node image collection result.<br> For each accepted request, the framework calls this callback only once on the UI thread. Each non-null **collection** is transferred to the caller. The collection is returned even if some result items fail. The caller must call **OH_ArkUI_NativeModule_ImageCollectionDestroy** to release each non-null collection.<br> The framework returns **userData** as it is without dereferencing the pointer or copying or releasing the object it points to. The caller must ensure that the object remains valid until the callback is complete.

<!--Device-typedef void (*OH_ArkUI_NativeModule_ImageCollectionCallback)(ArkUI_ErrorCode errorCode, OH_ArkUI_NativeModule_ImageCollection* collection, void* userData)--><!--Device-typedef void (*OH_ArkUI_NativeModule_ImageCollectionCallback)(ArkUI_ErrorCode errorCode, OH_ArkUI_NativeModule_ImageCollection* collection, void* userData)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Resource release**: [OH_ArkUI_NativeModule_ImageCollectionDestroy](#oh_arkui_nativemodule_imagecollectiondestroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) errorCode | [Input parameter] Overall processing result of the request. <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) All result items are successfully collected. </li> <li>[ARKUI_ERROR_CODE_COLLECTION_PARTIAL_FAILED](capi-error-code-h.md#arkui_errorcode) Some result items fail to be collected. </li> <li>[ARKUI_ERROR_CODE_UI_CONTEXT_INVALID](capi-error-code-h.md#arkui_errorcode) The associated UI context becomes invalid after the request is accepted. </li> <li>[ARKUI_ERROR_CODE_RESOURCE_EXHAUSTED](capi-error-code-h.md#arkui_errorcode) Collection allocation fails. </li> </ul> |
| [OH_ArkUI_NativeModule_ImageCollection](capi-arkui-nativemodule-oh-arkui-nativemodule-imagecollection.md)\* collection | [Input parameter] Result collection. If all result items are successful or some result items fail, the value is not **NULL**. If the UI context is invalid or the collection allocation fails, the value is **NULL**. |
| void\* userData | [Input parameter] Context pointer defined by the caller, the value of which can be **NULL**. |

### OH_ArkUI_NativeModule_GetImagesByNodeIdAsync()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_GetImagesByNodeIdAsync(ArkUI_ContextHandle context, const int32_t* nodeIds, uint32_t count, OH_ArkUI_NativeModule_ImageCollectionCallback callback, void* userData)
```

**Description**

Asynchronously collects the image corresponding to the specified ArkUI node ID.<br> A single request can contain 1 to 20 unique node IDs. The framework copies the **nodeIds** array before this function returns. If the value of **count** is less than or equal to **0** or greater than **20**, this function returns [ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode).<br> Each accepted node ID has a corresponding result item in the result collection, even if the node is not found or its image cannot be captured. For an **Image** node, if the source **PixelMap** can be obtained, the complete source **PixelMap** is returned. Otherwise, a snapshot of the rendered content within the node boundary is taken. For a non-**Image** node, a snapshot of the rendered content within the node boundary is also taken. The node does not need to be visible.<br> If the ArkUI node corresponding to the requested node ID cannot be found, the corresponding result item reports <b>ARKUI_ERROR_CODE_NODE_NOT_FOUND</b>. The caller should check the node ID. If the snapshot times out, the corresponding result item reports **<b>ARKUI_ERROR_CODE_COMPONENT_SNAPSHOT_TIMEOUT</b>**. The caller can retry the request. When a result item in the collection is consumed, the error code of the result item can be obtained. If any result item fails, the callback reports [ARKUI_ERROR_CODE_COLLECTION_PARTIAL_FAILED](capi-error-code-h.md#arkui_errorcode), but the collection is still returned.<br> The caller can call this function from any thread. For each accepted request, the framework calls **callback** only once on the UI thread associated with **context**. If the previous request is not complete, this function returns [ARKUI_ERROR_CODE_COMMAND_UNFINISHED](capi-error-code-h.md#arkui_errorcode). The caller must wait until the request is complete before submitting the next request.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_GetImagesByNodeIdAsync(ArkUI_ContextHandle context, const int32_t* nodeIds, uint32_t count, OH_ArkUI_NativeModule_ImageCollectionCallback callback, void* userData)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_GetImagesByNodeIdAsync(ArkUI_ContextHandle context, const int32_t* nodeIds, uint32_t count, OH_ArkUI_NativeModule_ImageCollectionCallback callback, void* userData)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ContextHandle](capi-arkui-nativemodule-arkui-context8h.md) context | [Input parameter] ArkUI context used to process the request, the value of which cannot be **NULL**. |
| const int32_t\* nodeIds | [Input parameter] Pointer to the first element of the node ID array. The array contains *x*(the value of **count**) unique ArkUI node IDs. The pointer cannot be null. |
| uint32_t count | [Input parameter] Number of node IDs. The value range is (0, 20]. |
| [OH_ArkUI_NativeModule_ImageCollectionCallback](capi-ui-info-collection-h.md#oh_arkui_nativemodule_imagecollectioncallback) callback | [Input parameter] Callback used to receive the result. The value cannot be **NULL**. |
| void\* userData | [Input parameter] Context pointer defined by the caller, which will be passed to the callback without any modification. The value can be **NULL**. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) The framework has accepted the request. </li> <li>[ARKUI_ERROR_CODE_UI_CONTEXT_INVALID](capi-error-code-h.md#arkui_errorcode) The **context** parameter is set to **NULL** or invalid. </li> <li>[ARKUI_ERROR_CODE_CALLBACK_INVALID](capi-error-code-h.md#arkui_errorcode) The value of **callback** is **NULL**. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) The value of **nodeIds** is **NULL**. </li> <li>[ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) The value of **count** is less than or equal to **0** or greater than **20**. </li> <li>[ARKUI_ERROR_CODE_DUPLICATE_NODE_ID](capi-error-code-h.md#arkui_errorcode) Duplicate node IDs. </li> <li>[ARKUI_ERROR_CODE_COMMAND_UNFINISHED](capi-error-code-h.md#arkui_errorcode) The previous request has not been completed. </li> </ul> |

### OH_ArkUI_NativeModule_ImageCollectionTakeItemByNodeId()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_ImageCollectionTakeItemByNodeId(OH_ArkUI_NativeModule_ImageCollection* collection, int32_t nodeId, OH_PixelmapNative** outPixelmap, ArkUI_ErrorCode* outItemError)
```

**Description**

Obtains the result corresponding to a specified node ID.<br> For a successful image collection result item, this function transfers the ownership of **PixelMap** to the caller. The caller must call **OH_PixelmapNative_Destroy** to release the object. This function can also obtain the result item for a failed image collection operation. In this case, **outPixelmap**<br>is set to **NULL**, and the error code of the result item is written to **outItemError**. The result corresponding to each node ID in the collection can be obtained only once.<br> When destroying a collection, only the **PixelMap** instances that have not been obtained by the caller are released. The **PixelMap** instances that have been transferred to the caller will not become invalid.<br> The caller must not call this function and other collection operation APIs concurrently for the same collection.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImageCollectionTakeItemByNodeId(OH_ArkUI_NativeModule_ImageCollection* collection, int32_t nodeId, OH_PixelmapNative** outPixelmap, ArkUI_ErrorCode* outItemError)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImageCollectionTakeItemByNodeId(OH_ArkUI_NativeModule_ImageCollection* collection, int32_t nodeId, OH_PixelmapNative** outPixelmap, ArkUI_ErrorCode* outItemError)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Resource release**: [OH_PixelmapNative_Destroy](../../apis-image-kit/c-apis/capi-pixelmap-native-h.md#oh_pixelmapnative_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_NativeModule_ImageCollection](capi-arkui-nativemodule-oh-arkui-nativemodule-imagecollection.md)\* collection | [Input parameter] Image collection from which the result items are to be obtained. The value cannot be **NULL**. |
| int32_t nodeId | [Input parameter] ID of the ArkUI node corresponding to the result item to be obtained. |
| [OH_PixelmapNative](../../apis-image-kit/c-apis/capi-image-nativemodule-oh-pixelmapnative.md)\*\* outPixelmap | [Output parameter] Output parameter for receiving **PixelMap** whose ownership has been transferred. The value cannot be **NULL**. For a failed result item, the **PixelMap** pointer to which the result item points is set to **NULL**. |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode)\* outItemError | [Output parameter] Output parameter for receiving the error code of the result item. The value cannot be **NULL**. <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) The result item is successfully collected. </li> <li>[ARKUI_ERROR_CODE_NODE_NOT_FOUND](capi-error-code-h.md#arkui_errorcode) The ArkUI node corresponding to the requested node ID is not found during image collection. </li> <li>[ARKUI_ERROR_CODE_RESOURCE_EXHAUSTED](capi-error-code-h.md#arkui_errorcode) Memory allocation for generating the image result fails. </li> <li>[ARKUI_ERROR_CODE_COMPONENT_SNAPSHOT_TIMEOUT](capi-error-code-h.md#arkui_errorcode) The snapshot times out. </li> </ul> |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) The result item is successfully obtained, including the result item that fails to be obtained by image collection. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) The mandatory pointer parameter is set to **NULL**. </li> <li>[ARKUI_ERROR_CODE_COLLECTION_ITEM_NOT_FOUND](capi-error-code-h.md#arkui_errorcode) **nodeId** does not have a corresponding result item in the collection. </li> <li>[ARKUI_ERROR_CODE_COLLECTION_ITEM_ALREADY_TAKEN](capi-error-code-h.md#arkui_errorcode) The result item has been obtained. </li> </ul> |

### OH_ArkUI_NativeModule_ImageCollectionDestroy()

```c
void OH_ArkUI_NativeModule_ImageCollectionDestroy(OH_ArkUI_NativeModule_ImageCollection* collection)
```

**Description**

Destroys an image collection and releases the **PixelMap** instances that have not been obtained.<br> The caller must destroy each non-null collection returned by the callback, even if all result items in the collection have been obtained. This function does not release the **PixelMap** instances obtained through **OH_ArkUI_NativeModule_ImageCollectionTakeItemByNodeId**, nor invalidate these instances.<br> The caller must not call this function and other collection operation APIs concurrently for the same collection.

<!--Device-void OH_ArkUI_NativeModule_ImageCollectionDestroy(OH_ArkUI_NativeModule_ImageCollection* collection)--><!--Device-void OH_ArkUI_NativeModule_ImageCollectionDestroy(OH_ArkUI_NativeModule_ImageCollection* collection)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_NativeModule_ImageCollection](capi-arkui-nativemodule-oh-arkui-nativemodule-imagecollection.md)\* collection | [Input parameter] Image collection to be destroyed. The value can be **NULL**. If **collection** is set to **NULL**, no operation is performed. |


