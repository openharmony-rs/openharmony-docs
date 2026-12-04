# DynamicComponent(System API) (System API)

**DynamicComponent** is designed to support the embedding and display of UIs provided by independent Abc (Ark bytecode,abc files) within the current page, with the displayed content running in a worker thread.

It is typically used in modular development scenarios where .abc pages are dynamically loaded. The .abc UI runs in isolation in a worker thread, preventing the main thread from being blocked and improving app smoothness.

## Child Components

None

## DynamicComponent

```TypeScript
DynamicComponent(options: DynamicOptions)
```

Creates a **DynamicComponent** component to display the .abc UI running in the worker thread.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-DynamicComponentInterface-(options: DynamicOptions): DynamicComponentAttribute--><!--Device-DynamicComponentInterface-(options: DynamicOptions): DynamicComponentAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [DynamicOptions](arkts-arkui-dynamiccomponent-comp-dynamicoptions-i-sys.md) | Yes | Configuration parameters for constructing a **DynamicComponent**, which are used to configure the entry of the .abc page to be loaded, worker thread to run, display options, and cross-process nesting. |

## Summary

<!--Del-->
### Classes(System API)

| Name | Description |
| --- | --- |
| [DynamicComponentAttribute](arkts-arkui-dynamiccomponent-comp-attribute.md#dynamiccomponentattribute-system-api) | The [universal attributes](arkts-arkui-common-comp.md) are supported. |
<!--DelEnd-->

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [DynamicOptions](arkts-arkui-dynamiccomponent-comp-dynamicoptions-i-sys.md) | Defines the parameters to be passed during **DynamicComponent** construction. |
<!--DelEnd-->

<!--Del-->
### Types(System API)

| Name | Description |
| --- | --- |
| [ErrorCallback](arkts-arkui-dynamiccomponent-comp-errorcallback-t-sys.md) | Defines the error callback type, which is used to receive exception information. |
| [Worker](arkts-arkui-dynamiccomponent-comp-worker-t-sys.md) | Worker thread object used to run .abc. It must be created through **worker.ThreadWorker**. |
<!--DelEnd-->
