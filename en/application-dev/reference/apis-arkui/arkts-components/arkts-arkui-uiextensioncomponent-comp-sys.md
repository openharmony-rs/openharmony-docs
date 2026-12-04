# UIExtensionComponent(System API) (System API)

**UIExtensionComponent** is used to embed UIs provided by other apps in the local page. The displayed content runs in another process, and the local app does not participate in its layout or rendering. Through process isolation, secure UI isolation and crash isolation between apps can be achieved, while supporting independent development and deployment of modules.

It is usually used in modular development scenarios where process isolation is required, such as embedding functional modules provided by third-party apps and implementing UI capability extension between apps.

## Constraints

This component does not support preview.

The launched Ability (app component) must be a UI-enabled Ability extension. For details about how to implement a UI-enabled Ability extension, see [@ohos.app.ability.UIExtensionAbility (Base Class for ExtensionAbilities with UI)](../../apis-ability-kit/arkts-apis/arkts-ability-app-ability-uiextensionability-uiextensionability-c.md).

The width and height of the component must be explicitly set to non-zero valid values.

The scenario where scrolling continues after the edge is reached is not supported. When both the **UIExtensionComponent** host and the UIExtensionAbility support content scrolling, gesture-based scrolling will cause simultaneous responses from both inside and outside the **UIExtensionComponent**. This includes, but is not limited to, scrollable containers such as [Scroll](arkts-arkui-scroll-comp.md), [Swiper](arkts-arkui-swiper-comp.md), [List](arkts-arkui-list-comp.md), and [Grid](arkts-arkui-grid-comp.md). For details about how to avoid the simultaneous scrolling inside and outside the **UIExtensionComponent**, see [Example 2](../../../reference/apis-arkui/arkui-ts/ts-container-ui-extension-component-sys.md#example-2-isolating-scrolling-inside-and-outside-of-uiextensioncomponent).

## Child Components

Not supported

## UIExtensionComponent

```TypeScript
UIExtensionComponent(
    want: import('../api/@ohos.app.ability.Want').default,
    options?: UIExtensionOptions
  )
```

Construct the UIExtensionComponent.<br> Called when the UIExtensionComponent is used.

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

<!--Device-UIExtensionComponentInterface-(    want: import('../api/@ohos.app.ability.Want').default,    options?: UIExtensionOptions  ): UIExtensionComponentAttribute--><!--Device-UIExtensionComponentInterface-(    want: import('../api/@ohos.app.ability.Want').default,    options?: UIExtensionOptions  ): UIExtensionComponentAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| want | import('../api/@ohos.app.ability.Want').default | Yes | Ability to load, which must be a UI-capable Ability extension. In the **parameters** of Want, set the **ability.want.params.uiExtensionType** field, whose value must be consistent with the type configured for the extension Ability in **module.json5**. |
| options | [UIExtensionOptions](arkts-arkui-uiextensioncomponent-comp-uiextensionoptions-i-sys.md) | No | Construction parameters to pass, used to customize the configuration of **UIExtensionComponent** (such as setting the placeholder, DPI following policy, window mode following policy, etc.). Pass this parameter when the preceding configurations need to be customized; otherwise, the default configuration is used. |

## Summary

<!--Del-->
### Classes(System API)

| Name | Description |
| --- | --- |
| [UIExtensionComponentAttribute](arkts-arkui-uiextensioncomponent-comp-attribute.md#uiextensioncomponentattribute-system-api) | The [universal attributes](arkts-arkui-common-comp.md) are supported. |
<!--DelEnd-->

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [TerminationInfo](arkts-arkui-uiextensioncomponent-comp-terminationinfo-i-sys.md) | Triggered when the started UIExtensionAbility exits properly by calling **terminateSelfWithResult** or **terminateSelf**. |
| [UIExtensionOptions](arkts-arkui-uiextensioncomponent-comp-uiextensionoptions-i-sys.md) | Used to pass optional construction parameters when the **UIExtensionComponent** is constructed. |
| [UIExtensionProxy](arkts-arkui-uiextensioncomponent-comp-uiextensionproxy-i-sys.md) | Used for the component user to send data to the launched Ability and to subscribe to and unsubscribe from the registration events of the extension Ability after a connection is successfully established between the two parties. |
<!--DelEnd-->

<!--Del-->
### Types(System API)

| Name | Description |
| --- | --- |
| [ReceiveCallback](arkts-arkui-uiextensioncomponent-comp-receivecallback-t-sys.md) | Triggered to encapsulate the data sent by the started ability. |
<!--DelEnd-->

<!--Del-->
### Enums(System API)

| Name | Description |
| --- | --- |
| [DpiFollowStrategy](arkts-arkui-uiextensioncomponent-comp-dpifollowstrategy-e-sys.md) | Enumeration of different types of DpiFollowStrategy. |
| [WindowModeFollowStrategy](arkts-arkui-uiextensioncomponent-comp-windowmodefollowstrategy-e-sys.md) | Enumerates the following strategies of the window mode. |
<!--DelEnd-->
