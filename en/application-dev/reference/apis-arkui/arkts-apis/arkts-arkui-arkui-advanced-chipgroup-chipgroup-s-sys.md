# ChipGroup (System API)

```TypeScript
export declare struct ChipGroup
```

Creates a **ChipGroup** component.

> **NOTE:** 
> 
> 1. For the **selectedIndexes** and **multiple** APIs, when **multiple** is set to **false**, if
> **selectedIndexes** is not passed in, the first chip is selected by default. If the provided **selectedIndexes**
> contains more than one element, the chip at the first index is selected by default.
> 
> 2. When using the **suffix** API, the **IconGroupSuffix** API must be imported. If it is not passed in,
> **suffix** will be empty.
> 
> 3. The icon fill colors (**fillColor** and **activatedFillColor**) should be consistent with the font color (**fontColor**). If different colors are needed, use **prefixSymbol** when passing in [ChipGroupItemOptions](arkts-arkui-arkui-advanced-chipgroup-chipgroupitemoptions-i.md).

**Since:** 12

**Decorator:** @Component

<!--Device-unnamed-export declare struct ChipGroup--><!--Device-unnamed-export declare struct ChipGroup-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## Modules to Import

```TypeScript
import { IconOptions, LabelOptions as ChipItemLabelOptions, ChipGroupItemOptions, ChipItemStyle, ChipGroupSpaceOptions, IconItemOptions, IconGroupSuffix, ChipGroup, SuffixImageIconOptions, SymbolItemOptions } from '@kit.ArkUI';
```

## activatedVibrancyMode

```TypeScript
activatedVibrancyMode?: VibrancyMode
```

Sets the brightness and dimming mode when the component is activated. After setting, the foreground icon and text are brightened or darkened to improve the readability of the transparent material background. This parameter is valid only for devices with medium and high computing power. The device computing power level can be obtained through the [uiMaterial.getGlobalMaterialLevel](arkts-arkui-uimaterial-getglobalmateriallevel-f.md) interface. Default value: VibrancyMode.DISABLED. If the value is undefined, the default value is used.

**Type:** [VibrancyMode](arkts-arkui-vibrancymode-e-sys.md)

**Since:** 26.1.0

**Decorator:** @Prop

**Model restriction:** This API can be used only in the stage model.

<!--Device-ChipGroup-activatedVibrancyMode?: VibrancyMode--><!--Device-ChipGroup-activatedVibrancyMode?: VibrancyMode-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**System API:** This is a system API.
