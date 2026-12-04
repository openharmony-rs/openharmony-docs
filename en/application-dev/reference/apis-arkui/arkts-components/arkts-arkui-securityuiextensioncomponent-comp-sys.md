# SecurityUIExtensionComponent(System API) (System API)

**SecurityUIExtensionComponent** is used to embed the UI provided by another application on the current page. The displayed content runs in another process, and the current application does not participate in its layout and rendering.

It is typically used in modular development scenarios that require process isolation. Currently, **SecurityUIExtensionComponent** can only start **UIExtensionAbility** of the [PhotoPicker](../../apis-media-library-kit/arkts-apis/arkts-medialibrary-file-photopickercomponent-photopickercomponent-s.md) type.

## Child Components

None

## SecurityUIExtensionComponent

```TypeScript
SecurityUIExtensionComponent(
    want: import('../api/@ohos.app.ability.Want').default,
    options?: SecurityUIExtensionOptions
  )
```

Creates a **SecurityUIExtensionComponent** component to embed and display the UI provided by a remote [UIExtensionAbility](../../apis-ability-kit/arkts-apis/arkts-ability-app-ability-uiextensionability-uiextensionability-c.md).

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-SecurityUIExtensionComponentInterface-(    want: import('../api/@ohos.app.ability.Want').default,    options?: SecurityUIExtensionOptions  ): SecurityUIExtensionComponentAttribute--><!--Device-SecurityUIExtensionComponentInterface-(    want: import('../api/@ohos.app.ability.Want').default,    options?: SecurityUIExtensionOptions  ): SecurityUIExtensionComponentAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| want | import('../api/@ohos.app.ability.Want').default | Yes | Ability information to load. The **UIExtensionAbility** to be started is determined by both **bundleName** and **abilityName**. In addition, the **ability.want.params.uiExtensionType** field must be specified in **parameters** to indicate the type of the **UIExtensionAbility**. Currently, only **sysPicker/photoPicker** is supported. |
| options | [SecurityUIExtensionOptions](arkts-arkui-securityuiextensioncomponent-comp-securityuiextensionoptions-i-sys.md) | No | Options used to construct **SecurityUIExtensionComponent**. If this parameter is left empty, the default value is used for each field. |

## Summary

<!--Del-->
### Classes(System API)

| Name | Description |
| --- | --- |
| [SecurityUIExtensionComponentAttribute](arkts-arkui-securityuiextensioncomponent-comp-attribute.md#securityuiextensioncomponentattribute-system-api) | The [universal attributes](arkts-arkui-common-comp.md) are supported. |
<!--DelEnd-->

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [SecurityUIExtensionOptions](arkts-arkui-securityuiextensioncomponent-comp-securityuiextensionoptions-i-sys.md) | Defines the options to be passed when constructing **SecurityUIExtensionComponent**. |
| [SecurityUIExtensionProxy](arkts-arkui-securityuiextensioncomponent-comp-securityuiextensionproxy-i-sys.md) | Used to send data to the launched **Ability** and subscribe to and unsubscribe from event callbacks after a successful connection is established. |
| [TerminationInfo](arkts-arkui-securityuiextensioncomponent-comp-terminationinfo-i-sys.md) | Defines the result returned when the started **UIExtensionAbility** exits normally. |
<!--DelEnd-->

<!--Del-->
### Enums(System API)

| Name | Description |
| --- | --- |
| [SecurityDpiFollowStrategy](arkts-arkui-securityuiextensioncomponent-comp-securitydpifollowstrategy-e-sys.md) | Defines the enum of the resolution following strategy for **SecurityUIExtensionComponent**. |
<!--DelEnd-->
