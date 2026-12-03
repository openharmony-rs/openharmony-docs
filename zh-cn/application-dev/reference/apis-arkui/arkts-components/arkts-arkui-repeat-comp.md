# Repeat

Repeat基于数组类型数据来进行循环渲染，一般与滚动容器组件配合使用。

本文档仅为API参数说明。组件描述和使用说明见[Repeat开发者指南](../../../ui/rendering-control/arkts-new-rendering-control-repeat.md)。

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [RepeatAttribute](arkts-arkui-repeat-comp-attribute.md) | 除支持[拖拽排序](arkts-arkui-common-comp.md)属性外，还支持以下属性。 |
| [RepeatController](arkts-arkui-repeat-comp-repeatcontroller-c.md) | Repeat组件的控制器。通过[RepeatOptions](arkts-arkui-repeat-comp-repeatoptions-i.md)中的controller字段将控制器绑定到Repeat组件上，需要清理缓存时调用[clearCache](arkts-arkui-repeat-comp-repeatcontroller-c.md#clearcache)清理Repeat组件复用池中的节点。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [RepeatItem](arkts-arkui-repeat-comp-repeatitem-i.md) | 数据项类型。 |
| [RepeatOptions](arkts-arkui-repeat-comp-repeatoptions-i.md) | 创建Repeat组件时的配置项。 |
| [TemplateOptions](arkts-arkui-repeat-comp-templateoptions-i.md) | 当cachedCount值被设置为当前template在容器组件显示区域的最大节点数量时，Repeat会做到最大程度的复用。当容器组件显示区域内没有当前template的节点时，缓存池不会释放，同时应用内存增大。开发者需要根据应用对内存占用和组件复用效率的需求自行调整，推荐cachedCount值设置为容器组件显示区域内节点个数。需要注意，不建议设置cachedCount小于2，这会导致在快速滑动场景下频繁创建新的节点，从而造成性能劣化。 |
| [VirtualScrollOptions](arkts-arkui-repeat-comp-virtualscrolloptions-i.md) | 配置懒加载模式下期望加载的数据项总数、复用能力、数据精准懒加载能力。从API版本26.0.0开始，支持配置内存优化策略。 |

### 类型

| 名称 | 说明 |
| --- | --- |
| [RepeatArray](arkts-arkui-repeat-comp-repeatarray-t.md) | Repeat数据源参数联合类型。 |
| [RepeatInterface](arkts-arkui-repeat-comp-repeatinterface-t.md) | Repeat接口类型。 |
| [RepeatItemBuilder](arkts-arkui-repeat-comp-repeatitembuilder-t.md) | Repeat子组件构建器。 |
| [TemplateTypedFunc](arkts-arkui-repeat-comp-templatetypedfunc-t.md) | 模板类型生成函数。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [RepeatMemOptStrategy](arkts-arkui-repeat-comp-repeatmemoptstrategy-e.md) | Repeat内存优化策略枚举。 |
