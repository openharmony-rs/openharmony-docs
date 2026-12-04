# 窗口沉浸式

<!--Kit: ArkUI-->
<!--Subsystem: Window-->
<!--Owner: @qiaodong_-->
<!--Designer: @aodongbiao96-->
<!--Tester: @jingbotao-->
<!--Adviser: @ge-yafang-->

## 场景介绍

窗口沉浸式指通过优化应用界面，使内容成为视觉焦点，以最大限度排除无关元素的干扰，实现沉浸式效果。其实现需针对不同设备的屏幕特性、交互逻辑及系统规范进行差异化适配。

## 沉浸式效果

通常情况下，影音类、游戏类、办公类等应用为了尽可能全屏显示，减少其他无关界面元素的干扰，会主动调整系统界面元素的显隐状态或样式来聚焦更多应用界面内容。

开发应用沉浸式效果主要通过调整状态栏、应用界面和底部导航区域的显示效果来减少状态栏和导航区域等系统界面的突兀感，从而使用户获得最佳的UI体验。

开发者可以通过三种方式实现应用界面内的沉浸式效果：

- [隐藏系统界面元素实现沉浸式效果](#隐藏系统界面元素实现沉浸式效果)：主要通过隐藏系统界面元素，使应用内容布满整个窗口显示区域。

- [适配沉浸式布局实现沉浸式效果](#适配沉浸式布局实现沉浸式效果)：主要通过将窗口设置为[沉浸式布局](#沉浸式布局)，使应用内容拓展到整个窗口显示区域，并通过[应用布局避让](#应用布局避让)避免重要组件与系统界面元素重叠。

- 组件安全区方案：使用ArkUI组件[安全区域](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md)能力，将部分组件拓展到安全区域外部。该方案下，界面元素仅做绘制延伸，无法单独布局到状态栏和导航区域，针对需要单独布局UI元素到系统界面元素区域的场景，建议使用上述两种方案。

### 界面元素构成

典型全屏应用窗口包括系统界面元素和应用界面。其中系统界面元素包含状态栏和导航区域，通常在[沉浸式布局](#沉浸式布局)下称为避让区域，避让区域之外的区域称为安全区域。

![窗口界面元素构成](figures/window-ui-elements.png)

### 沉浸式布局

沉浸式布局是一种让应用可布局区域拓展至整个窗口显示区域的状态。

- 非沉浸式布局下，应用界面内容默认会避开系统UI的显示区域，包括状态栏、导航区域。

- 沉浸式布局下，应用内的可用布局区域延伸到整个窗口大小，此时应用界面的布局内容可与系统UI界面重叠显示，但系统界面元素层级始终高于应用界面内容。  

  可以通过[isImmersiveLayout()](../reference/apis-arkui/arkts-apis-window-Window.md#isimmersivelayout20)接口判断当前窗口是否为沉浸式布局。

多设备场景下不同窗口形态的沉浸式开发与实现可以参考[窗口沉浸式](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-immersive)最佳实践。

> **说明：**
> 
> 沉浸式布局是窗口内元素的布局方式，进入或退出沉浸式布局不会改变窗口尺寸和位置，仅会影响应用界面内元素的布局。

[自由窗口](freeform-window-overview.md#自由窗口)状态和非[自由窗口](freeform-window-overview.md#自由窗口)状态下实现沉浸式布局的方式不同。

- 非自由窗口状态下，可通过使用[setWindowLayoutFullScreen()](../reference/apis-arkui/arkts-apis-window-Window.md#setwindowlayoutfullscreen9)或[setImmersiveModeEnabledState()](../reference/apis-arkui/arkts-apis-window-Window.md#setimmersivemodeenabledstate12)接口设置当前窗口进入/退出窗口沉浸式布局。 

  > **说明：**
  > 
  > 非自由窗口状态下，除应用子窗外的其他类型窗口在创建时默认为非沉浸式布局，子窗口创建后默认为沉浸式布局。

  <!--@[HideDecorationBar_start](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ArkUIWindowSamples/HideDecorationBar/entry/src/main/ets/entryability/EntryAbility.ets)-->
  
  ``` TypeScript
  import { AbilityConstant, ConfigurationConstant, UIAbility, Want } from '@kit.AbilityKit';
  import { hilog } from '@kit.PerformanceAnalysisKit';
  import { window } from '@kit.ArkUI';
  
  const DOMAIN = 0x0000;
  
  export default class EntryAbility extends UIAbility {
    // ...

    onWindowStageCreate(windowStage: window.WindowStage): void {
      windowStage.loadContent('pages/Index', async (err) => {
        if (err.code) {
          return;
        }
  
        try {
          const mainWindow: window.Window = windowStage.getMainWindowSync();  // 获取应用主窗口
          await mainWindow.setWindowLayoutFullScreen(true); // 进入窗口沉浸式布局（非自由窗口状态）
          mainWindow.setWindowDecorVisible(false);  // 隐藏窗口标题栏，进入沉浸式布局（自由窗口状态）
        } catch (e) {
          console.error(`Failed to set status bar to invisible`);
        }
      });
    }
  // ...
  }
  ```

  | 非自由窗口的非沉浸式布局示意 | 非自由窗口的沉浸式布局示意 |
  | -------- | -------- |
  | ![非自由窗口的非沉浸式布局](figures/non-freeform-window-non-immersive-layout.png)  | ![非自由窗口的沉浸式布局](figures/non-freeform-window-immersive-layout.png) |

- 自由窗口状态下，可通过[setWindowDecorVisible()](../reference/apis-arkui/arkts-apis-window-Window.md#setwindowdecorvisible11)接口控制窗口标题栏显隐，当标题栏隐藏时，窗口处于沉浸式布局。  

  | 自由窗口的非沉浸式布局示意 | 自由窗口的沉浸式布局示意 |
  | -------- | -------- |
  | ![自由窗口的非沉浸式布局](figures/freeform-window-non-immersive-layout.png) | ![自由窗口的沉浸式布局](figures/freeform-window-immersive-layout.png)  |

## 应用布局避让

沉浸式布局状态下，窗口可布局区域与系统界面元素的显示区域可能重叠，此时为了避免状态栏、导航区域等系统界面元素交叉导致应用界面显示被遮挡，需要应用内组件在布局时做额外的避让。

窗口与系统界面元素显示的交叉区域称为**避让区域**，应用内组件通过避让，将关键显示组件避开避让区域显示，从而达到沉浸式效果。

系统支持的避让区域类型通过枚举[AvoidAreaType](../reference/apis-arkui/arkts-apis-window-e.md#avoidareatype7)表示。

系统提供两类避让相关数据用于布局避让：[AvoidArea](../reference/apis-arkui/arkts-apis-window-i.md#avoidarea7)表示按类型划分的窗口避让区域，由四个方向的[Rect](../reference/apis-arkui/arkts-apis-window-i.md#rect7)描述其范围；[AvoidAreaInsets](../reference/apis-arkui/arkts-apis-window-i.md#avoidareainsets)表示窗口的避让区边衬，用于描述由于避让区的存在，应用窗口需要在上下左右四个方向上避让的距离。

### 避让区域AvoidArea的计算方式

避让区域（[AvoidArea](../reference/apis-arkui/arkts-apis-window-i.md#avoidarea7)、[Rect](../reference/apis-arkui/arkts-apis-window-i.md#rect7)）的数据结构如下所示：

``` TypeScript
interface AvoidArea {
  visible: boolean;
  leftRect: Rect;
  topRect: Rect;
  rightRect: Rect;
  bottomRect: Rect;
}

interface Rect {
  left: number;
  top: number;
  width: number;
  height: number;
}
```

- 其中包含四组Rect信息，分别表示避让区域在窗口顶部、底部、左侧、右侧的矩形位置。

- visible属性不代表任何系统UI的可见性，没有实际含义，**请避免使用此属性**。

避让区域的计算方式：将窗口按两条对角线划分为四个三角形区域，当系统界面元素（矩形中心点）落于某个方向的三角形区域时，对应的Rect即表示该方向的避让区域。如下图所示，整个矩形为窗口区域，以窗口左上角为原点，水平向右为X轴正方向，垂直向下为Y轴正方向。

![避让区域Rect位置示意](figures/avoid-area-rect-position.png)

其中每个Rect为(X, Y, Width, Height)构成的四元组，表示以**窗口左上角为原点**的唯一矩形区域。

如下图，挖孔区域表示为 **topRect(x1, y1, w1, h1)** ，底部导航区域表示为 **bottomRect(0, H-h2, W, h2)** 。

![避让区域计算示例](figures/avoid-area-calculation-example.png)


### 避让区边衬AvoidAreaInsets的计算方式

避让区边衬（[AvoidAreaInsets](../reference/apis-arkui/arkts-apis-window-i.md#avoidareainsets)）表示应用窗口在上下左右四个方向上需要避让的距离，数据结构如下所示：

``` TypeScript
interface AvoidAreaInsets {
  top: number;
  left: number;
  right: number;
  bottom: number;
}
```

- 包含四个方向的避让距离，单位为像素（px），取值限定为整数。

- 避让区边衬的计算不包括[TYPE_KEYBOARD](../reference/apis-arkui/arkts-apis-window-e.md#avoidareatype7)类型的避让区。



## 隐藏系统界面元素实现沉浸式效果

可通过隐藏系统界面元素实现沉浸式效果，适用于游戏、电影等应用场景。例如，在相机大图页面隐藏状态栏以获得沉浸式的图片查看效果。

> **说明：**
> 
> [setSpecificSystemBarEnabled()](../reference/apis-arkui/arkts-apis-window-Window.md#setspecificsystembarenabled11)、[setWindowSystemBarEnable()](../reference/apis-arkui/arkts-apis-window-Window.md#setwindowsystembarenable9)等控制系统界面元素显示的接口仅非[自由窗口](freeform-window-overview.md#自由窗口)状态下的主窗口支持调用，在[辅助窗口](window-type-overview.md#辅助窗口)中调用或[自由窗口](freeform-window-overview.md#自由窗口)状态下调用不生效。在主窗口非全屏/非最大化模式时调用不会立即生效，应用在进入全屏/最大化模式后配置生效。

![隐藏系统界面元素前后对比](figures/hide-system-bars-immersive-comparison.png)

1. 调用[setWindowLayoutFullScreen()](../reference/apis-arkui/arkts-apis-window-Window.md#setwindowlayoutfullscreen9)接口设置窗口进入沉浸式布局。  


2. 调用[setSpecificSystemBarEnabled()](../reference/apis-arkui/arkts-apis-window-Window.md#setspecificsystembarenabled11)隐藏状态栏。  

  <!--@[SystemBarEnabled_start](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ArkUIWindowSamples/SystemBarEnabled/entry/src/main/ets/entryability/EntryAbility.ets)-->
  
  ``` TypeScript
  import { AbilityConstant, ConfigurationConstant, UIAbility, Want } from '@kit.AbilityKit';
  import { hilog } from '@kit.PerformanceAnalysisKit';
  import { window } from '@kit.ArkUI';
  
  const DOMAIN = 0x0000;
  
  export default class EntryAbility extends UIAbility {
      // ...
  
    onWindowStageCreate(windowStage: window.WindowStage): void {
      windowStage.loadContent('pages/Index', async (err) => {
        if (err.code) {
          return;
        }
  
        try {
          const mainWindow: window.Window = windowStage.getMainWindowSync();  // 获取应用主窗口
          await mainWindow.setWindowLayoutFullScreen(true);  // 设置窗口进入沉浸式
          await mainWindow.setSpecificSystemBarEnabled('status', false);  // 设置状态栏隐藏
        } catch (e) {
          console.error(`Failed to set status bar to invisible`);
        }
      });
    }
    // ...
  }
  ```

## 沉浸式布局下，避让实现沉浸式效果

系统提供三种布局避让方案，开发者可根据实际场景选择：

- **基于AvoidArea实现精确避让**：基于AvoidArea只监听需要的避让区域类型，利用Rect的位置字段精确计算四个方向的padding，可精确感知避让区的位置与尺寸。适用于需要精准避让的场景，比如避让挖孔区域。

- **基于@Env实现响应式避让**：使用ArkUI响应式环境变量装饰器[@Env](../reference/apis-arkui/arkui-ts/ts-env-system-property.md)获取并监听当前窗口的避让区域信息。当避让区域因横竖屏切换、系统栏显隐、窗口形态变化等发生变化时，@Env变量会自动更新并触发相关组件刷新，从而实现沉浸式布局的动态适配。适用于声明式UI的避让区域响应式获取场景。

- **基于AvoidAreaInsets实现聚合避让**：基于AvoidAreaInsets获取四个方向需要避让的距离，直接用于padding或margin等布局避让。适用于需要直接获取当前窗口四个方向避让距离、无需自行计算的通用布局场景。

### 基于AvoidArea实现精确避让

   1. 调用[setWindowLayoutFullScreen()](../reference/apis-arkui/arkts-apis-window-Window.md#setwindowlayoutfullscreen9)接口设置窗口进入沉浸式布局。

   2. 通过[getWindowAvoidArea()](../reference/apis-arkui/arkts-apis-window-Window.md#getwindowavoidarea9)获取当前窗口避让区域，使用[on('avoidAreaChange')](../reference/apis-arkui/arkts-apis-window-Window.md#onavoidareachange9)监听避让区域的动态变化。按需只监听需要的避让区域类型（如只监听挖孔），获取到的AvoidArea包含四个方向的Rect，可利用Rect的位置字段精确计算窗口边缘到避让区内边缘的距离，实现精准避让。

   > **说明：**
   > 
   > 若全局悬浮窗、模态窗口和系统窗口需获取避让区域，需调用[setSystemAvoidAreaEnabled()](../reference/apis-arkui/arkts-apis-window-Window.md#setsystemavoidareaenabled18)接口使能，否则获取到的避让区为空。
   >
   > 若应用窗口需获取三键导航避让区域，需调用[setFloatNavigationAvoidAreaEnabled()](../reference/apis-arkui/arkts-apis-window-Window.md#setfloatnavigationavoidareaenabled)接口使能，否则获取到的避让区为空。

   常见的触发避让区域回调的场景如下：应用窗口在全屏模式、悬浮模式、分屏模式之间的切换；应用窗口旋转；多折叠设备在屏幕折叠态和展开态之间的切换；应用窗口在多设备之间的流转。

   <!--@[ImmersiveLayout_start](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ArkUIWindowSamples/ImmersiveLayout/entry/src/main/ets/entryability/EntryAbility.ets)-->
   
   ``` TypeScript
   import { AbilityConstant, ConfigurationConstant, UIAbility, Want } from '@kit.AbilityKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   import { window } from '@kit.ArkUI';
   
   const DOMAIN = 0xF811;
   
   export default class EntryAbility extends UIAbility {
     private mainWindow?: window.Window;
     // ...
   
     private async initializeMainWindow(windowStage: window.WindowStage): Promise<void> {
       try {
         this.mainWindow = windowStage.getMainWindowSync();
         AppStorage.setOrCreate('mainWindow', this.mainWindow);
         await this.mainWindow.setWindowLayoutFullScreen(true);
         this.initSafeArea(this.mainWindow);
         // 精确避让方案：按需只监听挖孔避让区，回调携带类型和该类型的完整AvoidArea，可精确感知避让区的位置与尺寸
         this.mainWindow.on('avoidAreaChange', (option) => {
           if (option.type === window.AvoidAreaType.TYPE_CUTOUT) {
             AppStorage.setOrCreate('cutoutAvoidArea', option.area);
           }
         });
       } catch (err) {
         hilog.error(DOMAIN, '[Sample_ImmersiveLayout]',
           'Failed to initialize avoid area listener. Code: %{public}d, message: %{public}s', err.code, err.message);
       }
     }
   
     private initSafeArea(win: window.Window): void {
       try {
         // 按需只获取挖孔避让区，返回完整AvoidArea，保留位置与尺寸
         AppStorage.setOrCreate('cutoutAvoidArea', win.getWindowAvoidArea(window.AvoidAreaType.TYPE_CUTOUT));
       } catch (err) {
         hilog.error(DOMAIN, '[Sample_ImmersiveLayout]', 'Failed to init safe area. Code: %{public}d, message: %{public}s', err.code, err.message);
       }
     }
   }
   ```

   3. 获取避让区域后，利用AvoidArea中各Rect的位置字段精确计算四个方向的padding，避让挖孔区域，示例代码如下：

   <!--@[ImmersiveLayout_start](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ArkUIWindowSamples/ImmersiveLayout/entry/src/main/ets/pages/Index.ets)-->
   
   ``` TypeScript
   import { window } from '@kit.ArkUI';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   
   const DOMAIN = 0xF811;
   const EMPTY_RECT: window.Rect = { left: 0, top: 0, width: 0, height: 0 };
   const EMPTY_AVOID_AREA: window.AvoidArea = {
     visible: false, topRect: EMPTY_RECT, bottomRect: EMPTY_RECT, leftRect: EMPTY_RECT, rightRect: EMPTY_RECT
   };
   
   // 精确避让方案：从完整AvoidArea提取四方向padding，利用Rect的位置字段精确计算
   // 窗口边缘到避让区内边缘的距离，区别于避让区边衬方案直接返回四方向距离
   const extractPadding = (area: window.AvoidArea, winWidth: number, winHeight: number): window.AvoidAreaInsets => {
     return {
       top: area.topRect.height > 0 ? area.topRect.height + area.topRect.top : 0,
       bottom: area.bottomRect.height > 0 ? winHeight - area.bottomRect.top : 0,
       left: area.leftRect.width > 0 ? area.leftRect.left + area.leftRect.width : 0,
       right: area.rightRect.width > 0 ? winWidth - area.rightRect.left : 0,
     };
   };
   
   @Entry
   @Component
   struct Index {
     @StorageProp('cutoutAvoidArea') @Watch('updatePadding')
     cutoutAvoidArea: window.AvoidArea = EMPTY_AVOID_AREA;
     @StorageLink('mainWindow') @Watch('updatePadding')
     mainWindow: window.Window | undefined = undefined;
   
     @State private avoidPadding: window.AvoidAreaInsets = { top: 0, bottom: 0, left: 0, right: 0 };
   
     // 从挖孔避让区按方位精确计算padding
     private winWidth(): number {
       return this.mainWindow?.getWindowProperties().windowRect.width ?? 0;
     }
     private winHeight(): number {
       return this.mainWindow?.getWindowProperties().windowRect.height ?? 0;
     }
     private updatePadding(): void {
       this.avoidPadding = extractPadding(this.cutoutAvoidArea, this.winWidth(), this.winHeight());
     }
   
     aboutToAppear(): void {
       this.updatePadding();
     }
     // ...
     build() {
       Column() {
         Row() {
           Text($r('app.string.top_container'))
             .fontSize(40)
             .textAlign(TextAlign.Center)
             .width('100%')
         }
         .backgroundColor($r('app.color.top_container_background'))
         .padding({
           top: this.getUIContext().px2vp(this.avoidPadding.top)
         })
   
         // ...
   
         Row() {
           Text($r('app.string.bottom_container'))
             .fontSize(40)
             .textAlign(TextAlign.Center)
             .width('100%')
         }
         .backgroundColor($r('app.color.bottom_container_background'))
         .padding({
           bottom: this.getUIContext().px2vp(this.avoidPadding.bottom)
         })
       }
       .width('100%')
       .height('100%')
       .padding({
         left: this.getUIContext().px2vp(this.avoidPadding.left),
         right: this.getUIContext().px2vp(this.avoidPadding.right)
       })
       .alignItems(HorizontalAlign.Center)
       .backgroundColor($r('app.color.page_background'))
       .justifyContent(FlexAlign.SpaceBetween)
     }
   }
   ```

### 基于AvoidAreaInsets实现聚合避让

   1. 调用[setWindowLayoutFullScreen()](../reference/apis-arkui/arkts-apis-window-Window.md#setwindowlayoutfullscreen9)接口设置窗口进入沉浸式布局。

   2. 通过[getAvoidAreaInsets()](../reference/apis-arkui/arkts-apis-window-Window.md#getavoidareainsets)获取当前窗口的避让区边衬，使用[onAvoidAreaInsetsChange()](../reference/apis-arkui/arkts-apis-window-Window.md#onavoidareainsetschange)监听避让区边衬的动态变化。常见的触发避让区边衬回调的场景与精确避让方案一致。

   <!--@[ImmersiveLayoutInsets_start](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ArkUIWindowSamples/ImmersiveLayoutInsets/entry/src/main/ets/entryability/EntryAbility.ets)-->
   
   ``` TypeScript
   import { AbilityConstant, ConfigurationConstant, UIAbility, Want } from '@kit.AbilityKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   import { window } from '@kit.ArkUI';
   
   const DOMAIN = 0xF811;
   
   export default class EntryAbility extends UIAbility {
     private mainWindow?: window.Window;
     // ...
   
     private async initializeMainWindow(windowStage: window.WindowStage): Promise<void> {
       try {
         this.mainWindow = windowStage.getMainWindowSync();
         AppStorage.setOrCreate('mainWindow', this.mainWindow);
         await this.mainWindow.setWindowLayoutFullScreen(true);
         this.updateAvoidAreaInsets(this.mainWindow);
         this.mainWindow.onAvoidAreaInsetsChange(() => {
           this.updateAvoidAreaInsets(this.mainWindow!);
         });
       } catch (err) {
         hilog.error(DOMAIN, '[Sample_ImmersiveLayoutInsets]',
           'Failed to initialize avoid area insets listener. Code: %{public}d, message: %{public}s', err.code, err.message);
       }
     }
   
     private updateAvoidAreaInsets(win: window.Window): void {
       const insets: window.AvoidAreaInsets = win.getAvoidAreaInsets();
       AppStorage.setOrCreate('topAvoidHeight', insets.top);
       AppStorage.setOrCreate('bottomAvoidHeight', insets.bottom);
       AppStorage.setOrCreate('leftAvoidWidth', insets.left);
       AppStorage.setOrCreate('rightAvoidWidth', insets.right);
     }
   }
   ```

   3. 与精确避让方案不同，避让区边衬返回的各方向值已经是需要避让的距离，无需分别处理各类型避让区域。获取避让区边衬后，在布局中通过padding避让顶部、底部和左右区域，示例代码如下：

   <!--@[ImmersiveLayoutInsets_start](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ArkUIWindowSamples/ImmersiveLayoutInsets/entry/src/main/ets/pages/Index.ets)-->
   
   ``` TypeScript
   import { window } from '@kit.ArkUI';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   
   const DOMAIN = 0xF811;
   
   @Entry
   @Component
   struct Index {
     @StorageProp('topAvoidHeight')
     topAvoidHeight: number = 0;
     @StorageProp('bottomAvoidHeight')
     bottomAvoidHeight: number = 0;
     @StorageProp('leftAvoidWidth')
     leftAvoidWidth: number = 0;
     @StorageProp('rightAvoidWidth')
     rightAvoidWidth: number = 0;
     @StorageLink('mainWindow')
     mainWindow: window.Window | undefined = undefined;
     // ...
     build() {
       Column() {
         // ...
       }
       .width('100%')
       .height('100%')
       .padding({
         top: this.getUIContext().px2vp(this.topAvoidHeight),
         bottom: this.getUIContext().px2vp(this.bottomAvoidHeight),
         left: this.getUIContext().px2vp(this.leftAvoidWidth),
         right: this.getUIContext().px2vp(this.rightAvoidWidth)
       })
       .alignItems(HorizontalAlign.Center)
       .backgroundColor($r('app.color.page_background'))
       .justifyContent(FlexAlign.SpaceBetween)
     }
   }
   ```

   旋转场景下，避让区边衬会随窗口方向变化，开发者可注册[onAvoidAreaInsetsChange()](../reference/apis-arkui/arkts-apis-window-Window.md#onavoidareainsetschange)监听变化，在回调中一次性获取最新的窗口尺寸和避让区边衬重新布局。

   <!--@[RotationAdaptation_start](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ArkUIWindowSamples/ImmersiveLayoutInsets/entry/src/main/ets/entryability/EntryAbility.ets)-->
   
   ``` TypeScript
   class RotationEntryAbility extends UIAbility {
     private mainWindow: window.Window | undefined = undefined;
   
     onWindowStageDestroy(): void {
       this.mainWindow?.offAvoidAreaInsetsChange();
     }
   
     private async initializeMainWindow(windowStage: window.WindowStage): Promise<void> {
       try {
         this.mainWindow = windowStage.getMainWindowSync();
         await this.mainWindow.setWindowLayoutFullScreen(true);
   
         // 初始获取避让区边衬并更新布局
         this.updateLayout();
   
         // 监听避让区边衬变化，旋转/折叠时窗口尺寸随之更新，在回调中获取最新窗口尺寸
         this.mainWindow.onAvoidAreaInsetsChange(() => {
           this.updateLayout();
         });
       } catch (err) {
         hilog.error(DOMAIN, '[Sample_RotationAdaptation]', 'Failed to initialize. Code: %{public}d, message: %{public}s', err.code, err.message);
       }
     }
   
     // 统一的布局更新方法，使用最新的窗口尺寸和避让区边衬
     private updateLayout(): void {
       if (!this.mainWindow) {
         return;
       }
       const { width, height } = this.mainWindow.getWindowProperties().windowRect;
       const { top, left, right, bottom } = this.mainWindow.getAvoidAreaInsets();
       // 根据最新的尺寸和边衬计算布局，例如更新AppStorage供UI组件使用
       AppStorage.setOrCreate('windowWidth', width);
       AppStorage.setOrCreate('windowHeight', height);
       AppStorage.setOrCreate('topAvoidHeight', top);
       AppStorage.setOrCreate('bottomAvoidHeight', bottom);
       AppStorage.setOrCreate('leftAvoidWidth', left);
       AppStorage.setOrCreate('rightAvoidWidth', right);
     }
   }
   ```

### 基于@Env实现响应式避让

   1. 调用[setWindowLayoutFullScreen()](../reference/apis-arkui/arkts-apis-window-Window.md#setwindowlayoutfullscreen9)接口设置窗口进入沉浸式布局。示例代码如下：

   <!--@[ImmersiveLayoutEnv_start](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ArkUIWindowSamples/ImmersiveLayoutEnv/entry/src/main/ets/entryability/EntryAbility.ets)-->

   ``` TypeScript
   import { AbilityConstant, ConfigurationConstant, UIAbility, Want } from '@kit.AbilityKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   import { window } from '@kit.ArkUI';

   const DOMAIN = 0xF811;

   export default class EntryAbility extends UIAbility {
     private mainWindow?: window.Window;
     // ...

     private async initializeMainWindow(windowStage: window.WindowStage): Promise<void> {
       try {
         this.mainWindow = windowStage.getMainWindowSync();
         AppStorage.setOrCreate('mainWindow', this.mainWindow);
         await this.mainWindow.setWindowLayoutFullScreen(true);
         this.initSafeArea(this.mainWindow);
         this.mainWindow.on('avoidAreaChange', (option) => {
           switch (option.type) {
             // 监听状态栏避让区域
             case window.AvoidAreaType.TYPE_SYSTEM: {
               const topHeight = Math.max(option.area.topRect.height, AppStorage.get<number>('topAvoidHeight') ?? 0);
               AppStorage.setOrCreate('topAvoidHeight', topHeight);
               break;
             }
             // 监听挖孔区避让区域
             case window.AvoidAreaType.TYPE_CUTOUT: {
               this.handleCutoutAvoidArea(option.area);
               break;
             }
             // 监听底部导航区避让区域
             case window.AvoidAreaType.TYPE_NAVIGATION_INDICATOR: {
               const bottomHeight = Math.max(option.area.bottomRect.height, AppStorage.get<number>('bottomAvoidHeight') ?? 0);
               AppStorage.setOrCreate('bottomAvoidHeight', bottomHeight);
               break;
             }
             default: {
               break;
             }
           }
         });
       } catch (err) {
         hilog.error(DOMAIN, '[Sample_ImmersiveLayoutEnv]',
           'Failed to initialize avoid area listener. Code: %{public}d, message: %{public}s', err.code, err.message);
       }
     }

     private initSafeArea(win: window.Window): void {
       try {
         // 获取状态栏避让区域
         const systemAvoidArea = win.getWindowAvoidArea(window.AvoidAreaType.TYPE_SYSTEM);
         // 获取底部导航区避让区域
         const navigationAvoidArea = win.getWindowAvoidArea(window.AvoidAreaType.TYPE_NAVIGATION_INDICATOR);
         // 获取挖孔区避让区域
         const cutoutAvoidArea = win.getWindowAvoidArea(window.AvoidAreaType.TYPE_CUTOUT);

         AppStorage.setOrCreate('topAvoidHeight', systemAvoidArea.topRect.height);
         AppStorage.setOrCreate('bottomAvoidHeight', navigationAvoidArea.bottomRect.height);
         AppStorage.setOrCreate('leftAvoidWidth', 0);
         AppStorage.setOrCreate('rightAvoidWidth', 0);
         this.handleCutoutAvoidArea(cutoutAvoidArea);
       } catch (err) {
         hilog.error(DOMAIN, '[Sample_ImmersiveLayoutEnv]', 'Failed to init safe area. Code: %{public}d, message: %{public}s', err.code, err.message);
       }
     }

     private handleCutoutAvoidArea(cutoutAvoidArea: window.AvoidArea): void {
       if (cutoutAvoidArea.topRect.height > 0) {
         const topHeight = Math.max(AppStorage.get<number>('topAvoidHeight') ?? 0, cutoutAvoidArea.topRect.height);
         AppStorage.setOrCreate('topAvoidHeight', topHeight);
       }
       if (cutoutAvoidArea.bottomRect.height > 0) {
         const bottomHeight = Math.max(AppStorage.get<number>('bottomAvoidHeight') ?? 0, cutoutAvoidArea.bottomRect.height);
         AppStorage.setOrCreate('bottomAvoidHeight', bottomHeight);
       }
       if (cutoutAvoidArea.leftRect.width > 0) {
         AppStorage.setOrCreate('leftAvoidWidth', cutoutAvoidArea.leftRect.width);
       }
       if (cutoutAvoidArea.rightRect.width > 0) {
         AppStorage.setOrCreate('rightAvoidWidth', cutoutAvoidArea.rightRect.width);
       }
     }
   }
   ```

   2. 使用ArkUI响应式环境变量装饰器[@Env](../reference/apis-arkui/arkui-ts/ts-env-system-property.md)获取并监听当前窗口的避让区域信息。当避让区域因横竖屏切换、系统栏显隐、窗口形态变化等发生变化时，@Env变量会自动更新，并触发相关组件刷新，从而实现沉浸式布局的动态适配。示例代码如下：

   <!--@[ImmersiveLayoutEnv_start](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ArkUIWindowSamples/ImmersiveLayoutEnv/entry/src/main/ets/pages/Index.ets)-->

   ``` TypeScript
   import { window } from '@kit.ArkUI';
   import { hilog } from '@kit.PerformanceAnalysisKit';

   const DOMAIN = 0xF811;

   @Entry
   @Component
   struct Index {
     @Env(SystemProperties.WINDOW_AVOID_AREA) avoidAreasVp: window.UIEnvWindowAvoidAreaInfoVP;
     @StorageProp('topAvoidHeight')
     topAvoidHeight: number = 0;
     @StorageProp('bottomAvoidHeight')
     bottomAvoidHeight: number = 0;
     @StorageProp('leftAvoidWidth')
     leftAvoidWidth: number = 0;
     @StorageProp('rightAvoidWidth')
     rightAvoidWidth: number = 0;
     @StorageLink('mainWindow')
     mainWindow: window.Window | undefined = undefined;

     // ...

     build() {
       Column() {
         Row() {
           Text($r('app.string.top_container'))
             .fontSize(40)
             .textAlign(TextAlign.Center)
             .width('100%')
         }
         .backgroundColor($r('app.color.top_container_background'))
         .padding({
           top: this.avoidAreasVp.statusBar.topRect.height,
           bottom: 0,
           left: this.avoidAreasVp.cutout.leftRect.width,
           right: this.avoidAreasVp.cutout.rightRect.width
         })

         // ...

         Row() {
           Text($r('app.string.bottom_container'))
             .fontSize(40)
             .textAlign(TextAlign.Center)
             .width('100%')
         }
         .backgroundColor($r('app.color.bottom_container_background'))
         .padding({
           top: 0,
           bottom: this.avoidAreasVp.navigationIndicator.bottomRect.height,
           left: this.avoidAreasVp.cutout.leftRect.width,
           right: this.avoidAreasVp.cutout.rightRect.width
         })
       }
       .width('100%')
       .height('100%')
       .padding({
         left: this.avoidAreasVp.cutout.leftRect.width,
         right: this.avoidAreasVp.cutout.rightRect.width
       })
       .alignItems(HorizontalAlign.Center)
       .backgroundColor($r('app.color.page_background'))
       .justifyContent(FlexAlign.SpaceBetween)
     }
   }
   ```
