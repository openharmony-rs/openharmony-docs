# Button

按钮组件，可快速创建不同样式的按钮。

> **说明：** 

## 子组件

可以包含单个子组件。

## Button

```TypeScript
Button()
```

创建一个空按钮。

**起始版本：** 7

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-ButtonInterface-(): ButtonAttribute--><!--Device-ButtonInterface-(): ButtonAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## Button

```TypeScript
Button(options: ButtonOptions)
```

创建可以包含单个子组件的按钮。未通过该接口设置时，则按照ButtonOptions中各参数的默认值配置。

**起始版本：** 7

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-ButtonInterface-(options: ButtonOptions): ButtonAttribute--><!--Device-ButtonInterface-(options: ButtonOptions): ButtonAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [ButtonOptions](arkts-arkui-button-comp-buttonoptions-i.md) | 是 | 配置按钮的显示样式。 |

## Button

```TypeScript
Button(label: ResourceStr, options?: ButtonOptions)
```

使用文本内容创建相应的按钮组件，此时Button无法包含子组件。

文本内容默认单行显示。

**起始版本：** 7

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-ButtonInterface-(label: ResourceStr, options?: ButtonOptions): ButtonAttribute--><!--Device-ButtonInterface-(label: ResourceStr, options?: ButtonOptions): ButtonAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| label | [ResourceStr](../arkts-apis/arkts-arkui-resourcestr-t.md) | 是 | 按钮文本内容。<br>**说明：** 当文本字符的长度超过按钮本身的宽度时，文本将会被截断。 |
| options | [ButtonOptions](arkts-arkui-button-comp-buttonoptions-i.md) | 否 | 配置按钮的显示样式。 <br> 未设置时，则按照ButtonOptions中各参数的默认值配置。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [ButtonAttribute](arkts-arkui-button-comp-attribute.md) | 除支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)外，还支持以下属性： |

### 接口

| 名称 | 说明 |
| --- | --- |
| [ButtonConfiguration](arkts-arkui-button-comp-buttonconfiguration-i.md) | 开发者需要自定义class实现ContentModifier接口。继承自[CommonConfiguration](arkts-arkui-common-comp-commonconfiguration-i.md)。 |
| [ButtonOptions](arkts-arkui-button-comp-buttonoptions-i.md) | 按钮的样式。 |
| [LabelStyle](arkts-arkui-button-comp-labelstyle-i.md) | Button组件的label文本及其字体样式。 |

### 类型

| 名称 | 说明 |
| --- | --- |
| [ButtonTriggerClickCallback](arkts-arkui-button-comp-buttontriggerclickcallback-t.md) | 定义ButtonConfiguration中使用的回调类型。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [ButtonRole](arkts-arkui-button-comp-buttonrole-e.md) | 按钮的角色。 |
| [ButtonStyleMode](arkts-arkui-button-comp-buttonstylemode-e.md) | 按钮的重要程度。 |
| [ButtonType](arkts-arkui-button-comp-buttontype-e.md) | 按钮的类型。 |
| [ControlSize](arkts-arkui-button-comp-controlsize-e.md) | 按钮的尺寸。 |
