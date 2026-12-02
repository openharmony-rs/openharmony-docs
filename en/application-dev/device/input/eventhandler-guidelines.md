# Final-Stage Event Interception and Redispatch (C/C++)

<!--Kit: Input Kit-->
<!--Subsystem: MultimodalInput-->
<!--Owner: @zhaoxueyuan-->
<!--Designer: @hanruofei-->
<!--Tester: @Lyuxin-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=562f601785c474e2e6ce40b5ccff8b4317d1cc35 translatedAt=2026-11-30T10:46:51.814Z nl=1 -->

## Overview

Since API version 26.1.0, the multimodal input subsystem supports final-stage event interception and redispatch for applications. After an application creates and enables an input event handler, the system synchronously invokes its registered event processing function before input events reach the target application. In the callback, the application can read each event and decide whether to intercept it (prevent delivery to the target application) or redispatch it (continue delivery to the target application). This capability can assist user operations in scenarios such as:

- Agent applications: automate device operations and intercept user operations based on rules to prevent accidental touches.
- Enterprise management applications: detect user operations and intercept risky operations based on rules.

## Available APIs

The following table lists the APIs for final-stage event interception and redispatch. For details, see [oh_input_manager.h](../../reference/apis-input-kit/capi-oh-input-manager-h.md).

| Name | Description |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| Input_Result OH_Input_EventHandler_Create(OH_Input_EventTypeMask mask, OH_Input_EventHandler_OnEventFunc onEventFunc, OH_Input_EventHandler_OnDisabledFunc onDisabledFunc, OH_Input_EventHandler** handler) | Creates an input event handler. |
| Input_Result OH_Input_EventHandler_Enable(OH_Input_EventHandler* handler, bool enable) | Enables or disables an input event handler. |
| Input_Result OH_Input_EventHandler_IsEnabled(const OH_Input_EventHandler* handler, bool* enabled) | Checks whether the handler is enabled. |
| Input_Result OH_Input_EventHandler_GetMask(const OH_Input_EventHandler* handler, OH_Input_EventTypeMask* mask) | Queries the event type mask of an input event handler. |
| void OH_Input_EventHandler_Destroy(OH_Input_EventHandler* handler) | Destroys the input event handler and releases resources. |
| Input_Result OH_Input_Event_GetType(const OH_Input_Event* event, OH_Input_EventType* type) | Obtains the type of an input event. |
| Input_Result OH_Input_Event_AsKeyEvent(const OH_Input_Event* event, const Input_KeyEvent** keyEvent) | Obtains a read-only key event view from an input event. |
| Input_Result OH_Input_Event_AsMouseEvent(const OH_Input_Event* event, const Input_MouseEvent** mouseEvent) | Obtains a read-only mouse event view from an input event. |
| Input_Result OH_Input_Event_AsTouchEvent(const OH_Input_Event* event, const Input_TouchEvent** touchEvent) | Obtains a read-only touch event view from an input event. |
| Input_Result OH_Input_Event_AsAxisEvent(const OH_Input_Event* event, const Input_AxisEvent** axisEvent) | Obtains a read-only axis event view from an input event. |

## Constraints

1. Only PCs and 2-in-1 devices are supported.
2. Only one handler can be enabled per process. If a handler is already enabled in the process, another attempt to enable a handler returns `INPUT_REPEAT_HANDLER`.
3. Event callbacks are synchronous. Return the original event (non-NULL) to redispatch it, or return NULL to intercept it. Do not perform time-consuming operations, such as synchronous I/O or lengthy calculations, in the callback. Otherwise, the system disables the handler after a timeout and notifies the application through `onDisabledFunc`. Default event dispatch then resumes.
4. In the current version, `OH_Input_Event` objects are read-only. APIs such as `OH_Input_Event_AsKeyEvent` return read-only views borrowed from `event`, valid only during the current callback. Do not retain or use these views outside the callback, modify them using `Set*` APIs, or destroy them using `Destroy` APIs.

## How to Develop

### Linking Dynamic Libraries

Before calling the APIs for final-stage event interception and redispatch, link the required dynamic library by adding the following configuration to `CMakeLists.txt`:

```txt
target_link_libraries(entry PUBLIC libohinput.so)
```

### Requesting Required Permissions

Declare the required permission in `module.json5`. For details, see [Declaring Permissions](../../security/AccessToken/declare-permissions.md).

