# @ohos.arkui.advanced.ComposeListItem

该组件用于展示一系列宽度相同的列表项，适用于展示连续、多行的同类数据组合（如图片与文本）。

> **说明：**
 >
 > - 该组件仅可在Stage模型下使用。
 >
 > - 如果ComposeListItem设置[通用属性](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md)和[通用事件](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md)，
 > 编译工具链会额外生成节点__Common__，并将通用属性或通用事件挂载在__Common__上，而不是直接应用到ComposeListItem本身。这可能导致开发者设置的通用属性或通用事件不生效或不符合预期，因此，不建议
 > ComposeListItem设置通用属性和通用事件。

## 子组件

无

## 事件

不支持[通用事件](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md)。

## 导入模块

```TypeScript
import { ComposeListItem, ContentItem, IconType, OperateButton, OperateCheck, OperateIcon, OperateItem } from '@kit.ArkUI';
```

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [ContentItem](arkts-arkui-arkui-advanced-composelistitem-contentitem-c.md) | 列表左侧显示的图标、图标大小以及中间元素文字内容。 |
| [OperateButton](arkts-arkui-arkui-advanced-composelistitem-operatebutton-c.md) | 列表右侧按钮元素的类型。 |
| [OperateCheck](arkts-arkui-arkui-advanced-composelistitem-operatecheck-c.md) | 列表右侧元素为Switch、CheckBox、Radio的类型。 |
| [OperateIcon](arkts-arkui-arkui-advanced-composelistitem-operateicon-c.md) | 列表右侧图标元素的类型。 |
| [OperateItem](arkts-arkui-arkui-advanced-composelistitem-operateitem-c.md) | 列表右侧显示的元素类型。 |

### 结构体

| 名称 | 说明 |
| --- | --- |
| [ComposeListItem](arkts-arkui-arkui-advanced-composelistitem-composelistitem-s.md) | 列表组件，可自定义列表左侧、中间元素以及右侧显示内容。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [IconType](arkts-arkui-arkui-advanced-composelistitem-icontype-e.md) | 列表左侧图标类型。 |
