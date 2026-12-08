# 子窗口开发指导

<!--Kit: ArkUI-->
<!--Subsystem: Window-->
<!--Owner: @fei_1007-->
<!--Designer: @gcw_sPCsris4; @jingbotao-->
<!--Tester: @jingbotao-->
<!--Adviser: @ge-yafang-->

## 场景介绍

子窗口是最基础的辅助窗口类型，用于提供辅助性的功能或展示额外的信息。

> **说明：**
> 
> - 在非[自由窗口](freeform-window-overview.md#自由窗口)状态下，子窗只能在应用主窗口范围内显示。
> - 在[自由窗口](freeform-window-overview.md#自由窗口)状态下，子窗可以超出应用主窗口范围显示。

## 开发步骤

1. 通过[createSubWindow()](../reference/apis-arkui/arkts-apis-window-WindowStage.md#createsubwindow9-1)接口创建应用子窗口，或通过[createSubWindowWithOptions()](../reference/apis-arkui/arkts-apis-window-WindowStage.md#createsubwindowwithoptions11)接口创建指定参数的应用子窗口。子窗口创建后默认为[沉浸式布局](immersive-window-feature.md#沉浸式布局)。

   API版本26.0.0开始，支持在使用[createSubWindowWithOptions()](../reference/apis-arkui/arkts-apis-window-WindowStage.md#createsubwindowwithoptions11)创建子窗时设置[SubWindowOptions](../reference/apis-arkui/arkts-apis-window-i.md#subwindowoptions11)中的zLevelAboveParentLoosened为true，此时创建的子窗称为独立子窗。

   独立子窗在[自由窗口](freeform-window-overview.md#自由窗口)状态下，不跟随主窗前后台的切换，仅跟随主窗一起销毁，独立子窗与主窗可通过点击调整层级。

   创建子窗口前，需先获取[WindowStage](../reference/apis-arkui/arkts-apis-window-WindowStage.md)。可以在EntryAbility的onWindowStageCreate()回调中，将windowStage存入AppStorage，后续在业务页面中从AppStorage取出使用。示例代码如下：

   ``` TypeScript
   // EntryAbility.ets
   onWindowStageCreate(windowStage: window.WindowStage): void {
     // 加载主窗口页面。
     windowStage.loadContent('pages/Index', (err) => {
       if (err.code) {
         console.error(`Failed to load the content. Cause code: ${err.code}, message: ${err.message}`);
         return;
       }
       console.info('Succeeded in loading the content.');
     });
     // 将windowStage存入AppStorage，供业务页面创建子窗口时获取。
     AppStorage.setOrCreate('windowStage', windowStage);
   }
   ```

   <!-- @[create_subWindow](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ArkUIWindowSamples/AuxiliaryWindowSample/entry/src/main/ets/pages/Index.ets) -->  
   
   ``` TypeScript
   let windowStage_: window.WindowStage | undefined = undefined;
   let subWindowClass: window.Window | undefined = undefined;
   // ...
         // 获取windowStage（EntryAbility已在onWindowStageCreate()中将windowStage存入AppStorage）。
         windowStage_ = AppStorage.get('windowStage');
         // 创建应用子窗口。
         if (windowStage_ == null) {
           console.error('Failed to create the subwindow. Cause: windowStage_ is null');
         } else {
           // 1.使用createSubWindow()接口创建子窗
           windowStage_.createSubWindow('SubWindow', (err, data) => {
             if (err?.code) {
               console.error(`Failed to create the subwindow. Cause code: ${err.code}, message: ${err.message}`);
             }
             subWindowClass = data;
             if (!subWindowClass) {
               console.error('Failed to create the subwindow. Cause: subWindowClass is null');
               return;
             }
             console.info('Succeeded in creating the subwindow. Data: ' + JSON.stringify(data));
             // ...
           })
         }
   ```
   
   <!-- @[create_independent_subWindow](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ArkUIWindowSamples/AuxiliaryWindowSample/entry/src/main/ets/pages/Index.ets) --> 
   
   ``` TypeScript
   let independentWindowClass: window.Window | undefined = undefined;
   // ...
       // 获取windowStage（EntryAbility已在onWindowStageCreate()中将windowStage存入AppStorage）。
       windowStage_ = AppStorage.get('windowStage');
       // 1.创建独立子窗口。
       // ...
           let options : window.SubWindowOptions = {
             title: 'IndependentSubWindow',
             decorEnabled: true,
             zLevelAboveParentLoosened: true  // 独立子窗需将zLevelAboveParentLoosened置为true
           };
           let promise = windowStage_.createSubWindowWithOptions('IndependentSubWindow', options);
           promise.then((data: window.Window | undefined) => {
             independentWindowClass = data;
             if (!independentWindowClass) {
               console.error('Failed to create the subwindow. Cause: independentWindowClass is null');
               return;
             }
             console.info(`Succeeded in creating the subwindow. Data: ${JSON.stringify(data)}`);
             // ...
           }).catch((err: BusinessError) => {
             console.error(`Failed to create the subwindow. Cause code: ${err.code}, message: ${err.message}`);
           });
   ```

2. 设置子窗口属性。

   - 子窗口创建成功后，可以改变其大小、位置等，还可以根据应用需要设置窗口背景色、亮度等属性。

   - 在调用[showWindow()](../reference/apis-arkui/arkts-apis-window-Window.md#showwindow9-1)之前，建议设置子窗口的大小和位置。

   - 如果没有设置子窗口的大小，调用[showWindow()](../reference/apis-arkui/arkts-apis-window-Window.md#showwindow9-1)后有如下表现：

      - [自由窗口](freeform-window-overview.md#自由窗口)状态下，默认子窗口大小为当前物理屏幕的大小。

      - 非[自由窗口](freeform-window-overview.md#自由窗口)状态下，默认子窗口大小为主窗口大小。
  
   此处以设置独立子窗的属性为例。示例代码如下：

   <!-- @[independent_subWindow_properties](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ArkUIWindowSamples/AuxiliaryWindowSample/entry/src/main/ets/pages/Index.ets) -->  
   
   ``` TypeScript
   // 2.子窗口创建成功后，设置子窗口的位置、大小及相关属性等。
   independentWindowClass.moveWindowTo(100, 100, (err) => {
     if (err?.code) {
       console.error(`Failed to move the window. Cause code: ${err.code}, message: ${err.message}`);
       return;
     }
     console.info('Succeeded in moving the window.');
   });

   independentWindowClass.resize(1000, 500, (err) => {
     if (err?.code) {
       console.error(`Failed to change the window size. Cause code: ${err.code}, message: ${err.message}`);
       return;
     }
     console.info('Succeeded in changing the window size.');
   });
   ```

3. 加载显示子窗口的具体内容。

   通过[setUIContent()](../reference/apis-arkui/arkts-apis-window-Window.md#setuicontent9-1)和[showWindow()](../reference/apis-arkui/arkts-apis-window-Window.md#showwindow9-1)接口加载和显示子窗口的具体内容。

   此处以加载显示独立子窗的具体内容为例。示例代码如下：

   <!-- @[independent_subWindow_uiContent](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ArkUIWindowSamples/AuxiliaryWindowSample/entry/src/main/ets/pages/Index.ets) -->  
   
   ``` TypeScript
   // 3.为子窗口加载对应的目标页面。
   independentWindowClass.setUIContent('pages/IndependentSubWindow', (err) => {
     if (err?.code) {
       console.error(`Failed to load the content. Cause code: ${err.code}, message: ${err.message}`);
       return;
     }
     console.info('Succeeded in loading the content.');
     // 显示子窗口。
     (independentWindowClass as window.Window).showWindow((err) => {
       if (err?.code) {
         console.error(`Failed to show the window. Cause code: ${err.code}, message: ${err.message}`);
         return;
       }
       console.info('Succeeded in showing the window.');
     });
   });
   ```

4. 销毁子窗口。

   当不再需要某些子窗口时，可根据具体实现逻辑，使用[destroyWindow()](../reference/apis-arkui/arkts-apis-window-Window.md#destroywindow9-1)接口销毁子窗口。

   此处以销毁独立子窗为例。示例代码如下：

   <!-- @[destroy_independent_subWindow](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ArkUIWindowSamples/AuxiliaryWindowSample/entry/src/main/ets/pages/Index.ets) -->  
   
   ``` TypeScript
   // 4.销毁子窗口。当不再需要子窗口时，可根据具体实现逻辑，使用destroyWindow()对其进行销毁。
   independentWindowClass.destroyWindow((err) => {
     if (err?.code) {
       console.error(`Failed to destroy the window. Cause code: ${err.code}, message: ${err.message}`);
       return;
     }
     console.info('Succeeded in destroying the window.');
   });
   ```
