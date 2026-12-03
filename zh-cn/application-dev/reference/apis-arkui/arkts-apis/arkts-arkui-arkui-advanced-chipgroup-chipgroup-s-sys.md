# ChipGroup（系统接口）

```TypeScript
export declare struct ChipGroup
```

创建ChipGroup组件。

> **说明：** 
> 
> 1. 对于**selectedIndexes**和**multiple**接口，当**multiple**设置为**false**时，若未传入
> **selectedIndexes**，默认选中第一个Chip。若传入的**selectedIndexes**包含多个元素，默认选中第一个索引处的Chip。
> 
> 2. 使用**suffix**接口时，必须导入**IconGroupSuffix**接口。若未传入，**suffix**为空。
> 
> 3. 图标填充颜色（**fillColor**和**activatedFillColor**）应与字体颜色（**fontColor**）保持一致。若需要不同的颜色，请在传入[ChipGroupItemOptions](arkts-arkui-arkui-advanced-chipgroup-chipgroupitemoptions-i.md)时使用**prefixSymbol**。

**起始版本：** 12

**装饰器类型：** @Component

<!--Device-unnamed-export declare struct ChipGroup--><!--Device-unnamed-export declare struct ChipGroup-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { IconOptions, LabelOptions as ChipItemLabelOptions, ChipGroupItemOptions, ChipItemStyle, ChipGroupSpaceOptions, IconItemOptions, IconGroupSuffix, ChipGroup, SuffixImageIconOptions, SymbolItemOptions } from '@kit.ArkUI';
```

## activatedVibrancyMode

```TypeScript
activatedVibrancyMode?: VibrancyMode
```

设置组件激活状态下提亮压暗模式。设置后前景图标、文本做提亮或压暗，以提升通透材质背景下可读性。仅在中高算力设备上生效，可通过[uiMaterial.getGlobalMaterialLevel](arkts-arkui-uimaterial-getglobalmateriallevel-f.md)接口获取设备算力等级。默认值：VibrancyMode.DISABLED。当值为undefined时使用默认值。

**类型：** [VibrancyMode](arkts-arkui-vibrancymode-e-sys.md)

**起始版本：** 26.1.0

**装饰器类型：** @Prop

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ChipGroup-activatedVibrancyMode?: VibrancyMode--><!--Device-ChipGroup-activatedVibrancyMode?: VibrancyMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**系统接口：** 此接口为系统接口。
