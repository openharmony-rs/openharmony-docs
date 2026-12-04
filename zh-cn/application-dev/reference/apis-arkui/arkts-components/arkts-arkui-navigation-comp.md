# Navigation

Navigation组件是路由导航的根视图容器，一般作为Page页面的根容器使用，其内部默认包含了标题栏、内容区和工具栏，其中内容区默认首页显示导航内容（Navigation的子组件）或非首页显示（[NavDestination](arkts-arkui-navdestination-comp.md)的子组件），首页和非首页通过路由进行切换。

> **说明：** 

> - 该组件从API version 11开始默认支持安全区避让特性(默认值为：expandSafeArea([SafeAreaType.SYSTEM, SafeAreaType.KEYBOARD, SafeAreaType.CUTOUT], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM]))，开发者可以重写该属性覆盖默认行为，API version 11之前的版本需配合[expandSafeArea](arkts-arkui-common-comp-commonmethod-c.md#expandsafearea)属性实现安全区避让。
> 
> - [NavBar](arkts-arkui-navigation-comp-navbar-t.md)嵌套使用Navigation时，内层NavDestination的生命周期不和外层NavDestination以及[全模态](arkts-arkui-common-comp-commonmethod-c.md)的生命周期进行联动。
> 
> - Navigation未设置主副标题（[title](arkts-arkui-navigation-comp-attribute.md#title)或[subTitle](arkts-arkui-navigation-comp-attribute.md#subtitle)）且[hideBackButton](arkts-arkui-navigation-comp-attribute.md#hidebackbutton)属性设置为true时，不显示标题栏。
> 
> - Navigation的子页面切换时，新页面会主动请求焦点。
> 
> - 不建议在[aboutToAppear](arkts-arkui-common-comp-basecustomcomponent-c.md#abouttoappear)中使用栈操作，此时的页面还未构建完成，会导致白屏或跳转失败等问题。

## 子组件

可以包含子组件。

从API version 9开始，推荐与[NavRouter](arkts-arkui-navrouter-comp.md)组件搭配使用。

从API version 10开始，推荐使用[NavPathStack](arkts-arkui-navigation-comp-navpathstack-c.md)配合[navDestination](arkts-arkui-navigation-comp-attribute.md#navdestination)属性进行页面路由。

## Navigation

```TypeScript
Navigation()
```

创建路由导航的根视图容器，适用于使用[NavRouter](arkts-arkui-navrouter-comp.md)组件进行页面路由。

**起始版本：** 8

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-NavigationInterface-(): NavigationAttribute--><!--Device-NavigationInterface-(): NavigationAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## Navigation

```TypeScript
Navigation(pathInfos: NavPathStack)
```

绑定导航控制器到Navigation组件，适用于使用[NavPathStack](arkts-arkui-navigation-comp-navpathstack-c.md)配合[navDestination](arkts-arkui-navigation-comp-attribute.md#navdestination)属性进行页面路由。

**起始版本：** 10

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-NavigationInterface-(pathInfos: NavPathStack): NavigationAttribute--><!--Device-NavigationInterface-(pathInfos: NavPathStack): NavigationAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| pathInfos | [NavPathStack](arkts-arkui-navigation-comp-navpathstack-c.md) | 是 | 导航控制器对象。 |

## Navigation

```TypeScript
Navigation(pathInfos: NavPathStack, homeDestination: HomePathInfo)
```

绑定路由栈到Navigation组件，指定一个NavDestination作为Navigation的导航页（主页），适用于使用[NavPathStack](arkts-arkui-navigation-comp-navpathstack-c.md)配合[navDestination](arkts-arkui-navigation-comp-attribute.md#navdestination)属性或者系统路由表进行页面路由。使用示例参考[示例16（Navigation使用NavDestination作为导航页）](arkts-arkui-navdestination-comp.md)。

**起始版本：** 20

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本20开始，该接口支持在原子化服务中使用。

<!--Device-NavigationInterface-(pathInfos: NavPathStack, homeDestination: HomePathInfo): NavigationAttribute--><!--Device-NavigationInterface-(pathInfos: NavPathStack, homeDestination: HomePathInfo): NavigationAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| pathInfos | [NavPathStack](arkts-arkui-navigation-comp-navpathstack-c.md) | 是 | 路由栈信息。 |
| homeDestination | [HomePathInfo](arkts-arkui-navigation-comp-homepathinfo-i.md) | 是 | 主页NavDestination信息。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [NavigationAttribute](arkts-arkui-navigation-comp-attribute.md) | 除支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)外，还支持以下属性： |
| [NavPathInfo](arkts-arkui-navigation-comp-navpathinfo-c.md) | 路由页面信息。 |
| [NavPathStack](arkts-arkui-navigation-comp-navpathstack-c.md) | Navigation导航控制器，以栈的数据结构管理Navigation中所有的子页面，并提供栈操作的方法用于控制Navigation中子页面的切换。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [HomePathInfo](arkts-arkui-navigation-comp-homepathinfo-i.md) | 主页NavDestination的信息。 |
| [MoreButtonOptions](arkts-arkui-navigation-comp-morebuttonoptions-i.md) | 更多图标的菜单选项。设置后，可自定义更多按钮的背景模糊样式、背景效果等。 |
| [NavContentInfo](arkts-arkui-navigation-comp-navcontentinfo-i.md) | 跳转Destination信息。 |
| [NavigationAnimatedTransition](arkts-arkui-navigation-comp-navigationanimatedtransition-i.md) | 自定义转场动画协议，开发者需实现该协议来定义Navigation路由跳转的跳转动画。 |
| [NavigationCommonTitle](arkts-arkui-navigation-comp-navigationcommontitle-i.md) | Navigation通用标题。 |
| [NavigationConfiguration](arkts-arkui-navigation-comp-navigationconfiguration-i.md) | 导航配置选项。 |
| [NavigationCustomTitle](arkts-arkui-navigation-comp-navigationcustomtitle-i.md) | Navigation自定义标题。 |
| [NavigationDividerStyle](arkts-arkui-navigation-comp-navigationdividerstyle-i.md) | Navigation分割线颜色及上下边距。 |
| [NavigationInterception](arkts-arkui-navigation-comp-navigationinterception-i.md) | Navigation跳转拦截对象。 |
| [NavigationMenuItem](arkts-arkui-navigation-comp-navigationmenuitem-i.md) | 导航菜单项，包括菜单图标和菜单信息。 |
| [NavigationMenuOptions](arkts-arkui-navigation-comp-navigationmenuoptions-i.md) | 页面右上角菜单选项。 |
| [NavigationOptions](arkts-arkui-navigation-comp-navigationoptions-i.md) | 路由栈操作选项。 |
| [NavigationTitleOptions](arkts-arkui-navigation-comp-navigationtitleoptions-i.md) | 标题栏选项。 |
| [NavigationToolbarOptions](arkts-arkui-navigation-comp-navigationtoolbaroptions-i.md) | 工具栏选项。 |
| [NavigationTransitionProxy](arkts-arkui-navigation-comp-navigationtransitionproxy-i.md) | 自定义转场动画代理对象。 |
| [PopInfo](arkts-arkui-navigation-comp-popinfo-i.md) | 下一个页面返回的回调信息载体。 |
| [PreloadOptions](arkts-arkui-navigation-comp-preloadoptions-i.md) | 预加载页面的选项。 |
| [ScrollEffectOptions](arkts-arkui-navigation-comp-scrolleffectoptions-i.md) | 定义标题栏的滑动模糊效果选项。 |
| [ToolbarItem](arkts-arkui-navigation-comp-toolbaritem-i.md) | 工具栏可配置参数。 |

<!--Del-->
### 接口（系统接口）

| 名称 | 说明 |
| --- | --- |
| [NavigationBackButtonOptions](arkts-arkui-navigation-comp-navigationbackbuttonoptions-i-sys.md) | 定义返回按钮图标的选项。 |
<!--DelEnd-->

### 类型

| 名称 | 说明 |
| --- | --- |
| [InterceptionCallback](arkts-arkui-navigation-comp-interceptioncallback-t.md) | Navigation页面跳转前的拦截回调。 |
| [InterceptionModeCallback](arkts-arkui-navigation-comp-interceptionmodecallback-t.md) | Navigation单双栏显示状态发生变更时的拦截回调。 |
| [InterceptionShowCallback](arkts-arkui-navigation-comp-interceptionshowcallback-t.md) | Navigation页面跳转前和页面跳转后的拦截回调。 |
| [Material](arkts-arkui-navigation-comp-material-t.md) | 导入用于Navigation组件的材质类型。 |
| [NavBar](arkts-arkui-navigation-comp-navbar-t.md) | Navigation首页名字。 |
| [SystemBarStyle](arkts-arkui-navigation-comp-systembarstyle-t.md) | 状态栏的属性。在设置页面级状态栏属性时使用。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [BarStyle](arkts-arkui-navigation-comp-barstyle-e.md) | 标题栏或工具栏的布局样式。NavDestination的工具栏不支持设置该属性。 |
| [LaunchMode](arkts-arkui-navigation-comp-launchmode-e.md) | 路由栈操作模式。 |
| [NavBarPosition](arkts-arkui-navigation-comp-navbarposition-e.md) | 导航页位置。 |
| [NavigationMode](arkts-arkui-navigation-comp-navigationmode-e.md) | 导航页显示模式。Navigation处于分栏显示状态时，导航页和内容区之间会显示分割线。 |
| [NavigationOperation](arkts-arkui-navigation-comp-navigationoperation-e.md) | 页面跳转类型。 |
| [NavigationTitleMode](arkts-arkui-navigation-comp-navigationtitlemode-e.md) | 标题栏显示模式。 |
| [ScrollEffectType](arkts-arkui-navigation-comp-scrolleffecttype-e.md) | 滑动模糊效果类型。 |
| [ToolbarItemStatus](arkts-arkui-navigation-comp-toolbaritemstatus-e.md) | 工具栏单个选项的状态。 |
