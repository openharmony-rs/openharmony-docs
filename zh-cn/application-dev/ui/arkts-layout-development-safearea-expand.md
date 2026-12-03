# 安全区域延伸
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @camlostshi-->
<!--Designer: @camlostshi-->
<!--Tester: @Brilliantry_Rui-->
<!--Adviser: @Brilliantry_Rui-->

构建沉浸式页面，需要同时处理好内容避让与边缘延伸。状态栏、底部导航区域和摄像头挖孔可能占用部分窗口空间，避开这些避让区域后可供排布内容的范围称为安全区域。正文、图标和交互控件需要避开这些位置，以免内容被遮挡或交互受到干扰。页面背景、封面图或滚动内容如果也只显示在安全区域内，屏幕边缘容易留下生硬的留白或色块断层。

针对上述问题，提供了安全区域延伸和窗口级沉浸式两种互斥方案。常规页面开发优先使用ArkUI提供的安全区域延伸，易用性强，按需对局部组件声明即可保留默认避让并延伸背景或内容，无需接管整个窗口和手动计算避让区域；仅在业务需要隐藏系统栏、调整系统栏样式或全局自管理窗口避让时，再选用窗口级沉浸式方案。

| 方案 | 适用场景 | 方案特点 |
| --- | --- | --- |
| 安全区域延伸 | 页面正文与交互控件保留框架默认避让，不隐藏系统栏，仅需让背景、视频、工具栏、页签栏或滚动内容延伸至邻接的避让区域。 | 易用性强，直接对局部组件声明即可生效，无需接管窗口状态或手动维护各边避让区域。 |
| [窗口沉浸式](../windowmanager/immersive-window-feature.md) | 业务属于游戏、全屏观影或需全局自管理避让的应用，需要隐藏状态栏或导航区域、调整系统栏样式或自行监听并计算窗口避让信息。 | 接管整个窗口的沉浸式状态与避让计算，适用于需要精细控制系统栏或全屏自管理避让的场景。 |

本文覆盖的典型使用场景如下：

