# @ohos.arkui.advanced.ComposeListItem

The **ComposeListItem** component is a container that presents a series of items arranged in a column with the same
 width. You can use it to present data of the same type in a multiple and coherent row style, for example, images or
 text.

> **NOTE**
 >
 > - This component can be used only in the stage model.
 >
 > - If the **ComposeListItem** component has
 > [universal attributes](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) and
 > [universal events](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) configured, the compiler
 > toolchain automatically generates an additional \_\_Common\_\_ node and mounts the universal attributes and
 > universal events on this node rather than the **ComposeListItem** component itself. As a result, the configured
 > universal attributes and universal events may fail to take effect or behave as intended. For this reason, avoid
 > using universal attributes and events with the **ComposeListItem** component.

## Child Components

Not supported

## Events

The [universal events](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) are not supported.

## Modules to Import

```TypeScript
import { ComposeListItem, ContentItem, IconType, OperateButton, OperateCheck, OperateIcon, OperateItem } from '@kit.ArkUI';
```

## Summary

### Classes

| Name | Description |
| --- | --- |
| [ContentItem](arkts-arkui-arkui-advanced-composelistitem-contentitem-c.md) | Defines elements for the left and center areas of the **ComposeListItem** component. |
| [OperateButton](arkts-arkui-arkui-advanced-composelistitem-operatebutton-c.md) | Defines the type of the button element on the right of the **ComposeListItem** component. |
| [OperateCheck](arkts-arkui-arkui-advanced-composelistitem-operatecheck-c.md) | Defines the type where the element on the right of the **ComposeListItem** component is **Switch**, **CheckBox**, or **Radio**. |
| [OperateIcon](arkts-arkui-arkui-advanced-composelistitem-operateicon-c.md) | Defines the type of the icon element on the right of the **ComposeListItem** component. |
| [OperateItem](arkts-arkui-arkui-advanced-composelistitem-operateitem-c.md) | Defines the type of the element on the right of the **ComposeListItem** component. |

### Structs

| Name | Description |
| --- | --- |
| [ComposeListItem](arkts-arkui-arkui-advanced-composelistitem-composelistitem-s.md) | Creates a ComposeListItem component that allows customization of the left, center, and right content areas. |

### Enums

| Name | Description |
| --- | --- |
| [IconType](arkts-arkui-arkui-advanced-composelistitem-icontype-e.md) | Defines the icon type of the element on the left of the **ComposeListItem** component. |
