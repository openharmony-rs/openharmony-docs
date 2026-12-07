# Button (系统接口)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @liyi0309-->
<!--Designer: @liyi0309-->
<!--Tester: @lxl007-->
<!--Adviser: @Brilliantry_Rui-->

按钮组件，可快速创建不同样式的按钮。

> **说明：**
>
> - 本模块同时支持ArkTS-Dyn、ArkTS-Sta。
>
> - 该组件从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
>
> - 当前页面仅包含本模块的系统接口，其他公开接口参见[Button](ts-basic-components-button.md)。
>

## 属性

除支持[通用属性](ts-component-general-attributes.md)外，还支持以下属性：

### vibrancyMode

vibrancyMode(mode: VibrancyMode)

设置按钮文本的提亮压暗模式。未设置该属性时，默认为VibrancyMode.DISABLED。该功能仅在设备算力为高或中时生效，低算力设备不生效，可通过[uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel)查询设备算力。

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| mode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | 是 | 按钮文本的提亮压暗模式。 |

**示例：**

ArkTS-Dyn示例：

```ts
// xxx.ets
@Entry
@Component
struct ButtonVibrancyExample {
  @State vibrancyMode: VibrancyMode = VibrancyMode.AUTO;

  private getModeName(mode: VibrancyMode): string {
    if (mode === VibrancyMode.BRIGHTEN) {
      return 'BRIGHTEN';
    }
    if (mode === VibrancyMode.DARKEN) {
      return 'DARKEN';
    }
    if (mode === VibrancyMode.AUTO) {
      return 'AUTO';
    }
    return 'DISABLED';
  }

  private nextMode(): void {
    if (this.vibrancyMode === VibrancyMode.AUTO) {
      this.vibrancyMode = VibrancyMode.BRIGHTEN;
    } else if (this.vibrancyMode === VibrancyMode.BRIGHTEN) {
      this.vibrancyMode = VibrancyMode.DARKEN;
    } else if (this.vibrancyMode === VibrancyMode.DARKEN) {
      this.vibrancyMode = VibrancyMode.DISABLED;
    } else {
      this.vibrancyMode = VibrancyMode.AUTO;
    }
  }

  build() {
    Column({ space: 20 }) {
      Button('Brighten', { buttonStyle: ButtonStyleMode.NORMAL })
        .vibrancyMode(VibrancyMode.BRIGHTEN)

      Button('Darken', { buttonStyle: ButtonStyleMode.NORMAL })
        .vibrancyMode(VibrancyMode.DARKEN)

      Button('Auto', { buttonStyle: ButtonStyleMode.NORMAL })
        .vibrancyMode(VibrancyMode.AUTO)

      Button(`Current: ${this.getModeName(this.vibrancyMode)} (Click to switch)`,
        { buttonStyle: ButtonStyleMode.NORMAL })
        .vibrancyMode(this.vibrancyMode)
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
import {
  Entry,
  Component,
  State,
  Button,
  Column,
  ColumnOptions,
  FlexAlign,
  GradientDirection,
  ButtonStyleMode,
  VibrancyMode,
} from '@kit.ArkUI';

@Entry
@Component
struct ButtonVibrancyExample {
  @State vibrancyMode: VibrancyMode = VibrancyMode.AUTO;

  private getModeName(mode: VibrancyMode): string {
    if (mode === VibrancyMode.BRIGHTEN) {
      return 'BRIGHTEN';
    }
    if (mode === VibrancyMode.DARKEN) {
      return 'DARKEN';
    }
    if (mode === VibrancyMode.AUTO) {
      return 'AUTO';
    }
    return 'DISABLED';
  }

  private nextMode(): void {
    if (this.vibrancyMode === VibrancyMode.AUTO) {
      this.vibrancyMode = VibrancyMode.BRIGHTEN;
    } else if (this.vibrancyMode === VibrancyMode.BRIGHTEN) {
      this.vibrancyMode = VibrancyMode.DARKEN;
    } else if (this.vibrancyMode === VibrancyMode.DARKEN) {
      this.vibrancyMode = VibrancyMode.DISABLED;
    } else {
      this.vibrancyMode = VibrancyMode.AUTO;
    }
  }

  build() {
    Column({ space: 20 } as ColumnOptions) {
      Button('Brighten', { buttonStyle: ButtonStyleMode.NORMAL })
        .vibrancyMode(VibrancyMode.BRIGHTEN)

      Button('Darken', { buttonStyle: ButtonStyleMode.NORMAL })
        .vibrancyMode(VibrancyMode.DARKEN)

      Button('Auto', { buttonStyle: ButtonStyleMode.NORMAL })
        .vibrancyMode(VibrancyMode.AUTO)

      Button(`Current: ${this.getModeName(this.vibrancyMode)} (Click to switch)`,
        { buttonStyle: ButtonStyleMode.NORMAL })
        .vibrancyMode(this.vibrancyMode)
        .onClick((): void => {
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

![button-vibrancy-mode.gif](figures/button-vibrancy-mode.gif)
