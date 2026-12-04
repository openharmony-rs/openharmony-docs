# Hyperlink

超链接组件，支持文本和图片两种展示形式，在组件宽高范围内点击可实现跳转到指定网页。适用于应用内打开外部网页链接的场景，该组件仅支持与系统浏览器配合使用。

> **说明：** 
> 
> - 该组件从API version 7开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
> 
> - 该组件仅支持与系统浏览器配合使用。

## 需要权限

跳转到目标网页需要使用网络时，需要申请权限ohos.permission.INTERNET。具体申请方式请参考[声明权限](../../../security/AccessToken/declare-permissions.md)。

## 子组件

可以包含Image子组件。

## Hyperlink

```TypeScript
Hyperlink(address: string | Resource, content?: string | Resource)
```

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-HyperlinkInterface-(address: string | Resource, content?: string | Resource): HyperlinkAttribute--><!--Device-HyperlinkInterface-(address: string | Resource, content?: string | Resource): HyperlinkAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| address | string &#124; [Resource](../arkts-apis/arkts-arkui-resource-t.md) | 是 | Hyperlink组件跳转的网页地址。 |
| content | string &#124; [Resource](../arkts-apis/arkts-arkui-resource-t.md) | 否 | Hyperlink组件显示的文本。<br>默认值：''。若不传该参数且组件内无子组件时，默认显示address参数值。<br>**说明：** <br>组件内有子组件时，不显示超链接文本。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [HyperlinkAttribute](arkts-arkui-hyperlink-comp-attribute.md) | 除支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)外，还支持以下属性： |

## 示例

该示例展示了超链接图片和文本跳转的效果。

```TypeScript
@Entry
@Component
struct HyperlinkExample {
  build() {
    Column() {
      Column() {
        Hyperlink('https://example.com/') {
          // $r('app.media.bg')需要替换为开发者所需的图像资源文件。
          Image($r('app.media.bg'))
            .width(200)
            .height(100)
        }
      }

      Column() {
        Hyperlink('https://example.com/', 'Go to the developer website')
        .color(Color.Blue)
      }
    }.width('100%').height('100%').justifyContent(FlexAlign.Center)
  }
}
```
