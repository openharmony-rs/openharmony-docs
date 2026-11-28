# 安全区域延伸
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @camlostshi-->
<!--Designer: @camlostshi-->
<!--Tester: @Brilliantry_Rui-->
<!--Adviser: @Brilliantry_Rui-->

## 概述

在全面屏设备上构建沉浸式页面，需要同时处理好内容避让与边缘延展。状态栏、底部导航区域和摄像头挖孔会占用部分窗口空间。正文、图标和交互控件需要避开这些位置，以免内容被遮挡或点击热区与系统响应冲突；背景或媒体画面如果也缩在这些边界以内，就会在屏幕边缘留下生硬的留白或色块断层。

在未开启窗口全屏布局时，ArkUI 默认将常规布局流中的组件约束在安全区域内，应用无需额外处理即可保证显示与交互正常。在此基础上，**安全区域延伸**允许页面保留默认避让，只让需要铺展的背景、组件或滚动内容在布局或绘制阶段进入邻接的避让区域，而不必接管整窗并自行计算各边避让矩形。

ArkUI 将安全区域延伸分为全自动和半自动两类。基础场景下，颜色背景以及 Navigation、Tabs 等容器栏位在满足条件时会自动延伸，无需额外属性即可贴合边缘；进阶场景下，开发者可以通过声明式属性指定延伸边界、放宽滚动裁剪范围，或在容器内预留组件级避让区域，而跨节点树的邻接传递、重测与裁剪判断仍留在框架侧，业务代码不必维护复杂的避让状态。

## 使用场景

设计页面时，先确定哪些内容需要持续可读或可操作，再决定哪些背景或组件可以延伸、要延伸到哪一条边。可利用的范围取决于窗口环境、组件的布局位置，以及目标边上的邻接关系。以下场景可以在同一页面组合使用。

