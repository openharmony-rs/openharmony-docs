# @ohos.arkui.advanced.Chip

The **Chip** component is used for tag display and interaction scenarios. It supports custom styles, icons, activated
 states, and other features, and is applicable to scenarios such as search box history and email recipient lists,
 enabling you to quickly implement tag creation, deletion, and interaction.

> **NOTE**
 >
 > - If the **Chip** component has [universal attributes](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) or
 > [universal events](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) configured, the compiler toolchain automatically
 > generates an additional \_\_Common\_\_ node and mounts the universal attributes and universal events on this node
 > rather than the **Chip** component itself. As a result, the configured universal attributes and universal
 > events may fail to take effect or behave as intended. For this reason, avoid using universal attributes and events
 > with the **Chip** component.

## Child Components

None

## Modules to Import

```TypeScript
import { Chip, ChipOptions, ChipSize, IconCommonOptions, LabelMarginOptions, LabelOptions, PrefixIconOptions, SuffixIconOptions, ChipSymbolGlyphOptions, AccessibilitySelectedType, AccessibilityOptions, CloseOptions, ChipSuffixSymbolGlyphOptions } from '@kit.ArkUI';
```

## Summary

### Functions

| Name | Description |
| --- | --- |
| [Chip](arkts-arkui-arkui-advanced-chip-chip-f.md#chip-1) | Creates a **Chip** component. |

### Interfaces

| Name | Description |
| --- | --- |
| [AccessibilityOptions](arkts-arkui-arkui-advanced-chip-accessibilityoptions-i.md) | Defines the accessibility options of the suffix icon. |
| [ChipOptions](arkts-arkui-arkui-advanced-chip-chipoptions-i.md) | Defines the style and specific style parameters of the **Chip** component. |
| [ChipSuffixSymbolGlyphOptions](arkts-arkui-arkui-advanced-chip-chipsuffixsymbolglyphoptions-i.md) | Defines the accessibility reading functional attributes and tap event callback of the symbol-type suffix icon. |
| [ChipSymbolGlyphOptions](arkts-arkui-arkui-advanced-chip-chipsymbolglyphoptions-i.md) | Defines the prefix and suffix icon options. |
| [CloseOptions](arkts-arkui-arkui-advanced-chip-closeoptions-i.md) | Defines the default close icon behavior attributes for the chip, including accessibility attributes. The default value of **accessibilityText** is **"Delete"**. |
| [IconCommonOptions](arkts-arkui-arkui-advanced-chip-iconcommonoptions-i.md) | Defines the common icon options of the chip. |
| [LabelMarginOptions](arkts-arkui-arkui-advanced-chip-labelmarginoptions-i.md) | Defines the spacing between the text and the left and right icons. |
| [LabelOptions](arkts-arkui-arkui-advanced-chip-labeloptions-i.md) | Defines text configuration options. |
| [LocalizedLabelMarginOptions](arkts-arkui-arkui-advanced-chip-localizedlabelmarginoptions-i.md) | Defines the spacing between the localized text and the left and right icons. |
| [PrefixIconOptions](arkts-arkui-arkui-advanced-chip-prefixiconoptions-i.md) | Defines the prefix icon options. |
| [SuffixIconOptions](arkts-arkui-arkui-advanced-chip-suffixiconoptions-i.md) | Defines the suffix icon options. |

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [ChipOptions](arkts-arkui-arkui-advanced-chip-chipoptions-i-sys.md) | Defines the style and specific style parameters of the **Chip** component. |
<!--DelEnd-->

### Enums

| Name | Description |
| --- | --- |
| [AccessibilitySelectedType](arkts-arkui-arkui-advanced-chip-accessibilityselectedtype-e.md) | Defines the selected state types that can be specified for **Chip**. This API is used to control how the accessibility service conveys the component's selected state to users. Different selected state types provide different semantics and user experiences. |
| [ChipSize](arkts-arkui-arkui-advanced-chip-chipsize-e.md) | Enumerates the size types that can be specified for the **Chip** component, such as normal and small. |
