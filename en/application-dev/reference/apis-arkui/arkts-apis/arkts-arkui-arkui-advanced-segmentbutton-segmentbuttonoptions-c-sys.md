# SegmentButtonOptions (System API)

```TypeScript
declare class SegmentButtonOptions
```


> **NOTE:** 
> 
> The component does not support custom font type settings.

Provides initial data and custom properties for the **SegmentButton** component.

> **NOTE:** 
> 
> Starting from API version 26.0.0, except for capsule-style multi-select buttons (where type is **"capsule"** and
> **multiply** is **true**), when **backgroundSystemMaterial** is set to a system material with automatic color
> inversion, **fontColor** and **selectedFontColor** use special system resources that support color inversion, and
> the colors automatically adapt to the inverted material background color.

**Since:** 11

**Decorator:** @Observed

<!--Device-unnamed-declare class SegmentButtonOptions--><!--Device-unnamed-declare class SegmentButtonOptions-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## Modules to Import

```TypeScript
import { SegmentButton, SegmentButtonOptions, SegmentButtonItemOptionsArray, TabSegmentButtonOptions, TabSegmentButtonConstructionOptions, CapsuleSegmentButtonOptions, CapsuleSegmentButtonConstructionOptions, SegmentButtonTextItem, SegmentButtonIconItem, SegmentButtonIconTextItem, DimensionNoPercentage, CommonSegmentButtonOptions, SegmentButtonInteractionMode, ItemRestriction, SegmentButtonItemTuple, SegmentButtonItemArray, SegmentButtonItemOptionsConstructorOptions, SegmentButtonItemOptions, BorderRadiusMode } from '@kit.ArkUI';
```

## selectedVibrancyMode

```TypeScript
selectedVibrancyMode?: VibrancyMode
```

Sets the lightening and dimming mode in the selected state. After setting, the selected backplane and foreground design elements(icon/text) are highlighted or darkened to improve readability against the transparent material background. This parameter is valid only for devices with medium and high computing power. The device computing power level can be obtained through the [uiMaterial.getGlobalMaterialLevel](arkts-arkui-uimaterial-getglobalmateriallevel-f.md) interface. Default value: VibrancyMode.DISABLED. If the value is not configured, undefined, or invalid, the default value is used.

**Type:** [VibrancyMode](arkts-arkui-vibrancymode-e-sys.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-SegmentButtonOptions-selectedVibrancyMode?: VibrancyMode--><!--Device-SegmentButtonOptions-selectedVibrancyMode?: VibrancyMode-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**System API:** This is a system API.
