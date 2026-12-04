# MultiCapsuleSegmentButtonV2（系统接口）

```TypeScript
export declare struct MultiCapsuleSegmentButtonV2
```

创建多选胶囊型分段按钮。

**起始版本：** 18

**装饰器类型：** @ComponentV2

<!--Device-unnamed-export declare struct MultiCapsuleSegmentButtonV2--><!--Device-unnamed-export declare struct MultiCapsuleSegmentButtonV2-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { SegmentButtonV2ItemOptions, OnSelectedIndexChange, OnSelectedIndexesChange, SegmentButtonV2Item, SegmentButtonV2Items, TabSegmentButtonV2, CapsuleSegmentButtonV2, SegmentButtonV2InteractionMode, MultiCapsuleSegmentButtonV2 } from '@kit.ArkUI';
```

## selectedVibrancyMode

```TypeScript
readonly selectedVibrancyMode?: VibrancyMode
```

设置选中态的提亮压暗模式。设置后选中态背板和前景设计元素（图标/文本）做提亮或压暗，以提升通透材质背景下可读性。仅在中高算力设备上生效，可通过[uiMaterial.getGlobalMaterialLevel](arkts-arkui-uimaterial-getglobalmateriallevel-f.md)接口获取设备算力等级。默认值：VibrancyMode.DISABLED。当值未配置、undefined或无效时使用默认值。

**类型：** [VibrancyMode](arkts-arkui-vibrancymode-e-sys.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-MultiCapsuleSegmentButtonV2-readonly selectedVibrancyMode?: VibrancyMode--><!--Device-MultiCapsuleSegmentButtonV2-readonly selectedVibrancyMode?: VibrancyMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**系统接口：** 此接口为系统接口。
