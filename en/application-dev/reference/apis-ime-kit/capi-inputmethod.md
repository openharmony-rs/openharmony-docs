# InputMethod
<!--Kit: IME Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @codexu62-->
<!--Designer: @zhaolinglan-->
<!--Tester: @murphy84-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=7e7226389f916a0b22ad1d85f38fc3430686aa8f translatedAt=2026-12-07T05:04:22.721Z pushedAt=2026-12-08T06:37:13.392Z nl=1 -->

## Overview

The **InputMethod** module provides C APIs for input method usage. These APIs are designed for invocation on the app side.

Function positioning: This module provides app developers with a complete set of C APIs for interactions between self‑drawn edit boxes and the input method service. Core capabilities include attaching to or detaching from the input method service, sending requests and notifications to the input method, receiving callback notifications from the input method, configuring edit box attributes, managing cursor and avoidance information, and even more.

Usage scenarios: It applies to NDK-based apps with self-drawn edit boxes that require interactions with the system input method service. The typical workflow is as follows: The app creates a **TextEditorProxy** and **AttachOptions**, attaches to the input method service via the controller, interacts with the input method through **InputMethodProxy** after successful attachment, and detaches via the controller when operations are complete.

Use effect: After attaching to the input method, the app can receive callback notifications from the input method, such as text insertion, deletion, and cursor movement, and can also proactively send requests to the input method, such as cursor updates, selection changes, and private commands. After detachment, all interaction channels are closed and related resources are released.

Lifecycle management: This module enforces strict pairing rules for create‑destroy and attach‑detach operations:

- Attach-detach pairing: **OH_InputMethodController_Attach** must be called in pair with **OH_InputMethodController_Detach**. Failing to detach results in input method resource leaks.
- Create-destroy pairing: All objects created by Create‑prefixed functions must be destroyed by their corresponding Destroy functions; otherwise, memory leaks will occur.
- Calling sequence: First create the dependent objects (**TextEditorProxy** and **AttachOptions**), then call [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach) to bind the input method. After successful binding, use **InputMethodProxy** for interaction. Finally, call [OH_InputMethodController_Detach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_detach) to unbind and destroy all created objects.

Thread safety: The APIs in this module are not thread-safe. It is recommended that you call them on the main thread. The execution thread for **TextEditorProxy** callbacks can be configured via **OH_TextEditorProxy_SetCallbackInMainThread**.

**Library**: libohinputmethod.so

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

## Module Architecture

This module consists of 10 header files, which are divided into four layers by responsibility:

- Control layer: **inputmethod_controller_capi.h**. The core entry of the module. It provides capabilities to attach to and detach from the input method service, serving as the start and end point for all interactions.
- Interaction layer: **inputmethod_text_editor_proxy_capi.h** and **inputmethod_inputmethod_proxy_capi.h**. Bidirectional interaction channels. **TextEditorProxy** is the callback registration channel for traffic from the input method to the app, through which the app receives notifications such as text insertion and deletion from the input method. **InputMethodProxy** is the request sending channel for traffic from the app to the input method, through which the app sends notifications such as cursor updates and selection changes to the input method.
- Configuration layer: **inputmethod_attach_options_capi.h**, **inputmethod_text_config_capi.h**, **inputmethod_cursor_info_capi.h**, and **inputmethod_text_avoid_info_capi.h**. Carrier objects for various configurations and information. They manage attachment options, edit box configurations, cursor position information, and avoidance information respectively.
- Data layer: **inputmethod_private_command_capi.h**, **inputmethod_types_capi.h**, and **inputmethod_preview_text_style_capi.h** — private command data, common type definitions (enumerations, error codes, and so on), and preview style objects.

Typical calling process:
1. Create a **TextEditorProxy** and register callbacks via **inputmethod_text_editor_proxy_capi.h**.
2. Create **AttachOptions** to configure attachment options via **inputmethod_attach_options_capi.h**.
3. Call [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach) via **inputmethod_controller_capi.h** to bind the input method and obtain **InputMethodProxy**.
4. Use **InputMethodProxy** to interact with the input method via **inputmethod_inputmethod_proxy_capi.h**.
5. Manage configuration information via **inputmethod_text_config_capi.h**, **inputmethod_cursor_info_capi.h**, and other related header files.
6. Call [OH_InputMethodController_Detach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_detach) via **inputmethod_controller_capi.h** to unbind.
7. Destroy all created objects.

## Files

