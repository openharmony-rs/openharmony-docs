# CapsuleSegmentButtonV2 (System API)

```TypeScript
export declare struct CapsuleSegmentButtonV2
```

Creates a single-selection capsule segmented button.

> **NOTE:** 
> 
> Since API version 26.0.0, when **backgroundSystemMaterial** is set to a system material with automatic color
> inversion, **itemFontColor**, **itemSelectedFontColor**, **itemIconFillColor**,
> **itemSelectedIconFillColor**, **itemSymbolFontColor**, and **itemSelectedSymbolFontColor** use special
> system resources that support color inversion, and the colors automatically adapt to the inverted color of the
> material background.

**Since:** 18

**Decorator:** @ComponentV2

<!--Device-unnamed-export declare struct CapsuleSegmentButtonV2--><!--Device-unnamed-export declare struct CapsuleSegmentButtonV2-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## Modules to Import

```TypeScript
import { SegmentButtonV2ItemOptions, OnSelectedIndexChange, OnSelectedIndexesChange, SegmentButtonV2Item, SegmentButtonV2Items, TabSegmentButtonV2, CapsuleSegmentButtonV2, SegmentButtonV2InteractionMode, MultiCapsuleSegmentButtonV2 } from '@kit.ArkUI';
```

## selectedVibrancyMode

```TypeScript
readonly selectedVibrancyMode?: VibrancyMode
```

Sets the lightening and dimming mode in the selected state. After setting, the selected backplane and foreground design elements(icon/text) are highlighted or darkened to improve readability against the transparent material background. This parameter is valid only for devices with medium and high computing power. The device computing power level can be obtained through the [uiMaterial.getGlobalMaterialLevel](arkts-arkui-uimaterial-getglobalmateriallevel-f.md) interface. Default value: VibrancyMode.DISABLED. If the value is not configured, undefined, or invalid, the default value is used.

**Type:** [VibrancyMode](arkts-arkui-vibrancymode-e-sys.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-CapsuleSegmentButtonV2-readonly selectedVibrancyMode?: VibrancyMode--><!--Device-CapsuleSegmentButtonV2-readonly selectedVibrancyMode?: VibrancyMode-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**System API:** This is a system API.
