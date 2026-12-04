# SymbolGlyph

The **SymbolGlyph** component is used to display system preset symbol glyphs. It supports setting style attributes such as color, size, font weight, rendering strategy, and effect strategy, and is applicable to scenarios where system icons need to be displayed in an application, such as navigation bar icons, button icons, and status indicator icons. Compared with using image resources, **SymbolGlyph** offers advantages such as a smaller size, dynamic coloring, and animation support.<!--RP1--><!--RP1End-->

> **NOTE:** 
> 
> - This component is supported since API version 11. Newly added APIs will be marked with a superscript to indicate their

## Child Components

Not supported

## SymbolGlyph

```TypeScript
SymbolGlyph(value?: Resource)
```

Defines the constructor of SymbolGlyph.

**Since:** 11

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

**Widget capability:** This API can be used in ArkTS widgets since API version 12.

<!--Device-SymbolGlyphInterface-(value?: Resource): SymbolGlyphAttribute--><!--Device-SymbolGlyphInterface-(value?: Resource): SymbolGlyphAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| value | [Resource](../arkts-apis/arkts-arkui-resource-t.md) | No | Resource name of the SymbolGlyph component, for example, $r('sys.symbol.ohos_wifi'). If it is not passed in, no icon is displayed. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [AppearSymbolEffect](arkts-arkui-symbolglyph-comp-appearsymboleffect-c.md) | Inherits from **SymbolEffect**. |
| [BounceSymbolEffect](arkts-arkui-symbolglyph-comp-bouncesymboleffect-c.md) | Inherits from **SymbolEffect**. |
| [DisappearSymbolEffect](arkts-arkui-symbolglyph-comp-disappearsymboleffect-c.md) | Inherits from **SymbolEffect**. |
| [HierarchicalSymbolEffect](arkts-arkui-symbolglyph-comp-hierarchicalsymboleffect-c.md) | Inherits from **SymbolEffect**. |
| [PulseSymbolEffect](arkts-arkui-symbolglyph-comp-pulsesymboleffect-c.md) | Inherits from **SymbolEffect**. |
| [ReplaceSymbolEffect](arkts-arkui-symbolglyph-comp-replacesymboleffect-c.md) | Inherits from **SymbolEffect**. |
| [ScaleSymbolEffect](arkts-arkui-symbolglyph-comp-scalesymboleffect-c.md) | Inherits from **SymbolEffect**. |
| [SymbolEffect](arkts-arkui-symbolglyph-comp-symboleffect-c.md) | Defines the **SymbolEffect** class. |
| [SymbolGlyphAttribute](arkts-arkui-symbolglyph-comp-attribute.md#symbolglyphattribute) | The [universal attributes](arkts-arkui-common-comp-commonmethod-c.md) are supported. For text attributes, only the following attributes are supported. |

### Enums

| Name | Description |
| --- | --- |
| [EffectDirection](arkts-arkui-symbolglyph-comp-effectdirection-e.md) | The direction type of symbol effect. |
| [EffectFillStyle](arkts-arkui-symbolglyph-comp-effectfillstyle-e.md) | The fill style of symbol effect. |
| [EffectScope](arkts-arkui-symbolglyph-comp-effectscope-e.md) | The scope type of the symbol effect. |
| [ReplaceEffectType](arkts-arkui-symbolglyph-comp-replaceeffecttype-e.md) | Enumerates symbol replacement effect types. |
| [SymbolEffectStrategy](arkts-arkui-symbolglyph-comp-symboleffectstrategy-e.md) | Enumerates symbol effect types. Once applied, the symbol effect becomes active instantly, eliminating the need for triggering. |
| [SymbolRenderingStrategy](arkts-arkui-symbolglyph-comp-symbolrenderingstrategy-e.md) | Enumerates the rendering modes. |
