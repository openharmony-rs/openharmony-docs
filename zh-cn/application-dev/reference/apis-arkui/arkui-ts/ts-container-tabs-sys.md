# Tabs (系统接口)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @Hu_ZeQi-->
<!--Designer: @Hu_ZeQi-->
<!--Tester: @gouyuanyuan-->
<!--Adviser: @Brilliantry_Rui-->

通过页签进行内容视图切换的容器组件，每个页签对应一个内容视图。适用于应用底部导航栏、顶部页签切换、侧边栏导航等需要在不同内容视图间快速切换的场景。使用Tabs组件可以简化多视图导航的实现，提升用户切换效率。

> **说明：**
>
> 该组件从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
>
> 当前页面仅包含本模块的系统接口，其他公开接口参见[Tabs](ts-container-tabs.md)。

## 属性

### enableSidebarImmersiveMaterial

enableSidebarImmersiveMaterial(value: Optional\<boolean\>)

设置侧边栏是否启用沉浸式材质，未通过该接口设置时，默认为false，侧边页签栏使用原有背景渲染。

> **说明：**
>
> - 仅当barStyle为TabBarStyle.SIDEBAR或TabBarStyle.SIDEBAR_ADAPTABLE、且页签栏以侧边栏形态展示时生效；其他形态下该属性不生效。
> 
> - 设置为true时，侧边页签栏应用超厚（[ULTRA_THICK](../arkts-apis-uimaterial.md#immersivestyle)）沉浸式材质，与使用沉浸式系统材质的系统组件（如Dialog、DatePicker）视觉风格一致；设置为false或不设置时，侧边页签栏使用原有背景渲染。
> 
> - barStyle为TabBarStyle.SIDEBAR_ADAPTABLE时，页签栏形态随容器宽度变化在侧边栏与底部页签栏之间切换，材质随形态自动应用与重置。

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | -------- | ---- | ---------- |
| value | Optional\<boolean\> | 是 | 侧边栏是否启用沉浸式材质。true表示侧边页签栏应用沉浸式材质，false表示侧边页签栏使用原有背景渲染。 |

## FloatingTabBarStyle

页签栏底部悬浮样式的配置选项。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**ArkTS-Dyn起始版本：** 26.0.0

**ArkTS-Sta起始版本：** 26.0.0

<!--Table: 20%; 20%; 8%; 8%; 44%-->
| 名称 | 类型 | 只读 | 可选 | 说明 |
| ------ | ------ | ---- | ---- | ---- |
| vibrancyMode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | 否 | 是 | 页签栏中选中页签内的文本和图标的提亮压暗模式。仅底部悬浮模式下生效。未设置该属性时，默认为VibrancyMode.DISABLED。该功能仅在设备算力为高或中时生效，低算力设备不生效，可通过[uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel)查询设备算力。<br/>**系统接口：** 此接口为系统接口。<br/>**ArkTS-Dyn起始版本：** 26.1.0<br/>**ArkTS-Sta起始版本：** 26.1.0 |

**示例：**

ArkTS-Dyn示例：

```ts
// xxx.ets
import { SymbolGlyphModifier, uiMaterial } from '@kit.ArkUI';

@Entry
@Component
struct TabsVibrancyExample {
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

  private buildTabBar(normal: Resource, selected: Resource, text: string): BottomTabBarStyle {
    return new BottomTabBarStyle({
      normal: new SymbolGlyphModifier(normal).fontColor([Color.Gray]),
      selected: new SymbolGlyphModifier(selected).fontColor([Color.Blue])
    }, text)
      .labelStyle({
        selectedColor: Color.Blue,
        unselectedColor: Color.Gray
      });
  }

  build() {
    Stack() {
      Tabs({ barPosition: BarPosition.End }) {
        TabContent()
          .tabBar(this.buildTabBar($r('sys.symbol.folder'), $r('sys.symbol.folder_fill'), 'Blue'))

        TabContent()
          .tabBar(this.buildTabBar($r('sys.symbol.bell'), $r('sys.symbol.bell_fill'), 'Green'))

        TabContent()
          .tabBar(this.buildTabBar($r('sys.symbol.person'), $r('sys.symbol.person_fill'), 'Orange'))
      }
      .barFloatingStyle({
        adaptToHandedness: true,
        systemMaterial: new uiMaterial.ImmersiveMaterial(
          {
            style: uiMaterial.ImmersiveStyle.ULTRA_THIN,
            applyShadow: true,
            interactive: true,
            lightEffect: { color: Color.White }
          }
        ),
        // 提亮压暗模式由按钮动态切换
        vibrancyMode: this.vibrancyMode
      })
      .barOverlap(true)
      .height('100%')
      Button(`Switch VibrancyMode (Current: ${this.getModeName(this.vibrancyMode)})`)
        .onClick(() => {
          this.nextMode();
        })
    }
    .width('100%')
    .height('100%')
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
  Tabs,
  TabContent,
  Button,
  Stack,
  BarPosition,
  BottomTabBarStyle,
  SymbolGlyphModifier,
  VibrancyMode,
  GradientDirection,
  Color,
  $r,
  Resource,
  uiMaterial,
} from '@kit.ArkUI';


@Entry
@Component
struct TabsVibrancyExample {
  @State vibrancyMode: VibrancyMode = VibrancyMode.AUTO;

  private getModeName(mode: VibrancyMode): string {
    if (mode === VibrancyMode.BRIGHTEN) { return 'BRIGHTEN'; }
    if (mode === VibrancyMode.DARKEN) { return 'DARKEN'; }
    if (mode === VibrancyMode.AUTO) { return 'AUTO'; }
    return 'DISABLED';
  }

  private nextMode(): void {
    if (this.vibrancyMode === VibrancyMode.AUTO) { this.vibrancyMode = VibrancyMode.BRIGHTEN; }
    else if (this.vibrancyMode === VibrancyMode.BRIGHTEN) { this.vibrancyMode = VibrancyMode.DARKEN; }
    else if (this.vibrancyMode === VibrancyMode.DARKEN) { this.vibrancyMode = VibrancyMode.DISABLED; }
    else { this.vibrancyMode = VibrancyMode.AUTO; }
  }

  private buildTabBar(normal: Resource, selected: Resource, text: string): BottomTabBarStyle {
    return new BottomTabBarStyle({
      normal: new SymbolGlyphModifier(normal).fontColor([Color.Gray]),
      selected: new SymbolGlyphModifier(selected).fontColor([Color.Blue])
    }, text)
      .labelStyle({
        selectedColor: Color.Blue,
        unselectedColor: Color.Gray
      });
  }

  build() {
    Stack() {
      Tabs({ barPosition: BarPosition.End }) {
        TabContent()
          .tabBar(this.buildTabBar($r('sys.symbol.folder'), $r('sys.symbol.folder_fill'), 'Blue'))
        TabContent()
          .tabBar(this.buildTabBar($r('sys.symbol.bell'), $r('sys.symbol.bell_fill'), 'Green'))
        TabContent()
          .tabBar(this.buildTabBar($r('sys.symbol.person'), $r('sys.symbol.person_fill'), 'Orange'))
      }
      .barFloatingStyle({
        adaptToHandedness: true,
        systemMaterial: new uiMaterial.ImmersiveMaterial(
          {
            style: uiMaterial.ImmersiveStyle.ULTRA_THIN,
            applyShadow: true,
            interactive: true,
            lightEffect: { color: Color.White }
          }
        ),
        // 提亮压暗模式由按钮动态切换
        vibrancyMode: this.vibrancyMode
      })
      .barOverlap(true)
      .height('100%')
      Button(`Switch VibrancyMode (Current: ${this.getModeName(this.vibrancyMode)})`)
        .onClick((): void => { this.nextMode(); })
    }
    .width('100%')
    .height('100%')
    .linearGradient({
      direction: GradientDirection.Right,
      colors: [['#C6FFDD', 0.0], ['#FBD786', 0.5], ['#F7797D', 1.0]]
    })
  }
}
```

![tabs-vibrancy-mode.gif](figures/tabs-vibrancy-mode.gif)
