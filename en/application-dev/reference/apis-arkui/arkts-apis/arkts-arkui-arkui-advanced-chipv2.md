# @ohos.arkui.advanced.ChipV2

The **ChipV2** component is a chip component that delivers rich styles and interaction capabilities. It provides
 features such as prefix icons, suffix icons, active states, and close buttons, supports the symbol and image icon
 types, and offers comprehensive accessibility capabilities. This component is suitable for scenarios such as search
 history, email recipient lists, tag selection, filters, and contact display.

This component is implemented based on
 [state management V2](../../../ui/state-management/arkts-state-management-overview.md#state-management-v2). Compared
 with [state management V1](../../../ui/state-management/arkts-state-management-overview.md#state-management-v1),
 state management V2 delivers enhanced capabilities for deep observation and management of data objects, and is no
 longer limited to the component level. With state management V2, you can control component data and state more
 flexibly, achieving more efficient UI refresh.

> **NOTE**
 >
 > - If the **ChipV2** component has [universal attributes](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) or
 > [universal events](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) configured, the compiler toolchain automatically
 > generates an additional \_\_Common\_\_ node and mounts the universal attributes and universal events on this node
 > rather than the **ChipV2** component itself. As a result, the configured universal attributes and universal
 > events may fail to take effect or behave as intended. For this reason, avoid using universal attributes and events
 > with the **ChipV2** component.

## Child Components

None

## Modules to Import

```TypeScript
import { ChipV2Size, ChipV2AccessibilitySelectedType, ChipV2ImageIconConfig, ChipV2ImageIcon, ChipV2SuffixImageIconConfig, ChipV2SuffixImageIcon, ChipV2Icon, ChipV2PrefixImageIconConfig, ChipV2PrefixImageIcon, ChipV2AccessibilityConfig, ChipV2Accessibility, ChipV2CloseConfig, ChipV2CloseIcon, ChipV2SymbolIconConfig, ChipV2SymbolIcon, ChipV2PrefixSymbolIconConfig, ChipV2PrefixSymbolIcon, ChipV2SuffixSymbolIconConfig, ChipV2SuffixSymbolIcon, ChipV2LabelMarginConfig, ChipV2LocalizedLabelMarginConfig, ChipV2LabelConfig, ChipV2Label, IChipV2OptionsConfig, ChipV2Options, ChipV2 } from '@kit.ArkUI';
```

## Summary

### Classes

| Name | Description |
| --- | --- |
| [ChipV2Accessibility](arkts-arkui-arkui-advanced-chipv2-chipv2accessibility-c.md) | Defines the accessibility attribute class of **ChipV2**. |
| [ChipV2CloseIcon](arkts-arkui-arkui-advanced-chipv2-chipv2closeicon-c.md) | Defines the functional attribute class for the close icon of the **ChipV2** component, including accessibility attribute. |
| [ChipV2Icon](arkts-arkui-arkui-advanced-chipv2-chipv2icon-c.md) | Defines the base class of icons. |
| [ChipV2ImageIcon](arkts-arkui-arkui-advanced-chipv2-chipv2imageicon-c.md) | Defines the base class of icon images. |
| [ChipV2Label](arkts-arkui-arkui-advanced-chipv2-chipv2label-c.md) | Defines the text attribute class. |
| [ChipV2Options](arkts-arkui-arkui-advanced-chipv2-chipv2options-c.md) | Defines the style and specific style parameters of the **ChipV2** component. |
| [ChipV2PrefixImageIcon](arkts-arkui-arkui-advanced-chipv2-chipv2prefiximageicon-c.md) | Defines the prefix icon class. |
| [ChipV2PrefixSymbolIcon](arkts-arkui-arkui-advanced-chipv2-chipv2prefixsymbolicon-c.md) | Defines the prefix symbol icon class. |
| [ChipV2SuffixImageIcon](arkts-arkui-arkui-advanced-chipv2-chipv2suffiximageicon-c.md) | Defines the suffix icon class. |
| [ChipV2SuffixSymbolIcon](arkts-arkui-arkui-advanced-chipv2-chipv2suffixsymbolicon-c.md) | Defines the suffix symbol icon class. |
| [ChipV2SymbolIcon](arkts-arkui-arkui-advanced-chipv2-chipv2symbolicon-c.md) | Defines the symbol icon class. |

<!--Del-->
### Classes(System API)

| Name | Description |
| --- | --- |
| [ChipV2Options](arkts-arkui-arkui-advanced-chipv2-chipv2options-c-sys.md) | Defines the style and specific style parameters of the **ChipV2** component. |
<!--DelEnd-->

### Structs

| Name | Description |
| --- | --- |
| [ChipV2](arkts-arkui-arkui-advanced-chipv2-chipv2-s.md) | Creates a **ChipV2** component. |

### Interfaces

| Name | Description |
| --- | --- |
| [ChipV2AccessibilityConfig](arkts-arkui-arkui-advanced-chipv2-chipv2accessibilityconfig-i.md) | Defines the accessibility attribute configuration. |
| [ChipV2CloseConfig](arkts-arkui-arkui-advanced-chipv2-chipv2closeconfig-i.md) | Defines the functional attribute configuration for the close icon of the **ChipV2** component, including accessibility attribute. |
| [ChipV2ImageIconConfig](arkts-arkui-arkui-advanced-chipv2-chipv2imageiconconfig-i.md) | Defines the common icon attribute configuration. |
| [ChipV2LabelConfig](arkts-arkui-arkui-advanced-chipv2-chipv2labelconfig-i.md) | Defines the text attribute configuration. |
| [ChipV2LabelMarginConfig](arkts-arkui-arkui-advanced-chipv2-chipv2labelmarginconfig-i.md) | Defines the margin configuration between the text and the left and right icons. |
| [ChipV2LocalizedLabelMarginConfig](arkts-arkui-arkui-advanced-chipv2-chipv2localizedlabelmarginconfig-i.md) | Defines the margin configuration between the localized text and the left and right icons. |
| [ChipV2PrefixImageIconConfig](arkts-arkui-arkui-advanced-chipv2-chipv2prefiximageiconconfig-i.md) | Defines the attribute configuration of the prefix icon. |
| [ChipV2PrefixSymbolIconConfig](arkts-arkui-arkui-advanced-chipv2-chipv2prefixsymboliconconfig-i.md) | Defines the attribute configuration of the prefix symbol icon. |
| [ChipV2SuffixImageIconConfig](arkts-arkui-arkui-advanced-chipv2-chipv2suffiximageiconconfig-i.md) | Defines the attribute configuration of the suffix icon. |
| [ChipV2SuffixSymbolIconConfig](arkts-arkui-arkui-advanced-chipv2-chipv2suffixsymboliconconfig-i.md) | Defines the attribute configuration of the suffix symbol icon. |
| [ChipV2SymbolIconConfig](arkts-arkui-arkui-advanced-chipv2-chipv2symboliconconfig-i.md) | Defines the attribute configuration of the symbol icon. |
| [IChipV2OptionsConfig](arkts-arkui-arkui-advanced-chipv2-ichipv2optionsconfig-i.md) | Defines the configuration API of **ChipV2** options. |

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [IChipV2OptionsConfig](arkts-arkui-arkui-advanced-chipv2-ichipv2optionsconfig-i-sys.md) | Defines the configuration API of **ChipV2** options. |
<!--DelEnd-->

### Enums

| Name | Description |
| --- | --- |
| [ChipV2AccessibilitySelectedType](arkts-arkui-arkui-advanced-chipv2-chipv2accessibilityselectedtype-e.md) | Defines the selected state types that can be specified for **ChipV2**. This API is used to control how the accessibility service conveys the selected state of the component to users. Different selected state types provide different semantics and user experiences. |
| [ChipV2Size](arkts-arkui-arkui-advanced-chipv2-chipv2size-e.md) | Defines the size type that can be specified for the **ChipV2** component, such as a normal **ChipV2**. |
