# @ohos.inputMethod(Input Method Framework)

**Since:** 6

<!--Device-unnamed-declare namespace inputMethod--><!--Device-unnamed-declare namespace inputMethod-End-->

**System capability:** SystemCapability.MiscServices.InputMethodFramework

## Constant

<br><br>Provides the constants.<br>

 | Name | Type | Value | Description |  
 | -------- | -------- | -------- | -------- |  
 | MAX_TYPE_NUM<sup>8+</sup> | number | 128 | Maximum number of supported input methods. |

## Modules to Import

```TypeScript
import { inputMethod } from '@kit.IMEKit';
```

## Summary

### Functions

| Name | Description |
| --- | --- |
| [getController](arkts-ime-inputmethod-getcontroller-f.md#getcontroller-1) | Obtains an [InputMethodController](arkts-ime-inputmethod-inputmethodcontroller-i.md) instance. <br> <br>Meaning/Function: Obtains the input method client controller instance of the current application, which is used for subsequent interaction with the input method (such as attaching to the input method, showing/hiding the keyboard, and synchronizing the edit box status). <br> <br>Usage scenarios: When a foreground application (such as a memo or chat application) needs to control the showing/ hiding of the input method, attach to or detach from the input method, or synchronize edit box information, it must first obtain the **InputMethodController** instance through this API. <br> <br>Use effect: Returns an **InputMethodController** instance. Subsequently, the instance can be used to call a series of APIs such as **attach**, **showTextInput**, **hideTextInput**, and **detach** to interact with the input method. |
| [getCurrentInputMethod](arkts-ime-inputmethod-getcurrentinputmethod-f.md#getcurrentinputmethod-1) | Obtains the current input method. This API returns the result synchronously. <br> <br>Meaning/Function: Obtains the property information of the input method currently in use. <br> <br>Usage scenarios: Used when an application needs to know which input method is currently active (for example, to determine the input method name or obtain the input method ID for subsequent switching operations). <br> <br>Use effect: Returns the **InputMethodProperty** object of the current input method. |
| [getCurrentInputMethodSubtype](arkts-ime-inputmethod-getcurrentinputmethodsubtype-f.md#getcurrentinputmethodsubtype-1) | Obtains the current input method subtype. |
| [getDefaultInputMethod](arkts-ime-inputmethod-getdefaultinputmethod-f.md#getdefaultinputmethod-1) | Obtains the default input method. |
| [getSetting](arkts-ime-inputmethod-getsetting-f.md#getsetting-1) | Obtains an [InputMethodSetting](arkts-ime-inputmethod-inputmethodsetting-i.md) instance. <br> <br>Meaning/Function: Obtains the input method setting instance, which is used for configuration management operations such as querying the input method list, subscribing to input method change events, and querying panel visibility. <br> <br>Usage scenarios: When an application needs to query the installed/activated input method list, subscribe to input method switching events, or display the input method selection dialog, it must first obtain the **InputMethodSetting** instance through this API. <br> <br>Use effect: Returns an **InputMethodSetting** instance. Subsequently, the instance can be used to call APIs such as **getInputMethods**, **listInputMethodSubtype**, and **on('imeChange')**. |
| [getSystemInputMethodConfigAbility](arkts-ime-inputmethod-getsysteminputmethodconfigability-f.md#getsysteminputmethodconfigability-1) | Obtains the information about the system input method configuration ability. |
| [injectText](arkts-ime-inputmethod-injecttext-f.md#injecttext-1) | Injects text into the currently focused edit box of the foreground application. This API uses a promise to return the result. |
| [injectTextSync](arkts-ime-inputmethod-injecttextsync-f.md#injecttextsync-1) | Inject text into the current focus edit box of the foreground application. <br> <br> |
| [injectTextWithWindowId](arkts-ime-inputmethod-injecttextwithwindowid-f.md#injecttextwithwindowid-1) | Inject text into the current focus edit box of the foreground application to which the specified window belongs. use Promise asynchronous callbacks. <br> <br> |
| [injectTextWithWindowIdSync](arkts-ime-inputmethod-injecttextwithwindowidsync-f.md#injecttextwithwindowidsync-1) | Inject text into the current focus edit box of the foreground application to which the specified window belongs. <br> <br> |
| [offAttachmentDidFail](arkts-ime-inputmethod-offattachmentdidfail-f.md#offattachmentdidfail-1) | Unsubscribes from attachment failure events. This API uses an asynchronous callback to return the result. |
| [onAttachmentDidFail](arkts-ime-inputmethod-onattachmentdidfail-f.md#onattachmentdidfail-1) | Subscribes to attachment failure events. This API uses an asynchronous callback to return the result. |
| [setSimpleKeyboardEnabled](arkts-ime-inputmethod-setsimplekeyboardenabled-f.md#setsimplekeyboardenabled-1) | Enables or disables the simple keyboard. |
| [switchCurrentInputMethodAndSubtype](arkts-ime-inputmethod-switchcurrentinputmethodandsubtype-f.md#switchcurrentinputmethodandsubtype-1) | Switches to a specified subtype of a specified input method. This API uses an asynchronous callback to return the result. |
| [switchCurrentInputMethodAndSubtype](arkts-ime-inputmethod-switchcurrentinputmethodandsubtype-f.md#switchcurrentinputmethodandsubtype-2) | Switches to a specified subtype of a specified input method. This API uses a promise to return the result. |
| [switchCurrentInputMethodSubtype](arkts-ime-inputmethod-switchcurrentinputmethodsubtype-f.md#switchcurrentinputmethodsubtype-1) | Switches to another subtype of this input method. This API uses an asynchronous callback to return the result. |
| [switchCurrentInputMethodSubtype](arkts-ime-inputmethod-switchcurrentinputmethodsubtype-f.md#switchcurrentinputmethodsubtype-2) | Switches to another subtype of this input method. This API uses a promise to return the result. |
| [switchInputMethod](arkts-ime-inputmethod-switchinputmethod-f.md#switchinputmethod-1) | Switches the input method. This API uses an asynchronous callback to return the result. <br> <br>Meaning/Function: Switches the current input method to the specified target input method. <br> <br>Usage scenarios: Used when the current input method application needs to switch to another input method (for example, when the user selects a new input method in the input method settings). <br> <br>Use effect: On success, the system switches the current input method to the target input method, and the target input method becomes the new current input method; on failure, the current input method remains unchanged. |
| [switchInputMethod](arkts-ime-inputmethod-switchinputmethod-f.md#switchinputmethod-2) | Switches the input method. This API uses a promise to return the result. <br> <br>Meaning/Function: Switches the current input method to the specified target input method. <br> <br>Usage scenarios: Used when the current input method application needs to switch to another input method. <br> <br>Use effect: On success, the system switches the current input method to the target input method; on failure, the current input method remains unchanged. |
| [getInputMethodController](arkts-ime-inputmethod-getinputmethodcontroller-f.md#getinputmethodcontroller-1) | Obtains an [InputMethodController](arkts-ime-inputmethod-inputmethodcontroller-i.md) instance. |
| [getInputMethodSetting](arkts-ime-inputmethod-getinputmethodsetting-f.md#getinputmethodsetting-1) | Obtains an [InputMethodSetting](arkts-ime-inputmethod-inputmethodsetting-i.md) instance. |

<!--Del-->
### Functions(System API)

| Name | Description |
| --- | --- |
| [getCurrentInputMethod](arkts-ime-inputmethod-getcurrentinputmethod-f-sys.md#getcurrentinputmethod-2) | Obtains the current input method of a specified user. |
| [getCurrentInputMethodSubtype](arkts-ime-inputmethod-getcurrentinputmethodsubtype-f-sys.md#getcurrentinputmethodsubtype-2) | Obtains the current input method subtype of a specified user. |
| [getDefaultInputMethod](arkts-ime-inputmethod-getdefaultinputmethod-f-sys.md#getdefaultinputmethod-2) | Obtains the default input method of a specified user. |
| [getSystemInputMethodConfigAbility](arkts-ime-inputmethod-getsysteminputmethodconfigability-f-sys.md#getsysteminputmethodconfigability-2) | Obtains ability information for the system input method configuration page of a specified user. Used to launch the system input method configuration page. |
| [switchInputMethod](arkts-ime-inputmethod-switchinputmethod-f-sys.md#switchinputmethod-3) | Switches the input method. This API uses a promise to return the result. |
| [switchInputMethodWithUserId](arkts-ime-inputmethod-switchinputmethodwithuserid-f-sys.md#switchinputmethodwithuserid-1) | Switches the input method. This API uses a promise to return the result. |
<!--DelEnd-->

### Interfaces

| Name | Description |
| --- | --- |
| [AttachOptions](arkts-ime-inputmethod-attachoptions-i.md) | Defines additional options for binding an input method. |
| [CursorInfo](arkts-ime-inputmethod-cursorinfo-i.md) | Cursor information. |
| [FunctionKey](arkts-ime-inputmethod-functionkey-i.md) | Describes the type of the input method function key. |
| [InputAttribute](arkts-ime-inputmethod-inputattribute-i.md) | Describes the attributes of the edit box, including the text input type and Enter key function type. |
| [InputMethodController](arkts-ime-inputmethod-inputmethodcontroller-i.md) | In the following API examples, you need to use [getController]_[getController](arkts-ime-inputmethod-getcontroller-f.md) to obtain the InputMethodController instance and then invoke the corresponding method through the instance. <br> <br>InputMethodController is an input method client controller that provides core capabilities for foreground applications to interact with input methods. After obtaining an instance through `inputMethod.getController()`, you can perform the following operations: <br> <br>- Binding management: Create a binding with the input method through [attach]_[attach](arkts-ime-inputmethod-inputmethodcontroller-i.md#attach-1). Run the [detach](arkts-ime-inputmethod-inputmethodcontroller-i.md#detach-1) command to unbind the user. The attach and detach functions must be used in pairs. <br>-Keyboard control: Press [showTextInput](arkts-ime-inputmethod-inputmethodcontroller-i.md#showtextinput-1) to start the soft keyboard and enter the editing state. Press [hideTextInput](arkts-ime-inputmethod-inputmethodcontroller-i.md#hidetextinput-1) to hide the soft keyboard and exit the editing state. showTextInput and hideTextInput must be used in pairs. <br>-Synchronize the editing box status: The [updateCursor](arkts-ime-inputmethod-inputmethodcontroller-i.md#updatecursor-1), [changeSelection](arkts-ime-inputmethod-inputmethodcontroller-i.md#changeselection) _, and [updateAttribute](arkts-ime-inputmethod-inputmethodcontroller-i.md#updateattribute-1) interfaces are used to synchronize the editing box status information such as the cursor, selection area, and attribute to the input method. <br>-Event subscription: The on('insertText') and on('deleteLeft') interfaces are used to subscribe to the text operation events sent by the input method application. <br> <br> Typical invoking sequence: `getController()` → `attach()` → `showTextInput()`/`hideTextInput()` → `detach()` <br> <br>  > ** Note: ** <br> > <br> > attach and detach must be used together, and showTextInput and hideTextInput must be used together. Otherwise, resource leakage or status inconsistency may occur. In ArkTS dynamic calls, BusinessError 401 is thrown when an invalid event type or callback function is passed in on/off. When registering a listener, callback must be a function. When listening is canceled, if callback is not transferred or null or undefined is transferred, all callbacks of the event are removed. If other values are transferred, the event must be a function. |
| [InputMethodProperty](arkts-ime-inputmethod-inputmethodproperty-i.md) | Describes the input method application properties. |
| [InputMethodSetting](arkts-ime-inputmethod-inputmethodsetting-i.md) | **InputMethodSetting** provides input method configuration and query capabilities, and offers the following features for foreground applications: <br> <br>- Input method change subscription: subscribe to input method and subtype change events through [on('imeChange')](arkts-ime-inputmethod-inputmethodsetting-i.md#onimechange), and receive a notification when the user switches the input method. <br>- Input method list query: query the list of enabled/disabled input methods through [getInputMethods](arkts-ime-inputmethod-inputmethodsetting-i.md#getinputmethods-1), query the list of all installed input methods through [getAllInputMethods](arkts-ime-inputmethod-inputmethodsetting-i.md#getallinputmethods-1), and query the subtype list of a specified input method through [listInputMethodSubtype](arkts-ime-inputmethod-inputmethodsetting-i.md#listinputmethodsubtype-1). <br>- Panel visibility query: query whether the input method panel is displayed through **isPanelShown**. <br>- Input method selection dialog: display the input method selection dialog through **showOptionalInputMethods** (deprecated; **InputMethodListDialog** is recommended). <br> <br>It must be used after you obtain the **InputMethodSetting** instance through [getSetting](arkts-ime-inputmethod-getsetting-f.md). <br> <br>For the following APIs, you must first use [getSetting](arkts-ime-inputmethod-getsetting-f.md) to obtain an **InputMethodSetting** instance, and then call the APIs using the obtained instance. |
| [InputWindowInfo](arkts-ime-inputmethod-inputwindowinfo-i.md) | Window information of the input method soft keyboard (system API extended properties). |
| [MessageHandler](arkts-ime-inputmethod-messagehandler-i.md) | Represents a custom communication object. <br> <br> |
| [Movement](arkts-ime-inputmethod-movement-i.md) | Describes the direction in which the cursor moves when the text is selected. |
| [PreviewTextStyle](arkts-ime-inputmethod-previewtextstyle-i.md) | Style of the preview text. |
| [Range](arkts-ime-inputmethod-range-i.md) | Describes the range of the selected text. |
| [TextConfig](arkts-ime-inputmethod-textconfig-i.md) | Describes the configuration of the edit box. |

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [InputMethodController](arkts-ime-inputmethod-inputmethodcontroller-i-sys.md) | In the following API examples, you need to use [getController]_[getController](arkts-ime-inputmethod-getcontroller-f.md) to obtain the InputMethodController instance and then invoke the corresponding method through the instance. <br> <br>InputMethodController is an input method client controller that provides core capabilities for foreground applications to interact with input methods. After obtaining an instance through `inputMethod.getController()`, you can perform the following operations: <br> <br>- Binding management: Create a binding with the input method through [attach]_[attach](arkts-ime-inputmethod-inputmethodcontroller-i.md#attach-1). Run the [detach](arkts-ime-inputmethod-inputmethodcontroller-i.md#detach-1) command to unbind the user. The attach and detach functions must be used in pairs. <br>-Keyboard control: Press [showTextInput](arkts-ime-inputmethod-inputmethodcontroller-i.md#showtextinput-1) to start the soft keyboard and enter the editing state. Press [hideTextInput](arkts-ime-inputmethod-inputmethodcontroller-i.md#hidetextinput-1) to hide the soft keyboard and exit the editing state. showTextInput and hideTextInput must be used in pairs. <br>-Synchronize the editing box status: The [updateCursor](arkts-ime-inputmethod-inputmethodcontroller-i.md#updatecursor-1), [changeSelection](arkts-ime-inputmethod-inputmethodcontroller-i.md#changeselection) _, and [updateAttribute](arkts-ime-inputmethod-inputmethodcontroller-i.md#updateattribute-1) interfaces are used to synchronize the editing box status information such as the cursor, selection area, and attribute to the input method. <br>-Event subscription: The on('insertText') and on('deleteLeft') interfaces are used to subscribe to the text operation events sent by the input method application. <br> <br> Typical invoking sequence: `getController()` → `attach()` → `showTextInput()`/`hideTextInput()` → `detach()` <br> <br>  > ** Note: ** <br> > <br> > attach and detach must be used together, and showTextInput and hideTextInput must be used together. Otherwise, resource leakage or status inconsistency may occur. In ArkTS dynamic calls, BusinessError 401 is thrown when an invalid event type or callback function is passed in on/off. When registering a listener, callback must be a function. When listening is canceled, if callback is not transferred or null or undefined is transferred, all callbacks of the event are removed. If other values are transferred, the event must be a function. |
| [InputMethodSetting](arkts-ime-inputmethod-inputmethodsetting-i-sys.md) | **InputMethodSetting** provides input method configuration and query capabilities, and offers the following features for foreground applications: <br> <br>- Input method change subscription: subscribe to input method and subtype change events through [on('imeChange')](arkts-ime-inputmethod-inputmethodsetting-i.md#onimechange), and receive a notification when the user switches the input method. <br>- Input method list query: query the list of enabled/disabled input methods through [getInputMethods](arkts-ime-inputmethod-inputmethodsetting-i.md#getinputmethods-1), query the list of all installed input methods through [getAllInputMethods](arkts-ime-inputmethod-inputmethodsetting-i.md#getallinputmethods-1), and query the subtype list of a specified input method through [listInputMethodSubtype](arkts-ime-inputmethod-inputmethodsetting-i.md#listinputmethodsubtype-1). <br>- Panel visibility query: query whether the input method panel is displayed through **isPanelShown**. <br>- Input method selection dialog: display the input method selection dialog through **showOptionalInputMethods** (deprecated; **InputMethodListDialog** is recommended). <br> <br>It must be used after you obtain the **InputMethodSetting** instance through [getSetting](arkts-ime-inputmethod-getsetting-f.md). <br> <br>For the following APIs, you must first use [getSetting](arkts-ime-inputmethod-getsetting-f.md) to obtain an **InputMethodSetting** instance, and then call the APIs using the obtained instance. |
| [InputWindowInfo](arkts-ime-inputmethod-inputwindowinfo-i-sys.md) | Window information of the input method soft keyboard (system API extended properties). |
<!--DelEnd-->

### Types

| Name | Description |
| --- | --- |
| [SetPreviewTextCallback](arkts-ime-inputmethod-setpreviewtextcallback-t.md) | Callback triggered when the input method framework needs to display the text preview. |
| [SetPreviewTextWithStyleCallback](arkts-ime-inputmethod-setpreviewtextwithstylecallback-t.md) | Callback triggered when the input method framework needs to display the text preview with style. |

<!--Del-->
### Types(System API)

| Name | Description |
| --- | --- |
| [ImeChangeWithUserIdCallback](arkts-ime-inputmethod-imechangewithuseridcallback-t-sys.md) | Callback for input method change events, carrying the user ID where the input method change occurs. |
<!--DelEnd-->

### Enums

| Name | Description |
| --- | --- |
| [AttachFailureReason](arkts-ime-inputmethod-attachfailurereason-e.md) | Enumerates the reasons for attachment failure. |
| [CapitalizeMode](arkts-ime-inputmethod-capitalizemode-e.md) | Enumerates the modes of capitalizing the first letter of a text. <br> |
| [Direction](arkts-ime-inputmethod-direction-e.md) | Enumerates the directions of cursor movement of the input method. |
| [EnabledState](arkts-ime-inputmethod-enabledstate-e.md) | Indicates whether the input method is enabled. |
| [EnterKeyType](arkts-ime-inputmethod-enterkeytype-e.md) | Enumerates the function types represented by the Enter key of the input method. |
| [ExtendAction](arkts-ime-inputmethod-extendaction-e.md) | Enumerates the types of extended edit actions on the edit box. |
| [InputCapabilityType](arkts-ime-inputmethod-inputcapabilitytype-e.md) | Enumerates the input capability types. <br> <br>Used by [requestSystemInputCapability](arkts-ime-inputmethod-inputmethodcontroller-i.md#requestsysteminputcapability) to specify the system input capability to request. |
| [KeyboardStatus](arkts-ime-inputmethod-keyboardstatus-e.md) | Enumerates the soft keyboard states of the input method. |
| [RequestKeyboardReason](arkts-ime-inputmethod-requestkeyboardreason-e.md) | Enumerates the reasons for requesting the keyboard. |
| [TextInputType](arkts-ime-inputmethod-textinputtype-e.md) | Enumerates the text input types. |
| [UnderlineStyle](arkts-ime-inputmethod-underlinestyle-e.md) | Enumerates the underline styles for preview text. |

### Constants

| Name | Description |
| --- | --- |
| [MAX_TYPE_NUM](arkts-ime-inputmethod-con.md#max_type_num) | Keyboard max number. Max value is 128. |
