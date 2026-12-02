# Navigation (系统接口)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @tsj_20201-->
<!--Designer: @fangzhiyuan1-->
<!--Tester: @gouyuanyuan-->
<!--Adviser: @Brilliantry_Rui-->

Navigation组件是路由导航的根视图容器，一般作为Page页面的根容器使用，其内部默认包含了标题栏、内容区和工具栏，其中内容区默认首页显示导航内容（Navigation的子组件）或非首页显示（[NavDestination](ts-basic-components-navdestination.md)的子组件），首页和非首页通过路由进行切换。

> **说明：**
>
> - 本模块同时支持ArkTS-Dyn、ArkTS-Sta。
>
> - 该组件从API version 8开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
>
> - 当前页面仅包含本模块的系统接口，其他公开接口参见[Navigation](ts-basic-components-navigation.md)。
>

## NavigationTitleOptions

标题栏选项。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

<!--Table: 20%; 20%; 8%; 8%; 44%-->
| 名称 | 类型 | 只读 | 可选 | 说明 |
| ------ | ------ | ---- | ---- | ---- |
| vibrancyMode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | 否 | 是 | 标题栏内文本和图标的提亮压暗模式。未设置该属性时，默认为VibrancyMode.DISABLED。该功能仅在设备算力为高或中时生效，低算力设备不生效，可通过[uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel)查询设备算力。<br/>**系统接口：** 此接口为系统接口。<br/>**ArkTS-Dyn起始版本：** 26.1.0<br/>**ArkTS-Sta起始版本：** 26.1.0 |

**示例：**

ArkTS-Dyn示例：

```ts
// xxx.ets
import { SymbolGlyphModifier, uiMaterial } from '@kit.ArkUI';

function BuildMenu(): Array<NavigationMenuItem> {
  return [
    {
      value: 'menu1',
      symbolIcon: new SymbolGlyphModifier($r('sys.symbol.ohos_circle'))
    },
    {
      value: 'menu2',
      symbolIcon: new SymbolGlyphModifier($r('sys.symbol.ohos_star'))
    },
  ]
}

@Entry
@Component
struct NavigationVibrancyDemo {
  private stack: NavPathStack = new NavPathStack();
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
    Stack() {
      Navigation(this.stack)
      .width('100%')
      .layoutWeight(1)
      .title({ main: 'Main Title', sub: 'Sub Title' }, {
        systemMaterial: new uiMaterial.ImmersiveMaterial({
          style: uiMaterial.ImmersiveStyle.ULTRA_THIN,
          colorInvert: true,
          interactive: true,
          lightEffect: {}
        }),
        barStyle: BarStyle.STACK,
        // 提亮压暗模式由按钮动态切换
        vibrancyMode: this.vibrancyMode
      })
      .titleMode(NavigationTitleMode.Mini)
      .hideBackButton(false)
      .menus(BuildMenu())
      Button(`Switch VibrancyMode (Current: ${this.getModeName(this.vibrancyMode)})`)
        .margin(10)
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
  Navigation,
  NavPathStack,
  Button,
  Stack,
  NavigationMenuItem,
  SymbolGlyphModifier,
  BarStyle,
  NavigationTitleMode,
  VibrancyMode,
  GradientDirection,
  $r,
  uiMaterial,
} from '@kit.ArkUI';


function BuildMenu(): Array<NavigationMenuItem> {
  return [
    { value: 'menu1', symbolIcon: new SymbolGlyphModifier($r('sys.symbol.ohos_circle')) },
    { value: 'menu2', symbolIcon: new SymbolGlyphModifier($r('sys.symbol.ohos_star')) },
  ]
}

@Entry
@Component
struct NavigationVibrancyDemo {
  stack: NavPathStack = new NavPathStack();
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

  build() {
    Stack() {
      Navigation(this.stack)
        .width('100%')
        .layoutWeight(1)
        .title({ main: 'Main Title', sub: 'Sub Title' }, {
          systemMaterial: new uiMaterial.ImmersiveMaterial({
            style: uiMaterial.ImmersiveStyle.ULTRA_THIN,
            colorInvert: true,
            interactive: true,
            lightEffect: {}
          }),
          barStyle: BarStyle.STACK,
          // 提亮压暗模式由按钮动态切换
          vibrancyMode: this.vibrancyMode
        })
        .titleMode(NavigationTitleMode.Mini)
        .hideBackButton(false)
        .menus(BuildMenu())
      Button(`Switch VibrancyMode (Current: ${this.getModeName(this.vibrancyMode)})`)
        .margin(10)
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

![navigation-vibrancy-mode.gif](figures/navigation-vibrancy-mode.gif)
