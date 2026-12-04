# SymbolGlyph (系统接口)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @hddgzw-->
<!--Designer: @xiangyuan6-->
<!--Tester: @jiaoaozihao-->
<!--Adviser: @Brilliantry_Rui-->

SymbolGlyph组件用于显示系统预置的图标小符号，支持设置颜色、大小、粗细、渲染策略、动效策略等样式属性，适用于需要在应用中展示系统图标的场景，如导航栏图标、按钮图标、状态指示图标等。相比使用图片资源，SymbolGlyph具有体积小、可动态着色、支持动效等优势。

> **说明：**
>
> - 本模块同时支持ArkTS-Dyn、ArkTS-Sta。
>
> - 该组件从API version 11开始支持。后续版本的新增接口，采用上角标或“起始版本”字段单独标记接口的起始版本。
>
> - 当前页面仅包含本模块的系统接口，其他公开接口参见[SymbolGlyph](ts-basic-components-symbolGlyph.md)。

## 属性

支持[通用属性](ts-component-general-attributes.md)，不支持文本通用属性，系统接口属性如下：

### vibrancyMode

vibrancyMode(mode: VibrancyMode \| undefined)

设置图标内容的提亮压暗模式，用于提升半透明材质背景下的可读性。未调用该接口时，默认值为VibrancyMode.DISABLED，不应用提亮或压暗效果。在同一组件节点上，vibrancyMode与[advancedBlendMode](ts-universal-attributes-image-effect-sys.md#advancedblendmode)、[blendMode](ts-universal-attributes-image-effect.md#blendmode23)存在冲突，不应同时设置。将vibrancyMode与上述混合模式属性分别设置在不同组件节点上时，不存在该冲突。ArkTS-Dyn下对应的接口为[advancedBlendMode](ts-universal-attributes-image-effect-sys.md#advancedblendmode13)和[blendMode](ts-universal-attributes-image-effect.md#blendmode11)。

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ------ | ---- | ------------------------------------------------------------ |
| mode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) \| undefined | 是 | 设置SymbolGlyph组件的提亮压暗模式，用于提升半透明材质背景下的可读性，支持动态修改。需要自动选择提亮或压暗效果时，使用AUTO，优先跟随自身或祖先组件可自动反色的系统材质取色结果，否则跟随控件的深浅色模式；需要提升深色背景下的可读性时，使用BRIGHTEN固定提亮；需要提升浅色背景下的可读性时，使用DARKEN固定压暗；需要关闭效果时，使用DISABLED。<br/>取值范围：VibrancyMode.DISABLED、VibrancyMode.AUTO、VibrancyMode.BRIGHTEN、VibrancyMode.DARKEN、undefined。<br/>**说明：**<br/>传入undefined时，不应用提亮或压暗效果；已启用的效果将关闭。<br/>该效果在高算力和中算力设备上生效，低算力设备上不生效。可通过[uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel)获取设备算力等级，高算力和中算力设备分别对应[MaterialLevel](../arkts-apis-uimaterial.md#materiallevel)的EXQUISITE和GENTLE。 |

**示例：**

本示例在黄绿渐变背景上展示图标的提亮、压暗和自动模式效果。单击星形图标，可按AUTO、BRIGHTEN、DARKEN、DISABLED的顺序循环切换模式，界面同步显示当前模式名称。请在高算力或中算力设备上运行。

本示例未配置可自动反色的系统材质，AUTO跟随控件的深浅色模式，深色模式时提亮，浅色模式时压暗。若自身或祖先组件的系统材质能够自动反色，AUTO优先跟随材质取色结果，具体规则参见[VibrancyMode](ts-appendix-enums-sys.md#vibrancymode)。

ArkTS-Dyn示例：

```ts
// xxx.ets
@Entry
@Component
struct SymbolGlyphVibrancyExample {
  @State currentMode: VibrancyMode | undefined = VibrancyMode.AUTO;
  @State modeLabel: string = 'AUTO';

  private getModeName(mode: VibrancyMode | undefined): string {
    if (mode === VibrancyMode.BRIGHTEN) {
      return 'BRIGHTEN';
    }
    if (mode === VibrancyMode.DARKEN) {
      return 'DARKEN';
    }
    if (mode === VibrancyMode.AUTO) {
      return 'AUTO';
    }
    if (mode === VibrancyMode.DISABLED) {
      return 'DISABLED';
    }
    return 'undefined';
  }

  private nextMode(): void {
    if (this.currentMode === VibrancyMode.AUTO) {
      this.currentMode = VibrancyMode.BRIGHTEN;
    } else if (this.currentMode === VibrancyMode.BRIGHTEN) {
      this.currentMode = VibrancyMode.DARKEN;
    } else if (this.currentMode === VibrancyMode.DARKEN) {
      this.currentMode = VibrancyMode.DISABLED;
    } else {
      this.currentMode = VibrancyMode.AUTO;
    }
    this.modeLabel = this.getModeName(this.currentMode);
  }

  build() {
    Column({ space: 24 }) {
      Row({ space: 12 }) {
        SymbolGlyph($r('sys.symbol.sun_max'))
          .fontSize(48)
          .fontColor(['#333333'])
          .vibrancyMode(VibrancyMode.BRIGHTEN)

        Text('BRIGHTEN（提亮）')
          .fontSize(16)
          .fontColor('#333333')
      }

      Row({ space: 12 }) {
        SymbolGlyph($r('sys.symbol.moon_circle_fill'))
          .fontSize(48)
          .fontColor(['#333333'])
          .vibrancyMode(VibrancyMode.DARKEN)

        Text('DARKEN（压暗）')
          .fontSize(16)
          .fontColor('#333333')
      }

      Row({ space: 12 }) {
        SymbolGlyph($r('sys.symbol.ohos_wifi'))
          .fontSize(48)
          .fontColor(['#333333'])
          .vibrancyMode(VibrancyMode.AUTO)

        Text('AUTO（自动）')
          .fontSize(16)
          .fontColor('#333333')
      }

      SymbolGlyph($r('sys.symbol.ohos_star'))
        .fontSize(48)
        .fontColor(['#333333'])
        .vibrancyMode(this.currentMode)
        .onClick(() => {
          this.nextMode();
        })

      Text(`当前模式: ${this.modeLabel}（点击星形图标切换）`)
        .fontSize(16)
        .fontColor('#333333')
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
    .linearGradient({
      direction: GradientDirection.Right,
      colors: [['#C6FFDD', 0.0], ['#FBD786', 0.5], ['#F7797D', 1.0]]
    })
  }
}
```

ArkTS-Sta示例：

```ts
// xxx.ets
'use static'

import {
  Entry, Component, State, Column, ColumnOptions, Row, RowOptions, Text, SymbolGlyph, $r, FlexAlign, GradientDirection, VibrancyMode
} from '@kit.ArkUI';

const SYMBOL_COL_OPTS: ColumnOptions = {space: 24};
const SYMBOL_ROW_OPTS: RowOptions = {space: 12};

@Entry
@Component
struct SymbolGlyphVibrancyExample {
  @State currentMode: VibrancyMode | undefined = VibrancyMode.AUTO;
  @State modeLabel: string = 'AUTO';

  private getModeName(mode: VibrancyMode | undefined): string {
    if (mode === VibrancyMode.BRIGHTEN) {
      return 'BRIGHTEN';
    }
    if (mode === VibrancyMode.DARKEN) {
      return 'DARKEN';
    }
    if (mode === VibrancyMode.AUTO) {
      return 'AUTO';
    }
    if (mode === VibrancyMode.DISABLED) {
      return 'DISABLED';
    }
    return 'undefined';
  }

  private nextMode(): void {
    if (this.currentMode === VibrancyMode.AUTO) {
      this.currentMode = VibrancyMode.BRIGHTEN;
    } else if (this.currentMode === VibrancyMode.BRIGHTEN) {
      this.currentMode = VibrancyMode.DARKEN;
    } else if (this.currentMode === VibrancyMode.DARKEN) {
      this.currentMode = VibrancyMode.DISABLED;
    } else {
      this.currentMode = VibrancyMode.AUTO;
    }
    this.modeLabel = this.getModeName(this.currentMode);
  }

  build() {
    Column(SYMBOL_COL_OPTS) {
      Row(SYMBOL_ROW_OPTS) {
        SymbolGlyph($r('sys.symbol.sun_max'))
          .fontSize(48)
          .fontColor(['#333333'])
          .vibrancyMode(VibrancyMode.BRIGHTEN)

        Text('BRIGHTEN（提亮）')
          .fontSize(16)
          .fontColor('#333333')
      }

      Row(SYMBOL_ROW_OPTS) {
        SymbolGlyph($r('sys.symbol.moon_circle_fill'))
          .fontSize(48)
          .fontColor(['#333333'])
          .vibrancyMode(VibrancyMode.DARKEN)

        Text('DARKEN（压暗）')
          .fontSize(16)
          .fontColor('#333333')
      }

      Row(SYMBOL_ROW_OPTS) {
        SymbolGlyph($r('sys.symbol.ohos_wifi'))
          .fontSize(48)
          .fontColor(['#333333'])
          .vibrancyMode(VibrancyMode.AUTO)

        Text('AUTO（自动）')
          .fontSize(16)
          .fontColor('#333333')
      }

      SymbolGlyph($r('sys.symbol.ohos_star'))
        .fontSize(48)
        .fontColor(['#333333'])
        .vibrancyMode(this.currentMode)
        .onClick(() => {
          this.nextMode();
        })

      Text(`当前模式: ${this.modeLabel}（点击星形图标切换）`)
        .fontSize(16)
        .fontColor('#333333')
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
    .linearGradient({
      direction: GradientDirection.Right,
      colors: [['#C6FFDD', 0.0], ['#FBD786', 0.5], ['#F7797D', 1.0]]
    })
  }
}
```

![SymbolGlyph提亮压暗模式切换效果](figures/symbol-glyph-vibrancy-mode.gif)
