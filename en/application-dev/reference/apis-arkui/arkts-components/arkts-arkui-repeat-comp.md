# Repeat

Defines Repeat Component, and Add More Array Type.

## Summary

### Classes

| Name | Description |
| --- | --- |
| [RepeatAttribute](arkts-arkui-repeat-comp-attribute.md#repeatattribute) | In addition to the [drag-and-drop sorting](arkts-arkui-common-comp-commonmethod-c.md) attribute, the following attributes are supported. |
| [RepeatController](arkts-arkui-repeat-comp-repeatcontroller-c.md) | Defines a controller of the **Repeat** component. You can bind the controller to the **Repeat** component through the **controller** field in [RepeatOptions](arkts-arkui-repeat-comp-repeatoptions-i.md) and call [clearCache](arkts-arkui-repeat-comp-repeatcontroller-c.md#clearcache) to clear the nodes in the reuse pool of the **Repeat** component as needed. |

### Interfaces

| Name | Description |
| --- | --- |
| [RepeatItem](arkts-arkui-repeat-comp-repeatitem-i.md) | Construct a new type for each item. |
| [RepeatOptions](arkts-arkui-repeat-comp-repeatoptions-i.md) | Defines the options for creating a **Repeat** component. |
| [TemplateOptions](arkts-arkui-repeat-comp-templateoptions-i.md) | When **cachedCount** is set to the maximum number of nodes in the display area of the container component for the current template, **Repeat** achieves maximum reuse efficiency. If there are no nodes of the current template in the display area of the container component, the cache pool is not released, and the application memory increases. The developer needs to adjust it based on the application's requirements for memory usage and component reuse efficiency. It is recommended to set **cachedCount** to the number of nodes in the display area of the container component. Note that it is not recommended to set **cachedCount** to a value less than 2, because this causes frequent creation of new nodes in fast scrolling scenarios, resulting in performance degradation. |
| [VirtualScrollOptions](arkts-arkui-repeat-comp-virtualscrolloptions-i.md) | Configures the expected total number of data items to be loaded in lazy loading mode, the reuse capability, and the precise data lazy loading capability. Since API version 26.0.0, the memory optimization strategy can be configured. |

### Types

| Name | Description |
| --- | --- |
| [RepeatArray](arkts-arkui-repeat-comp-repeatarray-t.md) | Defines a union type for **Repeat** data source parameters. |
| [RepeatInterface](arkts-arkui-repeat-comp-repeatinterface-t.md) | Indicates the type of Repeat. |
| [RepeatItemBuilder](arkts-arkui-repeat-comp-repeatitembuilder-t.md) | Defines builder function to render one template type. |
| [TemplateTypedFunc](arkts-arkui-repeat-comp-templatetypedfunc-t.md) | Function that returns typed string to render one template. |

### Enums

| Name | Description |
| --- | --- |
| [RepeatMemOptStrategy](arkts-arkui-repeat-comp-repeatmemoptstrategy-e.md) | Enumerates the memory optimization strategies of **Repeat**. |
