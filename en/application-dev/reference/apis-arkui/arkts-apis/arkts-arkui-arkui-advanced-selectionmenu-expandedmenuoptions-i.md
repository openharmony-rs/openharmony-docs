# ExpandedMenuOptions

```TypeScript
export interface ExpandedMenuOptions extends MenuItemOptions
```

Describes the expanded drop-down menu options.

Inherits from [MenuItemOptions](../arkts-components/arkts-arkui-menuitem-comp-menuitemoptions-i.md).

**Inheritance/Implementation:** ExpandedMenuOptions extends [MenuItemOptions](../arkts-components/arkts-arkui-menuitem-comp-menuitemoptions-i.md)

**Since:** 11

<!--Device-unnamed-export interface ExpandedMenuOptions extends MenuItemOptions--><!--Device-unnamed-export interface ExpandedMenuOptions extends MenuItemOptions-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## Modules to Import

```TypeScript
import { EditorEventInfo, EditorMenuOptions, ExpandedMenuOptions, SelectionMenu, SelectionMenuOptions } from '@kit.ArkUI';
```

## action

```TypeScript
action?: () => void
```

Callback invoked when an option in the menu is tapped. When not set, no response occurs upon tapping.

**Type:** () =&gt; void

**Since:** 11

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-ExpandedMenuOptions-action?: () => void--><!--Device-ExpandedMenuOptions-action?: () => void-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full
