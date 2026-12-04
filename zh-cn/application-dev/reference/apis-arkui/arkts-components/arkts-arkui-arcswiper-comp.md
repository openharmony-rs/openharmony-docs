# ArcSwiper

弧形滑块视图容器，提供子组件滑动轮播显示的能力。

## ArcSwiper

```TypeScript
ArcSwiper(controller?: ArcSwiperController)
```

**起始版本：** 18

**原子化服务API：** 从API版本18开始，该接口支持在原子化服务中使用。

<!--Device-ArcSwiperInterface-(controller?: ArcSwiperController): ArcSwiperAttribute--><!--Device-ArcSwiperInterface-(controller?: ArcSwiperController): ArcSwiperAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| controller | [ArcSwiperController](arkts-arkui-arcswiper-comp-arcswipercontroller-c.md) | 否 | Controller bound to the component to control the page turning. |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [ArcDotIndicator](arkts-arkui-arcswiper-comp-arcdotindicator-c.md) | 提供弧形圆点指示器属性及功能。 |
| [ArcSwiperAttribute](arkts-arkui-arcswiper-comp-attribute.md) | 除支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)外，还支持以下属性。 |
| [ArcSwiperController](arkts-arkui-arcswiper-comp-arcswipercontroller-c.md) | ArcSwiper容器组件的控制器，可以将此对象绑定至ArcSwiper组件，可以通过它控制翻页。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [SwiperContentAnimatedTransition](arkts-arkui-arcswiper-comp-swipercontentanimatedtransition-i.md) | ArcSwiper自定义切换动画相关信息。 |
| [SwiperContentTransitionProxy](arkts-arkui-arcswiper-comp-swipercontenttransitionproxy-i.md) | ArcSwiper自定义切换动画执行过程中，返回给开发者的proxy对象。开发者可通过该对象获取自定义动画视窗内的页面信息，同时，也可以通过调用该对象的finishTransition接口通知ArcSwiper组件页面自定义动画已结束。 |

### 类型

| 名称 | 说明 |
| --- | --- |
| [AnimationEndHandler](arkts-arkui-arcswiper-comp-animationendhandler-t.md) | 切换动画结束时的回调。 |
| [AnimationStartHandler](arkts-arkui-arcswiper-comp-animationstarthandler-t.md) | 切换动画开始时的回调。 |
| [FinishAnimationHandler](arkts-arkui-arcswiper-comp-finishanimationhandler-t.md) | 停止播放动画时，告知应用。 |
| [GestureSwipeHandler](arkts-arkui-arcswiper-comp-gestureswipehandler-t.md) | 在页面跟手滑动过程中，逐帧触发的回调。 |
| [IndexChangedHandler](arkts-arkui-arcswiper-comp-indexchangedhandler-t.md) | 当前显示元素的索引变化时，告知应用。index序列从0开始。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [ArcDirection](arkts-arkui-arcswiper-comp-arcdirection-e.md) | 弧形方向。 |