- **让背景和系统界面在视觉上连贯。** 页面底色、封面背景和应用栏位的背景可以延伸至状态栏或底部导航区域，正文和操作控件继续在安全区域内布局。对于通用容器，按[背景](#背景延伸场景)的颜色或自定义组件选择延伸方式。对于 Navigation 和 Tabs，优先利用[栏位各自的默认处理](#导航和页签场景)。
- **在局部使用更多布局空间。** 封面图、视频或地图可以按所需方向延伸。按钮与正文可以留在原来的布局容器中。在[分栏页面](#分栏场景)中，可以只延伸地图所在的一栏，另一栏仍承载文字、列表和操作。
- **处理应用内的悬浮内容。** 悬浮标题栏、底部输入区和操作栏也会占用页面空间。容器可以用 `safeAreaPadding` 为主体内容预留组件级避让区域。嵌套容器的避让区域连续邻接时，支持累计延伸的能力可沿同一方向利用多段空间，参见[组件级避让区域场景](#组件级避让区域场景)。
- **延伸滚动内容的可见范围。** 阅读列表或聊天记录时，滚动子项可以经过半透明栏位及系统栏下方。滚动容器仍在避让后的区域内布局，首尾项按原有位置停靠。应按[滚动类组件场景](#滚动类组件场景)分别检查滚动时的可见效果和停靠后内容是否完整。
- **适配不同窗口方向和形态。** 横竖屏、窗口尺寸或折叠状态改变后，同一组件与系统避让区域的邻接关系可能变化。设置延伸方向后，应在目标窗口形态下检查边缘覆盖、系统图标与背景的对比度，以及控件是否可操作。涉及挖孔的配置参见[屏幕旋转场景](#屏幕旋转场景)。

上述场景以 ArkUI 处理默认避让为前提。如果业务需要让整个窗口参与全屏布局、控制系统栏显隐或自行处理窗口避让信息，参见[窗口沉浸式](../windowmanager/immersive-window-feature.md#适配沉浸式布局实现沉浸式效果)。

## 基本概念

**避让区域**是布局时为系统元素、硬件遮挡或组件边缘内容预留的区域。**安全区域**是避让后可用于布局的区域。同一窗口内，容器也可以为其子内容定义组件级安全区域。

**图1** 窗口范围、系统避让区域与页面安全区域

[<img src="figures/safearea-window.png" width="680" alt="窗口顶部和底部为系统避让区域，页面内容默认在中间的安全区域内布局">](figures/safearea-window.png)

- **系统避让区域**由窗口环境提供。图1以全屏主窗口为例，顶部为状态栏，底部为导航区域。导航区域可表现为导航条或三键导航。启用挖孔避让后，摄像头挖孔所在的边也可以参与避让。软键盘弹出时，页面如何调整由[键盘避让模式](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#setkeyboardavoidmode11)决定。
- **组件级避让区域**由容器为子内容预留。使用 [safeAreaPadding](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#safeareapadding14) 时，子内容默认避开相应边上的预留空间，支持安全区域延伸的子组件可以按边利用该空间。需要普通布局留白时使用 `padding`。

<!--Del-->
系统应用可以使用 [safeAreaInset](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area-sys.md#safeareainset) 在容器边缘放置工具栏或操作区，按实际占用尺寸为主体内容预留空间。该系统接口从 API version 26.1.0 开始支持，需使用包含相应声明的系统 SDK。
<!--DelEnd-->

## 实现原理

### 延伸区域的判定规则

延伸按边独立判定。本文用**接壤**描述几何条件，即目标组件的边缘与避让区域在该方向上边界相接。用**邻接**描述由接壤建立的关系。支持累计延伸的能力会沿该方向追踪连续邻接的避让区域，直到遇到间隔或到达窗口边界。

以目标组件为参照，图2中的祖父容器和父容器各设置四边等宽的安全区内边距。右组的父容器另加一圈普通内边距，用斜纹表示。

**图2** 有无普通内边距时的顶部延伸前后对照

[<img src="figures/safe-area-guide-adjacency.png" width="800" alt="左组无隔断，右组有普通内边距。两组各对照延伸前与延伸后。虚线表示延伸前的顶边，半透明填色表示新增范围。左组延伸到窗口顶边，右组止于父容器避让区域。">](figures/safe-area-guide-adjacency.png)

两组都只开启顶部延伸。虚线保留目标组件的原顶边，半透明填色标出新增范围。左组的顶部避让区域依次接壤，形成连续邻接，延伸可经过两层组件级避让区域到达窗口顶边。右组的普通内边距隔开两层避让区域，延伸止于父容器安全区内边距的上沿。边框或外边距若在该方向形成间隔，也会中断累计。可通过[组件级避让区域场景](#组件级避让区域场景)复现顶部隔断的效果。

需要在从右到左的界面中保持语义一致时，优先按逻辑边设置方向。`START` 和 `END` 会随布局方向映射到物理边，顶部和底部仍分别使用 `TOP` 和 `BOTTOM`。

<!--Del-->
同一容器同时在同一物理边设置 `safeAreaPadding` 和 `safeAreaInset` 时，有效预留范围取两者的较大值。跨容器时，仍按同一方向上的邻接关系累计。
<!--DelEnd-->

### 正常布局

以全屏主窗口为例，ArkUI 默认避让窗口顶部和底部的系统区域。目标组件在避让后的区域内布局，并在相应范围内绘制背景。

**图3** 正常布局下的组件范围

[<img src="figures/safearea-normal-layout.png" width="784" alt="左侧为正视图，右侧为爆炸图。目标组件位于上下避让区域之间，深绿色布局边框和浅绿色绘制填色重合。">](figures/safearea-normal-layout.png)

### 布局安全区延伸

使用 [ignoreLayoutSafeArea](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20) 后，ArkUI 会把邻接且可延伸的区域纳入目标组件在相应方向上的布局。组件按延伸后的约束测量和定位，容器的子内容也会按其布局结果定位。

**图4** 布局范围延伸后的组件

[<img src="figures/safearea-layout-extension.png" width="784" alt="左侧正视图显示深绿色布局边框和浅绿色绘制填色同时扩大。右侧爆炸图中，绘制层在布局层后方。">](figures/safearea-layout-extension.png)

- 对应维度使用 `LayoutPolicy.matchParent` 时，组件可在父容器约束允许的范围内使用新增空间。宽度和高度分开判断，例如仅延伸顶部和底部时，重点检查高度和纵向位置。
- 固定尺寸组件保留原有尺寸，位置可能随父容器的对齐方式变化。具体表现取决于容器和延伸方向。
- 只需要移动装饰图时，将属性设置在装饰图上。按钮等交互控件可以作为其兄弟组件，继续由未延伸的容器布局。滚动容器中的子组件沿滚动方向延伸时还受容器约束。

`LayoutSafeAreaType.SYSTEM` 是接口的枚举值。按该类型启用布局延伸时，连续的组件级安全区域也可以参与计算。避让区域内的事件可能优先由系统响应，交互控件仍应放在适合操作的位置。

### 绘制安全区延伸

绘制安全区延伸调整可见范围。只延伸背景时，目标组件继续按原有范围测量和定位。

**图5** 绘制范围延伸后的组件

[<img src="figures/safe-area-guide-layout-drawing.png" width="784" alt="左侧正视图显示浅绿色绘制范围扩大，深绿色布局边框留在原位。右侧爆炸图中，绘制层在布局层后方。">](figures/safe-area-guide-layout-drawing.png)

- **背景范围。** 使用 `background` 时，可以让背景占用邻接的避让区域。自定义背景按扩大的背景区域布局，宿主及其前景仍按原有布局定位。
- **滚动裁剪范围。** 使用 `clipContent(ContentClipMode.SAFE_AREA)` 时，滚动子项可以在经过避让区域时继续显示。保留容器原有布局约束，便于让首尾项在正常位置停靠。滚动容器的背景需要单独设置。
- **父容器裁剪。** 当目标组件与避让区域接壤却仍有留白时，检查父容器是否在原边界裁剪子组件。滚动容器优先使用自身的内容裁剪接口。设置背景前也应核对该容器的[默认裁剪限制](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#backgroundoptions20对象说明)。

## 能力范围

### 全自动延伸能力

- 在 API version 20 及以后，`background` 传入颜色时，框架默认尝试向各条与避让区域接壤的边延伸。需要限定方向时可以配置 `ignoresLayoutSafeAreaEdges`。
- Navigation 和 Tabs 从 API version 11 开始具有各自的默认安全区域配置。Navigation 的标题栏、工具栏和内容受栏的显示状态及布局模式约束。底部 Tabs 的 TabBar 可在与底部系统避让区域接壤时延伸背景，固定栏高的条件参见[导航和页签场景](#导航和页签场景)。

### 半自动延伸能力

| 配置 | 作用 |
| --- | --- |
| `safeAreaPadding`（API version 14） | 按指定边和尺寸预留组件级避让区域，可与布局、背景及滚动裁剪能力组合。 |
| `ignoresLayoutSafeAreaEdges`（API version 20） | 指定背景延伸的边。自定义背景在未指定时使用原有范围。 |
| `ignoreLayoutSafeArea`（API version 20） | 让指定组件在邻接的避让区域内参与测量和定位。 |
| `clipContent(ContentClipMode.SAFE_AREA)`（API version 14） | 调整支持该属性的滚动容器的子项裁剪范围。 |

<!--Del-->
系统应用还可以使用 `safeAreaInset`（API version 26.1.0），由边缘内容的实际占用大小决定主体内容的避让范围。
<!--DelEnd-->

需要统一应用的默认处理方式时，参见[切换默认避让延伸行为](#切换默认避让延伸行为)。维护已有工程时，可以保留 [expandSafeArea](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#expandsafearea) 处理系统避让区域的绘制需要。需要使用组件级避让区域时，根据目标选用背景、布局或滚动裁剪能力。

## 典型场景开发指导

开发前先找出需要保持避让的正文和操作控件，再确定可以延伸的背景或内容，以及需要处理的边。运行时观察实际界面，并在适用的场景中验证滚动、点击和方向变化。以下示例使用 Stage 模型。请在 DevEco Studio 中打开 [SafeAreaExpand 示例工程](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkUISample/SafeAreaExpand)，选择 `default` 产品运行公开示例。移植代码时，将对应模块中的字符串、图片和视频资源一并复制到应用工程。运行效果图采用统一显示比例，点击图片可查看设备原图。

### 背景延伸场景

**设置纯色或图片背景**

为路线详情页设置颜色或图片背景，使状态栏和底部导航区域与内容区域的背景连贯，同时保持前景按钮的位置。

1. 将示例图片 [coast.svg](figures/safe-area-guide-coast.svg) 以文件名 `coast.svg` 保存到 `entry/src/main/resources/base/media/`。
2. 在承载前景的 Stack 上调用 `background`。传入颜色时使用默认延伸，传入自定义构建函数时指定顶部和底部。示例对小型本地图片使用同步加载，以便在构建背景时取得图像。
3. 运行后点击背景切换按钮。检查颜色和图片是否延伸到上下系统栏，按钮是否保持居中。

<!-- @[safe_area_expand_background](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/Background.ets) -->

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
    Button(this.usePicture ? $r('app.string.background_picture') : $r('app.string.background_color'))
      .id('background-toggle')
      .onClick(() => {
        this.usePicture = !this.usePicture;
      })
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

| 纯色背景 | 自定义图片背景 |
| --- | --- |
| [<img src="figures/safe-area-guide-background-color.jpeg" width="270" alt="纯色覆盖上下系统栏">](figures/safe-area-guide-background-color.jpeg) | [<img src="figures/safe-area-guide-background-picture.jpeg" width="270" alt="图片覆盖上下系统栏，前景按钮保持居中">](figures/safe-area-guide-background-picture.jpeg) |

**延伸视频画面**

用于播放的 [Video](../reference/apis-arkui/arkui-ts/ts-media-components-video.md#video) 作为独立节点布局。播放控制区作为其兄弟组件，由外层容器保持避让。

1. 示例工程在 `entry/src/main/resources/rawfile/` 提供 `coast.mp4`。移植时将视频复制到对应的 `rawfile/` 目录，并通过 `$rawfile('coast.mp4')` 引用。预览图沿用上例的 `coast.svg`。
2. 使用 `ignoreLayoutSafeArea` 扩大 Video 的布局范围。使用 `ImageFit.Cover` 铺满该范围时，素材和布局宽高比不同时可能裁掉部分画面。
3. 关闭内置控制栏，用 `VideoController` 连接安全区域内的播放和暂停按钮。运行后确认画面延伸到系统栏下方，且按钮可正常操作。

<!-- @[safe_area_expand_video_area](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/VideoArea.ets) -->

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
        .onStart(() => {
          this.playing = true;
        })
        .onPause(() => {
          this.playing = false;
        })
        .onUpdate((event) => {
          this.elapsed = event?.time ?? 0;
        })

      Row({ space: 12 }) {
        Text($r('app.string.video_time', Math.floor(this.elapsed)))
          .fontColor('#17364A')
          .id('playback-time')
        Button(this.playing ? $r('app.string.video_pause') : $r('app.string.video_play'))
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

[<img src="figures/safearea-video.jpeg" width="270" alt="视频画面覆盖窗口上下边缘，暂停按钮位于底部导航区域上方">](figures/safearea-video.jpeg)

### 系统避让区域场景

在包含状态栏和底部导航区域的页面中，装饰色块可以延伸到上下两侧，前景操作仍留在安全区域内。

1. 在同一个 Stack 中放置具有渐变背景的 Column 和按钮。为 Column 的宽高设置 `LayoutPolicy.matchParent`。
2. 仅对 Column 设置顶部、底部布局延伸。按钮继续由 Stack 居中布局。
3. 点击按钮切换延伸状态。观察渐变层是否覆盖上下系统区域，按钮的纵向位置是否保持一致。

<!-- @[safe_area_expand_system_area](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/SystemArea.ets) -->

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
      Button(this.extend ? $r('app.string.system_extended') : $r('app.string.system_default'))
        .id('system-toggle')
        .onClick(() => {
          this.extend = !this.extend;
        })
    }
    .width('100%')
    .height('100%')
  }
}
```

**图8** 启用布局延伸前后的渐变背景覆盖范围

| 默认布局 | 向顶部和底部延伸 |
| --- | --- |
| [<img src="figures/safe-area-guide-system-default.jpeg" width="270" alt="渐变限制在安全区域内，上下系统栏为白色">](figures/safe-area-guide-system-default.jpeg) | [<img src="figures/safe-area-guide-system-extended.jpeg" width="270" alt="渐变延伸至上下系统栏，按钮保持居中">](figures/safe-area-guide-system-extended.jpeg) |

### 组件级避让区域场景

当页面还需要为自定义标题或工具栏预留空间时，可以叠加组件级避让区域。此例为两层 Stack 设置顶部安全区内边距，再观察内层蓝色装饰条的可延伸范围。

1. 分别为外层和内层 Stack 的顶部预留 36 vp 和 32 vp。只让蓝色装饰条向顶部延伸，文字和按钮保留默认避让。
2. 运行后先观察连续状态。蓝条经过两段组件级避让区域，并到达状态栏一侧的窗口边缘。
3. 点击按钮，在内层普通内边距处增加 24 vp 间隔。观察蓝条止于内层避让区域，外侧相隔的区域仍可见。

<!-- @[safe_area_expand_adjacent_area](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/AdjacentArea.ets) -->

```ts
// AdjacentArea.ets
const ORDINARY_GAP: number = 24;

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
          Text($r('app.string.adjacent_title'))
            .fontSize(22)
            .fontWeight(FontWeight.Medium)
          Button(this.addGap ? $r('app.string.remove_gap') : $r('app.string.add_gap'))
            .id('toggle-gap')
            .onClick(() => {
              this.addGap = !this.addGap;
            })
        }
        .width('100%')
        .height(LayoutPolicy.matchParent)
        .justifyContent(FlexAlign.Center)
      }
      .width(LayoutPolicy.matchParent)
      .height(LayoutPolicy.matchParent)
      .padding({ top: this.addGap ? ORDINARY_GAP : 0 })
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

**图9** 组件级避让区域连续时与插入普通内边距后的对照

| 避让区域连续 | 加入普通内边距 |
| --- | --- |
| [<img src="figures/safearea-adjacent.jpeg" width="270" alt="蓝色装饰条延伸到顶部状态栏">](figures/safearea-adjacent.jpeg) | [<img src="figures/safearea-separated.jpeg" width="270" alt="蓝色装饰条止于内层避让区域，顶部状态栏留白">](figures/safearea-separated.jpeg) |

### 导航和页签场景

标题栏、工具栏和页签栏的背景可以与系统栏形成连续的色带。下面三个示例分别使用 Navigation、Tabs 和自定义页签栏，便于看清系统导航区域、栏背景和栏内控件各自的位置。示例使用 [trail_map.svg](figures/safearea-trail-map.svg) 和 [coast.svg](figures/safe-area-guide-coast.svg)。将两张图分别保存为 `trail_map.svg` 和 `coast.svg`，放在 `entry/src/main/resources/base/media/` 中。

**使用 Navigation**

路线详情页用 Navigation 管理标题栏和底部工具栏。示例给标题栏和工具栏设置可区分的背景色，正文使用浅色背景。运行后观察底部工具栏的绿色背景是否延伸到系统导航区域，并确认收藏路线按钮仍位于安全区域内。

如果正文也需要向外布局，按 [Navigation.ignoreLayoutSafeArea](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#ignorelayoutsafearea12) 的约束隐藏对应栏或将其设为 `BarStyle.STACK`，再核对内容和控件的位置。

<!-- @[safe_area_expand_navigation_bars](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/NavigationBars.ets) -->

```ts
// NavigationBars.ets
@Entry
@Component
struct NavigationBars {
  @State saved: boolean = false;

  build() {
    Navigation() {
      Column({ space: 14 }) {
        Image($r('app.media.trail_map'))
          .width('100%')
          .height(270)
          .objectFit(ImageFit.Cover)
          .borderRadius(16)
          .id('navigation-map')

        Text($r('app.string.north_lookout'))
          .fontSize(28)
          .fontWeight(FontWeight.Bold)
          .fontColor('#153637')
        Text($r('app.string.route_stats'))
          .fontSize(15)
          .fontColor('#396261')
        Text($r('app.string.route_intro'))
          .fontSize(16)
          .fontColor('#425A57')
      }
      .alignItems(HorizontalAlign.Start)
      .padding(20)
      .width('100%')
    }
    .title($r('app.string.coastal_reserve'), { backgroundColor: '#B4DED5' })
    .titleMode(NavigationTitleMode.Mini)
    .toolbarConfiguration([{
      value: this.saved ? $r('app.string.saved') : $r('app.string.save_route'),
      action: () => {
        this.saved = !this.saved;
      }
    }], { backgroundColor: '#90C9BB' })
    .backgroundColor('#F5F0E4')
    .width('100%')
    .height('100%')
  }
}
```

**图10** Navigation 底部工具栏与系统导航区域的衔接

[<img src="figures/safe-area-guide-navigation.jpeg" width="270" alt="绿色工具栏背景延伸到底部系统导航区域，工具栏文字在导航按键上方">](figures/safe-area-guide-navigation.jpeg)

**使用底部 Tabs**

用 `BarPosition.End` 放置底部 TabBar，通过 `barBackgroundColor` 设置栏背景。页签文字和背景可以分别观察。文字在系统导航区域上方，背景沿邻接的底部边缘延伸。

设置固定栏高时，检查 [barHeight](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#barheight) 在目标版本的延伸条件。若页面内容也需要进入 TabBar 下方，根据 [barOverlap](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#baroverlap) 选择叠放方式，并检查组件的裁剪设置。从 API version 26.1.0 开始，`BarOverlapMode.SAFE_AREA_PADDING` 可将 TabBar 所在区域作为 TabContent 的安全区内边距，相关属性由该模式统一处理。

<!-- @[safe_area_expand_tabs_area](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/TabsArea.ets) -->

```ts
// TabsArea.ets
@Entry
@Component
struct TabsArea {
  @Builder
  route(title: ResourceStr, detail: ResourceStr) {
    Column({ space: 14 }) {
      Image($r('app.media.coast'))
        .width('100%')
        .height(260)
        .objectFit(ImageFit.Cover)
        .borderRadius(16)
      Text(title)
        .fontSize(28)
        .fontWeight(FontWeight.Bold)
        .fontColor('#173D3C')
      Text(detail)
        .fontSize(15)
        .fontColor('#365B57')
    }
    .alignItems(HorizontalAlign.Start)
    .padding(20)
    .width('100%')
    .height('100%')
    .backgroundColor('#F5F0E4')
  }

  build() {
    Tabs({ barPosition: BarPosition.End }) {
      TabContent() {
        this.route($r('app.string.explore_coast'), $r('app.string.boardwalk_routes'))
      }
      .tabBar($r('app.string.explore'))

      TabContent() {
        this.route($r('app.string.your_saved_routes'), $r('app.string.saved_lookout'))
      }
      .tabBar($r('app.string.saved'))
    }
    .id('route-tabs')
    .barBackgroundColor('#90C9BB')
    .width('100%')
    .height('100%')
  }
}
```

**图11** 底部 TabBar 的背景延伸

[<img src="figures/safe-area-guide-tabs.jpeg" width="270" alt="路线页面的底部 TabBar 使用绿色背景，页签文字留在系统导航区域上方">](figures/safe-area-guide-tabs.jpeg)

**使用自定义底部页签**

当页签栏由 Row 实现时，让该 Row 的底边与底部系统避让区域接壤。在 Row 上用 `background` 指定底部延伸，按钮继续在栏的安全区域内布局。点击「探索」或「已收藏」，检查选中状态和页面内容是否随之切换。

<!-- @[safe_area_expand_custom_tabs](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/CustomTabs.ets) -->

```ts
// CustomTabs.ets
@Entry
@Component
struct CustomTabs {
  @State showSaved: boolean = false;

  @Builder
  tab(title: ResourceStr, savedTab: boolean) {
    Button(title)
      .id(savedTab ? 'custom-saved' : 'custom-explore')
      .width(108)
      .fontColor(this.showSaved === savedTab ? Color.White : '#123D38')
      .backgroundColor(this.showSaved === savedTab ? '#1E635A' : '#C4E6DD')
      .onClick(() => {
        this.showSaved = savedTab;
      })
  }

  build() {
    Column() {
      Column({ space: 14 }) {
        Image($r('app.media.trail_map'))
          .width('100%')
          .height(265)
          .objectFit(ImageFit.Cover)
          .borderRadius(16)
        Text(!this.showSaved ? $r('app.string.explore_routes') : $r('app.string.saved_routes'))
          .fontSize(28)
          .fontWeight(FontWeight.Bold)
          .fontColor('#173D3C')
        Text(!this.showSaved ? $r('app.string.coastal_reserve') : $r('app.string.saved_lookout'))
          .fontSize(15)
          .fontColor('#365B57')
      }
      .alignItems(HorizontalAlign.Start)
      .width('100%')
      .layoutWeight(1)
      .padding(20)

      Row({ space: 16 }) {
        this.tab($r('app.string.explore'), false)
        this.tab($r('app.string.saved'), true)
      }
      .width('100%')
      .height(68)
      .justifyContent(FlexAlign.Center)
      .background('#90C9BB', { ignoresLayoutSafeAreaEdges: [LayoutSafeAreaEdge.BOTTOM] })
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#F5F0E4')
  }
}
```

**图12** 自定义页签栏的背景延伸

[<img src="figures/safearea-custom-tabs.jpeg" width="270" alt="Saved 页签处于选中状态，绿色栏背景延伸到底部导航区域">](figures/safearea-custom-tabs.jpeg)

### 滚动类组件场景

聊天页面中的消息会经过半透明会话标题栏和输入栏下方。第一条消息和最后一条消息停靠时仍需完整可读，输入控件也需保持可操作。

把 List 放在内层 Stack 中，通过顶部和底部的 `safeAreaPadding` 为标题栏和输入栏预留空间。两条栏作为外层 Stack 的兄弟组件叠放在列表上方。在 List 内切换 `CONTENT_ONLY` 与 `SAFE_AREA`，调整经过预留区域时消息的可见范围。

<!-- @[safe_area_expand_rolling](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/Rolling.ets) -->

```ts
// Rolling.ets
interface TrailMessage {
  id: number;
  text: ResourceStr;
  mine: boolean;
}

@Entry
@Component
struct Rolling {
  @State extended: boolean = false;
  @State draft: string = '';
  @State messages: TrailMessage[] = [
    { id: 1, text: $r('app.string.chat_message_01'), mine: false },
    { id: 2, text: $r('app.string.chat_message_02'), mine: true },
    { id: 3, text: $r('app.string.chat_message_03'), mine: false },
    { id: 4, text: $r('app.string.chat_message_04'), mine: true },
    { id: 5, text: $r('app.string.chat_message_05'), mine: false },
    { id: 6, text: $r('app.string.chat_message_06'), mine: true },
    { id: 7, text: $r('app.string.chat_message_07'), mine: false },
    { id: 8, text: $r('app.string.chat_message_08'), mine: true },
    { id: 9, text: $r('app.string.chat_message_09'), mine: false },
    { id: 10, text: $r('app.string.chat_message_10'), mine: true },
    { id: 11, text: $r('app.string.chat_message_11'), mine: false },
    { id: 12, text: $r('app.string.chat_message_12'), mine: true },
    { id: 13, text: $r('app.string.chat_message_13'), mine: false },
    { id: 14, text: $r('app.string.chat_message_14'), mine: true },
    { id: 15, text: $r('app.string.chat_message_15'), mine: false },
    { id: 16, text: $r('app.string.chat_message_16'), mine: true }
  ];

  private send(): void {
    const text = this.draft.trim();
    if (text.length > 0) {
      this.messages = [...this.messages, { id: this.messages.length + 1, text: text, mine: true }];
      this.draft = '';
    }
  }

  build() {
    Stack() {
      Stack() {
        List({ space: 10 }) {
          ForEach(this.messages, (message: TrailMessage) => {
            ListItem() {
              Row({ space: 8 }) {
                if (!message.mine) {
                  Text($r('app.string.avatar_initial'))
                    .width(30)
                    .height(30)
                    .textAlign(TextAlign.Center)
                    .borderRadius(15)
                    .backgroundColor('#367779')
                    .fontColor(Color.White)
                }
                Text(message.text)
                  .fontSize(15)
                  .fontColor('#173D45')
                  .constraintSize({ maxWidth: '76%' })
                  .padding({ left: 12, right: 12, top: 11, bottom: 11 })
                  .backgroundColor(message.mine ? '#B8E2D7' : '#FFFFFF')
                  .borderRadius(14)
              }
              .width('100%')
              .padding({ left: 14, right: 14 })
              .justifyContent(message.mine ? FlexAlign.End : FlexAlign.Start)
            }
          }, (message: TrailMessage) => message.id.toString())
        }
        .width('100%')
        .height('100%')
        .id('chat-list')
        .clipContent(this.extended ? ContentClipMode.SAFE_AREA : ContentClipMode.CONTENT_ONLY)
      }
      .width('100%')
      .height('100%')
      .safeAreaPadding({ top: 62, bottom: 60 })

      Column() {
        Row({ space: 10 }) {
          Text($r('app.string.avatar_initial'))
            .width(38)
            .height(38)
            .textAlign(TextAlign.Center)
            .borderRadius(19)
            .backgroundColor('#367779')
            .fontColor(Color.White)
          Column({ space: 2 }) {
            Text($r('app.string.contact_name'))
              .fontSize(19)
              .fontWeight(FontWeight.Medium)
              .fontColor('#173D45')
            Text($r('app.string.conversation_title'))
              .fontSize(12)
              .fontColor('#3C6264')
          }
          .alignItems(HorizontalAlign.Start)
          .layoutWeight(1)
          Button(this.extended ? $r('app.string.clip_extended') : $r('app.string.clip_default'))
            .id('clip-toggle')
            .height(32)
            .fontSize(12)
            .backgroundColor('#256B64')
            .onClick(() => {
              this.extended = !this.extended;
            })
        }
        .width('100%')
        .height(62)
        .padding({ left: 14, right: 14 })
        .backgroundColor('#CEEAF6F5')

        Blank()

        Row({ space: 8 }) {
          TextInput({ text: this.draft, placeholder: $r('app.string.message_hint') })
            .layoutWeight(1)
            .height(38)
            .onChange((value: string) => {
              this.draft = value;
            })
          Button($r('app.string.send_message')).height(36).backgroundColor('#256B64').onClick(() => this.send())
        }
        .width('100%')
        .height(60)
        .padding({ left: 14, right: 14 })
        .backgroundColor('#CEEAF6F5')
      }
      .width('100%')
      .height('100%')
      .hitTestBehavior(HitTestMode.Transparent)
    }
    .width('100%')
    .height('100%')
    .background('#D9EAE9')
  }
}
```

先滚动一段距离，再在同一滚动位置点击裁剪按钮切换模式。对比标题栏下方的消息气泡是否仍可见，然后分别滚到首尾，检查两端消息是否完整停靠。

**图13** 聊天消息在相同滚动位置的裁剪对照

| 按内容区裁剪 | 按安全区域裁剪 |
| --- | --- |
| [<img src="figures/safe-area-guide-scroll-content-only.jpeg" width="270" alt="消息气泡在标题栏下边缘被裁剪">](figures/safe-area-guide-scroll-content-only.jpeg) | [<img src="figures/safe-area-guide-scroll-safe-area.jpeg" width="270" alt="消息气泡经过半透明标题栏下方时仍能看见">](figures/safe-area-guide-scroll-safe-area.jpeg) |

<!--Del-->
**使用动态尺寸的边缘操作区**

系统应用需要让底部操作区按内容尺寸占用空间时，可以使用 `safeAreaInset`。请选择示例工程的 `system` 产品，使用包含该接口的系统 SDK 构建，并使用设备认可的系统应用签名运行。

1. 在宿主 Stack 上设置 `safeAreaInset({ bottom: ... })`，将底部操作区的构建函数交给宿主。主体 Scroll 使用扣除操作区后的布局空间。
2. 将 Scroll 的裁剪模式设为 `ContentClipMode.SAFE_AREA`。运行后点击「显示路线详情」，检查操作区随说明文字出现而增高，主体 Scroll 的底边随之上移。滑动内容，检查操作区保持固定，并观察内容从半透明区域下方经过的效果。
3. 若同一宿主还设置了底部 `safeAreaPadding`，有效避让空间取两者的较大值。需要累计外层空间时，按边检查邻接条件。

<!-- @[safe_area_expand_inset](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/inset/src/main/ets/scenes/Inset.ets) -->

```ts
// Inset.ets
// Build this example with the system SDK that provides safeAreaInset.
@Entry
@Component
struct Inset {
  @State showNote: boolean = false;
  private rows: number[] = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18];

  @Builder
  actions() {
    Column({ space: 8 }) {
      Button(this.showNote ? $r('app.string.hide_route_details') : $r('app.string.show_route_details'))
        .id('toggle-details')
        .onClick(() => {
          this.showNote = !this.showNote;
        })
      if (this.showNote) {
        Text($r('app.string.route_distance'))
          .fontColor('#17364A')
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
            Text($r('app.string.trail_number', item))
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
      .id('inset-scroll')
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
| [<img src="figures/safearea-inset-closed.jpeg" width="270" alt="底部操作区只显示按钮">](figures/safearea-inset-closed.jpeg) | [<img src="figures/safe-area-guide-inset.jpeg" width="270" alt="操作区显示路线说明，滚动内容可经过操作区下方">](figures/safe-area-guide-inset.jpeg) |
<!--DelEnd-->

### 分栏场景

横屏路线详情页同时展示地图和路线说明。左栏地图需要连续覆盖窗口的上、下边缘，右栏的说明和保存按钮则需要避让系统栏。将布局延伸设置在左栏的 Image 上，右栏继续参与 Row 的常规布局。地图上的地名标签作为图像的兄弟组件，继续按左栏容器的安全区域定位。

从上面的导航示例复用 `trail_map.svg`，在横屏下运行。用右栏的地图按钮切换延伸范围，检查背景图是否只在左栏延伸，右栏的文字和保存按钮是否仍位于安全区域内。

<!-- @[safe_area_expand_columns](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/Columns.ets) -->

```ts
// Columns.ets
@Entry
@Component
struct Columns {
  @State extended: boolean = false;
  @State saved: boolean = false;

  build() {
    Row() {
      Stack({ alignContent: Alignment.TopStart }) {
        Image($r('app.media.trail_map'))
          .width(LayoutPolicy.matchParent)
          .height(LayoutPolicy.matchParent)
          .objectFit(ImageFit.Cover)
          .id('route-map')
          .ignoreLayoutSafeArea([LayoutSafeAreaType.SYSTEM],
            this.extended ? [LayoutSafeAreaEdge.TOP, LayoutSafeAreaEdge.BOTTOM] : [])
        Text($r('app.string.coastal_reserve'))
          .fontSize(14)
          .fontWeight(FontWeight.Medium)
          .fontColor('#1C4C46')
          .padding(10)
          .backgroundColor('#EBF5EF')
          .borderRadius(8)
          .margin(14)
      }
      .layoutWeight(3)
      .height('100%')

      Column({ space: 12 }) {
        Text($r('app.string.route_details'))
          .fontSize(12)
          .fontColor('#436A62')
        Text($r('app.string.north_lookout'))
          .fontSize(27)
          .fontWeight(FontWeight.Bold)
          .fontColor('#173D3C')
        Text($r('app.string.column_route_stats'))
          .fontSize(15)
          .fontColor('#365B57')
        Text($r('app.string.column_route_intro'))
          .fontSize(15)
          .fontColor('#435A54')
        Button(this.saved ? $r('app.string.route_saved') : $r('app.string.save_route'))
          .id('save-route')
          .backgroundColor('#256B64')
          .onClick(() => {
            this.saved = !this.saved;
          })
        Button(this.extended ? $r('app.string.map_extended') : $r('app.string.map_safe'))
          .id('map-toggle')
          .backgroundColor('#D1E9E0')
          .fontColor('#173D3C')
          .onClick(() => {
            this.extended = !this.extended;
          })
      }
      .layoutWeight(2)
      .height('100%')
      .padding(20)
      .alignItems(HorizontalAlign.Start)
      .justifyContent(FlexAlign.Center)
      .backgroundColor('#F5F0E4')
    }
    .width('100%')
    .height('100%')
  }
}
```

**图14** 横屏路线页中地图栏的局部延伸

| 地图在安全区域内布局 | 地图延伸到上下窗口边缘 |
| --- | --- |
| [<img src="figures/safearea-map-default.jpeg" width="480" alt="左侧地图在上下系统栏之间，右侧显示路线详情">](figures/safearea-map-default.jpeg) | [<img src="figures/safe-area-guide-columns.jpeg" width="480" alt="左侧地图延伸至上下系统栏，右侧路线说明和按钮位置保持避让">](figures/safe-area-guide-columns.jpeg) |

### 屏幕旋转场景

窗口方向改变后，ArkUI 会根据当前窗口的避让信息重新处理安全区域。地图背景继续向接壤的避让区域延伸，路线卡片按安全区域重新定位。卡片同时显示当前内容区域的尺寸，用于观察方向变化后的布局结果。

- 在工程 `module.json5` 的 `module.abilities` 中将对应 UIAbility 的 `orientation` 设为 `auto_rotation`。具体取值参见[启动方向配置](../quick-start/module-configuration-file.md#abilities标签)。
- 需要避让摄像头挖孔时，在 `module.metadata` 中加入 `{ "name": "avoid_cutout", "value": "true" }`。配置规则参见[安全区域](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md)。

示例沿用 `trail_map.svg`。图15来自 RK 开发板在两种窗口方向下的直接取屏。测试时通过窗口 API 显式指定竖屏和横屏，以观察布局响应。旋转传感器和实体挖孔的避让表现应在对应设备上验证。

<!-- @[safe_area_expand_rotation](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/Rotation.ets) -->

```ts
// Rotation.ets
@Entry
@Component
struct Rotation {
  @State viewportWidth: number = 0;
  @State viewportHeight: number = 0;
  @State saved: boolean = false;

  @Builder
  map() {
    Image($r('app.media.trail_map'))
      .syncLoad(true)
      .width('100%')
      .height('100%')
      .objectFit(ImageFit.Cover)
  }

  build() {
    Stack({ alignContent: Alignment.BottomStart }) {
      Column({ space: 8 }) {
        Text($r('app.string.north_lookout'))
          .fontSize(25)
          .fontWeight(FontWeight.Bold)
          .fontColor('#183B39')
        Text($r('app.string.window_content', this.viewportWidth, this.viewportHeight))
          .fontSize(14)
          .fontColor('#335D58')
          .id('window-size')
        Button(this.saved ? $r('app.string.route_saved') : $r('app.string.save_route'))
          .backgroundColor('#256B64')
          .onClick(() => {
            this.saved = !this.saved;
          })
      }
      .alignItems(HorizontalAlign.Start)
      .padding(16)
      .margin(16)
      .borderRadius(14)
      .backgroundColor('#F7F3E8')
    }
    .width('100%')
    .height('100%')
    .background(this.map(), { ignoresLayoutSafeAreaEdges: [LayoutSafeAreaEdge.ALL] })
    .onAreaChange((_, area) => {
      this.viewportWidth = Math.round(Number(area.width));
      this.viewportHeight = Math.round(Number(area.height));
    })
  }
}
```

**图15** RK 开发板竖屏和横屏的窗口布局

| 竖屏 | 横屏 |
| --- | --- |
| [<img src="figures/safe-area-guide-portrait.jpeg" width="270" alt="竖屏实拍，路线卡片显示当前内容区域尺寸">](figures/safe-area-guide-portrait.jpeg) | [<img src="figures/safe-area-guide-landscape.jpeg" width="480" alt="横屏实拍，背景与路线卡片随窗口重新布局，卡片显示横屏内容区域尺寸">](figures/safe-area-guide-landscape.jpeg) |

**图16** 摄像头挖孔随方向变化的避让原理示意

[<img src="figures/safe-area-guide-rotation.png" width="760" alt="竖屏时挖孔位于顶部状态栏的避让区域内。切换到图示横屏方向后，右侧形成挖孔避让区域，安全区域右边界向内调整。">](figures/safe-area-guide-rotation.png)

图16以启用挖孔避让的设备为例。实际避让区域取决于设备形态和窗口状态。

### 切换默认避让延伸行为

多个 List 需要统一采用安全区域裁剪时，从 API version 26.1.0 开始，可通过 [UIContext.applyDefaultImmersiveStrategy](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#applydefaultimmersivestrategy) 在应用首次布局前设置默认行为。只调整一个列表时，可直接设置该 List 的 `clipContent`。List 的显式裁剪设置优先于应用默认策略。

1. 在首次布局前调用接口。示例通过独立的 `StrategyAbility` 加载策略页面，由页面在 `aboutToAppear` 中启用 `ImmersiveStrategy.LIST_EXPAND_SAFE_AREA`。可用策略参见 [ImmersiveStrategy](../reference/apis-arkui/arkui-ts/ts-appendix-enums.md#immersivestrategy)。
2. 参考[示例工程中的冷启动命令](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/README_zh.md#使用说明)，将 `strategy` 启动参数分别设为 `off` 和 `on`。每次启动前先停止应用，确保策略在首次布局前设置。
3. 两次启动后分别滚动列表，观察顶部预留区域是否显示经过的列表项。

<!-- @[safe_area_expand_strategy](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/Strategy.ets) -->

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
            Text($r('app.string.trail_number', row))
              .width('100%')
              .height(56)
              .padding({ left: 16 })
              .backgroundColor(row % 2 === 0 ? '#DBF3ED' : '#DDEBFF')
          }
        }, (row: number) => row.toString())
      }
      .width('100%')
      .height('100%')
      .id('strategy-list')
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
| [<img src="figures/safe-area-guide-strategy-off.jpeg" width="270" alt="列表项在顶部内容边界处裁剪">](figures/safe-area-guide-strategy-off.jpeg) | [<img src="figures/safe-area-guide-strategy-on.jpeg" width="270" alt="列表项经过顶部留白和状态栏下方时仍可见">](figures/safe-area-guide-strategy-on.jpeg) |
