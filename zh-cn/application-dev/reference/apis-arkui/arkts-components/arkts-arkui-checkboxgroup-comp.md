# CheckboxGroup

多选框群组，用于控制多选框全选或取消全选状态。适用于需要批量管理多个Checkbox选择状态的场景，如列表项批量选择、表单全选等，可简化用户操作，提升交互体验。

> **说明：** 

## 子组件

无

## CheckboxGroup

```TypeScript
CheckboxGroup(options?: CheckboxGroupOptions)
```

创建多选框群组，用于控制群组内Checkbox的全选或取消全选状态，具有相同group值的Checkbox和CheckboxGroup属于同一群组。

在结合带缓存功能的组件使用时（如[List](arkts-arkui-list-comp.md)），未被创建的Checkbox选中状态需要应用手动控制。详细示例请参考[示例4](#checkboxgroup)。

**起始版本：** 8

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-CheckboxGroupInterface-(options?: CheckboxGroupOptions): CheckboxGroupAttribute--><!--Device-CheckboxGroupInterface-(options?: CheckboxGroupOptions): CheckboxGroupAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [CheckboxGroupOptions](arkts-arkui-checkboxgroup-comp-checkboxgroupoptions-i.md) | 否 | 配置多选框群组参数。 <br> 未设置时，按照CheckboxGroupOptions中各参数的默认值配置。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [CheckboxGroupAttribute](arkts-arkui-checkboxgroup-comp-attribute.md) | 除支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)外，还支持以下属性： |

### 接口

| 名称 | 说明 |
| --- | --- |
| [CheckBoxGroupConfiguration](arkts-arkui-checkboxgroup-comp-checkboxgroupconfiguration-i.md) | 开发者必须自定义此类以实现ContentModifier接口，使用方法见[contentModifier](arkts-arkui-checkboxgroup-comp-attribute.md#contentmodifier)。 |
| [CheckboxGroupOptions](arkts-arkui-checkboxgroup-comp-checkboxgroupoptions-i.md) | 多选框群组的信息。 |
| [CheckboxGroupResult](arkts-arkui-checkboxgroup-comp-checkboxgroupresult-i.md) | 多选框群组的名称和状态。 |

### 类型

| 名称 | 说明 |
| --- | --- |
| [OnCheckboxGroupChangeCallback](arkts-arkui-checkboxgroup-comp-oncheckboxgroupchangecallback-t.md) | 多选框群组的信息。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [SelectStatus](arkts-arkui-checkboxgroup-comp-selectstatus-e.md) | 多选框群组的选中状态。 |
