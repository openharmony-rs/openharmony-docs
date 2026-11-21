# 安全区域延伸
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @camlostshi-->
<!--Designer: @camlostshi-->
<!--Tester: @Brilliantry_Rui-->
<!--Adviser: @Brilliantry_Rui-->

## 简介

沉浸式页面可以让背景、图片和滚动内容看起来一直延续到窗口边缘，同时让正文和按钮避开状态栏、底部导航条等系统元素。在 ArkUI 中，可以保留框架的自动避让，再让指定组件向避让区延伸。这样，同一页面的背景可以铺到边缘，前景内容仍然清晰、可操作。背景延伸到系统栏下方后，还应检查系统图标与背景的对比度。

## 使用场景

根据希望延伸的对象选择能力。

| 想实现的效果 | 建议用法 |
| --- | --- |
| 背景铺到边缘，正文和按钮保留原位 | 使用 [background](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#background10) |
| 图片等组件需要沿指定边缘重新布局 | 使用 [ignoreLayoutSafeArea](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20) |
| 列表滑过透明页眉或系统栏下方，首尾仍能完整阅读 | 保留列表的布局区域，使用 [clipContent](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#clipcontent14) 扩大内容可见范围 |

ArkUI 自动避让适合在一个页面内分别控制背景、内容和交互区域。若应用需要让整个窗口按全屏范围布局、控制系统栏显隐，或自行读取并处理窗口避让区，使用窗口全屏布局方案。具体步骤参见[窗口沉浸式效果](../windowmanager/immersive-window-feature.md#适配沉浸式布局实现沉浸式效果)。

## 基本概念

**避让区**是布局时为系统元素、硬件遮挡或组件边缘内容预留的区域。**安全区域**是避让后可用于布局的区域。页面中的组件还可以继续为自己的子内容划出安全区域。

- **系统避让区**由窗口环境提供。常见区域包括顶部状态栏和底部导航区域，后者可表现为导航条或三键导航。配置挖孔避让后，摄像头挖孔也参与避让，位置可能随窗口方向变化。软键盘有独立的[避让模式](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#setkeyboardavoidmode11)，应结合输入场景处理。
- **组件级避让区**由容器为内部内容预留。例如，给容器设置 [safeAreaPadding](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#safeareapadding14)，可以为悬浮页眉留出空间，供正文避让，也供支持安全区域延伸的组件使用。普通内边距适合做版面留白。

<!--Del-->
系统应用还可以使用 [safeAreaInset](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area-sys.md#safeareainset)，直接在容器边缘放置工具栏、操作区等组件，并按边缘内容实际占用的尺寸留出组件级避让区。该系统接口自 API 26.1.0 起提供，需使用包含相应声明的系统 SDK。
<!--DelEnd-->

## 实现原理

### 延伸区域的判定规则

延伸从指定方向上的组件边缘开始。边缘与避让区相接时，组件可以利用该方向的避让空间。对支持累计组件级安全区域的能力，如果当前避让区继续与外层组件级避让区或系统避让区相接，可延伸范围就继续向外累计。

例如，在顶部有状态栏的页面中，外层容器和内层容器分别设置顶部安全区内边距。三段避让区连续时，内层内容可以利用这三段空间。如果两层安全区内边距之间有普通内边距、边框或外边距，可延伸范围就在间隔处止住。每条边单独判定，因此同一组件可以延伸到顶部，同时在其他方向保持原来的边界。

**图1** 避让区邻接与累计

![两层组件级避让区与系统避让区相接时可以累计，普通内边距会中断累计](figures/safe-area-guide-adjacency.svg)

<!--Del-->
当同一容器在同一侧同时设置 `safeAreaPadding` 和 `safeAreaInset` 时，有效的组件级避让范围取安全区内边距与边缘内容占用的较大值。不同层级之间仍按邻接规则计算。
<!--DelEnd-->

### 布局安全区延伸

布局延伸改变组件参与测量和定位的范围。使用 `ignoreLayoutSafeArea` 时，组件在指定边方向上可以利用邻接的避让区。对应维度使用 `LayoutPolicy.matchParent` 时，可以随延伸范围扩大。固定尺寸组件的大小保持固定，可观察到的位置变化取决于父容器的对齐方式和该方向的布局约束。子组件按容器延伸后的布局结果定位。

只对需要重新布局的节点配置延伸。例如，在层叠容器里将延伸设置在装饰图片上，按钮作为图片的兄弟组件，仍由未延伸的容器负责布局。确认目标节点支持该组合，并在目标设备上检查尺寸与对齐。滚动容器对子项沿滚动方向的布局延伸有额外约束。如果目标是让滚动中的子项显示到避让区，参见[滚动类组件场景](#滚动类组件场景)。

### 绘制安全区延伸

绘制延伸扩大可见范围，原有内容仍按原布局定位。背景延伸只扩展背景层，滚动裁剪延伸扩大滚动子项可以显示的范围。自定义背景可以在扩大后的背景区域内对齐和布局，宿主前景继续使用宿主的布局区域。

如果边缘相接但延伸部分仍不可见，先检查父容器是否裁剪了子组件，再核对组件本身的裁剪设置。例如，Scroll、List、Swiper 和 Tabs 等容器默认可能裁掉超出其边界的子组件背景，具体约束参见 [BackgroundOptions](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#backgroundoptions20对象说明)。

**图2** 默认布局、绘制延伸和布局延伸

![绘制延伸保留子内容位置，布局延伸可以改变其布局边界和子内容位置](figures/safe-area-guide-layout-drawing.svg)

## 能力范围

### 全自动延伸能力

- **背景自动延伸。** 从 API 20 开始，`background` 支持传入颜色，默认尝试向所有邻接边延伸。传入 `CustomBuilder` 时，默认按宿主原有区域布局背景，通过 `ignoresLayoutSafeAreaEdges` 指定延伸方向。只需普通背景色时可使用 `backgroundColor`。
- **导航和页签的默认处理。** Navigation 和 Tabs 自 API 11 起具有各自的默认安全区域配置。Navigation 默认处理顶部和底部安全区域，标题栏、工具栏以及内容的表现取决于各栏状态和布局模式。Tabs 默认处理底部系统安全区域，底部 TabBar 的延伸还受 `barHeight` 与安全区内边距配置影响。不同容器的内容延伸条件参见[导航和页签场景](#导航和页签场景)。

### 半自动延伸能力

- **预留组件级避让区。** 使用 `safeAreaPadding`（API 14 起）明确预留的方向和尺寸。它可以与背景、布局或滚动裁剪延伸组合。
- **让指定组件重新布局。** 使用 `ignoreLayoutSafeArea`（API 20 起）选择方向。它可以利用相接的系统避让区和组件级避让区。横向使用 `START` 和 `END` 时，方向跟随界面的从左到右或从右到左布局。
- **扩展滚动内容可见范围。** 支持 `clipContent` 的滚动容器可以使用 `ContentClipMode.SAFE_AREA`（API 14 起），显示经过邻接避让区的滚动子项。需要一起延伸容器背景时，单独配置 `background`。

<!--Del-->
- **用边缘组件预留空间。** 系统应用使用 `safeAreaInset` 时，由实际的边缘内容提供组件级避让区。需要显示滚动内容经过底部操作区下方时，可组合 `clipContent(ContentClipMode.SAFE_AREA)`。
<!--DelEnd-->

维护已有工程时，可以保留 [expandSafeArea](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#expandsafearea) 来覆盖系统避让区的绘制需求。需要与组件级避让区协作时，按目标选择背景、布局或裁剪延伸。

## 典型场景开发指导

### 切换默认避让延伸行为

从 API 26.1.0 开始，如果应用内多处列表都需要相同的沉浸式效果，可以通过 [UIContext.applyDefaultImmersiveStrategy](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#applydefaultimmersivestrategy) 统一设置默认策略。下例为 List 启用安全区域裁剪。只需调整某一个 List 时，直接在该组件上设置 `clipContent`。显式设置优先于应用策略。

在 EntryAbility 或应用首页的首次布局前调用。修改策略后重新启动应用观察首帧。可用策略参见 [ImmersiveStrategy](../reference/apis-arkui/arkui-ts/ts-appendix-enums.md#immersivestrategy)。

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

**图3** 应用首次布局前配置列表默认裁剪策略

| 默认策略 | 启用列表安全区域裁剪策略 |
| --- | --- |
| ![列表不绘制到顶部留出的区域](figures/safe-area-guide-strategy-off.jpeg) | ![列表内容经过顶部预留区域和状态栏下方](figures/safe-area-guide-strategy-on.jpeg) |

### 系统避让区场景

希望装饰层延伸到状态栏和底部导航区域时，将装饰层和按钮放在同一个 Stack 中，只对装饰层启用布局延伸。该层的宽高使用 `LayoutPolicy.matchParent`，并在顶部和底部接触安全区域边界。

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

**图4** 装饰层的布局延伸效果

| 默认布局 | 顶部和底部布局延伸 |
| --- | --- |
| ![渐变在安全区域内，系统栏背景为白色](figures/safe-area-guide-system-default.jpeg) | ![渐变延伸至状态栏和底部导航区域，按钮保持居中](figures/safe-area-guide-system-extended.jpeg) |

### 背景延伸场景

希望一张图片铺到窗口边缘，前景操作仍在安全区域内时，可以用 Stack 承载前景，用 `background` 设置背景。将图片放在背景构建函数中，并指定顶部和底部延伸。将示例资源 [coast.svg](figures/safe-area-guide-coast.svg) 保存为 `coast.svg` 并放在工程的 `entry/src/main/resources/base/media/` 中，也可以替换为自己的图片资源。示例同步加载小型本地图片，便于背景构建时直接取得图像内容。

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

**图5** 颜色背景和图片背景铺到窗口边缘

| 颜色背景 | 图片背景 |
| --- | --- |
| ![纯色覆盖状态栏和底部导航区域](figures/safe-area-guide-background-color.jpeg) | ![图片覆盖状态栏和底部导航区域，按钮保持居中](figures/safe-area-guide-background-picture.jpeg) |

对于需要播放或响应操作的视频，使用独立的 Video 节点承载画面，使用 `ignoreLayoutSafeArea` 按需延伸该节点的布局。需要让播放控件保持在安全区域内时，将控件作为未延伸容器中的独立前景，检查视频的裁剪和宽高比。

### 导航和页签场景

应用使用 Navigation 时，先保留组件的默认处理，检查标题栏和工具栏与系统栏的衔接。页面内容也需要延伸时，按 [Navigation.ignoreLayoutSafeArea](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#ignorelayoutsafearea12) 的约束隐藏对应栏或使用 `BarStyle.STACK`，并检查内容和交互控件的位置。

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

**图6** Navigation 的标题栏、内容与底部工具栏

![底部工具栏背景与系统导航区域连在一起](figures/safe-area-guide-navigation.jpeg)

应用使用底部 Tabs 时，可以配置 `barBackgroundColor`，利用 TabBar 默认的底部延伸。页签按钮保留在 TabBar 的原有布局位置。需要让页面内容进入 TabBar 下方时，检查 [barOverlap](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#baroverlap) 的叠放模式、TabContent 的裁剪，以及目标版本对 `BarOverlapMode.SAFE_AREA_PADDING` 的支持。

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

**图7** 底部 TabBar 的背景延伸

![页签按钮在系统导航区域上方，淡绿色背景延伸到底边](figures/safe-area-guide-tabs.jpeg)

如果使用自定义底部页签，把页签作为底部对齐的容器，在该容器上用 `background` 向底部延伸背景，页签按钮继续按容器安全区域布局。

### 滚动类组件场景

阅读列表或聊天记录时，可以让滚动内容经过悬浮页眉或输入区下方，并让第一项、最后一项在停靠时完整显示。为顶部控件留出 `safeAreaPadding`，给 List 设置 `clipContent(ContentClipMode.SAFE_AREA)`。下例通过按钮与 `ContentClipMode.CONTENT_ONLY` 对比，滚动过程中观察页眉附近的内容，滚到两端确认首尾项目可读。

```ts
// Rolling.ets
@Entry
@Component
struct Rolling {
  @State extended: boolean = false;
  private rows: number[] = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24];

  build() {
    Stack({ alignContent: Alignment.Top }) {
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

      Button(this.extended ? 'SAFE_AREA' : 'CONTENT_ONLY')
        .id('toggle')
        .onClick(() => { this.extended = !this.extended; })
        .margin({ top: 4 })
    }
    .width('100%')
    .height('100%')
    .safeAreaPadding({ top: 52, bottom: 24 })
    .background('#A5CCEA')
  }
}
```

**图8** 在同一滚动位置切换裁剪模式

| CONTENT_ONLY | SAFE_AREA |
| --- | --- |
| ![滚动子项在列表内容区边缘裁剪](figures/safe-area-guide-scroll-content-only.jpeg) | ![滚动子项可见至顶部和底部的扩展区域](figures/safe-area-guide-scroll-safe-area.jpeg) |

<!--Del-->
系统应用可用 `safeAreaInset` 放置随内容尺寸变化的底部操作区。下面的 Scroll 仍按避让后的区域布局，滚动内容可经过半透明操作区下方。

```ts
// Inset.ets
// System API example. Build with the system SDK and run as a system application.
@Entry
@Component
struct Inset {
  @Builder
  actions() {
    Row() {
      Button('Save route').onClick(() => {})
    }
    .width('100%')
    .height(64)
    .justifyContent(FlexAlign.Center)
    .backgroundColor('#B3DEF3F9')
  }

  build() {
    Stack() {
      Scroll() {
        Column({ space: 10 }) {
          ForEach([1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12], (item: number) => {
            Text('Trail ' + item).width('100%').height(50).backgroundColor('#DDEBFF')
          }, (item: number) => item.toString())
        }.width('100%')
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

**系统应用示例效果**

![底部保存按钮固定在边缘操作区，列表项停靠在操作区上方](figures/safe-area-guide-inset.jpeg)
<!--DelEnd-->

### 分栏场景

图文分栏时，可以只让图片栏向顶部和底部延伸。将图片放在左栏的 Stack 内，对图片应用 `ignoreLayoutSafeArea`。右栏由外层 Row 正常布局，保留正文和按钮的安全位置。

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

**图9** 图片栏延伸，图文说明和按钮正常避让

![左侧插图延伸至上下边缘，右侧显示路线说明和操作按钮](figures/safe-area-guide-columns.jpeg)

### 屏幕旋转场景

方向改变后，状态栏、导航区域和挖孔与窗口边缘的关系都可能变化。使用应用的[启动方向配置](../quick-start/module-configuration-file.md#abilities标签)决定是否跟随传感器旋转。在 `module.json5` 的对应 `module.abilities` 项中设置 `"orientation": "auto_rotation"`。需要启用挖孔避让时，在 `module.metadata` 中添加 `{ "name": "avoid_cutout", "value": "true" }`。配置规则参见[安全区域](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md)。

下例让背景利用变化后的避让区，文字始终在安全区域内布局。横屏或折叠屏展开后，尤其要检查靠近挖孔的方向，以及按钮是否仍可点击。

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

**图10** 竖屏和横屏下的背景延伸效果

| 竖屏 | 横屏 |
| --- | --- |
| ![背景延伸到竖屏各边，前景文字居中](figures/safe-area-guide-portrait.jpeg) | ![背景延伸到横屏各边，前景文字居中](figures/safe-area-guide-landscape.jpeg) |

**图11** 启用挖孔避让后的横竖屏示意

![挖孔随方向变化从顶部移到侧边，安全区域边界相应调整](figures/safe-area-guide-rotation.svg)

图11展示了挖孔位置与安全区域的关系。实际避让范围由设备和窗口状态决定。
