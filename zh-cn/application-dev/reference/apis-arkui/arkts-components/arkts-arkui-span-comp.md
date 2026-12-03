# Span

作为[Text](arkts-arkui-text-comp.md)、[ContainerSpan](arkts-arkui-containerspan-comp-attribute.md)组件的子组件，用于显示行内文本，支持对文本的字体、颜色、大小等样式进行细粒度设置。适用于在同一行文本中混合显示不同样式的场景，如不同字体颜色的文本、添加装饰线或阴影效果等。

> **说明：** 
> 
> - 该组件从API version 7开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
> 
> - 该组件从API version 10开始支持继承父组件Text的属性，即如果子组件未设置属性且父组件设置属性，则继承父组件设置的属性。支持继承的属性仅包括：fontColor、fontSize、fontStyle、fontWeight、decoration、letterSpacing、textCase、fontFamily、textShadow。
> 
> - 支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)中的[无障碍属性](arkts-arkui-common-comp-commonmethod-c.md)（[accessibilityText](arkts-arkui-common-comp-commonmethod-c.md#accessibilitytext-1)）、[组件标识](arkts-arkui-common-comp-commonmethod-c.md)（[id](arkts-arkui-common-comp-commonmethod-c.md#id)、[key](arkts-arkui-common-comp-commonmethod-c.md#key)）和[禁用反色能力](arkts-arkui-common-comp-commonmethod-c.md)（[allowForceDark](arkts-arkui-common-comp-commonmethod-c.md#allowforcedark)），不支持其他通用属性。若需设置其他通用属性，应使用[Text](arkts-arkui-text-comp.md)进行设置，或改用[属性字符串](../arkts-apis/arkts-arkui-styledstring-c.md)中的[CustomSpan](../arkts-apis/arkts-arkui-customspan-c.md)自行绘制。
> 
> - [accessibilityText](arkts-arkui-common-comp-commonmethod-c.md#accessibilitytext-1)仅在Span设置了[onClick](arkts-arkui-common-comp-commonmethod-c.md#onclick-1)事件时生效，配置的文本只会体现在无障碍服务识别到的内嵌链接弹窗中。直接播报时，仍播报Span的内容，不会替换为accessibilityText配置的文本。
> 
> - [通用事件](arkts-arkui-common-comp-commonmethod-c.md)只支持点击事件[onClick](arkts-arkui-common-comp-commonmethod-c.md#onclick-1)和悬浮事件[onHover](arkts-arkui-common-comp-commonmethod-c.md#onhover)。

## 子组件

无

## Span

```TypeScript
Span(value: string | Resource)
```

定义Span组件构造函数。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-SpanInterface-(value: string | Resource): SpanAttribute--><!--Device-SpanInterface-(value: string | Resource): SpanAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | string &#124; [Resource](../arkts-apis/arkts-arkui-resource-t.md) | 是 | 文本内容。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [BaseSpan](arkts-arkui-span-comp-basespan-c.md) | 定义BaseSpan基础类，包含Span的通用属性。 |
| [SpanAttribute](arkts-arkui-span-comp-attribute.md) | 属性继承自[BaseSpan](arkts-arkui-span-comp-basespan-c.md)。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [TextBackgroundStyle](arkts-arkui-span-comp-textbackgroundstyle-i.md) | 定义Span的背景样式。 |
