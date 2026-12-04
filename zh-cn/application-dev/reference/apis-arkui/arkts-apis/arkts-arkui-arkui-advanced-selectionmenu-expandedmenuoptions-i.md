# ExpandedMenuOptions

```TypeScript
export interface ExpandedMenuOptions extends MenuItemOptions
```

扩展下拉菜单。

继承自[MenuItemOptions](../../../reference/apis-arkui/arkui-ts/ts-basic-components-menuitem.md#menuitemoptions)。

**继承/实现关系：** ExpandedMenuOptions extends [MenuItemOptions](../arkts-components/arkts-arkui-menuitem-comp-menuitemoptions-i.md)

**起始版本：** 11

<!--Device-unnamed-export interface ExpandedMenuOptions extends MenuItemOptions--><!--Device-unnamed-export interface ExpandedMenuOptions extends MenuItemOptions-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { EditorEventInfo, EditorMenuOptions, ExpandedMenuOptions, SelectionMenu, SelectionMenuOptions } from '@kit.ArkUI';
```

## action

```TypeScript
action?: () => void
```

点击菜单项的事件回调。不设置时点击无响应。

**类型：** () =&gt; void

**起始版本：** 11

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-ExpandedMenuOptions-action?: () => void--><!--Device-ExpandedMenuOptions-action?: () => void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
