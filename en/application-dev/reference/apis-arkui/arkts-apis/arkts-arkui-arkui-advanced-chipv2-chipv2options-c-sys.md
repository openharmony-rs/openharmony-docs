# ChipV2Options (System API)

```TypeScript
export declare class ChipV2Options
```

Defines the style and specific style parameters of the **ChipV2** component.

**Since:** 26.0.0

**Decorator:** @ObservedV2

<!--Device-unnamed-export declare class ChipV2Options--><!--Device-unnamed-export declare class ChipV2Options-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## Modules to Import

```TypeScript
import { ChipV2Size, ChipV2AccessibilitySelectedType, ChipV2ImageIconConfig, ChipV2ImageIcon, ChipV2SuffixImageIconConfig, ChipV2SuffixImageIcon, ChipV2Icon, ChipV2PrefixImageIconConfig, ChipV2PrefixImageIcon, ChipV2AccessibilityConfig, ChipV2Accessibility, ChipV2CloseConfig, ChipV2CloseIcon, ChipV2SymbolIconConfig, ChipV2SymbolIcon, ChipV2PrefixSymbolIconConfig, ChipV2PrefixSymbolIcon, ChipV2SuffixSymbolIconConfig, ChipV2SuffixSymbolIcon, ChipV2LabelMarginConfig, ChipV2LocalizedLabelMarginConfig, ChipV2LabelConfig, ChipV2Label, IChipV2OptionsConfig, ChipV2Options, ChipV2 } from '@kit.ArkUI';
```

## activatedVibrancyMode

```TypeScript
public activatedVibrancyMode?: VibrancyMode
```

Sets the brightness and dimming mode when the component is activated. After setting, the foreground icon and text are brightened or darkened to improve the readability of the transparent material background. This parameter is valid only for devices with medium and high computing power. The device computing power level can be obtained through the [uiMaterial.getGlobalMaterialLevel](arkts-arkui-uimaterial-getglobalmateriallevel-f.md) interface. Default value: VibrancyMode.DISABLED. If the value is undefined, the default value is used.

**Type:** [VibrancyMode](arkts-arkui-vibrancymode-e-sys.md)

**Since:** 26.1.0

**Decorator:** @Trace

**Model restriction:** This API can be used only in the stage model.

<!--Device-ChipV2Options-public activatedVibrancyMode?: VibrancyMode--><!--Device-ChipV2Options-public activatedVibrancyMode?: VibrancyMode-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**System API:** This is a system API.
