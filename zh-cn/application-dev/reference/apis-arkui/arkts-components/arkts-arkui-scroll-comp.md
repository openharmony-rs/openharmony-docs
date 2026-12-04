# Scroll

可滚动的容器组件，当子组件的布局尺寸超过父组件的尺寸时，内容可以滚动。支持设置滚动方向、滚动条、边缘效果、嵌套滚动以及自由滚动缩放等能力，适用于内容超出显示区域或需要复杂滚动交互的场景。

> **说明：** 
> 
> - 该组件嵌套List子组件滚动时，若List不设置宽高，则默认全部加载。在对性能有要求的场景下，开发者应指定List的宽高，以避免默认全部加载影响性能。
> 
> - 该组件滚动的前提是主轴方向大小小于内容大小。
> 
> - Scroll组件通用属性[clip](arkts-arkui-common-comp-commonmethod-c.md#clip-1)的默认值为true。
> 
> - Scroll组件的高度超出屏幕显示范围时，可以通过设置通用属性[layoutWeight](arkts-arkui-common-comp-commonmethod-c.md#layoutweight)让Scroll高度适应主轴的剩余空间。
> 
> - 手指触摸屏幕时，会停止当前触摸范围内所有滚动组件的滚动动画（[scrollTo](arkts-arkui-scroll-comp-scroller-c.md#scrollto)和[scrollToIndex](arkts-arkui-scroll-comp-scroller-c.md#scrolltoindex)接口触发的滚动动画除外），包括边缘回弹动画。
> 
> - 组件内部已绑定手势实现跟手滚动等功能，需要增加自定义手势操作时请参考[手势拦截增强](arkts-arkui-common-comp.md)进行处理。

## 子组件

支持单个子组件。

> 从API version 21开始，Scroll单个子组件的宽高最大为16777216px；API version 20及之前，Scroll单个子组件的宽高最大为1000000px。子组件超出该大小可能导致滚动或显示异常。

## Scroll

```TypeScript
Scroll(scroller?: Scroller)
```

创建Scroll滚动容器。

**起始版本：** 7

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-ScrollInterface-(scroller?: Scroller): ScrollAttribute--><!--Device-ScrollInterface-(scroller?: Scroller): ScrollAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| scroller | [Scroller](arkts-arkui-scroll-comp-scroller-c.md) | 否 |  |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [ScrollAttribute](arkts-arkui-scroll-comp-attribute.md) | 除支持[通用属性](arkts-arkui-common-comp.md)和[滚动组件通用属性](arkts-arkui-common-comp-scrollablecommonmethod-c.md)外，还支持以下属性： |
| [Scroller](arkts-arkui-scroll-comp-scroller-c.md) | 可滚动容器组件的控制器，可以将此组件绑定至容器组件，然后通过它控制容器组件的滚动。同一个控制器不可以控制多个容器组件，目前支持绑定到ArcList、ArcScrollBar、List、Scroll、ScrollBar、Grid、WaterFlow上。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [OffsetOptions](arkts-arkui-scroll-comp-offsetoptions-i.md) | 初始滚动偏移量的参数选项。 |
| [OffsetResult](arkts-arkui-scroll-comp-offsetresult-i.md) | 滑动偏移量对象。 |
| [OnScrollFrameBeginHandlerResult](arkts-arkui-scroll-comp-onscrollframebeginhandlerresult-i.md) | [OnScrollFrameBeginCallback](arkts-arkui-scroll-comp-onscrollframebegincallback-t.md)返回的实际相对上一帧滚动偏移量。 |
| [ScrollAnimationOptions](arkts-arkui-scroll-comp-scrollanimationoptions-i.md) | 自定义滚动动效的参数选项。 |
| [ScrollEdgeOptions](arkts-arkui-scroll-comp-scrolledgeoptions-i.md) | 滚动到边缘位置的参数选项。 |
| [ScrollOptions](arkts-arkui-scroll-comp-scrolloptions-i.md) | 滚动到指定位置的参数选项。 |
| [ScrollPageOptions](arkts-arkui-scroll-comp-scrollpageoptions-i.md) | 翻页模式的参数选项。 |
| [ScrollSnapOptions](arkts-arkui-scroll-comp-scrollsnapoptions-i.md) | 限位滚动模式对象。 |
| [ScrollToIndexOptions](arkts-arkui-scroll-comp-scrolltoindexoptions-i.md) | 滑动到指定Index的参数选项。 |
| [UIScrollEvent](arkts-arkui-scroll-comp-uiscrollevent-i.md) | frameNode中[getEvent('Scroll')](../arkts-apis/arkts-arkui-typenode-getevent-f.md#getevent-1)方法的返回值，可用于给Scroll节点设置滚动事件。 |

### 类型

| 名称 | 说明 |
| --- | --- |
| [OnScrollEdgeCallback](arkts-arkui-scroll-comp-onscrolledgecallback-t.md) | 滚动到边缘时触发的回调。 |
| [OnScrollFrameBeginCallback](arkts-arkui-scroll-comp-onscrollframebegincallback-t.md) | Scroll每帧滚动前触发的回调。 |
| [ScrollOnDidZoomCallback](arkts-arkui-scroll-comp-scrollondidzoomcallback-t.md) | Scroll每帧缩放完成时触发的回调。 |
| [ScrollOnScrollCallback](arkts-arkui-scroll-comp-scrollonscrollcallback-t.md) | Scroll滚动时触发的回调。 |
| [ScrollOnWillScrollCallback](arkts-arkui-scroll-comp-scrollonwillscrollcallback-t.md) | Scroll滚动前触发的回调。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [FastScrollMode](arkts-arkui-scroll-comp-fastscrollmode-e.md) | 枚举滚动到指定索引的快速滚动模式，配合ScrollToIndexOptions的fastScroll字段使用。 |
| [ScrollAlign](arkts-arkui-scroll-comp-scrollalign-e.md) | 对齐方式枚举。 |
| [ScrollDirection](arkts-arkui-scroll-comp-scrolldirection-e.md) | 滚动方向枚举。 |
