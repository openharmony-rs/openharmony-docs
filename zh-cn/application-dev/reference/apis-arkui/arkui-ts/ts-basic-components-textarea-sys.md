# TextArea (系统接口)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @jiaxiaguang-->
<!--Designer: @xiangyuan6-->
<!--Tester: @jiaoaozihao-->
<!--Adviser: @Brilliantry_Rui-->

多行文本输入框组件，支持通过语音按钮等系统接口扩展输入能力，适用于需要用户输入多行文本的场景，如评论区留言、表单填写、笔记编辑等，能够提升用户输入效率，降低手动输入成本。

> **说明：**
>
> - 本模块同时支持ArkTS-Dyn、ArkTS-Sta。
>
> - 该组件从API version 7开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
>
> - 当前页面仅包含本模块的系统接口，其他公开接口参见[TextArea](ts-basic-components-textarea.md)。

## 属性

除支持[通用属性](ts-component-general-attributes.md)外，还支持以下系统接口属性：

### voiceButton<sup>23+</sup>

voiceButton(options: Optional\<VoiceButtonOptions\>)

设置语音输入按钮选项。

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**原子化服务API（仅ArkTS-Dyn）：** 从API version 23开始，该接口支持在原子化服务中使用。

**ArkTS-Dyn起始版本：** 23

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ----- | ----- | ---- | ---- |
| options | [Optional](ts-universal-attributes-custom-property.md#optionalt)<[VoiceButtonOptions](./ts-text-common-sys.md#voicebuttonoptions23)> | 是  | 语音按钮选项参数，用于配置输入框的语音输入按钮功能。该参数为 Optional 类型，若不指定具体选项值，则使用系统默认的语音按钮配置。 |

**示例：**

该示例通过配置voiceButton接口，为输入框启用语音输入按钮。

从API version 23开始，新增[voiceButton](#voicebutton23)接口。

```ts
// xxx.ets
@Entry
@Component
struct TextAreaExample {

  build() {
    Column() {
      TextArea().voiceButton({enabled: true})
    }
  }
}
```

### vibrancyMode

vibrancyMode(mode: VibrancyMode \| undefined)

设置多行文本输入框的提亮压暗模式，用于提升半透明材质背景下的可读性。未调用该接口时，默认值为VibrancyMode.DISABLED，不应用提亮或压暗效果。在同一组件节点上，vibrancyMode与[advancedBlendMode](ts-universal-attributes-image-effect-sys.md#advancedblendmode)、[blendMode](ts-universal-attributes-image-effect.md#blendmode23)存在冲突，不应同时设置。将vibrancyMode与上述混合模式属性分别设置在不同组件节点上时，不存在该冲突。ArkTS-Dyn下对应的接口为[advancedBlendMode](ts-universal-attributes-image-effect-sys.md#advancedblendmode13)和[blendMode](ts-universal-attributes-image-effect.md#blendmode11)。

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ------ | ---- | ------------------------------------------------------------ |
| mode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) \| undefined | 是 | 设置TextArea组件文本内容的提亮压暗模式，用于提升半透明材质背景下的可读性，支持动态修改。需要自动选择提亮或压暗效果时，使用AUTO，优先跟随自身或祖先组件可自动反色的系统材质取色结果，否则跟随控件的深浅色模式；需要提升深色背景下的可读性时，使用BRIGHTEN固定提亮；需要提升浅色背景下的可读性时，使用DARKEN固定压暗；需要关闭效果时，使用DISABLED。<br/>取值范围：VibrancyMode.DISABLED、VibrancyMode.AUTO、VibrancyMode.BRIGHTEN、VibrancyMode.DARKEN、undefined。<br/>**说明：**<br/>传入undefined时，不应用提亮或压暗效果；已启用的效果将关闭。<br/>该效果在高算力和中算力设备上生效，低算力设备上不生效。可通过[uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel)获取设备算力等级，高算力和中算力设备分别对应[MaterialLevel](../arkts-apis-uimaterial.md#materiallevel)的EXQUISITE和GENTLE。 |

**示例：**

本示例在黄绿渐变背景上展示多行文本输入框的提亮、压暗和自动模式效果。单击显示当前模式的输入框，可按AUTO、BRIGHTEN、DARKEN、DISABLED的顺序循环切换模式，界面同步显示当前模式名称。请在高算力或中算力设备上运行。

本示例未配置可自动反色的系统材质，AUTO跟随控件的深浅色模式，深色模式时提亮，浅色模式时压暗。若自身或祖先组件的系统材质能够自动反色，AUTO优先跟随材质取色结果，具体规则参见[VibrancyMode](ts-appendix-enums-sys.md#vibrancymode)。

ArkTS-Dyn示例：

```ts
// xxx.ets
'use static'

import {
  Entry, Component, State, Column, ColumnOptions, TextArea, FlexAlign, GradientDirection, VibrancyMode
} from '@kit.ArkUI';

const TEXTAREA_COL_OPTS: ColumnOptions = {space:20};

@Entry
@Component
struct TextAreaVibrancyExample {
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
    Column(TEXTAREA_COL_OPTS) {
      TextArea({ text: '提亮模式' })
        .fontSize(20)
        .fontColor('#333333')
        .vibrancyMode(VibrancyMode.BRIGHTEN)

      TextArea({ text: '压暗模式' })
        .fontSize(20)
        .fontColor('#333333')
        .vibrancyMode(VibrancyMode.DARKEN)

      TextArea({ text: '自动模式' })
        .fontSize(20)
        .fontColor('#333333')
        .vibrancyMode(VibrancyMode.AUTO)

      TextArea({ text: `当前模式: ${this.modeLabel}（点击切换）` })
        .fontSize(20)
        .fontColor('#333333')
        .vibrancyMode(this.currentMode)
        .onClick(() => {
          this.nextMode();
        })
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
import { Entry, Component, State, Column, TextArea, FlexAlign, GradientDirection, VibrancyMode } from '@kit.ArkUI';

@Entry
@Component
struct TextAreaVibrancyExample {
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
    Column({ space: 20 }) {
      TextArea({ text: '提亮模式' })
        .fontSize(20)
        .fontColor('#333333')
        .vibrancyMode(VibrancyMode.BRIGHTEN)

      TextArea({ text: '压暗模式' })
        .fontSize(20)
        .fontColor('#333333')
        .vibrancyMode(VibrancyMode.DARKEN)

      TextArea({ text: '自动模式' })
        .fontSize(20)
        .fontColor('#333333')
        .vibrancyMode(VibrancyMode.AUTO)

      TextArea({ text: `当前模式: ${this.modeLabel}（点击切换）` })
        .fontSize(20)
        .fontColor('#333333')
        .vibrancyMode(this.currentMode)
        .onClick(() => {
          this.nextMode();
        })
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

![TextArea提亮压暗模式切换效果](figures/textarea-vibrancy-mode.gif)