`ohos.permission.HOOK_INPUT_EVENT` (permission level: `system_basic`) allows an application to intercept input events. The `reason` and `usedScene` fields are mandatory for this permission. It cannot be requested through a user authorization dialog. After the application passes the app market review, guide users to grant the permission manually under **Settings** > **Privacy** > **Permission Manager**.

```json
"requestPermissions": [
    {
        "name": "ohos.permission.HOOK_INPUT_EVENT",
        "reason": "$string:hook_input_event_permission_reason",
        "usedScene": {
            "abilities": [
                "EntryAbility"
            ],
            "when": "inuse"
        }
    }
]
```

### Creating and Enabling an Input Event Handler

When creating a handler, use an event type mask to specify the event types to observe. Any combination of key, mouse, touch, and axis events is supported. Register both the event callback and the disabling callback.

<!-- @[event_handler_create](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputKit/NDKInputEventHook/entry/src/main/cpp/napi_init.cpp) -->

``` C++
// For the complete event callback implementation, see Processing Input Events.
const OH_Input_Event* OnEvent(OH_Input_EventHandler* handler, const OH_Input_Event* event);

// Define a callback for handler disabling, for example, when the system disables it because event processing times out.
void OnDisabled(OH_Input_EventHandler* handler)
{
    // The handler is disabled and default input event dispatch resumes. Call OH_Input_EventHandler_Enable again to re-enable processing if needed.
    // ...
}

static napi_value CreateAndEnableHandler(napi_env env, napi_callback_info info)
{
    // Observe all four event types. Combine the masks as needed.
    OH_Input_EventTypeMask mask = OH_INPUT_EVENT_TYPE_MASK_KEY | OH_INPUT_EVENT_TYPE_MASK_MOUSE |
        OH_INPUT_EVENT_TYPE_MASK_TOUCH | OH_INPUT_EVENT_TYPE_MASK_AXIS;
    OH_Input_EventHandler* handler = nullptr;
    Input_Result ret = OH_Input_EventHandler_Create(mask, OnEvent, OnDisabled, &handler);
    // ...

    // Enable the handler to start receiving input events.
    ret = OH_Input_EventHandler_Enable(handler, true);
    // ...

    // Check whether the handler is enabled.
    bool enabled = false;
    ret = OH_Input_EventHandler_IsEnabled(handler, &enabled);
    // ...

    // Query the event type mask of the handler.
    OH_Input_EventTypeMask maskOfHandler = 0;
    ret = OH_Input_EventHandler_GetMask(handler, &maskOfHandler);
    // ...
    // ...
}
```

### Processing Input Events

In the event callback, call `OH_Input_Event_GetType` to obtain the event type, convert the event to the corresponding event view to read its fields, and then decide whether to intercept or redispatch it based on your service logic. When handling multiple event types, place the processing logic for each type in a separate function to keep the callback short.

<!-- @[event_handler_process](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputKit/NDKInputEventHook/entry/src/main/cpp/napi_init.cpp) -->

