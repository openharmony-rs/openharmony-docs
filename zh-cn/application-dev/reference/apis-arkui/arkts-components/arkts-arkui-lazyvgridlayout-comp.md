# LazyVGridLayout

该组件用于实现支持懒加载的网格布局，适用于在滚动容器中按需渲染大量网格项的场景，可减少首帧渲染时间和内存开销。

API版本26.0.0之前，其父组件支持[WaterFlow](arkts-arkui-waterflow-comp.md)和[FlowItem](arkts-arkui-flowitem-comp-attribute.md)组件，并支持使用自定义组件或[NodeContainer](arkts-arkui-nodecontainer-comp-attribute.md)组件封装后应用在WaterFlow或FlowItem中。

从API版本26.0.0开始，其父组件新增支持[List](arkts-arkui-list-comp.md)、Scroll和[LazyColumnLayout](arkts-arkui-lazycolumnlayout-comp-attribute.md#lazycolumnlayout)，同时新增支持使用自定义组件或[NodeContainer](arkts-arkui-nodecontainer-comp-attribute.md)组件封装后应用在List、Scroll或LazyColumnLayout中。

更多关于懒加载布局的使用场景和完整示例，可参考[创建懒加载布局](../../../ui/arkts-layout-development-create-lazy-layout.md)。

> **说明：** 
> 
> - LazyVGridLayout组件高度默认自适应内容，不建议设置会固定或约束组件垂直方向尺寸的属性，设置后会导致显示异常或无法正常滚动。涉及的属性包括[height](arkts-arkui-common-comp-commonmethod-c.md#height-1)、[size](arkts-arkui-common-comp-commonmethod-c.md#size)中的height、[constraintSize](arkts-arkui-common-comp-commonmethod-c.md#constraintsize)中的minHeight/maxHeight、[aspectRatio](arkts-arkui-common-comp-commonmethod-c.md#aspectratio)、[layoutWeight](arkts-arkui-common-comp-commonmethod-c.md#layoutweight)，以及[height](arkts-arkui-common-comp-commonmethod-c.md#height-2)取[LayoutPolicy](arkts-arkui-common-comp-layoutpolicy-c.md)值的场景。
> 
> - 当父组件设置主轴方向尺寸时，LazyVGridLayout按照父组件可视区域进行懒加载；当父组件未设置主轴方向尺寸时，LazyVGridLayout会被内容撑开，导致所有子组件都会被加载布局。
> 
> - 该组件在不同父组件下的懒加载支持条件如下：
> 
> 1. 在WaterFlow组件下，仅在WaterFlow组件的单列模式或分段布局中的单列分段，并且布局方向[FlexDirection](../arkts-apis/arkts-arkui-flexdirection-e.md)设置为FlexDirection.Column的情况下支持懒加载。在WaterFlow的多列模式或横向布局（FlexDirection.Row或FlexDirection.RowReverse）下使用该组件，则不支持懒加载。此外，在布局方向为FlexDirection.ColumnReverse的WaterFlow组件下使用该组件会导致显示异常。
> 
> 2. 在List组件下，要求List组件布局方向必须是竖直方向（即[listDirection](arkts-arkui-list-comp-attribute.md#listdirection)属性设置为Axis.Vertical）。在非竖直方向的List中使用该组件会导致应用崩溃。当List设置了[lanes](arkts-arkui-list-comp-attribute.md#lanes)、[chainAnimation](arkts-arkui-list-comp-attribute.md#chainanimation)、[scrollSnapAlign](arkts-arkui-list-comp-attribute.md#scrollsnapalign)属性中的任意一个或多个时，该组件的懒加载功能会失效。
> 
> 3. 在Scroll组件下，要求Scroll组件布局方向必须是竖直方向（即[scrollable](arkts-arkui-scroll-comp-attribute.md#scrollable)属性设置为ScrollDirection.Vertical）。在非竖直方向的Scroll中使用该组件会导致应用崩溃。
> 
> - 当懒加载功能生效时，该组件仅加载父组件可视区域内的子组件，并在帧间空闲时隙预加载可视区域上方和下方各半屏的内容。
> 
> - 此处的父组件指最靠近当前组件的上层滚动组件，其他文档下的具体含义请参考对应内容。

## LazyVGridLayout

```TypeScript
LazyVGridLayout()
```

创建垂直方向懒加载网格布局容器。

**起始版本：** 19

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本19开始，该接口支持在原子化服务中使用。

<!--Device-LazyVGridLayoutInterface-(): LazyVGridLayoutAttribute--><!--Device-LazyVGridLayoutInterface-(): LazyVGridLayoutAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [LazyGridLayoutAttribute](arkts-arkui-lazyvgridlayout-comp-lazygridlayoutattribute-c.md) | 除支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)外，还支持以下属性： |
| [LazyVGridLayoutAttribute](arkts-arkui-lazyvgridlayout-comp-attribute.md) | 除支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)外，还支持以下属性： |
