# Implementing an In-App Custom Keyboard
<!--Kit: IME Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @codexu62-->
<!--Designer: @zhaolinglan-->
<!--Tester: @murphy84-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=6412bfd45514f89d7264e3e025d7ac71ccf7eb77 translatedAt=2026-12-03T06:51:23.933Z nl=1 -->

## When to Use

Since API version 26.1.0, regular stage model applications can call [registerInAppProxyIme](../reference/apis-ime-kit/js-apis-inputmethodengine.md#inputmethodengineregisterinappproxyime) to register an in-app proxy input method. The application renders keyboard components in its own UI. After an editor box is bound to the proxy, the application obtains a text client through a callback and inserts the content corresponding to key presses into the editor box. The proxy applies to editor boxes in the same process with matching input types.

This capability is suitable for applications that need to provide their own input UI, such as secure input (banking password keyboards), game input (custom game controllers), and domain-specific input (formula editors and symbol panels).

To provide an input method that other applications can use, see [Implementing an Input Method Application](inputmethod-application-guide.md).

## Constraints

- The device must support the `SystemCapability.MiscServices.InputMethodFramework` system capability.
- In-app proxy input methods are available only to regular stage model applications. An input method extension cannot register an in-app proxy or obtain proxy-related objects. Otherwise, error code [12800028](../reference/apis-ime-kit/errorcode-inputmethod-framework.md#12800028-input-method-extension-not-allowed-to-call-this-api) is returned.

## How to Develop

First subscribe to the required callbacks through [ProxyInputMethodAbility](../reference/apis-ime-kit/js-apis-inputmethodengine.md#proxyinputmethodability) and [ProxyKeyboardDelegate](../reference/apis-ime-kit/js-apis-inputmethodengine.md#proxykeyboarddelegate). Then call [registerInAppProxyIme](../reference/apis-ime-kit/js-apis-inputmethodengine.md#inputmethodengineregisterinappproxyime) to register the proxy when the application gains focus. For registration options, see [RegisterOptions](../reference/apis-ime-kit/js-apis-inputmethodengine.md#registeroptions). An editor box may trigger binding immediately after registration, so complete the subscriptions first.

You are advised to register the proxy when the application starts for the first time and a window focus event is received, and unregister it when the application exits. If you register the proxy each time the page gains focus and unregister it when the page loses focus, registration may occur after the editor box is bound. As a result, the system keyboard may appear before switching to the custom keyboard.

When the `onInputStart` callback is received, use the text client and keyboard controller provided by that callback. When a passive unregistration notification is received, clear the local session references. If the application currently has focus and still needs the proxy, re-register it immediately. Otherwise, register it when the application regains focus.

While the custom keyboard is in use, explicitly calling [unregisterInAppProxyIme](../reference/apis-ime-kit/js-apis-inputmethodengine.md#inputmethodengineunregisterinappproxyime) unbinds the custom keyboard from the editor box. If the editor box still needs an input method, the system keyboard is displayed.

Create a regular stage model project using the Empty Ability template in DevEco Studio. Then create a session management class, render the keyboard page, and configure page routing.

The project directory structure is as follows:

```text
entry/src/main/
├── ets
│   ├── entryability
│   │   └── EntryAbility.ets                # Application entry point; loads the keyboard page.
│   ├── keyboard
│   │   └── InAppKeyboardSession.ets        # Proxy input method session management: callback subscriptions, proxy registration/unregistration, editing sessions, and cleanup on exit.
│   └── pages
│       └── Index.ets                       # Keyboard page: listens for window focus, renders keyboard components, and handles input.
├── module.json5                             # Module configuration file.
└── resources/base
    ├── element
    │   ├── color.json                      # Color resources.
    │   └── string.json                     # Page string resources.
    └── profile
        └── main_pages.json                 # Page routing configuration.
```

`EntryAbility.ets` is the application entry point. Load `pages/Index` in `onWindowStageCreate`; no additional logic is required.

### Creating the Session Management Class

Create `InAppKeyboardSession.ets` to manage proxy input method subscriptions, registration, callback handling, and cleanup.

Subscribe to callbacks before calling [registerInAppProxyIme](../reference/apis-ime-kit/js-apis-inputmethodengine.md#inputmethodengineregisterinappproxyime) to register the proxy. An editor box may bind immediately after registration. Without prior subscriptions, you may miss callbacks for binding, keyboard display, or cursor changes, causing text operations to fail or preventing the custom keyboard from appearing.

This example uses `PATTERN_TEXT` to proxy only regular text editor boxes.

- Call [getProxyInputMethodAbility](../reference/apis-ime-kit/js-apis-inputmethodengine.md#inputmethodenginegetproxyinputmethodability) and [getProxyKeyboardDelegate](../reference/apis-ime-kit/js-apis-inputmethodengine.md#inputmethodenginegetproxykeyboarddelegate) to obtain instances, and check whether they are `null`.
- Subscribe to callbacks of [ProxyInputMethodAbility](../reference/apis-ime-kit/js-apis-inputmethodengine.md#proxyinputmethodability) and [ProxyKeyboardDelegate](../reference/apis-ime-kit/js-apis-inputmethodengine.md#proxykeyboarddelegate) before registering the proxy. In the `onInputStart` callback, save references to the [ProxyTextInputClient](../reference/apis-ime-kit/js-apis-inputmethodengine.md#proxytextinputclient) and [ProxyKeyboardController](../reference/apis-ime-kit/js-apis-inputmethodengine.md#proxykeyboardcontroller) instances.
- Provide the `register`, `unregister`, and `dispose` methods. The `register` method calls [registerInAppProxyIme](../reference/apis-ime-kit/js-apis-inputmethodengine.md#inputmethodengineregisterinappproxyime) to register the proxy. The `unregister` method unregisters only the proxy for manual deactivation and retains subscriptions. The `dispose` method unregisters the proxy and unsubscribes from all callbacks when the application exits.
- When the `onUnregister` passive unregistration notification is received, set the `ProxyTextInputClient` and `ProxyKeyboardController` instances to `null` to avoid using invalid instances. If the application currently has focus and still needs the proxy, re-register it immediately. Otherwise, register it when the application regains focus.

<!-- @[manage_agent_sessions](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/InAppCustomKeyboard/entry/src/main/ets/keyboard/InAppKeyboardSession.ets) -->

```ts
import { inputMethodEngine } from '@kit.IMEKit';
import type { KeyEvent } from '@kit.InputKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN: number = 0xF811;
const TAG: string = '[Sample_InAppCustomKeyboard]';

export class InAppKeyboardSession {
  // Save the proxy objects and the most recently bound editing session. Instances are null until obtained.
  private ability: inputMethodEngine.ProxyInputMethodAbility | null = null;
  private delegate: inputMethodEngine.ProxyKeyboardDelegate | null = null;
  private client: inputMethodEngine.ProxyTextInputClient | null = null;
  private controller: inputMethodEngine.ProxyKeyboardController | null = null;
  private active: boolean = true;
  private registered: boolean = false;
  private registering: boolean = false;
  private disposed: boolean = false;
  private generation: number = 0;
  private updateVisible: (visible: boolean) => void;

  constructor(updateVisible: (visible: boolean) => void) {
    this.updateVisible = updateVisible;
  }

  // Update the client and controller when an editor box is bound. Use the latest instances for subsequent operations.
  private handleInputStart: inputMethodEngine.ProxyInputStartCallback =
    (client: inputMethodEngine.ProxyTextInputClient, controller: inputMethodEngine.ProxyKeyboardController) => {
    if (this.active) {
      this.client = client;
      this.controller = controller;
    }
  };
  private handleShow: () => void = () => {
    if (this.active) { this.updateVisible(true); }
  };
  private handleHide: () => void = () => {
    if (this.active) { this.updateVisible(false); }
  };
  // Clear invalid instances after passive unregistration and attempt to re-register when the application has focus.
  private handleUnregister: () => void = () => {
    this.client = null;
    this.controller = null;
    this.registered = false;
    if (this.active) {
      this.updateVisible(false);
      // Registration fails without focus. The page retries registration on the window focus event.
      this.register().catch((error: BusinessError) => {
        hilog.error(DOMAIN, TAG, 'Re-registration after passive unregister failed. Code: %{public}d, message: %{public}s',
          error.code, error.message);
      });
    }
  };
  // Return false to pass the physical key event to the editor box for further processing.
  private handleKeyEvent: inputMethodEngine.InputKeyEventCallback = (event: KeyEvent) => {
    return false;
  };

  /**
   * Allow the current page to register a proxy input method and perform text operations.
   * Increment the generation counter to identify stale registration results after registration completes.
   */
  activate(): void {
    this.generation++;
    this.active = true;
  }

  /**
   * Register the in-app proxy input method. Subscribe to input method callbacks before calling registerInAppProxyIme.
   * Use the registering flag to prevent duplicate registration.
   * Compare the generation counter after registration completes to check whether the result still belongs to the current session.
   * @returns A Promise with no result. BusinessError can be caught if registration fails.
   */
  async register(): Promise<void> {
    if (!this.active || this.registering || this.registered) { return; }
    this.registering = true;
    const generation: number = this.generation;
    try {
      // Obtain objects and subscribe to callbacks before registering the proxy to avoid missing immediate binding events.
      if (this.ability === null) {
        const ability: inputMethodEngine.ProxyInputMethodAbility | null =
          inputMethodEngine.getProxyInputMethodAbility();
        if (ability === null) {
          throw new Error('ProxyInputMethodAbility is unavailable.');
        }
        this.ability = ability;
        ability.onInputStart(this.handleInputStart);
        ability.onKeyboardShow(this.handleShow);
        ability.onKeyboardHide(this.handleHide);
        ability.onUnregister(this.handleUnregister);
      }
      if (this.delegate === null) {
        const delegate: inputMethodEngine.ProxyKeyboardDelegate | null = inputMethodEngine.getProxyKeyboardDelegate();
        if (delegate === null) {
          throw new Error('ProxyKeyboardDelegate is unavailable.');
        }
        this.delegate = delegate;
        delegate.onKeyEvent(this.handleKeyEvent);
      }
      // Enable the custom keyboard only for regular text editor boxes.
      await inputMethodEngine.registerInAppProxyIme({
        inputPatternTypes: [inputMethodEngine.PATTERN_TEXT]
      });
      this.registered = true;
      // If the page has been left when registration completes, unregister immediately to avoid leaving the proxy registered.
      if (!this.active || generation !== this.generation) {
        await inputMethodEngine.unregisterInAppProxyIme();
        this.registered = false;
      }
    } catch (error) {
      const err: BusinessError = error as BusinessError;
      hilog.error(DOMAIN, TAG, 'Code: %{public}d, message: %{public}s', err.code, err.message);
      return Promise.reject<void>(err);
    } finally {
      this.registering = false;
    }
  }

  /**
   * Insert text at the cursor position in the current editor box through the proxy text client.
   * @param text - Text to insert.
   * @returns A Promise with no result.
   */
  async insert(text: string): Promise<void> {
    const client: inputMethodEngine.ProxyTextInputClient | null = this.client;
    if (!this.active || client === null) { return; }
    try {
      await client.insertText(text);
    } catch (error) {
      const err: BusinessError = error as BusinessError;
      hilog.error(DOMAIN, TAG, 'Code: %{public}d, message: %{public}s', err.code, err.message);
    }
  }

  /**
   * Delete one character before the cursor through the proxy text client to implement backspace.
   * @returns A Promise with no result.
   */
  async deleteBeforeCursor(): Promise<void> {
    const client: inputMethodEngine.ProxyTextInputClient | null = this.client;
    if (!this.active || client === null) { return; }
    try {
      await client.deleteForward(1);
    } catch (error) {
      const err: BusinessError = error as BusinessError;
      hilog.error(DOMAIN, TAG, 'Code: %{public}d, message: %{public}s', err.code, err.message);
    }
  }

  /**
   * Hide the custom keyboard, then notify the framework and editor box through hideSelf.
   * @returns A Promise with no result.
   */
  async hide(): Promise<void> {
    const controller: inputMethodEngine.ProxyKeyboardController | null = this.controller;
    if (!this.active || controller === null) { return; }
    this.updateVisible(false);
    try {
      await controller.hideSelf();
    } catch (error) {
      const err: BusinessError = error as BusinessError;
      hilog.error(DOMAIN, TAG, 'Code: %{public}d, message: %{public}s', err.code, err.message);
    }
  }

  /**
   * Unregister the in-app proxy input method and clear references to the text client and keyboard controller.
   * @returns A Promise with no result. BusinessError can be caught if unregistration fails.
   */
  async unregister(): Promise<void> {
    if (!this.registered) { return; }
    this.registered = false;
    this.client = null;
    this.controller = null;
    try {
      await inputMethodEngine.unregisterInAppProxyIme();
    } catch (error) {
      const err: BusinessError = error as BusinessError;
      hilog.error(DOMAIN, TAG, 'Code: %{public}d, message: %{public}s', err.code, err.message);
      return Promise.reject<void>(err);
    }
  }

  /**
   * Dispose of the session: unregister the proxy, unsubscribe from all input method callbacks, and clear references.
   * Use the disposed flag to prevent repeated disposal.
   * @returns A Promise with no result.
   */
  async dispose(): Promise<void> {
    if (this.disposed) { return; }
    this.disposed = true;
    this.active = false;
    this.generation++;
    this.registered = false;
    this.client = null;
    this.controller = null;
    try {
      await inputMethodEngine.unregisterInAppProxyIme();
    } catch (error) {
      const err: BusinessError = error as BusinessError;
      hilog.error(DOMAIN, TAG, 'Code: %{public}d, message: %{public}s', err.code, err.message);
    } finally {
      const ability: inputMethodEngine.ProxyInputMethodAbility | null = this.ability;
      const delegate: inputMethodEngine.ProxyKeyboardDelegate | null = this.delegate;
      try {
        if (ability !== null) {
          ability.offInputStart(this.handleInputStart);
          ability.offKeyboardShow(this.handleShow);
          ability.offKeyboardHide(this.handleHide);
          ability.offUnregister(this.handleUnregister);
        }
        if (delegate !== null) {
          delegate.offKeyEvent(this.handleKeyEvent);
        }
      } catch (error) {
        const err: BusinessError = error as BusinessError;
        hilog.error(DOMAIN, TAG, 'Failed to remove proxy listeners. Code: %{public}d, message: %{public}s',
          err.code, err.message);
      }
      this.ability = null;
      this.delegate = null;
      this.updateVisible(false);
      hilog.info(DOMAIN, TAG, '%{public}s', 'InAppKeyboardSample: disposed');
    }
  }
}
```

### Rendering the Keyboard Page

Create `Index.ets` to render keyboard components on the application page and handle user input.

The page needs to perform the following operations.

1. When the page is displayed, call the `register` method of `session` to register the proxy, and listen for window focus events (`WindowEventType.WINDOW_ACTIVE`) to handle subsequent focus changes. When the application exits (`aboutToDisappear`) or the page is explicitly closed, call `dispose` to unregister the proxy and perform cleanup.
2. Show the keyboard components when the `onKeyboardShow` callback is received, and hide them when the `onKeyboardHide` callback is received.
3. Make the keyboard components non-focusable to prevent clicks from causing the editor box to lose focus and unbind from the proxy.
4. Call methods such as `insertText` and `deleteForward` of [ProxyTextInputClient](../reference/apis-ime-kit/js-apis-inputmethodengine.md#proxytextinputclient) to manipulate text in the editor box. Handle exceptions for all asynchronous calls.
5. When the user taps the hide button, hide the keyboard components first, and then call [hideSelf](../reference/apis-ime-kit/js-apis-inputmethodengine.md#hideself) to notify the framework and editor box.

<!-- @[draw_keyboard](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/InAppCustomKeyboard/entry/src/main/ets/pages/Index.ets) -->

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { common } from '@kit.AbilityKit';
import { window } from '@kit.ArkUI';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { InAppKeyboardSession } from '../keyboard/InAppKeyboardSession';

const DOMAIN: number = 0xF811;
const TAG: string = '[Sample_InAppCustomKeyboard]';

@Entry
@Component
struct Index {
  @State private text: string = '';
  @State private keyboardVisible: boolean = false;
  private session: InAppKeyboardSession = new InAppKeyboardSession((visible: boolean) => {
    this.keyboardVisible = visible;
  });
  private windowListenerSet: boolean = false;

  private logError(error: BusinessError): void {
    hilog.error(DOMAIN, TAG, 'Code: %{public}d, message: %{public}s', error.code, error.message);
  }

  aboutToAppear(): void {
    this.session.activate();
  }

  // Attempt registration when the page is first displayed, and retry when the window subsequently gains focus.
  onPageShow(): void {
    this.session.register().catch((error: BusinessError) => { this.logError(error); });
    if (this.windowListenerSet) { return; }
    this.windowListenerSet = true;
    const context = this.getUIContext().getHostContext() as common.UIAbilityContext;
    window.getLastWindow(context).then((win) => {
      win.on('windowEvent', (data) => {
        if (data === window.WindowEventType.WINDOW_ACTIVE) {
          this.session.register().catch((error: BusinessError) => { this.logError(error); });
        }
      });
    }).catch((error: BusinessError) => { this.logError(error); });
  }

  // Dispose of the proxy input method session when leaving the page.
  aboutToDisappear(): void {
    this.session.dispose().catch((error: BusinessError) => { this.logError(error); });
  }

  private async closePage(): Promise<void> {
    try {
      const context = this.getUIContext().getHostContext() as common.UIAbilityContext | undefined;
      if (context === undefined) {
        return;
      }
      // When closing explicitly, wait for unregistration and listener cleanup before destroying the page.
      await this.session.dispose();
      await context.terminateSelf();
    } catch (error) {
      this.logError(error as BusinessError);
    }
  }

  @Builder
  private characterKey(value: string) {
    Button(value, { type: ButtonType.Normal })
      .layoutWeight(1)
      .height(44)
      .borderRadius(8)
      .backgroundColor('#FFFFFF')
      .fontColor('#182431')
      .fontSize(20)
      // Keep keys non-focusable to maintain the binding between the editor box and the proxy input method.
      .focusable(false)
      .onClick(() => {
        this.session.insert(value).catch((error: BusinessError) => { this.logError(error); });
      })
  }

  build() {
    Column() {
      Column({ space: 20 }) {
        Row({ space: 12 }) {
          Text($r('app.string.title'))
            .fontSize(24)
            .fontWeight(FontWeight.Bold)
            .fontColor('#182431')
            .layoutWeight(1)
          Button($r('app.string.close_sample'), { type: ButtonType.Normal })
            .height(36)
            .fontSize(14)
            .fontColor('#526071')
            .backgroundColor(Color.Transparent)
            .onClick(() => { this.closePage(); })
        }.width('100%')

        Column({ space: 12 }) {
          Text($r('app.string.text_content'))
            .fontSize(16)
            .fontWeight(FontWeight.Medium)
            .fontColor('#182431')
            .width('100%')
          // After proxy registration, tapping the editor box triggers binding and keyboard show callbacks from the framework.
          TextInput({ text: this.text, placeholder: $r('app.string.input_placeholder') })
            .height(56)
            .fontSize(18)
            .fontColor('#182431')
            .backgroundColor('#F2F4F7')
            .borderRadius(8)
            .type(InputType.Normal)
            .onChange((value: string) => { this.text = value; })
        }
        .width('100%')
        .padding(16)
        .borderRadius(16)
        .backgroundColor('#FFFFFF')

        Row({ space: 12 }) {
          Button($r('app.string.enable_keyboard'), { type: ButtonType.Normal })
            .layoutWeight(1)
            .height(44)
            .borderRadius(12)
            .fontSize(16)
            .backgroundColor('#0A59F7')
            .onClick(() => {
              this.session.register().catch((error: BusinessError) => { this.logError(error); });
            })
          Button($r('app.string.disable_keyboard'), { type: ButtonType.Normal })
            .layoutWeight(1)
            .height(44)
            .borderRadius(12)
            .fontSize(16)
            .fontColor('#0A59F7')
            .backgroundColor('#E8EFFD')
            .onClick(() => {
              this.session.unregister().catch((error: BusinessError) => { this.logError(error); });
            })
        }.width('100%')
        Text($r('app.string.description'))
          .fontSize(14)
          .fontColor('#657080')
          .width('100%')
      }
      .width('100%')
      .padding({ left: 24, right: 24, top: 20 })

      Blank().layoutWeight(1)

      if (this.keyboardVisible) {
        Column({ space: 8 }) {
          Row() {
            Text($r('app.string.custom_keyboard'))
              .fontSize(14)
              .fontColor('#526071')
            Blank()
            Button($r('app.string.collapse'), { type: ButtonType.Normal })
              .height(32)
              .fontSize(14)
              .fontColor('#0A59F7')
              .backgroundColor(Color.Transparent)
              .focusable(false)
              .onClick(() => {
                this.session.hide().catch((error: BusinessError) => { this.logError(error); });
              })
          }.width('100%')
          Row({ space: 8 }) {
            this.characterKey('1')
            this.characterKey('2')
            this.characterKey('3')
          }.width('100%')
          Row({ space: 8 }) {
            this.characterKey('4')
            this.characterKey('5')
            this.characterKey('6')
          }.width('100%')
          Row({ space: 8 }) {
            this.characterKey('7')
            this.characterKey('8')
            this.characterKey('9')
          }.width('100%')
          Row({ space: 8 }) {
            this.characterKey('A')
            this.characterKey('0')
            Button($r('app.string.delete'), { type: ButtonType.Normal })
              .layoutWeight(1)
              .height(44)
              .borderRadius(8)
              .fontSize(16)
              .fontColor('#182431')
              .backgroundColor('#D8DFE9')
              .focusable(false)
              .onClick(() => {
                this.session.deleteBeforeCursor().catch((error: BusinessError) => { this.logError(error); });
              })
          }.width('100%')
        }
        .width('100%')
        .padding({ left: 16, right: 16, top: 8, bottom: 16 })
        .borderRadius({ topLeft: 16, topRight: 16 })
        .backgroundColor('#E8ECF2')
      }
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#F7F8FA')
  }
}
```

### Configuring String Resources

`Index.ets` references string resources through `$r`. Add the following 10 resource entries to the `string` array in `entry/src/main/resources/base/element/string.json`.

```json
{
  "string": [
    {
      "name": "title",
      "value": "In-App Custom Keyboard"
    },
    {
      "name": "close_sample",
      "value": "Close Sample"
    },
    {
      "name": "text_content",
      "value": "Text Content"
    },
    {
      "name": "input_placeholder",
      "value": "Tap here to enter text"
    },
    {
      "name": "enable_keyboard",
      "value": "Enable Keyboard"
    },
    {
      "name": "disable_keyboard",
      "value": "Disable Keyboard"
    },
    {
      "name": "description",
      "value": "The proxy is registered automatically when the application gains focus. Tap the input box to enter text. After disabling the keyboard, you can use the system input method."
    },
    {
      "name": "custom_keyboard",
      "value": "Custom Keyboard"
    },
    {
      "name": "collapse",
      "value": "Collapse"
    },
    {
      "name": "delete",
      "value": "Delete"
    }
  ]
}
```

### Configuring Page Routing

Configure the keyboard page under `ets/pages/` in `resources/base/profile/main_pages.json`.

```json
{
  "src": [
    "pages/Index"
  ]
}
```

## Sample Result

![In-app custom keyboard sample result](figures/in-app-custom-keyboard.png)

<!--no_check-->
