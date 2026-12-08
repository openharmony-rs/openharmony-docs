# native_interface_accessibility.h

## Overview

Declares the APIs used to access the native Accessibility.

**Library**: libace_ndk.z.so

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Related module**: [ArkUI_Accessibility](capi-arkui-arkui-accessibility.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [ArkUI_AccessibleAction](capi-arkui-accessibility-arkui-accessibleaction.md) | ArkUI_AccessibleAction | Defines a struct for the accessible action. |
| [ArkUI_AccessibleRect](capi-arkui-accessibility-arkui-accessiblerect.md) | ArkUI_AccessibleRect | Defines a struct for the accessible rectangle. |
| [ArkUI_AccessibleRangeInfo](capi-arkui-accessibility-arkui-accessiblerangeinfo.md) | ArkUI_AccessibleRangeInfo | Define a struct for the accessible range information. |
| [ArkUI_AccessibleGridInfo](capi-arkui-accessibility-arkui-accessiblegridinfo.md) | ArkUI_AccessibleGridInfo | Defines a struct for the accessible grid information. |
| [ArkUI_AccessibleGridItemInfo](capi-arkui-accessibility-arkui-accessiblegriditeminfo.md) | ArkUI_AccessibleGridItemInfo | Defines a struct for the accessible grid item information. |
| [ArkUI_AccessibilityProviderCallbacks](capi-arkui-accessibility-arkui-accessibilityprovidercallbacks.md) | ArkUI_AccessibilityProviderCallbacks | Registers callbacks for the accessibility provider. |
| [ArkUI_AccessibilityProviderCallbacksWithInstance](capi-arkui-accessibility-arkui-accessibilityprovidercallbackswithinstance.md) | ArkUI_AccessibilityProviderCallbacksWithInstance | Registers callbacks with instance for the accessibility provider. |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md) | ArkUI_AccessibilityElementInfo | Defines a struct for accessibility element information. |
| [ArkUI_AccessibilityEventInfo](capi-arkui-accessibility-arkui-accessibilityeventinfo.md) | ArkUI_AccessibilityEventInfo | Defines a struct for accessibility event information. |
| [ArkUI_AccessibilityProvider](capi-arkui-accessibility-arkui-accessibilityprovider.md) | ArkUI_AccessibilityProvider | Defines a struct for the local provider of accessibility. |
| [ArkUI_AccessibilityActionArguments](capi-arkui-accessibility-arkui-accessibilityactionarguments.md) | ArkUI_AccessibilityActionArguments | Defines a struct for accessibility action arguments. |
| [ArkUI_AccessibilityElementInfoList](capi-arkui-accessibility-arkui-accessibilityelementinfolist.md) | ArkUI_AccessibilityElementInfoList | Defines a struct for the accessibility element information list. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [ArkUI_Accessibility_ActionType](#arkui_accessibility_actiontype) | ArkUI_Accessibility_ActionType | Defines an enum for accessibility action types. |
| [ArkUI_AccessibilityEventType](#arkui_accessibilityeventtype) | ArkUI_AccessibilityEventType | Defines an enum for accessibility event types. |
| [ArkUI_AcessbilityErrorCode](#arkui_acessbilityerrorcode) | ArkUI_AcessbilityErrorCode | Enumerates the accessibility error codes. |
| [ArkUI_AccessibilitySearchMode](#arkui_accessibilitysearchmode) | ArkUI_AccessibilitySearchMode | Defines an enum for the accessibility search modes. |
| [ArkUI_AccessibilityFocusType](#arkui_accessibilityfocustype) | ArkUI_AccessibilityFocusType | Defines an enum for the accessibility focus types. |
| [ArkUI_AccessibilityFocusMoveDirection](#arkui_accessibilityfocusmovedirection) | ArkUI_AccessibilityFocusMoveDirection | Enumerates the directions for moving the accessibility focus. |

### Macros

| Name | Description |
| -- | -- |
| _NATIVE_INTERFACE_ACCESSIBILITY_H | Declares the APIs used to access the native Accessibility.<br>**Since**: 13<br>**System capability**: SystemCapability.ArkUI.ArkUI.Full |

### Functions

| Name | Description |
| -- | -- |
| [int32_t OH_ArkUI_AccessibilityProviderRegisterCallback(ArkUI_AccessibilityProvider\* provider, ArkUI_AccessibilityProviderCallbacks\* callbacks)](#oh_arkui_accessibilityproviderregistercallback) | Registers a callback for this <b>ArkUI_AccessibilityProvider</b> instance. |
| [int32_t OH_ArkUI_AccessibilityProviderRegisterCallbackWithInstance(const char\* instanceId, ArkUI_AccessibilityProvider\* provider, ArkUI_AccessibilityProviderCallbacksWithInstance\* callbacks)](#oh_arkui_accessibilityproviderregistercallbackwithinstance) | Registers a callback with instance for this <b>ArkUI_AccessibilityProvider</b> instance. |
| [void OH_ArkUI_SendAccessibilityAsyncEvent(ArkUI_AccessibilityProvider\* provider, ArkUI_AccessibilityEventInfo\* eventInfo, void (\*callback)(int32_t errorCode))](#oh_arkui_sendaccessibilityasyncevent) | Sends accessibility event information. |
| [ArkUI_AccessibilityElementInfo\* OH_ArkUI_AddAndGetAccessibilityElementInfo(ArkUI_AccessibilityElementInfoList\* list)](#oh_arkui_addandgetaccessibilityelementinfo) | Adds and obtains the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetElementId(ArkUI_AccessibilityElementInfo\* elementInfo, int32_t elementId)](#oh_arkui_accessibilityelementinfosetelementid) | Sets the element ID for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetParentId(ArkUI_AccessibilityElementInfo\* elementInfo, int32_t parentId)](#oh_arkui_accessibilityelementinfosetparentid) | Sets the parent ID for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetComponentType(ArkUI_AccessibilityElementInfo\* elementInfo, const char\* componentType)](#oh_arkui_accessibilityelementinfosetcomponenttype) | Sets the component type for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetContents(ArkUI_AccessibilityElementInfo\* elementInfo, const char\* contents)](#oh_arkui_accessibilityelementinfosetcontents) | Sets the component content for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetHintText(ArkUI_AccessibilityElementInfo\* elementInfo, const char\* hintText)](#oh_arkui_accessibilityelementinfosethinttext) | Sets the hint text for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityText(ArkUI_AccessibilityElementInfo\* elementInfo, const char\* accessibilityText)](#oh_arkui_accessibilityelementinfosetaccessibilitytext) | Sets the accessibility text for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityDescription(ArkUI_AccessibilityElementInfo\* elementInfo, const char\* accessibilityDescription)](#oh_arkui_accessibilityelementinfosetaccessibilitydescription) | Sets the accessibility description for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetChildNodeIds(ArkUI_AccessibilityElementInfo\* elementInfo, int32_t childCount, int64_t\* childNodeIds)](#oh_arkui_accessibilityelementinfosetchildnodeids) | Set the number of child nodes and child node IDs for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetOperationActions(ArkUI_AccessibilityElementInfo\* elementInfo, int32_t operationCount, ArkUI_AccessibleAction\* operationActions)](#oh_arkui_accessibilityelementinfosetoperationactions) | Sets the operation actions for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetScreenRect(ArkUI_AccessibilityElementInfo\* elementInfo, ArkUI_AccessibleRect\* screenRect)](#oh_arkui_accessibilityelementinfosetscreenrect) | Sets the screen area for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetCheckable(ArkUI_AccessibilityElementInfo\* elementInfo, bool checkable)](#oh_arkui_accessibilityelementinfosetcheckable) | Sets whether the element is checkable for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetChecked(ArkUI_AccessibilityElementInfo\* elementInfo, bool checked)](#oh_arkui_accessibilityelementinfosetchecked) | Sets whether the element is checked for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetFocusable(ArkUI_AccessibilityElementInfo\* elementInfo, bool focusable)](#oh_arkui_accessibilityelementinfosetfocusable) | Sets whether the element is focusable for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetFocused(ArkUI_AccessibilityElementInfo\* elementInfo, bool isFocused)](#oh_arkui_accessibilityelementinfosetfocused) | Sets whether the element is focused for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetVisible(ArkUI_AccessibilityElementInfo\* elementInfo, bool isVisible)](#oh_arkui_accessibilityelementinfosetvisible) | Sets whether the element is visible for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityFocused(ArkUI_AccessibilityElementInfo\* elementInfo, bool accessibilityFocused)](#oh_arkui_accessibilityelementinfosetaccessibilityfocused) | Sets the accessibility focus state for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetSelected(ArkUI_AccessibilityElementInfo\* elementInfo, bool selected)](#oh_arkui_accessibilityelementinfosetselected) | Sets whether the element is selected for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetClickable(ArkUI_AccessibilityElementInfo\* elementInfo, bool clickable)](#oh_arkui_accessibilityelementinfosetclickable) | Sets whether the element is clickable for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetLongClickable(ArkUI_AccessibilityElementInfo\* elementInfo, bool longClickable)](#oh_arkui_accessibilityelementinfosetlongclickable) | Sets whether the element is long clickable for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetEnabled(ArkUI_AccessibilityElementInfo\* elementInfo, bool isEnabled)](#oh_arkui_accessibilityelementinfosetenabled) | Sets whether the element is enabled for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetIsPassword(ArkUI_AccessibilityElementInfo\* elementInfo, bool isPassword)](#oh_arkui_accessibilityelementinfosetispassword) | Sets whether the element is a password for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetScrollable(ArkUI_AccessibilityElementInfo\* elementInfo, bool scrollable)](#oh_arkui_accessibilityelementinfosetscrollable) | Sets whether the element is scrollable for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetEditable(ArkUI_AccessibilityElementInfo\* elementInfo, bool editable)](#oh_arkui_accessibilityelementinfoseteditable) | Sets whether the element is editable for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetIsHint(ArkUI_AccessibilityElementInfo\* elementInfo, bool isHint)](#oh_arkui_accessibilityelementinfosetishint) | Sets whether the element is a hint for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetRangeInfo(ArkUI_AccessibilityElementInfo\* elementInfo, ArkUI_AccessibleRangeInfo\* rangeInfo)](#oh_arkui_accessibilityelementinfosetrangeinfo) | Sets the range information for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetGridInfo(ArkUI_AccessibilityElementInfo\* elementInfo, ArkUI_AccessibleGridInfo\* gridInfo)](#oh_arkui_accessibilityelementinfosetgridinfo) | Sets the grid information for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetGridItemInfo(ArkUI_AccessibilityElementInfo\* elementInfo, ArkUI_AccessibleGridItemInfo\* gridItem)](#oh_arkui_accessibilityelementinfosetgriditeminfo) | Sets the grid item for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetSelectedTextStart(ArkUI_AccessibilityElementInfo\* elementInfo, int32_t selectedTextStart)](#oh_arkui_accessibilityelementinfosetselectedtextstart) | Sets the starting index of the selected text for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetSelectedTextEnd(ArkUI_AccessibilityElementInfo\* elementInfo, int32_t selectedTextEnd)](#oh_arkui_accessibilityelementinfosetselectedtextend) | Sets the end index of the selected text for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetCurrentItemIndex(ArkUI_AccessibilityElementInfo\* elementInfo, int32_t currentItemIndex)](#oh_arkui_accessibilityelementinfosetcurrentitemindex) | Sets the index of the currently selected item for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetStartItemIndex(ArkUI_AccessibilityElementInfo\* elementInfo, int32_t startItemIndex)](#oh_arkui_accessibilityelementinfosetstartitemindex) | Sets the index of the first item for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetEndItemIndex(ArkUI_AccessibilityElementInfo\* elementInfo, int32_t endItemIndex)](#oh_arkui_accessibilityelementinfosetenditemindex) | Sets the index of the last item for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetItemCount(ArkUI_AccessibilityElementInfo\* elementInfo, int32_t itemCount)](#oh_arkui_accessibilityelementinfosetitemcount) | Sets the number of items for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityOffset(ArkUI_AccessibilityElementInfo\* elementInfo, int32_t offset)](#oh_arkui_accessibilityelementinfosetaccessibilityoffset) | Sets the offset for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityGroup(ArkUI_AccessibilityElementInfo\* elementInfo, bool accessibilityGroup)](#oh_arkui_accessibilityelementinfosetaccessibilitygroup) | Sets the accessibility group for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityLevel(ArkUI_AccessibilityElementInfo\* elementInfo, const char\* accessibilityLevel)](#oh_arkui_accessibilityelementinfosetaccessibilitylevel) | Sets the accessibility level for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetZIndex(ArkUI_AccessibilityElementInfo\* elementInfo, int32_t zIndex)](#oh_arkui_accessibilityelementinfosetzindex) | Sets the z-index for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityOpacity(ArkUI_AccessibilityElementInfo\* elementInfo, float opacity)](#oh_arkui_accessibilityelementinfosetaccessibilityopacity) | Sets the opacity for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetBackgroundColor(ArkUI_AccessibilityElementInfo\* elementInfo, const char\* backgroundColor)](#oh_arkui_accessibilityelementinfosetbackgroundcolor) | Sets the background color for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetBackgroundImage(ArkUI_AccessibilityElementInfo\* elementInfo, const char\* backgroundImage)](#oh_arkui_accessibilityelementinfosetbackgroundimage) | Sets the background image for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetBlur(ArkUI_AccessibilityElementInfo\* elementInfo, const char\* blur)](#oh_arkui_accessibilityelementinfosetblur) | Sets the blur effect for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetHitTestBehavior(ArkUI_AccessibilityElementInfo\* elementInfo, const char\* hitTestBehavior)](#oh_arkui_accessibilityelementinfosethittestbehavior) | Sets the hit test behavior for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [ArkUI_AccessibilityElementInfo\* OH_ArkUI_CreateAccessibilityElementInfo(void)](#oh_arkui_createaccessibilityelementinfo) | Creates an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [void OH_ArkUI_DestoryAccessibilityElementInfo(ArkUI_AccessibilityElementInfo\* elementInfo)](#oh_arkui_destoryaccessibilityelementinfo) | Destroys an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [ArkUI_AccessibilityEventInfo\* OH_ArkUI_CreateAccessibilityEventInfo(void)](#oh_arkui_createaccessibilityeventinfo) | Creates an <b>ArkUI_AccessibilityEventInfo</b> object. |
| [void OH_ArkUI_DestoryAccessibilityEventInfo(ArkUI_AccessibilityEventInfo\* eventInfo)](#oh_arkui_destoryaccessibilityeventinfo) | Destroys an <b>ArkUI_AccessibilityEventInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityEventSetEventType(ArkUI_AccessibilityEventInfo\* eventInfo, ArkUI_AccessibilityEventType eventType)](#oh_arkui_accessibilityeventseteventtype) | Sets the event type for an <b>ArkUI_AccessibilityEventInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityEventSetTextAnnouncedForAccessibility(ArkUI_AccessibilityEventInfo\* eventInfo, const char\* textAnnouncedForAccessibility)](#oh_arkui_accessibilityeventsettextannouncedforaccessibility) | Sets the text announced for accessibility for an <b>ArkUI_AccessibilityEventInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityEventSetRequestFocusId(ArkUI_AccessibilityEventInfo\* eventInfo, int32_t requestFocusId)](#oh_arkui_accessibilityeventsetrequestfocusid) | Sets the request focus ID for an <b>ArkUI_AccessibilityEventInfo</b> object. |
| [int32_t OH_ArkUI_AccessibilityEventSetElementInfo(ArkUI_AccessibilityEventInfo\* eventInfo, ArkUI_AccessibilityElementInfo\* elementInfo)](#oh_arkui_accessibilityeventsetelementinfo) | Sets the element information for an <b>ArkUI_AccessibilityEventInfo</b> object. |
| [int32_t OH_ArkUI_FindAccessibilityActionArgumentByKey(ArkUI_AccessibilityActionArguments\* arguments, const char\* key, char\*\* value)](#oh_arkui_findaccessibilityactionargumentbykey) | Obtains the value of a key from an <b>ArkUI_AccessibilityActionArguments</b> object. |
| [int32_t OH_ArkUI_NativeModule_GetNativeAccessibilityProvider(ArkUI_NodeHandle\* node, ArkUI_AccessibilityProvider\*\* provider)](#oh_arkui_nativemodule_getnativeaccessibilityprovider) | Obtains the pointer to the <b> ArkUI_AccessibilityProvider</b> instance of this <b>ArkUI_NodeHandle</b> instance. |
| [int32_t OH_ArkUI_AccessibilityElementInfoSetComponentIdentifier(ArkUI_AccessibilityElementInfo\* elementInfo, const char\* identifier)](#oh_arkui_accessibilityelementinfosetcomponentidentifier) | Sets the component identifier for an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [int32_t OH_ArkUI_Accessibility_BindExportTree(ArkUI_NodeHandle owner, int64_t bindId, ArkUI_NodeHandle exportedRoot)](#oh_arkui_accessibility_bindexporttree) | Binds an external ArkUI sub-tree to the third-party framework's accessibility tree at the specified placeholder node.<br> When a third-party framework (for example, CMP) renders pages using RenderNode and has mixed ArkUI native components on the RenderNode tree, those ArkUI native components form an external sub-tree that is not accessible to the accessibility service. This function binds the external ArkUI sub-tree to a placeholder node in the third-party framework's accessibility tree, so that accessibility focus traversal can enter the mixed ArkUI sub-tree, traverse through its internal components, and then return to the third-party framework's accessibility tree to continue traversal.<br> This API must be called on the UI main thread. The call is executed synchronously, does not invoke any callbacks back into the caller, and must not be called from a signal handler. If the third-party framework's accessibility tree has not yet been registered with the accessibility service when this API is called, the binding takes effect asynchronously once that registration completes.<br> Bindings are identified by the (owner, bindId) pair. Multiple bindings with different bindId values on the same owner are supported, and each exported sub-tree can have at most one active binding. Calling this API again with the same (owner, bindId) pair neither replaces nor merges the binding: the existing binding is kept unchanged and [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) is returned; binding an exportedRoot that already has an active binding is rejected with [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode). After [OH_ArkUI_Accessibility_UnbindExportTree](capi-native-interface-accessibility-h.md#oh_arkui_accessibility_unbindexporttree) completes, the bound sub-tree is fully detached from the accessibility tree, all binding resources are released, and binding the same (owner, bindId) pair again performs the complete registration flow. |
| [int32_t OH_ArkUI_Accessibility_UnbindExportTree(ArkUI_NodeHandle owner, int64_t bindId)](#oh_arkui_accessibility_unbindexporttree) | Unbinds a previously bound external ArkUI sub-tree from the third-party framework's accessibility tree.<br> When the mixed ArkUI sub-tree is destroyed or replaced, this function should be called to remove the binding relationship established by [OH_ArkUI_Accessibility_BindExportTree](capi-native-interface-accessibility-h.md#oh_arkui_accessibility_bindexporttree). After unbinding, the accessibility service will no longer traverse into the previously bound ArkUI sub-tree.<br> This API must be called on the UI main thread. The call is executed synchronously, does not invoke any callbacks back into the caller, and must not be called from a signal handler. Only the binding identified by the (owner, bindId) pair is removed; other bindings on the same owner are not affected. Unbinding an unknown or already unbound (owner, bindId) pair is idempotent and returns success. When a binding exists, after this API returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) the bound sub-tree is fully detached from the accessibility tree and all binding resources are released; the same (owner, bindId) pair can be bound again by calling [OH_ArkUI_Accessibility_BindExportTree](capi-native-interface-accessibility-h.md#oh_arkui_accessibility_bindexporttree), which then performs the complete registration flow. |
| [int32_t OH_ArkUI_Accessibility_RegisterAccessibilityHoverEventHandler(ArkUI_NodeHandle node, void \*userData, void (\*handleAccessibilityHoverEvent)(void \*userData, int32_t x, int32_t y, int32_t requestId, ArkUI_AccessibilityElementInfo \*elementInfo))](#oh_arkui_accessibility_registeraccessibilityhovereventhandler) | Registers an accessibility hover event handler on a host node of a third-party framework.<br> When the screen reader is enabled and the user touches the host node area, ArkUI synchronously invokes the registered callback with coordinates relative to the host node. The third-party framework performs its own hit test and fills the output **elementInfo** with information about the hit node before the callback returns. ArkUI then reports the corresponding accessibility hover event to the screen reader to focus the returned node. The third-party framework does not report the event itself. Hover event types, such as enter, move, and exit, are maintained by ArkUI and are not passed to the callback.<br> While the handler is registered, hover hit testing for the host subtree uses the third-party framework's result instead of the system's node-tree hit test result. Swipe focus navigation is unchanged. Nodes without a registered handler retain their existing hover behavior. Registering again on the same node replaces the previous callback and **userData** and returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode); subsequent callbacks use only the new registration.<br> This function is not thread-safe. The callback runs synchronously on the UI main thread and should return promptly to avoid blocking touch processing. |
| [int32_t OH_ArkUI_Accessibility_UnregisterAccessibilityHoverEventHandler(ArkUI_NodeHandle node)](#oh_arkui_accessibility_unregisteraccessibilityhovereventhandler) | Unregisters the accessibility hover event handler from the specified node.<br> After unregistration, the ArkUI accessibility framework will no longer invoke the callback registered by [OH_ArkUI_Accessibility_RegisterAccessibilityHoverEventHandler](capi-native-interface-accessibility-h.md#oh_arkui_accessibility_registeraccessibilityhovereventhandler), and the node resumes its existing hover behavior. Unregistering a handler from a supported node that has no registered handler returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) and leaves its hover behavior unchanged. ArkUI does not release the memory pointed to by **userData**; the caller manages its lifetime.<br> This function is not thread-safe. |

## Enum type description

### ArkUI_Accessibility_ActionType

```c
enum ArkUI_Accessibility_ActionType
```

**Description**

Defines an enum for accessibility action types.

<!--Device-enum ArkUI_Accessibility_ActionType--><!--Device-enum ArkUI_Accessibility_ActionType-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

| Enum item | Description |
| -- | -- |
| ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_INVALID = 0 | Invalid action.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_INVALID = 0--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_INVALID = 0-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_CLICK = 0x00000010 | Response to a click.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_CLICK = 0x00000010--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_CLICK = 0x00000010-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_LONG_CLICK = 0x00000020 | Response to a long click.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_LONG_CLICK = 0x00000020--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_LONG_CLICK = 0x00000020-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_GAIN_ACCESSIBILITY_FOCUS = 0x00000040 | Accessibility focus acquisition.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_GAIN_ACCESSIBILITY_FOCUS = 0x00000040--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_GAIN_ACCESSIBILITY_FOCUS = 0x00000040-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_CLEAR_ACCESSIBILITY_FOCUS = 0x00000080 | Accessibility focus clearance.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_CLEAR_ACCESSIBILITY_FOCUS = 0x00000080--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_CLEAR_ACCESSIBILITY_FOCUS = 0x00000080-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_SCROLL_FORWARD = 0x00000100 | Forward scroll action.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_SCROLL_FORWARD = 0x00000100--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_SCROLL_FORWARD = 0x00000100-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_SCROLL_BACKWARD = 0x00000200 | Backward scroll action.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_SCROLL_BACKWARD = 0x00000200--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_SCROLL_BACKWARD = 0x00000200-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_COPY = 0x00000400 | Copy action for text content.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_COPY = 0x00000400--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_COPY = 0x00000400-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_PASTE = 0x00000800 | Paste action for text content.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_PASTE = 0x00000800--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_PASTE = 0x00000800-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_CUT = 0x00001000 | Cut action for text content.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_CUT = 0x00001000--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_CUT = 0x00001000-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_SELECT_TEXT = 0x00002000 | Text selection action, requiring the setting of <b>selectTextBegin</b>, <b>TextEnd</b>, and <b>TextInForward</b> parameters to select a text segment in the text box.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_SELECT_TEXT = 0x00002000--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_SELECT_TEXT = 0x00002000-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_SET_TEXT = 0x00004000 | Text content setting action.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_SET_TEXT = 0x00004000--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_SET_TEXT = 0x00004000-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_SET_CURSOR_POSITION = 0x00100000 | Cursor position setting action.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_SET_CURSOR_POSITION = 0x00100000--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_SET_CURSOR_POSITION = 0x00100000-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_NEXT_HTML_ITEM = 0x02000000 | Support action for find next item in focus move operation @since 15<br>**Since**: 15<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_NEXT_HTML_ITEM = 0x02000000--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_NEXT_HTML_ITEM = 0x02000000-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_PREVIOUS_HTML_ITEM = 0x04000000 | Support action for find previous item in focus move operation @since 15<br>**Since**: 15<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_PREVIOUS_HTML_ITEM = 0x04000000--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_ACTION_TYPE_PREVIOUS_HTML_ITEM = 0x04000000-End--> |

### ArkUI_AccessibilityEventType

```c
enum ArkUI_AccessibilityEventType
```

**Description**

Defines an enum for accessibility event types.

<!--Device-enum ArkUI_AccessibilityEventType--><!--Device-enum ArkUI_AccessibilityEventType-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

| Enum item | Description |
| -- | -- |
| ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_INVALID = 0 | Invalid event.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_INVALID = 0--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_INVALID = 0-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_CLICKED = 0x00000001 | Click event, sent after the UI component responds.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_CLICKED = 0x00000001--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_CLICKED = 0x00000001-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_LONG_CLICKED = 0x00000002 | Long click event, sent after the UI component responds.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_LONG_CLICKED = 0x00000002--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_LONG_CLICKED = 0x00000002-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_SELECTED = 0x00000004 | Selection event, sent after the UI component responds.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_SELECTED = 0x00000004--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_SELECTED = 0x00000004-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_TEXT_UPDATE = 0x00000010 | Text update event, sent when text is updated.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_TEXT_UPDATE = 0x00000010--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_TEXT_UPDATE = 0x00000010-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_PAGE_STATE_UPDATE = 0x00000020 | Page state update event, sent when the page transitions, switches, resizes, or moves.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_PAGE_STATE_UPDATE = 0x00000020--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_PAGE_STATE_UPDATE = 0x00000020-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_PAGE_CONTENT_UPDATE = 0x00000800 | Page content update event, sent when the page content changes.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_PAGE_CONTENT_UPDATE = 0x00000800--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_PAGE_CONTENT_UPDATE = 0x00000800-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_SCROLLED = 0x000001000 | Scrolled event, sent when a scrollable component experiences a scroll event.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_SCROLLED = 0x000001000--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_SCROLLED = 0x000001000-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_ACCESSIBILITY_FOCUSED = 0x00008000 | Accessibility focus event, sent after the UI component responds.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_ACCESSIBILITY_FOCUSED = 0x00008000--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_ACCESSIBILITY_FOCUSED = 0x00008000-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_ACCESSIBILITY_FOCUS_CLEARED = 0x00010000 | Accessibility focus cleared event, sent after the UI component responds.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_ACCESSIBILITY_FOCUS_CLEARED = 0x00010000--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_ACCESSIBILITY_FOCUS_CLEARED = 0x00010000-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_REQUEST_ACCESSIBILITY_FOCUS = 0x02000000 | FOcus request for a specific node.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_REQUEST_ACCESSIBILITY_FOCUS = 0x02000000--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_REQUEST_ACCESSIBILITY_FOCUS = 0x02000000-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_PAGE_OPEN = 0x20000000 | Page open event reported by the UI component.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_PAGE_OPEN = 0x20000000--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_PAGE_OPEN = 0x20000000-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_PAGE_CLOSE = 0x08000000 | Page close event reported by the UI component.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_PAGE_CLOSE = 0x08000000--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_PAGE_CLOSE = 0x08000000-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_ANNOUNCE_FOR_ACCESSIBILITY = 0x10000000 | Announcement event, indicating a request to proactively announce specified content.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_ANNOUNCE_FOR_ACCESSIBILITY = 0x10000000--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_ANNOUNCE_FOR_ACCESSIBILITY = 0x10000000-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_FOCUS_NODE_UPDATE = 0x10000001 | Focus update event, used for focus update scenarios.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_FOCUS_NODE_UPDATE = 0x10000001--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_EVENT_TYPE_FOCUS_NODE_UPDATE = 0x10000001-End--> |

### ArkUI_AcessbilityErrorCode

```c
enum ArkUI_AcessbilityErrorCode
```

**Description**

Enumerates the accessibility error codes.

<!--Device-enum ArkUI_AcessbilityErrorCode--><!--Device-enum ArkUI_AcessbilityErrorCode-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

| Enum item | Description |
| -- | -- |
| ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL = 0 | &nbsp;Success.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL = 0--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL = 0-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_RESULT_FAILED = -1 | &nbsp;Failure.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_RESULT_FAILED = -1--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_RESULT_FAILED = -1-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER = -2 | &nbsp;Invalid parameter.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER = -2--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER = -2-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_RESULT_OUT_OF_MEMORY = -3 | &nbsp;Out of memory.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_RESULT_OUT_OF_MEMORY = -3--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_RESULT_OUT_OF_MEMORY = -3-End--> |

### ArkUI_AccessibilitySearchMode

```c
enum ArkUI_AccessibilitySearchMode
```

**Description**

Defines an enum for the accessibility search modes.

<!--Device-enum ArkUI_AccessibilitySearchMode--><!--Device-enum ArkUI_AccessibilitySearchMode-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

| Enum item | Description |
| -- | -- |
| ARKUI_ACCESSIBILITY_NATIVE_SEARCH_MODE_PREFETCH_CURRENT = 0 | Search for current nodes.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_SEARCH_MODE_PREFETCH_CURRENT = 0--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_SEARCH_MODE_PREFETCH_CURRENT = 0-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_SEARCH_MODE_PREFETCH_PREDECESSORS = 1 << 0 | Search for parent nodes.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_SEARCH_MODE_PREFETCH_PREDECESSORS = 1 << 0--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_SEARCH_MODE_PREFETCH_PREDECESSORS = 1 << 0-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_SEARCH_MODE_PREFETCH_SIBLINGS = 1 << 1 | Search for sibling nodes.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_SEARCH_MODE_PREFETCH_SIBLINGS = 1 << 1--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_SEARCH_MODE_PREFETCH_SIBLINGS = 1 << 1-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_SEARCH_MODE_PREFETCH_CHILDREN = 1 << 2 | Search for child nodes at the next level.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_SEARCH_MODE_PREFETCH_CHILDREN = 1 << 2--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_SEARCH_MODE_PREFETCH_CHILDREN = 1 << 2-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_SEARCH_MODE_PREFETCH_RECURSIVE_CHILDREN = 1 << 3 | Search for all child nodes.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_SEARCH_MODE_PREFETCH_RECURSIVE_CHILDREN = 1 << 3--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_SEARCH_MODE_PREFETCH_RECURSIVE_CHILDREN = 1 << 3-End--> |

### ArkUI_AccessibilityFocusType

```c
enum ArkUI_AccessibilityFocusType
```

**Description**

Defines an enum for the accessibility focus types.

<!--Device-enum ArkUI_AccessibilityFocusType--><!--Device-enum ArkUI_AccessibilityFocusType-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

| Enum item | Description |
| -- | -- |
| ARKUI_ACCESSIBILITY_NATIVE_FOCUS_TYPE_INVALID = -1 | Invalid type.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_FOCUS_TYPE_INVALID = -1--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_FOCUS_TYPE_INVALID = -1-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_FOCUS_TYPE_INPUT = 1 << 0 | Input focus type.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_FOCUS_TYPE_INPUT = 1 << 0--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_FOCUS_TYPE_INPUT = 1 << 0-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_FOCUS_TYPE_ACCESSIBILITY = 1 << 1 | Accessibility focus type.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_FOCUS_TYPE_ACCESSIBILITY = 1 << 1--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_FOCUS_TYPE_ACCESSIBILITY = 1 << 1-End--> |

### ArkUI_AccessibilityFocusMoveDirection

```c
enum ArkUI_AccessibilityFocusMoveDirection
```

**Description**

Enumerates the directions for moving the accessibility focus.

<!--Device-enum ArkUI_AccessibilityFocusMoveDirection--><!--Device-enum ArkUI_AccessibilityFocusMoveDirection-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

| Enum item | Description |
| -- | -- |
| ARKUI_ACCESSIBILITY_NATIVE_DIRECTION_INVALID = 0 | Invalid direction.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_DIRECTION_INVALID = 0--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_DIRECTION_INVALID = 0-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_DIRECTION_UP = 0x00000001 | Up.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_DIRECTION_UP = 0x00000001--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_DIRECTION_UP = 0x00000001-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_DIRECTION_DOWN = 0x00000002 | Down.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_DIRECTION_DOWN = 0x00000002--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_DIRECTION_DOWN = 0x00000002-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_DIRECTION_LEFT = 0x00000004 | Left.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_DIRECTION_LEFT = 0x00000004--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_DIRECTION_LEFT = 0x00000004-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_DIRECTION_RIGHT = 0x00000008 | Right.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_DIRECTION_RIGHT = 0x00000008--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_DIRECTION_RIGHT = 0x00000008-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_DIRECTION_FORWARD = 0x00000010 | Forward.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_DIRECTION_FORWARD = 0x00000010--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_DIRECTION_FORWARD = 0x00000010-End--> |
| ARKUI_ACCESSIBILITY_NATIVE_DIRECTION_BACKWARD = 0x00000020 | Backward.<br><!--Device-ARKUI_ACCESSIBILITY_NATIVE_DIRECTION_BACKWARD = 0x00000020--><!--Device-ARKUI_ACCESSIBILITY_NATIVE_DIRECTION_BACKWARD = 0x00000020-End--> |


## Function description

### OH_ArkUI_AccessibilityProviderRegisterCallback()

```c
int32_t OH_ArkUI_AccessibilityProviderRegisterCallback(ArkUI_AccessibilityProvider* provider, ArkUI_AccessibilityProviderCallbacks* callbacks)
```

**Description**

Registers a callback for this <b>ArkUI_AccessibilityProvider</b> instance.

<!--Device-int32_t OH_ArkUI_AccessibilityProviderRegisterCallback(ArkUI_AccessibilityProvider* provider, ArkUI_AccessibilityProviderCallbacks* callbacks)--><!--Device-int32_t OH_ArkUI_AccessibilityProviderRegisterCallback(ArkUI_AccessibilityProvider* provider, ArkUI_AccessibilityProviderCallbacks* callbacks)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityProvider](capi-arkui-accessibility-arkui-accessibilityprovider.md)\* provider | Indicates the pointer to the <b>ArkUI_AccessibilityProvider</b> instance. |
| [ArkUI_AccessibilityProviderCallbacks](capi-arkui-accessibility-arkui-accessibilityprovidercallbacks.md)\* callbacks | Indicates the pointer to the <b>GetAccessibilityNodeCursorPosition</b> callback. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityProviderRegisterCallbackWithInstance()

```c
int32_t OH_ArkUI_AccessibilityProviderRegisterCallbackWithInstance(const char* instanceId, ArkUI_AccessibilityProvider* provider, ArkUI_AccessibilityProviderCallbacksWithInstance* callbacks)
```

**Description**

Registers a callback with instance for this <b>ArkUI_AccessibilityProvider</b> instance.

<!--Device-int32_t OH_ArkUI_AccessibilityProviderRegisterCallbackWithInstance(const char* instanceId, ArkUI_AccessibilityProvider* provider, ArkUI_AccessibilityProviderCallbacksWithInstance* callbacks)--><!--Device-int32_t OH_ArkUI_AccessibilityProviderRegisterCallbackWithInstance(const char* instanceId, ArkUI_AccessibilityProvider* provider, ArkUI_AccessibilityProviderCallbacksWithInstance* callbacks)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char\* instanceId | Indicates ID of third-party framework instance. |
| [ArkUI_AccessibilityProvider](capi-arkui-accessibility-arkui-accessibilityprovider.md)\* provider | Indicates the pointer to the <b>ArkUI_AccessibilityProvider</b> instance. |
| [ArkUI_AccessibilityProviderCallbacksWithInstance](capi-arkui-accessibility-arkui-accessibilityprovidercallbackswithinstance.md)\* callbacks | Indicates the pointer to the <b>ArkUI_AccessibilityProviderCallbacksWithInstance</b> callback. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_SendAccessibilityAsyncEvent()

```c
void OH_ArkUI_SendAccessibilityAsyncEvent(ArkUI_AccessibilityProvider* provider, ArkUI_AccessibilityEventInfo* eventInfo, void (*callback)(int32_t errorCode))
```

**Description**

Sends accessibility event information.

<!--Device-void OH_ArkUI_SendAccessibilityAsyncEvent(ArkUI_AccessibilityProvider* provider, ArkUI_AccessibilityEventInfo* eventInfo, void (*callback)(int32_t errorCode))--><!--Device-void OH_ArkUI_SendAccessibilityAsyncEvent(ArkUI_AccessibilityProvider* provider, ArkUI_AccessibilityEventInfo* eventInfo, void (*callback)(int32_t errorCode))-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityProvider](capi-arkui-accessibility-arkui-accessibilityprovider.md)\* provider | Indicates the pointer to the <b>ArkUI_AccessibilityProvider</b> instance. |
| [ArkUI_AccessibilityEventInfo](capi-arkui-accessibility-arkui-accessibilityeventinfo.md)\* eventInfo | Indicates the pointer to the accessibility event information. |
| void (\*callback)(int32_t errorCode) | Indicates the pointer to the callback that is called after the event is sent. |

### OH_ArkUI_AddAndGetAccessibilityElementInfo()

```c
ArkUI_AccessibilityElementInfo* OH_ArkUI_AddAndGetAccessibilityElementInfo(ArkUI_AccessibilityElementInfoList* list)
```

**Description**

Adds and obtains the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-ArkUI_AccessibilityElementInfo* OH_ArkUI_AddAndGetAccessibilityElementInfo(ArkUI_AccessibilityElementInfoList* list)--><!--Device-ArkUI_AccessibilityElementInfo* OH_ArkUI_AddAndGetAccessibilityElementInfo(ArkUI_AccessibilityElementInfoList* list)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfoList](capi-arkui-accessibility-arkui-accessibilityelementinfolist.md)\* list | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfoList</b> object. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo\*](capi-arkui-accessibility-arkui-accessibilityelementinfo.md) | Returns the pointer to the <b>ArkUI_AccessibilityElementInfo</b> object. |

### OH_ArkUI_AccessibilityElementInfoSetElementId()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetElementId(ArkUI_AccessibilityElementInfo* elementInfo, int32_t elementId)
```

**Description**

Sets the element ID for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetElementId(ArkUI_AccessibilityElementInfo* elementInfo, int32_t elementId)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetElementId(ArkUI_AccessibilityElementInfo* elementInfo, int32_t elementId)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| int32_t elementId | Indicates the element ID. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetParentId()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetParentId(ArkUI_AccessibilityElementInfo* elementInfo, int32_t parentId)
```

**Description**

Sets the parent ID for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetParentId(ArkUI_AccessibilityElementInfo* elementInfo, int32_t parentId)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetParentId(ArkUI_AccessibilityElementInfo* elementInfo, int32_t parentId)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| int32_t parentId | Indicates the parent ID. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetComponentType()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetComponentType(ArkUI_AccessibilityElementInfo* elementInfo, const char* componentType)
```

**Description**

Sets the component type for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetComponentType(ArkUI_AccessibilityElementInfo* elementInfo, const char* componentType)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetComponentType(ArkUI_AccessibilityElementInfo* elementInfo, const char* componentType)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| const char\* componentType | Indicates the component type. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetContents()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetContents(ArkUI_AccessibilityElementInfo* elementInfo, const char* contents)
```

**Description**

Sets the component content for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetContents(ArkUI_AccessibilityElementInfo* elementInfo, const char* contents)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetContents(ArkUI_AccessibilityElementInfo* elementInfo, const char* contents)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| const char\* contents | Indicates the component content. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetHintText()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetHintText(ArkUI_AccessibilityElementInfo* elementInfo, const char* hintText)
```

**Description**

Sets the hint text for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetHintText(ArkUI_AccessibilityElementInfo* elementInfo, const char* hintText)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetHintText(ArkUI_AccessibilityElementInfo* elementInfo, const char* hintText)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| const char\* hintText | Indicates the hint text. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetAccessibilityText()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityText(ArkUI_AccessibilityElementInfo* elementInfo, const char* accessibilityText)
```

**Description**

Sets the accessibility text for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityText(ArkUI_AccessibilityElementInfo* elementInfo, const char* accessibilityText)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityText(ArkUI_AccessibilityElementInfo* elementInfo, const char* accessibilityText)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| const char\* accessibilityText | Indicates the accessibility text. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetAccessibilityDescription()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityDescription(ArkUI_AccessibilityElementInfo* elementInfo, const char* accessibilityDescription)
```

**Description**

Sets the accessibility description for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityDescription(ArkUI_AccessibilityElementInfo* elementInfo, const char* accessibilityDescription)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityDescription(ArkUI_AccessibilityElementInfo* elementInfo, const char* accessibilityDescription)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| const char\* accessibilityDescription | Indicates the accessibility description. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetChildNodeIds()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetChildNodeIds(ArkUI_AccessibilityElementInfo* elementInfo, int32_t childCount, int64_t* childNodeIds)
```

**Description**

Set the number of child nodes and child node IDs for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetChildNodeIds(ArkUI_AccessibilityElementInfo* elementInfo, int32_t childCount, int64_t* childNodeIds)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetChildNodeIds(ArkUI_AccessibilityElementInfo* elementInfo, int32_t childCount, int64_t* childNodeIds)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| int32_t childCount | Indicates the number of child nodes. |
| int64_t\* childNodeIds | Indicates an array of child node IDs. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetOperationActions()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetOperationActions(ArkUI_AccessibilityElementInfo* elementInfo, int32_t operationCount, ArkUI_AccessibleAction* operationActions)
```

**Description**

Sets the operation actions for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetOperationActions(ArkUI_AccessibilityElementInfo* elementInfo, int32_t operationCount, ArkUI_AccessibleAction* operationActions)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetOperationActions(ArkUI_AccessibilityElementInfo* elementInfo, int32_t operationCount, ArkUI_AccessibleAction* operationActions)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| int32_t operationCount | Indicates the operation count. |
| [ArkUI_AccessibleAction](capi-arkui-accessibility-arkui-accessibleaction.md)\* operationActions | Indicates the operation actions. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetScreenRect()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetScreenRect(ArkUI_AccessibilityElementInfo* elementInfo, ArkUI_AccessibleRect* screenRect)
```

**Description**

Sets the screen area for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetScreenRect(ArkUI_AccessibilityElementInfo* elementInfo, ArkUI_AccessibleRect* screenRect)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetScreenRect(ArkUI_AccessibilityElementInfo* elementInfo, ArkUI_AccessibleRect* screenRect)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [ArkUI_AccessibleRect](capi-arkui-accessibility-arkui-accessiblerect.md)\* screenRect | Indicates the screen area. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetCheckable()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetCheckable(ArkUI_AccessibilityElementInfo* elementInfo, bool checkable)
```

**Description**

Sets whether the element is checkable for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetCheckable(ArkUI_AccessibilityElementInfo* elementInfo, bool checkable)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetCheckable(ArkUI_AccessibilityElementInfo* elementInfo, bool checkable)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| bool checkable | Indicates whether the element is checkable. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetChecked()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetChecked(ArkUI_AccessibilityElementInfo* elementInfo, bool checked)
```

**Description**

Sets whether the element is checked for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetChecked(ArkUI_AccessibilityElementInfo* elementInfo, bool checked)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetChecked(ArkUI_AccessibilityElementInfo* elementInfo, bool checked)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| bool checked | Indicates whether the element is checked. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetFocusable()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetFocusable(ArkUI_AccessibilityElementInfo* elementInfo, bool focusable)
```

**Description**

Sets whether the element is focusable for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetFocusable(ArkUI_AccessibilityElementInfo* elementInfo, bool focusable)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetFocusable(ArkUI_AccessibilityElementInfo* elementInfo, bool focusable)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| bool focusable | Indicates whether the element is focusable. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetFocused()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetFocused(ArkUI_AccessibilityElementInfo* elementInfo, bool isFocused)
```

**Description**

Sets whether the element is focused for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetFocused(ArkUI_AccessibilityElementInfo* elementInfo, bool isFocused)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetFocused(ArkUI_AccessibilityElementInfo* elementInfo, bool isFocused)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| bool isFocused | Indicates whether the element is focused. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetVisible()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetVisible(ArkUI_AccessibilityElementInfo* elementInfo, bool isVisible)
```

**Description**

Sets whether the element is visible for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetVisible(ArkUI_AccessibilityElementInfo* elementInfo, bool isVisible)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetVisible(ArkUI_AccessibilityElementInfo* elementInfo, bool isVisible)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| bool isVisible | Indicates whether the element is visible. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetAccessibilityFocused()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityFocused(ArkUI_AccessibilityElementInfo* elementInfo, bool accessibilityFocused)
```

**Description**

Sets the accessibility focus state for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityFocused(ArkUI_AccessibilityElementInfo* elementInfo, bool accessibilityFocused)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityFocused(ArkUI_AccessibilityElementInfo* elementInfo, bool accessibilityFocused)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| bool accessibilityFocused | Indicates whether the element has accessibility focus. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetSelected()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetSelected(ArkUI_AccessibilityElementInfo* elementInfo, bool selected)
```

**Description**

Sets whether the element is selected for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetSelected(ArkUI_AccessibilityElementInfo* elementInfo, bool selected)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetSelected(ArkUI_AccessibilityElementInfo* elementInfo, bool selected)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| bool selected | Indicates whether the element is selected. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetClickable()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetClickable(ArkUI_AccessibilityElementInfo* elementInfo, bool clickable)
```

**Description**

Sets whether the element is clickable for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetClickable(ArkUI_AccessibilityElementInfo* elementInfo, bool clickable)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetClickable(ArkUI_AccessibilityElementInfo* elementInfo, bool clickable)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| bool clickable | Indicates whether the element is clickable. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetLongClickable()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetLongClickable(ArkUI_AccessibilityElementInfo* elementInfo, bool longClickable)
```

**Description**

Sets whether the element is long clickable for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetLongClickable(ArkUI_AccessibilityElementInfo* elementInfo, bool longClickable)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetLongClickable(ArkUI_AccessibilityElementInfo* elementInfo, bool longClickable)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| bool longClickable | Indicates whether the element is long clickable. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetEnabled()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetEnabled(ArkUI_AccessibilityElementInfo* elementInfo, bool isEnabled)
```

**Description**

Sets whether the element is enabled for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetEnabled(ArkUI_AccessibilityElementInfo* elementInfo, bool isEnabled)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetEnabled(ArkUI_AccessibilityElementInfo* elementInfo, bool isEnabled)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| bool isEnabled | Indicates whether the element is enabled. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetIsPassword()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetIsPassword(ArkUI_AccessibilityElementInfo* elementInfo, bool isPassword)
```

**Description**

Sets whether the element is a password for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetIsPassword(ArkUI_AccessibilityElementInfo* elementInfo, bool isPassword)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetIsPassword(ArkUI_AccessibilityElementInfo* elementInfo, bool isPassword)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| bool isPassword | Indicates whether the element is a password. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetScrollable()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetScrollable(ArkUI_AccessibilityElementInfo* elementInfo, bool scrollable)
```

**Description**

Sets whether the element is scrollable for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetScrollable(ArkUI_AccessibilityElementInfo* elementInfo, bool scrollable)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetScrollable(ArkUI_AccessibilityElementInfo* elementInfo, bool scrollable)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| bool scrollable | Indicates whether the element is scrollable. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetEditable()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetEditable(ArkUI_AccessibilityElementInfo* elementInfo, bool editable)
```

**Description**

Sets whether the element is editable for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetEditable(ArkUI_AccessibilityElementInfo* elementInfo, bool editable)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetEditable(ArkUI_AccessibilityElementInfo* elementInfo, bool editable)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| bool editable | Indicates whether the element is editable. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetIsHint()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetIsHint(ArkUI_AccessibilityElementInfo* elementInfo, bool isHint)
```

**Description**

Sets whether the element is a hint for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetIsHint(ArkUI_AccessibilityElementInfo* elementInfo, bool isHint)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetIsHint(ArkUI_AccessibilityElementInfo* elementInfo, bool isHint)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| bool isHint | Indicates whether the element is a hint. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetRangeInfo()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetRangeInfo(ArkUI_AccessibilityElementInfo* elementInfo, ArkUI_AccessibleRangeInfo* rangeInfo)
```

**Description**

Sets the range information for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetRangeInfo(ArkUI_AccessibilityElementInfo* elementInfo, ArkUI_AccessibleRangeInfo* rangeInfo)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetRangeInfo(ArkUI_AccessibilityElementInfo* elementInfo, ArkUI_AccessibleRangeInfo* rangeInfo)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [ArkUI_AccessibleRangeInfo](capi-arkui-accessibility-arkui-accessiblerangeinfo.md)\* rangeInfo | Indicates the range information. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetGridInfo()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetGridInfo(ArkUI_AccessibilityElementInfo* elementInfo, ArkUI_AccessibleGridInfo* gridInfo)
```

**Description**

Sets the grid information for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetGridInfo(ArkUI_AccessibilityElementInfo* elementInfo, ArkUI_AccessibleGridInfo* gridInfo)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetGridInfo(ArkUI_AccessibilityElementInfo* elementInfo, ArkUI_AccessibleGridInfo* gridInfo)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [ArkUI_AccessibleGridInfo](capi-arkui-accessibility-arkui-accessiblegridinfo.md)\* gridInfo | Indicates the grid information. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetGridItemInfo()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetGridItemInfo(ArkUI_AccessibilityElementInfo* elementInfo, ArkUI_AccessibleGridItemInfo* gridItem)
```

**Description**

Sets the grid item for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetGridItemInfo(ArkUI_AccessibilityElementInfo* elementInfo, ArkUI_AccessibleGridItemInfo* gridItem)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetGridItemInfo(ArkUI_AccessibilityElementInfo* elementInfo, ArkUI_AccessibleGridItemInfo* gridItem)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| [ArkUI_AccessibleGridItemInfo](capi-arkui-accessibility-arkui-accessiblegriditeminfo.md)\* gridItem | Indicates the grid item. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetSelectedTextStart()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetSelectedTextStart(ArkUI_AccessibilityElementInfo* elementInfo, int32_t selectedTextStart)
```

**Description**

Sets the starting index of the selected text for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetSelectedTextStart(ArkUI_AccessibilityElementInfo* elementInfo, int32_t selectedTextStart)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetSelectedTextStart(ArkUI_AccessibilityElementInfo* elementInfo, int32_t selectedTextStart)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| int32_t selectedTextStart | Indicates the starting index of the selected text |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetSelectedTextEnd()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetSelectedTextEnd(ArkUI_AccessibilityElementInfo* elementInfo, int32_t selectedTextEnd)
```

**Description**

Sets the end index of the selected text for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetSelectedTextEnd(ArkUI_AccessibilityElementInfo* elementInfo, int32_t selectedTextEnd)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetSelectedTextEnd(ArkUI_AccessibilityElementInfo* elementInfo, int32_t selectedTextEnd)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| int32_t selectedTextEnd | Indicates the end index of the selected text |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetCurrentItemIndex()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetCurrentItemIndex(ArkUI_AccessibilityElementInfo* elementInfo, int32_t currentItemIndex)
```

**Description**

Sets the index of the currently selected item for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetCurrentItemIndex(ArkUI_AccessibilityElementInfo* elementInfo, int32_t currentItemIndex)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetCurrentItemIndex(ArkUI_AccessibilityElementInfo* elementInfo, int32_t currentItemIndex)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| int32_t currentItemIndex | Indicates the index of the currently selected item. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetStartItemIndex()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetStartItemIndex(ArkUI_AccessibilityElementInfo* elementInfo, int32_t startItemIndex)
```

**Description**

Sets the index of the first item for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetStartItemIndex(ArkUI_AccessibilityElementInfo* elementInfo, int32_t startItemIndex)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetStartItemIndex(ArkUI_AccessibilityElementInfo* elementInfo, int32_t startItemIndex)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| int32_t startItemIndex | Indicates the index of the first item. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetEndItemIndex()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetEndItemIndex(ArkUI_AccessibilityElementInfo* elementInfo, int32_t endItemIndex)
```

**Description**

Sets the index of the last item for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetEndItemIndex(ArkUI_AccessibilityElementInfo* elementInfo, int32_t endItemIndex)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetEndItemIndex(ArkUI_AccessibilityElementInfo* elementInfo, int32_t endItemIndex)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| int32_t endItemIndex | Indicates the index of the last item. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetItemCount()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetItemCount(ArkUI_AccessibilityElementInfo* elementInfo, int32_t itemCount)
```

**Description**

Sets the number of items for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetItemCount(ArkUI_AccessibilityElementInfo* elementInfo, int32_t itemCount)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetItemCount(ArkUI_AccessibilityElementInfo* elementInfo, int32_t itemCount)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| int32_t itemCount | Indicates the number of items. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetAccessibilityOffset()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityOffset(ArkUI_AccessibilityElementInfo* elementInfo, int32_t offset)
```

**Description**

Sets the offset for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityOffset(ArkUI_AccessibilityElementInfo* elementInfo, int32_t offset)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityOffset(ArkUI_AccessibilityElementInfo* elementInfo, int32_t offset)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| int32_t offset | Indicates the scroll pixel offset relative to the top of the element. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetAccessibilityGroup()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityGroup(ArkUI_AccessibilityElementInfo* elementInfo, bool accessibilityGroup)
```

**Description**

Sets the accessibility group for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityGroup(ArkUI_AccessibilityElementInfo* elementInfo, bool accessibilityGroup)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityGroup(ArkUI_AccessibilityElementInfo* elementInfo, bool accessibilityGroup)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| bool accessibilityGroup | Indicates the accessibility group. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetAccessibilityLevel()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityLevel(ArkUI_AccessibilityElementInfo* elementInfo, const char* accessibilityLevel)
```

**Description**

Sets the accessibility level for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityLevel(ArkUI_AccessibilityElementInfo* elementInfo, const char* accessibilityLevel)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityLevel(ArkUI_AccessibilityElementInfo* elementInfo, const char* accessibilityLevel)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| const char\* accessibilityLevel | Indicates the accessibility level. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetZIndex()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetZIndex(ArkUI_AccessibilityElementInfo* elementInfo, int32_t zIndex)
```

**Description**

Sets the z-index for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetZIndex(ArkUI_AccessibilityElementInfo* elementInfo, int32_t zIndex)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetZIndex(ArkUI_AccessibilityElementInfo* elementInfo, int32_t zIndex)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| int32_t zIndex | Indicates the z-index value. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetAccessibilityOpacity()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityOpacity(ArkUI_AccessibilityElementInfo* elementInfo, float opacity)
```

**Description**

Sets the opacity for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityOpacity(ArkUI_AccessibilityElementInfo* elementInfo, float opacity)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetAccessibilityOpacity(ArkUI_AccessibilityElementInfo* elementInfo, float opacity)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| float opacity | Indicates the opacity. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetBackgroundColor()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetBackgroundColor(ArkUI_AccessibilityElementInfo* elementInfo, const char* backgroundColor)
```

**Description**

Sets the background color for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetBackgroundColor(ArkUI_AccessibilityElementInfo* elementInfo, const char* backgroundColor)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetBackgroundColor(ArkUI_AccessibilityElementInfo* elementInfo, const char* backgroundColor)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| const char\* backgroundColor | Indicates the background color. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetBackgroundImage()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetBackgroundImage(ArkUI_AccessibilityElementInfo* elementInfo, const char* backgroundImage)
```

**Description**

Sets the background image for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetBackgroundImage(ArkUI_AccessibilityElementInfo* elementInfo, const char* backgroundImage)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetBackgroundImage(ArkUI_AccessibilityElementInfo* elementInfo, const char* backgroundImage)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| const char\* backgroundImage | Indicates the backgroundImage. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetBlur()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetBlur(ArkUI_AccessibilityElementInfo* elementInfo, const char* blur)
```

**Description**

Sets the blur effect for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetBlur(ArkUI_AccessibilityElementInfo* elementInfo, const char* blur)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetBlur(ArkUI_AccessibilityElementInfo* elementInfo, const char* blur)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| const char\* blur | Indicates the blur effect. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityElementInfoSetHitTestBehavior()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetHitTestBehavior(ArkUI_AccessibilityElementInfo* elementInfo, const char* hitTestBehavior)
```

**Description**

Sets the hit test behavior for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetHitTestBehavior(ArkUI_AccessibilityElementInfo* elementInfo, const char* hitTestBehavior)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetHitTestBehavior(ArkUI_AccessibilityElementInfo* elementInfo, const char* hitTestBehavior)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| const char\* hitTestBehavior | Indicates the hit test behavior. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_CreateAccessibilityElementInfo()

```c
ArkUI_AccessibilityElementInfo* OH_ArkUI_CreateAccessibilityElementInfo(void)
```

**Description**

Creates an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-ArkUI_AccessibilityElementInfo* OH_ArkUI_CreateAccessibilityElementInfo(void)--><!--Device-ArkUI_AccessibilityElementInfo* OH_ArkUI_CreateAccessibilityElementInfo(void)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo\*](capi-arkui-accessibility-arkui-accessibilityelementinfo.md) | Returns the <b>ArkUI_AccessibilityElementInfo</b> object, or NULL if it fails to create. The possible reason for failure is that the memory error occurred during object creation. |

### OH_ArkUI_DestoryAccessibilityElementInfo()

```c
void OH_ArkUI_DestoryAccessibilityElementInfo(ArkUI_AccessibilityElementInfo* elementInfo)
```

**Description**

Destroys an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-void OH_ArkUI_DestoryAccessibilityElementInfo(ArkUI_AccessibilityElementInfo* elementInfo)--><!--Device-void OH_ArkUI_DestoryAccessibilityElementInfo(ArkUI_AccessibilityElementInfo* elementInfo)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to the <b>ArkUI_AccessibilityElementInfo</b> object to destroy. |

### OH_ArkUI_CreateAccessibilityEventInfo()

```c
ArkUI_AccessibilityEventInfo* OH_ArkUI_CreateAccessibilityEventInfo(void)
```

**Description**

Creates an <b>ArkUI_AccessibilityEventInfo</b> object.

<!--Device-ArkUI_AccessibilityEventInfo* OH_ArkUI_CreateAccessibilityEventInfo(void)--><!--Device-ArkUI_AccessibilityEventInfo* OH_ArkUI_CreateAccessibilityEventInfo(void)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_AccessibilityEventInfo\*](capi-arkui-accessibility-arkui-accessibilityeventinfo.md) | Returns the <b>ArkUI_AccessibilityEventInfo</b> object, or NULL if it fails to create. The possible reason for failure is that the memory error occurred during object creation. |

### OH_ArkUI_DestoryAccessibilityEventInfo()

```c
void OH_ArkUI_DestoryAccessibilityEventInfo(ArkUI_AccessibilityEventInfo* eventInfo)
```

**Description**

Destroys an <b>ArkUI_AccessibilityEventInfo</b> object.

<!--Device-void OH_ArkUI_DestoryAccessibilityEventInfo(ArkUI_AccessibilityEventInfo* eventInfo)--><!--Device-void OH_ArkUI_DestoryAccessibilityEventInfo(ArkUI_AccessibilityEventInfo* eventInfo)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityEventInfo](capi-arkui-accessibility-arkui-accessibilityeventinfo.md)\* eventInfo | Indicates the pointer to the <b>ArkUI_AccessibilityEventInfo</b> object to destroy. |

### OH_ArkUI_AccessibilityEventSetEventType()

```c
int32_t OH_ArkUI_AccessibilityEventSetEventType(ArkUI_AccessibilityEventInfo* eventInfo, ArkUI_AccessibilityEventType eventType)
```

**Description**

Sets the event type for an <b>ArkUI_AccessibilityEventInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityEventSetEventType(ArkUI_AccessibilityEventInfo* eventInfo, ArkUI_AccessibilityEventType eventType)--><!--Device-int32_t OH_ArkUI_AccessibilityEventSetEventType(ArkUI_AccessibilityEventInfo* eventInfo, ArkUI_AccessibilityEventType eventType)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityEventInfo](capi-arkui-accessibility-arkui-accessibilityeventinfo.md)\* eventInfo | Indicates the pointer to an <b>ArkUI_AccessibilityEventInfo</b> object. |
| [ArkUI_AccessibilityEventType](capi-native-interface-accessibility-h.md#arkui_accessibilityeventtype) eventType | Indicates the event type. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityEventSetTextAnnouncedForAccessibility()

```c
int32_t OH_ArkUI_AccessibilityEventSetTextAnnouncedForAccessibility(ArkUI_AccessibilityEventInfo* eventInfo, const char* textAnnouncedForAccessibility)
```

**Description**

Sets the text announced for accessibility for an <b>ArkUI_AccessibilityEventInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityEventSetTextAnnouncedForAccessibility(ArkUI_AccessibilityEventInfo* eventInfo, const char* textAnnouncedForAccessibility)--><!--Device-int32_t OH_ArkUI_AccessibilityEventSetTextAnnouncedForAccessibility(ArkUI_AccessibilityEventInfo* eventInfo, const char* textAnnouncedForAccessibility)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityEventInfo](capi-arkui-accessibility-arkui-accessibilityeventinfo.md)\* eventInfo | Indicates the pointer to an <b>ArkUI_AccessibilityEventInfo</b> object. |
| const char\* textAnnouncedForAccessibility | Indicates the text announced for accessibility. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityEventSetRequestFocusId()

```c
int32_t OH_ArkUI_AccessibilityEventSetRequestFocusId(ArkUI_AccessibilityEventInfo* eventInfo, int32_t requestFocusId)
```

**Description**

Sets the request focus ID for an <b>ArkUI_AccessibilityEventInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityEventSetRequestFocusId(ArkUI_AccessibilityEventInfo* eventInfo, int32_t requestFocusId)--><!--Device-int32_t OH_ArkUI_AccessibilityEventSetRequestFocusId(ArkUI_AccessibilityEventInfo* eventInfo, int32_t requestFocusId)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityEventInfo](capi-arkui-accessibility-arkui-accessibilityeventinfo.md)\* eventInfo | Indicates the pointer to an <b>ArkUI_AccessibilityEventInfo</b> object. |
| int32_t requestFocusId | Indicates the request focus ID. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_AccessibilityEventSetElementInfo()

```c
int32_t OH_ArkUI_AccessibilityEventSetElementInfo(ArkUI_AccessibilityEventInfo* eventInfo, ArkUI_AccessibilityElementInfo* elementInfo)
```

**Description**

Sets the element information for an <b>ArkUI_AccessibilityEventInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityEventSetElementInfo(ArkUI_AccessibilityEventInfo* eventInfo, ArkUI_AccessibilityElementInfo* elementInfo)--><!--Device-int32_t OH_ArkUI_AccessibilityEventSetElementInfo(ArkUI_AccessibilityEventInfo* eventInfo, ArkUI_AccessibilityElementInfo* elementInfo)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityEventInfo](capi-arkui-accessibility-arkui-accessibilityeventinfo.md)\* eventInfo | Indicates the pointer to an <b>ArkUI_AccessibilityEventInfo</b> object. |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_FindAccessibilityActionArgumentByKey()

```c
int32_t OH_ArkUI_FindAccessibilityActionArgumentByKey(ArkUI_AccessibilityActionArguments* arguments, const char* key, char** value)
```

**Description**

Obtains the value of a key from an <b>ArkUI_AccessibilityActionArguments</b> object.

<!--Device-int32_t OH_ArkUI_FindAccessibilityActionArgumentByKey(ArkUI_AccessibilityActionArguments* arguments, const char* key, char** value)--><!--Device-int32_t OH_ArkUI_FindAccessibilityActionArgumentByKey(ArkUI_AccessibilityActionArguments* arguments, const char* key, char** value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityActionArguments](capi-arkui-accessibility-arkui-accessibilityactionarguments.md)\* arguments | Indicates the pointer to an <b>ArkUI_AccessibilityActionArguments</b> object. |
| const char\* key | Indicates the key. |
| char\*\* value | Indicates the value. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_NativeModule_GetNativeAccessibilityProvider()

```c
int32_t OH_ArkUI_NativeModule_GetNativeAccessibilityProvider(ArkUI_NodeHandle* node, ArkUI_AccessibilityProvider** provider)
```

**Description**

Obtains the pointer to the <b> ArkUI_AccessibilityProvider</b> instance of this <b>ArkUI_NodeHandle</b> instance.

<!--Device-int32_t OH_ArkUI_NativeModule_GetNativeAccessibilityProvider(ArkUI_NodeHandle* node, ArkUI_AccessibilityProvider** provider)--><!--Device-int32_t OH_ArkUI_NativeModule_GetNativeAccessibilityProvider(ArkUI_NodeHandle* node, ArkUI_AccessibilityProvider** provider)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_NodeHandle](capi-arkui-nativemodule-arkui-node8h.md)\* node | Indicates the pointer to the <b>ArkUI_NodeHandle</b> instance. |
| [ArkUI_AccessibilityProvider](capi-arkui-accessibility-arkui-accessibilityprovider.md)\*\* provider | Indicates the pointer to the <b>ArkUI_AccessibilityProvider</b> instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns the result code. Returns <b>ARKUI_ERROR_CODE_NO_ERROR<b> if the operation is successful. Returns <b>ARKUI_ERROR_CODE_PARAM_INVALID<b> if a parameter error occurs:1. node or provider is nullptr. 2. the type of node is not ARKUI_NODE_CUSTOM. |

### OH_ArkUI_AccessibilityElementInfoSetComponentIdentifier()

```c
int32_t OH_ArkUI_AccessibilityElementInfoSetComponentIdentifier(ArkUI_AccessibilityElementInfo* elementInfo, const char* identifier)
```

**Description**

Sets the component identifier for an <b>ArkUI_AccessibilityElementInfo</b> object.

<!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetComponentIdentifier(ArkUI_AccessibilityElementInfo* elementInfo, const char* identifier)--><!--Device-int32_t OH_ArkUI_AccessibilityElementInfoSetComponentIdentifier(ArkUI_AccessibilityElementInfo* elementInfo, const char* identifier)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md)\* elementInfo | Indicates the pointer to an <b>ArkUI_AccessibilityElementInfo</b> object. |
| const char\* identifier | Indicates the component identifier. A string up to 1024 bytes. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_SUCCESSFUL](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if the operation is successful. Returns [ARKUI_ACCESSIBILITY_NATIVE_RESULT_BAD_PARAMETER](capi-native-interface-accessibility-h.md#arkui_acessbilityerrorcode) if a parameter is incorrect. |

### OH_ArkUI_Accessibility_BindExportTree()

```c
int32_t OH_ArkUI_Accessibility_BindExportTree(ArkUI_NodeHandle owner, int64_t bindId, ArkUI_NodeHandle exportedRoot)
```

**Description**

Binds an external ArkUI sub-tree to the third-party framework's accessibility tree at the specified placeholder node.<br> When a third-party framework (for example, CMP) renders pages using RenderNode and has mixed ArkUI native components on the RenderNode tree, those ArkUI native components form an external sub-tree that is not accessible to the accessibility service. This function binds the external ArkUI sub-tree to a placeholder node in the third-party framework's accessibility tree, so that accessibility focus traversal can enter the mixed ArkUI sub-tree, traverse through its internal components, and then return to the third-party framework's accessibility tree to continue traversal.<br> This API must be called on the UI main thread. The call is executed synchronously, does not invoke any callbacks back into the caller, and must not be called from a signal handler. If the third-party framework's accessibility tree has not yet been registered with the accessibility service when this API is called, the binding takes effect asynchronously once that registration completes.<br> Bindings are identified by the (owner, bindId) pair. Multiple bindings with different bindId values on the same owner are supported, and each exported sub-tree can have at most one active binding. Calling this API again with the same (owner, bindId) pair neither replaces nor merges the binding: the existing binding is kept unchanged and [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) is returned; binding an exportedRoot that already has an active binding is rejected with [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode). After [OH_ArkUI_Accessibility_UnbindExportTree](capi-native-interface-accessibility-h.md#oh_arkui_accessibility_unbindexporttree) completes, the bound sub-tree is fully detached from the accessibility tree, all binding resources are released, and binding the same (owner, bindId) pair again performs the complete registration flow.

<!--Device-int32_t OH_ArkUI_Accessibility_BindExportTree(ArkUI_NodeHandle owner, int64_t bindId, ArkUI_NodeHandle exportedRoot)--><!--Device-int32_t OH_ArkUI_Accessibility_BindExportTree(ArkUI_NodeHandle owner, int64_t bindId, ArkUI_NodeHandle exportedRoot)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_NodeHandle](capi-arkui-nativemodule-arkui-node8h.md) owner | [in] Pointer to the ArkUI host node of the third-party framework. This is the node in the RenderNode tree where the third-party framework is mounted (for example, an XComponent or Custom node). The node must be a valid ArkUI_NodeHandle. The handle is borrowed, not retained: this API does not take ownership of the node or extend its lifetime. If the node is destroyed or replaced while the binding exists, the binding becomes inactive immediately (the accessibility service no longer traverses into the bound sub-tree); its remaining internal resources are released when the host window is destroyed. To keep the binding effective, the node must remain valid until [OH_ArkUI_Accessibility_UnbindExportTree](capi-native-interface-accessibility-h.md#oh_arkui_accessibility_unbindexporttree) is called. |
| int64_t bindId | [in] Accessibility ID of the placeholder node in the third-party framework's internal accessibility tree. This is the node in the third-party framework's accessibility tree where the mixed ArkUI sub-tree is to be mounted. When the accessibility service traverses to this node, it will enter the bound ArkUI sub-tree. The value is the accessibility ID assigned by the third-party framework to that node; any such ID is accepted and no values are reserved. The ID must identify an existing node of the third-party framework's accessibility tree, but the node does not need to have been reported to the accessibility service when this API is called — the binding takes effect once the third-party tree is registered. The ID must be unique among the active bindings of the same owner. |
| [ArkUI_NodeHandle](capi-arkui-nativemodule-arkui-node8h.md) exportedRoot | [in] Pointer to the root node of the mixed ArkUI sub-tree to be bound. This node and its descendants will be registered as a sub-tree in the accessibility tree under the placeholder node specified by bindId. The handle is borrowed, not retained: this API does not take ownership of the node or extend its lifetime. If the node is destroyed or replaced while the binding exists, the binding becomes inactive immediately; its remaining internal resources are released when [OH_ArkUI_Accessibility_UnbindExportTree](capi-native-interface-accessibility-h.md#oh_arkui_accessibility_unbindexporttree) is called with the same (owner, bindId) pair or the host window is destroyed. To keep the binding effective, the node and its sub-tree must remain valid until [OH_ArkUI_Accessibility_UnbindExportTree](capi-native-interface-accessibility-h.md#oh_arkui_accessibility_unbindexporttree) is called. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>Status code.</li> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs.</li> <li><br>Parameter error: 1. The input parameter **owner** or **exportedRoot** is a null pointer or an invalid handle.</li> <li><br>2. The **exportedRoot** already has an active binding.</li> <li><br>Both errors are deterministic validation results with no side effects: no binding is created and existing bindings are not modified. After correcting the arguments (for error 2, call [OH_ArkUI_Accessibility_UnbindExportTree](capi-native-interface-accessibility-h.md#oh_arkui_accessibility_unbindexporttree) first or use another sub-tree), the call can be retried safely.</li> </ul> |

**Reference**:

[OH_ArkUI_Accessibility_UnbindExportTree](capi-native-interface-accessibility-h.md#oh_arkui_accessibility_unbindexporttree)


### OH_ArkUI_Accessibility_UnbindExportTree()

```c
int32_t OH_ArkUI_Accessibility_UnbindExportTree(ArkUI_NodeHandle owner, int64_t bindId)
```

**Description**

Unbinds a previously bound external ArkUI sub-tree from the third-party framework's accessibility tree.<br> When the mixed ArkUI sub-tree is destroyed or replaced, this function should be called to remove the binding relationship established by [OH_ArkUI_Accessibility_BindExportTree](capi-native-interface-accessibility-h.md#oh_arkui_accessibility_bindexporttree). After unbinding, the accessibility service will no longer traverse into the previously bound ArkUI sub-tree.<br> This API must be called on the UI main thread. The call is executed synchronously, does not invoke any callbacks back into the caller, and must not be called from a signal handler. Only the binding identified by the (owner, bindId) pair is removed; other bindings on the same owner are not affected. Unbinding an unknown or already unbound (owner, bindId) pair is idempotent and returns success. When a binding exists, after this API returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) the bound sub-tree is fully detached from the accessibility tree and all binding resources are released; the same (owner, bindId) pair can be bound again by calling [OH_ArkUI_Accessibility_BindExportTree](capi-native-interface-accessibility-h.md#oh_arkui_accessibility_bindexporttree), which then performs the complete registration flow.

<!--Device-int32_t OH_ArkUI_Accessibility_UnbindExportTree(ArkUI_NodeHandle owner, int64_t bindId)--><!--Device-int32_t OH_ArkUI_Accessibility_UnbindExportTree(ArkUI_NodeHandle owner, int64_t bindId)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_NodeHandle](capi-arkui-nativemodule-arkui-node8h.md) owner | [in] Pointer to the ArkUI host node of the third-party framework. This must be the same node that was passed to [OH_ArkUI_Accessibility_BindExportTree](capi-native-interface-accessibility-h.md#oh_arkui_accessibility_bindexporttree) when the binding was created. The node must be a valid ArkUI_NodeHandle. The handle is used only to identify the binding within this call and is not retained after the call returns; it does not need to remain valid afterwards. If the node has already been destroyed, its bindings have become inactive automatically and no explicit unbinding is required; their remaining internal resources are released when the host window is destroyed. |
| int64_t bindId | [in] Accessibility ID of the placeholder node in the third-party framework's internal accessibility tree. This must be the same bindId that was passed to [OH_ArkUI_Accessibility_BindExportTree](capi-native-interface-accessibility-h.md#oh_arkui_accessibility_bindexporttree) when the binding was created. No values are reserved; unbinding an (owner, bindId) pair that has no active binding is idempotent and returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>Status code.</li> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs.</li> <li><br>Parameter error: 1. The input parameter **owner** is a null pointer or an invalid handle.</li> <li><br>This error is a deterministic validation result with no side effects: no binding is removed and existing bindings are not modified. After correcting the arguments, the call can be retried safely.</li> </ul> |

### OH_ArkUI_Accessibility_RegisterAccessibilityHoverEventHandler()

```c
int32_t OH_ArkUI_Accessibility_RegisterAccessibilityHoverEventHandler(ArkUI_NodeHandle node, void *userData, void (*handleAccessibilityHoverEvent)(void *userData, int32_t x, int32_t y, int32_t requestId, ArkUI_AccessibilityElementInfo *elementInfo))
```

**Description**

Registers an accessibility hover event handler on a host node of a third-party framework.<br> When the screen reader is enabled and the user touches the host node area, ArkUI synchronously invokes the registered callback with coordinates relative to the host node. The third-party framework performs its own hit test and fills the output **elementInfo** with information about the hit node before the callback returns. ArkUI then reports the corresponding accessibility hover event to the screen reader to focus the returned node. The third-party framework does not report the event itself. Hover event types, such as enter, move, and exit, are maintained by ArkUI and are not passed to the callback.<br> While the handler is registered, hover hit testing for the host subtree uses the third-party framework's result instead of the system's node-tree hit test result. Swipe focus navigation is unchanged. Nodes without a registered handler retain their existing hover behavior. Registering again on the same node replaces the previous callback and **userData** and returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode); subsequent callbacks use only the new registration.<br> This function is not thread-safe. The callback runs synchronously on the UI main thread and should return promptly to avoid blocking touch processing.

<!--Device-int32_t OH_ArkUI_Accessibility_RegisterAccessibilityHoverEventHandler(ArkUI_NodeHandle node, void *userData, void (*handleAccessibilityHoverEvent)(void *userData, int32_t x, int32_t y, int32_t requestId, ArkUI_AccessibilityElementInfo *elementInfo))--><!--Device-int32_t OH_ArkUI_Accessibility_RegisterAccessibilityHoverEventHandler(ArkUI_NodeHandle node, void *userData, void (*handleAccessibilityHoverEvent)(void *userData, int32_t x, int32_t y, int32_t requestId, ArkUI_AccessibilityElementInfo *elementInfo))-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_NodeHandle](capi-arkui-nativemodule-arkui-node8h.md) node | [in] Indicates the host node of the third-party framework. Only <b>ARKUI_NODE_XCOMPONENT</b>, <b>ARKUI_NODE_CUSTOM</b>, and <b>ARKUI_NODE_XCOMPONENT_TEXTURE</b> nodes are supported. This parameter must not be null. |
| void \*userData | [in] Indicates the custom data passed by the developer. This data will be passed back unchanged when the callback is invoked. The caller manages its lifetime; ArkUI does not release the memory pointed to by **userData**. |
| void (\*handleAccessibilityHoverEvent)(void \*userData, int32_t x, int32_t y, int32_t requestId, ArkUI_AccessibilityElementInfo \*elementInfo) | [in] Indicates the callback used to determine the hit node. This parameter must not be null. The callback parameters are as follows: <ul> <li><b>userData</b> [in]: Custom data supplied during registration.</li> <li><b>x</b> [in]: X coordinate relative to the host node, in px.</li> <li><b>y</b> [in]: Y coordinate relative to the host node, in px.</li> <li><b>requestId</b> [in]: Identifier of the current hover request, supplied by ArkUI.</li> <li><b>elementInfo</b> [out]: Pointer to an [ArkUI_AccessibilityElementInfo](capi-arkui-accessibility-arkui-accessibilityelementinfo.md) object provided by ArkUI. The third-party framework fills this object with the hit node's information using the element-info setter APIs. ArkUI manages its allocation and release. The pointer is valid only during the callback and must not be retained or released by the third-party framework.</li> </ul> |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>Status code.</li> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if **node** is a null pointer.</li> <li>[ARKUI_ERROR_CODE_PARAM_ERROR](capi-error-code-h.md#arkui_errorcode) if **handleAccessibilityHoverEvent** is a null pointer.</li> <li>[ARKUI_ERROR_CODE_ATTRIBUTE_OR_EVENT_NOT_SUPPORTED](capi-error-code-h.md#arkui_errorcode) if the **node** type is not <b>ARKUI_NODE_XCOMPONENT</b>, <b>ARKUI_NODE_CUSTOM</b>, or <b>ARKUI_NODE_XCOMPONENT_TEXTURE</b>.</li> </ul> |

**Reference**:

[OH_ArkUI_Accessibility_UnregisterAccessibilityHoverEventHandler](capi-native-interface-accessibility-h.md#oh_arkui_accessibility_unregisteraccessibilityhovereventhandler)


### OH_ArkUI_Accessibility_UnregisterAccessibilityHoverEventHandler()

```c
int32_t OH_ArkUI_Accessibility_UnregisterAccessibilityHoverEventHandler(ArkUI_NodeHandle node)
```

**Description**

Unregisters the accessibility hover event handler from the specified node.<br> After unregistration, the ArkUI accessibility framework will no longer invoke the callback registered by [OH_ArkUI_Accessibility_RegisterAccessibilityHoverEventHandler](capi-native-interface-accessibility-h.md#oh_arkui_accessibility_registeraccessibilityhovereventhandler), and the node resumes its existing hover behavior. Unregistering a handler from a supported node that has no registered handler returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) and leaves its hover behavior unchanged. ArkUI does not release the memory pointed to by **userData**; the caller manages its lifetime.<br> This function is not thread-safe.

<!--Device-int32_t OH_ArkUI_Accessibility_UnregisterAccessibilityHoverEventHandler(ArkUI_NodeHandle node)--><!--Device-int32_t OH_ArkUI_Accessibility_UnregisterAccessibilityHoverEventHandler(ArkUI_NodeHandle node)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_NodeHandle](capi-arkui-nativemodule-arkui-node8h.md) node | [in] Indicates the host node from which the accessibility hover event handler is to be unregistered. This must be the same node that was passed to [OH_ArkUI_Accessibility_RegisterAccessibilityHoverEventHandler](capi-native-interface-accessibility-h.md#oh_arkui_accessibility_registeraccessibilityhovereventhandler) when the handler was registered. Only <b>ARKUI_NODE_XCOMPONENT</b>, <b>ARKUI_NODE_CUSTOM</b>, and <b>ARKUI_NODE_XCOMPONENT_TEXTURE</b> nodes are supported. This parameter must not be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>Status code.</li> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful, including when no handler is registered on the node.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if **node** is a null pointer.</li> <li>[ARKUI_ERROR_CODE_ATTRIBUTE_OR_EVENT_NOT_SUPPORTED](capi-error-code-h.md#arkui_errorcode) if the **node** type is not <b>ARKUI_NODE_XCOMPONENT</b>, <b>ARKUI_NODE_CUSTOM</b>, or <b>ARKUI_NODE_XCOMPONENT_TEXTURE</b>.</li> </ul> |

**Reference**:

[OH_ArkUI_Accessibility_RegisterAccessibilityHoverEventHandler](capi-native-interface-accessibility-h.md#oh_arkui_accessibility_registeraccessibilityhovereventhandler)



