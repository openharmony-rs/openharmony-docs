# IsolatedComponentInterface (System API)

```TypeScript
declare type IsolatedComponentInterface = (options: IsolatedOptions) => IsolatedComponentAttribute
```

**IsolatedComponent** is designed to support the embedding and display of UIs provided by independent .abc files (Ark bytecode) within the current page, with the displayed content running in a restricted Worker thread.

This component is primarily designed for modular development scenarios that require hot updates for .abc files. (The .abc files loaded by **IsolatedComponent** can be dynamically replaced, enabling content updates without reinstalling the app.)

Creates an **IsolatedComponent** component to display the .abc file executed in a restricted Worker thread.

> **NOTE:** 

> Constructor parameter updates are not supported; only the initial input is effective. Before use, ensure that the
> .abc file has passed [verifyAbc](../../apis-ability-kit/arkts-apis/arkts-ability-bundlemanager-verifyabc-f-sys.md) verification and that the
> **ohos.permission.RUN_DYN_CODE** permission has been configured in **module.json5**.

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

<!--Device-unnamed-declare type IsolatedComponentInterface = (options: IsolatedOptions) => IsolatedComponentAttribute--><!--Device-unnamed-declare type IsolatedComponentInterface = (options: IsolatedOptions) => IsolatedComponentAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [IsolatedOptions](arkts-arkui-isolatedcomponent-comp-isolatedoptions-i-sys.md) | Yes | Constructor parameter to pass. Only valid on first input. Constructor parameter update is not supported. |

**Return value:**

| Type | Description |
| --- | --- |
| [IsolatedComponentAttribute](arkts-arkui-isolatedcomponent-comp-attribute.md) | Attribute of IsolatedComponent |
