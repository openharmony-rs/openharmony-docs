# SymbolGlyph

SymbolGlyph组件用于显示系统预置的图标小符号，支持设置颜色、大小、粗细、渲染策略、动效策略等样式属性，适用于需要在应用中展示系统图标的场景，如导航栏图标、按钮图标、状态指示图标等。相比使用图片资源，SymbolGlyph具有体积小、可动态着色、支持动效等优势。<!--RP1--><!--RP1End-->

> **说明：** 
> 
> - 该组件从API version 11开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 子组件

不支持子组件。

## SymbolGlyph

```TypeScript
SymbolGlyph(value?: Resource)
```

定义SymbolGlyph组件构造函数。

**起始版本：** 11

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本12开始，该接口支持在ArkTS卡片中使用。

<!--Device-SymbolGlyphInterface-(value?: Resource): SymbolGlyphAttribute--><!--Device-SymbolGlyphInterface-(value?: Resource): SymbolGlyphAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Resource](../arkts-apis/arkts-arkui-resource-t.md) | 否 | SymbolGlyph组件的资源名，如 $r('sys.symbol.ohos_wifi')。不传入时不显示图标。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [AppearSymbolEffect](arkts-arkui-symbolglyph-comp-appearsymboleffect-c.md) | AppearSymbolEffect继承自父类SymbolEffect。 |
| [BounceSymbolEffect](arkts-arkui-symbolglyph-comp-bouncesymboleffect-c.md) | BounceSymbolEffect继承自父类SymbolEffect。 |
| [DisappearSymbolEffect](arkts-arkui-symbolglyph-comp-disappearsymboleffect-c.md) | DisappearSymbolEffect继承自父类SymbolEffect。 |
| [HierarchicalSymbolEffect](arkts-arkui-symbolglyph-comp-hierarchicalsymboleffect-c.md) | HierarchicalSymbolEffect继承自父类SymbolEffect。 |
| [PulseSymbolEffect](arkts-arkui-symbolglyph-comp-pulsesymboleffect-c.md) | PulseSymbolEffect继承自父类SymbolEffect，脉冲动效。 |
| [ReplaceSymbolEffect](arkts-arkui-symbolglyph-comp-replacesymboleffect-c.md) | ReplaceSymbolEffect继承自父类SymbolEffect。 |
| [ScaleSymbolEffect](arkts-arkui-symbolglyph-comp-scalesymboleffect-c.md) | ScaleSymbolEffect继承自父类SymbolEffect。 |
| [SymbolEffect](arkts-arkui-symbolglyph-comp-symboleffect-c.md) | 定义SymbolEffect类。 |
| [SymbolGlyphAttribute](arkts-arkui-symbolglyph-comp-attribute.md) | 支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)，不支持文本通用属性，仅支持以下特有属性： |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [EffectDirection](arkts-arkui-symbolglyph-comp-effectdirection-e.md) | 动效方向的枚举值。 |
| [EffectFillStyle](arkts-arkui-symbolglyph-comp-effectfillstyle-e.md) | EffectFillStyle的枚举值。 |
| [EffectScope](arkts-arkui-symbolglyph-comp-effectscope-e.md) | EffectScope的枚举值。 |
| [ReplaceEffectType](arkts-arkui-symbolglyph-comp-replaceeffecttype-e.md) | 替换动效类型的枚举值。 |
| [SymbolEffectStrategy](arkts-arkui-symbolglyph-comp-symboleffectstrategy-e.md) | 动效类型的枚举值。设置动效后，动效启动即生效，无需触发。 |
| [SymbolRenderingStrategy](arkts-arkui-symbolglyph-comp-symbolrenderingstrategy-e.md) | 渲染模式的枚举值。 |
