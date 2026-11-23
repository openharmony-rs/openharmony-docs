# 安全区域延伸
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @camlostshi-->
<!--Designer: @camlostshi-->
<!--Tester: @Brilliantry_Rui-->
<!--Adviser: @Brilliantry_Rui-->

## 概述

开发沉浸式页面时，需要同时处理画面的连续性、信息的可读性和操作的可达性。例如，在路线详情页中，封面可以延伸到状态栏下方，正文和保存按钮仍应避开可能发生遮挡或手势冲突的区域。对于滚动页面，可以让列表内容经过半透明工具栏下方，并让首尾项在停靠时完整显示。

ArkUI 默认在安全区域内布局。使用安全区域延伸能力，可以在保留自动避让的基础上，为背景、特定组件或滚动内容使用相邻的避让区。背景延伸到系统栏下方后，应在明暗背景及不同窗口方向下检查系统图标的可读性，并确认页面的主要按钮仍可操作。

## 使用场景

当页面需保留系统栏，并由 ArkUI 处理内容的默认避让时，可按目标选择以下能力。

| 开发目标 | 建议用法 |
| --- | --- |
| 让页面背景或底部栏背景铺到窗口边缘，前景保持原位 | 使用 [background](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#background10)。 |
| 让封面图、视频或分栏中的指定组件使用更大的布局区域 | 使用 [ignoreLayoutSafeArea](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20)。 |
| 让列表滑过系统栏或悬浮栏下方，首尾仍在原有范围内停靠 | 保留列表布局，使用 [clipContent](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#clipcontent14) 调整内容裁剪范围。 |

需要让整个窗口参与全屏布局、隐藏系统栏或由应用自行处理窗口避让区时，使用窗口全屏布局方案。具体步骤参见[窗口沉浸式](../windowmanager/immersive-window-feature.md#适配沉浸式布局实现沉浸式效果)。

## 基本概念

**避让区**是布局时为系统元素、硬件遮挡或组件边缘内容预留的区域。**安全区域**是避让后可用于布局的区域。同一窗口内，容器也可以为其子内容定义组件级安全区域。

**图1** 窗口范围、系统避让区与页面安全区域

![窗口顶部和底部为系统避让区，页面内容默认在中间的安全区域内布局](figures/safearea-window.svg)

- **系统避让区**由窗口环境提供。图1以全屏主窗口为例，顶部为状态栏，底部为导航区域。导航区域可表现为导航条或三键导航。启用挖孔避让后，摄像头挖孔所在的边也可以参与避让。软键盘弹出时，页面如何调整由[键盘避让模式](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#setkeyboardavoidmode11)决定。
- **组件级避让区**由容器为子内容预留。使用 [safeAreaPadding](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#safeareapadding14) 时，子内容默认避开相应边上的预留空间，支持安全区域延伸的子组件可以按边利用该空间。需要普通布局留白时使用 `padding`。

<!--Del-->
系统应用可以使用 [safeAreaInset](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area-sys.md#safeareainset) 在容器边缘放置工具栏或操作区，按实际占用尺寸为主体内容预留空间。该系统接口从 API version 26.1.0 开始支持，需使用包含相应声明的系统 SDK。
<!--DelEnd-->

## 实现原理

### 延伸区域的判定规则

延伸按边计算。以顶部为例，先检查目标组件的顶边是否与避让区相接。如果相接，支持累计延伸的能力会沿这一侧继续向外查找，直到遇到间隔或到达窗口边界。设置了多条边时，每条边独立判定。

以目标组件为参照，图2中的祖父容器和父容器各设置四边等宽的安全区内边距。右组的父容器另加一圈普通内边距，用斜纹表示。

**图2** 有无普通内边距时的顶部延伸前后对照

[![左组无隔断，右组有普通内边距。两组各对照延伸前与延伸后。虚线表示延伸前的顶边，半透明填色表示新增范围。左组延伸到窗口顶边，右组止于父容器避让区。](figures/safe-area-guide-adjacency.svg)](figures/safe-area-guide-adjacency.svg)

两组都只开启顶部延伸。虚线保留目标组件的原顶边，半透明填色标出新增范围。左组的顶部区域连续相接，延伸可经过两层组件级避让区到达窗口顶边。右组的普通内边距隔开两层避让区，延伸止于父容器安全区内边距的上沿。边框或外边距若在该方向形成间隔，也会中断累计。可通过[组件级避让区场景](#组件级避让区场景)复现顶部隔断的效果。

需要在从右到左的界面中保持语义一致时，优先按逻辑边设置方向。`START` 和 `END` 会随布局方向映射到物理边，顶部和底部仍分别使用 `TOP` 和 `BOTTOM`。

<!--Del-->
同一容器同时在同一物理边设置 `safeAreaPadding` 和 `safeAreaInset` 时，有效预留范围取两者的较大值。跨容器时，仍按相邻边的连续关系累计。
<!--DelEnd-->

### 正常布局

以全屏主窗口为例，ArkUI 默认避让窗口顶部和底部的系统区域。目标组件在避让后的区域内布局，并在相应范围内绘制背景。

**图3** 正常布局下的组件范围

[![左侧为正视图，右侧为爆炸图。目标组件位于上下避让区之间，深绿色布局边框和浅绿色绘制填色重合。](figures/safearea-normal-layout.svg)](figures/safearea-normal-layout.svg)

### 布局安全区延伸

使用 [ignoreLayoutSafeArea](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20) 后，ArkUI 会把相邻且可延伸的区域纳入目标组件在相应方向上的布局。组件按延伸后的约束测量和定位，容器的子内容也会按其布局结果定位。

**图4** 布局范围延伸后的组件

[![左侧正视图显示深绿色布局边框和浅绿色绘制填色同时扩大。右侧爆炸图中，绘制层在布局层后方。](figures/safearea-layout-extension.svg)](figures/safearea-layout-extension.svg)

- 对应维度使用 `LayoutPolicy.matchParent` 时，组件可在父容器约束允许的范围内使用新增空间。宽度和高度分开判断，例如仅延伸顶部和底部时，重点检查高度和纵向位置。
- 固定尺寸组件保留原有尺寸，位置可能随父容器的对齐方式变化。具体表现取决于容器和延伸方向。
- 只需要移动装饰图时，将属性设置在装饰图上。按钮等交互控件可以作为其兄弟组件，继续由未延伸的容器布局。滚动容器中的子组件沿滚动方向延伸时还受容器约束。

`LayoutSafeAreaType.SYSTEM` 是接口的枚举值。按该类型启用布局延伸时，连续的组件级安全区域也可以参与计算。避让区内的事件可能优先由系统响应，交互控件仍应放在适合操作的位置。

### 绘制安全区延伸

绘制安全区延伸调整可见范围。只延伸背景时，目标组件继续按原有范围测量和定位。

**图5** 绘制范围延伸后的组件

[![左侧正视图显示浅绿色绘制范围扩大，深绿色布局边框留在原位。右侧爆炸图中，绘制层在布局层后方。](figures/safe-area-guide-layout-drawing.svg)](figures/safe-area-guide-layout-drawing.svg)

- **背景范围。** 使用 `background` 时，可以让背景占用相邻的避让区。自定义背景按扩大的背景区域布局，宿主及其前景仍按原有布局定位。
- **滚动裁剪范围。** 使用 `clipContent(ContentClipMode.SAFE_AREA)` 时，滚动子项可以在经过避让区时继续显示。保留容器原有布局约束，便于让首尾项在正常位置停靠。滚动容器的背景需要单独设置。
- **父容器裁剪。** 当目标组件与避让区相接却仍有留白时，检查父容器是否在原边界裁剪子组件。滚动容器优先使用自身的内容裁剪接口。设置背景前也应核对该容器的[默认裁剪限制](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#backgroundoptions20对象说明)。

## 能力范围

### 全自动延伸能力

- 在 API version 20 及以后，`background` 传入颜色时，框架默认尝试向各条相接的边延伸。需要限定方向时可以配置 `ignoresLayoutSafeAreaEdges`。
- Navigation 和 Tabs 从 API version 11 开始具有各自的默认安全区域配置。Navigation 的标题栏、工具栏和内容受栏的显示状态及布局模式约束。底部 Tabs 的 TabBar 可在相接时利用底部系统区域，固定栏高的条件参见[导航和页签场景](#导航和页签场景)。

### 半自动延伸能力

| 配置 | 作用 |
| --- | --- |
| `safeAreaPadding`（API version 14） | 按指定边和尺寸预留组件级避让区，可与布局、背景及滚动裁剪能力组合。 |
| `ignoresLayoutSafeAreaEdges`（API version 20） | 指定背景延伸的边。自定义背景在未指定时使用原有范围。 |
| `ignoreLayoutSafeArea`（API version 20） | 让指定组件在相邻避让区内参与测量和定位。 |
| `clipContent(ContentClipMode.SAFE_AREA)`（API version 14） | 调整支持该属性的滚动容器的子项裁剪范围。 |

<!--Del-->
系统应用还可以使用 `safeAreaInset`（API version 26.1.0），由边缘内容的实际占用大小决定主体内容的避让范围。
<!--DelEnd-->

需要统一应用的默认处理方式时，参见[切换默认避让延伸行为](#切换默认避让延伸行为)。维护已有工程时，可以保留 [expandSafeArea](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#expandsafearea) 处理系统避让区的绘制需要。需要使用组件级避让区时，根据目标选用背景、布局或滚动裁剪能力。

## 典型场景开发指导

开发前先找出需要保持避让的正文和操作控件，再确定可以延伸的背景或内容，以及需要处理的边。运行时观察实际界面，并在适用的场景中验证滚动、点击和方向变化。以下示例使用 Stage 模型。

### 背景延伸场景

#### 设置纯色或图片背景

为路线详情页设置颜色或图片背景，使状态栏和底部导航区域与内容区域的背景连贯，同时保持前景按钮的位置。

1. 将示例图片 [coast.svg](figures/safe-area-guide-coast.svg) 以文件名 `coast.svg` 保存到 `entry/src/main/resources/base/media/`。
2. 在承载前景的 Stack 上调用 `background`。传入颜色时使用默认延伸，传入自定义构建函数时指定顶部和底部。示例对小型本地图片使用同步加载，以便在构建背景时取得图像。
3. 运行后点击背景切换按钮。检查颜色和图片是否延伸到上下系统栏，按钮是否保持居中。

```ts
// Background.ets
@Entry
@Component
struct Background {
  @State usePicture: boolean = false;

  @Builder
  artwork() {
    Column() {
      Image($r('app.media.coast'))
        .syncLoad(true)
        .width('100%')
        .height('100%')
        .objectFit(ImageFit.Cover)
    }
    .width('100%')
    .height('100%')
  }

  @Builder
  foreground() {
    Button(this.usePicture ? 'Picture background' : 'Color background')
      .id('toggle')
      .onClick(() => { this.usePicture = !this.usePicture; })
  }

  build() {
    Stack() {
      if (this.usePicture) {
        Stack() {
          this.foreground()
        }
        .width('100%')
        .height('100%')
        .background(this.artwork(),
          { ignoresLayoutSafeAreaEdges: [LayoutSafeAreaEdge.TOP, LayoutSafeAreaEdge.BOTTOM] })
      } else {
        Stack() {
          this.foreground()
        }
        .width('100%')
        .height('100%')
        .background('#166A80')
      }
    }
    .width('100%')
    .height('100%')
  }
}
```

**图6** 纯色和自定义图片背景延伸效果

点击图片可查看 720 × 1280 的真机原图。

| 纯色背景 | 自定义图片背景 |
| --- | --- |
| [![纯色覆盖上下系统栏](figures/safe-area-guide-background-color.jpeg)](figures/safe-area-guide-background-color.jpeg) | [![图片覆盖上下系统栏，前景按钮保持居中](figures/safe-area-guide-background-picture.jpeg)](figures/safe-area-guide-background-picture.jpeg) |

#### 延伸视频画面

用于播放的 [Video](../reference/apis-arkui/arkui-ts/ts-media-components-video.md#video) 作为独立节点布局。播放控制区作为其兄弟组件，由外层容器保持避让。

1. 将本地 MP4 文件放到 `entry/src/main/resources/rawfile/`，在示例中通过 `$rawfile('coast.mp4')` 引用。使用其他文件时相应修改文件名。预览图沿用上例的 `coast.svg`。
2. 使用 `ignoreLayoutSafeArea` 扩大 Video 的布局范围。使用 `ImageFit.Cover` 铺满该范围时，素材和布局宽高比不同时可能裁掉部分画面。
3. 关闭内置控制栏，用 `VideoController` 连接安全区域内的播放和暂停按钮。运行后确认画面延伸到系统栏下方，且按钮可正常操作。

```ts
// VideoArea.ets
@Entry
@Component
struct VideoArea {
  @State playing: boolean = false;
  @State elapsed: number = 0;
  private player: VideoController = new VideoController();

  build() {
    Stack({ alignContent: Alignment.Bottom }) {
      Video({ src: $rawfile('coast.mp4'), previewUri: $r('app.media.coast'), controller: this.player })
        .width(LayoutPolicy.matchParent)
        .height(LayoutPolicy.matchParent)
        .objectFit(ImageFit.Cover)
        .muted(true)
        .loop(true)
        .controls(false)
        .ignoreLayoutSafeArea([LayoutSafeAreaType.SYSTEM],
          [LayoutSafeAreaEdge.TOP, LayoutSafeAreaEdge.BOTTOM])
        .onStart(() => { this.playing = true; })
        .onPause(() => { this.playing = false; })
        .onUpdate((event) => { this.elapsed = event?.time ?? 0; })

      Row({ space: 12 }) {
        Text('Coastal trail · ' + Math.floor(this.elapsed) + ' s')
          .fontColor('#17364A')
          .id('playback-time')
        Button(this.playing ? 'Pause' : 'Play')
          .id('playback-toggle')
          .onClick(() => {
            if (this.playing) {
              this.player.pause();
            } else {
              this.player.start();
            }
          })
      }
      .padding(12)
      .backgroundColor('#EDF8FA')
      .borderRadius(12)
      .margin({ bottom: 16 })
    }
    .width('100%')
    .height('100%')
  }
}
```

**图7** 视频播放时的画面与控制区

![视频画面覆盖窗口上下边缘，暂停按钮位于底部导航区域上方](figures/safearea-video.jpeg)

### 系统避让区场景

在包含状态栏和底部导航区域的页面中，装饰色块可以延伸到上下两侧，前景操作仍留在安全区域内。

1. 在同一 Stack 中放置装饰层和按钮。为装饰层的宽高设置 `LayoutPolicy.matchParent`。
2. 仅对装饰层设置顶部、底部布局延伸。按钮继续由 Stack 居中布局。
3. 点击按钮切换延伸状态。观察渐变层是否覆盖上下系统区域，按钮的纵向位置是否保持一致。

```ts
// SystemArea.ets
@Entry
@Component
struct SystemArea {
  @State extend: boolean = false;

  build() {
    Stack({ alignContent: Alignment.Center }) {
      Column()
        .width(LayoutPolicy.matchParent)
        .height(LayoutPolicy.matchParent)
        .linearGradient({ angle: 150, colors: [['#1469AE', 0], ['#74E1C5', 1]] })
        .ignoreLayoutSafeArea([LayoutSafeAreaType.SYSTEM],
          this.extend ? [LayoutSafeAreaEdge.TOP, LayoutSafeAreaEdge.BOTTOM] : [])
      Button(this.extend ? 'Extended layout' : 'Default layout')
        .id('toggle')
        .onClick(() => { this.extend = !this.extend; })
    }
    .width('100%')
    .height('100%')
  }
}
```

**图8** 启用布局延伸前后的装饰层

点击图片可查看 720 × 1280 的真机原图。

| 默认布局 | 向顶部和底部延伸 |
| --- | --- |
| [![渐变限制在安全区域内，上下系统栏为白色](figures/safe-area-guide-system-default.jpeg)](figures/safe-area-guide-system-default.jpeg) | [![渐变延伸至上下系统栏，按钮保持居中](figures/safe-area-guide-system-extended.jpeg)](figures/safe-area-guide-system-extended.jpeg) |

#### 组件级避让区场景

当页面还需要为自定义标题或工具栏预留空间时，可以叠加组件级避让区。此例为两层 Stack 设置顶部安全区内边距，再观察内层蓝色装饰条的可延伸范围。

1. 分别为外层和内层 Stack 的顶部预留 36 vp 和 32 vp。只让蓝色装饰条向顶部延伸，文字和按钮保留默认避让。
2. 运行后先观察连续状态。蓝条经过两段组件级避让区，并到达状态栏一侧的窗口边缘。
3. 点击按钮，在内层普通内边距处增加 24 vp 间隔。观察蓝条止于内层避让区，外侧相隔的区域仍可见。

```ts
// AdjacentArea.ets
@Entry
@Component
struct AdjacentArea {
  @State addGap: boolean = false;

  build() {
    Stack({ alignContent: Alignment.Top }) {
      Stack({ alignContent: Alignment.Top }) {
        Column()
          .id('extended-strip')
          .width(LayoutPolicy.matchParent)
          .height(92)
          .backgroundColor('#8BCDE4')
          .ignoreLayoutSafeArea([LayoutSafeAreaType.SYSTEM], [LayoutSafeAreaEdge.TOP])

        Column({ space: 12 }) {
          Text('Extend toward the top').fontSize(22).fontWeight(FontWeight.Medium)
          Button(this.addGap ? 'Remove the gap' : 'Add a 24 vp gap')
            .id('toggle-gap')
            .onClick(() => { this.addGap = !this.addGap; })
        }
        .width('100%')
        .height(LayoutPolicy.matchParent)
        .justifyContent(FlexAlign.Center)
      }
      .width(LayoutPolicy.matchParent)
      .height(LayoutPolicy.matchParent)
      .padding({ top: this.addGap ? 24 : 0 })
      .safeAreaPadding({ top: 32 })
      .backgroundColor('#F1D7A5')
    }
    .width('100%')
    .height('100%')
    .safeAreaPadding({ top: 36 })
    .backgroundColor('#D3E5DF')
  }
}
```

**图9** 组件级避让区连续时与插入普通内边距后的对照

| 避让区连续 | 加入普通内边距 |
| --- | --- |
| ![蓝色装饰条延伸到顶部状态栏](figures/safearea-adjacent.jpeg) | ![蓝色装饰条止于内层避让区，顶部状态栏留白](figures/safearea-separated.jpeg) |

### 导航和页签场景

#### 使用 Navigation

Navigation 通常同时包含标题栏、内容和工具栏。先检查三者各自的布局和系统区域的衔接。

1. 以 Navigation 作为页面主体，使用 `title` 和 `toolbarConfiguration` 设置顶部和底部操作区域，保留组件的默认安全区域配置。
2. 运行后检查标题在状态栏下方，底部工具栏背景与导航区域衔接。
3. 如果页面内容也需要向外布局，根据 [Navigation.ignoreLayoutSafeArea](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#ignorelayoutsafearea12) 的约束隐藏相应栏，或将它设置为 `BarStyle.STACK`，再核对内容和交互位置。

```ts
// NavigationBars.ets
@Entry
@Component
struct NavigationBars {
  build() {
    Navigation() {
      Column() {
        Text('Trail notes').fontSize(28).fontWeight(FontWeight.Bold)
        Text('Read the route before heading out.').margin({ top: 12 })
      }
      .width('100%')
      .padding(24)
    }
    .title('Weekend trails')
    .titleMode(NavigationTitleMode.Mini)
    .toolbarConfiguration([{ value: 'Routes' }, { value: 'Saved' }])
    .width('100%')
    .height('100%')
  }
}
```

**图10** Navigation 的标题栏、内容和底部工具栏

![顶部标题在状态栏下方，底部工具栏背景与导航区域衔接](figures/safe-area-guide-navigation.jpeg)

#### 使用底部 Tabs

1. 将 `barPosition` 设置为 `BarPosition.End`，通过 `barBackgroundColor` 设置栏背景，保留 TabBar 的默认底部处理。
2. 运行后观察页签文字仍位于底部导航区域上方，背景延伸到窗口底部。设置固定栏高前，请核对 [barHeight](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#barheight) 在目标版本的延伸条件。
3. 需要让页面内容进入 TabBar 下方时，根据 [barOverlap](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#baroverlap) 选择叠放模式，并检查 Tabs 和 TabContent 的裁剪。API version 26.1.0 起，`BarOverlapMode.SAFE_AREA_PADDING` 可将 TabBar 区域作为 TabContent 的安全区内边距。该模式会接管 TabContent 上相关属性的设置，详见接口说明。

```ts
// TabsArea.ets
@Entry
@Component
struct TabsArea {
  build() {
    Tabs({ barPosition: BarPosition.End }) {
      TabContent() {
        Text('Explore trails').fontSize(28)
      }.tabBar('Explore');

      TabContent() {
        Text('Saved trails').fontSize(28)
      }.tabBar('Saved');
    }
    .barBackgroundColor('#D6F0EA')
    .width('100%')
    .height('100%')
  }
}
```

**图11** 底部 TabBar 的背景延伸

![淡绿色背景延伸到底边，页签文字在系统导航区域上方](figures/safe-area-guide-tabs.jpeg)

#### 使用自定义底部页签

页面使用自定义页签时，可将内容区和页签栏组织在一个 Column 中。

1. 让内容区占用剩余空间，页签栏贴到安全区域底边。
2. 在页签栏上通过 `background` 将背景延伸到底部。按钮按栏原有的布局定位。
3. 点击页签，确认页面内容切换，两个页签按钮仍可操作。

```ts
// CustomTabs.ets
@Entry
@Component
struct CustomTabs {
  @State selected: string = 'Explore';

  build() {
    Column() {
      Column() {
        Text(this.selected === 'Explore' ? 'Explore trails' : 'Saved trails')
          .fontSize(28)
          .fontWeight(FontWeight.Medium)
      }
      .width('100%')
      .layoutWeight(1)
      .justifyContent(FlexAlign.Center)

      Row({ space: 16 }) {
        Button('Explore').onClick(() => { this.selected = 'Explore'; })
        Button('Saved').id('saved-tab').onClick(() => { this.selected = 'Saved'; })
      }
      .width('100%')
      .height(64)
      .justifyContent(FlexAlign.Center)
      .background('#D6F0EA', { ignoresLayoutSafeAreaEdges: [LayoutSafeAreaEdge.BOTTOM] })
    }
    .width('100%')
    .height('100%')
  }
}
```

**图12** 自定义页签栏的背景延伸

![底部自定义页签的绿色背景延伸到系统导航区域，两个按钮保留在上方](figures/safearea-custom-tabs.jpeg)

### 滚动类组件场景

阅读列表或聊天记录时，可以让滚动子项经过悬浮页眉或输入区下方。先为固定控件留出空间，再放宽滚动内容的可见范围。

1. 在外层 Stack 中叠放列表区域和悬浮页眉。给包住 List 的内层 Stack 设置 52 vp 的顶部 `safeAreaPadding`，与页眉高度一致。List 在避开页眉后的区域内布局。
2. 在 List 上通过 `clipContent` 对照 `CONTENT_ONLY` 和 `SAFE_AREA`。需要背景延伸时，为容器单独设置背景。
3. 滚动一段距离后点击按钮，在同一位置比较内容裁剪。再分别滚到两端，确认首项、末项能够完整停靠。用于聊天等页面时，可将悬浮控件换成半透明页眉或输入区，并保留其可点击范围。

```ts
// Rolling.ets
@Entry
@Component
struct Rolling {
  @State extended: boolean = false;
  private rows: number[] = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24];

  build() {
    Stack({ alignContent: Alignment.Top }) {
      Stack() {
        List({ space: 6 }) {
          ForEach(this.rows, (row: number) => {
            ListItem() {
              Text('Trail ' + row)
                .width('100%')
                .height(56)
                .padding({ left: 16 })
                .backgroundColor(row % 2 === 0 ? '#DBF3ED' : '#DDEBFF')
                .borderRadius(8)
            }
          }, (row: number) => row.toString())
        }
        .width('100%')
        .height('100%')
        .clipContent(this.extended ? ContentClipMode.SAFE_AREA : ContentClipMode.CONTENT_ONLY)
      }
      .width('100%')
      .height('100%')
      .safeAreaPadding({ top: 52, bottom: 24 })

      Row({ space: 12 }) {
        Text('Routes').fontSize(20).fontWeight(FontWeight.Medium)
        Button(this.extended ? 'SAFE_AREA' : 'CONTENT_ONLY')
          .id('toggle')
          .onClick(() => { this.extended = !this.extended; })
      }
      .width('100%')
      .height(52)
      .justifyContent(FlexAlign.Center)
      .backgroundColor('#BDEDF8FA')
    }
    .width('100%')
    .height('100%')
    .background('#A5CCEA')
  }
}
```

**图13** 同一滚动位置的内容裁剪对照

| 按内容区裁剪 | 按安全区域裁剪 |
| --- | --- |
| ![列表子项在内容区边缘被裁剪](figures/safe-area-guide-scroll-content-only.jpeg) | ![列表子项经过预留区域时仍可见](figures/safe-area-guide-scroll-safe-area.jpeg) |

<!--Del-->
#### 使用动态尺寸的边缘操作区

系统应用需要让底部操作区按内容尺寸占用空间时，可以使用 `safeAreaInset`。使用包含该接口的系统 SDK 构建示例，并以系统应用运行。

1. 在宿主 Stack 上设置 `safeAreaInset({ bottom: ... })`，将底部操作区的构建函数交给宿主。主体 Scroll 使用扣除操作区后的布局空间。
2. 将 Scroll 的裁剪模式设为 `ContentClipMode.SAFE_AREA`。运行后点击 Show route details，检查操作区随说明文字出现而增高，主体 Scroll 的底边随之上移。滑动内容，检查操作区保持固定，并观察内容从半透明区域下方经过的效果。
3. 若同一宿主还设置了底部 `safeAreaPadding`，有效避让空间取两者的较大值。需要累计外层空间时，按边检查邻接条件。

```ts
// Inset.ets
// 系统应用示例，使用包含 safeAreaInset 声明的系统 SDK 构建。
@Entry
@Component
struct Inset {
  @State showNote: boolean = false;
  private rows: number[] = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18];

  @Builder
  actions() {
    Column({ space: 8 }) {
      Button(this.showNote ? 'Hide route details' : 'Show route details')
        .id('toggle-details')
        .onClick(() => { this.showNote = !this.showNote; })
      if (this.showNote) {
        Text('Distance: 3 km').fontColor('#17364A')
      }
    }
    .width('100%')
    .padding({ top: 8, bottom: 8 })
    .backgroundColor('#B3DEF3F9')
  }

  build() {
    Stack() {
      Scroll() {
        Column({ space: 10 }) {
          ForEach(this.rows, (item: number) => {
            Text('Trail ' + item)
              .width('100%')
              .height(50)
              .padding({ left: 16 })
              .backgroundColor('#DDEBFF')
          }, (item: number) => item.toString())
        }
        .width('100%')
      }
      .width(LayoutPolicy.matchParent)
      .height(LayoutPolicy.matchParent)
      .clipContent(ContentClipMode.SAFE_AREA)
    }
    .width('100%')
    .height('100%')
    .safeAreaInset({ bottom: { content: () => { this.actions(); } } })
  }
}
```

| 操作区收起 | 操作区展开 |
| --- | --- |
| ![底部操作区只显示按钮](figures/safearea-inset-closed.jpeg) | ![操作区显示路线说明，滚动内容可经过操作区下方](figures/safe-area-guide-inset.jpeg) |
<!--DelEnd-->

### 分栏场景

在图文分栏中，可以让图片栏铺到上下边缘，同时为说明文字和操作按钮保留安全区域。

1. 使用 Row 放置图片栏和说明栏。在图片栏的 Stack 中放入本地图片。
2. 对图片启用纵向布局延伸。说明栏和其子控件继续使用外部 Row 提供的布局约束。
3. 运行后检查图片是否到达上下窗口边缘，说明和操作控件是否仍完整可见。

```ts
// Columns.ets
@Entry
@Component
struct Columns {
  build() {
    Row() {
      Stack() {
        Image($r('app.media.coast'))
          .width(LayoutPolicy.matchParent)
          .height(LayoutPolicy.matchParent)
          .objectFit(ImageFit.Cover)
          .ignoreLayoutSafeArea([LayoutSafeAreaType.SYSTEM], [LayoutSafeAreaEdge.VERTICAL])
      }
      .layoutWeight(1)
      .height('100%');

      Column({ space: 12 }) {
        Text('Coastal trail').fontSize(24).fontWeight(FontWeight.Bold)
        Text('Follow the coast for 3 km.')
        Button('Save route')
      }
      .layoutWeight(1)
      .height('100%')
      .padding(12)
      .justifyContent(FlexAlign.Center)
    }
    .width('100%')
    .height('100%')
  }
}
```

**图14** 图文分栏中的局部延伸

![左栏的图片延伸至上下边缘，右栏的路线说明和操作按钮保持避让](figures/safe-area-guide-columns.jpeg)

### 屏幕旋转场景

屏幕方向改变后，系统栏和挖孔可能位于不同边。示例先配置窗口方向和挖孔避让，再检查背景能否随安全区域变化重新延伸。

1. 在工程 `module.json5` 的 `module.abilities` 数组中找到对应 UIAbility，将 `orientation` 设为 `auto_rotation`。具体取值参见[启动方向配置](../quick-start/module-configuration-file.md#abilities标签)。
2. 需要避让摄像头挖孔时，在 `module.metadata` 数组中加入 `{ "name": "avoid_cutout", "value": "true" }`。配置规则参见[安全区域](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md)。
3. 按下例设置背景和前景。分别在横竖屏下观察背景和文字。适配挖孔屏或折叠屏时，在目标设备的不同姿态下确认遮挡是否改变了有效边界，检查对应边附近的文字与按钮。

```ts
// Rotation.ets
@Entry
@Component
struct Rotation {
  build() {
    Stack({ alignContent: Alignment.Center }) {
      Text('Rotate the device')
        .fontSize(24)
        .fontColor(Color.White)
        .padding(16)
        .backgroundColor('#223A54')
    }
    .width('100%')
    .height('100%')
    .background('#166A80')
  }
}
```

**图15** 横竖屏下的背景延伸效果

| 竖屏 | 横屏 |
| --- | --- |
| ![竖屏背景覆盖系统区域，前景文字居中](figures/safe-area-guide-portrait.jpeg) | ![横屏背景覆盖系统区域，前景文字居中](figures/safe-area-guide-landscape.jpeg) |

**图16** 启用挖孔避让后的横竖屏示意

![设备旋转后挖孔由顶部移至侧边，安全区域边界随之调整](figures/safe-area-guide-rotation.svg)

图16为设备形态示意。实际避让范围取决于设备和窗口状态。

### 切换默认避让延伸行为

多个 List 需要统一采用安全区域裁剪时，从 API version 26.1.0 开始，可通过 [UIContext.applyDefaultImmersiveStrategy](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#applydefaultimmersivestrategy) 在应用首次布局前设置默认行为。只调整一个列表时，可直接设置该 List 的 `clipContent`。List 的显式裁剪设置优先于应用默认策略。

1. 在 EntryAbility 或应用首页的首次布局前调用接口。本例在首页启用 `ImmersiveStrategy.LIST_EXPAND_SAFE_AREA`。可用策略参见 [ImmersiveStrategy](../reference/apis-arkui/arkui-ts/ts-appendix-enums.md#immersivestrategy)。
2. 分别冷启动未应用策略与已应用策略的版本。在独立运行下例时，可修改 `useStrategy` 的初始值来完成两次对照。策略在首次布局开始后保持不变。
3. 两次启动后分别滚动列表，观察顶部预留区域是否显示经过的列表项。

```ts
// Strategy.ets
@Entry
@Component
struct Strategy {
  @StorageProp('useImmersiveStrategy') useStrategy: boolean = true;
  private scroller: Scroller = new Scroller();
  private rows: number[] = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16];

  aboutToAppear(): void {
    // Set the application's default strategy before the first layout.
    if (this.useStrategy) {
      this.getUIContext().applyDefaultImmersiveStrategy(ImmersiveStrategy.LIST_EXPAND_SAFE_AREA);
    }
  }

  build() {
    Stack() {
      List({ scroller: this.scroller, space: 6 }) {
        ForEach(this.rows, (row: number) => {
          ListItem() {
            Text('Trail ' + row)
              .width('100%')
              .height(56)
              .padding({ left: 16 })
              .backgroundColor(row % 2 === 0 ? '#DBF3ED' : '#DDEBFF')
          }
        }, (row: number) => row.toString())
      }
      .width('100%')
      .height('100%')
      .onAppear(() => this.scroller.scrollToIndex(3))
    }
    .width('100%')
    .height('100%')
    .safeAreaPadding({ top: 56, bottom: 24 })
    .background('#A5CCEA')
  }
}
```

**图17** 应用默认裁剪策略前后的滚动效果

| 使用组件默认行为 | 应用列表安全区域裁剪策略 |
| --- | --- |
| ![列表项在顶部内容边界处裁剪](figures/safe-area-guide-strategy-off.jpeg) | ![列表项经过顶部留白和状态栏下方时仍可见](figures/safe-area-guide-strategy-on.jpeg) |