- 让背景或视频画面贴合窗口边缘，前景控件仍留在安全区域内，参见[延伸背景和视频画面](#延伸背景和视频画面)。
- 在系统与多层组件级避让区域中延伸组件，连续邻接的避让区域可跨层累计，参见[多层避让区域中的组件延伸](#多层避让区域中的组件延伸)。
- 让导航栏、页签栏或自定义底栏与系统栏衔接，参见[导航和页签衔接系统栏](#导航和页签衔接系统栏)。
- 让滚动内容延伸至半透明标题栏、底部输入栏与系统栏下方，并在滚动至首尾时避让边缘操作区，参见[滚动内容的延伸与首尾避让](#滚动内容的延伸与首尾避让)。
- 在多区域页面中局部延伸指定区域，其余区域保持避让，参见[多区域页面的局部延伸](#多区域页面的局部延伸)。
- 在屏幕旋转与挖孔避让场景下保持延伸，随系统避让区域变化自动重算边界，参见[屏幕旋转时的延伸与挖孔避让](#屏幕旋转时的延伸与挖孔避让)。

## 基本概念

避让区域是页面布局为系统元素、硬件遮挡或组件边缘内容预留的区域。安全区域是避让后可用于布局的区域。同一窗口内，容器也可以为其子内容预留组件级避让区域。

- 系统避让区域：由窗口环境提供。如图1所示，主窗口全屏显示时，顶部为状态栏，底部为导航区域（可表现为导航条或三键导航）。启用挖孔避让后，摄像头挖孔所在的边也会参与避让。可通过[setKeyboardAvoidMode](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#setkeyboardavoidmode11)设置软键盘弹出时页面的避让模式。
- 组件级避让区域：由容器为子内容预留。使用[safeAreaPadding](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#safeareapadding14)时，子内容默认避开相应边上的预留空间，支持安全区域延伸的子组件可利用该空间。若仅需普通布局留白，请使用[padding](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#padding)。<!--Del-->从API版本26.1.0开始，系统应用可以使用[safeAreaInset](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area-sys.md#safeareainset)在容器边缘放置工具栏或操作区，按实际占用尺寸为主体内容预留组件级避让区域。<!--DelEnd-->
- 累计延伸：多层嵌套容器连续预留组件级避让区域时，支持累计延伸的能力可沿对应方向跨层累加，直至遇到间隔或到达窗口边界；若最外层与系统避让区域邻接，系统避让区域同样参与累计。
- 物理边与逻辑边：组件四边既可按物理方向指定（如上、下、左、右），也可通过[LayoutSafeAreaEdge](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#layoutsafeareaedge12)按逻辑边设置延伸方向。在RTL（从右到左）布局中，START和END会随布局方向映射到对应的物理边，TOP和BOTTOM仍分别对应顶部和底部，用于保持左右镜像界面的延伸语义一致。

**图1** 窗口范围、系统避让区域与页面安全区域

![窗口顶部和底部为系统避让区域，页面内容默认在中间的安全区域内布局](figures/safearea-window.png)

## 实现原理

### 延伸区域的判定规则

安全区域延伸需要满足一定的边界判定条件。延伸按边独立判定，目标组件的边缘与避让区域相接时，两者接壤并形成邻接关系；支持累计延伸的能力沿该方向逐层累加，直到遇到间隔或到达窗口边界。

如图2所示，容器从外向内依次是边框（[border](../reference/apis-arkui/arkui-ts/ts-universal-attributes-border.md#border)）、普通内边距（padding）、组件级避让区域（safeAreaPadding<!--Del-->和safeAreaInset<!--DelEnd-->）和内容区，外边距（[margin](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#margin)）位于组件边界之外。边框、普通内边距或外边距在某条边上形成间隔时，累计延伸会在该方向中断。

<!--Del-->
同一容器的同一物理边同时使用safeAreaPadding和safeAreaInset时，取safeAreaPadding的设置值与safeAreaInset边缘内容占用的较大值，再按该轴的可用空间分配。
<!--DelEnd-->

**图2** 组件盒模型中的组件级避让区域

![虚线标出外边距。组件边框和斜纹所示的普通内边距位于蓝色的组件级避让区域外侧，内容区位于最内层。](figures/safearea-box-model.png)

图3中的祖父容器和父容器各用safeAreaPadding为四边预留等宽的组件级避让区域，右组的父容器另加一圈padding（用斜纹表示）。两组都只开启顶部延伸，虚线保留目标组件的原顶边，半透明填色标出新增范围。左组的顶部避让区域依次接壤并形成连续邻接，延伸可跨越两层组件级避让区域直达窗口顶边；右组的padding隔开了两层避让区域，延伸止于父容器的组件级避让区域上沿。具体效果可通过[多层避让区域中的组件延伸](#多层避让区域中的组件延伸)复现。

**图3** 有无普通内边距时的顶部延伸前后对照

![左组无隔断，右组有普通内边距。两组各对照延伸前与延伸后。虚线表示延伸前的顶边，半透明填色表示新增范围。左组延伸到窗口顶边，右组止于父容器避让区域。](figures/safe-area-guide-adjacency.png)

### 绘制延伸与布局延伸

以下以主窗口全屏显示为例，首先介绍ArkUI默认避让后的组件范围，再分别介绍绘制范围和布局范围的延伸规则。

- 默认避让后的组件范围

  ArkUI默认避让窗口顶部和底部的系统避让区域。目标组件在避让后的安全区域内完成布局，并在相同范围内绘制背景。

  **图4** 正常布局下的组件范围

  ![左侧为正视图，右侧为爆炸图。目标组件位于上下避让区域之间，深蓝色布局边框和浅蓝色绘制填色重合。](figures/safearea-normal-layout.png)

- 绘制安全区域延伸

  绘制安全区域延伸仅调整组件的可见绘制范围，目标组件及其前景继续按原有范围布局，不触发二次布局，也不影响子节点和兄弟节点的位置。

  > **说明：**
  >
  > - 背景绘制延伸与滚动内容裁剪放宽均属于绘制安全区域延伸，不会改变宿主组件及兄弟组件的布局范围；滚动容器的背景需单独配置延伸。
  >
  > - 目标组件已与避让区域接壤时，若边缘仍有留白，请检查父容器是否默认裁剪了超出边界的子组件绘制。例如[Swiper](../reference/apis-arkui/arkui-ts/ts-container-swiper.md)、[Tabs](../reference/apis-arkui/arkui-ts/ts-container-tabs.md)及其[TabContent](../reference/apis-arkui/arkui-ts/ts-container-tabcontent.md)默认开启裁剪，需要子节点向外延伸时可按需配置[clip](../reference/apis-arkui/arkui-ts/ts-universal-attributes-sharp-clipping.md#clip12)为false。滚动容器优先使用自身的内容裁剪能力，设置背景前也应核对容器的默认裁剪行为，具体限制见[BackgroundOptions](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#backgroundoptions20对象说明)。

  **图5** 绘制安全区域延伸后的组件范围

  ![左侧正视图显示浅蓝色绘制范围扩大，深蓝色布局边框留在原位。右侧爆炸图中，绘制层在布局层后方。](figures/safe-area-guide-layout-drawing.png)

- 布局安全区域延伸

  布局安全区域延伸会将邻接且可延伸的避让区域纳入目标组件在对应方向上的布局约束，使目标组件按延伸后的范围重新布局，其子内容也随之调整。

  > **说明：**
  >
  > - 组件的宽高尺寸和对齐方式仍受父容器约束。将对应延伸方向的宽或高设置为[LayoutPolicy.matchParent](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#layoutpolicy15)时，组件可在父容器约束允许的范围内使用新增空间；宽高分轴判断，仅延伸顶部和底部时主要影响高度和纵向位置；固定宽高组件保持原有宽高，位置可能随父容器对齐方式变化。
  >
  > - 仅需延伸装饰图或媒体画面时，可将布局延伸设在相应组件上，按钮等交互控件作为兄弟组件继续留在安全区域内。由于系统避让区域内的事件可能优先由系统响应，交互控件应保持在安全区域内；滚动容器内的子组件沿滚动方向延伸时仍受容器约束。
  >
  > - 按[LayoutSafeAreaType.SYSTEM](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#layoutsafeareatype12)启用布局安全区域延伸时，连续邻接的组件级避让区域同样会参与累计。

  **图6** 布局安全区域延伸后的组件范围

  ![左侧正视图显示深蓝色布局边框和浅蓝色绘制填色同时扩大。右侧爆炸图中，绘制层在布局层后方。](figures/safearea-layout-extension.png)

## 接口说明

安全区域延伸的关键接口如下，开发时可基于延伸方式与页面场景组合使用。

| 接口名 | 说明 |
| --- | --- |
| [background](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#background10) | 设置组件背景。用于在不改变宿主布局的前提下，让纯色或自定义背景绘制延伸至邻接避让区域。 |
| [ignoresLayoutSafeAreaEdges](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#backgroundoptions20对象说明) | BackgroundOptions配置项，配置背景要扩展到的安全区边缘。用于指定自定义背景或纯色背景需要延伸的避让边，从API version 20开始支持。 |
| [ignoreLayoutSafeArea](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20) | 忽略指定类型的布局安全区域。用于将邻接且可延伸的避让区域纳入组件布局约束，从API version 20开始支持。 |
| [safeAreaPadding](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#safeareapadding14) | 设置组件的安全区内边距。用于为容器子内容预留组件级避让区域。 |
| [clipContent](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#clipcontent14) | 设置滚动容器的内容裁剪区域。用于配合[ContentClipMode.SAFE_AREA](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#contentclipmode14枚举说明)放宽单个滚动容器子项的可见裁剪范围至邻接避让区域。 |
| [UIContext.applyDefaultImmersiveStrategy](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#applydefaultimmersivestrategy) | 配置应用默认的安全区域沉浸式策略。用于传入[ImmersiveStrategy](../reference/apis-arkui/arkui-ts/ts-appendix-enums.md#immersivestrategy)数组，在应用首次布局前统一配置全局避让与默认延伸策略，从API版本26.1.0开始支持。 |
| [expandSafeArea](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#expandsafearea) | 扩展组件绘制区域至系统避让区域。用于维护存量工程的系统避让区绘制延伸，新开发页面优先选用上述接口。 |
| [setKeyboardAvoidMode](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#setkeyboardavoidmode11) | 设置软键盘弹出时页面的避让模式。用于控制页面上抬、压缩或不避让。<!--Del--> |
| [safeAreaInset](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area-sys.md#safeareainset)（系统接口） | 在容器边缘放置操作区并预留组件级避让区域。用于按操作区实际占用尺寸动态预留避让空间，从API版本26.1.0开始支持，仅系统应用可用。<!--DelEnd--> |

> **说明：**
>
> - [Navigation](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md)具备默认安全区域延伸能力，标题栏与底部工具栏接壤系统栏时背景默认延伸；显式调用expandSafeArea会覆盖默认行为。
>
> - [Tabs](../reference/apis-arkui/arkui-ts/ts-container-tabs.md)具备默认安全区域延伸能力，底部TabBar接壤系统导航区域时背景默认延伸；从API版本26.1.0开始支持BarOverlapMode.SAFE_AREA_PADDING叠放模式。

## 延伸背景和视频画面

本节分别介绍纯色或自定义图片背景延伸，以及独立Video画面的布局延伸。

### 设置纯色或图片背景

纯色和自定义图片背景通常采用绘制安全区域延伸，在不影响前景按钮位置的前提下铺满系统栏。本例使用[Stack](../reference/apis-arkui/arkui-ts/ts-container-stack.md)、background和ignoresLayoutSafeAreaEdges，演示纯色与自定义Image背景的延伸效果。具体步骤如下：

1. 将示例工程中的entry/src/main/resources/base/media/coast.svg复制到应用工程的同名路径。
2. 在承载前景的Stack上调用background。传入纯色时，背景默认向接壤边延伸。传入自定义Image构建函数时，将ignoresLayoutSafeAreaEdges设为顶部和底部。示例对小型本地图片开启syncLoad(true)，以便构建背景时可取得Image内容。
3. 运行后切换纯色与Image背景，两种背景均会铺满上下系统栏，前景按钮保持居中且位置不变。

<!-- @[safe_area_expand_background](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/Background.ets) -->

``` TypeScript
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

如图7所示，纯色背景和自定义图片背景均已延伸覆盖顶部状态栏与底部导航区域，前景按钮仍居中停留在安全区域内。

**图7** 纯色和自定义图片背景延伸效果

| 纯色背景 | 自定义图片背景 |
| --- | --- |
| ![纯色覆盖上下系统栏](figures/safe-area-guide-background-color.jpeg) | ![图片覆盖上下系统栏，前景按钮保持居中](figures/safe-area-guide-background-picture.jpeg) |

### 延伸视频画面

独立Video适合采用布局安全区域延伸：使用expandSafeArea仅做绘制延伸时，Video显示内容区域不支持扩展，而采用ignoreLayoutSafeArea可以让Video参与全高度布局，同时将播放控制区作为兄弟组件保留在安全区域内。本例使用[Video](../reference/apis-arkui/arkui-ts/ts-media-components-video.md)、ignoreLayoutSafeArea和[VideoController](../reference/apis-arkui/arkui-ts/ts-media-components-video.md#videocontroller)，实现Video画面铺满系统栏下方且控制区保持避让的效果。具体步骤如下：

1. 将示例工程entry/src/main/resources/rawfile/下的coast.mp4复制到应用工程并通过$rawfile('coast.mp4')引用，预览图沿用上例的coast.svg。
2. 为独立布局的Video设置LayoutPolicy.matchParent和ignoreLayoutSafeArea，按顶部和底部延伸布局范围。配合ImageFit.Cover铺满区域时，若Video与容器宽高比不一致，画面的部分区域会被裁剪。
3. 关闭内置控制栏，通过VideoController连接安全区域内的播放和暂停按钮。运行后Video会延伸至系统栏下方，控制栏仍停留在底部导航区域上方并可正常响应点击。

<!-- @[safe_area_expand_video_area](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/VideoArea.ets) -->

``` TypeScript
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

如图8所示，Video画面覆盖了窗口上下边缘，播放与暂停控制区保持在底部导航区域上方。

**图8** 视频播放时的画面与控制区

![视频画面覆盖窗口上下边缘，暂停按钮位于底部导航区域上方](figures/safearea-video.jpeg)

## 多层避让区域中的组件延伸

本节分别介绍单层系统避让区域下的组件延伸，以及悬浮标题栏占位场景下的多层组件级避让区域跨层延伸。

### 延伸至系统避让区域

需要改变组件的布局范围时，可使用ignoreLayoutSafeArea按边延伸至系统避让区域。本例使用Stack、[Column](../reference/apis-arkui/arkui-ts/ts-container-column.md)、LayoutPolicy.matchParent和ignoreLayoutSafeArea，演示仅含单层系统避让区域的基础延伸效果。具体步骤如下：

1. 在同一个Stack中放置渐变背景Column与前景按钮，并为Column的宽高设置LayoutPolicy.matchParent。
2. 仅对Column设置顶部和底部的布局安全区域延伸（方向参数显式传入空数组[]时关闭本例的布局延伸），按钮继续由Stack居中布局。
3. 运行后切换延伸状态，渐变背景Column会覆盖上下系统避让区域，而前景按钮的纵向位置保持稳定。

<!-- @[safe_area_expand_system_area](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/SystemArea.ets) -->

``` TypeScript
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

如图9所示，左图为默认布局，渐变背景Column限制在安全区域内，顶部状态栏和底部导航区域为白色留白；右图开启顶部和底部延伸后，渐变背景Column延伸覆盖上下系统避让区域，前景按钮位置保持居中不变。

**图9** 启用布局安全区域延伸前后的渐变背景覆盖范围

| 默认布局 | 向顶部和底部延伸 |
| --- | --- |
| ![渐变限制在安全区域内，上下系统栏为白色](figures/safe-area-guide-system-default.jpeg) | ![渐变延伸至上下系统栏，按钮保持居中](figures/safe-area-guide-system-extended.jpeg) |

### 悬浮标题栏占位与跨层延伸

当页面需要为悬浮标题栏或工具栏预留组件级避让区域时，可在外层容器叠加safeAreaPadding；各层避让区域形成连续邻接时，延伸便可逐层累计。本例使用嵌套Stack、safeAreaPadding和ignoreLayoutSafeArea，对照避让区域连续邻接和被普通padding隔断时的延伸范围。具体步骤如下：

1. 分别为外层和内层Stack的顶部设置36vp和32vp的safeAreaPadding，仅让内层蓝色装饰条向顶部延伸，文字和按钮保留默认避让。
2. 初始状态下，两层组件级避让区域与顶部系统避让区域形成连续邻接，蓝色装饰条会依次穿过三段区域直达窗口顶边。
3. 单击按钮为内层Stack增加24vp普通顶部padding后，连续邻接被隔断，蓝色装饰条止于内层避让区域上沿，外侧避让区域重新露出。

<!-- @[safe_area_expand_adjacent_area](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/AdjacentArea.ets) -->

``` TypeScript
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

如图10所示，左图中两层组件级避让区域与系统避让区域连续邻接，蓝色装饰条跨层延伸至窗口顶边；右图加入普通顶部padding形成隔断后，蓝色装饰条止于内层避让区域上沿，顶部状态栏恢复留白。

**图10** 组件级避让区域连续时与插入普通内边距后的对照

| 避让区域连续 | 加入普通内边距 |
| --- | --- |
| ![蓝色装饰条延伸到顶部状态栏](figures/safearea-adjacent.jpeg) | ![蓝色装饰条止于内层避让区域，顶部状态栏留白](figures/safearea-separated.jpeg) |

## 导航和页签衔接系统栏

本节分别介绍Navigation衔接系统栏、底部Tabs衔接系统栏和自定义底部页签衔接系统栏三个示例。三个示例共用trail_map.svg和coast.svg，请从示例工程的entry/src/main/resources/base/media/目录复制到应用工程的同名目录。

### Navigation衔接系统栏

本例使用Navigation和[toolbarConfiguration](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#toolbarconfiguration10)，让底部工具栏背景与系统导航区域默认衔接。

通过Navigation管理标题栏和底部工具栏，并为两者配置背景色后，底部工具栏与系统导航区域接壤时，底部工具栏背景可默认延伸，收藏路线按钮仍位于安全区域内。若正文内容也需要向外延伸布局，需按[Navigation.ignoreLayoutSafeArea](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#ignorelayoutsafearea12)的约束隐藏对应标题栏或工具栏，或将其设为[BarStyle.STACK](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#barstyle12枚举说明)。若对Navigation显式调用expandSafeArea，默认延伸行为将由显式参数覆盖。

<!-- @[safe_area_expand_navigation_bars](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/NavigationBars.ets) -->

``` TypeScript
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

如图11所示，绿色底部工具栏背景已延伸至系统导航区域，工具栏文字与图标仍位于导航按键上方。

**图11** Navigation底部工具栏与系统导航区域的衔接

![绿色工具栏背景延伸到底部系统导航区域，工具栏文字在导航按键上方](figures/safe-area-guide-navigation.jpeg)

### 底部Tabs衔接系统栏

本例使用Tabs和[barBackgroundColor](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#barbackgroundcolor10)，让底部TabBar背景与系统导航区域默认衔接。

使用[BarPosition.End](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#barposition枚举说明)将TabBar置于底部并通过barBackgroundColor设置背景色。TabBar底边与系统导航区域接壤时，TabBar背景可向下延伸，TabBar文字仍位于系统导航区域上方。从API version 14开始，使用[barHeight](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#barheight)设置固定栏高时，可配合safeAreaPadding延伸底部安全区域，此时safeAreaPadding的bottom应省略或设为0。若需让页面内容延伸至TabBar下方，可通过[barOverlap](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#baroverlap)配置叠放方式，并检查Tabs与TabContent的默认clip裁剪设置。从API版本26.1.0开始，[BarOverlapMode.SAFE_AREA_PADDING](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#baroverlapmode)可将TabBar占用的区域作为TabContent的组件级避让区域。若对Tabs显式调用expandSafeArea，默认延伸行为将由显式参数覆盖。

<!-- @[safe_area_expand_tabs_area](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/TabsArea.ets) -->

``` TypeScript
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

如图12所示，底部TabBar的绿色背景已延伸到底部系统导航区域，页签文字保持在导航按键上方。

**图12** 底部TabBar的背景延伸

![路线页面的底部TabBar使用绿色背景，页签文字留在系统导航区域上方](figures/safe-area-guide-tabs.jpeg)

### 自定义底部页签衔接系统栏

本例使用[Row](../reference/apis-arkui/arkui-ts/ts-container-row.md)和background（ignoresLayoutSafeAreaEdges），实现自定义底部页签栏的背景延伸。

使用Row自定义底部页签栏时，让Row底边与底部系统避让区域接壤，并通过background指定LayoutSafeAreaEdge.BOTTOM，使Row背景延伸至窗口底边，页签按钮仍在安全区域内布局。

<!-- @[safe_area_expand_custom_tabs](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/CustomTabs.ets) -->

``` TypeScript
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

如图13所示，Row自定义的底部页签栏背景延伸至底部导航区域，页签按钮仍在安全区域内正常排布。

**图13** 自定义页签栏的背景延伸

![Saved页签处于选中状态，绿色栏背景延伸到底部导航区域](figures/safearea-custom-tabs.jpeg)

## 滚动内容的延伸与首尾避让

本节分别介绍控制单个List的滚动裁剪范围、为多个List统一设置默认裁剪策略，以及动态尺寸边缘操作区下的滚动避让。

### 控制单个List的滚动裁剪范围

聊天或列表页面常带有半透明顶部标题栏和底部输入栏。本例使用Stack、safeAreaPadding、[List](../reference/apis-arkui/arkui-ts/ts-container-list.md)和clipContent（ContentClipMode.SAFE_AREA），放宽单个List子项的可见裁剪范围，使滚动子项经过标题栏、输入栏及系统栏下方时仍保持可见，而List本身仍在安全区域内布局并确保首尾项完整停靠。

将List置于内层Stack中，通过上下safeAreaPadding为标题栏和输入栏预留空间。标题栏和输入栏放在同一个Column中，再由外层Stack叠放到List上方。通过background将标题栏和输入栏的半透明背景分别延伸至顶部和底部，两者内部的控件仍按安全区域布局。Column通过[hitTestBehavior](../reference/apis-arkui/arkui-ts/ts-universal-attributes-hit-test-behavior.md#hittestbehavior)设置为HitTestMode.Transparent，以便List接收滚动事件。

<!-- @[safe_area_expand_rolling](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/Rolling.ets) -->

``` TypeScript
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

先将List滚到中段，再在同一位置切换裁剪模式。图14中的标题栏和输入栏都延伸到了窗口边缘。左图使用ContentClipMode.CONTENT_ONLY，消息在标题栏下沿和输入栏上沿截断。右图使用ContentClipMode.SAFE_AREA，消息可以从半透明标题栏和底部输入栏下方透出，经过系统避让区域，一直显示到窗口的上下边缘。滚到首项或末项时，消息仍按安全区域的布局边界停靠。

**图14** 聊天消息在相同滚动位置的裁剪对照

| ContentClipMode.CONTENT_ONLY | ContentClipMode.SAFE_AREA |
| --- | --- |
| ![标题栏和输入栏的半透明背景延伸至窗口边缘，消息在标题栏下沿和输入栏上沿被截断](figures/safe-area-guide-scroll-content-only.jpeg) | ![标题栏和输入栏仍位于同一位置，透过半透明背景的消息一直显示到窗口上下边缘](figures/safe-area-guide-scroll-safe-area.jpeg) |

### 为多个List统一设置默认裁剪策略

从API版本26.1.0开始，若应用内多个List需要统一采用安全区域裁剪，可在首次布局前调用UIContext.applyDefaultImmersiveStrategy统一配置默认策略。本例使用UIContext.applyDefaultImmersiveStrategy和ImmersiveStrategy.LIST_EXPAND_SAFE_AREA，为应用内多个List启用默认裁剪策略；单个List显式设置有效的clipContent时，以该List的设置为准。具体步骤如下：

1. 在同一Row中横向排列三个纵向滚动的List。在包住Row的Stack上设置上下safeAreaPadding，使组件级避让区域分别接壤顶部和底部的系统避让区域。三列List均使用应用的默认裁剪行为。
2. 从示例首页打开“列表默认策略”。单击“重启并启用安全区域裁剪”时，示例通过[ApplicationContext.restartApp](../reference/apis-ability-kit/js-apis-inner-application-applicationContext.md#applicationcontextrestartapp12)重启应用并回到同一页。StrategyAbility读取启动参数，页面在aboutToAppear中应用策略。
3. 重新打开后，三列List从相同的初始滚动位置显示。比较图15中三列List在上下预留区域内的可见范围。单击“重启并恢复默认裁剪”可以回到原来的效果。

<!-- @[safe_area_expand_strategy](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/Strategy.ets) -->

``` TypeScript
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

如图15所示，左图采用组件默认裁剪行为，三列List项在上下内容区边界处截断；右图启用应用默认安全区域裁剪策略后，三列List项均延伸显示至上下预留区域。

**图15** 三列列表应用默认裁剪策略前后的对照

| 使用组件默认行为 | 应用列表安全区域裁剪策略 |
| --- | --- |
| ![三列列表项统一在上下内容区边界处裁剪](figures/safe-area-guide-strategy-off.jpeg) | ![启用应用默认策略后，三列列表项均可显示到上下预留区域](figures/safe-area-guide-strategy-on.jpeg) |

<!--RP1-->
### 使用动态尺寸的边缘操作区

当底部操作区的高度随内容展开或收起动态变化时，可通过外层Stack叠放Scroll与底部操作区，并监听操作区的实际高度同步更新内层Stack的safeAreaPadding，使Scroll的停靠底边随操作区高度联动变化。本例使用Stack、safeAreaPadding、[onAreaChange](../reference/apis-arkui/arkui-ts/ts-universal-component-area-change-event.md#onareachange)、[Scroll](../reference/apis-arkui/arkui-ts/ts-container-scroll.md)和clipContent（ContentClipMode.SAFE_AREA）。具体步骤如下：

1. 在外层Stack中底部对齐叠放操作区，并通过onAreaChange实时获取操作区高度写入状态变量barHeight。
2. 在包裹Scroll的内层Stack上绑定safeAreaPadding({ bottom: this.barHeight })，将Scroll的裁剪模式设为ContentClipMode.SAFE_AREA。滚动时操作区保持固定，内容可以从半透明操作区下方经过。
3. 收起操作区并滚到末项。展开路线详情后再次滚到底。操作区增高时，Scroll的布局底边随safeAreaPadding同步上移，末项的下沿停在新的布局底边处。

<!-- @[safe_area_expand_dynamic_bar](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/DynamicBar.ets) -->

``` TypeScript
// 展开或收起底部操作区，通过实测高度更新safeAreaPadding，观察Scroll的布局和显示范围。
@Entry
@Component
struct DynamicBar {
  @State showNote: boolean = false;
  @State barHeight: number = 0;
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
    Stack({ alignContent: Alignment.Bottom }) {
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
        .id('dynamic-scroll')
        .clipContent(ContentClipMode.SAFE_AREA)
      }
      .width('100%')
      .height('100%')
      // 按底部操作区实测高度动态预留组件级避让区域。
      .safeAreaPadding({ bottom: this.barHeight })

      Column() {
        this.actions()
      }
      .width('100%')
      .onAreaChange((_, area) => {
        const nextHeight = Number(area.height);
        if (nextHeight >= 0 && nextHeight !== this.barHeight) {
          this.barHeight = nextHeight;
        }
      })
    }
    .width('100%')
    .height('100%')
  }
}
```

两次都滚到底，对照末项和底部操作区上沿的位置。

**图16** 动态边缘操作区收起与展开后滚到底的对照

| 收起后滚到底 | 展开后滚到底 |
| --- | --- |
| ![收起底部操作区并滚到底，末项停在按钮所在区域的上方](figures/safearea-inset-closed.jpeg) | ![展开路线详情并滚到底，末项随操作区上沿一起抬高](figures/safe-area-guide-inset.jpeg) |
<!--RP1End-->

## 多区域页面的局部延伸

当页面由多个视觉特征不同的区域组成时（例如横屏左右双区域或上下异色图文页），通常无需整页统一延伸，而是仅对需要铺展的局部区域按边延伸，其余区域维持默认避让。本例复用上文的trail_map.svg，使用Row、Stack、[Image](../reference/apis-arkui/arkui-ts/ts-basic-components-image.md)和ignoreLayoutSafeArea，演示横屏路线详情页中仅左侧Image延伸至上下窗口边缘的效果。

横屏路线详情页同时展示左侧Image与右侧路线说明。将ignoreLayoutSafeArea仅设置在左侧的Image上，地名标签作为Image的兄弟组件留在左侧安全区域内，右侧文字与按钮继续按Row常规布局避让系统栏。在横屏下切换Image延伸状态时，仅左侧Image会延伸至上下窗口边缘，右侧内容保持不变。

<!-- @[safe_area_expand_columns](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/Columns.ets) -->

``` TypeScript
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

如图17所示，左图左侧地图限制在上下系统栏之间；右图仅左侧地图延伸至上下窗口边缘，右侧路线说明与按钮仍保持避让。

**图17** 横屏路线页中地图区域的局部延伸

| 地图在安全区域内布局 | 地图延伸到上下窗口边缘 |
| --- | --- |
| ![左侧地图在上下系统栏之间，右侧显示路线详情](figures/safearea-map-default.jpeg) | ![左侧地图延伸至上下系统栏，右侧路线说明和按钮位置保持避让](figures/safe-area-guide-columns.jpeg) |

## 屏幕旋转时的延伸与挖孔避让

屏幕旋转、折叠展开或窗口形态切换都会改变窗口四周的系统避让区域与挖孔位置。只要组件已配置相应边的延伸，ArkUI会随避让区域变化自动重算布局与绘制边界，无需手动维护避让区域宽高。下面以横竖屏旋转与摄像头挖孔避让为例说明配置方式：启用旋转和挖孔避让后，背景Image继续向接壤的边延伸，路线卡片按新的安全区域重新布局并更新内容区宽高。本例复用上文的trail_map.svg，使用module.json5配置和background（LayoutSafeAreaEdge.ALL）。

- 要允许窗口自动旋转，在module.json5的module.abilities中将对应UIAbility的orientation设为auto_rotation，具体取值参见[启动方向配置](../quick-start/module-configuration-file.md#abilities标签)。
- 要启用挖孔避让，在module.metadata中加入{ "name": "avoid_cutout", "value": "true" }，配置规则参见[安全区域](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md)。

实际避让区域取决于设备形态与窗口状态，涉及旋转传感器及实体摄像头挖孔的避让表现建议在目标真机上验证。

<!-- @[safe_area_expand_rotation](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/Rotation.ets) -->

``` TypeScript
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

如图18所示，竖屏与横屏切换后，背景Image均自动延伸至接壤的窗口边缘，路线卡片按当前方向的安全区域重新布局并更新显示的内容区宽高。

**图18** 竖屏和横屏下的窗口布局效果

| 竖屏 | 横屏 |
| --- | --- |
| ![竖屏实拍，路线卡片显示当前内容区域宽高](figures/safe-area-guide-portrait.jpeg) | ![横屏实拍，背景与路线卡片随窗口重新布局，卡片显示横屏内容区域宽高](figures/safe-area-guide-landscape.jpeg) |

图19和图20示意启用挖孔避让后的布局。实际避让边界随设备形态和窗口状态变化。

**图19** 居中挖孔设备的横竖屏避让

![竖屏时挖孔位于顶部状态栏的避让区域内。切换到图示横屏方向后，右侧形成挖孔避让区域，安全区域右边界向内调整。](figures/safe-area-guide-rotation.png)

**图20** 角部挖孔平板的横竖屏避让

![平板竖屏时，挖孔位于右上角，窗口上下两边避让。顺时针旋转90度后，挖孔移到右下角，窗口上、右、下三边避让。](figures/safearea-tablet-cutout.png)
