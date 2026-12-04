# CommonSegmentButtonOptions (System API)

```TypeScript
interface CommonSegmentButtonOptions
```

Defines the customizable attributes of a segment button component.

**Since:** 11

<!--Device-unnamed-interface CommonSegmentButtonOptions--><!--Device-unnamed-interface CommonSegmentButtonOptions-End-->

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

<!--Device-CommonSegmentButtonOptions-selectedVibrancyMode?: VibrancyMode--><!--Device-CommonSegmentButtonOptions-selectedVibrancyMode?: VibrancyMode-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**System API:** This is a system API.
