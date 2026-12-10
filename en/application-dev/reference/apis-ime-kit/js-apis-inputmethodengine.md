# @ohos.inputMethodEngine (Input Method Service)
<!--Kit: IME Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @codexu62-->
<!--Designer: @zhaolinglan-->
<!--Tester: @murphy84-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=f2babf527541cd7dd636a1474ff1157e3d882a08 translatedAt=2026-12-09T01:31:24.498Z pushedAt=2026-12-10T07:51:58.861Z nl=1 -->

The **@ohos.inputMethodEngine** module is an input method server API module for both input method applications (system input methods and third-party input methods) and common applications (in-app proxy input methods). It provides capabilities such as interacting with the system input method framework, operating edit boxes, and listening to physical keyboard keys and edit box changes.

Through this module, an input method application can: 1) Subscribe to input method binding/unbinding events to sense the connection and disconnection of edit boxes; 2) Create and manage soft keyboard panels (fixed, floating, and candidate states) and status bar panels, and control panel display, hiding, size adjustment, position movement, and immersive mode; 3) Perform operations such as text insertion, deletion, text selection, cursor movement, sending function keys, and extended edit actions on edit boxes through **InputClient**; 4) Listen for physical keyboard key events, cursor position changes, text selection changes, text content changes, and edit box attribute changes through **KeyboardDelegate**; 5) Manage the security mode (basic mode/full access mode) and support privacy panel settings; 6) Perform private data communication and custom message communication with edit box applications.

Since API version 26.1.0, a common application can register a proxy through the in-app proxy input method API, draw keyboard components by itself, and operate edit boxes of matching types in the same process. On the proxy side, **ProxyInputMethodAbility** serves as the core entry, providing proxy event subscription. **ProxyTextInputClient** is used for text editing, **ProxyKeyboardDelegate** listens to physical keyboard keys and edit box changes, and **ProxyKeyboardController** notifies the framework that the custom keyboard has been hidden. For development steps, see [Implementing an In-App Custom Keyboard](../../inputmethod/in-app-custom-keyboard-guide.md).

> **NOTE**
>
>The initial APIs of this module are supported since API version 8. Newly added APIs will be marked with a superscript to indicate their earliest API version.

The core open capabilities of this module are implemented by the following key APIs:

| Interface/Class | Description |
|---|---|
| InputMethodAbility | Input method capability object, which is the core entry of an input method application. It provides capabilities such as input method lifecycle event subscription (binding/unbinding, keyboard display/hiding, subtype switching, security mode change, etc.), panel creation and destruction, and security mode acquisition. Obtain the instance through `getInputMethodAbility()`. |
| KeyboardDelegate | Keyboard proxy object, which provides capabilities such as physical keyboard key event listening, cursor position change listening, text selection change listening, text content change listening, and edit box attribute change listening. Obtain the instance through `getKeyboardDelegate()`. |
| InputClient | Input client object, which provides text operation capabilities on edit boxes, including inserting text, deleting text (forward deletion/backward deletion), obtaining text before and after the cursor, moving the cursor, selecting text, sending function keys and extended edit actions, setting preview text, sending private data, and custom message communication. Obtain the instance in the callback by subscribing to the `inputStart` event. |
| KeyboardController | Keyboard controller object, which provides capabilities such as hiding the keyboard and exiting the current input type. Obtain the instance in the callback by subscribing to the `inputStart` event. |
| Panel | Input method panel object, which provides capabilities such as panel page content loading, size adjustment, position movement, display/hiding, panel status switching, privacy mode setting, immersive mode and effect setting, panel rectangular area presetting, and hot zone update. Obtain the instance through `createPanel()`. |
| MessageHandler | Custom communication object, which is used to receive custom communication data sent by the edit box application and provides a termination notification callback. Register it through `InputClient.recvMessage()`. |

The above APIs are intended for input method applications and must be used in **InputMethodExtensionAbility**.

The typical usage flow of an input method application involves the combined invocation of multiple APIs. The core flow is: obtain the **InputMethodAbility** instance -> subscribe to the **inputStart** event -> obtain **KeyboardController** and **InputClient** in the callback -> create a **Panel** -> load panel page content -> operate edit box text through **InputClient** -> control keyboard display and hiding through **KeyboardController**.

```javascript
// The following is the pseudo code for illustrating the call logic.

// 1. Obtain the input method capability object.
let inputMethodAbility = inputMethodEngine.getInputMethodAbility();

// 2. Obtain the keyboard proxy object, and listen for physical keyboard and edit box change events.
let keyboardDelegate = inputMethodEngine.getKeyboardDelegate();
keyboardDelegate.on('keyDown', (event) => {
  return true;
});
keyboardDelegate.on('cursorContextChange', (x, y, height) => {
  // do something
});
keyboardDelegate.on('selectionChange', (oldBegin, oldEnd, newBegin, newEnd) => {
  // do something
});

// 3. Subscribe to the input method binding event, and obtain KeyboardController and InputClient.
inputMethodAbility.on('inputStart', (kbController, inputClient) => {

  // 4. Create the input method panel.
  let panelInfo = { type: inputMethodEngine.PanelType.SOFT_KEYBOARD, flag: inputMethodEngine.PanelFlag.FLG_FIXED };
  let panel = inputMethodAbility.createPanel(context, panelInfo);

  // 5. Load the panel page content.
  panel.setUiContent('pages/Index');

  // 6. Display the panel.
  panel.show();

  // 7. Operate the edit box through InputClient.
  inputClient.insertText('Hello');
  inputClient.deleteForward(1);
  inputClient.moveCursor(inputMethodEngine.CURSOR_RIGHT);

  // 8. Hide the keyboard through KeyboardController.
  kbController.hide();
});

// 9. Subscribe to the input method unbinding event.
inputMethodAbility.on('inputStop', () => {
  // Destroy the panel.
  inputMethodAbility.destroyPanel(panel);
});
```

The following APIs are provided for common Stage model applications and cannot be used by input method Extensions.

