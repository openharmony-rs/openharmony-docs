# IChipV2OptionsConfig（系统接口）

```TypeScript
export interface IChipV2OptionsConfig
```

IChipV2OptionsConfig定义ChipV2选项的配置接口。

**起始版本：** 26.0.0

<!--Device-unnamed-export interface IChipV2OptionsConfig--><!--Device-unnamed-export interface IChipV2OptionsConfig-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { ChipV2Size, ChipV2AccessibilitySelectedType, ChipV2ImageIconConfig, ChipV2ImageIcon, ChipV2SuffixImageIconConfig, ChipV2SuffixImageIcon, ChipV2Icon, ChipV2PrefixImageIconConfig, ChipV2PrefixImageIcon, ChipV2AccessibilityConfig, ChipV2Accessibility, ChipV2CloseConfig, ChipV2CloseIcon, ChipV2SymbolIconConfig, ChipV2SymbolIcon, ChipV2PrefixSymbolIconConfig, ChipV2PrefixSymbolIcon, ChipV2SuffixSymbolIconConfig, ChipV2SuffixSymbolIcon, ChipV2LabelMarginConfig, ChipV2LocalizedLabelMarginConfig, ChipV2LabelConfig, ChipV2Label, IChipV2OptionsConfig, ChipV2Options, ChipV2 } from '@kit.ArkUI';
```

## activatedVibrancyMode

```TypeScript
activatedVibrancyMode?: VibrancyMode
```

设置组件激活状态下提亮压暗模式。设置后前景图标、文本做提亮或压暗，以提升通透材质背景下可读性。仅在中高算力设备上生效，可通过[uiMaterial.getGlobalMaterialLevel](arkts-arkui-uimaterial-getglobalmateriallevel-f.md)接口获取设备算力等级。默认值：VibrancyMode.DISABLED。当值为undefined时使用默认值。

**类型：** [VibrancyMode](arkts-arkui-vibrancymode-e-sys.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-IChipV2OptionsConfig-activatedVibrancyMode?: VibrancyMode--><!--Device-IChipV2OptionsConfig-activatedVibrancyMode?: VibrancyMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**系统接口：** 此接口为系统接口。
