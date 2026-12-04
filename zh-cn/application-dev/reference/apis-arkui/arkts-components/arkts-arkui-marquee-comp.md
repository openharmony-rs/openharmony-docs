# Marquee

跑马灯组件，用于滚动展示一段单行文本，支持自定义滚动速度、方向、循环次数等。仅当文本内容宽度大于等于跑马灯组件宽度时滚动，否则不滚动。适用于需要在有限空间内展示较长文本的场景，如新闻标题滚动、通知公告、广告轮播等，可以有效节省界面空间并吸引用户注意。

> **说明：** 
> 
> 该组件从API version 8开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
> 
> 为了不影响滚动帧率，建议在滚动类组件中Marquee的个数不超过4个，或者使用
> 
> 对于Marquee组件动态帧率的场景，可以使用[MarqueeDynamicSyncScene](../arkts-apis/arkts-arkui-arkui-uicontext-uicontext-c.md)接口实现。
> 
> 在文本宽度小于跑马灯组件宽度时，使用[属性动画](arkts-arkui-common-comp-commonmethod-c.md)实现滚动。

## 子组件

无

## Marquee

```TypeScript
Marquee(options: MarqueeOptions)
```

创建跑马灯组件。

**起始版本：** 8

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-MarqueeInterface-(options: MarqueeOptions): MarqueeAttribute--><!--Device-MarqueeInterface-(options: MarqueeOptions): MarqueeAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [MarqueeOptions](arkts-arkui-marquee-comp-marqueeoptions-i.md) | 是 | 配置跑马灯组件的参数。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [MarqueeAttribute](arkts-arkui-marquee-comp-attribute.md) | 除支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)外，还支持以下属性： |

### 接口

| 名称 | 说明 |
| --- | --- |
| [MarqueeOptions](arkts-arkui-marquee-comp-marqueeoptions-i.md) | Marquee初始化参数。 |
