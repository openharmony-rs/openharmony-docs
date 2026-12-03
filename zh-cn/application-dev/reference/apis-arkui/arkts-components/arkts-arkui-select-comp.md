# Select

提供下拉选择菜单，让用户在多个选项间选择。Select组件支持设置选项图标、自定义样式、分割线等，适用于需要在有限空间内展示多个选项供用户选择的场景。

> **说明：** 

## 子组件

无

## Select

```TypeScript
Select(options: Array<SelectOption>)
```

**起始版本：** 8

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-SelectInterface-(options: Array<SelectOption>): SelectAttribute--><!--Device-SelectInterface-(options: Array<SelectOption>): SelectAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | Array&lt;[SelectOption](arkts-arkui-select-comp-selectoption-i.md)&gt; | 是 | 设置下拉选项。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [SelectAttribute](arkts-arkui-select-comp-attribute.md) | 除支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)外，还支持以下属性： |

### 接口

| 名称 | 说明 |
| --- | --- |
| [MenuItemConfiguration](arkts-arkui-select-comp-menuitemconfiguration-i.md) | 开发者需要自定义class实现ContentModifier接口。继承自[CommonConfiguration](arkts-arkui-common-comp-commonconfiguration-i.md)。 |
| [MenuOutlineOptions](arkts-arkui-select-comp-menuoutlineoptions-i.md) | 下拉菜单框的外描边参数对象。 |
| [SelectOption](arkts-arkui-select-comp-selectoption-i.md) | 下拉菜单项的信息。 |

### 类型

| 名称 | 说明 |
| --- | --- |
| [OnSelectCallback](arkts-arkui-select-comp-onselectcallback-t.md) | 下拉菜单选中某一项时触发的回调函数类型定义。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [ArrowPosition](arkts-arkui-select-comp-arrowposition-e.md) | 箭头的位置。 |
| [AvoidanceMode](arkts-arkui-select-comp-avoidancemode-e.md) | 下拉菜单避让模式的枚举选项。 |
| [MenuAlignType](arkts-arkui-select-comp-menualigntype-e.md) | 下拉菜单的对齐方式。 |
