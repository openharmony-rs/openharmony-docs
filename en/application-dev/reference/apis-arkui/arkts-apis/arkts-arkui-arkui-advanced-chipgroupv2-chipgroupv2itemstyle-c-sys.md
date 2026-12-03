# ChipGroupV2ItemStyle (System API)

```TypeScript
export declare class ChipGroupV2ItemStyle
```

Defines the common attribute class of **ChipV2**.

**Since:** 26.0.0

**Decorator:** @ObservedV2

<!--Device-unnamed-export declare class ChipGroupV2ItemStyle--><!--Device-unnamed-export declare class ChipGroupV2ItemStyle-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## Modules to Import

```TypeScript
import { ChipGroupV2ItemConfig, ChipGroupV2Item, ChipGroupV2Items, ChipGroupV2ItemStyleConfig, ChipGroupV2ItemStyle, ChipGroupV2SpaceConfig, ChipGroupV2Space, ChipGroupV2IconItemConfig, ChipGroupV2SymbolItemConfig, ChipGroupV2PaddingConfig, ChipGroupV2Padding, ChipGroupV2IconGroupSuffix, ChipGroupV2 } from '@kit.ArkUI';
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

<!--Device-ChipGroupV2ItemStyle-public activatedVibrancyMode?: VibrancyMode--><!--Device-ChipGroupV2ItemStyle-public activatedVibrancyMode?: VibrancyMode-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**System API:** This is a system API.