| Interface/Class | Description |
|---|---|
| [ProxyInputMethodAbility](#proxyinputmethodability) | In-app proxy input method capability object, which is the core entry of the proxy input method. It provides subscription capabilities for events such as binding, keyboard display, keyboard hiding, and passive logout. Obtain the instance through [getProxyInputMethodAbility()](#inputmethodenginegetproxyinputmethodability). |
| [ProxyTextInputClient](#proxytextinputclient) | Proxy text client object, which provides capabilities such as inserting text, deleting text, obtaining text before and after the cursor, moving the cursor, selecting text, and sending function keys. Subscribe to the binding event through [onInputStart()](#oninputstart) and obtain the instance in the callback. |
| [ProxyKeyboardController](#proxykeyboardcontroller) | Keyboard controller object of the in-app proxy input method, which provides the capability to notify the framework and the edit box after the application hides the custom keyboard. Subscribe to the binding event through [onInputStart()](#oninputstart) and obtain the instance in the callback. |
| [ProxyKeyboardDelegate](#proxykeyboarddelegate) | Event listening object of the in-app proxy input method, which provides listening capabilities for physical keyboard keys, cursor position, text selection, text content, and edit box attribute change events. Obtain the instance through [getProxyKeyboardDelegate()](#inputmethodenginegetproxykeyboarddelegate). |

## Modules to Import

```ts
import { inputMethodEngine } from '@kit.IMEKit';
```

## Constants

Function key constant values, edit box constant values, and cursor constant values are used by input method applications to identify attributes such as edit box type, Enter key function, and cursor movement direction. Based on these constant values, an input method application can adjust the keyboard layout and input behavior. For example, it can switch to different keyboard layouts based on the edit box type (**PATTERN_TEXT**/**PATTERN_NUMBER**, etc.), and adjust the display text and icon of the Enter key based on the Enter key function (**ENTER_KEY_TYPE_SEARCH**/**ENTER_KEY_TYPE_SEND**, etc.).

The following constants are classified into three categories by function:

- Function key constants (**ENTER_KEY_TYPE** series): define the function type of the Enter key in an edit box. Based on the function key type, an input method application can display the corresponding key label (such as "Search" and "Send") on the soft keyboard.
- Edit box constants (**PATTERN**/**OPTION**/**FLAG**/**DISPLAY_MODE** series): define the input type, input attributes, status flags, and display mode of an edit box. The input method application adjusts the keyboard layout and input strategy accordingly.
- Cursor constants (**CURSOR** series): define the cursor movement direction, which is used to specify the cursor movement direction in [moveCursor](#movecursor9) and [moveCursorSync](#movecursorsync10).

**System capability**: SystemCapability.MiscServices.InputMethodFramework

| Name| Type| Value| Description|
| -------- | -------- | -------- | -------- |
| ENTER_KEY_TYPE_UNSPECIFIED | number | 0 | No function is specified for the key.|
| ENTER_KEY_TYPE_NONE | number | 1 | Key with no specific behavior.<br>**Since:** 26.1.0<br/>**Model restriction:** This parameter can be used only in the stage model. |
| ENTER_KEY_TYPE_GO | number | 2 | Key that executes a command or navigates to a specific location.|
| ENTER_KEY_TYPE_SEARCH | number | 3 | Key that initiates a search operation.|
| ENTER_KEY_TYPE_SEND | number | 4 | Key that sends the text to its target.|
| ENTER_KEY_TYPE_NEXT | number | 5 | Key that moves the focus to the next item in a sequence.|
| ENTER_KEY_TYPE_DONE | number | 6 | Key that indicates that a task or input is complete.|
| ENTER_KEY_TYPE_PREVIOUS | number | 7 | Key that moves the focus to the previous item in a sequence.|
| ENTER_KEY_TYPE_NEWLINE<sup>12+</sup> | number | 8 | Key that inserts a new line.|
| PATTERN_NULL | number | -1 | Any type of edit box.|
| PATTERN_TEXT | number | 0 | Text edit box.|
| PATTERN_MULTILINE | number | 1 | Multiline edit box.<br>**Since:** 26.1.0<br/>**Model restriction:** This parameter can be used only in the stage model. |
| PATTERN_NUMBER | number | 2 | Number edit box.|
| PATTERN_PHONE | number | 3 | Phone number edit box.|
| PATTERN_DATETIME | number | 4 | Date edit box.|
| PATTERN_EMAIL | number | 5 | Email edit box.|
| PATTERN_URI | number | 6 | URI edit box.|
| PATTERN_PASSWORD | number | 7 | Password edit box.|
| PATTERN_PASSWORD_NUMBER<sup>11+</sup> | number | 8 | Numeric password edit box.|
| PATTERN_PASSWORD_SCREEN_LOCK<sup>11+</sup> | number | 9 | Screen lock password edit box.|
| PATTERN_USER_NAME<sup>20+</sup> | number | 10 | User name edit box.<br/>**Model restriction:** This parameter can be used only in the stage model. |
| PATTERN_NEW_PASSWORD<sup>20+</sup> | number | 11 | New password edit box.<br/>**Model restriction:** This parameter can be used only in the stage model. |
| PATTERN_NUMBER_DECIMAL<sup>20+</sup> | number | 12 | Numeric edit box with a decimal point.<br/>**Model restriction:** This parameter can be used only in the stage model. |
| PATTERN_ONE_TIME_CODE<sup>20+</sup> | number | 13 | Verification code edit box.<br/>**Model restriction:** This parameter can be used only in the stage model. |
| PATTERN_ONE_TIME_CODE_NUMBER | number | 15 | Numeric verification code edit box.<br/>**Since:** 26.0.1<br/>**Model restriction:** This parameter can be used only in the stage model. |
| OPTION_ASCII | number | 20 | ASCII values are allowed.|
| OPTION_NONE | number | 0 | No input attribute is specified.|
| OPTION_AUTO_CAP_CHARACTERS | number | 2 | Automatic character capitalization. |
| OPTION_AUTO_CAP_SENTENCES | number | 8 | Automatic sentence capitalization. |
| OPTION_AUTO_WORDS | number | 4 | Words are allowed.|
| OPTION_MULTI_LINE | number | 1 | Multiple lines are allowed.|
| OPTION_NO_FULLSCREEN | number | 10 | Half-screen style.|
| FLAG_SELECTING | number | 2 | The edit box is being selected.|
| FLAG_SINGLE_LINE | number | 1 | The edit box allows only single-line input.|
| DISPLAY_MODE_PART | number | 0 | The edit box is displayed in half-screen mode.|
| DISPLAY_MODE_FULL | number | 1 | The edit box is displayed in full screen.|
| CURSOR_UP<sup>9+</sup> | number | 1 | The caret moves upward.|
| CURSOR_DOWN<sup>9+</sup> | number | 2 | The caret moves downward.|
| CURSOR_LEFT<sup>9+</sup> | number | 3 | The caret moves leftward.|
| CURSOR_RIGHT<sup>9+</sup> | number | 4 | The caret moves rightward.|
| WINDOW_TYPE_INPUT_METHOD_FLOAT<sup>9+</sup> | number | 2105 | The input method is displayed in a floating window.|

## inputMethodEngine.getInputMethodAbility<sup>9+</sup>

getInputMethodAbility(): InputMethodAbility

Obtains an [InputMethodAbility](#inputmethodability) instance. This API can be called only by an input method application.<br/>After obtaining the instance, the input method application can subscribe to soft keyboard display/hide request events, create/destroy an input method panel, and so on.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type                                     | Description              |
| ----------------------------------------- | ------------------ |
| [InputMethodAbility](#inputmethodability) | Input method capability object. |

**Example**

```ts
// Obtain the input method application client instance.
let inputMethodAbility: inputMethodEngine.InputMethodAbility = inputMethodEngine.getInputMethodAbility();
```

## inputMethodEngine.getKeyboardDelegate<sup>9+</sup>

getKeyboardDelegate(): KeyboardDelegate

Obtains a [KeyboardDelegate](#keyboarddelegate) instance (keyboard proxy object) for listening to client edit events.<br/>After obtaining the instance, the input method application can subscribe to physical keyboard key events, selected text change events, and so on.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type                                 | Description                    |
| ------------------------------------- | ------------------------ |
| [KeyboardDelegate](#keyboarddelegate) | **KeyboardDelegate** instance.|

**Example**

```ts
// Obtain the proxy instance for listening for the client edit event.
let keyboardDelegate: inputMethodEngine.KeyboardDelegate = inputMethodEngine.getKeyboardDelegate();
```

## inputMethodEngine.getInputMethodEngine<sup>(deprecated)</sup>

getInputMethodEngine(): InputMethodEngine

Obtains an [InputMethodEngine](#inputmethodenginedeprecated) instance (input method engine) for the input method application client.<br/>After obtaining the instance, the input method application can subscribe to soft keyboard display/hide request events, and so on.

> **NOTE**
>
> This API is supported since API version 8 and deprecated since API version 9. It is recommended to use [inputMethodEngine.getInputMethodAbility()](#inputmethodenginegetinputmethodability9) instead.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type                                     | Description              |
| ----------------------------------------- | ------------------ |
| [InputMethodEngine](#inputmethodenginedeprecated) | **InputMethodAbility** instance.|

**Example**

```ts
// Obtain the input method application client instance (deprecated).
let InputMethodEngine: inputMethodEngine.InputMethodEngine = inputMethodEngine.getInputMethodEngine();
```

## inputMethodEngine.createKeyboardDelegate<sup>(deprecated)</sup>

createKeyboardDelegate(): KeyboardDelegate

Obtains a [KeyboardDelegate](#keyboarddelegate) instance for the input method. The input method can use the obtained instance to subscribe to a physical keyboard event, text selection change event, and more.

> **NOTE**
>
> This API is supported since API version 8 and deprecated since API version 9. It is recommended to use [inputMethodEngine.getKeyboardDelegate()](#inputmethodenginegetkeyboarddelegate9) instead.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type                                 | Description                    |
| ------------------------------------- | ------------------------ |
| [KeyboardDelegate](#keyboarddelegate) | **KeyboardDelegate** instance.|

**Example**

```ts
let keyboardDelegate: inputMethodEngine.KeyboardDelegate = inputMethodEngine.createKeyboardDelegate();
```

## CommandDataType<sup>12+</sup>

type CommandDataType = number | string | boolean;

Defines the private data type, which varies depending on its function.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

| Type   | Description                |
| ------- | -------------------- |
| number  | Number.  |
| string  | String. |
| boolean | Boolean.|

## SizeChangeCallback<sup>15+</sup>

type SizeChangeCallback = (size: window.Size, keyboardArea?: KeyboardArea) => void

Callback triggered when the size of the input method panel changes.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name      | Type                                                | Mandatory| Description                            |
| ------------ | ---------------------------------------------------- | ---- | -------------------------------- |
| size         | [window.Size](../apis-arkui/arkts-apis-window-i.md#size7) | Yes  | Panel size.                  |
| keyboardArea | [KeyboardArea](#keyboardarea15)                      | No   | Size of the area in the current panel that can be used as the keyboard area. Pass this parameter when the keyboard area size needs to be obtained or when changes to the keyboard area need to be listened for. If this parameter is not passed, the default value is **undefined** (the keyboard area information is not returned).|

## InputMethodEngine<sup>(deprecated)</sup>

> **NOTE**
>
> This API is supported since API version 8 and deprecated since API version 23. It is recommended to use [InputMethodAbility](#inputmethodability) instead.

All the following APIs must be called through the instance after the **InputMethodEngine** instance is obtained by using [getInputMethodEngine](js-apis-inputmethodengine.md#inputmethodenginegetinputmethodenginedeprecated).

### on('inputStart')<sup>(deprecated)</sup>

on(type: 'inputStart', callback: (kbController: KeyboardController, textInputClient: TextInputClient) => void): void

Enables listening for the input method binding event. This API uses an asynchronous callback to return the result.

> **NOTE**
>
> This API is supported since API version 8 and deprecated since API version 23. It is recommended to use [inputMethodEngine.InputMethodAbility.on](#oninputstart9) to replace it.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                           | Mandatory| Description                                                        |
| -------- | ------------------------------- | ---- | ------------------------------------------------------------ |
| type     | string                        | Yes  | Event type, which is **'inputStart'**.|
| callback | (kbController: [KeyboardController](#keyboardcontroller), textInputClient: [TextInputClient](#textinputclientdeprecated)) => void | Yes| Callback used to return the **KeyboardController** and **TextInputClient** instances.|

**Example**

```ts
inputMethodEngine.getInputMethodEngine()
  .on('inputStart',
    (keyboardController: inputMethodEngine.KeyboardController, textInputClient: inputMethodEngine.TextInputClient) => {
      // Use kbController and textClient to perform related operations.
    });
```

### off('inputStart')<sup>(deprecated)</sup>

off(type: 'inputStart', callback?: (kbController: KeyboardController, textInputClient: TextInputClient) => void): void

Disables listening for the input method binding event.

> **NOTE**
>
> This API is supported since API version 8 and deprecated since API version 23. It is recommended to use [inputMethodEngine.InputMethodAbility.off](#offinputstart9) to replace it.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                | Mandatory| Description                    |
| -------- | -------------------- | ---- | ------------------------ |
| type | string                                                       | Yes  | Event type, which is **'inputStart'**.|
| callback | (kbController: [KeyboardController](#keyboardcontroller), textInputClient: [TextInputClient](#textinputclientdeprecated)) => void | No| Callback to unregister. If this parameter is not specified, this API unregisters all callbacks for the specified type.|

**Example**

```ts
inputMethodEngine.getInputMethodEngine()
  .off('inputStart',
    (kbController: inputMethodEngine.KeyboardController, textClient: inputMethodEngine.TextInputClient) => {
      console.info('delete inputStart notification.');
    });
```

### on('keyboardShow'|'keyboardHide')<sup>(deprecated)</sup>

on(type: 'keyboardShow'|'keyboardHide', callback: () => void): void

Enables listening for a keyboard visibility event. This API uses an asynchronous callback to return the result.

> **NOTE**
>
> This API is supported since API version 8 and deprecated since API version 23. It is recommended to use [inputMethodEngine.InputMethodAbility.on](#onkeyboardshowkeyboardhide9) to replace it.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type  | Mandatory| Description                                                        |
| -------- | ------ | ---- | ------------------------------------------------------------ |
| type     | string | Yes  | Event type.<br>- The value **'keyboardShow'** indicates the keyboard display event.<br>- The value **'keyboardHide'** indicates the keyboard hiding event.|
| callback | () => void   | Yes  | Callback used to return the result.                                                  |

**Example**

```ts
inputMethodEngine.getInputMethodEngine().on('keyboardShow', () => {
  console.info('inputMethodEngine keyboardShow.');
});
inputMethodEngine.getInputMethodEngine().on('keyboardHide', () => {
  console.info('inputMethodEngine keyboardHide.');
});
```

### off('keyboardShow'|'keyboardHide')<sup>(deprecated)</sup>

off(type: 'keyboardShow'|'keyboardHide', callback?: () => void): void

Disables listening for a keyboard visibility event. This API uses an asynchronous callback to return the result.

> **NOTE**
>
> This API is supported since API version 8 and deprecated since API version 23. It is recommended to use [inputMethodEngine.InputMethodAbility.off](#offkeyboardshowkeyboardhide9) to replace it.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type  | Mandatory| Description                                                        |
| -------- | ------ | ---- | ------------------------------------------------------------ |
| type     | string | Yes  | Event type.<br>- The value **'keyboardShow'** indicates the keyboard display event.<br>- The value **'keyboardHide'** indicates the keyboard hiding event.|
| callback | () => void   | No  | Callback to unregister. If this parameter is not specified, this API unregisters all callbacks for the specified type.|

**Example**

```ts
inputMethodEngine.getInputMethodEngine().off('keyboardShow');
inputMethodEngine.getInputMethodEngine().off('keyboardHide');
```

## InputMethodAbility

**InputMethodAbility** is the core capability object of an input method application. It provides functions such as input method lifecycle management, panel creation and destruction, and event subscription. An input method application obtains this instance through [getInputMethodAbility](#inputmethodenginegetinputmethodability9).

Overview of core functions:
- Lifecycle event subscription: Subscribe to the input method binding event through **on('inputStart')** to obtain the [KeyboardController](#keyboardcontroller) and [InputClient](#inputclient9) instances, subscribe to the input method unbinding event through **on('inputStop')**, and subscribe to the soft keyboard display/hide event through **on('keyboardShow'|'keyboardHide')**.
- Panel management: Create an input method panel through [createPanel](#createpanel10), and destroy the panel through [destroyPanel](#destroypanel10). **createPanel** and **destroyPanel** must be called in pairs to prevent resource leakage.
- Subtype and security mode: Subscribe to the input method subtype change event through **on('setSubtype')**, subscribe to the security mode change event through **on('securityModeChange')**, and obtain the current security mode through [getSecurityMode](#getsecuritymode11).
- Private communication: Subscribes to application private data events through **on('privateCommand')**, which is used for private data interaction between the input method application and the bound application.
- Screen and window information: Subscribes to the caller window change event through **on('setCallingWindow')**, subscribes to the screen ID change event through **on('callingDisplayDidChange')**, and subscribes to the discard text event through **on('discardTypingText')**.

Typical call sequence:
1. The input method application calls **getInputMethodAbility()** in the **onCreate** lifecycle of [InputMethodExtensionAbility](js-apis-inputmethod-extension-ability.md) to obtain the instance.
2. Subscribe to the **on('inputStart')** event and obtain the **KeyboardController** and **InputClient** instances in the callback.
3. Call **createPanel()** in the **on('inputStart')** callback to create a panel, and call **panel.setUiContent()** to load the keyboard page.
4. Subscribe to the **on('keyboardShow'|'keyboardHide')** event, and call **panel.show()**/**panel.hide()** in the callback to display/hide the panel.
5. Calls **destroyPanel()** in the **onDestroy** lifecycle of **InputMethodExtensionAbility** to destroy the panel and cancel all event subscriptions.

In the following API examples, you must first use [getInputMethodAbility](#inputmethodenginegetinputmethodability9) to obtain an **InputMethodAbility** instance, and then call the APIs using the obtained instance.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

### on('inputStart')<sup>9+</sup>

on(type: 'inputStart', callback: (kbController: KeyboardController, inputClient: InputClient) => void): void

Enables listening for the input method binding event. This API uses an asynchronous callback to return the result.

Use case: When the edit box gains focus and binds the input method, the input method application needs to obtain the **KeyboardController** and **InputClient** instances for subsequent keyboard operations and text interaction.

Effect after use: When the edit box is bound to the input method application, the callback is triggered and the **KeyboardController** and **InputClient** instances are returned. The input method application can create a panel, load the keyboard page, and subscribe to **KeyboardDelegate** events in the callback.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                           | Mandatory| Description                                                        |
| -------- | ------------------------------- | ---- | ------------------------------------------------------------ |
| type     | string                        | Yes  | Event type, which is **'inputStart'**.|
| callback | (kbController: [KeyboardController](#keyboardcontroller), inputClient: [InputClient](#inputclient9)) => void | Yes | Callback invoked to return the instances related to input method operations. **kbController** is the keyboard controller instance, used to control keyboard display/hide; **inputClient** is the input client instance, used for text interaction with the edit box. |

**Example**

```ts
inputMethodEngine.getInputMethodAbility()
  .on('inputStart',
    (keyboardController: inputMethodEngine.KeyboardController, inputClient: inputMethodEngine.InputClient) => {
      // Use kbController and client to perform related operations.
    });
```

### off('inputStart')<sup>9+</sup>

off(type: 'inputStart', callback?: (kbController: KeyboardController, inputClient: InputClient) => void): void

Disables listening for the input method binding event. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                | Mandatory| Description                    |
| -------- | -------------------- | ---- | ------------------------ |
| type | string                                                       | Yes  | Event type, which is **'inputStart'**.|
| callback | (kbController: [KeyboardController](#keyboardcontroller), inputClient: [InputClient](#inputclient9)) => void | No| Callback to unregister. If this parameter is not specified, this API unregisters all callbacks for the specified type.|

**Example**

```ts
inputMethodEngine.getInputMethodAbility().off('inputStart');
```

### on('inputStop')<sup>9+</sup>

on(type: 'inputStop', callback: () => void): void

Enables listening for the input method unbinding event. This API uses an asynchronous callback to return the result.

Use case: The input method application needs to perform cleanup operations (such as hiding the panel and releasing resources) when the user switches the input method.

Effect after use: The callback is triggered when the input method application is unbound. The input method application should hide the panel, cancel event subscriptions, and release InputClient-related resources in the callback.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type  | Mandatory| Description                                                        |
| -------- | ------ | ---- | ------------------------------------------------------------ |
| type     | string | Yes  | Event type, which is **'inputStop'**.|
| callback | () => void | Yes | Callback function with no return parameter. |

**Example**

```ts
inputMethodEngine.getInputMethodAbility().on('inputStop', () => {
  console.info('inputMethodAbility inputStop');
});
```

### off('inputStop')<sup>9+</sup>

off(type: 'inputStop', callback: () => void): void

Disables listening for the input method stop event. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type  | Mandatory| Description                                                        |
| -------- | ------ | ---- | ------------------------------------------------------------ |
| type     | string | Yes  | Event type, which is **'inputStop'**.|
| callback | () => void | Yes | Called when unsubscription is complete. |

**Example**

```ts
inputMethodEngine.getInputMethodAbility().off('inputStop', () => {
  console.info('inputMethodAbility delete inputStop notification.');
});
```

### on('setCallingWindow')<sup>9+</sup>

on(type: 'setCallingWindow', callback: (wid: number) => void): void;

Enables listening for the window invocation setting event. This API uses an asynchronous callback to return the result.

Use case: The input method application needs to adjust the panel position or reposition it when the window of the bound application changes (such as when the application switches windows or in a multi-window scenario).

Effect after use: The callback is triggered when the calling window changes, and the new window ID is returned. The input method application can adjust the panel position based on the window ID.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type  | Mandatory| Description                                                        |
| -------- | ------ | ---- | ------------------------------------------------------------ |
| type     | string | Yes  | Event type, which is **'setCallingWindow'**.|
| callback | (wid: number) => void | Yes | Callback function, with the parameter being the ID of the caller's window. |

**Example**

```ts
inputMethodEngine.getInputMethodAbility().on('setCallingWindow', (windowId: number) => {
  console.info('inputMethodAbility setCallingWindow');
});
```

### off('setCallingWindow')<sup>9+</sup>

off(type: 'setCallingWindow', callback: (wid:number) => void): void

Disables listening for the window invocation setting event. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type  | Mandatory| Description                                                        |
| -------- | ------ | ---- | ------------------------------------------------------------ |
| type     | string | Yes  | Event type, which is **'setCallingWindow'**.|
| callback | (wid:number) => void | Yes  | Callback to unregister. If this parameter is not specified, this API unregisters all callbacks for the specified type.|

**Example**

```ts
inputMethodEngine.getInputMethodAbility().off('setCallingWindow', (windowId: number) => {
  console.info('inputMethodAbility delete setCallingWindow notification.');
});
```

### on('keyboardShow'|'keyboardHide')<sup>9+</sup>

on(type: 'keyboardShow'|'keyboardHide', callback: () => void): void

Enables listening for a keyboard visibility event. This API uses an asynchronous callback to return the result.

Use case: The input method application needs to perform corresponding UI update operations (such as adjusting the panel layout and updating the candidate word area) when the soft keyboard is displayed or hidden.

Effect after use: When the soft keyboard display request is triggered, the 'keyboardShow' callback is invoked, and the input method application should call **panel.show()** in the callback to display the panel. When the soft keyboard hide request is triggered, the 'keyboardHide' callback is invoked, and the input method application should call **panel.hide()** in the callback to hide the panel.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type  | Mandatory| Description                                                        |
| -------- | ------ | ---- | ------------------------------------------------------------ |
| type     | string | Yes  | Event type.<br>- The value **'keyboardShow'** indicates the keyboard display event.<br>- The value **'keyboardHide'** indicates the keyboard hiding event.|
| callback | () => void   | Yes  | Callback used to return the result.                                                  |

**Example**

```ts
inputMethodEngine.getInputMethodAbility().on('keyboardShow', () => {
  console.info('InputMethodAbility keyboardShow.');
});
inputMethodEngine.getInputMethodAbility().on('keyboardHide', () => {
  console.info('InputMethodAbility keyboardHide.');
});
```

### off('keyboardShow'|'keyboardHide')<sup>9+</sup>

off(type: 'keyboardShow'|'keyboardHide', callback?: () => void): void

Disables listening for a keyboard visibility event. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type  | Mandatory| Description                                                        |
| -------- | ------ | ---- | ------------------------------------------------------------ |
| type     | string | Yes   | Event type.<br>- The value **'keyboardShow'** indicates the keyboard display event.<br>- The value **'keyboardHide'** indicates the keyboard hiding event. |
| callback | () => void   | No   | Callback function to unsubscribe. If this parameter is not specified, all callback events corresponding to the type are unsubscribed. |

**Example**

```ts
inputMethodEngine.getInputMethodAbility().off('keyboardShow', () => {
  console.info('InputMethodAbility delete keyboardShow notification.');
});
inputMethodEngine.getInputMethodAbility().off('keyboardHide', () => {
  console.info('InputMethodAbility delete keyboardHide notification.');
});
```

### on('setSubtype')<sup>9+</sup>

on(type: 'setSubtype', callback: (inputMethodSubtype: InputMethodSubtype) => void): void

Enables listening for the input method subtype setting event. This API uses an asynchronous callback to return the result.

Use case: The input method application needs to switch to the corresponding keyboard layout or input logic when the subtype (such as language or input mode) changes.

Effect after use: The callback is triggered when the input method subtype changes, and the new input method subtype information is returned.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name   | Type| Mandatory | Description|
| -------- | --- | ---- | --- |
| type     | string | Yes  | Event type, which is **'setSubtype'**.|
| callback | (inputMethodSubtype: [InputMethodSubtype](js-apis-inputmethod-subtype.md)) => void | Yes | Callback invoked to return the set input method subtype (**InputMethodSubtype**). |

**Example**

```ts
import { InputMethodSubtype } from '@kit.IMEKit';

inputMethodEngine.getInputMethodAbility().on('setSubtype', (inputMethodSubtype: InputMethodSubtype) => {
  console.info('InputMethodAbility setSubtype.');
});
```

### off('setSubtype')<sup>9+</sup>

off(type: 'setSubtype', callback?: (inputMethodSubtype: InputMethodSubtype) => void): void

Disables listening for the input method subtype setting event. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type | Mandatory| Description  |
| ------- | ----- | ---- | ---- |
| type     | string | Yes  | Event type, which is **'setSubtype'**.|
| callback | (inputMethodSubtype: [InputMethodSubtype](js-apis-inputmethod-subtype.md)) => void | No  | Callback to unregister. If this parameter is not specified, this API unregisters all callbacks for the specified type. |

**Example**

```ts
inputMethodEngine.getInputMethodAbility().off('setSubtype', () => {
  console.info('InputMethodAbility delete setSubtype notification.');
});
```

### on('securityModeChange')<sup>11+</sup>

on(type: 'securityModeChange', callback: Callback< SecurityMode>): void

Enables listening for the security mode changes of the input method. This API uses an asynchronous callback to return the result.

Use case: When the security mode changes (for example, the edit box switches to password input mode or privacy mode), the input method application needs to adjust the keyboard behavior (for example, disable screenshots or switch to a secure keyboard layout).

Effect after use: The callback is triggered when the security mode changes, returning the current security mode value.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                                       | Mandatory| Description                                          |
| -------- | ------------------------------------------- | ---- | ---------------------------------------------- |
| type     | string                                      | Yes  | Event type, which is **'securityModeChange'**.|
| callback | Callback\<[SecurityMode](#securitymode11)> | Yes  | Callback used to return the current security mode.      |

**Example**

```ts
inputMethodEngine.getInputMethodAbility()
  .on('securityModeChange', (securityMode: inputMethodEngine.SecurityMode) => {
    console.info(`InputMethodAbility securityModeChange, security is ${securityMode}`);
  });
```

### off('securityModeChange')<sup>11+</sup>

off(type: 'securityModeChange', callback?: Callback< SecurityMode>): void

Disables listening for the security mode changes of the input method. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                                       | Mandatory| Description                                                        |
| -------- | ------------------------------------------- | ---- | ------------------------------------------------------------ |
| type     | string                                      | Yes  | Event type, which is **'securityModeChange'**.              |
| callback | Callback\<[SecurityMode](#securitymode11)> | No  | Callback to unregister. If this parameter is not specified, this API unregisters all callbacks for the specified type.|

**Example**

```ts
let securityChangeCallback: (securityMode: inputMethodEngine.SecurityMode) => void =
  (securityMode: inputMethodEngine.SecurityMode) => {
    console.info(`InputMethodAbility securityModeChange, security is ${securityMode}`);
  };
let inputMethodAbility: inputMethodEngine.InputMethodAbility = inputMethodEngine.getInputMethodAbility();
inputMethodAbility.on('securityModeChange', securityChangeCallback);
inputMethodAbility.off('securityModeChange', securityChangeCallback);
```

### on('privateCommand')<sup>12+</sup>

on(type: 'privateCommand', callback: Callback<Record<string, CommandDataType>>): void;

Enables listening for the private data event of the input method. This API uses an asynchronous callback to return the result.

Use case: Used when private data (such as custom commands and configuration information) needs to be transferred between the application and the input method. Only the system default input method application can subscribe to this event.

Effect after use: The callback is triggered when the bound application sends private data to the input method, returning the private data record.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                                         | Mandatory| Description                                      |
| -------- | --------------------------------------------- | ---- | ------------------------------------------ |
| type     | string                                        | Yes  | Event type, which is **'privateCommand'**.|
| callback | Callback<Record<string, [CommandDataType](#commanddatatype12)>> | Yes  | Callback used to return the private data sent to the input method application.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID| Error Message                                      |
| -------- | ---------------------------------------------- |
| 12800010 | not the preconfigured default input method. |

**Example**

```ts
let privateCommandCallback: (record: Record<string, inputMethodEngine.CommandDataType>) => void =
  (record: Record<string, inputMethodEngine.CommandDataType>) => {
    for (const key in record) {
      console.info(`private command key: ${key}, value: ${record[key]}`);
    }
  }
inputMethodEngine.getInputMethodAbility().on('privateCommand', privateCommandCallback);
```

### off('privateCommand')<sup>12+</sup>

off(type: 'privateCommand', callback?: Callback<Record<string, CommandDataType>>): void

Disables listening for the private data event of the input method. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                                       | Mandatory| Description                                                        |
| -------- | ------------------------------------------- | ---- | ------------------------------------------------------------ |
| type     | string                                      | Yes  | Event type, which is **'privateCommand'**.                  |
| callback | Callback<Record<string, [CommandDataType](#commanddatatype12)>> | No  | Callback to unregister. If this parameter is not specified, this API unregisters all callbacks for the specified type.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID| Error Message                                      |
| -------- | ---------------------------------------------- |
| 12800010 | not the preconfigured default input method. |

**Example**

```ts
let privateCommandCallback: (record: Record<string, inputMethodEngine.CommandDataType>) => void =
  (record: Record<string, inputMethodEngine.CommandDataType>) => {
    for (const key in record) {
      console.info(`private command key: ${key}, value: ${record[key]}`);
    }
  }

inputMethodEngine.getInputMethodAbility().off('privateCommand', privateCommandCallback);
```

### on('callingDisplayDidChange')<sup>18+</sup>

on(type: 'callingDisplayDidChange', callback: Callback\<number>): void

Enables listening for changes of the screen ID of the window associated with the edit box. This API uses an asynchronous callback to return the result.

Use case: In a multi-screen device scenario, when the edit box switches between different screens, the input method application needs to adjust the panel position and size based on the new screen ID.

Effect after use: The callback is triggered when the screen ID of the edit box changes, returning the new screen ID.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                                         | Mandatory| Description                                      |
| -------- | --------------------------------------------- | ---- | ------------------------------------------ |
| type     | string                                        | Yes  | Event type, which is **'callingDisplayDidChange'**.|
| callback |  Callback\<number> | Yes  | Callback used to return the screen ID of the window corresponding to the edit box.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                      |
| -------- | ---------------------------------------------- |
| 801 | Capability not supported. Possible causes: 1. The hardware does not support the capability; 2. The chip does not support the capability; 3. A dependent service feature is not supported. |

**Example**

```ts
inputMethodEngine.getInputMethodAbility().on('callingDisplayDidChange', (displayId: number) => {
  console.info(`display id: ${displayId}`);
});
inputMethodEngine.getInputMethodAbility().on('callingDisplayDidChange', callingDisplayDidChangeCallback);
```

### off('callingDisplayDidChange')<sup>18+</sup>

off(type: 'callingDisplayDidChange', callback?: Callback\<number>): void

Disables listening for changes of the screen ID of the window associated with the edit box. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                                       | Mandatory| Description                                                        |
| -------- | ------------------------------------------- | ---- | ------------------------------------------------------------ |
| type     | string                                      | Yes  | Event type, which is **'callingDisplayDidChange'**.                  |
| callback | Callback\<number>  | No  | Callback to unregister. If this parameter is not specified, this API unregisters all callbacks for the specified type.|

**Example**

```ts
inputMethodEngine.getInputMethodAbility().off('callingDisplayDidChange', (displayId: number) => {
  console.info('InputMethodAbility delete calling display notification.');
});
```

### on('discardTypingText')<sup>20+</sup>

on(type: 'discardTypingText', callback: Callback&lt;void&gt; ): void

Subscribes to the event that the edit box application sends \u201c to clear candidate words \u201d to the input method. This API uses an asynchronous callback to return the result.

Use case: Used when the edit box application needs to notify the input method to clear the current candidate word list (for example, when the user switches the input box or submits a form).

Effect after use: The callback is triggered when the edit box application sends a request to clear candidate words. The input method application should clear the candidate word list and pre-input text in the callback.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                                         | Mandatory| Description                                      |
| -------- | --------------------------------------------- | ---- | ------------------------------------------ |
| type     | string                                        | Yes  | Event type, which is **'discardTypingText'**.<br> - **'discardTypingText'**: indicates subscribing to the event that the editor application sends "discard candidate words" to the input method.|
| callback | Callback&lt;void&gt; | Yes | Callback used to return the result. |

**Example**

```ts
inputMethodEngine.getInputMethodAbility().on('discardTypingText', () => {
  console.info('InputMethodAbility discard the typing text.');
});
```

### off('discardTypingText')<sup>20+</sup>

off(type: 'discardTypingText', callback?: Callback&lt;void&gt; ): void

Unsubscribes from the event that the edit box application sends \u201c to clear candidate words \u201d to the input method. This API uses an asynchronous callback to return the result.

Use case: Used when the edit box application needs to notify the input method to clear the current candidate word list (for example, when the user switches the input box or submits a form).

Effect after use: The callback is triggered when the edit box application sends a request to clear candidate words. The input method application should clear the candidate word list and pre-input text in the callback.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                                       | Mandatory| Description                                                        |
| -------- | ------------------------------------------- | ---- | ------------------------------------------------------------ |
| type     | string                                      | Yes  | Event type, which is **'discardTypingText'**.<br> - **'discardTypingText'**: indicates unsubscribing from the event that the editing box application sends 'discard candidate words' to the input method.|
| callback | Callback&lt;void&gt;   | No   | Callback function to unsubscribe from. If this parameter is not specified, all callback events corresponding to the type are unsubscribed from. |

**Example**

```ts
inputMethodEngine.getInputMethodAbility().off('discardTypingText', () => {
  console.info('InputMethodAbility discard the typing text.');
});
```

### getSecurityMode<sup>11+</sup>

getSecurityMode(): SecurityMode

Obtains the current security mode of the input method.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type                           | Description      |
| ------------------------------- | ---------- |
| [SecurityMode](#securitymode11) | Security mode.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID| Error Message                      |
| -------- | ------------------------------ |
| 12800004 | not an input method application. |

**Example**

```ts
let security: inputMethodEngine.SecurityMode = inputMethodEngine.getInputMethodAbility().getSecurityMode();
console.info(`getSecurityMode, securityMode is : ${security}`);
```

### createPanel<sup>10+</sup>

createPanel(ctx: BaseContext, info: PanelInfo, callback: AsyncCallback\<Panel>): void

Creates an input method panel. This API can be called only by an input method application in [InputMethodExtensionAbility](js-apis-inputmethod-extension-ability.md). This API uses an asynchronous callback to return the result.

Paired calls:
- After **createPanel()** is called to create a panel, [destroyPanel](#destroypanel10) must be called to destroy the panel after use to release resources.
- If **destroyPanel()** is not called, panel resources leak, which affects system resource usage.
- A single input method application can create only one soft keyboard panel and one status bar panel.

> **NOTE**
>
> A single input method application can create only one soft keyboard panel ([SOFT_KEYBOARD](#paneltype10)) and one status bar panel ([STATUS_BAR](#paneltype10)).<br>
> The input method panel does not support creating child windows. For example, it does not support using **window.createWindow** to [set application subwindows](../../windowmanager/application-window-fa.md#setting-an-app-subwindow), or using [bindContextMenu](../apis-arkui/arkui-ts/ts-universal-attributes-menu.md#bindcontextmenu8), [CustomDialog](../apis-arkui/arkui-ts/ts-methods-custom-dialog-box.md) and other APIs to create subwindows. You are advised to use non-subwindow alternatives, such as [Dialog](../apis-arkui/arkui-ts/ohos-arkui-advanced-Dialog.md), [bindMenu](../apis-arkui/arkui-ts/ts-universal-attributes-menu.md#bindmenu), or set **showInSubwindow** to **false**.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type       | Mandatory| Description                    |
| ------- | ----------- | ---- | ------------------------ |
| ctx     | [BaseContext](../apis-ability-kit/js-apis-inner-application-baseContext.md) | Yes  | Current context of the input method.|
| info    | [PanelInfo](#panelinfo10)   | Yes  | Information about the input method panel.|
| callback | AsyncCallback\<[Panel](#panel10)> | Yes | Callback function. When the input method panel is created successfully, **err** is **undefined** and **data** is the obtained **Panel** object; otherwise, it is an error object. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID  | Error Message                      |
| ---------- | ----------------------------- |
| 401        | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 12800004   | not an input method application. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { inputMethodEngine, InputMethodExtensionAbility } from '@kit.IMEKit';
import { Want } from '@kit.AbilityKit';

// Create the panel information, set the panel type to soft keyboard and the state to fixed.
let panelInfo: inputMethodEngine.PanelInfo = {
  type: inputMethodEngine.PanelType.SOFT_KEYBOARD,
  flag: inputMethodEngine.PanelFlag.FLG_FIXED
}

class InputMethodExt extends InputMethodExtensionAbility {
    onCreate(want: Want): void {
        console.info(`onCreate, want: ${want.abilityName}`);
        // context is the context object provided by the InputMethodExtensionAbility class and does not need to be obtained separately.
        if (this.context) {
            // Create the input method panel.
            inputMethodEngine.getInputMethodAbility()
            .createPanel(this.context, panelInfo, (err: BusinessError, panel: inputMethodEngine.Panel) => {
                if (err) {
                console.error(`Failed to createPanel. Code is ${err.code}, message is ${err.message}`);
                return;
              }
                console.info('Succeed in creating panel.');
            })
        }
    }
}
```

### createPanel<sup>10+</sup>

createPanel(ctx: BaseContext, info: PanelInfo): Promise&lt;Panel&gt;

Creates an input method panel. This API can be called only by an input method application in the [InputMethodExtensionAbility](js-apis-inputmethod-extension-ability.md) class. This API uses a promise to return the result.

> **NOTE**
>
> A single input method application can create only one soft keyboard panel ([SOFT_KEYBOARD](#paneltype10)) and one status bar panel ([STATUS_BAR](#paneltype10)).<br>
> The input method panel does not support creating child windows. For example, it does not support using **window.createWindow** to [set application subwindows](../../windowmanager/application-window-fa.md#setting-an-app-subwindow), or using [bindContextMenu](../apis-arkui/arkui-ts/ts-universal-attributes-menu.md#bindcontextmenu8), [CustomDialog](../apis-arkui/arkui-ts/ts-methods-custom-dialog-box.md) and other APIs to create subwindows. You are advised to use non-subwindow alternatives, such as [Dialog](../apis-arkui/arkui-ts/ohos-arkui-advanced-Dialog.md), [bindMenu](../apis-arkui/arkui-ts/ts-universal-attributes-menu.md#bindmenu), or set **showInSubwindow** to **false**.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type       | Mandatory| Description                    |
| ------- | ----------- | ---- | ------------------------ |
| ctx     | [BaseContext](../apis-ability-kit/js-apis-inner-application-baseContext.md) | Yes  | Current context of the input method.|
| info    | [PanelInfo](#panelinfo10)   | Yes  | Information about the input method panel.|

**Return value**
| Type  | Description                                                                |
| ------- | ------------------------------------------------------------------ |
| Promise&lt;[Panel](#panel10)&gt; | Promise used to return the Panel object.  |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID  | Error Message                      |
| ---------- | ----------------------------- |
| 401        | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 12800004   | not an input method application. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { inputMethodEngine, InputMethodExtensionAbility } from '@kit.IMEKit';
import { Want } from '@kit.AbilityKit';

// Create panel information, set the panel type to soft keyboard and the state to fixed.
let panelInfo: inputMethodEngine.PanelInfo = {
  type: inputMethodEngine.PanelType.SOFT_KEYBOARD,
  flag: inputMethodEngine.PanelFlag.FLG_FIXED
}

class InputMethodExt extends InputMethodExtensionAbility {
    onCreate(want: Want): void {
        console.info(`onCreate, want: ${want.abilityName}`);
        if (this.context) {
            inputMethodEngine.getInputMethodAbility().createPanel(this.context, panelInfo)
                .then((panel: inputMethodEngine.Panel) => {
                console.info('Succeed in creating panel.');
            }).catch((err: BusinessError) => {
                console.error(`Failed to create panel. Code is ${err.code}, message is ${err.message}`);
            })
        }
    }
}
```

### destroyPanel<sup>10+</sup>

destroyPanel(panel: Panel, callback: AsyncCallback&lt;void&gt; ): void

Destroys an input method panel. This API must be called after a panel is created by [createPanel](#createpanel10). This API uses an asynchronous callback to return the result.

Paired calls:
- This API must be used together with [createPanel](#createpanel10) to destroy the input method panel created by **createPanel()**.
- The panel to be destroyed must be a panel object that has been created successfully.
- Failure to destroy a panel properly causes resource leakage. It is recommended that **destroyPanel()** be called in a timely manner to release resources after the panel is no longer used.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type       | Mandatory| Description                    |
| ------- | ----------- | ---- | ------------------------ |
| panel     | [Panel](#panel10) | Yes  | Input method panel to destroy.|
| callback | AsyncCallback&lt;void&gt;  | Yes   | Callback used to return the result. If the input method panel is destroyed successfully, **err** is **undefined**. Otherwise, **err** is an error object.  |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                               |
| -------- | ------------------------------------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800008 | Failed to initialize or submit the asynchronous operation.  |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

// Create panel information, set the panel type to soft keyboard, and set the state to fixed.
let panelInfo: inputMethodEngine.PanelInfo = {
  type: inputMethodEngine.PanelType.SOFT_KEYBOARD,
  flag: inputMethodEngine.PanelFlag.FLG_FIXED
}

// Use in the InputMethodExtensionAbility class.
let inputPanel: inputMethodEngine.Panel | undefined = undefined;
inputMethodEngine.getInputMethodAbility().createPanel(this.context, panelInfo, (err: BusinessError, panel: inputMethodEngine.Panel) => {
  if (err) {
    console.error(`Failed to create panel. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  inputPanel = panel;
  console.info('Succeed in creating panel.');
  // Destroy after successful creation.
  if (inputPanel) {
    inputMethodEngine.getInputMethodAbility().destroyPanel(inputPanel, (err: BusinessError) => {
      if (err) {
        console.error(`Failed to destroy panel. Code is ${err.code}, message is ${err.message}`);
        return;
      }
      console.info('Succeed in destroying panel.');
    });
  }
});
```

### destroyPanel<sup>10+</sup>

destroyPanel(panel: Panel): Promise&lt;void&gt; 

Destroys the specified input method panel. This API uses a promise to return the result.

Paired calls:
- This API must be used together with [createPanel](#createpanel10) to destroy the input method panel created by **createPanel()**.
- The panel to be destroyed must be a panel object that has been created successfully.
- Failure to destroy a panel properly causes resource leaks. It is recommended that **destroyPanel()** be called in a timely manner to release resources after the panel is no longer used.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type       | Mandatory| Description                    |
| ---------| ----------- | ---- | ------------------------ |
| panel    | [Panel](#panel10)       | Yes  | Input method panel to destroy.     |

**Return value**
| Type   | Description                                                                |
| ------- | -------------------------------------------------------------------- |
| Promise&lt;void&gt;  | Promise that returns no value.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                               |
| -------- | ------------------------------------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800008 | Failed to initialize or submit the asynchronous operation. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

// Create the panel information, set the panel type to soft keyboard, and set the state to fixed.
let panelInfo: inputMethodEngine.PanelInfo = {
  type: inputMethodEngine.PanelType.SOFT_KEYBOARD,
  flag: inputMethodEngine.PanelFlag.FLG_FIXED
}

let inputPanel: inputMethodEngine.Panel | undefined = undefined;
// context is the context object provided by the InputMethodExtensionAbility class, and no additional acquisition is required.
if (this.context) {
  inputMethodEngine.getInputMethodAbility()
    .createPanel(this.context, panelInfo, (err: BusinessError, panel: inputMethodEngine.Panel) => {
      if (err) {
        console.error(`Failed to create panel. Code is ${err.code}, message is ${err.message}`);
        return;
      }
      inputPanel = panel;
      console.info('Succeed in creating panel.');
    })
}

if (inputPanel) {
  inputMethodEngine.getInputMethodAbility().destroyPanel(inputPanel).then(() => {
    console.info('Succeed in destroying panel.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to destroy panel. Code is ${err.code}, message is ${err.message}`);
  });
}
```

## KeyboardDelegate

Defines a keyboard event listening proxy object, which is used by the input method application to listen for physical keyboard key events and edit box text/cursor/selection change events. The input method application obtains this instance through [getKeyboardDelegate](#inputmethodenginegetkeyboarddelegate9).

Overview of core functions:
- Physical keyboard key event: subscribes to the press/release events of physical keys through **on('keyDown'|'keyUp')**, and subscribes to more complete key events (including combination key information) through **on('keyEvent')**. If the callback returns true, the key event is consumed; if it returns false, the key event is not consumed.
- Cursor and selection change event: subscribes to the cursor position change event through **on('cursorContextChange')**, and subscribes to the text selection change event through **on('selectionChange')**. The input method application can adjust the candidate word position or input strategy based on these events.
- Text change event: subscribes to the edit box text content change event through **on('textChange')**. The input method application can update candidate words or input suggestions accordingly.
- Edit box attribute change event: subscribes to the edit box attribute change event through **on('editorAttributeChanged')**. The input method application can dynamically adjust the keyboard layout based on the edit box attribute change.

When to use:
- When developing the physical keyboard shortcut processing function, subscribe to the **on('keyDown'|'keyUp')** or **on('keyEvent')** event to intercept specific keys.
- When the input method behavior needs to be adjusted based on the real-time status (cursor, selection, text, and attribute) of the edit box, subscribe to the corresponding **on** event.

In the following API examples, you must first use [getKeyboardDelegate](#inputmethodenginegetkeyboarddelegate9) to obtain a **KeyboardDelegate** instance, and then call the APIs using the obtained instance.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

### on('keyDown'|'keyUp')

on(type: 'keyDown'|'keyUp', callback: (event: KeyEvent) => boolean): void

Enables listening for a physical keyboard event. This API uses an asynchronous callback to return the result.

Use case: Implement shortcut key functions, intercept special keys, and process function keys (such as delete and Enter).

Effect after use: when a physical key is pressed or released, the callback is triggered, and the callback function returns the key information. If the key event is consumed by the event subscriber, the callback should return **true**; otherwise, it returns **false**. When **true** is returned, the key event is no longer delivered to the edit box; when **false** is returned, the key event continues to be delivered to the edit box.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                           | Mandatory| Description                                                 |
| -------- | ------------------------------- | ---- |-----------------------------------------------------|
| type   | string         | Yes  | Event type.<br>- The value **'keyDown'** indicates the keydown event.<br>- The value **'keyUp'** indicates the keyup event.|
| callback | (event: [KeyEvent](#keyevent)) => boolean | Yes| Callback used to return the key information. If the event is consumed by the event subscriber, **true** is returned. Otherwise, **false** is returned.  |

**Example**

```ts
inputMethodEngine.getKeyboardDelegate().on('keyUp', (keyEvent: inputMethodEngine.KeyEvent) => {
  console.info(`inputMethodEngine keyCode.(keyUp): ${keyEvent.keyCode}`);
  console.info(`inputMethodEngine keyAction.(keyUp): ${keyEvent.keyAction}`);
  return true;
});
inputMethodEngine.getKeyboardDelegate().on('keyDown', (keyEvent: inputMethodEngine.KeyEvent) => {
  console.info(`inputMethodEngine keyCode.(keyDown): ${keyEvent.keyCode}`);
  console.info(`inputMethodEngine keyAction.(keyDown): ${keyEvent.keyAction}`);
  return true;
});
```

### off('keyDown'|'keyUp')

off(type: 'keyDown'|'keyUp', callback?: (event: KeyEvent) => boolean): void

Unsubscribes from the press or release event of a physical key on the hard keyboard (that is, the physical keyboard).

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name   | Type    | Mandatory | Description |
| -------- | ------- | ---- | ----- |
| type     | string  | Yes  | Event type.<br>- The value **'keyDown'** indicates the keydown event.<br>- The value **'keyUp'** indicates the keyup event.|
| callback | (event: [KeyEvent](#keyevent)) => boolean | No   | Callback function for unsubscription, used to cancel the subscription to a specific keyboard key event. When **callback** is passed in, the subscription to the specified callback is canceled. When the parameter is not specified, all corresponding callback events of the **type** are unsubscribed.   |

**Example**

```ts
inputMethodEngine.getKeyboardDelegate().off('keyUp', (keyEvent: inputMethodEngine.KeyEvent) => {
  console.info('delete keyUp notification.');
  return true;
});
inputMethodEngine.getKeyboardDelegate().off('keyDown', (keyEvent: inputMethodEngine.KeyEvent) => {
  console.info('delete keyDown notification.');
  return true;
});
```

### on('keyEvent')<sup>10+</sup>

on(type: 'keyEvent', callback: (event: InputKeyEvent) => boolean): void

Subscribes to the hard keyboard (that is, the physical keyboard) event. This API uses an asynchronous callback to return the result. Compared with **on('keyDown'|'keyUp')**, **on('keyEvent')** provides more complete key event information (including the Ctrl/Shift/Alt states of key combinations, **unicodeChar**, and so on), and is suitable for scenarios that require processing key combinations or obtaining richer key information.

Use case: scenarios that require processing key combinations (such as **Ctrl**+**C** and **Shift**+**Enter**) or obtaining more complete key information (such as **unicodeChar** and **ctrlKey**).

Effect after use: The callback is invoked when a physical key event is triggered. If the key event is consumed by the event subscriber, the callback returns **true**; otherwise, it returns **false**.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type    | Mandatory| Description                                                        |
| -------- | -------- | ---- | ------------------------------------------------------------ |
| type     | string   | Yes  | Event type, which is **'keyEvent'**.|
| callback | (event: [InputKeyEvent](../apis-input-kit/js-apis-keyevent.md#keyevent)) => boolean | Yes  | Callback used to return the result. The input parameter is the key event information and the return value is of the Boolean type.<br>- Input parameter: [InputKeyEvent](../apis-input-kit/js-apis-keyevent.md#keyevent).<br>- If the event is consumed by the event subscriber, **true** is returned. Otherwise, **false** is returned.|

**Example**

```ts
import type { KeyEvent } from '@kit.InputKit';

inputMethodEngine.getKeyboardDelegate().on('keyEvent', (keyEvent: KeyEvent) => {
  console.info(`inputMethodEngine keyEvent.action:${ keyEvent.action}`);
  console.info(`inputMethodEngine keyEvent.key.code: ${keyEvent.key.code}`);
  console.info(`inputMethodEngine keyEvent.ctrlKey: ${keyEvent.ctrlKey}`);
  console.info(`inputMethodEngine keyEvent.unicodeChar: ${keyEvent.unicodeChar}`);
  return true;
});
```

### off('keyEvent')<sup>10+</sup>

off(type: 'keyEvent', callback?: (event: InputKeyEvent) => boolean): void

Disables listening for a keyboard event. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type    | Mandatory| Description                                                        |
| -------- | -------- | ---- | ------------------------------------------------------------ |
| type     | string   | Yes  | Event type, which is **'keyEvent'**.|
| callback | (event: [InputKeyEvent](../apis-input-kit/js-apis-keyevent.md#keyevent)) => boolean | No   | Callback function for unsubscription, used to cancel a specific keyboard event subscription. When callback is passed in, the subscription of the specified callback is canceled. When the parameter is not specified, all corresponding callback events of the type are unsubscribed.|

**Example**

```ts
import type { KeyEvent } from '@kit.InputKit';

inputMethodEngine.getKeyboardDelegate().off('keyEvent', (keyEvent: KeyEvent) => {
  console.info('This is a callback function which will be deregistered.');
  return true;
});
inputMethodEngine.getKeyboardDelegate().off('keyEvent');
```

### on('cursorContextChange')

on(type: 'cursorContextChange', callback: (x: number, y:number, height:number) => void): void

Enables listening for the cursor change event. This API uses an asynchronous callback to return the result.

Use case: Updating the display position of candidate words in real time, adjusting the input method UI based on the cursor position, and implementing a floating menu that follows the cursor.

Effect after use: The callback is triggered when the cursor position in the edit box changes, returning the x-coordinate, y-coordinate, and height of the cursor. The input method application can adjust the positioning of the candidate word window or panel accordingly.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name   | Type | Mandatory | Description |
| -------- | ---- | ---- | ----- |
| type     | string | Yes  | Event type, which is **'cursorContextChange'**.|
| callback | (x: number, y: number, height: number) => void | Yes | Callback function that returns the cursor information.<br/>- x is the x-coordinate of the upper end of the cursor, in px; y is the y-coordinate of the upper end of the cursor, in px; height is the height of the cursor, in px. |

**Example**

```ts
inputMethodEngine.getKeyboardDelegate().on('cursorContextChange', (x: number, y: number, height: number) => {
  console.info('inputMethodEngine cursorContextChange x:' + x);
  console.info('inputMethodEngine cursorContextChange y:' + y);
  console.info('inputMethodEngine cursorContextChange height:' + height);
});
```

### off('cursorContextChange')

off(type: 'cursorContextChange', callback?: (x: number, y: number, height: number) => void): void

Unsubscribes from the cursor change event.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name   | Type | Mandatory | Description  |
| -------- | ---- | ---- | ------ |
| type     | string  | Yes  | Event type, which is **'cursorContextChange'**.|
| callback | (x: number, y:number, height:number) => void | No  | Callback to unregister. If this parameter is not specified, this API unregisters all callbacks for the specified type.|

**Example**

```ts
inputMethodEngine.getKeyboardDelegate().off('cursorContextChange');
```
### on('selectionChange')

on(type: 'selectionChange', callback: (oldBegin: number, oldEnd: number, newBegin: number, newEnd: number) => void): void

Enables listening for the text selection change event. This API uses an asynchronous callback to return the result.

Use case: Listening for the user's text selection to provide quick operations such as cut, copy, and paste, displaying related suggestions based on the selected text, and implementing text editing assistance features.

Effect after use: The callback is triggered when the text selection range in the edit box changes, returning the starting and ending subscripts of the selection before and after the change.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name   | Type  | Mandatory| Description  |
| -------- | ----- | ---- | ---- |
| type     | string  | Yes  | Event type, which is **'selectionChange'**.|
| callback | (oldBegin: number, oldEnd: number, newBegin: number, newEnd: number) => void | Yes  | Callback used to return the text selection information.<br>- **oldBegin**: start of the selected text before the change.<br>- **oldEnd**: end of the selected text before the change.<br>- **newBegin**: start of the selected text after the change.<br>- **newEnd**: end of the selected text after the change.|

**Example**

```ts
inputMethodEngine.getKeyboardDelegate()
  .on('selectionChange', (oldBegin: number, oldEnd: number, newBegin: number, newEnd: number) => {
    console.info('selectionChange oldBegin:' + oldBegin);
    console.info('selectionChange oldEnd:' + oldEnd);
    console.info('selectionChange newBegin:' + newBegin);
    console.info('selectionChange newEnd:' + newEnd);
  });
```

### off('selectionChange')

off(type: 'selectionChange', callback?: (oldBegin: number, oldEnd: number, newBegin: number, newEnd: number) => void): void

Unsubscribes from the text selection range change event.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type | Mandatory| Description    |
| -------- | ------- | ---- | ------- |
| type     | string  | Yes  | Event type, which is **'selectionChange'**.|
| callback | (oldBegin: number, oldEnd: number, newBegin: number, newEnd: number) => void | No  | Callback to unregister. If this parameter is not specified, this API unregisters all callbacks for the specified type.|

**Example**

```ts
inputMethodEngine.getKeyboardDelegate()
  .off('selectionChange', (oldBegin: number, oldEnd: number, newBegin: number, newEnd: number) => {
    console.info('delete selectionChange notification.');
  });
```


### on('textChange')

on(type: 'textChange', callback: (text: string) => void): void

Enables listening for the text change event. This API uses an asynchronous callback to return the result.

Use case: The input method application needs to update candidate words based on changes in the text content of the edit box, provide intelligent input suggestions, and implement associative input.

Effect after use: The callback is triggered when the text content of the edit box changes, returning the complete text content of the current edit box.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type  | Mandatory| Description                                                        |
| -------- | ------ | ---- | ------------------------------------------------------------ |
| type     | string | Yes  | Event type, which is **'textChange'**.|
| callback | (text: string) => void | Yes  | Callback used to return the text content.|

**Example**

```ts
inputMethodEngine.getKeyboardDelegate().on('textChange', (text: string) => {
  console.info('inputMethodEngine textChange. text:' + text);
});
```

### off('textChange')

off(type: 'textChange', callback?: (text: string) => void): void

Disables listening for the text change event. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type  | Mandatory| Description                                                        |
| -------- | ------ | ---- | ------------------------------------------------------------ |
| type     | string | Yes  | Event type, which is **'textChange'**.|
| callback | (text: string) => void | No  | Callback to unregister. If this parameter is not specified, this API unregisters all callbacks for the specified type.|

**Example**

```ts
inputMethodEngine.getKeyboardDelegate().off('textChange', (text: string) => {
  console.info('delete textChange notification. text:' + text);
});
```

### on('editorAttributeChanged')<sup>10+</sup>

on(type: 'editorAttributeChanged', callback: (attr: EditorAttribute) => void): void

Enables listening for the edit box attribute change event. This API uses an asynchronous callback to return the result.

Use case: The input method application needs to dynamically adjust the keyboard layout based on edit box attribute changes (such as the input type switching from text to number, and the Enter key type switching from "Search" to "Send").

Effect after use: The callback is triggered when the edit box attribute changes, and returns the changed edit box attribute information (including inputPattern and enterKeyType). The input method application can re-adjust the keyboard layout accordingly.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type  | Mandatory| Description                                                        |
| -------- | ------ | ---- | ------------------------------------------------------------ |
| type     | string | Yes   | Edit box attribute change event. The fixed value is 'editorAttributeChanged'. |
| callback | (attr: [EditorAttribute](#editorattribute)) => void | Yes  | Callback used to return the changed edit box attribute.|

**Example**

```ts
inputMethodEngine.getKeyboardDelegate()
  .on('editorAttributeChanged', (editorAttribute: inputMethodEngine.EditorAttribute) => {
    console.info(`Succeeded in receiving attribute of editor, inputPattern = ${editorAttribute.inputPattern}, enterKeyType = ${editorAttribute.enterKeyType}`);
  });
```

### off('editorAttributeChanged')<sup>10+</sup>

off(type: 'editorAttributeChanged', callback?: (attr: EditorAttribute) => void): void

Disables listening for the edit box attribute change event. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type  | Mandatory| Description                                                        |
| -------- | ------ | ---- | ------------------------------------------------------------ |
| type     | string | Yes   | Edit box attribute change event. The fixed value is 'editorAttributeChanged'. |
| callback | (attr: [EditorAttribute](#editorattribute)) => void | No  | Callback used for unsubscription. If this parameter is not specified, this API unregisters all callbacks for the specified type by default.|

**Example**

```ts
inputMethodEngine.getKeyboardDelegate().off('editorAttributeChanged');
```

## Panel<sup>10+</sup>

Panel is an input method panel object that provides functions such as panel page loading, display/hide, size adjustment, position movement, and mode switching. A Panel instance is obtained through the [createPanel](#createpanel10) API of InputMethodAbility. After use, [destroyPanel](#destroypanel10) must be called to destroy it and release resources. createPanel and destroyPanel must be called in pairs.

Overview of core functions:
- Page loading: Load keyboard page content for the panel through [setUiContent](#setuicontent10). It supports loading a normal page and a page associated with LocalStorage.
- Display and hide: Display the panel through [show](#show10), and hide the panel through [hide](#hide10). The display/hide of the panel can also be monitored by subscribing to the **on('show')**/**on('hide')** events to listen for status changes.
- Size and position adjustment: Adjust the panel size through [resize](#resize10), move the panel position through [moveTo](#moveto10), drag to move the panel through [startMoving](#startmoving15), and adjust the panel area through [adjustPanelRect](#adjustpanelrect12)/[updatePanelRect](#updatepanelrect)/[updateRegion](#updateregion15).
- Mode setting: Switch the panel between fixed and floating states through [changeFlag](#changeflag10), set the privacy mode through [setPrivacyMode](#setprivacymode11), and set/obtain the immersive mode through [setImmersiveMode](#setimmersivemode15)/[getImmersiveMode](#getimmersivemode15).
- Event listening: Listen for panel status change events through on('show')/on('hide')/on('sizeChange').

Panel lifecycle:
1. Create a **Panel** instance and specify the panel type and flag in [createPanel](#createpanel10) of **InputMethodAbility**.
2. Call [setUiContent](#setuicontent10) to load the keyboard page content.
3. Call [show](#show10) to display the panel for user interaction.
4. Call APIs such as resize, moveTo, and changeFlag to dynamically adjust the panel as required.
5. Call [destroyPanel](#destroypanel10) to destroy the panel and release resources after use.

In the following API examples, you must first use [createPanel](#createpanel10) to obtain a **Panel** instance, and then call the APIs using the obtained instance.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

### setUiContent<sup>10+</sup>

setUiContent(path: string, callback: AsyncCallback&lt;void&gt; ): void

Loads content from a page to this input method panel. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| path | string | Yes | Path of the specific page. The path length is recommended to be no more than 1024 characters. |
| callback | AsyncCallback&lt;void&gt; | Yes | Callback function. When the panel page content is loaded successfully, err is undefined; otherwise, err is an error object. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                               |
| -------- | ------------------------------------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

// Set the input method panel content.
// The panel object is obtained through the createPanel API. For details, see the createPanel example.
panel.setUiContent('pages/page2/page2', (err: BusinessError) => {
  if (err) {
    console.error(`Failed to setUiContent. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  console.info('Succeeded in setting the content.');
});
```

### setUiContent<sup>10+</sup>

setUiContent(path: string): Promise&lt;void&gt; 

Loads content from a page to this input method panel. This API uses a promise to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| path | string | Yes | Path of the specific page. The path length is recommended to be no more than 1024 characters. |

**Return value**

| Type  | Description                            |
| ------- | ------------------------------ |
| Promise&lt;void&gt;  | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                               |
| -------- | ------------------------------------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

panel.setUiContent('pages/page2/page2').then(() => {
  console.info('Succeeded in setting the content.');
}).catch((err: BusinessError) => {
  console.error(`Failed to setUiContent. Code is ${err.code}, message is ${err.message}`);
});
```

### setUiContent<sup>10+</sup>

setUiContent(path: string, storage: LocalStorage, callback: AsyncCallback&lt;void&gt; ): void

Loads content from a page linked to LocalStorage to this input method panel. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| path | string | Yes | Path of the specific page associated with LocalStorage. The path length is recommended not to exceed 1024 characters. |
| storage | [LocalStorage](../apis-arkui/arkui-ts/ts-state-management.md#localstorage9) | Yes | Storage unit that provides storage for mutable and immutable state attributes within the application scope. |
| callback | AsyncCallback&lt;void&gt; | Yes | Callback function. When the panel page content is loaded successfully, err is undefined; otherwise, err is an error object. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                               |
| -------- | ------------------------------------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

// Create and initialize the LocalStorage object.
let storage: LocalStorage = new LocalStorage();
storage.setOrCreate('storageSimpleProp', 121);
panel.setUiContent('pages/page2/page2', storage, (err: BusinessError) => {
  if (err) {
    console.error(`Failed to setUiContent. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  console.info('Succeeded in setting the content.');
});
```

### setUiContent<sup>10+</sup>

setUiContent(path: string, storage: LocalStorage): Promise&lt;void&gt; 

Loads content from a page linked to LocalStorage to this panel. This API uses a promise to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| path | string | Yes | Path of the specific page. The path length is recommended to be no more than 1024 characters. |
| storage | [LocalStorage](../apis-arkui/arkui-ts/ts-state-management.md#localstorage9) | Yes  | Storage unit that provides storage for mutable and immutable state variables in the application.|

**Return value**

| Type  | Description                            |
| ------- | ------------------------------ |
| Promise&lt;void&gt;  | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                               |
| -------- | ------------------------------------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

// Create and initialize the LocalStorage object.
let storage: LocalStorage = new LocalStorage();
storage.setOrCreate('storageSimpleProp', 121);
panel.setUiContent('pages/page2/page2', storage).then(() => {
  console.info('Succeeded in setting the content.');
}).catch((err: BusinessError) => {
  console.error(`Failed to setUiContent. Code is ${err.code}, message is ${err.message}`);
});
```

### resize<sup>10+</sup>

resize(width: number, height: number, callback: AsyncCallback&lt;void&gt; ): void

Resizes this input method panel. This API uses an asynchronous callback to return the result.

> **NOTE**
>
> The panel width cannot exceed the screen width, and the panel height cannot be 0.7 times higher than the screen height.
>
> When the **PanelFlag** of a smartphone is **FLG_FLOATING** and the panel width is between 0 and 288 vp, the function buttons at the bottom of the panel will dynamically adjust their size according to the panel width. To ensure the optimal user experience, it is recommended that the panel width be no less than 90 vp.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| width | number | Yes | Width of the target panel, in px. The value must be an integer greater than or equal to 0 and must not exceed the screen width. Error code 401 is returned when the value is out of range. |
| height | number | Yes | Height of the target panel, in px. The value must be an integer greater than or equal to 0 and must not exceed 0.7 times the screen height. Error code 401 is returned when the value is out of range. |
| callback | AsyncCallback&lt;void&gt; | Yes | Callback function. When the panel size is changed successfully, err is undefined; otherwise, err is an Error object. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                               |
| -------- | ------------------------------------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

// Change the input method panel size.
panel.resize(500, 1000, (err: BusinessError) => {
  if (err) {
    console.error(`Failed to resize panel. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  console.info('Succeeded in changing the panel size.');
});
```

### resize<sup>10+</sup>

resize(width: number, height: number): Promise&lt;void&gt; 

Resizes this input method panel. This API uses a promise to return the result.

> **NOTE**
>
> The panel width cannot exceed the screen width, and the panel height cannot be 0.7 times higher than the screen height.
>
> When the **PanelFlag** of a smartphone is **FLG_FLOATING** and the panel width is between 0 and 288 vp, the function buttons at the bottom of the panel will dynamically adjust their size according to the panel width. To ensure the optimal user experience, it is recommended that the panel width be no less than 90 vp.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| width | number | Yes | Width of the target panel, in px. The value must be an integer greater than or equal to 0 and must not exceed the screen width. Error code 401 is returned when the value is out of range. |
| height | number | Yes | Height of the target panel, in px. The value must be an integer greater than or equal to 0 and must not exceed 0.7 times the screen height. Error code 401 is returned when the value is out of range. |

**Return value**

| Type  | Description                            |
| ------- | ------------------------------ |
| Promise&lt;void&gt;  | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                               |
| -------- | ------------------------------------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

// Change the input method panel size.
panel.resize(500, 1000).then(() => {
  console.info('Succeeded in changing the panel size.');
}).catch((err: BusinessError) => {
  console.error(`Failed to resize panel. Code is ${err.code}, message is ${err.message}`);
});
```

### moveTo<sup>10+</sup>

moveTo(x: number, y: number, callback: AsyncCallback&lt;void&gt; ): void

Moves this input method panel to the specified position. This API uses an asynchronous callback to return the result. This API does not work on panels in the [FLG_FIXED](#panelflag10) state.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| x | number | Yes | Value to move along the horizontal axis, in px. The value must be an integer. A value greater than 0 indicates moving right, and a value less than 0 indicates moving left. Error code 401 is returned when the value exceeds the screen range. |
| y | number | Yes | Value to move along the vertical axis, in px. The value must be an integer. A value greater than 0 indicates moving down, and a value less than 0 indicates moving up. Error code 401 is returned when the value exceeds the screen range. |
| callback | AsyncCallback&lt;void&gt; | Yes | Callback function. If the panel position is moved successfully, **err** is **undefined**. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                               |
| -------- | ------------------------------------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

// Move the input method panel position.
panel.moveTo(300, 300, (err: BusinessError) => {
  if (err) {
    console.error(`Failed to move panel. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  console.info('Succeeded in moving the panel.');
});
```

### moveTo<sup>10+</sup>

moveTo(x: number, y: number): Promise&lt;void&gt; 

Moves this input method panel to the specified position. This API uses a promise to return the result. This API does not work on panels in the [FLG_FIXED](#panelflag10) state.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| x | number | Yes  |Distance to move along the horizontal axis, in px. A positive value indicates moving rightwards. The value must be an integer.|
| y | number | Yes  |Distance to move along the vertical axis, in px. A positive value indicates moving downwards. The value must be an integer.|

**Return value**

| Type  | Description                            |
| ------- | ------------------------------ |
| Promise&lt;void&gt;  | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                               |
| -------- | ------------------------------------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

// Move the input method panel position.
panel.moveTo(300, 300).then(() => {
  console.info('Succeeded in moving the panel.');
}).catch((err: BusinessError) => {
  console.error(`Failed to move panel. Code is ${err.code}, message is ${err.message}`);
});
```

### startMoving<sup>15+</sup>

startMoving(): void

Sends a move command to the window to put the panel into a draggable state. This does not produce an actual move effect; the panel moves only when the user drags it with the mouse.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                               |
| -------- | ------------------------------------------------------- |
| 801 | Capability not supported. Possible causes: 1. The hardware does not support the capability; 2. The chip does not support the capability; 3. A dependent service feature is not supported. <br>Applicable version: 18+ |
| 12800002 | input method engine error. Possible causes: 1.input method panel not created. 2.the input method application does not subscribe to related events. |
| 12800013 | window manager service error. |
| 12800017 | invalid panel type or panel flag. |

**Example**

```ts
panel.startMoving();
```

### getDisplayId<sup>15+</sup>

getDisplayId(): Promise&lt;number&gt;

Obtains the displayId of the current window. This API uses a promise to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type  | Description                            |
| ------- | ------------------------------ |
| Promise&lt;number&gt;| Promise used to return the **displayId** of the window. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID| Error Message                                               |
| -------- | ------------------------------------------------------- |
| 12800002 | input method engine error. Possible causes: 1.input method panel not created. 2.the input method application does not subscribe to related events. |
| 12800013 | window manager service error. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

panel.getDisplayId().then((result: number) => {
  console.info('get displayId:' + result);
}).catch((err: BusinessError) => {
  console.error(`Failed to get displayId. Code is ${err.code}, message is ${err.message}`);
});
```

### show<sup>10+</sup>

show(callback: AsyncCallback&lt;void&gt; ): void

Shows this input method panel. This API uses an asynchronous callback to return the result. It can be called when the input method is bound to the edit box.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| callback | AsyncCallback&lt;void&gt;  | Yes  | Callback used to return the result. If the panel display is successful, **err** is **undefined**. Otherwise, **err** is an error object. |

**Error code**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| -------- | -------- |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800013 | window manager service error. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

panel.show((err: BusinessError) => {
  if (err) {
    console.error(`Failed to show panel. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  console.info('Succeeded in showing the panel.');
});
```

### show<sup>10+</sup>

show(): Promise&lt;void&gt; 

Shows this input method panel. This API uses a promise to return the result. It can be called when the input method is bound to the edit box.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type  | Description                            |
| ------- | ------------------------------ |
| Promise&lt;void&gt;  | Promise that returns no value. |

**Error code**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| -------- | -------- |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800013 | window manager service error. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

panel.show().then(() => {
  console.info('Succeeded in showing the panel.');
}).catch((err: BusinessError) => {
  console.error(`Failed to show panel. Code is ${err.code}, message is ${err.message}`);
});
```

### hide<sup>10+</sup>

hide(callback: AsyncCallback&lt;void&gt; ): void

Hides this panel. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| callback | AsyncCallback&lt;void&gt;  | Yes  | Callback used to return the result. If the panel is hidden successfully, **err** is **undefined**. Otherwise, **err** is an error object. |

**Error code:**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| -------- | -------- |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

panel.hide((err: BusinessError) => {
  if (err) {
    console.error(`Failed to hide panel. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  console.info('Succeeded in hiding the panel.');
});
```

### hide<sup>10+</sup>

hide(): Promise&lt;void&gt; 

Hides this panel. This API uses a promise to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type  | Description                            |
| ------- | ------------------------------ |
| Promise&lt;void&gt;  | Promise that returns no value. |

**Error code:**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| -------- | -------- |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

panel.hide().then(() => {
  console.info('Succeeded in hiding the panel.');
}).catch((err: BusinessError) => {
  console.error(`Failed to hide panel. Code is ${err.code}, message is ${err.message}`);
});
```

### adjustPanelRect<sup>12+</sup>

adjustPanelRect(flag: PanelFlag, rect: PanelRect): void

Adjusts the panel rectangle. After the API is called, the adjust request is submitted to the input method framework, but the execution is not complete.

> **NOTE**
>
> Only for panels of the **SOFT_KEYBOARD** type whose state is **FLG_FIXED**, **FLG_FLOATING**, or **FLAG_DETACHED**.
>
> This API is a synchronous API. A successful return only indicates that the system has received the set request, not that the setting is complete. To detect exceptions during execution, it is recommended to use [updatePanelRect](#updatepanelrect) or [updatePanelRectSync](#updatepanelrectsync).
>
> When the **PanelFlag** of the phone is **FLG_FLOATING** and the panel width is between 0 and 288 vp, the function keys at the bottom of the panel are dynamically resized with the panel width. To ensure the best user experience, it is recommended that the panel width be at least 90 vp.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| flag | [PanelFlag](#panelflag10) | Yes | Target panel status type. The type is **FLG_FIXED**, **FLG_FLOATING**, or **FLAG_DETACHED**. |
| rect | [PanelRect](#panelrect12) | Yes | X-coordinate, Y-coordinate, width, and height of the target panel in landscape and portrait status. Fixed status: The height cannot exceed 70% of the screen height, and the width cannot exceed the screen width. Floating status: The height cannot exceed the screen height, and the width cannot exceed the screen width. Error code 401 is returned when the value is out of range. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                               |
| -------- | ------------------------------------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error. |

**Example**

```ts
import { window } from '@kit.ArkUI';

// Define the rectangular area of the panel in landscape state.
let landscapeRect: window.Rect = {
  left: 100,
  top: 100,
  width: 400,
  height: 400
};

// Define the rectangular area of the panel in portrait state.
let portraitRect: window.Rect = {
  left: 200,
  top: 200,
  width: 300,
  height: 300
};

// Set the panel state to fixed state.
let panelFlag: inputMethodEngine.PanelFlag = inputMethodEngine.PanelFlag.FLG_FIXED;
// Configure the landscape and portrait rectangular areas of the panel.
let panelRect: inputMethodEngine.PanelRect = {
  landscapeRect: landscapeRect,
  portraitRect: portraitRect
};
// Preset the landscape and portrait size of the input method application.
panel.adjustPanelRect(panelFlag, panelRect);
```

### adjustPanelRect<sup>15+</sup>

adjustPanelRect(flag: PanelFlag, rect: EnhancedPanelRect): void

Adjusts the panel rectangle, and customizes the avoid area and touch area.

> **NOTE**
>
> This API is used only for panels of the **SOFT_KEYBOARD** type whose state is **FLG_FIXED**, **FLG_FLOATING**, or **FLAG_DETACHED**. This API is compatible with the calling method of [adjustPanelRect](#adjustpanelrect12). If the input parameter rect only fills in the attributes landscapeRect and portraitRect, [adjustPanelRect](#adjustpanelrect12) is called by default.
>
> This API is a synchronous API. A successful return only indicates that the system has received the set request, not that the setting is complete. To detect exceptions during execution, it is recommended to use [updatePanelRect](#updatepanelrect-1) or [updatePanelRectSync](#updatepanelrectsync-1).
>
> When the **PanelFlag** of the phone is **FLG_FLOATING** and the panel width is between 0 and 288 vp, the function keys at the bottom of the panel are dynamically resized with the panel width. To ensure the best user experience, it is recommended that the panel width be at least 90 vp.
>
> When the **com.ohos.sceneboard** process does not exist, the effective range of the input method hot zone remains consistent with the soft keyboard area.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type                                     | Mandatory| Description                                                      |
| ------ | ----------------------------------------- | ---- | ---------------------------------------------------------- |
| flag   | [PanelFlag](#panelflag10)                 | Yes   | Target panel status type. The type is FLG_FIXED, FLG_FLOATING, or FLAG_DETACHED.          |
| rect   | [EnhancedPanelRect](#enhancedpanelrect15) | Yes  | The target panel rectangle, avoid area, and touch area.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error.                                |
| 12800017 | invalid panel type or panel flag.                            |

**Example**

```ts
import { window } from '@kit.ArkUI';

let landscapeRect1: window.Rect = {
  left: 300,
  top: 650,
  width: 2000,
  height: 500
};
let landscapeInputRegion: Array<window.Rect> = [landscapeRect1];

let portraitRect1: window.Rect = {
  left: 0,
  top: 1800,
  width: 1200,
  height: 800
}
let portraitInputRegion: Array<window.Rect> = [portraitRect1];
// Target panel state type.
let panelFlag: inputMethodEngine.PanelFlag = inputMethodEngine.PanelFlag.FLG_FIXED;
// Position, size, avoidance area, and hot zone of the target panel in landscape and portrait states.
let panelRect: inputMethodEngine.EnhancedPanelRect = {
  landscapeAvoidY: 650,
  landscapeInputRegion: landscapeInputRegion,
  portraitAvoidY: 1800,
  portraitInputRegion: portraitInputRegion,
  fullScreenMode: true
};
panel.adjustPanelRect(panelFlag, panelRect);
```

### updatePanelRect

updatePanelRect(flag: PanelFlag, rect: PanelRect): Promise&lt;void&gt; 

Presets the landscape and portrait screen size of the input method application. This API uses an asynchronous callback to return the result.

> **NOTE**
>
> This API is used only for panels of the **SOFT_KEYBOARD** type whose state is **FLG_FIXED**, **FLG_FLOATING**, or **FLAG_DETACHED**.
>
> This API is an asynchronous API. The return value only indicates that the system side has received the request to set the size, not that the setting is complete.
>
> When the **PanelFlag** of a phone is **FLG_FLOATING** and the panel width is between 0 and 288 vp, the function keys at the bottom of the panel are dynamically resized with the panel width. To ensure the best user experience, it is recommended that the panel width be at least 90 vp.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name   | type                   | Mandatory | Description     |
| -------- | ---------------------- | ---- | -------- |
| flag | [PanelFlag](#panelflag10) | Yes | Target panel status type. The type is **FLG_FIXED**, **FLG_FLOATING**, or **FLAG_DETACHED**. |
| rect | [PanelRect](#panelrect12) | Yes   | X-coordinate, Y-coordinate, width, and height of the target panel in landscape and portrait status. Fixed status: The height cannot exceed 70% of the screen height, and the width cannot exceed the screen width. Floating status: The height cannot exceed the screen height, and the width cannot exceed the screen width. Error code 401 is returned when the value is out of range.|

**Return value**

| type   | Description               |
| ------- |------------------|
| Promise&lt;void&gt;  | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message |
| -------- | ------------------------------------------------------- |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error. |

**Example**

```ts
import { window } from '@kit.ArkUI';

let landscapeRect: window.Rect = {
  left: 100,
  top: 100,
  width: 400,
  height: 400
};

let portraitRect: window.Rect = {
  left: 200,
  top: 200,
  width: 300,
  height: 300
};

// Target panel state type
let panelFlag: inputMethodEngine.PanelFlag = inputMethodEngine.PanelFlag.FLG_FIXED;
// Horizontal coordinate, vertical coordinate, width, and height of the target panel in landscape and portrait states
let panelRect: inputMethodEngine.PanelRect = {
  landscapeRect: landscapeRect,
  portraitRect: portraitRect
};
panel.updatePanelRect(panelFlag, panelRect);
```

### updatePanelRect

updatePanelRect(flag: PanelFlag, rect: EnhancedPanelRect): Promise&lt;void&gt; 

Presets the landscape and portrait screen size, position, custom avoidance area, and hot zone of the input method application. This API uses a promise to return the result.

> **NOTE**
>
> This API is used only for panels of the **SOFT_KEYBOARD** type in the **FLG_FIXED**, **FLG_FLOATING**, or **FLAG_DETACHED** state. This API is compatible with the calling method of [adjustPanelRect](#adjustpanelrect12). If only the landscapeRect and portraitRect attributes are filled in for the rect input parameter, [adjustPanelRect](#adjustpanelrect12) is called by default.
>
> This API is an asynchronous API. The return value only indicates that the system side has received the set request, not that the setting is complete.
>
> When the **PanelFlag** of the phone is **FLG_FLOATING** and the panel width is between 0 and 288 vp, the function keys at the bottom of the panel are dynamically resized with the panel width. To ensure the best user experience, it is recommended that the panel width be no less than 90 vp.
>
> When the **com.ohos.sceneboard** process does not exist, the effective range of the input method hot zone remains consistent with the soft keyboard area.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name | Type                                      | Mandatory | Description                                                       |
| ------ | ----------------------------------------- | ---- | ---------------------------------------------------------- |
| flag   | [PanelFlag](#panelflag10)                 | Yes   | Target panel status type. The type is **FLG_FIXED**, **FLG_FLOATING**, or **FLAG_DETACHED**.          |
| rect   | [EnhancedPanelRect](#enhancedpanelrect15) | Yes   | The target panel rectangle, avoid area, and touch area. |

**Return value**

| Type   | Description               |
| ------- |------------------|
| Promise&lt;void&gt;  | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                                     |
| -------- | ------------------------------------------------------------ |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error.                                |
| 12800017 | invalid panel type or panel flag.                            |

**Example**

```ts
import { window } from '@kit.ArkUI';

let landscapeRect1: window.Rect = {
  left: 300,
  top: 650,
  width: 2000,
  height: 500
};
let landscapeInputRegion: Array<window.Rect> = [landscapeRect1];

let portraitRect1: window.Rect = {
  left: 0,
  top: 1800,
  width: 1200,
  height: 800
}
let portraitInputRegion: Array<window.Rect> = [portraitRect1];
// Target panel state type.
let panelFlag: inputMethodEngine.PanelFlag = inputMethodEngine.PanelFlag.FLG_FIXED;
// Position, size, avoidance area, and hot zone of the target panel in landscape and portrait states.
let panelRect: inputMethodEngine.EnhancedPanelRect = {
  landscapeAvoidY: 650,
  landscapeInputRegion: landscapeInputRegion,
  portraitAvoidY: 1800,
  portraitInputRegion: portraitInputRegion,
  fullScreenMode: true
};
panel.updatePanelRect(panelFlag, panelRect);
```

### updatePanelRectSync

updatePanelRectSync(flag: PanelFlag, rect: PanelRect): void

Presets the landscape and portrait size of the input method application.
> **NOTE**
> 
> The synchronous API blocks the main thread and can easily affect UI interaction. Use it with caution. It is recommended that you use the corresponding asynchronous API [updatePanelRect](#updatepanelrect) first.
>
> This API applies only to panels of the **SOFT_KEYBOARD** type whose state is **FLG_FIXED**, **FLG_FLOATING**, or **FLAG_DETACHED**.
>
> This is a synchronous API. When the API returns, it means the system has received the setting request and completed the setting.
>
> When the **PanelFlag** of a phone is **FLG_FLOATING** and the panel width is between 0 and 288 vp, the function keys at the bottom of the panel are dynamically resized with the panel width. To ensure the best user experience, a panel width of no less than 90 vp is recommended.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name | Type | Mandatory | Description |
| -------- | ---------------------- | ---- | -------- |
| flag | [PanelFlag](#panelflag10) | Yes | Target panel status type. The type is **FLG_FIXED**, **FLG_FLOATING**, or **FLAG_DETACHED**. |
| rect | [PanelRect](#panelrect12) | Yes | X-coordinate, Y-coordinate, width, and height of the target panel in landscape and portrait status. Fixed status: The height cannot exceed 70% of the screen height, and the width cannot exceed the screen width. Floating status: The height cannot exceed the screen height, and the width cannot exceed the screen width. Error code 401 is returned when the value is out of range. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message |
| -------- | ------------------------------------------------------- |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error. |

**Example**

```ts
import { window } from '@kit.ArkUI';

let landscapeRect: window.Rect = {
  left: 100,
  top: 100,
  width: 400,
  height: 400
};

let portraitRect: window.Rect = {
  left: 200,
  top: 200,
  width: 300,
  height: 300
};

// Target panel state type
let panelFlag: inputMethodEngine.PanelFlag = inputMethodEngine.PanelFlag.FLG_FIXED;
// Horizontal coordinate, vertical coordinate, width, and height of the target panel in landscape and portrait states
let panelRect: inputMethodEngine.PanelRect = {
  landscapeRect: landscapeRect,
  portraitRect: portraitRect
};
panel.updatePanelRectSync(panelFlag, panelRect);
```

### updatePanelRectSync

updatePanelRectSync(flag: PanelFlag, rect: EnhancedPanelRect): void

Presets the landscape and portrait sizes, positions, custom avoidance area, and hot zone of the input method application.
> **NOTE**
> 
> The synchronous API blocks the main thread and can easily affect UI interaction. Use it with caution. You are advised to use the corresponding asynchronous API [updatePanelRect](#updatepanelrect) preferentially.
>
> This API is used only for panels of the **SOFT_KEYBOARD** type whose state is **FLG_FIXED**, **FLG_FLOATING**, or **FLAG_DETACHED**. This API is compatible with the calling method of [adjustPanelRect](#adjustpanelrect12). If only the landscapeRect and portraitRect attributes are filled in the input parameter rect, [adjustPanelRect](#adjustpanelrect12) is called by default.
>
> This API is a synchronous API. The return of this API indicates that the system has received the setting request and the setting is complete.
>
> When the **PanelFlag** of the phone is **FLG_FLOATING** and the panel width is between 0 and 288 vp, the function keys at the bottom of the panel are dynamically resized according to the panel width. To ensure the best user experience, it is recommended that the panel width be no less than 90 vp.
>
> When the **com.ohos.sceneboard** process does not exist, the effective range of the input method hot zone remains consistent with the soft keyboard area.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name | Type                                      | Mandatory | Description                                                       |
| ------ | ----------------------------------------- | ---- | ---------------------------------------------------------- |
| flag   | [PanelFlag](#panelflag10)                 | Yes   | Target panel status type. The type is **FLG_FIXED**, **FLG_FLOATING**, or **FLAG_DETACHED**.          |
| rect   | [EnhancedPanelRect](#enhancedpanelrect15) | Yes   | Target panel rectangle, avoid area, and touch area. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                                     |
| -------- | ------------------------------------------------------------ |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error.                                |
| 12800017 | invalid panel type or panel flag.                            |

**Example**

```ts
import { window } from '@kit.ArkUI';

let landscapeRect1: window.Rect = {
  left: 300,
  top: 650,
  width: 2000,
  height: 500
};
let landscapeInputRegion: Array<window.Rect> = [landscapeRect1];

let portraitRect1: window.Rect = {
  left: 0,
  top: 1800,
  width: 1200,
  height: 800
}
let portraitInputRegion: Array<window.Rect> = [portraitRect1];
// Target panel status type.
let panelFlag: inputMethodEngine.PanelFlag = inputMethodEngine.PanelFlag.FLG_FIXED;
// Location, size, avoid area, and hot zone of the target panel in both landscape and portrait orientations.
let panelRect: inputMethodEngine.EnhancedPanelRect = {
  landscapeAvoidY: 650,
  landscapeInputRegion: landscapeInputRegion,
  portraitAvoidY: 1800,
  portraitInputRegion: portraitInputRegion,
  fullScreenMode: true
};
panel.updatePanelRectSync(panelFlag, panelRect);
```

### updateRegion<sup>15+</sup>

updateRegion(inputRegion: Array&lt;window.Rect&gt;): void

Updates the hot zone on the input method panel in the current state.

> **NOTE**
>
> This API is used only for panels of the **SOFT_KEYBOARD** type whose state is **FLG_FIXED**, **FLG_FLOATING**, or **FLAG_DETACHED**.
>
> This API is a synchronous API. The return of this API only indicates that the system side has received the request to update the hot zone, and does not indicate that the hot zone update is complete.
>
> When the **com.ohos.sceneboard** process does not exist, the effective range of the input method hot zone remains consistent with the soft keyboard area.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name     | Type                                                        | Mandatory| Description                                                        |
| ----------- | ------------------------------------------------------------ | ---- | ------------------------------------------------------------ |
| inputRegion | Array&lt;[window.Rect](../apis-arkui/arkts-apis-window-i.md#rect7)&gt; | Yes  | Region for receiving input events.<br>- The array size is limited to [1, 4].<br>- The input hot zone is relative to the left vertex of the input method panel window.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error.                                |
| 12800017 | invalid panel type or panel flag.                            |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { window } from '@kit.ArkUI';

let inputRegion: Array<window.Rect> = [{
  left: 300,
  top: 650,
  width: 2000,
  height: 500
}];
panel.updateRegion(inputRegion);
```

### on('show')<sup>10+</sup>

on(type: 'show', callback: () => void): void

Enables listening for the show event of this panel. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| type | string | Yes| Event type, which is **'show'**.|
| callback | () => void | Yes  | Callback used to return the result.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| -------- | -------- |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |

**Example**

```ts
panel.on('show', () => {
  console.info('Panel is showing.');
});
```

### on('hide')<sup>10+</sup>

on(type: 'hide', callback: () => void): void

Enables listening for the hide event of this panel. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| type | string | Yes| Event type, which is **'hide'**.|
| callback | () => void | Yes  | Callback used to return the result.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| -------- | -------- |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |

**Example**

```ts
panel.on('hide', () => {
  console.info('Panel is hiding.');
});
```

### on('sizeChange')<sup>12+</sup>

on(type: 'sizeChange', callback: SizeChangeCallback): void

Enables listening for the panel size change. This API uses an asynchronous callback to return the result.

> **NOTE**
>
> This API is used only for panels of the **SOFT_KEYBOARD** type whose state is **FLG_FIXED**, **FLG_FLOATING**, or **FLAG_DETACHED**. When the input method adjusts the panel size through APIs such as adjustPanelRect, the system calculates the final value according to certain rules (for example, when the panel exceeds the screen). The input method application can obtain the actual panel size through this callback to complete the final panel layout refresh.
>
>-  This API is supported from API version 12 to 14. The callback function of this API contains only the mandatory parameter of the [window.Size](../apis-arkui/arkts-apis-window-i.md#size7) type.
>-  Since API version 15, after [adjustPanelRect](#adjustpanelrect15) is called, the callback function of this API adds an optional parameter of the [KeyboardArea](#keyboardarea15) type.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                                       | Mandatory| Description                                                  |
| -------- | ------------------------------------------- | ---- | ------------------------------------------------------ |
| type     | string                                      | Yes  | Event type, which is **'sizeChange'**.|
| callback | [SizeChangeCallback](#sizechangecallback15) | Yes  | Callback used to return the size of the soft keyboard panel, including the width and height.|

**Error code:**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| -------- | -------- |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |

**Example**

```ts
import { window } from '@kit.ArkUI';

// Listen for the panel size change event.
panel.on('sizeChange', (windowSize: window.Size) => {
  console.info(`panel size changed, width: ${windowSize.width}, height: ${windowSize.height}`);
});

// Listen for the panel size change event (with the keyboard area parameter).
panel.on('sizeChange', (windowSize: window.Size, keyboardArea: inputMethodEngine.KeyboardArea) => {
  console.info(`panel size changed, windowSize: ${windowSize.width}, ${windowSize.height}, ` +
    `keyboardArea: ${keyboardArea.top}, ${keyboardArea.bottom}, ${keyboardArea.left}, ${keyboardArea.right}`);
});
```

### off('show')<sup>10+</sup>

off(type: 'show', callback?: () => void): void

Disables listening for the show event of this panel. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| type | string | Yes| Event type, which is **'show'**.|
| callback | () => void | No  | Callback to unregister. If this parameter is not specified, this API unregisters all callbacks for the specified type.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                               |
| -------- | ------------------------------------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |

**Example**

```ts
panel.off('show');
```

### off('hide')<sup>10+</sup>

off(type: 'hide', callback?: () => void): void

Disables listening for the hide event of this panel. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| type | string | Yes| Event type, which is **'hide'**.|
| callback | () => void | No  | Callback to unregister. If this parameter is not specified, this API unregisters all callbacks for the specified type.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                               |
| -------- | ------------------------------------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |

**Example**

```ts
panel.off('hide');
```

### off('sizeChange')<sup>12+</sup>

off(type: 'sizeChange', callback?: SizeChangeCallback): void

Disables listening for the panel size change. This API uses an asynchronous callback to return the result.

> **NOTE**
>
> This API is used only for panels of the **SOFT_KEYBOARD** type in the **FLG_FIXED**, **FLG_FLOATING**, or **FLAG_DETACHED** state. When the input method adjusts the panel size through APIs such as adjustPanelRect, the system verifies and calculates the final value based on certain rules (for example, when the panel exceeds the screen). The input method application can obtain the actual panel size through this callback to complete the final panel layout refresh.
>
>-   This API is supported from API version 12 to 14. The callback function of this API contains only a mandatory parameter of the [window.Size](../apis-arkui/arkts-apis-window-i.md#size7) type.
>-   Since API version 15, after [adjustPanelRect](#adjustpanelrect15) is called, the callback function of this API adds an optional parameter of the [KeyboardArea](#keyboardarea15) type.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                                       | Mandatory| Description                                                    |
| -------- | ------------------------------------------- | ---- | -------------------------------------------------------- |
| type     | string                                      | Yes  | Event type, which is **'sizeChange'**.|
| callback | [SizeChangeCallback](#sizechangecallback15) | No   | Callback function. Returns the size of the current soft keyboard panel, including the width and height. When the parameter is not specified, unsubscribes from all corresponding callback events of the type.   |

**Error code:**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| -------- | -------- |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |

**Example**

```ts
import { window } from '@kit.ArkUI';

panel.off('sizeChange', (windowSize: window.Size) => {
  console.info(`panel size changed, width: ${windowSize.width}, height: ${windowSize.height}`);
});
```

### changeFlag<sup>10+</sup>

changeFlag(flag: PanelFlag): void

Changes the state type ([PanelFlag](#panelflag10)) of this input method panel. This API only works for [SOFT_KEYBOARD](#paneltype10) panels.

> **NOTE**
>
> When the target flag is **FLAG_DETACHED**, which is added in version 26.1.0, this API can be called only for panels of the **SOFT_KEYBOARD** type. If it is called for panels of other types, error code 12800017 is returned.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| flag | [PanelFlag](#panelflag10) | Yes| Type of the state of the target panel.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                               |
| -------- | ------------------------------------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error. |
| 12800017 | invalid panel type or panel flag. Possible causes: <br>1. Panel's type is not **SOFT_KEYBOARD** and the target flag is **FLAG_DETACHED**.</br><br>Applicable version: 26.1.0+</br>|

**Example**

```ts
let panelFlag: inputMethodEngine.PanelFlag = inputMethodEngine.PanelFlag.FLG_FIXED;
panel.changeFlag(panelFlag);
```

### setPrivacyMode<sup>11+</sup>

setPrivacyMode(isPrivacyMode: boolean): void

Sets the input method panel to privacy mode. In privacy mode, screenshot and screen recording are blocked.

**Required permissions**: ohos.permission.PRIVACY_WINDOW

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name       | Type   | Mandatory| Description              |
| ------------- | ------- | ---- | ------------------ |
| isPrivacyMode | boolean | Yes  | Whether to set the input method panel to privacy mode.<br>- **true**: privacy mode.<br>- **false**: non-privacy mode.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                               |
| -------- | ------------------------------------------------------- |
| 201      | permissions check fails.  |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error. |

**Example**

```ts
let isPrivacyMode: boolean = true;
panel.setPrivacyMode(isPrivacyMode);
```

### setImmersiveMode<sup>15+</sup>

setImmersiveMode(mode: ImmersiveMode): void

Sets the immersive mode of the input method application. The mode can only be set to **NONE_IMMERSIVE**, **LIGHT_IMMERSIVE**, or **DARK_IMMERSIVE**.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| mode | [ImmersiveMode](#immersivemode15) | Yes  | Immersive mode.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID| Error Message                                               |
| -------- | ------------------------------------------------------- |
| 401      | Parameter error. Possible causes: 1.Incorrect parameter types; 2.Parameter verification failed.           |
| 12800002 | input method engine error. Possible causes: 1.input method panel not created. 2.the input method application does not subscribe to related events. |
| 12800013  | window manager service error.                          |

**Example**

```ts
panel.setImmersiveMode(inputMethodEngine.ImmersiveMode.LIGHT_IMMERSIVE);
```

### getImmersiveMode<sup>15+</sup>

getImmersiveMode(): ImmersiveMode

Obtains the immersive mode of the input method application.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type                           | Description      |
| ------------------------------- | ---------- |
| [ImmersiveMode](#immersivemode15) | Immersive mode.|

**Error code:**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| -------- | -------- |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error. |

**Example**

```ts
let mode: inputMethodEngine.ImmersiveMode = panel.getImmersiveMode();
```

### setImmersiveEffect<sup>20+</sup>

setImmersiveEffect(effect: ImmersiveEffect): void

Sets the immersive effect of the input method application.
- The gradient mode and fluid light mode can be used only when the immersive mode is enabled through [setImmersiveMode](#setimmersivemode15).
- The fluid light mode can be used only when the gradient mode is enabled.
- If the gradient mode is disabled, the gradient height must be 0 px.
- Only system applications can set the fluid light mode.
- The current API can be called only after any of the following APIs is called:
  - [adjustPanelRect](#adjustpanelrect12) (available since API version 12)
  - [adjustPanelRect](#adjustpanelrect15) (available since API version 15)
  - [resize](#resize10) (available since API version 10)

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| effect | [ImmersiveEffect](#immersiveeffect20) | Yes  | Immersive effect.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID| Error Message                                               |
| -------- | ------------------------------------------------------- |
| 801  |capability not supported.                          |
| 12800002   |input method engine error. Possible causes:1.input method panel not created. 2.the input method application does not subscribe to related events. |
| 12800013   |window manager service error.                          |
| 12800020   |invalid immersive effect. 1.The gradient mode and the fluid light mode can only be used when the immersive mode is enabled. 2.The fluid light mode can only be used when the gradient mode is enabled. 3.When the gradient mode is not enabled, the gradient height can only be 0. |
| 12800021   |this operation is allowed only after adjustPanelRect or resize is called. |

**Example**

```ts
let effect: inputMethodEngine.ImmersiveEffect = {
  gradientHeight: 100,
  gradientMode: inputMethodEngine.GradientMode.LINEAR_GRADIENT
}
panel.setImmersiveEffect(effect);
```

### setKeepScreenOn<sup>20+</sup>

setKeepScreenOn(isKeepScreenOn: boolean): Promise&lt;void&gt; 

Sets to keep the screen always on. This API uses a promise to return the result.

> **NOTE**
>
> - When the keyboard is displayed, the screen stays on. When the keyboard is hidden, the screen turns off.
> - You need to use this API properly. Set the attribute to **true** in necessary scenarios (for example, voice input) and reset this attribute to **false** after exiting necessary scenarios. In other scenarios, do not use this API.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| isKeepScreenOn | boolean | Yes  | Whether to keep the screen always on. The value **true** means that the screen is always on; the value **false** means the opposite.|

**Return value**

| Type  | Description                            |
| ------- | ------------------------------ |
| Promise&lt;void&gt;  | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID| Error Message                                               |
| -------- | ------------------------------------------------------- |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

panel.setKeepScreenOn(true).then(() => {
  console.info(`setKeepScreenOn success.`);
}).catch((error: BusinessError) => {
  console.error(`setKeepScreenOn failed, code: ${error.code}, message: ${error.message}`);
})
```
### getSystemPanelCurrentInsets<sup>21+</sup>

getSystemPanelCurrentInsets(displayId: number): Promise&lt;SystemPanelInsets&gt; 

Obtains the offset area of the soft keyboard relative to the system panel under the current state of the specified screen (for example, folded or unfolded) and the current state of the input method keyboard (for example, floating, fixed, or detached). This API uses a promise to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| displayId | number | Yes  | Display ID of the screen where the input method keyboard is located. It can be obtained by calling [getDisplayId](#getdisplayid15).|

**Return value**

| Type  | Description                            |
| ------- | ------------------------------ |
| Promise&lt;[SystemPanelInsets](#systempanelinsets21)&gt;  | Promise used to return the offset area between the input method keyboard and the system panel. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID| Error Message                                               |
| -------- | ------------------------------------------------------- |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error. |
| 12800017 | invalid panel type or panel flag. Possible causes: 1. Current panel's type is not SOFT_KEYBOARD.  2. Panel's flag is not FLG_FIXED, FLG_FLOATING or FLAG_DETACHED. |
| 12800022 | invalid displayId. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { inputMethodEngine } from '@kit.IMEKit';

let inputMethodAbility: inputMethodEngine.InputMethodAbility = inputMethodEngine.getInputMethodAbility();
let panelConfig: inputMethodEngine.PanelInfo = {
  type: inputMethodEngine.PanelType.SOFT_KEYBOARD,
  flag: inputMethodEngine.PanelFlag.FLG_FIXED
}
// The following logic needs to be executed in InputMethodExtensionAbility. this.context is the context of InputMethodExtensionAbility.
// Create the input method panel.
inputMethodAbility.createPanel(this.context, panelConfig).then((panel: inputMethodEngine.Panel) => {
  panel.getDisplayId().then((displayId: number) => {
    panel.getSystemPanelCurrentInsets(displayId).then((insets: inputMethodEngine.SystemPanelInsets) => {
      console.info(`getSystemPanelCurrentInsets success, insets is { left: ${insets.left}, right: ${insets.right}, bottom: ${insets.bottom} }`);
    }).catch((error: BusinessError) => {
      console.error(`getSystemPanelCurrentInsets failed, code: ${error.code}, message: ${error.message}`);
    });
  }).catch((error: BusinessError) => {
    console.error(`getDisplayId failed, code: ${error.code}, message: ${error.message}`);
  });
}).catch((error: BusinessError) => {
  console.error(`createPanel failed, code: ${error.code}, message: ${error.message}`);
});
```

### setSystemPanelButtonColor<sup>22+</sup>

setSystemPanelButtonColor(fillColor: string | undefined, backgroundColor: string | undefined): Promise&lt;void&gt; 

Sets the color of the function buttons and their background color on the current panel. This API uses a promise to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| fillColor | string\|undefined | Yes  | Color of the function buttons. The value can be [#01000000, #FFFFFFFF] or [#000000, #FFFFFF]. The value of the fully transparent alpha channel (**#00xxxxxx**) is not supported.|
| backgroundColor | string\|undefined | Yes  | Background color of the function buttons. The value can be [#01000000, #FFFFFFFF] or [#000000, #FFFFFF]. The value of the fully transparent alpha channel (#00xxxxxx) is not supported.|

**Return value**

| Type  | Description                            |
| ------- | ------------------------------ |
| Promise&lt;void&gt;  | Promise that returns no value.  |

**Error code:**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| -------- | -------- |
| 12800002 | input method engine error. The panel has been destroyed or is unavailable. |
| 12800013 | window manager service error. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

// Ensure that a panel instance exists. A panel instance can be created by using inputMethodEngine.getInputMethodAbility().createPanel(...).
try {
  let fillColor = "#FFFF00";
  let backgroundColor = "#0000FF";
  panel.setSystemPanelButtonColor(fillColor, backgroundColor).then(() => {
    console.info(`setSystemPanelButtonColor success.`);
  }).catch((error: BusinessError) => {
    console.error(`setSystemPanelButtonColor failed, code: ${error.code}, message: ${error.message}`);
  })
} catch (err) {
  let error = err as BusinessError;
  console.error(`setSystemPanelButtonColor failed, code: ${error.code}, message: ${error.message}`);
}
```

## KeyboardController

You must first use [on('inputStart')](#oninputstart9) to obtain a **KeyboardController** instance, and then use this instance to call the following APIs.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

### hide<sup>9+</sup>

hide(callback: AsyncCallback&lt;void&gt;): void

Hides the keyboard. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| callback | AsyncCallback&lt;void> | Yes  | Callback used to return the result. If the operation is successful, **err** is **undefined**. Otherwise, **err** is an error object.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID| Error Message                |
| -------- | -------------------------- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

keyboardController.hide((err: BusinessError) => {
  if (err) {
    console.error(`Failed to hide. Code:${err.code}, message:${err.message}`);
    return;
  }
  console.info('Succeeded in hiding keyboard.');
});
```

### hide<sup>9+</sup>

hide(): Promise&lt;void&gt;

Hides the keyboard. This API uses a promise to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type            | Description                     |
| ---------------- | ------------------------- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID| Error Message                |
| -------- | -------------------------- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

keyboardController.hide().then(() => {
  console.info('Succeeded in hiding keyboard.');
}).catch((err: BusinessError) => {
  console.error(`Failed to hide. Code:${err.code}, message:${err.message}`);
});
```

### hideKeyboard<sup>(deprecated)</sup>

hideKeyboard(callback: AsyncCallback&lt;void&gt;): void

Hides the keyboard. This API uses an asynchronous callback to return the result.

> **NOTE**
>
> This API is supported since API version 8 and deprecated since API version 9. It is recommended to use [inputMethodEngine.KeyboardController.hide](#hide9) instead.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description    |
| -------- | ---------------------- | ---- | -------- |
| callback | AsyncCallback&lt;void> | Yes  | Callback used to return the result. If the operation is successful, **err** is **undefined**. Otherwise, **err** is an error object.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

keyboardController.hideKeyboard((err: BusinessError) => {
  if (err) {
    console.error(`Failed to hideKeyboard. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  console.info('Succeeded in hiding keyboard.');
});
```

### hideKeyboard<sup>(deprecated)</sup>

hideKeyboard(): Promise&lt;void&gt;

Hides the keyboard. This API uses a promise to return the result.

> **NOTE**
>
> This API is supported since API version 8 and deprecated since API version 9. It is recommended to use [inputMethodEngine.KeyboardController.hide](#hide9) instead.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type            | Description                     |
| ---------------- | ------------------------- |
| Promise&lt;void&gt;| Promise that returns no value. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

keyboardController.hideKeyboard().then(() => {
  console.info('Succeeded in hiding keyboard.');
}).catch((err: BusinessError) => {
  console.error(`Failed to hideKeyboard. Code is ${err.code}, message is ${err.message}`);
});
```

### exitCurrentInputType<sup>11+</sup>

exitCurrentInputType(callback: AsyncCallback&lt;void&gt;): void

Exits the current input type. This API can be called only by the default input method application configured by the system. Since API version 26.0.1, it also supports being called by input method applications that provide system-level input capabilities. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                  | Mandatory| Description                                                        |
| -------- | ---------------------- | ---- | ------------------------------------------------------------ |
| callback | AsyncCallback&lt;void> | Yes  | Callback used to return the result. If the operation is successful, **err** is **undefined**. Otherwise, **err** is an error object.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID| Error Message                                      |
| -------- | ---------------------------------------------- |
| 12800008 | input method manager service error. Possible cause: a system error, such as null pointer, IPC exception. |
| 12800010 | not the preconfigured default input method. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

keyboardController.exitCurrentInputType((err: BusinessError) => {
  if (err) {
    console.error(`Failed to exit current input type. Code:${err.code}, message:${err.message}`);
    return;
  }
  console.info('Succeeded in exiting current input type.');
});
```

### exitCurrentInputType<sup>11+</sup>

exitCurrentInputType(): Promise&lt;void&gt;

Exits the current input type. This API can be called only by the default input method application configured by the system. Since API version 26.0.1, it also supports being called by input method applications that provide system-level input capabilities. This API uses a promise to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type            | Description                     |
| ---------------- | ------------------------- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID| Error Message                                      |
| -------- | ---------------------------------------------- |
| 12800008 | input method manager service error. Possible cause: a system error, such as null pointer, IPC exception. |
| 12800010 | not the preconfigured default input method. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

keyboardController.exitCurrentInputType().then(() => {
  console.info('Succeeded in exiting current input type.');
}).catch((err: BusinessError) => {
  console.error(`Failed to exit current input type. Code:${err.code}, message:${err.message}`);
});
```

## SecurityMode<sup>11+</sup>

Describes the security mode.

**System capability:** SystemCapability.MiscServices.InputMethodFramework

| Name | Value  | Description                                        |
| ----- | ---- | -------------------------------------------- |
| BASIC | 0    | Basic access mode, where network access is restricted.|
| FULL  | 1    | Full access mode, where network access is not restricted.      |

## ExtendAction<sup>10+</sup>

Describes the type of the extended edit action on the text box.

**System capability:** SystemCapability.MiscServices.InputMethodFramework

| Name| Value|Description|
| -------- | -------- |-------- |
| SELECT_ALL  | 0 |Select all.|
| CUT  | 3 |Cut.|
| COPY  | 4 |Copy.|
| PASTE  | 5 |Paste.|

## Direction<sup>10+</sup>

Enumerates the directions of cursor movement of the input method.

**System capability:** SystemCapability.MiscServices.InputMethodFramework

| Name| Value|Description|
| -------- | -------- |-------- |
| CURSOR_UP  | 1 |Upward.|
| CURSOR_DOWN  | 2 |Downward.|
| CURSOR_LEFT  | 3 |Leftward.|
| CURSOR_RIGHT  | 4 |Rightward.|

## UnderlineStyle

Enumerates the underline styles of the preview text.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

| Name | Value | Description |
| -- | -- | -- |
| NONE | 0 | No underline. |
| SOLID | 1 | Solid underline. |
| WAVY | 2 | Wavy underline. |
| DASHED | 3 | Dashed underline. |

## PreviewTextStyle

Defines the style of the preview text.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

| Name | Type | Read-Only | Optional | Description |
| -- | -- | -- | -- | -- |
| underlineStyle | [UnderlineStyle](#underlinestyle) | No | No | Underline style. |
| underlineColor | number | No | Yes | Color in the 0xRRGGBB format. The alpha channel is invalid and is ignored by the edit control. If not set, the cursor color is used by default. If explicitly set to 0, the color is black. |

## Range<sup>10+</sup>

Describes the range of the selected text.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

| Name| Type| Read-Only| Optional| Description|
| -------- | -------- | -------- | -------- | -------- |
| start  | number | No| No| Index of the first selected character in the text box.|
| end  | number | No| No| Index of the last selected character in the text box.|

## Movement<sup>10+</sup>

Describes the direction in which the cursor moves when the text is selected.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

| Name| Type| Read-Only| Optional| Description|
| -------- | -------- | -------- | -------- | -------- |
| direction  | [Direction](#direction10) | No| No| Direction in which the cursor moves when the text is selected.|

## MessageHandler<sup>15+</sup>

Represents a custom communication object.

> **NOTE**
>
> You can register this object to receive custom communication data sent by the edit box application attached to the input method application. When the custom communication data is received, the [onMessage](#onmessage15) callback in this object is triggered.
>
> This object is globally unique. After multiple registrations, only the last registered object is valid and retained, and the [onTerminated](#onterminated15) callback of the penultimate registered object is triggered.
>
> If this object is unregistered, its [onTerminated](#onterminated15) callback will be triggered.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

### onMessage<sup>15+</sup>

onMessage(msgId: string, msgParam?: ArrayBuffer): void

Receives the custom data callback sent by the edit box application attached to the input method application.

> **NOTE**
>
> This callback is triggered when the registered [MessageHandler](#messagehandler15) receives custom communication data sent by the edit box application attached to the input method application.
>
> The **msgId** parameter is mandatory, and the **msgParam** parameter is optional. If only the custom **msgId** data is received, confirm it with the data sender.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type       | Mandatory| Description                            |
| -------- | ----------- | ---- | -------------------------------- |
| msgId    | string      | Yes  | Identifier of the received custom communication data.|
| msgParam | ArrayBuffer | No  | Message body of the received custom communication data.|

**Example**

```ts
inputMethodEngine.getInputMethodAbility()
  .on('inputStart',
    (keyboardController: inputMethodEngine.KeyboardController, inputClient: inputMethodEngine.InputClient) => {
      let messageHandler: inputMethodEngine.MessageHandler = {
        onTerminated(): void {
          console.info('OnTerminated.');
        },
        onMessage(msgId: string, msgParam?: ArrayBuffer): void {
          console.info(`recv message, msgId is ${msgId}, msgParam is ${JSON.stringify(msgParam)}`);
        }
      }
      inputClient.recvMessage(messageHandler);
    });
```

### onTerminated<sup>15+</sup>

onTerminated(): void

Listens for MessageHandler termination.

> **NOTE**
>
> When an application registers a new [MessageHandler](#messagehandler15) object, the [onTerminated](#onterminated15) callback of the penultimate registered [MessageHandler](#messagehandler15) object is triggered.
>
> When an application unregisters a new **MessageHandler** object, the [onTerminated](#onterminated15) callback of the registered [MessageHandler](#messagehandler15) object is triggered.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Example**

```ts
inputMethodEngine.getInputMethodAbility()
  .on('inputStart',
    (keyboardController: inputMethodEngine.KeyboardController, inputClient: inputMethodEngine.InputClient) => {
      let messageHandler: inputMethodEngine.MessageHandler = {
        onTerminated(): void {
          console.info('OnTerminated.');
        },
        onMessage(msgId: string, msgParam?: ArrayBuffer): void {
          console.info(`recv message, msgId is ${msgId}, msgParam is ${JSON.stringify(msgParam)}`);
        }
      }
      inputClient.recvMessage(messageHandler);
    });
```

## InputClient<sup>9+</sup>

InputClient is the input method client object, representing the edit box client currently bound to the input method application. An **InputClient** instance is obtained through the [on('inputStart')](#oninputstart9) event callback of **InputMethodAbility**. Each binding event corresponds to one **InputClient** instance, through which the input method application interacts with the edit box for text operations.

Overview of core functions:
- Text retrieval: Obtain the text before the cursor through [getForward](#getforward9)/[getForwardSync](#getforwardsync10), and obtain the text after the cursor through [getBackward](#getbackward9)/[getBackwardSync](#getbackwardsync10), for analyzing the entered content and providing intelligent completion.
- Text editing: Insert text through [insertText](#inserttext9)/[insertTextSync](#inserttextsync10), delete the text before the cursor through [deleteForward](#deleteforward9)/[deleteForwardSync](#deleteforwardsync10), and delete the text after the cursor through [deleteBackward](#deletebackward9)/[deleteBackwardSync](#deletebackwardsync10).
- Function keys and cursor: Send a function key (such as the Enter key) through [sendKeyFunction](#sendkeyfunction9), and move the cursor through [moveCursor](#movecursor9)/[moveCursorSync](#movecursorsync10).
- Selection operation: Through [selectByRange](#selectbyrange10)/[selectByRangeSync](#selectbyrangesync10), select text by range; through [selectByMovement](#selectbymovement10)/[selectByMovementSync](#selectbymovementsync10), select text by direction.
- Edit box attribute: Through [getEditorAttribute](#geteditorattribute9)/[getEditorAttributeSync](#geteditorattributesync10), obtain the edit box attribute information (input type, Enter key type, etc.), and adjust the keyboard layout accordingly.
- Text preview: Through [setPreviewText](#setpreviewtext12)/[setPreviewTextSync](#setpreviewtextsync12), set the preview text; through [finishTextPreview](#finishtextpreview12)/[finishTextPreviewSync](#finishtextpreviewsync12), finish the text preview.
- Private communication: Through [sendPrivateCommand](#sendprivatecommand12), send a private command to the application; through [sendMessage](#sendmessage15)/[recvMessage](#recvmessage15), perform message communication.
- Rich text acquisition: Through [getLeftRichText](#getleftrichtext)/[getLeftRichTextSync](#getleftrichtextsync), obtain the rich text content before the cursor; through [getRightRichText](#getrightrichtext)/[getRightRichTextSync](#getrightrichtextsync), obtain the rich text content after the cursor, including rich text data of multiple span types such as plain text, images, and symbols in the edit box.

Note:
- The **InputClient** instance is associated with the currently bound edit box. When the edit box loses focus or the input method is unbound, the instance may become invalid.
- The APIs with the Sync suffix are synchronous APIs, which block the main thread and easily affect UI interaction. Use them with caution.

You must first use [on('inputStart')](#oninputstart9) to obtain a **InputClient** instance, and then use this instance to call the following APIs.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

### sendKeyFunction<sup>9+</sup>

sendKeyFunction(action:number, callback: AsyncCallback&lt;boolean&gt;): void

Sends the function key. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| action | number | Yes| Action of the function key.<br>- **0**: invalid key.<br>- **1**: confirm key (Enter key).|
| callback | AsyncCallback&lt;boolean&gt; | Yes | Callback function. When the function key is sent successfully, **err** is **undefined** and **data** is **true**; when the function key fails to be sent, **err** is **undefined** and **data** is **false**; otherwise, it is an error object. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                |
| -------- | -------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let action: number = 1;

inputClient.sendKeyFunction(action, (err: BusinessError, result: boolean) => {
  if (err) {
    console.error(`Failed to sendKeyFunction. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  if (result) {
    console.info('Succeeded in sending key function.');
  } else {
    console.error('Failed to sendKeyFunction.');
  }
});
```

### sendKeyFunction<sup>9+</sup>

sendKeyFunction(action: number): Promise&lt;boolean&gt;

Sends the function key. This API uses a promise to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| action | number | Yes| Action of the function key.<br>**0**: invalid key.<br>**1**: confirm key (Enter key).|

**Return value**

| Type                           | Description                                                        |
| ------------------------------- | ------------------------------------------------------------ |
| Promise&lt;boolean&gt; |  Promise used to return the result. If resolve returns true, the function key is sent successfully; if resolve returns false, the function key fails to be sent; if reject is called, an error object is thrown, indicating that an error occurs during execution.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                |
| -------- | -------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let action: number = 1;
inputClient.sendKeyFunction(action).then((result: boolean) => {
  if (result) {
    console.info('Succeeded in sending key function.');
  } else {
    console.error('Failed to sendKeyFunction.');
  }
}).catch((err: BusinessError) => {
  console.error(`Failed to sendKeyFunction. Code is ${err.code}, message is ${err.message}`);
});
```

### getForward<sup>9+</sup>

getForward(length:number, callback: AsyncCallback&lt;string&gt;): void

Obtains the specific-length text before the cursor. This API uses an asynchronous callback to return the result.

Use case: analyze the entered text content to provide intelligent completion recommendations, check the text format, implement text prediction, and implement text semantic analysis.

Effect after use: on success, the text of specified length before the cursor is returned, and the input method application can update candidate words or input suggestions accordingly.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| length | number | Yes| Text length, which cannot be less than 0.|
| callback | AsyncCallback&lt;string&gt; | Yes| Callback used to return the result. If the operation is successful, **err** is **undefined** and **data** is the obtained text. Otherwise, **err** is an error object.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                    |
| -------- | ------------------------------ |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800006 | input method controller error. Possible cause: create InputMethodController object failed. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let length: number = 1;
inputClient.getForward(length, (err: BusinessError, text: string) => {
  if (err) {
    console.error(`Failed to getForward. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  console.info('Succeeded in getting forward, text: ' + text);
});
```

### getForward<sup>9+</sup>

getForward(length:number): Promise&lt;string&gt;

Obtains the specific-length text before the cursor. This API uses a promise to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| length | number | Yes| Text length, which cannot be less than 0.|

**Return value**

| Type                           | Description                                                        |
| ------------------------------- | ------------------------------------------------------------ |
| Promise&lt;string&gt;           |  Promise used to return the specific-length text before the cursor.                    |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                    |
| -------- | ------------------------------ |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800006 | input method controller error. Possible cause: create InputMethodController object failed. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let length: number = 1;
inputClient.getForward(length).then((text: string) => {
  console.info('Succeeded in getting forward, text: ' + text);
}).catch((err: BusinessError) => {
  console.error(`Failed to getForward. Code is ${err.code}, message is ${err.message}`);
});
```

### getForwardSync<sup>10+</sup>

getForwardSync(length:number): string

Obtains the fixed-length text before the cursor.
> **NOTE**
> 
> The synchronous API blocks the main thread and can easily affect UI interaction. Use it with caution. It is recommended to use the corresponding asynchronous API [getForward](#getforward9-1) first.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type  | Mandatory| Description      |
| ------ | ------ | ---- | ---------- |
| length | number | Yes  | Text length, which cannot be less than 0.|

**Return value**

| Type  | Description                      |
| ------ | -------------------------- |
| string | Specific-length text before the cursor.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                      |
| -------- | ------------------------------ |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800006 | input method controller error. Possible cause: create InputMethodController object failed. |

**Example**

```ts
let length: number = 1;
let text: string = inputClient.getForwardSync(length);
console.info(`Succeeded in getting forward, text: ${text}`);
```

### getBackward<sup>9+</sup>

getBackward(length:number, callback: AsyncCallback&lt;string&gt;): void

Obtains the specific-length text after the cursor. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| length | number | Yes| Text length, which cannot be less than 0.|
| callback | AsyncCallback&lt;string&gt; | Yes| Callback used to return the result. If the operation is successful, **err** is **undefined** and **data** is the obtained text. Otherwise, **err** is an error object.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                    |
| -------- | ------------------------------ |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800006 | input method controller error. Possible cause: create InputMethodController object failed. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let length: number = 1;
inputClient.getBackward(length, (err: BusinessError, text: string) => {
  if (err) {
    console.error(`Failed to getBackward. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  console.info('Succeeded in getting backward, text: ' + text);
});
```

### getBackward<sup>9+</sup>

getBackward(length:number): Promise&lt;string&gt;

Obtains the specific-length text after the cursor. This API uses a promise to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| length | number | Yes| Text length, which cannot be less than 0.|

**Return value**

| Type                           | Description                                                        |
| ------------------------------- | ------------------------------------------------------------ |
| Promise&lt;string&gt;           |  Promise used to return the specific-length text after the cursor.                    |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                    |
| -------- | ------------------------------ |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800006 | input method controller error. Possible cause: create InputMethodController object failed. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let length: number = 1;
inputClient.getBackward(length).then((text: string) => {
  console.info('Succeeded in getting backward, text: ' + text);
}).catch((err: BusinessError) => {
  console.error(`Failed to getBackward. Code is ${err.code}, message is ${err.message}`);
});
```

### getBackwardSync<sup>10+</sup>

getBackwardSync(length:number): string

Obtains the fixed-length text after the cursor.
> **NOTE**
> 
> The synchronous API blocks the main thread and can easily affect UI interaction. Use it with caution. It is recommended to use the corresponding asynchronous API [getBackward](#getbackward9) first.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type  | Mandatory| Description      |
| ------ | ------ | ---- | ---------- |
| length | number | Yes  | Text length, which cannot be less than 0.|

**Return value**

| Type  | Description                      |
| ------ | -------------------------- |
| string | Specific-length text after the cursor.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                      |
| -------- | ------------------------------ |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800006 | input method controller error. Possible cause: create InputMethodController object failed. |

**Example**

```ts
let length: number = 1;
let text: string = inputClient.getBackwardSync(length);
console.info(`Succeeded in getting backward, text: ${text}`);
```

### deleteForward<sup>9+</sup>

deleteForward(length:number, callback: AsyncCallback&lt;boolean&gt;): void

Deletes the fixed-length text before the cursor. This API uses an asynchronous callback to return the result.

Use case: Implement the backspace key function, delete input character by character, delete incorrect input, and implement custom deletion logic.

Effect after use: On success, true is returned, and the text of the specified length before the cursor in the edit box is deleted.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| length | number | Yes| Text length, which cannot be less than 0.|
| callback | AsyncCallback&lt;boolean&gt; | Yes | Callback function. If the fixed-length text before the cursor is deleted successfully, **err** is **undefined** and **data** is **true**; if the fixed-length text before the cursor fails to be deleted, **err** is **undefined** and **data** is **false**; otherwise, an error object is returned. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                |
| -------- | -------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 12800002 | input method engine error. Possible causes: 1.input method panel not created. 2.the input method application does not subscribe to related events. |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let length: number = 1;
inputClient.deleteForward(length, (err: BusinessError, result: boolean) => {
  if (err) {
    console.error(`Failed to deleteForward. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  if (result) {
    console.info('Succeeded in deleting forward.');
  } else {
    console.error(`Failed to deleteForward.`);
  }
});
```

### deleteForward<sup>9+</sup>

deleteForward(length:number): Promise&lt;boolean&gt;

Deletes the fixed-length text before the cursor. This API uses a promise to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type  | Mandatory| Description      |
| ------ | ------ | ---- | ---------- |
| length | number | Yes  | Text length, which cannot be less than 0.|

**Return value**  

| Type                  | Description          |
| ---------------------- | -------------- |
| Promise&lt;boolean&gt; | Promise used to return the result. When **resolve** returns **true**, the fixed-length text before the cursor is deleted successfully; when **resolve** returns **false**, the fixed-length text before the cursor fails to be deleted; when **reject** is called, an error object is thrown, indicating that an error occurs during execution.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                |
| -------- | -------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 12800002 | input method engine error. Possible causes: 1.input method panel not created. 2.the input method application does not subscribe to related events. |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let length: number = 1;
inputClient.deleteForward(length).then((result: boolean) => {
  if (result) {
    console.info('Succeeded in deleting forward.');
  } else {
    console.error('Failed to delete Forward.');
  }
}).catch((err: BusinessError) => {
  console.error(`Failed to deleteForward. Code is ${err.code}, message is ${err.message}`);
});
```

### deleteForwardSync<sup>10+</sup>

deleteForwardSync(length:number): void

Deletes the fixed-length text before the cursor.
> **NOTE**
> 
> The synchronous API blocks the main thread and can easily affect UI interaction. Use it with caution. It is recommended to use the corresponding asynchronous API [deleteForward](#deleteforward9) first.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type  | Mandatory| Description      |
| ------ | ------ | ---- | ---------- |
| length | number | Yes  | Text length, which cannot be less than 0.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                  |
| -------- | -------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800002 | input method engine error. Possible causes: 1.input method panel not created. 2.the input method application does not subscribe to related events. |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
let length: number = 1;
inputClient.deleteForwardSync(length);
```

### deleteBackward<sup>9+</sup>

deleteBackward(length:number, callback: AsyncCallback&lt;boolean&gt;): void

Deletes the fixed-length text after the cursor. This API uses an asynchronous callback to return the result.

Use case: Implement the delete key function, delete characters after the cursor, quickly correct input, and implement custom deletion logic.

Effect after use: On success, **true** is returned, and the text of specified length after the cursor in the edit box is deleted.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                        | Mandatory| Description          |
| -------- | ---------------------------- | ---- | -------------- |
| length   | number                       | Yes  | Text length, which cannot be less than 0.    |
| callback | AsyncCallback&lt;boolean&gt; | Yes  | Callback used to return the result. If the operation is successful, **err** is **undefined** and **data** is **true**. Otherwise, **err** is an error object.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                |
| -------- | -------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 12800002 | input method engine error. Possible causes: 1.input method panel not created. 2.the input method application does not subscribe to related events. |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let length: number = 1;
inputClient.deleteBackward(length, (err: BusinessError, result: boolean) => {
  if (err) {
    console.error(`Failed to deleteBackward. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  if (result) {
    console.info('Succeeded in deleting backward.');
  } else {
    console.error(`Failed to deleteBackward.`);
  }
});
```

### deleteBackward<sup>9+</sup>

deleteBackward(length:number): Promise&lt;boolean&gt;

Deletes the fixed-length text after the cursor. This API uses a promise to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| length | number | Yes| Text length, which cannot be less than 0.   |

**Return value** 

| Type                           | Description                                                        |
| ------------------------------- | ------------------------------------------------------------ |
| Promise&lt;boolean&gt; |  Promise used to return the result. If resolved, true is returned, indicating that the fixed-length text after the cursor is deleted successfully. If resolved with false, false is returned, indicating that the deletion of the fixed-length text after the cursor fails. If rejected, an error object is thrown, indicating that an error occurs during execution. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                |
| -------- | -------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 12800002 | input method engine error. Possible causes: 1.input method panel not created. 2.the input method application does not subscribe to related events. |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let length: number = 1;
inputClient.deleteBackward(length).then((result: boolean) => {
  if (result) {
    console.info('Succeeded in deleting backward.');
  } else {
    console.error('Failed to deleteBackward.');
  }
}).catch((err: BusinessError) => {
  console.error(`Failed to deleteBackward. Code is ${err.code}, message is ${err.message}`);
});
```

### deleteBackwardSync<sup>10+</sup>

deleteBackwardSync(length:number): void

Deletes the fixed-length text after the cursor.
> **NOTE**
> 
> The synchronous API blocks the main thread and can easily affect UI interaction. Use it with caution. It is recommended to use the corresponding asynchronous API [deleteBackward](#deletebackward9-1) first.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type  | Mandatory| Description      |
| ------ | ------ | ---- | ---------- |
| length | number | Yes  | Text length, which cannot be less than 0. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                  |
| -------- | -------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800002 | input method engine error. Possible causes: 1.input method panel not created. 2.the input method application does not subscribe to related events. |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
let length: number = 1;
inputClient.deleteBackwardSync(length);
```

### insertText<sup>9+</sup>

insertText(text:string, callback: AsyncCallback&lt;boolean&gt;): void

Inserts text. This API uses an asynchronous callback to return the result.

Use case: Inserting candidate words, inserting special symbols, implementing text auto-completion, and quickly inserting common phrases.

Effect after use: Returns **true** on success, and the text is inserted at the cursor position in the edit box.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| text | string | Yes| Text to insert.|
| callback | AsyncCallback&lt;boolean&gt; | Yes| Callback used to return the result. If the operation is successful, **err** is **undefined** and **data** is **true**. Otherwise, **err** is an error object.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                |
| -------- | -------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 12800002 | input method engine error. Possible causes: 1.input method panel not created. 2.the input method application does not subscribe to related events. |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';


inputClient.insertText('test', (err: BusinessError, result: boolean) => {
  if (err) {
    console.error(`Failed to insertText. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  if (result) {
    console.info('Succeeded in inserting text.');
  } else {
    console.error('Failed to insertText.');
  }
});
```

### insertText<sup>9+</sup>

insertText(text:string): Promise&lt;boolean&gt;

Inserts text. This API uses a promise to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| text | string | Yes| Text to insert.|

**Return value**  

| Type                           | Description                                                        |
| ------------------------------- | ------------------------------------------------------------ |
| Promise&lt;boolean&gt;  |  Promise used to return the result. **resolve** returns **true** to indicate that the text is inserted successfully; **resolve** returns **false** to indicate that the text fails to be inserted; **reject** throws an error object to indicate that an error occurs during execution.  |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                |
| -------- | -------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 12800002 | input method engine error. Possible causes: 1.input method panel not created. 2.the input method application does not subscribe to related events. |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

inputClient.insertText('test').then((result: boolean) => {
  if (result) {
    console.info('Succeeded in inserting text.');
  } else {
    console.error('Failed to insertText.');
  }
}).catch((err: BusinessError) => {
  console.error(`Failed to insertText. Code is ${err.code}, message is ${err.message}`);
});
```

### insertTextSync<sup>10+</sup>

insertTextSync(text: string): void

Inserts text.
> **NOTE**
> 
> The synchronous API blocks the main thread and can easily affect UI interaction. Use it with caution. It is recommended to use the corresponding asynchronous API [insertText](#inserttext9-1) first.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type  | Mandatory| Description      |
| ------ | ------ | ---- | ---------- |
| text   | string | Yes  | Text to insert.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                  |
| -------- | -------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 12800002 | input method engine error. Possible causes: 1.input method panel not created. 2.the input method application does not subscribe to related events. |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
inputClient.insertTextSync('test');
```

### getEditorAttribute<sup>9+</sup>

getEditorAttribute(callback: AsyncCallback&lt;EditorAttribute&gt;): void

Obtains the attribute of the edit box. This API uses an asynchronous callback to return the result.

Use case: Adjusting the input method UI based on the edit box, providing different input suggestions based on the edit box configuration, implementing specific input logic, and adapting to different types of input boxes.

Effect after use: Returns the edit box attribute information (including the **inputPattern** input type and the **enterKeyType** Enter key type), based on which the input method application adjusts the keyboard layout accordingly.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name                        | Type                         | Mandatory                           | Description                                                        |
| ------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| callback | AsyncCallback&lt;[EditorAttribute](#editorattribute)&gt; | Yes|  Callback used to return the result. If the operation is successful, **err** is **undefined** and **data** is the attribute of the edit box. Otherwise, **err** is an error object.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID| Error Message                |
| -------- | -------------------------- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

inputClient.getEditorAttribute((err: BusinessError, editorAttribute: inputMethodEngine.EditorAttribute) => {
  if (err) {
    console.error(`Failed to getEditorAttribute. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  console.info(`editorAttribute.inputPattern:  ${editorAttribute.inputPattern}`);
  console.info(`editorAttribute.enterKeyType:  ${editorAttribute.enterKeyType}`);
});
```

### getEditorAttribute<sup>9+</sup>

getEditorAttribute(): Promise&lt;EditorAttribute&gt;

Obtains the attribute of the edit box. This API uses a promise to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type                           | Description                                                        |
| ------------------------------- | ------------------------------------------------------------ |
| Promise&lt;[EditorAttribute](#editorattribute)&gt; |  Promise used to return the attribute of the edit box.          |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID| Error Message                |
| -------- | -------------------------- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

inputClient.getEditorAttribute().then((editorAttribute: inputMethodEngine.EditorAttribute) => {
  console.info(`editorAttribute.inputPattern:  ${editorAttribute.inputPattern}`);
  console.info(`editorAttribute.enterKeyType:  ${editorAttribute.enterKeyType}`);
}).catch((err: BusinessError) => {
  console.error(`Failed to getEditorAttribute. Code is ${err.code}, message is ${err.message}`);
});
```

### getEditorAttributeSync<sup>10+</sup>

getEditorAttributeSync(): EditorAttribute

Obtains the edit box attribute value.
> **NOTE**
> 
> The synchronous API blocks the main thread and can easily affect UI interaction. Use it with caution. It is recommended to use the corresponding asynchronous API [getEditorAttribute](#geteditorattribute9) first.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type                               | Description          |
| ----------------------------------- | -------------- |
| [EditorAttribute](#editorattribute) | Attribute information.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID| Error Message                  |
| -------- | -------------------------- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
let editorAttribute: inputMethodEngine.EditorAttribute = inputClient.getEditorAttributeSync();
console.info(`editorAttribute.inputPattern:  ${editorAttribute.inputPattern}`);
console.info(`editorAttribute.enterKeyType:  ${editorAttribute.enterKeyType}`);
```

### moveCursor<sup>9+</sup>

moveCursor(direction: number, callback: AsyncCallback&lt;void&gt;): void

Moves the cursor. This API uses an asynchronous callback to return the result.

Use case: Moving the cursor to a specific position, moving the cursor up, down, left, and right, quickly locating a position, and implementing custom cursor control.

Effect after use: On success, the cursor in the edit box moves one step in the specified direction. For the value of direction, see [cursor constants](#constants), where 1 indicates moving up, 2 indicates moving down, 3 indicates moving left, and 4 indicates moving right.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name   | Type                     | Mandatory| Description          |
| --------- | ------------------------- | ---- | -------------- |
| direction | number                    | Yes  | Direction in which the cursor moves.<br>- **1**: upward.<br>- **2**: downward.<br>- **3**: leftward.<br>- **4**: rightward. which cannot be less than 0.|
| callback  | AsyncCallback&lt;void&gt; | Yes  | Callback used to return the result. If the operation is successful, **err** is **undefined**. Otherwise, **err** is an error object.   |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                |
| -------- | -------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

inputClient.moveCursor(inputMethodEngine.Direction.CURSOR_UP, (err: BusinessError) => {
  if (err) {
    console.error(`Failed to moveCursor. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  console.info('Succeeded in moving cursor.');
});
```

### moveCursor<sup>9+</sup>

moveCursor(direction: number): Promise&lt;void&gt;

Moves the cursor. This API uses a promise to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name   | Type  | Mandatory| Description                                                        |
| --------- | ------ | ---- | ------------------------------------------------------------ |
| direction | number | Yes  | Direction in which the cursor moves.<br>- **1**: upward.<br>- **2**: downward.<br>- **3**: leftward.<br>- **4**: rightward. which cannot be less than 0.|

**Return value**  

| Type               | Description                     |
| ------------------- | ------------------------- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                |
| -------- | -------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

inputClient.moveCursor(inputMethodEngine.Direction.CURSOR_UP).then(() => {
  console.info('Succeeded in moving cursor.');
}).catch((err: BusinessError) => {
  console.error(`Failed to moveCursor. Code is ${err.code}, message is ${err.message}`);
});
```

### moveCursorSync<sup>10+</sup>

moveCursorSync(direction: number): void

Moves the cursor.
> **NOTE**
> 
> The synchronous API blocks the main thread and can easily affect UI interaction. Use it with caution. It is recommended to use the corresponding asynchronous API [moveCursor](#movecursor9) first.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name   | Type  | Mandatory| Description                                                        |
| --------- | ------ | ---- | ------------------------------------------------------------ |
| direction | number | Yes  | Direction in which the cursor moves.<br>- **1**: upward.<br>- **2**: downward.<br>- **3**: leftward.<br>- **4**: rightward. which cannot be less than 0.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                  |
| -------- | -------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
inputClient.moveCursorSync(inputMethodEngine.Direction.CURSOR_UP);
```

### selectByRange<sup>10+</sup>

selectByRange(range: Range, callback: AsyncCallback&lt;void&gt;): void

Selects text based on the specified range. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                                                     | Mandatory| Description                                                        |
| -------- | --------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| range    | [Range](#range10) | Yes  | Range of the selected text.                                            |
| callback | AsyncCallback&lt;void&gt;                                 | Yes  | Callback used to return the result. If the selection event is sent, **err** is **undefined**; otherwise, **err** is an error object.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                  |
| -------- | -------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

// set the replacement range of preview text to the first character
// Set the start and end positions of the selected text.
let range: inputMethodEngine.Range = { start: 0, end: 1 };
inputClient.selectByRange(range, (err: BusinessError) => {
  if (err) {
    console.error(`Failed to selectByRange. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  console.info('Succeeded in selecting by range.');
});
```

### selectByRange<sup>10+</sup>

selectByRange(range: Range): Promise&lt;void&gt;

Selects text based on the specified range. This API uses a promise to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type                                                     | Mandatory| Description            |
| ------ | --------------------------------------------------------- | ---- | ---------------- |
| range  | [Range](#range10) | Yes  | Range of the selected text.|

**Return value**

| Type               | Description                     |
| ------------------- | ------------------------- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                  |
| -------- | -------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

// Set the replacement range of preview text to the first character.
// Set the start and end positions of the selected text.
let range: inputMethodEngine.Range = { start: 0, end: 1 };
inputClient.selectByRange(range).then(() => {
  console.info('Succeeded in selecting by range.');
}).catch((err: BusinessError) => {
  console.error(`Failed to selectByRange. Code is ${err.code}, message is ${err.message}`);
});
```

### selectByRangeSync<sup>10+</sup>

selectByRangeSync(range: Range): void

Selects text based on the index range.
> **NOTE**
> 
> The synchronous API blocks the main thread and can easily affect UI interaction. Use it with caution. It is recommended to use the corresponding asynchronous API [selectByRange](#selectbyrange10) first.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type             | Mandatory| Description            |
| ------ | ----------------- | ---- | ---------------- |
| range  | [Range](#range10) | Yes  | Range of the selected text.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                  |
| -------- | -------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
// Set the replacement range of preview text to the first character.
// Set the start and end positions of the selected text.
let range: inputMethodEngine.Range = { start: 0, end: 1 };
inputClient.selectByRangeSync(range);
```

### selectByMovement<sup>10+</sup>

selectByMovement(movement: Movement, callback: AsyncCallback&lt;void&gt;): void

Selects text based on the cursor movement direction. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type | Mandatory| Description  |
| -------- | ------ | ---- | ------ |
| movement | [Movement](#movement10)   | Yes  | Direction in which the cursor moves when the text is selected. |
| callback | AsyncCallback&lt;void&gt; | Yes  | Callback used to return the result. If the selection event is sent, **err** is **undefined**; otherwise, **err** is an error object.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                  |
| -------- | -------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

// Set the cursor to move upward when selected.
let movement: inputMethodEngine.Movement = { direction: 1 };
inputClient.selectByMovement(movement, (err: BusinessError) => {
  if (err) {
    console.error(`Failed to selectByMovement. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  console.info('Succeeded in selecting by movement.');
});
```

### selectByMovement<sup>10+</sup>

selectByMovement(movement: Movement): Promise&lt;void&gt;

Selects text based on the cursor movement direction. This API uses a promise to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                                                        | Mandatory| Description                  |
| -------- | ------------------------------------------------------------ | ---- | ---------------------- |
| movement | [Movement](#movement10) | Yes  | Direction in which the cursor moves when the text is selected.|

**Return value**

| Type               | Description                     |
| ------------------- | ------------------------- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                  |
| -------- | -------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

// Set the cursor to move upward when selected.
let movement: inputMethodEngine.Movement = { direction: 1 };
inputClient.selectByMovement(movement).then(() => {
  console.info('Succeeded in selecting by movement.');
}).catch((err: BusinessError) => {
  console.error(`Failed to selectByMovement. Code is ${err.code}, message is ${err.message}`);
});
```

### selectByMovementSync<sup>10+</sup>

selectByMovementSync(movement: Movement): void

Selects text based on the cursor movement direction.
> **NOTE**
> 
> The synchronous API blocks the main thread and may easily affect UI interaction. Use it with caution. It is recommended to use the corresponding asynchronous API [selectByMovement](#selectbymovement10-1) first.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                   | Mandatory| Description                  |
| -------- | ----------------------- | ---- | ---------------------- |
| movement | [Movement](#movement10) | Yes  | Direction in which the cursor moves when the text is selected.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                  |
| -------- | -------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
// Set the cursor to move up when selected.
let movement: inputMethodEngine.Movement = { direction: 1 };
inputClient.selectByMovementSync(movement);
```

### getTextIndexAtCursor<sup>10+</sup>

getTextIndexAtCursor(callback: AsyncCallback&lt;number&gt;): void

Obtains the index of the text where the cursor is located. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                       | Mandatory| Description                                                        |
| -------- | --------------------------- | ---- | ------------------------------------------------------------ |
| callback | AsyncCallback&lt;number&gt; | Yes | Callback function. When the text index is obtained successfully, err is undefined and index is the text index at the cursor position; otherwise, err is an error object and index is undefined. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID| Error Message                      |
| -------- | ------------------------------ |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800006 | input method controller error. Possible cause: create InputMethodController object failed. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

inputClient.getTextIndexAtCursor((err: BusinessError, index: number) => {
  if (err) {
    console.error(`Failed to getTextIndexAtCursor. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  console.info('Succeeded in getTextIndexAtCursor: ' + index);
});
```

### getTextIndexAtCursor<sup>10+</sup>

getTextIndexAtCursor(): Promise&lt;number&gt;

Obtains the index of the text where the cursor is located. This API uses a promise to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type                 | Description                                   |
| --------------------- | --------------------------------------- |
| Promise&lt;number&gt; | Promise used to return the result.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID| Error Message                      |
| -------- | ------------------------------ |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800006 | input method controller error. Possible cause: create InputMethodController object failed. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

inputClient.getTextIndexAtCursor().then((index: number) => {
  console.info('Succeeded in getTextIndexAtCursor: ' + index);
}).catch((err: BusinessError) => {
  console.error(`Failed to getTextIndexAtCursor. Code is ${err.code}, message is ${err.message}`);
});
```

### getTextIndexAtCursorSync<sup>10+</sup>

getTextIndexAtCursorSync(): number

Obtains the text index at the cursor position.
> **NOTE**
> 
> The synchronous API blocks the main thread and may easily affect UI interaction. Use it with caution. It is recommended to use the corresponding asynchronous API [getTextIndexAtCursor](#gettextindexatcursor10) first.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type  | Description                      |
| ------ | -------------------------- |
| number | Index of the text where the cursor is located.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID| Error Message                      |
| -------- | ------------------------------ |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800006 | input method controller error. Possible cause: create InputMethodController object failed. |

**Example**

```ts
let index: number = inputClient.getTextIndexAtCursorSync();
console.info(`Succeeded in getTextIndexAtCursorSync, index: ${index}`);
```

### sendExtendAction<sup>10+</sup>

sendExtendAction(action: ExtendAction, callback: AsyncCallback&lt;void&gt;): void

Sends an extended edit action. This API uses an asynchronous callback to return the result.

Use case: The input method application needs to trigger the extended edit function of the edit box. For example, when the user taps the cut button on the keyboard, a **CUT** operation is sent; when the user taps the copy button, a **COPY** operation is sent; when the user taps the paste button, a **PASTE** operation is sent; when the user taps the select all button, a **SELECT_ALL** operation is sent; and edit shortcuts are integrated into a custom toolbar.

> **NOTE**
>
> The input method applications call this API to send extended edit actions to the edit box. The edit box listens for the corresponding event using [on('handleExtendAction')](./js-apis-inputmethod.md#onhandleextendaction10) for further processing.
>
> When the edit box responds to the **PASTE** command of [ExtendAction](#extendaction10), the edit box application needs to apply for the [ohos.permission.READ_PASTEBOARD](../../security/AccessToken/restricted-permissions.md#ohospermissionread_pasteboard) permission.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                       | Mandatory| Description                                                        |
| -------- | --------------------------- | ---- | ------------------------------------------------------------ |
| action | [ExtendAction](#extendaction10) | Yes  | Extended edit action to send.|
| callback | AsyncCallback&lt;void&gt; | Yes  | Callback used to return the result. If the operation is successful, **err** is **undefined**. Otherwise, **err** is an error object.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                      |
| -------- | ------------------------------ |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800006 | input method controller error. Possible cause: create InputMethodController object failed. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

inputClient.sendExtendAction(inputMethodEngine.ExtendAction.COPY, (err: BusinessError) => {
  if (err) {
    console.error(`Failed to sendExtendAction. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  console.info('Succeeded in sending extend action.');
});
```

### sendExtendAction<sup>10+</sup>

sendExtendAction(action: ExtendAction): Promise&lt;void&gt;

Sends an extended edit action. This API uses a promise to return the result.

>**NOTE**
>
> The input method applications call this API to send extended edit actions to the edit box. The edit box listens for the corresponding event using [on('handleExtendAction')](./js-apis-inputmethod.md#onhandleextendaction10) for further processing.
>
> When the edit box responds to the **PASTE** command of [ExtendAction](#extendaction10), the edit box application needs to apply for the [ohos.permission.READ_PASTEBOARD](../../security/AccessToken/restricted-permissions.md#ohospermissionread_pasteboard) permission.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| action | [ExtendAction](#extendaction10) | Yes| Extended edit action to send.|

**Return value**

| Type                 | Description                                   |
| --------------------- | --------------------------------------- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                      |
| -------- | ------------------------------ |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800006 | input method controller error. Possible cause: create InputMethodController object failed. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

inputClient.sendExtendAction(inputMethodEngine.ExtendAction.COPY).then(() => {
  console.info('Succeeded in sending extend action.');
}).catch((err: BusinessError) => {
  console.error(`Failed to sendExtendAction. Code is ${err.code}, message is ${err.message}`);
});
```

### sendPrivateCommand<sup>12+</sup>

sendPrivateCommand(commandData: Record&lt;string, CommandDataType&gt;): Promise&lt;void&gt;

Sends private data to the system component that needs to communicate with the input method application. This API uses a promise to return the result.

>**NOTE**
>
> - The private data channel allows communication between the system preset input method application and specific system components (such as a text box or a home screen application). It is usually used to implement custom input on a specific device.
> - The total size of the private data is 32 KB, and the maximum number of private data records is 5.
> - Private data is sent to the text box by default. To send it to a desktop application, add a data entry `{'sys_cmd':1}` to the private data.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name     | Type                           | Mandatory| Description      |
| ----------- | ------------------------------- | ---- | ---------- |
| commandData | Record<string, [CommandDataType](#commanddatatype12)> | Yes  | Private data to send.|

**Return value**

| Type               | Description                     |
| ------------------- | ------------------------- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                      |
| -------- | ---------------------------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800010 | not the preconfigured default input method. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

inputMethodEngine.getInputMethodAbility().on('inputStart', (kbController, textInputClient) => {
  let record: Record<string, inputMethodEngine.CommandDataType> = {
    "valueString1": "abcdefg",
    "valueString2": true,
    "valueString3": 500
  }
textInputClient.sendPrivateCommand(record).then(() => {
  // do something
}).catch((err: BusinessError) => {
    if (err) {
      console.error(`sendPrivateCommand catch error: ${err.code}, message: ${err.message}`);
    }
  });
})
```

### getCallingWindowInfo<sup>12+</sup>

getCallingWindowInfo(): Promise&lt;WindowInfo&gt;

Obtains information about the application window, in which the input box that starts an input method is located. This API uses a promise to return the result.

>**NOTE**
>
>This API applies only to the input method applications that use [Panel](#panel10) as the soft keyboard window.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type                                      | Description                                                 |
| ------------------------------------------ | ----------------------------------------------------- |
| Promise&lt;[WindowInfo](#windowinfo12)&gt; | Promise used to return the information obtained.|

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID| Error Message                         |
| -------- | --------------------------------- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800012 | the input method panel does not exist. |
| 12800013 | window manager service error.     |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

inputClient.getCallingWindowInfo().then((windowInfo: inputMethodEngine.WindowInfo) => {
  console.info(`windowInfo.rect: ${windowInfo.rect.left}, ${windowInfo.rect.top}, ${windowInfo.rect.width}, ${windowInfo.rect.height}`);
  console.info(`windowInfo.status: ${windowInfo.status}`);
}).catch((err: BusinessError) => {
  console.error(`Failed to getCallingWindowInfo. Code is ${err.code}, message is ${err.message}`);
});
```

### setPreviewTextWithStyle

setPreviewTextWithStyle(text: string, range: Range, style: PreviewTextStyle): Promise&lt;void&gt;

Sets the preview text and its style. This API uses a promise to return the result. The edit box must support preview, and must be bound to the current input method and have focus. A self-drawn edit box must receive the style callback and draw the underline by itself.

When the color is omitted, the cursor color is used by default. Explicitly passing 0 indicates black.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| -- | -- | -- | -- |
| text | string | Yes | Preview text to set. The API does not separately limit the text length. When the data volume is too large, the call may fail due to IPC transmission limits. For details about the limits, see IPC [Constraints](../../ipc/ipc-rpc-overview.md#constraints). |
| range | [Range](#range10) | Yes | Replacement range, which follows the range constraints of [setPreviewText](#setpreviewtext12). Passing { start: -1, end: -1 } indicates replacing the current preview text. If there is no preview text, the current edit position is used. Except for this combination, both the start and end positions must be non-negative, **start** must not be greater than **end**, and the range must not exceed the text area currently allowed for replacement. |
| style | [PreviewTextStyle](#previewtextstyle) | Yes | Underline style of the preview text and the optional underline color. |

**Return value**

| Type | Description |
| -- | -- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error Codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| -- | -- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800011 | text preview not supported. |

**Example**

```ts
import { inputMethodEngine } from '@kit.IMEKit';
import { BusinessError } from '@kit.BasicServicesKit';

// The client is provided by the input method inputStart event and must be bound to the currently focused edit box.
async function setStyledPreview(client: inputMethodEngine.InputClient): Promise<void> {
  const range: inputMethodEngine.Range = { start: -1, end: -1 };
  const style: inputMethodEngine.PreviewTextStyle = {
    underlineStyle: inputMethodEngine.UnderlineStyle.WAVY,
    underlineColor: 0xFF0000
  };
  try {
    await client.setPreviewTextWithStyle('preview text', range, style);
  } catch (err) {
    const error = err as BusinessError;
    console.error(`Failed to set preview text style, code=${error.code}, message=${error.message}`);
  }
}
```

### setPreviewTextWithStyleSync

setPreviewTextWithStyleSync(text: string, range: Range, style: PreviewTextStyle): void

Sets the preview text and its style. This is a synchronous API, and an exception is thrown on failure. The edit box must support preview and must be bound to the current input method and have focus. A self-drawn edit box must receive the style callback and draw the underline by itself.

When the color is omitted, the cursor color is used by default. Explicitly passing 0 indicates black.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| -- | -- | -- | -- |
| text | string | Yes | Preview text to set. The API does not separately limit the text length. When the data volume is too large, the call may fail due to IPC transmission limits. For details about the limits, see IPC [Constraints](../../ipc/ipc-rpc-overview.md#constraints). |
| range | [Range](#range10) | Yes | Replacement range, which follows the range constraints of [setPreviewText](#setpreviewtext12). Passing **{ start: -1, end: -1 }** indicates replacing the current preview text. If there is no preview text, the current edit position is used. Except for this combination, both the start and end positions must be non-negative, **start** must not be greater than **end**, and the range must not exceed the text area currently allowed for replacement. |
| style | [PreviewTextStyle](#previewtextstyle) | Yes | Underline style of the preview text and the optional underline color. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| -- | -- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800011 | text preview not supported. |

**Example**

```ts
import { inputMethodEngine } from '@kit.IMEKit';
import { BusinessError } from '@kit.BasicServicesKit';

// The client is provided by the input method inputStart event and must be bound to the currently focused edit box.
function setStyledPreviewSync(client: inputMethodEngine.InputClient): void {
  const range: inputMethodEngine.Range = { start: -1, end: -1 };
  const style: inputMethodEngine.PreviewTextStyle = {
    underlineStyle: inputMethodEngine.UnderlineStyle.WAVY,
    underlineColor: 0xFF0000
  };
  try {
    client.setPreviewTextWithStyleSync('preview text', range, style);
  } catch (err) {
    const error = err as BusinessError;
    console.error(`Failed to set preview text style, code=${error.code}, message=${error.message}`);
  }
}
```

### setPreviewText<sup>12+</sup>

setPreviewText(text: string, range: Range): Promise&lt;void&gt;

Sets the preview text. This API uses a promise to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

<!--Table: auto; auto; 10%; 60%-->
| Name| Type             | Mandatory| Description                                                        |
| ------ | ----------------- | ---- | ------------------------------------------------------------ |
| text   | string            | Yes   | Preview text.                                           |
| range  | [Range](#range10) | Yes   | Text range to be replaced.<br/>- When the value is **{ start: -1, end: -1 }**, the text parameter replaces all text in the current preview area by default.<br/>- When **start** equals **end**, the text parameter is inserted at the cursor position corresponding to start by default.<br/>- When **start** does not equal **end**, the **text** parameter replaces the **text** in the area corresponding to range.<br/>- When **start** and **end** are other combinations containing negative values, a parameter error is returned.<br/>- When the input box already has preview text, the **range** parameter must not exceed the preview text range; otherwise, a parameter error is returned.<br/>- When the input box has no preview text, the **range** parameter must not exceed the text range of the input box; otherwise, a parameter error is returned. |

**Return value**

| Type               | Description                     |
| ------------------- | ------------------------- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800011 | text preview not supported.                               |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

// Set the replacement range of preview text to the first character.
// Set the start and end positions of the selected text.
let range: inputMethodEngine.Range = { start: 0, end: 1 };
inputClient.setPreviewText('test', range).then(() => {
  console.info('Succeeded in setting preview text.');
}).catch((err: BusinessError) => {
  console.error(`Failed to setPreviewText. Code is ${err.code}, message is ${err.message}`);
});
```

### setPreviewTextSync<sup>12+</sup>

setPreviewTextSync(text: string, range: Range): void

Sets the preview text.
> **NOTE**
> 
> The synchronous API blocks the main thread and can easily affect UI interaction. Use it with caution. It is recommended to use the corresponding asynchronous API [setPreviewText](#setpreviewtext12) first.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

<!--Table: auto; auto; 10%; 60%-->
| Name| Type             | Mandatory| Description                                                        |
| ------ | ----------------- | ---- | ------------------------------------------------------------ |
| text   | string            | Yes   | Preview text.                                           |
| range  | [Range](#range10) | Yes   | Text range to be replaced.<br/>- When the value is **{ start: -1, end: -1 }**, the text parameter replaces all text in the current preview area by default.<br/>- When **start** equals **end**, the text parameter is inserted at the cursor position corresponding to start by default.<br/>- When **start** does not equal **end**, the **text** parameter replaces the text in the area corresponding to **range**.<br/>- When **start** and **end** are other combinations containing negative values, a parameter error is returned.<br/>- When the input box already has preview text, the **range** parameter must not exceed the preview text range; otherwise, a parameter error is returned.<br/>- When the input box has no preview text, the **range** parameter must not exceed the text range of the input box; otherwise, a parameter error is returned. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.           |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800011 | text preview not supported.                               |

**Example**

```ts
// Set the replacement range of preview text to the first character.
// Set the start and end positions of the selected text.
let range: inputMethodEngine.Range = { start: 0, end: 1 };
inputClient.setPreviewTextSync('test', range);
```

### finishTextPreview<sup>12+</sup>

finishTextPreview(): Promise&lt;void&gt;

Finishes the text preview. This API uses a promise to return the result.

>**NOTE**
>
>If there is preview text in the current text box, calling this API will display the preview text on the screen.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type               | Description                     |
| ------------------- | ------------------------- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID| Error Message                      |
| -------- | ------------------------------ |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800011 | text preview not supported. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

inputClient.finishTextPreview().then(() => {
  console.info('Succeeded in finishing text preview.');
}).catch((err: BusinessError) => {
  console.error(`Failed to finishTextPreview. Code is ${err.code}, message is ${err.message}`);
});
```

### finishTextPreviewSync<sup>12+</sup>

finishTextPreviewSync(): void

Ends the preview.
> **NOTE**
> 
> The synchronous API blocks the main thread and can easily affect UI interaction. Use it with caution. It is recommended to use the corresponding asynchronous API [finishTextPreview](#finishtextpreview12) first.
>
> If the current input box already has preview text, after this API is called, the preview content is formally committed to the screen by the system.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID| Error Message                      |
| -------- | ------------------------------ |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800011 | text preview not supported. |

**Example**

```ts
inputClient.finishTextPreviewSync();
```

### sendMessage<sup>15+</sup>

sendMessage(msgId: string, msgParam?: ArrayBuffer): Promise&lt;void&gt;

Sends the custom communication to the edit box application attached to the input method application. This API uses a promise to return the result.

> **NOTE**
>
> This API can be called only when the edit box is attached to the input method and enter the edit mode, and the input method application is in full experience mode.
>
> The maximum length of **msgId** is 256 B, and the maximum length of **msgParam** is 128 KB.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type       | Mandatory| Description                                                        |
| -------- | ----------- | ---- | ------------------------------------------------------------ |
| msgId    | string      | Yes   | Identifier of the custom data to be sent to the edit box application bound to the current input method application. Maximum length: 256 bytes. Error code 401 is returned when the value exceeds the range. |
| msgParam | ArrayBuffer | No   | Message body of the custom data to be sent to the edit box application bound to the current input method application. Maximum size: 128 KB. Error code 401 is returned when the value exceeds the range. |

**Return value**

| Type               | Description                     |
| ------------------- | ------------------------- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                   |
| -------- | ------------------------------------------- |
| 401      | Parameter error. Possible causes: 1. Incorrect parameter types. 2. Incorrect parameter length.  |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800008 | input method manager service error. Possible cause: a system error, such as null pointer, IPC exception. |
| 12800009 | input method client detached.               |
| 12800014 | the input method is in basic mode.          |
| 12800015 | the other side does not accept the request. |
| 12800016 | input method client is not editable.        |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let msgId: string = "testMsgId";
let msgParam: ArrayBuffer = new ArrayBuffer(128);
inputClient.sendMessage(msgId, msgParam).then(() => {
  console.info('Succeeded send message.');
}).catch((err: BusinessError) => {
  console.error(`Failed to send message. Code is ${err.code}, message is ${err.message}`);
});
```

### recvMessage<sup>15+</sup>

recvMessage(msgHandler?: MessageHandler): void;

Registers or unregisters MessageHandler.

> **NOTE**
>
> The [MessageHandler](#messagehandler15) object is globally unique. After multiple registrations, only the last registered object is valid and retained, and the [onTerminated](#onterminated15) callback of the penultimate registered object is triggered.
>
> If no parameter is set, unregister [MessageHandler](#messagehandler15). Its [onTerminated](#onterminated15) callback will be triggered.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name    | Type                               | Mandatory| Description                                                        |
| ---------- | ----------------------------------- | ---- | ------------------------------------------------------------ |
| msgHandler | [MessageHandler](#messagehandler15) | No  | This object receives custom communication data from the edit box application attached to the input method application through [onMessage](#onmessage15) and receives a message for terminating the subscription to this object through [onTerminated](#onterminated15).<br>If no parameter is set, unregister [MessageHandler](#messagehandler15). Its [onTerminated](#onterminated15) callback will be triggered.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message        |
| -------- | ---------------- |
| 401      | Parameter error. Possible causes: 1. Incorrect parameter types. |

**Example**

```ts
inputMethodEngine.getInputMethodAbility()
  .on('inputStart',
    (kbController: inputMethodEngine.KeyboardController, client: inputMethodEngine.InputClient) => {
      // Create a message handler to receive the custom communication data sent by the edit box application.
      let messageHandler: inputMethodEngine.MessageHandler = {
        onTerminated(): void {
          console.info('OnTerminated.');
        },
        onMessage(msgId: string, msgParam?: ArrayBuffer): void {
          console.info('recv message.');
        }
      }
      // Register the message handler.
      client.recvMessage(messageHandler);
    });
```

### getAttachOptions<sup>19+</sup>

getAttachOptions(): AttachOptions

Obtains the additional options for binding an input method.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type| Description        |
| ---- | ------------ |
| [AttachOptions](#attachoptions19) | Additional options for binding an input method.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                       |
| -------- | ---------------------------------------------- |
| 801 | Capability not supported. Possible causes: 1. The hardware does not support the capability; 2. The chip does not support the capability; 3. A dependent service feature is not supported.<br>Applicable version: 19 |

> **NOTE**
>
> Since API version 20, the error code `801 Capability not supported.` is removed.

**Example**

```ts
let attachOptions: inputMethodEngine.AttachOptions = inputClient.getAttachOptions();
console.info(`Succeeded in getting AttachOptions, AttachOptions is ${attachOptions}`);
```

### on('attachOptionsDidChange')<sup>19+</sup>

on(type: 'attachOptionsDidChange', callback: Callback\<AttachOptions>): void

Subscribes to the event indicating that the additional options for binding an input method are changed. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                                       | Mandatory| Description                                          |
| -------- | ------------------------------------------- | ---- | ---------------------------------------------- |
| type     | string                                      | Yes  | Additional option change event when the input method is bound. The value is fixed to **'attachOptionsDidChange'**.|
| callback | Callback\<[AttachOptions](#attachoptions19)> | Yes  | Callback used to return the additional options for binding an input method.      |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                       |
| -------- | ---------------------------------------------- |
| 801 | Capability not supported. Possible causes: 1. The hardware does not support the capability; 2. The chip does not support the capability; 3. A dependent service feature is not supported.<br>Applicable version: 19 |

> **NOTE**
>
> Since API version 20, the error code `801 Capability not supported.` is removed.

**Example**

```ts
// Create the callback function for additional option changes.
let attachOptionsDidChangeCallback: (attachOptions: inputMethodEngine.AttachOptions) => void =
  (_attachOptions: inputMethodEngine.AttachOptions) => {
    console.info(`AttachOptionsDidChangeCallback1: attachOptionsDidChange event triggered`);
  };

// Subscribe to the additional option change event when binding the input method.
inputClient.on('attachOptionsDidChange', attachOptionsDidChangeCallback);
console.info(`attachOptionsDidChangeCallback subscribed to attachOptionsDidChange`);
// Unsubscribe from the additional option change event when binding the input method.
inputClient.off('attachOptionsDidChange', attachOptionsDidChangeCallback);
console.info(`attachOptionsDidChange unsubscribed from attachOptionsDidChange`);
```

### off('attachOptionsDidChange')<sup>19+</sup>

off(type: 'attachOptionsDidChange', callback?: Callback\<AttachOptions>): void

Unsubscribes from the event indicating that additional options for binding an input method are changed. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                                       | Mandatory| Description                                                        |
| -------- | ------------------------------------------- | ---- | ------------------------------------------------------------ |
| type     | string                                      | Yes  | Additional option change event when the input method is bound. The value is fixed to **'attachOptionsDidChange'**.              |
| callback | Callback\<[AttachOptions](#attachoptions19)> | No  | Callback to unregister. If this parameter is not specified, this API unregisters all callbacks for the specified type by default.|

**Example**

```ts
let attachOptionsDidChangeCallback: (attachOptions: inputMethodEngine.AttachOptions) => void =
  (_attachOptions: inputMethodEngine.AttachOptions) => {
    console.info(`AttachOptionsDidChangeCallback1: attachOptionsDidChange event triggered`);
  };

inputClient.on('attachOptionsDidChange', attachOptionsDidChangeCallback);
console.info(`attachOptionsDidChangeCallback subscribed to attachOptionsDidChange`);
inputClient.off('attachOptionsDidChange', attachOptionsDidChangeCallback);
console.info(`attachOptionsDidChange unsubscribed from attachOptionsDidChange`);
```

### getLeftRichText

getLeftRichText(length: number): Promise&lt;InputMethodRichText&gt;

Obtains the rich text content of the specified length before the cursor. This API uses a promise to return the result.

Use case: Obtain the rich text content before the cursor in the edit box (including plain text, images, symbols, and so on), so that the input method application can analyze the entered multimodal content and provide more accurate intelligent completion and input suggestions.

Effect after use: On success, an [InputMethodRichText](#inputmethodrichtext) object of the specified length before the cursor is returned. The input method application can extract the plain text from this object or traverse the span array to obtain content of each type.

> **NOTE**
>
> If the edit box currently bound to the input method is an ArkUI rich text component (such as **RichEditor**), the rich text content of the corresponding range is returned. If the bound component is not a rich text component, the **getSpans()** array returned contains only spans of the **SpanType.TEXT** type, and does not contain spans of other types such as **IMAGE**.
>
> The maximum total size of the rich text that can be obtained is 128 KB. Exceeding this limit causes the request to fail.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name | Type | Mandatory | Description |
| -------- | -------- | -------- | -------- |
| length | number | Yes | Text length. It cannot be less than 0 and is an integer in the range [0, 4096]. |

**Return value**

| Type | Description |
| -------- | -------- |
| Promise&lt;[InputMethodRichText](#inputmethodrichtext)&gt; | Promise used to return the rich text of the specified length before the cursor. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message |
| -------- | -------- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let length: number = 5;
inputClient?.getLeftRichText(length).then((richText: inputMethodEngine.InputMethodRichText) => {
  let plainText: string = richText.getString();
  console.info(`Succeeded in getting left rich text, plainText: ${plainText}`);
  let spans: Array<inputMethodEngine.RichTextSpan> = richText.getSpans();
  for (let i = 0; i < spans.length; i++) {
    let span = spans[i];
    let type: inputMethodEngine.SpanType = span.getType();
    let content: string = span.getContent();
    let range: inputMethodEngine.Range = span.getRange();
    console.info(`span[${i}]: type=${type}, content=${content}, range={start:${range.start}, end:${range.end}}`);
  }
}).catch((err: BusinessError) => {
  console.error(`Failed to getLeftRichText. Code is ${err.code}, message is ${err.message}`);
});
```

### getLeftRichTextSync

getLeftRichTextSync(length: number): InputMethodRichText

Obtains the rich text of the specified length before the cursor.

> **NOTE**
>
> The synchronous API blocks the main thread and easily affects UI interaction. Use it with caution. You are advised to use the corresponding asynchronous API [getLeftRichText](#getleftrichtext) preferentially.
>
> If the edit box bound to the current input method is an ArkUI rich text component (such as **RichEditor**), the rich text content of the corresponding obtained range is returned. If the bound component is not a rich text component, the returned **getSpans()** array contains only spans of the **SpanType.TEXT** type, and does not contain spans of other types such as **IMAGE**.
>
> The maximum total size of the rich text that can be obtained is 128 KB. Exceeding this limit will cause the request to fail.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name | Type | Mandatory | Description |
| -------- | -------- | -------- | -------- |
| length | number | Yes | Text length. It cannot be less than 0 and is an integer in the range [0, 4096]. |

**Return value**

| Type | Description |
| -------- | -------- |
| [InputMethodRichText](#inputmethodrichtext) | Rich text of the specified length before the cursor. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message |
| -------- | -------- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

try {
  let length: number = 5;
  let richText: inputMethodEngine.InputMethodRichText = inputClient!.getLeftRichTextSync(length);
  let plainText: string = richText.getString();
  console.info(`Succeeded in getting left rich text sync, plainText: ${plainText}`);
  let spans: Array<inputMethodEngine.RichTextSpan> = richText.getSpans();
  for (let i = 0; i < spans.length; i++) {
    let span = spans[i];
    let type: inputMethodEngine.SpanType = span.getType();
    let content: string = span.getContent();
    let range: inputMethodEngine.Range = span.getRange();
    console.info(`span[${i}]: type=${type}, content=${content}, range={start:${range.start}, end:${range.end}}`);
  }
} catch (err) {
  let error = err as BusinessError;
  console.error(`Failed to getLeftRichTextSync. Code is ${error.code}, message is ${error.message}`);
}
```

### getRightRichText

getRightRichText(length: number): Promise&lt;InputMethodRichText&gt;

Obtains the rich text content of the specified length after the cursor. This API uses a promise to return the result.

Use case: Obtain the rich text content after the cursor in the edit box (including plain text, images, symbols, and so on), so that the input method application can analyze the multimodal content after the cursor and provide more accurate intelligent completion and input suggestions.

Effect after use: On success, an [InputMethodRichText](#inputmethodrichtext) object of the specified length after the cursor is returned. The input method application can extract plain text from the object or traverse the span array to obtain content of each type.

> **NOTE**
>
> If the edit box currently bound to the input method is an ArkUI rich text component (such as **RichEditor**), the rich text content of the corresponding range is returned. If the bound component is not a rich text component, the **getSpans()** array returned contains only spans of the **SpanType.TEXT** type, and does not contain spans of other types such as **IMAGE**.
>
> The maximum total size of the rich text that can be obtained is 128 KB. Exceeding this limit causes the request to fail.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name | Type | Mandatory | Description |
| -------- | -------- | -------- | -------- |
| length | number | Yes | Text length. It cannot be less than 0 and is an integer in the range [0, 4096]. |

**Return value**

| Type | Description |
| -------- | -------- |
| Promise&lt;[InputMethodRichText](#inputmethodrichtext)&gt; | Promise used to return the rich text of the specified length after the cursor. |

**Error Codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message |
| -------- | -------- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let length: number = 5;
inputClient?.getRightRichText(length).then((richText: inputMethodEngine.InputMethodRichText) => {
  let plainText: string = richText.getString();
  console.info(`Succeeded in getting right rich text, plainText: ${plainText}`);
  let spans: Array<inputMethodEngine.RichTextSpan> = richText.getSpans();
  for (let i = 0; i < spans.length; i++) {
    let span = spans[i];
    let type: inputMethodEngine.SpanType = span.getType();
    let content: string = span.getContent();
    let range: inputMethodEngine.Range = span.getRange();
    console.info(`span[${i}]: type=${type}, content=${content}, range={start:${range.start}, end:${range.end}}`);
  }
}).catch((err: BusinessError) => {
  console.error(`Failed to getRightRichText. Code is ${err.code}, message is ${err.message}`);
});
```

### getRightRichTextSync

getRightRichTextSync(length: number): InputMethodRichText

Obtains the rich text content of the specified length after the cursor.

> **NOTE**
>
> The synchronous API blocks the main thread and can easily affect UI interaction. Use it with caution. You are advised to use the corresponding asynchronous API [getRightRichText](#getrightrichtext) preferentially.
>
> If the edit box bound to the input method is an ArkUI rich text component (such as **RichEditor**), the rich text content in the corresponding range is returned. If the bound component is not a rich text component, the **getSpans()** array returned contains only spans of the **SpanType.TEXT** type, and does not contain spans of other types such as **IMAGE**.
>
> The maximum total size of the rich text that can be obtained is 128 KB. Exceeding this limit causes the request to fail.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name | Type | Mandatory | Description |
| -------- | -------- | -------- | -------- |
| length | number | Yes | Text length. It cannot be less than 0 and is an integer in the range [0, 4096]. |

**Return value**

| Type | Description |
| -------- | -------- |
| [InputMethodRichText](#inputmethodrichtext) | Rich text of the specified length after the cursor. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md) and [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message |
| -------- | -------- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

try {
  let length: number = 5;
  let richText: inputMethodEngine.InputMethodRichText = inputClient!.getRightRichTextSync(length);
  let plainText: string = richText.getString();
  console.info(`Succeeded in getting right rich text sync, plainText: ${plainText}`);
  let spans: Array<inputMethodEngine.RichTextSpan> = richText.getSpans();
  for (let i = 0; i < spans.length; i++) {
    let span = spans[i];
    let type: inputMethodEngine.SpanType = span.getType();
    let content: string = span.getContent();
    let range: inputMethodEngine.Range = span.getRange();
    console.info(`span[${i}]: type=${type}, content=${content}, range={start:${range.start}, end:${range.end}}`);
  }
} catch (err) {
  let error = err as BusinessError;
  console.error(`Failed to getRightRichTextSync. Code is ${error.code}, message is ${error.message}`);
}
```

## SpanType

Enumerates the types of spans in rich text.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

| Name | Value | Description |
| -------- | -- | -------- |
| TEXT | 0 | Text.|
| IMAGE | 1 | Image.|
| SYMBOL | 2 | Symbol.|
| CUSTOM | 3 | Custom.|

## InputMethodRichText

Defines rich text content. After an input method application obtains an instance of this object through [getLeftRichText](#getleftrichtext)/[getLeftRichTextSync](#getleftrichtextsync)/[getRightRichText](#getrightrichtext)/[getRightRichTextSync](#getrightrichtextsync), it can call the following methods to extract plain text or traverse the span array.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

### getString

getString(): string

Extracts plain text from the rich text.

> **NOTE**
>
> The extraction rules vary with the [SpanType](#spantype) type: **TEXT** is extracted normally based on the original text content; **IMAGE** and **CUSTOM** are each replaced with one placeholder; **SYMBOL** is replaced with two placeholders.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type | Description |
| -------- | -------- |
| string | Plain text extracted from the rich text. |

**Example**

```ts
inputMethodEngine.getInputMethodAbility()!
  .on('inputStart',
    (keyboardController: inputMethodEngine.KeyboardController, inputClient: inputMethodEngine.InputClient) => {
      let length: number = 5;
      let richText: inputMethodEngine.InputMethodRichText = inputClient!.getLeftRichTextSync(length);
      let plainText: string = richText.getString();
      console.info(`plainText: ${plainText}`);
    });
```

### getSpans

getSpans(): Array&lt;RichTextSpan&gt;

Obtains the span array that makes up the rich text.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type | Description |
| -------- | -------- |
| Array&lt;[RichTextSpan](#richtextspan)&gt; | Span array in the rich text. |

**Example**

```ts
inputMethodEngine.getInputMethodAbility()!
  .on('inputStart',
    (keyboardController: inputMethodEngine.KeyboardController, inputClient: inputMethodEngine.InputClient) => {
      let length: number = 5;
      let richText: inputMethodEngine.InputMethodRichText = inputClient!.getLeftRichTextSync(length);
      let spans: Array<inputMethodEngine.RichTextSpan> = richText.getSpans();
      for (let i = 0; i < spans.length; i++) {
        let span = spans[i];
        let type: inputMethodEngine.SpanType = span.getType();
        let content: string = span.getContent();
        let range: inputMethodEngine.Range = span.getRange();
        console.info(`span[${i}]: type=${type}, content=${content}, range={start:${range.start}, end:${range.end}}`);
      }
    });
```

## RichTextSpan

Defines a span in rich text. Through this object, the type, content, and range of the span in the rich text can be obtained.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

### getType

getType(): SpanType

Obtains the type of the span.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type | Description |
| -------- | -------- |
| [SpanType](#spantype) | Type of the span. |

**Example**

```ts
inputMethodEngine.getInputMethodAbility()!
  .on('inputStart',
    (keyboardController: inputMethodEngine.KeyboardController, inputClient: inputMethodEngine.InputClient) => {
      let length: number = 5;
      let richText: inputMethodEngine.InputMethodRichText = inputClient!.getLeftRichTextSync(length);
      let spans: Array<inputMethodEngine.RichTextSpan> = richText.getSpans();
      for (let i = 0; i < spans.length; i++) {
        let type: inputMethodEngine.SpanType = spans[i].getType();
        console.info(`span[${i}] type: ${type}`);
      }
    });
```

### getContent

getContent(): string

Obtains the content of the span.

> **NOTE**
>
> If the span type is [SpanType.IMAGE](#spantype), the **content** is the tag information carried when the image is inserted into the ArkUI rich text component, that is, the imageTag attribute in [RichEditorImageSpanOptions](../apis-arkui/arkui-ts/ts-basic-components-richeditor.md#richeditorimagespanoptions).

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type | Description |
| -------- | -------- |
| string | Content of the span. |

**Example**

```ts
inputMethodEngine.getInputMethodAbility()!
  .on('inputStart',
    (keyboardController: inputMethodEngine.KeyboardController, inputClient: inputMethodEngine.InputClient) => {
      let length: number = 5;
      let richText: inputMethodEngine.InputMethodRichText = inputClient!.getLeftRichTextSync(length);
      let spans: Array<inputMethodEngine.RichTextSpan> = richText.getSpans();
      for (let i = 0; i < spans.length; i++) {
        let content: string = spans[i].getContent();
        console.info(`span[${i}] content: ${content}`);
      }
    });
```

### getRange

getRange(): Range

Obtains the range of the span in the rich text, represented by the starting position and the ending position.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type | Description |
| -------- | -------- |
| [Range](#range10) | Range of the span in the rich text. |

**Example**

```ts
inputMethodEngine.getInputMethodAbility()!
  .on('inputStart',
    (keyboardController: inputMethodEngine.KeyboardController, inputClient: inputMethodEngine.InputClient) => {
      let length: number = 5;
      let richText: inputMethodEngine.InputMethodRichText = inputClient!.getLeftRichTextSync(length);
      let spans: Array<inputMethodEngine.RichTextSpan> = richText.getSpans();
      for (let i = 0; i < spans.length; i++) {
        let range: inputMethodEngine.Range = spans[i].getRange();
        console.info(`span[${i}] range: {start:${range.start}, end:${range.end}}`);
      }
    });
```

## CapitalizeMode<sup>20+</sup>

Enumerates the modes of capitalizing the first letter of a text.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

| Name| Value| Description|
| -------- | -- | -------- |
| NONE | 0 | The first letter is not capitalized.|
| SENTENCES | 1 | The first letter of each sentence is capitalized.|
| WORDS | 2 | The first letter of each word is capitalized.|
| CHARACTERS | 3 | All letters are capitalized.|

## EditorAttribute

Represents the attributes of the edit box.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

| Name        | Type| Read-Only| Optional| Description              |
| ------------ | -------- | ---- | ---- | ------------------ |
| enterKeyType | number   | Yes  | No  | Function attributes of the edit box. For details, see [function key definitions in constants](#constants).|
| inputPattern | number   | Yes  | No  | Text attribute of the edit box. For details, see [edit box definitions in constants](#constants).|
| isTextPreviewSupported<sup>12+</sup> | boolean | No| No| Whether text preview is supported.<br>- **true**: Supported.<br>- **false**: Unsupported.|
| bundleName<sup>14+</sup> | string | Yes| Yes| Name of the application package to which the edit box belongs. The value may be **""**. Handle this scenario when using the attribute.|
| immersiveMode<sup>15+</sup> | [ImmersiveMode](#immersivemode15) | Yes  | Yes  | Immersive mode of the input method.|
| windowId<sup>18+</sup> | number | Yes| Yes| ID of the window where the edit box is located.|
| displayId<sup>18+</sup> | number | Yes  | Yes  | Screen ID of the window corresponding to the edit box. If the window ID is not set, the screen ID of the focused window is used.|
| placeholder<sup>20+</sup> | string | Yes| Yes| Placeholder information set for the edit box.|
| abilityName<sup>20+</sup> | string | Yes| Yes| Ability name set for the edit box.|
| capitalizeMode<sup>20+</sup> | [CapitalizeMode](#capitalizemode20) | Yes| Yes| Whether to capitalize the first letter in the edit box. If it is not set or is set to an invalid value, the first letter is not capitalized by default.|
| gradientMode<sup>20+</sup> | [GradientMode](#gradientmode20) | Yes| Yes| Gradient mode. If this attribute is not specified or is set to an invalid value, the gradient mode is not used by default.|
| extraConfig<sup>22+</sup> | [InputMethodExtraConfig](./js-apis-inputmethod-extraconfig.md#inputmethodextraconfig) | Yes| Yes| Extra information about the input method.|
| consumeKeyEvents      | boolean   | Yes   | Yes   | Whether the edit box has the full capability to process keys such as letters, characters, and functions.<br/>- The value is **true**, indicating that the edit box has this capability.<br/>- The value is **false**, indicating that the edit box does not have this capability.<br/>**Starting version:** 26.0.0<br/>**Model restriction:** This parameter can be used only in the stage model. |

## KeyEvent

Represents the attributes of a key.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

| Name     | Type| Read-Only| Optional| Description        |
| --------- | -------- | ---- | ---- | ------------ |
| keyCode   | number   | Yes  | No  | Key value. For details, see [KeyCode](../apis-input-kit/js-apis-keycode.md#keycode).|
| keyAction | number   | Yes  | No  | Key event type.<br>- **2**: keydown event.<br>- **3**: keyup event.|

## PanelFlag<sup>10+</sup>

Enumerates the state types of the input method panel.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

| Name        | Value| Description              |
| ------------ | -- | ------------------ |
| FLG_FIXED  | 0 | Fixed state type.|
| FLG_FLOATING | 1 | Floating state type.|
| FLAG_CANDIDATE<sup>15+</sup> | 2 | Candidate state type.|
| FLAG_DETACHED | 3 | Detached state type. <br/>**Since:** 26.1.0<br/>**Model restriction:** This parameter can be used only in the stage model.|

## PanelType<sup>10+</sup>

Enumerates the types of the input method panel.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

| Name        | Value| Description              |
| ------------ | -- | ------------------ |
| SOFT_KEYBOARD | 0 | Soft keyboard type.|
| STATUS_BAR   | 1 | Status bar type.|

## PanelInfo<sup>10+</sup>

Describes the attributes of the input method panel.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

| Name     | Type| Read-Only| Optional| Description        |
| --------- | -------- | ---- | ---- | ------------ |
| type   	| [PanelType](#paneltype10)   | No  | No  | Type of the panel.|
| flag	    | [PanelFlag](#panelflag10)   | No  | Yes  | State type of the panel.|

## PanelRect<sup>12+</sup>

Represents the size of the input method panel.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

| Name        | Type| Read-Only| Optional| Description              |
| ------------ | -------- | ---- | ---- | ------------------ |
| landscapeRect | [window.Rect](../apis-arkui/arkts-apis-window-i.md#rect7)   | No  | No  | Size of the input method panel window in landscape mode.|
| portraitRect | [window.Rect](../apis-arkui/arkts-apis-window-i.md#rect7)   | No  | No  | Size of the input method panel window in portrait mode.|

## EnhancedPanelRect<sup>15+</sup>

Indicates the size of the enhanced input method panel, including the custom avoid area and touch area.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

| Name                | Type                                                        | Read-Only| Optional| Description                                                        |
| -------------------- | ------------------------------------------------------------ | ---- | ---- | ------------------------------------------------------------ |
| landscapeRect        | [window.Rect](../apis-arkui/arkts-apis-window-i.md#rect7)         | No  | Yes  | Size of the input method panel window in landscape mode.<br>- This attribute is mandatory when **fullScreenMode** is not set or is set to **false**.|
| portraitRect         | [window.Rect](../apis-arkui/arkts-apis-window-i.md#rect7)         | No  | Yes  | Size of the input method panel window in portrait mode.<br>- This attribute is mandatory when **fullScreenMode** is not set or is set to **false**.|
| landscapeAvoidY      | number                                                       | No   | Yes   | Distance from the avoidance line in the panel to the top of the panel in landscape mode, in px. The default value is 0.<br/>- Other system components in the application avoid the input method panel area below the avoidance line.<br/>- When the panel is in the fixed state, the height from the avoidance line to the bottom of the screen cannot exceed 70% of the screen height. When the panel height is greater than 70% of the screen height, using the default value 0 fails this check, and the developer must set it manually so that the height from the avoidance line to the bottom of the screen does not exceed 70% of the screen height. |
| landscapeInputRegion | Array&lt;[window.Rect](../apis-arkui/arkts-apis-window-i.md#rect7)&gt; | No  | Yes  | Region where the panel receives input events in landscape mode.<br>- The array size is limited to [1, 4]. The default value is the panel size in landscape mode.<br>- The input hot zone is relative to the left vertex of the input method panel window.|
| portraitAvoidY       | number                                                       | No   | Yes   | Distance from the avoidance line in the panel to the top of the panel in portrait mode, in px. The default value is 0.<br/>- Other system components in the application avoid the input method panel area below the avoidance line.<br/>- When the panel is in the fixed state, the height from the avoidance line to the bottom of the screen cannot exceed 70% of the screen height. When the panel height is greater than 70% of the screen height, using the default value 0 fails this check, and the developer must set it manually so that the height from the avoidance line to the bottom of the screen does not exceed 70% of the screen height. |
| portraitInputRegion  | Array&lt;[window.Rect](../apis-arkui/arkts-apis-window-i.md#rect7)&gt; | No  | Yes  | Region where the panel receives input events in portrait mode.<br>- The array size is limited to [1, 4]. The default value is the panel size in portrait mode.<br>- The input hot zone is relative to the left vertex of the input method panel window.|
| fullScreenMode       | boolean                                                      | No  | Yes  | Indicates whether to enable the full-screen mode. The default value is **false**.<br>- If the value is **true**, **landscapeRect** and **portraitRect** are optional.<br>- If the value is **false**, **landscapeRect** and **portraitRect** are mandatory.|

## KeyboardArea<sup>15+</sup>

Represents the keyboard area on the panel.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

| Name  | Type  | Read-Only| Optional| Description                                                        |
| ------ | ------ | ---- | ---- | ------------------------------------------------------------ |
| top    | number | No | No  | Distance between the upper boundary of the keyboard area and the upper boundary of the panel area, in pixels. The value is an integer.|
| bottom | number | No  | No  | Distance between the lower boundary of the keyboard area and the lower boundary of the panel area, in pixels. The value is an integer.|
| left   | number | No  | No  | Distance between the left boundary of the keyboard area and the left boundary of the panel area, in pixels. The value is an integer.|
| right  | number | No  | No  | Distance between the right border of the keyboard area and the right border of the panel area, in pixels. The value is an integer.|

## AttachOptions<sup>19+</sup>

Defines additional options for binding an input method.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

| Name  | Type  | Read-Only| Optional| Description                                                        |
| ------ | ------ | ---- | ---- | ---------------------------------------------------------- |
| requestKeyboardReason    | [RequestKeyboardReason](#requestkeyboardreason19) | No  | Yes  | Reason for requesting the keyboard. This attribute is set by the edit box application. If this attribute is not set or is set to an invalid value, the keyboard will not be triggered by default.|
| isSimpleKeyboardEnabled<sup>20+</sup>    | boolean | No  | Yes  | Whether to enable the simple keyboard. This attribute is set by the edit box application. The value **true** means that the simple keyboard is enabled, and the value **false** means the opposite.<br> If this attribute is not set or is set to an invalid value, the simple keyboard is disabled by default.|

## WindowInfo<sup>12+</sup>

Represents window information.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

| Name  | Type                                                        | Read-Only| Optional| Description          |
| ------ | ------------------------------------------------------------ | ---- | ---- | -------------- |
| rect   | [window.Rect](../apis-arkui/arkts-apis-window-i.md#rect7)         | No  | No  | Rectangular area of the window.|
| status | [window.WindowStatusType](../apis-arkui/arkts-apis-window-e.md#windowstatustype11) | No  | No  | Window status type.|

## ImmersiveMode<sup>15+</sup>

Enumerates the immersive modes of the input method.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

| Name        | Value| Description              |
| ------------ | -- | ------------------ |
| NONE_IMMERSIVE | 0 | The immersive mode is not used.|
| IMMERSIVE      | 1 | The immersive mode is used. Its style is determined by the input method application.|
| LIGHT_IMMERSIVE  | 2 | Immersive style in light mode.|
| DARK_IMMERSIVE   | 3 | Immersive style in dark mode.|

## RequestKeyboardReason<sup>19+</sup>

Enumerates the reasons for requesting keyboard input.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

| Name        | Value| Description              |
| ------------ | -- | ------------------ |
| NONE  | 0 | The keyboard request is triggered for no reason.|
| MOUSE | 1 | The keyboard request is triggered by a mouse operation.|
| TOUCH | 2 | The keyboard request is triggered by a touch operation.|
| OTHER | 20 | The keyboard request is triggered by other reasons.|

## GradientMode<sup>20+</sup>

Enumerates the gradient modes of the input method.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

| Name        | Value| Description              |
| ------------ | -- | ------------------ |
| NONE | 0 | The gradient mode is not used.|
| LINEAR_GRADIENT | 1 | Linear gradient.|

## ImmersiveEffect<sup>20+</sup>

Describes the immersive effect.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

| Name  | Type                                 | Read-Only| Optional| Description          |
| ------ | ------------------------------------ | ---- | ---- | -------------- |
| gradientHeight   | number                      | No   | No   | Gradient height, which cannot exceed 15% of the screen height. Unit: px.|
| gradientMode | [GradientMode](#gradientmode20) | No  | No  | Gradient mode.|

## SystemPanelInsets<sup>21+</sup>

Defines the offset area between the input method soft keyboard and the system panel.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

| Name  | Type  | Read-Only| Optional| Description                                                        |
| ------ | ------ | ---- | ---- | ------------------------------------------------------------ |
| bottom | number | Yes  | No  | Distance between the bottom border of the keyboard area and the bottom border of the system panel area, in px. The value is an integer.|
| left   | number | Yes  | No  | Distance between the left border of the keyboard area and the left border of the system panel area, in px. The value is an integer.|
| right  | number | Yes  | No  | Distance between the right border of the keyboard area and the right border of the system panel area, in px. The value is an integer.|

## TextInputClient<sup>(deprecated)</sup>

In the following API examples, you must first use [on('inputStart')](#oninputstartdeprecated) to obtain a **TextInputClient** instance, and then call the APIs using the obtained instance.

> **NOTE**
>
> This API is supported since API version 8 and deprecated since API version 9. It is recommended to use [InputClient](#inputclient9) instead.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

### getForward<sup>(deprecated)</sup>

getForward(length:number, callback: AsyncCallback&lt;string&gt;): void

Obtains the specific-length text before the cursor. This API uses an asynchronous callback to return the result.

Use case: Analyze the entered text content to provide intelligent completion recommendations, check the text format, implement text prediction, and implement text semantic analysis.

Effect after use: On success, the text of specified length before the cursor is returned, and the input method application can update candidate words or input suggestions accordingly.

> **NOTE**
>
> This API is supported since API version 8 and deprecated since API version 9. It is recommended to use [inputMethodEngine.InputClient.getForward](#getforward9) instead.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| length | number | Yes| Text length, which cannot be less than 0.|
| callback | AsyncCallback&lt;string&gt; | Yes| Callback used to return the result. If the operation is successful, **err** is **undefined** and **data** is the obtained text. Otherwise, **err** is an error object.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let length: number = 1;
textInputClient.getForward(length, (err: BusinessError, text: string) => {
  if (err) {
    console.error(`Failed to getForward. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  console.info('Succeeded in getting forward, text: ' + text);
});
```

### getForward<sup>(deprecated)</sup>

getForward(length:number): Promise&lt;string&gt;

Obtains the specific-length text before the cursor. This API uses a promise to return the result.

> **NOTE**
>
> This API is supported since API version 8 and deprecated since API version 9. It is recommended to use [inputMethodEngine.InputClient.getForward](#getforward9-1) instead.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| length | number | Yes| Text length, which cannot be less than 0.|

**Return value**

| Type                           | Description                                                        |
| ------------------------------- | ------------------------------------------------------------ |
| Promise&lt;string&gt; |  Promise used to return the specific-length text before the cursor.               |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let length: number = 1;
textInputClient.getForward(length).then((text: string) => {
  console.info('Succeeded in getting forward, text: ' + text);
}).catch((err: BusinessError) => {
  console.error(`Failed to getForward. Code is ${err.code}, message is ${err.message}`);
});
```

### getBackward<sup>(deprecated)</sup>

getBackward(length:number, callback: AsyncCallback&lt;string&gt;): void

Obtains the specific-length text after the cursor. This API uses an asynchronous callback to return the result.

> **NOTE**
>
> This API is supported since API version 8 and deprecated since API version 9. It is recommended to use [inputMethodEngine.InputClient.getBackward](#getbackward9) instead.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| length | number | Yes| Text length, which cannot be less than 0.|
| callback | AsyncCallback&lt;string&gt; | Yes| Callback used to return the result. If the operation is successful, **err** is **undefined** and **data** is the obtained text. Otherwise, **err** is an error object.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let length: number = 1;
textInputClient.getBackward(length, (err: BusinessError, text: string) => {
  if (err) {
    console.error(`Failed to getBackward. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  console.info('Succeeded in getting backward, text: ' + text);
});
```

### getBackward<sup>(deprecated)</sup>

getBackward(length:number): Promise&lt;string&gt;

Obtains the specific-length text after the cursor. This API uses a promise to return the result.

> **NOTE**
>
> This API is supported since API version 8 and deprecated since API version 9. It is recommended to use [inputMethodEngine.InputClient.getBackward](#getbackward9-1) instead.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| length | number | Yes| Text length, which cannot be less than 0.|

**Return value**

| Type                           | Description                                                        |
| ------------------------------- | ------------------------------------------------------------ |
| Promise&lt;string&gt; |  Promise used to return the specific-length text after the cursor.               |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let length: number = 1;
textInputClient.getBackward(length).then((text: string) => {
  console.info(`Succeeded in getting backward: ${text}`);
}).catch((err: BusinessError) => {
  console.error(`Failed to getBackward. Code is ${err.code}, message is ${err.message}`);
});
```

### deleteForward<sup>(deprecated)</sup>

deleteForward(length:number, callback: AsyncCallback&lt;boolean&gt;): void

Deletes the fixed-length text before the cursor. This API uses an asynchronous callback to return the result.

Use case: Implement the backspace key function, delete input character by character, delete incorrect input, and implement custom deletion logic.

Effect after use: On success, **true** is returned, and the text of specified length before the cursor in the edit box is deleted.

> **NOTE**
>
> This API is supported since API version 8 and deprecated since API version 9. It is recommended to use [inputMethodEngine.InputClient.deleteForward](#deleteforward9) instead.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| length | number | Yes| Text length, which cannot be less than 0.|
| callback | AsyncCallback&lt;boolean&gt; | Yes | Callback function. If the fixed-length text before the cursor is deleted successfully, **err** is **undefined** and **data** is **true**; if the fixed-length text before the cursor fails to be deleted, **err** is **undefined** and **data** is **false**; otherwise, an error object is returned. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let length: number = 1;
textInputClient.deleteForward(length, (err: BusinessError, result: boolean) => {
  if (err) {
    console.error(`Failed to deleteForward. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  if (result) {
    console.info('Succeeded in deleting forward.');
  } else {
    console.error('Failed to deleteForward.');
  }
});
```

### deleteForward<sup>(deprecated)</sup>

deleteForward(length:number): Promise&lt;boolean&gt;

Deletes the fixed-length text before the cursor. This API uses a promise to return the result.

> **NOTE**
>
> This API is supported since API version 8 and deprecated since API version 9. It is recommended to use [inputMethodEngine.InputClient.deleteForward](#deleteforward9) instead.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type  | Mandatory| Description      |
| ------ | ------ | ---- | ---------- |
| length | number | Yes  | Text length, which cannot be less than 0.|

**Return value**  

| Type                  | Description          |
| ---------------------- | -------------- |
| Promise&lt;boolean&gt; | Promise used to return the result. When **resolve** returns **true**, it indicates that the fixed-length text before the cursor is deleted successfully; when **resolve** returns **false**, it indicates that the fixed-length text before the cursor fails to be deleted; when **reject** is called, an error object is thrown, indicating that an error occurs during execution.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let length: number = 1;
textInputClient.deleteForward(length).then((result: boolean) => {
  if (result) {
    console.info('Succeeded in deleting forward.');
  } else {
    console.error('Failed to delete forward.');
  }
}).catch((err: BusinessError) => {
  console.error(`Failed to deleteForward. Code is ${err.code}, message is ${err.message}`);
});
```

### deleteBackward<sup>(deprecated)</sup>

deleteBackward(length:number, callback: AsyncCallback&lt;boolean&gt;): void

Deletes the fixed-length text after the cursor. This API uses an asynchronous callback to return the result.

Use case: Implement the delete key function, delete characters after the cursor, quickly correct input, and implement custom deletion logic.

Effect after use: On success, **true** is returned, and the text of specified length after the cursor in the edit box is deleted.

> **NOTE**
>
> This API is supported since API version 8, and deprecated since API version 9. It is recommended to use [inputMethodEngine.InputClient.deleteBackward](#deletebackward9) to replace it.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name  | Type                        | Mandatory| Description          |
| -------- | ---------------------------- | ---- | -------------- |
| length   | number                       | Yes  | Text length, which cannot be less than 0.     |
| callback | AsyncCallback&lt;boolean&gt; | Yes  | Callback used to return the result. If the operation is successful, **err** is **undefined** and **data** is **true**. Otherwise, **err** is an error object.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let length: number = 1;
textInputClient.deleteBackward(length, (err: BusinessError, result: boolean) => {
  if (err) {
    console.error(`Failed to deleteBackward. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  if (result) {
    console.info('Succeeded in deleting backward.');
  } else {
    console.error('Failed to deleteBackward.');
  }
});
```

### deleteBackward<sup>(deprecated)</sup>

deleteBackward(length:number): Promise&lt;boolean&gt;

Deletes the fixed-length text after the cursor. This API uses a promise to return the result.

> **NOTE**
>
> This API is supported since API version 8, and deprecated since API version 9. It is recommended to use [inputMethodEngine.InputClient.deleteBackward](#deletebackward9) to replace it.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| length | number | Yes| Text length, which cannot be less than 0. |

**Return value** 

| Type                           | Description                                                        |
| ------------------------------- | ------------------------------------------------------------ |
| Promise&lt;boolean&gt; |  Promise used to return the result. The value **true** means that the deletion is successful, and **false** means the opposite.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let length: number = 1;
textInputClient.deleteBackward(length).then((result: boolean) => {
  if (result) {
    console.info('Succeeded in deleting backward.');
  } else {
    console.error('Failed to deleteBackward.');
  }
}).catch((err: BusinessError) => {
  console.error(`Failed to deleteBackward. Code is ${err.code}, message is ${err.message}`);
});
```
### sendKeyFunction<sup>(deprecated)</sup>

sendKeyFunction(action: number, callback: AsyncCallback&lt;boolean&gt;): void

Sends the function key. This API uses an asynchronous callback to return the result.

> **NOTE**
>
> This API is supported since API version 8 and deprecated since API version 9. It is recommended to use [inputMethodEngine.InputClient.sendKeyFunction](#sendkeyfunction9) instead.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| action | number | Yes| Action of the function key.<br>- **0**: invalid key.<br>- **1**: confirm key (Enter key).|
| callback | AsyncCallback&lt;boolean&gt; | Yes | Callback function. When the function key is sent successfully, **err** is **undefined** and **data** is **true**; when the function key fails to be sent, **err** is **undefined** and **data** is **false**; otherwise, it is an error object. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let action: number = 1;
textInputClient.sendKeyFunction(action, (err: BusinessError, result: boolean) => {
  if (err) {
    console.error(`Failed to sendKeyFunction. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  if (result) {
    console.info('Succeeded in sending key function.');
  } else {
    console.error('Failed to sendKeyFunction.');
  }
});
```

### sendKeyFunction<sup>(deprecated)</sup>

sendKeyFunction(action: number): Promise&lt;boolean&gt;

Sends the function key. This API uses a promise to return the result.

> **NOTE**
>
> This API is supported since API version 8 and deprecated since API version 9. It is recommended to use [inputMethodEngine.InputClient.sendKeyFunction](#sendkeyfunction9) instead.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| action | number | Yes| Action of the function key.<br>**0**: invalid key.<br>**1**: confirm key (Enter key).|

**Return value**

| Type                           | Description                                                        |
| ------------------------------- | ------------------------------------------------------------ |
| Promise&lt;boolean&gt; |  Promise used to return the result. The value **true** means that the setting is successful, and **false** means the opposite.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let action: number = 1;
textInputClient.sendKeyFunction(action).then((result: boolean) => {
  if (result) {
    console.info('Succeeded in sending key function.');
  } else {
    console.error('Failed to sendKeyFunction.');
  }
}).catch((err: BusinessError) => {
  console.error(`Failed to sendKeyFunction:. Code is ${err.code}, message is ${err.message}`);
});
```

### insertText<sup>(deprecated)</sup>

insertText(text:string, callback: AsyncCallback&lt;boolean&gt;): void

Inserts text. This API uses an asynchronous callback to return the result.

Use case: Inserting candidate words, inserting special symbols, implementing text auto-completion, and quickly inserting common phrases.

Effect after use: Returns true on success, and the text is inserted at the cursor position in the edit box.

> **NOTE**
>
> This API is supported since API version 8 and deprecated since API version 9. It is recommended to use [inputMethodEngine.InputClient.insertText](#inserttext9) instead.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| text | string | Yes| Text to insert.|
| callback | AsyncCallback&lt;boolean&gt; | Yes| Callback used to return the result. If the operation is successful, **err** is **undefined** and **data** is **true**. Otherwise, **err** is an error object.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

textInputClient.insertText('test', (err: BusinessError, result: boolean) => {
  if (err) {
    console.error(`Failed to insertText. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  if (result) {
    console.info('Succeeded in inserting text.');
  } else {
    console.error('Failed to insertText.');
  }
});
```

### insertText<sup>(deprecated)</sup>

insertText(text:string): Promise&lt;boolean&gt;

Inserts text. This API uses a promise to return the result.

> **NOTE**
>
> This API is supported since API version 8 and deprecated since API version 9. It is recommended to use [inputMethodEngine.InputClient.insertText](#inserttext9) instead.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| text | string | Yes| Text to insert.|

**Return value**

| Type                           | Description                                                        |
| ------------------------------- | ------------------------------------------------------------ |
| Promise&lt;boolean&gt; |  Promise used to return the result. The value **true** means that the insertion is successful, and **false** means the opposite.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

textInputClient.insertText('test').then((result: boolean) => {
  if (result) {
    console.info('Succeeded in inserting text.');
  } else {
    console.error('Failed to insertText.');
  }
}).catch((err: BusinessError) => {
  console.error(`Failed to insertText. Code is ${err.code}, message is ${err.message}`);
});
```

### getEditorAttribute<sup>(deprecated)</sup>

getEditorAttribute(callback: AsyncCallback&lt;EditorAttribute&gt;): void

Obtains the attribute of the edit box. This API uses an asynchronous callback to return the result.

Use case: Adjusting the input method UI based on the edit box, providing different input suggestions based on the edit box configuration, implementing specific input logic, and adapting to different types of input boxes.

Effect after use: Returns the edit box attribute information (including the **inputPattern** input type and the **enterKeyType** Enter key type), based on which the input method application adjusts the keyboard layout accordingly.

> **NOTE**
>
> This API is supported since API version 8 and deprecated since API version 9. It is recommended to use [inputMethodEngine.InputClient.getEditorAttribute](#geteditorattribute9) instead.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name   | Type  | Mandatory | Description  |
| -------- | ----- | ----- | ----- |
| callback | AsyncCallback&lt;[EditorAttribute](#editorattribute)&gt; | Yes|  Callback used to return the result. If the operation is successful, **err** is **undefined** and **data** is the attribute of the edit box. Otherwise, **err** is an error object.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';


textInputClient.getEditorAttribute((err: BusinessError,
  editorAttribute: inputMethodEngine.EditorAttribute) => {
  if (err) {
    console.error(`Failed to getEditorAttribute. Code is ${err.code}, message is ${err.message}`);
    return;
  }
  console.info(`editorAttribute.inputPattern: ${editorAttribute.inputPattern}`);
  console.info(`editorAttribute.enterKeyType: ${editorAttribute.enterKeyType}`);
});
```

### getEditorAttribute<sup>(deprecated)</sup>

getEditorAttribute(): Promise&lt;EditorAttribute&gt;

Obtains the attribute of the edit box. This API uses a promise to return the result.

> **NOTE**
>
> This API is supported since API version 8 and deprecated since API version 9. It is recommended to use [inputMethodEngine.InputClient.getEditorAttribute](#geteditorattribute9) instead.

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Return value**

| Type                           | Description                                                        |
| ------------------------------- | ------------------------------------------------------------ |
| Promise&lt;[EditorAttribute](#editorattribute)&gt; |  Promise used to return the attribute of the edit box.          |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

textInputClient.getEditorAttribute().then((editorAttribute: inputMethodEngine.EditorAttribute) => {
  console.info(`editorAttribute.inputPattern: ${editorAttribute.inputPattern}`);
  console.info(`editorAttribute.enterKeyType: ${editorAttribute.enterKeyType}`);
}).catch((err: BusinessError) => {
  console.error(`Failed to getEditorAttribute. Code is ${err.code}, message is ${err.message}`);
});
```

## RegisterOptions

Defines the registration options of the in-app proxy input method.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

| Name | Type | Read-Only | Optional | Description |
| --- | --- | --- | --- | --- |
| inputPatternTypes | Array&lt;number&gt; | No | Yes | Type of edit box to be proxied. Each element must be a PATTERN_* value in [Constants](#constants). If this field is omitted, all edit box types are proxied. If an array is specified, it cannot be empty or contain invalid values. |

**Example**

```ts
let options: inputMethodEngine.RegisterOptions = {
  inputPatternTypes: [inputMethodEngine.PATTERN_TEXT, inputMethodEngine.PATTERN_NUMBER]
};
```

## inputMethodEngine.registerInAppProxyIme

registerInAppProxyIme(options?: RegisterOptions): Promise&lt;void&gt;

Registers an in-app proxy input method. This API uses an asynchronous callback to return the result. When the input method is registered repeatedly, the previous options are replaced with the current options.

Use case: A common application needs to provide a custom keyboard component (such as a secure password keyboard or a symbol panel) in its own UI to replace the system input method and provide input capability for edit boxes of matching types in the same process.

Effect after use: After successful registration, the onInputStart callback is triggered when an edit box of a matching type in the same process gains focus. In the callback, the application obtains the **ProxyTextInputClient** and **ProxyKeyboardController** instances to perform text operations and keyboard control.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [RegisterOptions](#registeroptions) | No | Registration options. If omitted, all edit box types are proxied. |

**Return value**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| --- | --- |
| 12800027 | The caller is not a focused application. |
| 12800028 | The input method extension is not allowed. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let options: inputMethodEngine.RegisterOptions = {
  inputPatternTypes: [inputMethodEngine.PATTERN_TEXT]
};
inputMethodEngine.registerInAppProxyIme(options).then(() => {
  console.info('Succeeded in registering in-app proxy ime.');
}).catch((err: BusinessError) => {
  console.error(`Failed to registerInAppProxyIme. Code is ${err.code}, message is ${err.message}`);
});
```

## inputMethodEngine.unregisterInAppProxyIme

unregisterInAppProxyIme(): Promise&lt;void&gt;

Unregisters the in-app proxy input method. This API uses a promise to return the result. If the proxy is not registered or has already been unregistered, calling this API again still returns success.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Return value**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

inputMethodEngine.unregisterInAppProxyIme().then(() => {
  console.info('Succeeded in unregistering in-app proxy ime.');
}).catch((err: BusinessError) => {
  console.error(`Failed to unregisterInAppProxyIme. Code is ${err.code}, message is ${err.message}`);
});
```

## inputMethodEngine.getProxyInputMethodAbility

getProxyInputMethodAbility(): ProxyInputMethodAbility | null

Obtains a [ProxyInputMethodAbility](#proxyinputmethodability) instance by an common application. An input method Extension cannot call this API. Before using the returned object, check whether it is null.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Return value**

| Type | Description |
| --- | --- |
| [ProxyInputMethodAbility](#proxyinputmethodability) \| null | **ProxyInputMethodAbility** object; null if no object is obtained. |

**Error code:**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| --- | --- |
| 12800028 | The input method extension is not allowed. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

try {
  let proxyAbility: inputMethodEngine.ProxyInputMethodAbility | null = inputMethodEngine.getProxyInputMethodAbility();
} catch (err) {
  let error = err as BusinessError;
  console.error(`Failed to getProxyInputMethodAbility. Code is ${error.code}, message is ${error.message}`);
}
```

## inputMethodEngine.getProxyKeyboardDelegate

getProxyKeyboardDelegate(): ProxyKeyboardDelegate | null

Obtains a [ProxyKeyboardDelegate](#proxykeyboarddelegate) instance for a normal application. The input method **Extension** cannot call this API. Check whether the returned object is null before using it.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Return value**

| Type | Description |
| --- | --- |
| [ProxyKeyboardDelegate](#proxykeyboarddelegate) \| null | **ProxyKeyboardDelegate** object; null if no object is obtained. |

**Error code:**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| --- | --- |
| 12800028 | The input method extension is not allowed. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

try {
  let proxyDelegate: inputMethodEngine.ProxyKeyboardDelegate | null = inputMethodEngine.getProxyKeyboardDelegate();
} catch (err) {
  let error = err as BusinessError;
  console.error(`Failed to getProxyKeyboardDelegate. Code is ${error.code}, message is ${error.message}`);
}
```

## ProxyInputStartCallback

type ProxyInputStartCallback = (inputClient: ProxyTextInputClient, keyboardController: ProxyKeyboardController) => void

Triggered when an edit box is bound to an in-app proxy input method.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| inputClient | [ProxyTextInputClient](#proxytextinputclient) | Yes | Text client instance, used to operate the currently bound edit box, such as inserting text, deleting text, and obtaining text. |
| keyboardController | [ProxyKeyboardController](#proxykeyboardcontroller) | Yes | Keyboard controller instance, used to notify the framework and the edit box after the application hides the custom keyboard. |

## ProxyTextInputClient

Provides text operation capabilities for the currently bound edit box, including inserting, deleting, obtaining text, moving the cursor, selecting text, sending function keys, and extended edit actions. The instance is obtained in the callback by calling the [ProxyInputMethodAbility](#proxyinputmethodability) method of [onInputStart](#oninputstart). Each binding corresponds to one **ProxyTextInputClient** instance.

- Text obtain: Through [getForward](#getforward) obtain the text before the cursor, and through [getBackward](#getbackward) obtain the text after the cursor, to analyze the entered content and provide intelligent completion.
- Text edit: Through [insertText](#inserttext) insert text, through [deleteForward](#deleteforward) delete the text before the cursor, and through [deleteBackward](#deletebackward) delete the text after the cursor.
- Function key and cursor: Through [sendKeyFunction](#sendkeyfunction) send a function key (such as the Enter key), and through [moveCursor](#movecursor) move the cursor.
- Selection operation: Through [selectByRange](#selectbyrange) select text by range, and through [selectByMovement](#selectbymovement) select text by direction.
- Edit box attribute: Through [getEditorAttribute](#geteditorattribute) obtain the edit box attribute information (input type, Enter key type, etc.), and adjust the keyboard layout accordingly.
- Cursor index: Through [getTextIndexAtCursor](#gettextindexatcursor) obtain the index of the cursor in the text.
- Extended action: Through [sendExtendAction](#sendextendaction) send an extended edit action (such as copy, paste, etc.).

Note:
- The **ProxyTextInputClient** instance is associated with the currently bound edit box. When the edit box loses focus or the proxy input method is unbound, the instance may become invalid.
- Only asynchronous APIs are provided, with no Sync synchronous API.

The following APIs must be called through the instance after the **ProxyTextInputClient** instance is obtained through [onInputStart](#oninputstart).

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

The following method examples share the following initialization code and depend on the import in [Modules to Import](#modules-to-import). The corresponding methods should be called after the edit box is bound.

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let currentInputClient: inputMethodEngine.ProxyTextInputClient | null = null;
let proxyAbility: inputMethodEngine.ProxyInputMethodAbility | null = null;
try {
  proxyAbility = inputMethodEngine.getProxyInputMethodAbility();
} catch (err) {
  let error = err as BusinessError;
  console.error(`Failed to getProxyInputMethodAbility. Code is ${error.code}, message is ${error.message}`);
}
if (proxyAbility !== null) {
  proxyAbility.onInputStart((inputClient: inputMethodEngine.ProxyTextInputClient,
    keyboardController: inputMethodEngine.ProxyKeyboardController) => {
    currentInputClient = inputClient;
  });
}
```

### sendKeyFunction

sendKeyFunction(action: number): Promise&lt;void&gt;

Sends a function key. This API uses a promise to return the result.

Use case: Sends a function key (for example, the Enter key) to the edit box to trigger the corresponding behavior of the edit box (for example, search, send, or done).

Effect after use: After the call succeeds, the edit box executes the corresponding function key behavior.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | type | Mandatory | Description |
| --- | --- | --- | --- |
| action | number | Yes | Function key value. The value must be an ENTER_KEY_TYPE_* value in [Constants](#constants), for example, ENTER_KEY_TYPE_UNSPECIFIED or ENTER_KEY_TYPE_DONE. |

**Return value**

| type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| --- | --- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to the proxy input method. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800016 | input method client is not editable. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let action: number = inputMethodEngine.ENTER_KEY_TYPE_DONE;
if (currentInputClient !== null) {
  currentInputClient.sendKeyFunction(action).then(() => {
    console.info('Succeeded in sending key function.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to sendKeyFunction. Code is ${err.code}, message is ${err.message}`);
  });
}
```

### deleteForward

deleteForward(length: number): Promise&lt;void&gt;

Deletes the text of specified length before the cursor. This API uses an asynchronous callback to return the result.

Use case: Implement the backspace key function, delete input character by character, delete incorrect input, and implement custom deletion logic.

Effect after use: After the call succeeds, the text of specified length before the cursor in the edit box is deleted.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| length | number | Yes | Length of the text to delete. The value is an integer greater than or equal to 0. |

**Return value**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| --- | --- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to the proxy input method. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800016 | input method client is not editable. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let length: number = 1;
if (currentInputClient !== null) {
  currentInputClient.deleteForward(length).then(() => {
    console.info('Succeeded in deleting forward.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to deleteForward. Code is ${err.code}, message is ${err.message}`);
  });
}
```

### deleteBackward

deleteBackward(length: number): Promise&lt;void&gt;

Deletes the text of specified length after the cursor. This API uses an asynchronous callback to return the result.

Use case: Implement the delete key function, delete characters after the cursor, quickly correct input, and implement custom deletion logic.

Effect after use: After the call succeeds, the text of specified length after the cursor in the edit box is deleted.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | type | Mandatory | Description |
| --- | --- | --- | --- |
| length | number | Yes | Length of the text to delete. The value is an integer greater than or equal to 0. |

**Return value**

| type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| --- | --- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to the proxy input method. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800016 | input method client is not editable. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let length: number = 1;
if (currentInputClient !== null) {
  currentInputClient.deleteBackward(length).then(() => {
    console.info('Succeeded in deleting backward.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to deleteBackward. Code is ${err.code}, message is ${err.message}`);
  });
}
```

### insertText

insertText(text: string): Promise&lt;void&gt;

Inserts text at the cursor position of the current edit box. This API uses a promise to return the result.

Use case: Inserting candidate words, inserting special symbols, implementing text auto-completion, and quickly inserting common phrases.

Effect after use: After the call succeeds, the text is inserted at the cursor position of the edit box.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | type | Mandatory | Description |
| --- | --- | --- | --- |
| text | string | Yes | Text to insert. |

**Return value**

| type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| --- | --- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to the proxy input method. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800016 | input method client is not editable. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

if (currentInputClient !== null) {
  currentInputClient.insertText('test').then(() => {
    console.info('Succeeded in inserting text.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to insertText. Code is ${err.code}, message is ${err.message}`);
  });
}
```

### getForward

getForward(length: number): Promise&lt;string&gt;

Obtains the text of specified length before the cursor. This API uses a promise to return the result.

Use case: Analyze the entered text content to provide intelligent completion recommendations, check the text format, implement text prediction, and implement text semantic analysis.

Effect after use: The text of specified length before the cursor is returned on success, and the application can update candidate words or input suggestions accordingly.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| length | number | Yes | Length to obtain. The value is an integer greater than or equal to 0. |

**Return value**

| Type | Description |
| --- | --- |
| Promise&lt;string&gt; | Promise used to return the obtained text. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| --- | --- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to the proxy input method. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800016 | input method client is not editable. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let length: number = 1;
if (currentInputClient !== null) {
  currentInputClient.getForward(length).then((text: string) => {
    console.info('Succeeded in getting forward.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to getForward. Code is ${err.code}, message is ${err.message}`);
  });
}
```

### getBackward

getBackward(length: number): Promise&lt;string&gt;

Obtains the text of specified length after the cursor. This API uses a promise to return the result.

Use case: Analyze the text content after the cursor to provide context-related input suggestions, check the text format, and implement the text prediction function.

Effect after use: Return the text of specified length after the cursor on success.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| length | number | Yes | Length to obtain. The value is an integer greater than or equal to 0. |

**Return value**

| Type | Description |
| --- | --- |
| Promise&lt;string&gt; | Promise used to return the obtained text. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| --- | --- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to the proxy input method. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800016 | input method client is not editable. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let length: number = 1;
if (currentInputClient !== null) {
  currentInputClient.getBackward(length).then((text: string) => {
    console.info('Succeeded in getting backward.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to getBackward. Code is ${err.code}, message is ${err.message}`);
  });
}
```

### getEditorAttribute

getEditorAttribute(): Promise&lt;EditorAttribute&gt;

Obtains the attributes of the current edit box. This API uses a promise to return the result.

Use case: Adjust the custom keyboard UI based on the edit box type, provide different input suggestions based on the edit box configuration, and adapt to different types of input boxes.

Effect after use: Returns the edit box attribute information (including the inputPattern input type and enterKeyType Enter key type), based on which the application adjusts the keyboard layout.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Return value**

| Type | Description |
| --- | --- |
| Promise&lt;[EditorAttribute](#editorattribute)&gt; | Promise used to return the attributes of the current edit box. |

**Error code**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| --- | --- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to the proxy input method. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

if (currentInputClient !== null) {
  currentInputClient.getEditorAttribute().then((editorAttribute: inputMethodEngine.EditorAttribute) => {
    console.info(`editorAttribute.inputPattern:  ${editorAttribute.inputPattern}`);
    console.info(`editorAttribute.enterKeyType:  ${editorAttribute.enterKeyType}`);
  }).catch((err: BusinessError) => {
    console.error(`Failed to getEditorAttribute. Code is ${err.code}, message is ${err.message}`);
  });
}
```

### moveCursor

moveCursor(direction: Direction): Promise&lt;void&gt;

Moves the cursor in the specified direction. This API uses a promise to return the result.

Use case: Moving the cursor to a specific position, moving the cursor up, down, left, and right, quickly locating a position, and implementing custom cursor control.

Effect after use: After the call succeeds, the cursor in the edit box moves one step in the specified direction.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | type | Mandatory | Description |
| --- | --- | --- | --- |
| direction | [Direction](#direction10) | Yes | Cursor movement direction. For details about the values, see [cursor constants](#constants).<br/>- 1: up<br/>- 2: down<br/>- 3: left<br/>- 4: right |

**Return value**

| type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| --- | --- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to the proxy input method. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800016 | input method client is not editable. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

if (currentInputClient !== null) {
  currentInputClient.moveCursor(inputMethodEngine.Direction.CURSOR_UP).then(() => {
    console.info('Succeeded in moving cursor.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to moveCursor. Code is ${err.code}, message is ${err.message}`);
  });
}
```

### selectByRange

selectByRange(range: Range): Promise&lt;void&gt;

Selects text within the specified range. This API uses a promise to return the result.

Use case: Selects text based on the index range to implement functions such as text selection, copy, and cut.

Effect after use: After the call succeeds, the text within the specified range in the edit box is selected.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| range | [Range](#range10) | Yes | Start and end indexes of the selected text. |

**Return value**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| --- | --- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to the proxy input method. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let range: inputMethodEngine.Range = { start: 0, end: 1 };
if (currentInputClient !== null) {
  currentInputClient.selectByRange(range).then(() => {
    console.info('Succeeded in selecting by range.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to selectByRange. Code is ${err.code}, message is ${err.message}`);
  });
}
```

### selectByMovement

selectByMovement(movement: Movement): Promise&lt;void&gt;

Selects text in the specified cursor movement direction. This API uses a promise to return the result.

Use case: Select text based on the cursor movement direction, which is used to implement functions such as selecting text with direction keys and extending the selection.

Effect after use: After the call succeeds, the text selected in the specified direction in the edit box is selected.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| movement | [Movement](#movement10) | Yes | Direction in which the cursor moves when text is selected. |

**Return value**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| --- | --- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to the proxy input method. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let movement: inputMethodEngine.Movement = { direction: 1 };
if (currentInputClient !== null) {
  currentInputClient.selectByMovement(movement).then(() => {
    console.info('Succeeded in selecting by movement.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to selectByMovement. Code is ${err.code}, message is ${err.message}`);
  });
}
```

### getTextIndexAtCursor

getTextIndexAtCursor(): Promise&lt;number&gt;

Obtains the index of the current cursor in the text. This API uses a Promise asynchronous callback.

Use case: Obtain the precise position of the cursor in the text for locating the context, implementing text analysis, and assisting selection operations.

Effect after use: The character index position of the cursor in the text is returned on success.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Return value**

| Type | Description |
| --- | --- |
| Promise&lt;number&gt; | Promise object that returns the index of the cursor in the text. |

**Error code**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| --- | --- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to the proxy input method. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800016 | input method client is not editable. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

if (currentInputClient !== null) {
  currentInputClient.getTextIndexAtCursor().then((index: number) => {
    console.info('Succeeded in getTextIndexAtCursor: ' + index);
  }).catch((err: BusinessError) => {
    console.error(`Failed to getTextIndexAtCursor. Code is ${err.code}, message is ${err.message}`);
  });
}
```

### sendExtendAction

sendExtendAction(action: ExtendAction): Promise&lt;void&gt;

Sends an extended edit action. This API uses a promise to return the result.

Use case: Send an extended edit operation to the edit box, such as cut (CUT), copy (COPY), paste (PASTE), and select all (SELECT_ALL).

Effect after use: After the call succeeds, the edit box performs the corresponding extended edit action.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | type | Mandatory | Description |
| --- | --- | --- | --- |
| action | [ExtendAction](#extendaction10) | Yes | Extended edit action to be performed. |

**Return value**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| --- | --- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to the proxy input method. 3.ipc failed due to the large amount of data transferred or other reasons. |
| 12800016 | input method client is not editable. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

if (currentInputClient !== null) {
  currentInputClient.sendExtendAction(inputMethodEngine.ExtendAction.COPY).then(() => {
    console.info('Succeeded in sending extend action.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to sendExtendAction. Code is ${err.code}, message is ${err.message}`);
  });
}
```

## ProxyKeyboardController

Defines the keyboard controller object of the in-app proxy input method. It is used to notify the framework and the edit box that the keyboard has been hidden through [hideSelf](#hideself) after the application hides the custom keyboard component.

The instance is obtained in the callback of the [ProxyInputMethodAbility](#proxyinputmethodability) method of [onInputStart](#oninputstart). Each binding corresponds to one **ProxyKeyboardController** instance. The instance is associated with the currently bound edit box and may become invalid when the edit box loses focus or the proxy input method is unbound.

The following APIs must be called through the instance after the **ProxyKeyboardController** instance is obtained through [onInputStart](#oninputstart).

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

### hideSelf

hideSelf(): Promise&lt;void&gt;

After the application hides the custom keyboard component, this API is called to notify the system that the custom keyboard has been hidden. This API uses a promise to return the result.

Use case: After the application actively triggers the hiding of the custom keyboard component (for example, the user taps the collapse button on the keyboard), it needs to notify the system that the custom keyboard has been hidden.

Effect after use: After the call succeeds, the system perceives that the custom keyboard has been hidden. If the application only hides the custom keyboard component without calling this API, the system considers the custom keyboard to still be displayed, which may cause the input method to fail to be pulled up correctly when an edit box gains focus later.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Return value**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error code**

For details about the error codes, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

| ID | Error Message |
| --- | --- |
| 12800003 | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to the proxy input method. 3.ipc failed due to the large amount of data transferred or other reasons. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let currentKeyboardController: inputMethodEngine.ProxyKeyboardController | null = null;
let proxyAbility: inputMethodEngine.ProxyInputMethodAbility | null = null;
try {
  proxyAbility = inputMethodEngine.getProxyInputMethodAbility();
} catch (err) {
  let error = err as BusinessError;
  console.error(`Failed to getProxyInputMethodAbility. Code is ${error.code}, message is ${error.message}`);
}
if (proxyAbility !== null) {
  proxyAbility.onInputStart((inputClient: inputMethodEngine.ProxyTextInputClient,
    keyboardController: inputMethodEngine.ProxyKeyboardController) => {
    currentKeyboardController = keyboardController;
  });
}

if (currentKeyboardController !== null) {
  currentKeyboardController.hideSelf().then(() => {
    console.info('Succeeded in hiding self.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to hideSelf. Code is ${err.code}, message is ${err.message}`);
  });
}
```

## ProxyInputMethodAbility

Defines the core capability object of the in-app proxy input method, providing the event subscription function for the proxy input method lifecycle. A common application obtains this instance through [getProxyInputMethodAbility](#inputmethodenginegetproxyinputmethodability).

Overview of core functions:
- Bind event subscription: Subscribe to the edit box binding event through [onInputStart](#oninputstart), and obtain the [ProxyTextInputClient](#proxytextinputclient) and [ProxyKeyboardController](#proxykeyboardcontroller) instances in callback for subsequent text operations and keyboard control.
- Keyboard display/hide event: Subscribe to the display/hide request event of the custom keyboard through [onKeyboardShow](#onkeyboardshow)/[onKeyboardHide](#onkeyboardhide), and the application loads or hides the custom keyboard component accordingly.
- Unregister event: Subscribe to the event that the proxy is passively unregistered by the framework through [onUnregister](#onunregister). After receiving the callback, the application can re-register as required.

Usage Notes:
- The callback subscription should be completed before registering the in-app proxy input method.
- The instance may be null, and a null check is required before use.
- The input method Extension cannot call this API.

All the following APIs must be used after obtaining a **ProxyInputMethodAbility** instance through [getProxyInputMethodAbility](#inputmethodenginegetproxyinputmethodability), and then called through the instance.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

### onInputStart

onInputStart(callback: ProxyInputStartCallback): void

Subscribes to the **inputStart** event, which triggers the callback when the edit box requests binding. The callback parameters are the text client and the keyboard controller in sequence. This API uses an asynchronous callback to return the result.

Use case: The application needs to obtain the [ProxyTextInputClient](#proxytextinputclient) and [ProxyKeyboardController](#proxykeyboardcontroller) instances when the edit box requests binding, so as to perform subsequent text operations and keyboard control.

Effect after use: When the edit box requests binding to the proxy input method, the callback is triggered and the **ProxyTextInputClient** and **ProxyKeyboardController** instances are returned. The application can save the instance references and load the custom keyboard component in the callback.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [ProxyInputStartCallback](#proxyinputstartcallback) | Yes | Callback function triggered when the edit box is bound to the proxy input method. It returns the text client and keyboard controller instances used to operate the current edit box. |

**Example**

```ts
let proxyAbility: inputMethodEngine.ProxyInputMethodAbility | null = inputMethodEngine.getProxyInputMethodAbility();
if (proxyAbility !== null) {
  proxyAbility.onInputStart((inputClient: inputMethodEngine.ProxyTextInputClient,
    keyboardController: inputMethodEngine.ProxyKeyboardController) => {
    console.info('inputMethodEngine inputStart.');
  });
}
```

### offInputStart

offInputStart(callback?: ProxyInputStartCallback): void

Unsubscribes from the inputStart event. This API uses an asynchronous callback to return the result.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [ProxyInputStartCallback](#proxyinputstartcallback) | No | Callback for the **inputStart** event that needs to be unsubscribe from. If omitted, all callbacks for this event are canceled. |

**Example**

```ts
let proxyAbility: inputMethodEngine.ProxyInputMethodAbility | null = inputMethodEngine.getProxyInputMethodAbility();
let callback: inputMethodEngine.ProxyInputStartCallback =
  (inputClient: inputMethodEngine.ProxyTextInputClient, keyboardController: inputMethodEngine.ProxyKeyboardController) => {
    console.info('inputMethodEngine inputStart.');
  };
if (proxyAbility !== null) {
  proxyAbility.offInputStart(callback);
  proxyAbility.offInputStart();
}
```

### onKeyboardShow

onKeyboardShow(callback: Callback&lt;void&gt;): void

Subscribes to the **keyboardShow** event, which triggers the callback when the custom keyboard needs to be displayed. This API uses an asynchronous callback to return the result.

Use case: The application needs to load and display the custom keyboard component when it receives a keyboard display request.

Effect after use: The callback is triggered when the custom keyboard needs to be displayed, and the application should load and display the custom keyboard component in the callback.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | Callback&lt;void&gt; | Yes | Callback function, triggered when the custom keyboard needs to be displayed, with no return value. |

**Example**

```ts
let proxyAbility: inputMethodEngine.ProxyInputMethodAbility | null = inputMethodEngine.getProxyInputMethodAbility();
if (proxyAbility !== null) {
  proxyAbility.onKeyboardShow(() => {
    console.info('inputMethodEngine keyboardShow.');
  });
}
```

### offKeyboardShow

offKeyboardShow(callback?: Callback&lt;void&gt;): void

Unsubscribes from the **keyboardShow** event. This API uses an asynchronous callback to return the result.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | Callback&lt;void&gt; | No | Callback for the keyboardShow event to unsubscribe from. If omitted, all callbacks for this event are canceled. |

**Example**

```ts
import { Callback } from '@kit.BasicServicesKit';

let proxyAbility: inputMethodEngine.ProxyInputMethodAbility | null = inputMethodEngine.getProxyInputMethodAbility();
let callback: Callback<void> = () => {
  console.info('inputMethodEngine keyboardShow.');
};
if (proxyAbility !== null) {
  proxyAbility.offKeyboardShow(callback);
  proxyAbility.offKeyboardShow();
}
```

### onKeyboardHide

onKeyboardHide(callback: Callback&lt;void&gt;): void

Subscribes to the keyboardHide event, which triggers a callback when the custom keyboard needs to be hidden. This API uses an asynchronous callback to return the result.

Use case: The application needs to hide the custom keyboard component when receiving a keyboard hide request.

Effect after use: a callback is triggered when the custom keyboard needs to be hidden, and the application should hide the custom keyboard component in the callback.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | Callback&lt;void&gt; | Yes | Callback function invoked when the custom keyboard needs to be hidden. No return parameter. |

**Example**

```ts
let proxyAbility: inputMethodEngine.ProxyInputMethodAbility | null = inputMethodEngine.getProxyInputMethodAbility();
if (proxyAbility !== null) {
  proxyAbility.onKeyboardHide(() => {
    console.info('inputMethodEngine keyboardHide.');
  });
}
```

### offKeyboardHide

offKeyboardHide(callback?: Callback&lt;void&gt;): void

Unsubscribes from the keyboardHide event. This API uses an asynchronous callback to return the result.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | Callback&lt;void&gt; | No | Callback for the keyboardHide event that needs to be unsubscribed from. If omitted, all callbacks for this event are canceled. |

**Example**

```ts
import { Callback } from '@kit.BasicServicesKit';

let proxyAbility: inputMethodEngine.ProxyInputMethodAbility | null = inputMethodEngine.getProxyInputMethodAbility();
let callback: Callback<void> = () => {
  console.info('inputMethodEngine keyboardHide.');
};
if (proxyAbility !== null) {
  proxyAbility.offKeyboardHide(callback);
  proxyAbility.offKeyboardHide();
}
```

### onUnregister

onUnregister(callback: Callback&lt;void&gt;): void

Subscribes to the unregister event, which triggers the callback when the proxy is passively unregistered by the framework. For example, passive unregistration may occur when the registration quantity limit is reached. After receiving the callback, if the application currently has focus and still needs to use the proxy, it should immediately re-register; otherwise, it should re-register after regaining focus. This API uses an asynchronous callback to return the result.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | Callback&lt;void&gt; | Yes | Callback invoked when the proxy input method is passively unregistered by the framework. No parameter is returned. |

**Example**

```ts
let proxyAbility: inputMethodEngine.ProxyInputMethodAbility | null = inputMethodEngine.getProxyInputMethodAbility();
if (proxyAbility !== null) {
  proxyAbility.onUnregister(() => {
    console.info('inputMethodEngine unregister.');
  });
}
```

### offUnregister

offUnregister(callback?: Callback&lt;void&gt;): void

Unsubscribes from the unregister event. This API uses an asynchronous callback to return the result.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | Callback&lt;void&gt; | No | Callback of the unregister event that needs to be unsubscribed from. If omitted, all callbacks for this event are canceled. |

**Example**

```ts
import { Callback } from '@kit.BasicServicesKit';

let proxyAbility: inputMethodEngine.ProxyInputMethodAbility | null = inputMethodEngine.getProxyInputMethodAbility();
let callback: Callback<void> = () => {
  console.info('inputMethodEngine unregister.');
};
if (proxyAbility !== null) {
  proxyAbility.offUnregister(callback);
  proxyAbility.offUnregister();
}
```

## InputKeyEventCallback

type InputKeyEventCallback = (event: InputKeyEvent) => boolean

Callback type for physical keyboard key events.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name | type | Mandatory | Description |
| --- | --- | --- | --- |
| event | [InputKeyEvent](../apis-input-kit/js-apis-keyevent.md#keyevent) | Yes | Information about the physical keyboard key event. |

**Return value**

| type | Description |
| --- | --- |
| boolean | Whether the key event is consumed. true indicates that the key event is consumed, and false indicates the opposite. |

## CursorContextChangeCallback

type CursorContextChangeCallback = (x: number, y: number, height: number) => void

Callback type for the cursor position change event.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| x | number | Yes | Position of the left side of the cursor, in px. |
| y | number | Yes | Position of the top of the cursor, in px. |
| height | number | Yes | Height of the cursor, in px. |

## SelectionChangeCallback

type SelectionChangeCallback = (oldBegin: number, oldEnd: number, newBegin: number, newEnd: number) => void

Callback type for the text selection change event.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Parameters**

| Name | type | Mandatory | Description |
| --- | --- | --- | --- |
| oldBegin | number | Yes | Starting index of the selection before the change. |
| oldEnd | number | Yes | Ending index of the selection before the change. |
| newBegin | number | Yes | Starting index of the selection after the change. |
| newEnd | number | Yes | Ending index of the selection after the change. |

## ProxyKeyboardDelegate

ProxyKeyboardDelegate is the event listening object of the in-app proxy input method. It is used to listen for edit box text/cursor/selection/attribute change events and physical keyboard key events. A common application obtains this instance through [getProxyKeyboardDelegate](#inputmethodenginegetproxykeyboarddelegate).

Overview of core functions:
- Physical keyboard key event: Subscribe to physical key events through [onKeyEvent](#onkeyevent). If the callback returns true, the key event is consumed; if it returns false, the key event is not consumed.
- Cursor and selection change events: Subscribe to cursor position change events through [onCursorContextChange](#oncursorcontextchange-1), and subscribe to text selection change events through [onSelectionChange](#onselectionchange-1). The application can adjust the candidate word position or input strategy of the custom keyboard based on these events.
- Text change event: Subscribe to edit box text content change events through [onTextChange](#ontextchange-1). The application can update candidate words or input suggestions accordingly.
- Edit box attribute change event: Subscribe to edit box attribute change events through [onEditorAttributeChanged](#oneditorattributechanged). The application can dynamically adjust the keyboard layout based on edit box attribute changes.

Usage Notes:
- The callback subscription should be completed before registering the in-app proxy input method.
- The instance may be null, and a null check is required before use.
- The input method Extension cannot call this API.

The following APIs must be called through the instance after the ProxyKeyboardDelegate instance is obtained by using [getProxyKeyboardDelegate](#inputmethodenginegetproxykeyboarddelegate).

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

### onKeyEvent

onKeyEvent(callback: InputKeyEventCallback): void

Subscribes to the keyEvent event. The callback is triggered when a physical key event occurs. A return value of true indicates that the key event is consumed, and false indicates that it is not consumed. This API uses an asynchronous callback to return the result.

Use case: scenarios where combination keys (such as Ctrl+C and Shift+Enter) need to be processed or specific keys need to be intercepted.

Effect after use: The callback is invoked when a physical key event is triggered. If the key event is consumed by the event subscriber, the callback returns **true**; otherwise, it returns **false**.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [InputKeyEventCallback](#inputkeyeventcallback) | Yes | Callback function invoked to return the physical key event. The return value of the callback indicates whether the key event is consumed. true indicates that it is consumed, and false indicates that it is not consumed. |

**Example**

```ts
import type { KeyEvent as InputKeyEvent } from '@kit.InputKit';

let proxyDelegate: inputMethodEngine.ProxyKeyboardDelegate | null = inputMethodEngine.getProxyKeyboardDelegate();
if (proxyDelegate !== null) {
  proxyDelegate.onKeyEvent((event: InputKeyEvent) => {
    console.info(`inputMethodEngine keyEvent.action:${event.action}`);
    return false;
  });
}
```

### offKeyEvent

offKeyEvent(callback?: InputKeyEventCallback): void

Unsubscribes from the keyEvent event. This API uses an asynchronous callback to return the result.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [InputKeyEventCallback](#inputkeyeventcallback) | No | Callback for the keyEvent event to unsubscribe from. If omitted, all callbacks for this event are canceled. |

**Example**

```ts
import type { KeyEvent as InputKeyEvent } from '@kit.InputKit';

let proxyDelegate: inputMethodEngine.ProxyKeyboardDelegate | null = inputMethodEngine.getProxyKeyboardDelegate();
let callback: inputMethodEngine.InputKeyEventCallback = (event: InputKeyEvent) => {
  console.info(`inputMethodEngine keyEvent.action:${event.action}`);
  return false;
};
if (proxyDelegate !== null) {
  proxyDelegate.offKeyEvent(callback);
  proxyDelegate.offKeyEvent();
}
```

### onCursorContextChange

onCursorContextChange(callback: CursorContextChangeCallback): void

Subscribes to the cursorContextChange event, which is triggered when the cursor position changes. This API uses an asynchronous callback to return the result.

Use case: update the display position of candidate words in real time, adjust the custom keyboard UI based on the cursor position, and implement a floating menu that follows the cursor.

Effect after use: when the cursor position in the edit box changes, the callback is triggered to return the x-coordinate, y-coordinate, and height of the cursor. The application can adjust the positioning of the custom keyboard or candidate word window accordingly.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [CursorContextChangeCallback](#cursorcontextchangecallback) | Yes | Callback invoked to return the left position, top position, and height of the cursor, in px. |

**Example**

```ts
let proxyDelegate: inputMethodEngine.ProxyKeyboardDelegate | null = inputMethodEngine.getProxyKeyboardDelegate();
if (proxyDelegate !== null) {
  proxyDelegate.onCursorContextChange((x: number, y: number, height: number) => {
    console.info('inputMethodEngine cursorContextChange x:' + x);
    console.info('inputMethodEngine cursorContextChange y:' + y);
    console.info('inputMethodEngine cursorContextChange height:' + height);
  });
}
```

### offCursorContextChange

offCursorContextChange(callback?: CursorContextChangeCallback): void

Unsubscribes from the cursorContextChange event. This API uses an asynchronous callback to return the result.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [CursorContextChangeCallback](#cursorcontextchangecallback) | No | Callback for the **cursorContextChange** event that needs to be unsubscribed from. If omitted, all callbacks for this event are canceled. |

**Example**

```ts
let proxyDelegate: inputMethodEngine.ProxyKeyboardDelegate | null = inputMethodEngine.getProxyKeyboardDelegate();
let callback: inputMethodEngine.CursorContextChangeCallback = (x: number, y: number, height: number) => {
  console.info('inputMethodEngine cursorContextChange x:' + x);
  console.info('inputMethodEngine cursorContextChange y:' + y);
  console.info('inputMethodEngine cursorContextChange height:' + height);
};
if (proxyDelegate !== null) {
  proxyDelegate.offCursorContextChange(callback);
  proxyDelegate.offCursorContextChange();
}
```

### onSelectionChange

onSelectionChange(callback: SelectionChangeCallback): void

Subscribes to the selectionChange event, which is triggered when the text selection range changes. This API uses an asynchronous callback to return the result.

Use case: listening for the text selected by the user to provide quick operations such as cut, copy, and paste, displaying related suggestions based on the selected text, and implementing text editing assistance features.

Effect after use: when the text selection range in the edit box changes, the callback is triggered to return the starting and ending indexes of the selection before and after the change.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [SelectionChangeCallback](#selectionchangecallback) | Yes | Callback invoked to return the starting and ending indexes of the selection before and after the change. |

**Example**

```ts
let proxyDelegate: inputMethodEngine.ProxyKeyboardDelegate | null = inputMethodEngine.getProxyKeyboardDelegate();
if (proxyDelegate !== null) {
  proxyDelegate.onSelectionChange((oldBegin: number, oldEnd: number, newBegin: number, newEnd: number) => {
    console.info('selectionChange oldBegin:' + oldBegin);
    console.info('selectionChange oldEnd:' + oldEnd);
    console.info('selectionChange newBegin:' + newBegin);
    console.info('selectionChange newEnd:' + newEnd);
  });
}
```

### offSelectionChange

offSelectionChange(callback?: SelectionChangeCallback): void

Unsubscribes from the selectionChange event. This API uses an asynchronous callback to return the result.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [SelectionChangeCallback](#selectionchangecallback) | No | Callback for the **selectionChange** event that needs to be unsubscribed from. If omitted, all callbacks for this event are canceled. |

**Example**

```ts
let proxyDelegate: inputMethodEngine.ProxyKeyboardDelegate | null = inputMethodEngine.getProxyKeyboardDelegate();
let callback: inputMethodEngine.SelectionChangeCallback =
  (oldBegin: number, oldEnd: number, newBegin: number, newEnd: number) => {
    console.info('selectionChange oldBegin:' + oldBegin);
    console.info('selectionChange oldEnd:' + oldEnd);
    console.info('selectionChange newBegin:' + newBegin);
    console.info('selectionChange newEnd:' + newEnd);
  };
if (proxyDelegate !== null) {
  proxyDelegate.offSelectionChange(callback);
  proxyDelegate.offSelectionChange();
}
```

### onTextChange

onTextChange(callback: Callback&lt;string&gt;): void

Subscribes to the **textChange** event, which is triggered when the text content changes. This API uses an asynchronous callback to return the result.

Use case: The application needs to update candidate words, provide intelligent input suggestions, and implement associative input based on the text content changes of the edit box.

Effect after use: The callback is triggered when the text content of the edit box changes, returning the complete text content of the current edit box.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | Callback&lt;string&gt; | Yes | Callback invoked to return the text content of the edit box after the change. |

**Example**

```ts
let proxyDelegate: inputMethodEngine.ProxyKeyboardDelegate | null = inputMethodEngine.getProxyKeyboardDelegate();
if (proxyDelegate !== null) {
  proxyDelegate.onTextChange((text: string) => {
    console.info('inputMethodEngine textChange event received.');
  });
}
```

### offTextChange

offTextChange(callback?: Callback&lt;string&gt;): void

Unsubscribes from the **textChange** event. This API uses an asynchronous callback to return the result.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | Callback&lt;string&gt; | No | Callback for the **textChange** event that needs to be unsubscribed from. If omitted, all callbacks for this event are canceled. |

**Example**

```ts
import { Callback } from '@kit.BasicServicesKit';

let proxyDelegate: inputMethodEngine.ProxyKeyboardDelegate | null = inputMethodEngine.getProxyKeyboardDelegate();
let callback: Callback<string> = (text: string) => {
  console.info('inputMethodEngine textChange event received.');
};
if (proxyDelegate !== null) {
  proxyDelegate.offTextChange(callback);
  proxyDelegate.offTextChange();
}
```

### onEditorAttributeChanged

onEditorAttributeChanged(callback: Callback&lt;EditorAttribute&gt;): void

Subscribes to the **editorAttributeChanged** event, which is triggered when the edit box attribute changes. This API uses an asynchronous callback to return the result.

Use case: The application needs to dynamically adjust the custom keyboard layout based on edit box attribute changes (for example, the input type switches from text to number, or the Enter key type switches from "Search" to "Send").

Effect after use: The callback is triggered when the edit box attribute changes, returning the changed edit box attribute information (including **inputPattern** and **enterKeyType**). The application can re-adjust the keyboard layout accordingly.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | Callback&lt;[EditorAttribute](#editorattribute)&gt; | Yes | Callback invoked to return the edit box attribute after the change. |

**Example**

```ts
let proxyDelegate: inputMethodEngine.ProxyKeyboardDelegate | null = inputMethodEngine.getProxyKeyboardDelegate();
if (proxyDelegate !== null) {
  proxyDelegate.onEditorAttributeChanged((attribute: inputMethodEngine.EditorAttribute) => {
    console.info(`editorAttribute.inputPattern:  ${attribute.inputPattern}`);
  });
}
```

### offEditorAttributeChanged

offEditorAttributeChanged(callback?: Callback&lt;EditorAttribute&gt;): void

Unsubscribes from the **editorAttributeChanged** event. This API uses an asynchronous callback to return the result.

**Since:** 26.1.0

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | Callback&lt;[EditorAttribute](#editorattribute)&gt; | No | Callback for the **editorAttributeChanged** event that needs to be unsubscribed from. If omitted, all callbacks for this event are canceled. |

**Example**

```ts
import { Callback } from '@kit.BasicServicesKit';

let proxyDelegate: inputMethodEngine.ProxyKeyboardDelegate | null = inputMethodEngine.getProxyKeyboardDelegate();
let callback: Callback<inputMethodEngine.EditorAttribute> = (attribute: inputMethodEngine.EditorAttribute) => {
  console.info(`editorAttribute.inputPattern:  ${attribute.inputPattern}`);
};
if (proxyDelegate !== null) {
  proxyDelegate.offEditorAttributeChanged(callback);
  proxyDelegate.offEditorAttributeChanged();
}
```
