# ChipOptions (System API)

```TypeScript
export interface ChipOptions
```

Defines the style and specific style parameters of the **Chip** component.

> **NOTE:** 
> 
> 1. When **suffixSymbol** is provided with an argument, **suffixIcon** and **allowClose** will not take effect. If
> **suffixSymbol** is not provided, but **suffixIcon** is, **allowClose** will not take effect. If neither
> **suffixSymbol** nor **suffixIcon** is provided, **allowClose** determines whether to display the close icon.
> 
> 2. When **backgroundColor** and **activatedBackgroundColor** are set to **undefined**, the default background color is displayed. When they are set to invalid values, the background color is transparent.
> 
> 3. When an icon is set for **prefixSymbol** or **suffixSymbol**, if the chip is in the inactive state, the icon color **fontColor** is `[$r('sys.color.ohos_id_color_secondary')]`; if the chip is in the activated state, the icon color **fontColor** is `[$r('sys.color.ohos_id_color_text_primary_contrary')]`. In addition, when **size** is
> **ChipSize.SMALL**, the default font size of the icon is `$r('sys.float.chip_small_icon_size')`; when **size** is
> **ChipSize.NORMAL** or a custom size, the default font size of the icon is `$r('sys.float.chip_normal_icon_size')`.
> 
> 4. When icons are set for **prefixIcon** and **suffixIcon**, the default value of **fillColor** is `$r('sys.color.chip_usually_icon_color')`. The color parsing of **fillColor** is consistent with that of the
> **Image** component.
> 
> 5. When icons are set for **prefixIcon** and **suffixIcon**, the default value of **activatedFillColor** is `$r('sys.color.chip_active_icon_color')`. The color parsing of **activatedFillColor** is consistent with that of the **Image** component.
> 
> 6. Starting from API version 26.0.0, when **backgroundSystemMaterial** is configured as an auto-invert material,the fill color of **prefixIcon** and **suffixIcon**, as well as the text color of **prefixSymbol** and
> **suffixSymbol** in the inactive state, will use system resources that support color inversion. These colors will
> automatically match the inversion effect based on the background material. When
> **activatedBackgroundSystemMaterial** is configured as an auto-invert material, the activated fill color of
> **prefixIcon** and **suffixIcon**, as well as the text color of **prefixSymbol** and **suffixSymbol** in the
> activated state, will also use system resources that support color inversion, achieving automatic adaptation to the
> background material inversion.

**Since:** 11

<!--Device-unnamed-export interface ChipOptions--><!--Device-unnamed-export interface ChipOptions-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## Modules to Import

```TypeScript
import { Chip, ChipOptions, ChipSize, IconCommonOptions, LabelMarginOptions, LabelOptions, PrefixIconOptions, SuffixIconOptions, ChipSymbolGlyphOptions, AccessibilitySelectedType, AccessibilityOptions, CloseOptions, ChipSuffixSymbolGlyphOptions } from '@kit.ArkUI';
```

## activatedVibrancyMode

```TypeScript
activatedVibrancyMode?: VibrancyMode
```

Sets the brightness and dimming mode when the component is activated. After setting, the foreground icon and text are brightened or darkened to improve the readability of the transparent material background. This parameter is valid only for devices with medium and high computing power. The device computing power level can be obtained through the [uiMaterial.getGlobalMaterialLevel](arkts-arkui-uimaterial-getglobalmateriallevel-f.md) interface. Default value: VibrancyMode.DISABLED. If the value is undefined, the default value is used.

**Type:** [VibrancyMode](arkts-arkui-vibrancymode-e-sys.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ChipOptions-activatedVibrancyMode?: VibrancyMode--><!--Device-ChipOptions-activatedVibrancyMode?: VibrancyMode-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**System API:** This is a system API.
