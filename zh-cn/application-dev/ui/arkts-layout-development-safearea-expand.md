# 安全区域延伸
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @camlostshi-->
<!--Designer: @camlostshi-->
<!--Tester: @Brilliantry_Rui-->
<!--Adviser: @Brilliantry_Rui-->

在全面屏设备上构建沉浸式页面，需要同时处理好内容避让与边缘延伸。状态栏、底部导航区域和摄像头挖孔可能占用部分窗口空间。正文、图标和交互控件需要避开这些位置，以免内容被遮挡或交互受到干扰。页面背景、封面图或滚动内容如果也只显示在安全区域内，屏幕边缘容易留下生硬的留白或色块断层。

在未开启窗口全屏布局时，ArkUI默认将常规布局流中的组件约束在安全区域内，应用无需额外处理即可保证显示与交互正常。在此基础上，**安全区域延伸**允许页面保留默认避让，仅让需要铺展的背景、组件或滚动内容在布局或绘制阶段进入邻接的避让区域，开发者无需接管整个窗口并手动计算各边避让矩形。

页面设计通常先明确需要保持可读或可操作的前景内容，再按目标决定延伸方式与方向。下列场景可以组合应用于同一页面。

- 要让**背景或视频画面贴合窗口边缘**，可将页面底色、背景图或视频画面延伸至接壤的避让区域。正文与操作按钮仍留在安全区域内，参见[延伸背景和视频画面](#延伸背景和视频画面)。
- 要**按边延伸组件布局或叠加组件级避让**，可按指定边将装饰层延伸至系统避让区域，也可以用[safeAreaPadding](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#safeareapadding14)为悬浮栏预留空间。多层连续邻接的避让区域可以累计，参见[按边延伸组件布局](#按边延伸组件布局)。
- 要让**应用栏位与系统栏衔接**，可利用Navigation、Tabs的默认处理，也可配置自定义页签栏的背景，参见[导航和页签](#导航和页签)。
- 要**放宽滚动内容的可见范围**，可在保持原有停靠位置的同时，让列表内容经过半透明栏位和系统栏下方，参见[滚动内容的裁剪与停靠](#滚动内容的裁剪与停靠)。
- 要**适配窗口方向变化与分栏**，可按当前避让信息更新布局，也可以单独延伸地图等指定栏位，参见[窗口方向变化与分栏](#窗口方向变化与分栏)。

本文基于ArkUI默认避让机制。如果业务需要让整个窗口参与全屏布局、控制系统栏显隐或自行监听并计算窗口避让信息，请参见[窗口沉浸式](../windowmanager/immersive-window-feature.md)。

## 基本概念

**避让区域**是布局时为系统元素、硬件遮挡或组件边缘内容预留的区域。**安全区域**是避让后可用于布局的区域。同一窗口内，容器也可以为其子内容定义组件级安全区域。

**图1** 窗口范围、系统避让区域与页面安全区域

[<img src="figures/safearea-window.png" width="680" alt="窗口顶部和底部为系统避让区域，页面内容默认在中间的安全区域内布局">](figures/safearea-window.png)

- **系统避让区域**由窗口环境提供。图1以全屏主窗口为例，顶部为状态栏，底部为导航区域（可表现为导航条或三键导航）。启用挖孔避让后，摄像头挖孔所在的边也会参与避让。软键盘弹出时的页面调整方式由[键盘避让模式](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#setkeyboardavoidmode11)决定。
- **组件级避让区域**由容器为子内容预留。使用[safeAreaPadding](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#safeareapadding14)时，子内容默认避开相应边上的预留空间，支持安全区域延伸的子组件可按边利用该空间。若仅需普通布局留白，请使用`padding`。

<!--Del-->
系统应用可以使用[safeAreaInset](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area-sys.md#safeareainset)在容器边缘放置工具栏或操作区，按实际占用尺寸为主体内容预留组件级避让区域。该系统接口从API版本26.1.0开始支持，需使用包含相应声明的系统SDK。
<!--DelEnd-->

## 实现原理

### 延伸区域的判定规则

延伸按边独立判定。本文用**接壤**描述几何条件，即目标组件的边缘与避让区域在该方向上边界相接。用**邻接**描述由接壤建立的关系。支持累计延伸的能力会沿该方向追踪连续邻接的避让区域，直到遇到间隔或到达窗口边界。

以目标组件为参照，图2中的祖父容器和父容器各设置四边等宽的安全区内边距。右组的父容器另加一圈普通内边距，用斜纹表示。

**图2** 有无普通内边距时的顶部延伸前后对照

[<img src="figures/safe-area-guide-adjacency.png" width="800" alt="左组无隔断，右组有普通内边距。两组各对照延伸前与延伸后。虚线表示延伸前的顶边，半透明填色表示新增范围。左组延伸到窗口顶边，右组止于父容器避让区域。">](figures/safe-area-guide-adjacency.png)

两组都只开启顶部延伸。虚线保留目标组件的原顶边，半透明填色标出新增范围。左组的顶部避让区域依次接壤并形成连续邻接，延伸可跨越两层组件级避让区域直达窗口顶边。右组的普通内边距隔开了两层避让区域，延伸止于父容器安全区内边距的上沿。边框或外边距若在该方向形成间隔，同样会中断累计。具体效果可通过[按边延伸组件布局](#按边延伸组件布局)复现。

需要在从右到左（RTL）的界面中保持语义一致时，优先按逻辑边设置。`START`和`END`会随布局方向映射到物理边，顶部和底部仍分别使用`TOP`和`BOTTOM`。

<!--Del-->
同一容器在同一物理边同时设置`safeAreaPadding`和`safeAreaInset`时，有效避让范围取两者的较大值。跨容器时，仍按同一方向上的邻接关系累计。
<!--DelEnd-->

### 绘制延伸与布局延伸的差异

以全屏主窗口为例，先看ArkUI默认避让后的组件范围，再看绘制范围和布局范围各自怎样延伸。

**正常布局**

ArkUI默认避让窗口顶部和底部的系统避让区域。目标组件在避让后的安全区域内测量、定位，并在相同范围内绘制背景。

**图3** 正常布局下的组件范围

[<img src="figures/safearea-normal-layout.png" width="784" alt="左侧为正视图，右侧为爆炸图。目标组件位于上下避让区域之间，深绿色布局边框和浅绿色绘制填色重合。">](figures/safearea-normal-layout.png)

**绘制安全区域延伸**

绘制安全区域延伸调整组件的可见绘制范围。目标组件及其前景继续按原有范围测量和定位。

**图4** 绘制安全区域延伸后的组件范围

[<img src="figures/safe-area-guide-layout-drawing.png" width="784" alt="左侧正视图显示浅绿色绘制范围扩大，深绿色布局边框留在原位。右侧爆炸图中，绘制层在布局层后方。">](figures/safe-area-guide-layout-drawing.png)

- 使用[background](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#background10)可让背景绘制进入邻接的避让区域。自定义背景按扩大后的背景范围布局，宿主及其前景仍保持原位。
- 使用[clipContent](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#clipcontent14)并设置为[ContentClipMode.SAFE_AREA](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#contentclipmode14枚举说明)时，滚动子项经过避让区域仍保持可见，容器自身布局约束不变，首尾项仍停靠在原有位置。滚动容器的背景需单独设置。
- 目标组件已与避让区域接壤时，若边缘仍有留白，请检查父容器是否按原边界裁剪子组件。滚动容器优先使用自身的内容裁剪接口，设置背景前也应核对容器的[默认裁剪限制](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#backgroundoptions20对象说明)。

**布局安全区域延伸**

使用[ignoreLayoutSafeArea](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20)后，ArkUI会将邻接且可延伸的区域纳入目标组件在对应方向上的布局约束。组件按延伸后的范围重新测量和定位，其子内容也随之重新定位。

**图5** 布局安全区域延伸后的组件范围

[<img src="figures/safearea-layout-extension.png" width="784" alt="左侧正视图显示深绿色布局边框和浅绿色绘制填色同时扩大。右侧爆炸图中，绘制层在布局层后方。">](figures/safearea-layout-extension.png)

- 组件尺寸和对齐受父容器约束。对应维度设置为[LayoutPolicy.matchParent](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#layoutpolicy15)时，组件可在父容器约束允许的范围内使用新增空间。宽高分轴判断，仅延伸顶部和底部时主要影响高度和纵向位置。固定尺寸组件保持原有宽高，位置可能随父容器对齐方式变化。
- 仅需延伸装饰图或媒体画面时，可把属性设在相应节点上。按钮等交互控件作为其兄弟组件，继续由原容器按安全区域布局。滚动容器内的子组件沿滚动方向延伸时仍受容器约束。
- 按[LayoutSafeAreaType.SYSTEM](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#layoutsafeareatype12)启用布局安全区域延伸时，连续邻接的组件级避让区域同样会参与累计。由于系统避让区域内的事件可能优先由系统响应，交互控件仍应放在安全区域内。

## 能力与选型

建议按实际要实现的效果选择接口，完整参数规格与约束可点击对应接口查看参考文档。

| 开发目标 | 推荐能力与接口 | 适用条件与版本说明 |
| --- | --- | --- |
| 让纯色或自定义背景延伸至边缘 | [background](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#background10)、[ignoresLayoutSafeAreaEdges](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#backgroundoptions20对象说明) | 从API版本20开始，传入颜色时默认向所有接壤的避让边延伸。传入自定义背景或需要限定纯色方向时，通过`ignoresLayoutSafeAreaEdges`指定[LayoutSafeAreaEdge](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#layoutsafeareaedge12)。 |
| 让组件在邻接避让区域内重新测量和定位 | [ignoreLayoutSafeArea](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20)、[LayoutPolicy.matchParent](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#layoutpolicy15) | 从API版本20开始支持。适合独立视频、地图、装饰层等需要改变布局范围的组件，可按指定边累计延伸。 |
| 为悬浮栏、输入区预留组件级避让区域 | [safeAreaPadding](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#safeareapadding14) | 从API版本14开始支持。按指定边和尺寸预留空间，可与布局延伸、背景延伸及滚动裁剪组合使用。 |
| 让导航栏、底部页签栏背景与系统栏衔接 | [Navigation](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md)、[Tabs](../reference/apis-arkui/arkui-ts/ts-container-tabs.md) | 从API版本11开始具备默认安全区域处理。Navigation受栏位显示状态与布局模式约束。底部Tabs支持延伸背景，固定栏高与内容叠放条件参见[导航和页签](#导航和页签)。 |
| 让单个滚动容器的子项经过避让区域时保持可见 | [clipContent](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#clipcontent14)（[ContentClipMode.SAFE_AREA](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#contentclipmode14枚举说明)） | 从API版本14开始支持。仅放宽子项裁剪范围，容器保持原有布局与首尾项停靠位置。 |
| 为应用内多个List统一启用安全区域裁剪 | [UIContext.applyDefaultImmersiveStrategy](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#applydefaultimmersivestrategy)（[ImmersiveStrategy.LIST_EXPAND_SAFE_AREA](../reference/apis-arkui/arkui-ts/ts-appendix-enums.md#immersivestrategy)） | 从API版本26.1.0开始支持。需在应用首次布局前调用。单个List显式设置具体`clipContent`模式时，以该组件的设置为准。 |
| 维护存量工程中的系统避让区绘制延伸 | [expandSafeArea](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#expandsafearea) | 仅用于系统避让区域的绘制延伸。维护已有工程时可继续保留。涉及组件级避让区域或新开发页面，优先选用上述背景、布局或滚动裁剪能力。 |

<!--Del-->
从API版本26.1.0开始，系统应用可使用[safeAreaInset](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area-sys.md#safeareainset)在容器边缘放置操作区，按实际占用尺寸为主体内容预留组件级避让区域。构建时需使用包含该接口声明的系统SDK。
<!--DelEnd-->

## 典型场景开发指导

以下示例均基于Stage模型，覆盖从基础背景延伸到滚动裁剪与窗口方向适配的典型组合。在DevEco Studio中打开[SafeAreaExpand示例工程](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkUISample/SafeAreaExpand)，选择`default`产品运行公开示例。移植时，请将对应模块的字符串、图片和视频资源一并复制到应用工程。运行效果图采用统一显示比例，点击图片可查看设备原图。

### 延伸背景和视频画面

纯色和自定义图片背景通常采用**绘制安全区域延伸**，在不影响前景按钮位置的前提下铺满系统栏。独立视频节点则适合采用**布局安全区域延伸**，让视频画面参与全高度测量，同时将播放控制区作为兄弟节点保留在安全区域内。

**设置纯色或图片背景**

本例使用`Stack`、[background](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#background10)和[ignoresLayoutSafeAreaEdges](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#backgroundoptions20对象说明)。

1. 将示例图片[coast.svg](figures/safe-area-guide-coast.svg)保存至`entry/src/main/resources/base/media/coast.svg`。
2. 在承载前景的`Stack`上调用`background`。传入纯色时，背景默认向接壤边延伸。传入自定义图片构建函数时，将`ignoresLayoutSafeAreaEdges`设为顶部和底部。示例对小型本地图片开启`syncLoad(true)`，以便构建背景时可取得图像。
3. 运行后切换纯色与图片背景，两种背景均会铺满上下系统栏，前景按钮保持居中且位置不变。

<!-- @[safe_area_expand_background](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/Background.ets) -->

```ts
// 在同一页面切换纯色和图片背景，观察上下边缘的覆盖范围和前景按钮的位置。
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
        // 明确指定自定义背景要延伸的边，前景继续按Stack的原有布局定位。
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

本例使用[Video](../reference/apis-arkui/arkui-ts/ts-media-components-video.md#video)、[ignoreLayoutSafeArea](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20)和[VideoController](../reference/apis-arkui/arkui-ts/ts-media-components-video.md#videocontroller)。

1. 将示例工程`entry/src/main/resources/rawfile/`下的`coast.mp4`复制到应用工程并通过`$rawfile('coast.mp4')`引用，预览图沿用上例的`coast.svg`。
2. 为独立布局的`Video`设置`LayoutPolicy.matchParent`和`ignoreLayoutSafeArea`，按顶部和底部延伸布局范围。配合`ImageFit.Cover`铺满区域时，若视频与容器宽高比不一致，画面的部分区域会被裁剪。
3. 关闭内置控制栏，通过`VideoController`连接安全区域内的播放和暂停按钮。运行后视频画面会延伸至系统栏下方，控制栏仍停留在底部导航区域上方并可正常响应点击。

<!-- @[safe_area_expand_video_area](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/VideoArea.ets) -->

```ts
// 让视频画面延伸至上下避让区域，播放按钮和进度文字继续按安全区域布局。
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
        // 只延伸Video的布局范围，作为兄弟节点的播放控制区继续避让。
        .ignoreLayoutSafeArea([LayoutSafeAreaType.SYSTEM],
          [LayoutSafeAreaEdge.TOP, LayoutSafeAreaEdge.BOTTOM])
        .onStart(() => {
          this.playing = true;
        })
        .onPause(() => {
          this.playing = false;
        })
        // PlaybackInfo.time的单位为秒（s）。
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

### 按边延伸组件布局

需要改变组件的测量和定位时，可使用[ignoreLayoutSafeArea](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20)按边延伸。页面仅有系统避让区域时，组件可向接壤的系统避让区域延伸。如果外层容器还通过[safeAreaPadding](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#safeareapadding14)为自定义标题或工具栏预留了组件级避让区域，只要各层避让区域连续接壤，延伸便可跨层累计。

**延伸至系统避让区域**

本例使用`Stack`、[LayoutPolicy.matchParent](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#layoutpolicy15)和[ignoreLayoutSafeArea](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20)。

1. 在同一个`Stack`中放置渐变背景`Column`与前景按钮，并为`Column`的宽高设置`LayoutPolicy.matchParent`。
2. 仅对`Column`设置顶部和底部的布局安全区域延伸（方向参数显式传入空数组`[]`时关闭本例的布局延伸），按钮继续由`Stack`居中布局。
3. 运行后切换延伸状态，渐变层会覆盖上下系统避让区域，而前景按钮的纵向位置保持稳定。

<!-- @[safe_area_expand_system_area](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/SystemArea.ets) -->

```ts
// 切换渐变装饰层的上下延伸，观察背景覆盖范围和居中按钮的位置。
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
        // 省略方向参数时默认选择所有边。本例传入显式空数组关闭布局延伸。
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

**图8** 启用布局安全区域延伸前后的渐变背景覆盖范围

| 默认布局 | 向顶部和底部延伸 |
| --- | --- |
| [<img src="figures/safe-area-guide-system-default.jpeg" width="270" alt="渐变限制在安全区域内，上下系统栏为白色">](figures/safe-area-guide-system-default.jpeg) | [<img src="figures/safe-area-guide-system-extended.jpeg" width="270" alt="渐变延伸至上下系统栏，按钮保持居中">](figures/safe-area-guide-system-extended.jpeg) |

**叠加组件级避让区域并验证邻接累计**

本例使用嵌套`Stack`、[safeAreaPadding](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#safeareapadding14)和[ignoreLayoutSafeArea](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20)。

当页面需要为悬浮标题栏或工具栏预留组件级避让区域时，可在外层容器叠加`safeAreaPadding`。本例用两层`Stack`对照避让区域连续接壤和被普通`padding`隔断时的延伸范围。

1. 分别为外层和内层`Stack`的顶部设置`36vp`和`32vp`的`safeAreaPadding`，仅让内层蓝色装饰条向顶部延伸，文字和按钮保留默认避让。
2. 初始状态下，两层组件级避让区域与顶部系统避让区域连续接壤，蓝色装饰条会依次穿过三段区域直达窗口顶边。
3. 点击按钮为内层`Stack`增加`24vp`普通顶部`padding`后，连续邻接被隔断，蓝色装饰条止于内层避让区域上沿，外侧避让区域重新露出。

<!-- @[safe_area_expand_adjacent_area](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/AdjacentArea.ets) -->

```ts
// 切换父容器的普通内边距，观察顶部延伸如何沿连续邻接的避让区域累计。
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
      // 普通内边距在顶部形成间隔，阻断与外层避让区域的连续邻接。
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

### 导航和页签

标题栏、工具栏和页签栏的背景常需与系统栏衔接成连续色带。本节分别演示[Navigation](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md)、[Tabs](../reference/apis-arkui/arkui-ts/ts-container-tabs.md)的默认延伸能力以及自定义底部页签栏的配置方式。三个示例共用的[trail_map.svg](figures/safearea-trail-map.svg)和[coast.svg](figures/safe-area-guide-coast.svg)需保存至`entry/src/main/resources/base/media/`。

**使用Navigation**

本例使用[Navigation](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md)和[toolbarConfiguration](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#toolbarconfiguration10)。

通过`Navigation`管理标题栏和底部工具栏，并为两者配置背景色后，底部工具栏与系统导航区域接壤时，背景可随栏位默认延伸。收藏路线按钮仍位于安全区域内。若正文内容也需要向外延伸布局，需按[Navigation.ignoreLayoutSafeArea](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#ignorelayoutsafearea12)的约束隐藏对应栏位或将其设为`BarStyle.STACK`。

<!-- @[safe_area_expand_navigation_bars](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/NavigationBars.ets) -->

```ts
// 通过Navigation的底部工具栏提供收藏操作，观察工具栏背景与系统导航区域的衔接。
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
    // 底部工具栏接壤系统导航区域时，栏位背景可默认延伸。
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

**图10** Navigation底部工具栏与系统导航区域的衔接

[<img src="figures/safe-area-guide-navigation.jpeg" width="270" alt="绿色工具栏背景延伸到底部系统导航区域，工具栏文字在导航按键上方">](figures/safe-area-guide-navigation.jpeg)

**使用底部Tabs**

本例使用[Tabs](../reference/apis-arkui/arkui-ts/ts-container-tabs.md)和[barBackgroundColor](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#barbackgroundcolor10)。

使用`BarPosition.End`将页签栏置于底部并通过`barBackgroundColor`设置背景色。TabBar底边与系统导航区域接壤时，背景可向下延伸，页签文字仍位于系统导航区域上方。若需设置固定栏高，请核对[barHeight](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#barheight)在目标版本下的延伸条件。若需让页面内容延伸至TabBar下方，可通过[barOverlap](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#baroverlap)配置叠放方式并检查裁剪设置。从API版本26.1.0开始，[BarOverlapMode.SAFE_AREA_PADDING](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#baroverlapmode)可将TabBar区域统一作为`TabContent`的安全区内边距处理。

<!-- @[safe_area_expand_tabs_area](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/TabsArea.ets) -->

```ts
// 用底部Tabs切换路线与收藏，观察页签栏背景如何延伸至系统导航区域。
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
    // 页签栏背景可向接壤的底部避让区域延伸，页签文字仍避让系统导航区域。
    .barBackgroundColor('#90C9BB')
    .width('100%')
    .height('100%')
  }
}
```

**图11** 底部TabBar的背景延伸

[<img src="figures/safe-area-guide-tabs.jpeg" width="270" alt="路线页面的底部TabBar使用绿色背景，页签文字留在系统导航区域上方">](figures/safe-area-guide-tabs.jpeg)

**使用自定义底部页签**

本例使用`Row`和[background](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#background10)（`ignoresLayoutSafeAreaEdges`）。

使用`Row`自定义底部页签栏时，让`Row`底边与底部系统避让区域接壤，并通过`background`指定`LayoutSafeAreaEdge.BOTTOM`。栏背景可延伸至窗口底边，页签按钮仍在安全区域内布局。

<!-- @[safe_area_expand_custom_tabs](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/CustomTabs.ets) -->

```ts
// 在Stack中叠放内容和自定义底部页签栏，让页签栏的背景延伸到窗口底边。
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
      // 将Row的背景延伸方向限定在底部，页签按钮继续按Row原有的布局定位。
      .background('#90C9BB', { ignoresLayoutSafeAreaEdges: [LayoutSafeAreaEdge.BOTTOM] })
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#F5F0E4')
  }
}
```

**图12** 自定义页签栏的背景延伸

[<img src="figures/safearea-custom-tabs.jpeg" width="270" alt="Saved页签处于选中状态，绿色栏背景延伸到底部导航区域">](figures/safearea-custom-tabs.jpeg)

### 滚动内容的裁剪与停靠

列表或聊天页面常带有半透明顶部标题栏和底部输入栏。使用[clipContent](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#clipcontent14)放宽裁剪范围后，滚动子项经过栏位及系统栏下方时仍可保持可见，而滚动容器本身仍在安全区域内布局，确保首尾项完整停靠。页面仅调整单个滚动容器时可直接配置`clipContent`。若应用内多个`List`需统一行为，可使用应用级默认策略。

**控制单个列表的滚动裁剪范围**

本例使用`Stack`、[safeAreaPadding](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#safeareapadding14)、`List`和[clipContent](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#clipcontent14)（[ContentClipMode.SAFE_AREA](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#contentclipmode14枚举说明)）。

将`List`置于内层`Stack`中，通过上下`safeAreaPadding`为标题栏和输入栏预留空间。两个栏位放在同一个`Column`中，再由外层`Stack`叠放到列表上方。通过[background](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#background10)将两条半透明背景分别延伸至顶部和底部，栏位内的控件仍按安全区域布局。`Column`设置`HitTestMode.Transparent`以便列表接收滚动事件。

<!-- @[safe_area_expand_rolling](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/Rolling.ets) -->

```ts
// 将标题栏和输入栏的背景铺到窗口边缘，再切换列表裁剪范围观察上下两端的消息。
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
                  .padding({ left: 12, right: 12, top: 15, bottom: 15 })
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
        // 切换子项的可见范围，List的布局范围和首尾停靠位置保持一致。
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
        .id('chat-header')
        .padding({ left: 14, right: 14 })
        // 只延伸背景，标题和裁剪按钮继续按安全区域布局。
        .background('#BDEAF6F5', { ignoresLayoutSafeAreaEdges: [LayoutSafeAreaEdge.TOP] })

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
        .id('chat-input-bar')
        .padding({ left: 14, right: 14 })
        .background('#BDEAF6F5', { ignoresLayoutSafeAreaEdges: [LayoutSafeAreaEdge.BOTTOM] })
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

先将列表滚到中段，再在同一位置切换裁剪模式。图13中的标题栏和输入栏都延伸到了窗口边缘。左图使用`CONTENT_ONLY`，消息在标题栏下沿和输入栏上沿截断。右图使用`SAFE_AREA`，消息可以从两条半透明栏位下方透出，经过系统避让区域，一直显示到窗口的上下边缘。滚到首项或末项时，消息仍按安全区域的布局边界停靠。

**图13** 聊天消息在相同滚动位置的裁剪对照

| `CONTENT_ONLY` | `SAFE_AREA` |
| --- | --- |
| [<img src="figures/safe-area-guide-scroll-content-only.jpeg" width="270" alt="两条半透明栏位背景延伸至窗口边缘，消息在标题栏下沿和输入栏上沿被截断">](figures/safe-area-guide-scroll-content-only.jpeg) | [<img src="figures/safe-area-guide-scroll-safe-area.jpeg" width="270" alt="上下栏位仍位于同一位置，透过背景的消息一直显示到窗口上下边缘">](figures/safe-area-guide-scroll-safe-area.jpeg) |

**为多个List统一设置默认裁剪策略**

本例使用[UIContext.applyDefaultImmersiveStrategy](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#applydefaultimmersivestrategy)和[ImmersiveStrategy.LIST_EXPAND_SAFE_AREA](../reference/apis-arkui/arkui-ts/ts-appendix-enums.md#immersivestrategy)。

从API版本26.1.0开始，若应用内多个`List`需要统一采用安全区域裁剪，可在首次布局前调用`UIContext.applyDefaultImmersiveStrategy`统一配置默认策略。单个`List`显式设置的`clipContent`（非`DEFAULT`）仍优先于应用默认策略。

1. 在同一`Row`中横向排列三个纵向滚动的`List`。在包住`Row`的`Stack`上设置上下`safeAreaPadding`，使组件级避让区域分别接壤顶部和底部的系统避让区域。三列均使用应用的默认裁剪行为。
2. 从示例首页打开「列表默认策略」。点击「重启并启用安全区域裁剪」时，示例通过[ApplicationContext.restartApp](../reference/apis-ability-kit/js-apis-inner-application-applicationContext.md#applicationcontextrestartapp12)重启应用并回到同一页。`StrategyAbility`读取启动参数，页面在`aboutToAppear`中应用策略。
3. 重新打开后，三列从相同的初始滚动位置显示。比较图14中三列在上下预留区域内的可见范围。点击「重启并恢复默认裁剪」可以回到原来的效果。

<!-- @[safe_area_expand_strategy](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/Strategy.ets) -->

```ts
// 让三列List使用应用默认裁剪策略，重启后对比它们在上下避让区域中的显示效果。
import { LengthMetrics } from '@kit.ArkUI';
import { hilog } from '@kit.PerformanceAnalysisKit';

@Entry
@Component
struct Strategy {
  @StorageProp('useImmersiveStrategy') useStrategy: boolean = false;
  @State restarting: boolean = false;
  private columns: number[] = [0, 1, 2];
  private scrollers: Scroller[] = [new Scroller(), new Scroller(), new Scroller()];
  private colors: string[] = ['#B9DED4', '#C8DBF4', '#EADBC3'];
  private rows: number[] = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20];

  aboutToAppear(): void {
    // 在应用首次布局前设置默认策略。单个List显式设置具体的clipContent时，以该组件的设置为准。
    if (this.useStrategy) {
      this.getUIContext().applyDefaultImmersiveStrategy(ImmersiveStrategy.LIST_EXPAND_SAFE_AREA);
    }
  }

  private restartWithStrategy(): void {
    const context = this.getUIContext().getHostContext();
    if (!context) {
      return;
    }
    this.restarting = true;
    try {
      // 默认策略只在首次布局前生效。重启并将下一次启动的模式交给StrategyAbility。
      context.getApplicationContext().restartApp({
        abilityName: 'StrategyAbility',
        parameters: { strategy: this.useStrategy ? 'off' : 'on' }
      });
    } catch (error) {
      this.restarting = false;
      hilog.error(0xF811, '[Sample_SafeAreaExpand]', 'Unable to restart: %{public}s', (error as Error).message);
      this.getUIContext().getPromptAction().showToast({ message: $r('app.string.strategy_restart_failed') });
    }
  }

  @Builder
  routeList(column: number) {
    List({ scroller: this.scrollers[column], space: 4 }) {
      ForEach(this.rows, (row: number) => {
        ListItem() {
          Text($r('app.string.trail_number', column * this.rows.length + row))
            .width('100%')
            .height(55)
            .textAlign(TextAlign.Center)
            .fontColor('#173D45')
            .backgroundColor(row % 2 === 0 ? this.colors[column] : '#F7FAF9')
        }
      }, (row: number) => row.toString())
    }
    .layoutWeight(1)
    .height('100%')
    .id(`strategy-list-${column}`)
    .scrollBar(BarState.Off)
    .onAppear(() => this.scrollers[column].scrollToIndex(4, false, ScrollAlign.START, {
      extraOffset: LengthMetrics.vp(37)
    }))
  }

  build() {
    Stack({ alignContent: Alignment.Top }) {
      Stack() {
        Row({ space: 6 }) {
          ForEach(this.columns, (column: number) => {
            this.routeList(column)
          }, (column: number) => column.toString())
        }
        .width('100%')
        .height('100%')
        .padding({ left: 8, right: 8 })
      }
      .width('100%')
      .height('100%')
      .safeAreaPadding({ top: 64, bottom: 32 })

      Button(this.useStrategy ? $r('app.string.strategy_restart_off') : $r('app.string.strategy_restart_on'))
        .id('strategy-toggle')
        .height(36)
        .constraintSize({ minWidth: 208 })
        .margin({ top: 8 })
        .backgroundColor('#256B64')
        .enabled(!this.restarting)
        .onClick(() => this.restartWithStrategy())
    }
    .width('100%')
    .height('100%')
    .background('#E8F0F2')
  }
}
```

**图14** 三列列表应用默认裁剪策略前后的对照

| 使用组件默认行为 | 应用列表安全区域裁剪策略 |
| --- | --- |
| [<img src="figures/safe-area-guide-strategy-off.jpeg" width="270" alt="三列列表项统一在上下内容区边界处裁剪">](figures/safe-area-guide-strategy-off.jpeg) | [<img src="figures/safe-area-guide-strategy-on.jpeg" width="270" alt="启用应用默认策略后，三列列表项均可显示到上下预留区域">](figures/safe-area-guide-strategy-on.jpeg) |

<!--Del-->
**使用动态尺寸的边缘操作区（系统应用）**

本例使用[safeAreaInset](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area-sys.md#safeareainset)、`Scroll`和[clipContent](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#clipcontent14)（[ContentClipMode.SAFE_AREA](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#contentclipmode14枚举说明)）。

系统应用需要让底部操作区按自身内容高度动态占用避让空间时，可使用`safeAreaInset`（API版本26.1.0起支持）。请选择示例工程的`system`产品，使用包含该接口的系统SDK构建，并以系统应用签名运行。

1. 在宿主`Stack`上设置`safeAreaInset({ bottom: ... })`，由宿主管理底部操作区。主体`Scroll`使用扣除操作区后的布局空间。
2. 将`Scroll`的裁剪模式设为`ContentClipMode.SAFE_AREA`。滚动时操作区保持固定，内容可以从半透明操作区下方经过。
3. 收起操作区并滚到末项。展开路线详情后再次滚到底。操作区增高时，`Scroll`的布局底边上移，末项的下沿停在新的布局底边处。

同一容器在同一物理边同时设置`safeAreaPadding`和`safeAreaInset`时，有效避让范围取两者的较大值。跨容器时，仍按同一方向上的邻接关系累计。

<!-- @[safe_area_expand_inset](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/inset/src/main/ets/scenes/Inset.ets) -->

```ts
// 展开或收起底部操作区，观察操作区占用的高度如何影响Scroll的布局和显示范围。
// 系统应用示例，需使用包含safeAreaInset声明的系统SDK构建。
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
    // 按操作区实际占用的高度动态预留底部避让区域。
    .safeAreaInset({ bottom: { content: () => { this.actions(); } } })
  }
}
```

两次都滚到底，对照末项和底部操作区上沿的位置。

| 收起后滚到底 | 展开后滚到底 |
| --- | --- |
| [<img src="figures/safearea-inset-closed.jpeg" width="270" alt="收起底部操作区并滚到底，末项停在按钮所在区域的上方">](figures/safearea-inset-closed.jpeg) | [<img src="figures/safe-area-guide-inset.jpeg" width="270" alt="展开路线详情并滚到底，末项随操作区上沿一起抬高">](figures/safe-area-guide-inset.jpeg) |
<!--DelEnd-->

### 窗口方向变化与分栏

横屏分栏或屏幕旋转会改变组件与系统避让区域的邻接关系。在分栏页面中，通常仅需延伸媒体或地图所在的局部栏位。在窗口方向动态变化时，则需配合工程配置让框架自动重算避让区域并重新定位前景内容。两个示例均复用上文的`trail_map.svg`。

**横屏分栏中的局部延伸**

本例使用`Row`、`Stack`和[ignoreLayoutSafeArea](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20)。

横屏路线详情页同时展示左侧地图与右侧路线说明。将`ignoreLayoutSafeArea`仅设置在左栏的`Image`上，地名标签作为图像的兄弟组件留在左栏安全区域内，右栏文字与按钮继续按`Row`常规布局避让系统栏。在横屏下切换地图延伸状态时，仅左侧地图会延伸至上下窗口边缘，右侧内容保持不变。

<!-- @[safe_area_expand_columns](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/Columns.ets) -->

```ts
// 在横屏分栏页切换左栏路线图的延伸，观察右栏文字和按钮的位置。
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
          // 省略方向参数时默认选择所有边。本例传入显式空数组关闭布局延伸。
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

**图15** 横屏路线页中地图栏的局部延伸

地图在安全区域内布局

[<img src="figures/safearea-map-default.jpeg" width="480" alt="左侧地图在上下系统栏之间，右侧显示路线详情">](figures/safearea-map-default.jpeg)

地图延伸到上下窗口边缘

[<img src="figures/safe-area-guide-columns.jpeg" width="480" alt="左侧地图延伸至上下系统栏，右侧路线说明和按钮位置保持避让">](figures/safe-area-guide-columns.jpeg)

**屏幕旋转与挖孔避让**

本例使用`module.json5`配置和[background](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#background10)（`LayoutSafeAreaEdge.ALL`）。

窗口方向改变后，ArkUI会根据当前窗口的避让信息重新计算安全区域。地图背景继续向接壤的边延伸，路线卡片按新的安全区域重新定位并更新内容区尺寸。

- 要允许窗口自动旋转，在`module.json5`的`module.abilities`中将对应UIAbility的`orientation`设为`auto_rotation`，具体取值参见[启动方向配置](../quick-start/module-configuration-file.md#abilities标签)。
- 要启用挖孔避让，在`module.metadata`中加入`{ "name": "avoid_cutout", "value": "true" }`，配置规则参见[安全区域](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md)。

实际避让区域取决于设备形态与窗口状态，涉及旋转传感器及实体摄像头挖孔的避让表现建议在目标真机上验证。

<!-- @[safe_area_expand_rotation](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/Rotation.ets) -->

```ts
// 旋转窗口，对比两个方向下路线背景的覆盖范围、卡片位置和内容区尺寸。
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
    // 背景随窗口变化覆盖接壤的边，路线卡片继续按当前安全区域布局。
    .background(this.map(), { ignoresLayoutSafeAreaEdges: [LayoutSafeAreaEdge.ALL] })
    .onAreaChange((_, area) => {
      this.viewportWidth = Math.round(Number(area.width));
      this.viewportHeight = Math.round(Number(area.height));
    })
  }
}
```

**图16** 竖屏和横屏下的窗口布局效果

竖屏

[<img src="figures/safe-area-guide-portrait.jpeg" width="270" alt="竖屏实拍，路线卡片显示当前内容区域尺寸">](figures/safe-area-guide-portrait.jpeg)

横屏

[<img src="figures/safe-area-guide-landscape.jpeg" width="480" alt="横屏实拍，背景与路线卡片随窗口重新布局，卡片显示横屏内容区域尺寸">](figures/safe-area-guide-landscape.jpeg)

**图17** 居中挖孔设备的横竖屏避让

[<img src="figures/safe-area-guide-rotation.png" width="760" alt="竖屏时挖孔位于顶部状态栏的避让区域内。切换到图示横屏方向后，右侧形成挖孔避让区域，安全区域右边界向内调整。">](figures/safe-area-guide-rotation.png)

**图18** 角部挖孔平板的横竖屏避让

[<img src="figures/safearea-tablet-cutout.png" width="760" alt="平板竖屏时，挖孔位于右上角，窗口上下两边避让。顺时针旋转90度后，挖孔移到右下角，窗口上、右、下三边避让。">](figures/safearea-tablet-cutout.png)

图17和图18示意启用挖孔避让后的布局。实际避让边界随设备形态和窗口状态变化。
