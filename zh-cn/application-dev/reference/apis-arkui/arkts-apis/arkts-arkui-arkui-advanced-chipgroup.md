# @ohos.arkui.advanced.ChipGroup

ChipGroup组件提供操作块群组能力，支持单选或多选模式，可自定义样式、图标和间距，支持选中状态管理和事件回调。
 适用于文件分类、资源筛选、标签选择、内容分组等多种场景，帮助开发者快速实现选择功能，提供统一的视觉和交互体验。

> **说明：**
 >
 > - 如果ChipGroup设置[通用属性](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md)或[通用事件](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md)，
 > 编译工具链会额外生成节点__Common__，并将通用属性或通用事件挂载在__Common__上，而不是直接应用到ChipGroup本身。
 > 这可能导致开发者设置的通用属性或通用事件不生效或不符合预期，因此，不建议ChipGroup设置通用属性和通用事件。

## 子组件

无

## 导入模块

```TypeScript
import { IconOptions, LabelOptions as ChipItemLabelOptions, ChipGroupItemOptions, ChipItemStyle, ChipGroupSpaceOptions, IconItemOptions, IconGroupSuffix, ChipGroup, SuffixImageIconOptions, SymbolItemOptions } from '@kit.ArkUI';
```

## 汇总

### 结构体

| 名称 | 说明 |
| --- | --- |
| [ChipGroup](arkts-arkui-arkui-advanced-chipgroup-chipgroup-s.md) | 创建ChipGroup组件。 |
| [IconGroupSuffix](arkts-arkui-arkui-advanced-chipgroup-icongroupsuffix-s.md) | 用于定义ChipGroup的后缀区域图标属性，在ChipGroup组件最右侧显示自定义内容的可配置suffix属性中使用。 |

<!--Del-->
### 结构体（系统接口）

| 名称 | 说明 |
| --- | --- |
| [ChipGroup](arkts-arkui-arkui-advanced-chipgroup-chipgroup-s-sys.md) | 创建ChipGroup组件。 |
<!--DelEnd-->

### 接口

| 名称 | 说明 |
| --- | --- |
| [ChipGroupItemOptions](arkts-arkui-arkui-advanced-chipgroup-chipgroupitemoptions-i.md) | ChipGroupItemOptions定义每个Chip的非通用属性。 |
| [ChipGroupPaddingOptions](arkts-arkui-arkui-advanced-chipgroup-chipgrouppaddingoptions-i.md) | ChipGroupPaddingOptions定义了ChipGroup的上下内边距，用于控制其整体高度。 |
| [ChipGroupSpaceOptions](arkts-arkui-arkui-advanced-chipgroup-chipgroupspaceoptions-i.md) | ChipGroupSpaceOptions 定义了ChipGroup左右内边距，以及Chip与Chip之间的间距。 |
| [ChipItemStyle](arkts-arkui-arkui-advanced-chipgroup-chipitemstyle-i.md) | ChipItemStyle定义了Chip的通用属性。 |
| [IconItemOptions](arkts-arkui-arkui-advanced-chipgroup-iconitemoptions-i.md) | 定义了尾部builder接口，用于配置尾部图标及其背景区域的显示属性。 |
| [IconOptions](arkts-arkui-arkui-advanced-chipgroup-iconoptions-i.md) | IconOptions定义图标的通用属性。 |
| [LabelOptions](arkts-arkui-arkui-advanced-chipgroup-labeloptions-i.md) | LabelOptions定义文本属性。 |
| [SuffixImageIconOptions](arkts-arkui-arkui-advanced-chipgroup-suffiximageiconoptions-i.md) | 后缀图标选项的类型。 |
| [SymbolItemOptions](arkts-arkui-arkui-advanced-chipgroup-symbolitemoptions-i.md) | ChipGroup的后缀图标选项类型。 |