| Name | Description |
| --- | --- |
| [inputmethod_controller_capi.h](capi-inputmethod-controller-capi-h.md) | Header file of the input method controller. It provides the core methods for binding ([OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach)) and unbinding ([OH_InputMethodController_Detach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_detach)) the input method service, and serves as the entry and endpoint of the interaction between the application and the input method service. [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach) must be called after **TextEditorProxy** and **AttachOptions** are created, and [OH_InputMethodController_Detach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_detach) must be called to release resources when the input method is no longer used. [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach)/[OH_InputMethodController_Detach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_detach) must be used in pairs. |
| [inputmethod_text_editor_proxy_capi.h](capi-inputmethod-text-editor-proxy-capi-h.md) | Header file for the text editor proxy, providing methods for creating or destroying **TextEditorProxy** instances and registering or obtaining callbacks. **TextEditorProxy** is the callback channel through which the app receives notifications and requests from the input method. Before attachment, the app must create **TextEditorProxy** and register the necessary callbacks (such as **InsertText** and **DeleteForward**). After attachment, the input method interacts with the app through these callbacks. The lifecycle is managed by you, and **Create** and **Destroy** must be called in pairs. |
| [inputmethod_inputmethod_proxy_capi.h](capi-inputmethod-inputmethod-proxy-capi-h.md) | Header file of the input method proxy. It provides methods for the application to actively send requests and notifications to the input method service, including showing/hiding the keyboard, notifying selection changes, notifying cursor updates, notifying configuration changes, and sending private commands, etc. The **InputMethodProxy** instance is returned by **OH_InputMethodController_Attach** and cannot be created independently. It remains valid until [OH_InputMethodController_Detach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_detach) is called. |
| [inputmethod_attach_options_capi.h](capi-inputmethod-attach-options-capi-h.md) | Header file of the input method binding options. It provides methods for creating and destroying an **AttachOptions** instance and for reading and writing its properties. **AttachOptions** is used to configure the behavior parameters when binding the input method, such as whether to show the keyboard (**showKeyboard**) and the reason for requesting the keyboard (**requestKeyboardReason**). It is a required parameter when calling [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach). **Create**/**Destroy** must be used in pairs. |
| [inputmethod_text_config_capi.h](capi-inputmethod-text-config-capi-h.md) | Header file for input box configuration information, providing creation, destruction and property read/write methods for the **TextConfig** instance. **TextConfig** carries the complete configuration information of the input box, including the input type, Enter key type, cursor information, avoidance information, selection range, window ID, and placeholder text. It is returned to the input method in the **GetTextConfig** callback of **TextEditorProxy**. **Create** and **Destroy** must be called in pairs. |
| [inputmethod_cursor_info_capi.h](capi-inputmethod-cursor-info-capi-h.md) | Header file for cursor information, providing creation, destruction and property read/write methods for the **CursorInfo** instance. **CursorInfo** describes the position and size of the cursor on the physical screen. The coordinates must be absolute coordinates on the physical screen (in px), and are used by the input method to locate the cursor area for precise input and cursor following. The cursor information can be passed to the input method through **TextConfig** or proactively reported to the input method through **NotifyCursorUpdate**. **Create** and **Destroy** must be called in pairs. |
| [inputmethod_text_avoid_info_capi.h](capi-inputmethod-text-avoid-info-capi-h.md) | Header file for input box avoidance information, providing creation, destruction and property read/write methods for the **TextAvoidInfo** instance. **TextAvoidInfo** describes the area that needs to be avoided when the keyboard is raised (**positionY** and **height**), and is used by the app to inform the input method of the current avoidance area information in **TextConfig**. **Create** and **Destroy** must be called in pairs. |
| [inputmethod_private_command_capi.h](capi-inputmethod-private-command-capi-h.md) | Header file for private commands, providing creation, destruction and property read/write methods for the **PrivateCommand** instance. **PrivateCommand** is used to transfer custom private data between the app and the input method. It supports three value types: string, Boolean, and int32. It is sent through **SendPrivateCommand** or received in the **ReceivePrivateCommand** callback. The total command size is limited to 32 KB, and the array can contain up to 5 elements. **Create** and **Destroy** must be called in pairs. |
| [inputmethod_types_capi.h](capi-inputmethod-types-capi-h.md) | Header file of the common type definitions of the input method. It provides the definitions of all enumerations and error codes in the module, including **UnderlineStyle**, **KeyboardStatus**, **EnterKeyType**, **Direction**, **ExtendAction**, **TextInputType**, **CommandValueType**, **RequestKeyboardReason**, and **ErrorCode**. This header file contains no callable functions and is referenced by other header files only as type definitions. |
| [inputmethod_preview_text_style_capi.h](capi-inputmethod-preview-text-style-capi-h.md) | Creation and destruction of the preview style object, access to its line style and color, and query of whether the color is explicitly set. It is used together with the style callback of **TextEditorProxy**. |