``` C++
// Process a key event: convert it to an Input_KeyEvent view and read its fields. Return true to intercept or false to redispatch.
static bool HandleKeyEvent(const OH_Input_Event* event)
{
    const Input_KeyEvent* keyEvent = nullptr;
    if (OH_Input_Event_AsKeyEvent(event, &keyEvent) == INPUT_SUCCESS && keyEvent != nullptr) {
        int32_t action = OH_Input_GetKeyEventAction(keyEvent);
        int32_t keyCode = OH_Input_GetKeyEventKeyCode(keyEvent);
        int64_t actionTime = OH_Input_GetKeyEventActionTime(keyEvent);
        // ...
        // Apply service rules, for example, intercept a specific key-down event and redispatch the others.
        if (action == KEY_ACTION_DOWN && keyCode == KEYCODE_1) {
            return true; // Intercept this event.
        }
    }
    return false;
}

// Process a mouse event: convert it to an Input_MouseEvent view and read its fields. Return true to intercept or false to redispatch.
static bool HandleMouseEvent(const OH_Input_Event* event)
{
    const Input_MouseEvent* mouseEvent = nullptr;
    if (OH_Input_Event_AsMouseEvent(event, &mouseEvent) == INPUT_SUCCESS && mouseEvent != nullptr) {
        int32_t action = OH_Input_GetMouseEventAction(mouseEvent);
        int32_t displayX = OH_Input_GetMouseEventDisplayX(mouseEvent);
        int32_t displayY = OH_Input_GetMouseEventDisplayY(mouseEvent);
        int32_t button = OH_Input_GetMouseEventButton(mouseEvent);
        int64_t actionTime = OH_Input_GetMouseEventActionTime(mouseEvent);
        // ...
        // ...
    }
    return false;
}

// Process a touch event: convert it to an Input_TouchEvent view and read its fields. Return true to intercept or false to redispatch.
static bool HandleTouchEvent(const OH_Input_Event* event)
{
    const Input_TouchEvent* touchEvent = nullptr;
    if (OH_Input_Event_AsTouchEvent(event, &touchEvent) == INPUT_SUCCESS && touchEvent != nullptr) {
        int32_t action = OH_Input_GetTouchEventAction(touchEvent);
        int32_t fingerId = OH_Input_GetTouchEventFingerId(touchEvent);
        int32_t displayX = OH_Input_GetTouchEventDisplayX(touchEvent);
        int32_t displayY = OH_Input_GetTouchEventDisplayY(touchEvent);
        int64_t actionTime = OH_Input_GetTouchEventActionTime(touchEvent);
        // ...
        // ...
    }
    return false;
}

// Process an axis event: convert it to an Input_AxisEvent view and read its fields. Return true to intercept or false to redispatch.
static bool HandleAxisEvent(const OH_Input_Event* event)
{
    const Input_AxisEvent* axisEvent = nullptr;
    if (OH_Input_Event_AsAxisEvent(event, &axisEvent) == INPUT_SUCCESS && axisEvent != nullptr) {
        InputEvent_AxisAction action = AXIS_ACTION_CANCEL;
        InputEvent_AxisEventType axisEventType = AXIS_EVENT_TYPE_SCROLL;
        InputEvent_SourceType sourceType = SOURCE_TYPE_MOUSE;
        OH_Input_GetAxisEventAction(axisEvent, &action);
        OH_Input_GetAxisEventType(axisEvent, &axisEventType);
        OH_Input_GetAxisEventSourceType(axisEvent, &sourceType);
        if (axisEventType == AXIS_EVENT_TYPE_SCROLL) {
            double scrollValue = 0.0;
            OH_Input_GetAxisEventAxisValue(axisEvent, AXIS_TYPE_SCROLL_VERTICAL, &scrollValue);
            // ...
        }
        // ...
        // ...
    }
    return false;
}

// Event callback: obtain the event type, then pass the event to the corresponding processing function for a decision.
const OH_Input_Event* OnEvent(OH_Input_EventHandler* handler, const OH_Input_Event* event)
{
    OH_Input_EventType type = OH_INPUT_EVENT_KEY;
    if (OH_Input_Event_GetType(event, &type) != INPUT_SUCCESS) {
        return event; // Redispatch by default if the event type cannot be obtained, to avoid disrupting normal input.
    }
    bool intercepted = false; // Whether to intercept the current event.
    switch (type) {
        case OH_INPUT_EVENT_KEY: // Key event.
            intercepted = HandleKeyEvent(event);
            break;
        case OH_INPUT_EVENT_MOUSE: // Mouse event.
            intercepted = HandleMouseEvent(event);
            break;
        case OH_INPUT_EVENT_TOUCH: // Touch event.
            intercepted = HandleTouchEvent(event);
            break;
        case OH_INPUT_EVENT_AXIS: // Axis event.
            intercepted = HandleAxisEvent(event);
            break;
        default:
            break;
    }
    return intercepted ? nullptr : event; // Return nullptr to intercept or the original event to redispatch.
}
```

### Disabling and Destroying an Input Event Handler

When input event processing is no longer needed, disable the handler before destroying it to release resources.

<!-- @[event_handler_destroy](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputKit/NDKInputEventHook/entry/src/main/cpp/napi_init.cpp) -->

``` C++
static napi_value DisableAndDestroyHandler(napi_env env, napi_callback_info info)
{
    // g_handler is the handler created in Creating and Enabling an Input Event Handler.
    Input_Result ret = OH_Input_EventHandler_Enable(g_handler, false); // Disable the handler to restore default event dispatch.
    // ...
    OH_Input_EventHandler_Destroy(g_handler); // Destroy the handler and release resources.
    // ...
    // ...
}
```

