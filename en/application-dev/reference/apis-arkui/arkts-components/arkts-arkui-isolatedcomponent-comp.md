# IsolatedComponent(System API)

**IsolatedComponent** is designed to support the embedding and display of UIs provided by independent .abc files (Ark bytecode) within the current page, with the displayed content running in a restricted Worker thread.

This component is primarily designed for modular development scenarios that require hot updates for .abc files. (The .abc files loaded by **IsolatedComponent** can be dynamically replaced, enabling content updates without reinstalling the app.)

## Child Components

Not supported

## Summary

<!--Del-->
### Classes(System API)

| Name | Description |
| --- | --- |
| [IsolatedComponentAttribute](arkts-arkui-isolatedcomponent-comp-attribute.md#isolatedcomponentattribute-system-api) | Only the [width](arkts-arkui-common-comp-commonmethod-c.md#width-1), [height](arkts-arkui-common-comp-commonmethod-c.md#height-1), and [backgroundColor](arkts-arkui-common-comp-commonmethod-c.md#backgroundcolor-1) universal attributes are supported. |
<!--DelEnd-->

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [IsolatedOptions](arkts-arkui-isolatedcomponent-comp-isolatedoptions-i-sys.md) | Used to pass construction parameters during **IsolatedComponent** construction. |
<!--DelEnd-->

<!--Del-->
### Types(System API)

| Name | Description |
| --- | --- |
| [ErrorCallback](arkts-arkui-isolatedcomponent-comp-errorcallback-t-sys.md) | Indicates error callback. |
| [IsolatedComponentInterface](arkts-arkui-isolatedcomponent-comp-isolatedcomponentinterface-t-sys.md) | **IsolatedComponent** is designed to support the embedding and display of UIs provided by independent .abc files (Ark bytecode) within the current page, with the displayed content running in a restricted Worker thread. |
| [RestrictedWorker](arkts-arkui-isolatedcomponent-comp-restrictedworker-t-sys.md) | Restricted worker that runs the .abc file. |
| [Want](arkts-arkui-isolatedcomponent-comp-want-t-sys.md) | Indicates want. |
<!--DelEnd-->
