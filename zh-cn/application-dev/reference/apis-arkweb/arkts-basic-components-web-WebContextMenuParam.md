# Class (WebContextMenuParam)
<!--Kit: ArkWeb-->
<!--Subsystem: Web-->
<!--Owner: @runlei-->
<!--Designer: @shulssins-->
<!--Tester: @ghiker-->
<!--Adviser: @HelloShuo-->

WebContextMenuParam是ArkWeb组件中用于承载长按页面元素或鼠标右键弹出的上下文菜单信息的参数类，作为`onContextMenuShow`事件回调的数据载体，封装了菜单弹出位置、链接地址、媒体类型、选中文本、编辑状态等关键信息。

自定义Web组件上下文菜单时，使用WebContextMenuParam获取用户长按/右击位置的网页元素详细信息（如链接URL、图片内容、媒体类型、输入框类型、编辑状态等），判断用户操作场景，决定是否拦截默认菜单并构建自定义菜单项。

自定义Web组件长按或右键菜单（如替换默认菜单、根据不同元素类型提供差异化菜单项、预览图片等）时，在`onContextMenuShow`事件回调中使用WebContextMenuParam获取上下文信息。

示例代码参考[onContextMenuShow](./arkts-basic-components-web-events.md#oncontextmenushow9)。

支持使用[@ohos.transfer](../apis-arkts/js-apis-transfer.md)系统对象转换工具进行动静态类型转换。

> **说明：**
>
> - 本模块同时支持ArkTS-Dyn、ArkTS-Sta。
>
> - 该组件从API version 8开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
>
> - 本Class从API version 9开始支持。
>
> - 示例效果请以真机运行为准。

## constructor<sup>9+</sup>

constructor()

WebContextMenuParam的构造函数。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

## x<sup>9+</sup>

ArkTS-Dyn: x(): number

ArkTS-Sta: x(): int

弹出菜单的x坐标，相对于Web组件左上角的水平距离。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**返回值：**

| 类型     | 说明                 |
| ------ | ------------------ |
| ArkTS-Dyn: number<br>ArkTS-Sta: int | 获取成功时返回非负整数，失败时返回-1。<br>单位：px（物理像素）。 |

## y<sup>9+</sup>

ArkTS-Dyn: y(): number

ArkTS-Sta: y(): int

弹出菜单的y坐标，相对于Web组件左上角的垂直距离。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**返回值：**

| 类型     | 说明                 |
| ------ | ------------------ |
| ArkTS-Dyn: number<br>ArkTS-Sta: int | 获取成功时返回非负整数，失败时返回-1。<br>单位：px（物理像素）。 |

## getLinkUrl<sup>9+</sup>

getLinkUrl(): string

获取经过安全检查的URL链接地址，可用于构建自定义菜单时提供"打开链接"、"分享链接"、"复制链接"等操作。

> **说明：**
> 与getUnfilteredLinkUrl()相比，该方法会对URL进行安全检查；与getSourceUrl()相比，该方法获取的是长按位置处的链接URL，而getSourceUrl()获取的是选中元素的src属性URL（如图像、媒体等资源）。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**返回值：**

| 类型     | 说明                        |
| ------ | ------------------------- |
| string | 如果长按位置是链接，返回经过安全检查的URL链接，否则返回空字符串。 |

## getUnfilteredLinkUrl<sup>9+</sup>

getUnfilteredLinkUrl(): string

获取未经安全检查的原始URL链接地址。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**返回值：**

| 类型     | 说明                    |
| ------ | --------------------- |
| string | 如果长按位置是链接，返回原始的URL链接，否则返回空字符串。 |

## getSourceUrl<sup>9+</sup>

getSourceUrl(): string

获取元素的src属性对应的URL链接地址。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**返回值：**

| 类型     | 说明                       |
| ------ | ------------------------ |
| string | 如果选中的元素有src属性，返回src的URL。返回URL的最大上限为2MB，超出上限时返回空字符串。 |

## existsImageContents<sup>9+</sup>

existsImageContents(): boolean

判断当前长按或右键位置是否存在图像内容，用于在自定义菜单中提供"保存图片"等图片相关功能。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**返回值：**

| 类型      | 说明                        |
| ------- | ------------------------- |
| boolean | 长按位置存在图片返回true，否则返回false。 |

## getMediaType<sup>9+</sup>

getMediaType(): ContextMenuMediaType

获取网页元素的媒体类型。

> **说明：**
> 从API version 22开始，[getContextMenuMediaType](#getcontextmenumediatype22)提供更丰富的媒体类型识别能力。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**返回值：**

| 类型                                       | 说明        |
| ---------------------------------------- | --------- |
| [ContextMenuMediaType](./arkts-basic-components-web-e.md#contextmenumediatype9) | 网页元素媒体类型。 |

## getSelectionText<sup>9+</sup>

getSelectionText(): string

获取右键单击已选中文本时的内容，用于在自定义菜单中提供"复制"、"分享"、"翻译"、"搜索"等文本操作功能。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**返回值：**

| 类型     | 说明                   |
| ------ | -------------------- |
| string | 选中文本内容。如果右键单击位置存在选中的文本，返回选中的文本内容；不存在则返回空字符串。 |

## getSourceType<sup>9+</sup>

getSourceType(): ContextMenuSourceType

获取上下文菜单事件的触发来源类型（如鼠标右键、长按操作等），用于根据不同来源调整菜单展示样式或提供差异化的菜单选项。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**返回值：**

| 类型                                       | 说明      |
| ---------------------------------------- | ------- |
| [ContextMenuSourceType](./arkts-basic-components-web-e.md#contextmenusourcetype9) | 菜单事件的触发来源类型，包括鼠标右键、长按等不同的触发方式。 |

## getInputFieldType<sup>9+</sup>

getInputFieldType(): ContextMenuInputFieldType

获取网页元素的输入框类型（如文本框、密码框、搜索框等），用于根据输入框类型提供合适的编辑菜单选项（如文本框提供粘贴、全选，密码框只提供复制或隐藏密码等）。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**返回值：**

| 类型                                       | 说明     |
| ---------------------------------------- | ------ |
| [ContextMenuInputFieldType](./arkts-basic-components-web-e.md#contextmenuinputfieldtype9) | 网页元素输入框的类型，包括文本框、密码框、邮箱框等不同类型，用于识别当前焦点所在的输入元素种类。 |

## isEditable<sup>9+</sup>

isEditable(): boolean

判断网页元素是否可编辑。用于在自定义菜单中动态显示或隐藏编辑相关选项（如可编辑时显示粘贴、剪切、全选，不可编辑时隐藏这些选项）。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**返回值：**

| 类型      | 说明                         |
| ------- | -------------------------- |
| boolean | 网页元素可编辑返回true，否则返回false。 |

## getEditStateFlags<sup>9+</sup>

ArkTS-Dyn: getEditStateFlags(): number

ArkTS-Sta: getEditStateFlags(): int

获取网页元素的可编辑标识，用于精细控制自定义菜单选项的显示逻辑（如根据是否可复制、可粘贴、可撤销等显示对应的菜单项）。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**返回值：**

| 类型     | 说明                                       |
| ------ | ---------------------------------------- |
| ArkTS-Dyn: number<br>ArkTS-Sta: int | 获取网页元素可编辑标识，参照[ContextMenuEditStateFlags](./arkts-basic-components-web-e.md#contextmenueditstateflags9)。 |

## getPreviewWidth<sup>13+</sup>

ArkTS-Dyn: getPreviewWidth(): number

ArkTS-Sta: getPreviewWidth(): int

获取预览图的宽。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 13

**ArkTS-Sta起始版本：** 23

**返回值：**

| 类型     | 说明       |
| ------ | ----------- |
| ArkTS-Dyn: number<br>ArkTS-Sta: int | 预览图的宽。<br>单位：px（物理像素）。 |

## getPreviewHeight<sup>13+</sup>

ArkTS-Dyn: getPreviewHeight(): number

ArkTS-Sta: getPreviewHeight(): int

获取预览图的高。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 13

**ArkTS-Sta起始版本：** 23

**返回值：**

| 类型     | 说明       |
| ------ | ----------  |
| ArkTS-Dyn: number<br>ArkTS-Sta: int | 预览图的高。<br>单位：px（物理像素）。 |

## getContextMenuMediaType<sup>22+</sup>

getContextMenuMediaType(): ContextMenuDataMediaType

在上报上下文菜单事件时，获取用户长按或者右键点击的网页元素类型。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 22

**ArkTS-Sta起始版本：** 23

**返回值：**

| 类型     | 说明       |
| ------ | ----------  |
| [ContextMenuDataMediaType](./arkts-basic-components-web-e.md#contextmenudatamediatype22) | 网页元素的媒体类型，包括图片、视频、音频等不同类型，用于区分用户点击的网页元素种类。 |

## 使用@ohos.transfer进行WebContextMenuParam类型转换

ArkTS-Dyn中使用ArkTS-Sta的WebContextMenuParam对象。

- 在ArkTS-Sta模块中将ArkTS-Sta WebContextMenuParam转换成ArkTS-Dyn WebContextMenuParam，传入到ArkTS-Dyn子模块`library`中。

  ArkTS-Sta示例：

  ```TypeScript
  'use static'
  import { Entry, Column, Component, Web, OnContextMenuShowEvent, $rawfile } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';
  import { transfer } from '@kit.ArkTS';
  import { handleWebContextMenuParamDynamic } from 'library';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: $rawfile('index.html'), controller: this.controller })
          .onContextMenuShow((event: OnContextMenuShowEvent): boolean => {
            console.info('onContextMenuShow invoked');
            try {
                let webContextMenuParamDynamic = transfer.transferDynamic(event.param, "ArkWeb.WebContextMenuParam") as Object;
                handleWebContextMenuParamDynamic(webContextMenuParamDynamic);
            } catch (e: Error) {
                console.error('transferDynamic catch error：-----------' + e.message);
            }
            return false;
          })
      }
    }
  }
  ```
  加载的html文件。
  ```html
  <!-- index.html -->
  <!DOCTYPE html>
  <html lang="en">
  <body>
    <h1>onContextMenuShow</h1>
    <a href="http://www.example.com" style="font-size:27px">链接www.example.com</a>
    // rawfile下放任意一张图片命名为example.png
    <div><img src="example.png"></div>
    <p>选中文字鼠标右键弹出菜单</p>
  </body>
  </html>
  ```

- 创建ArkTS-Dyn子模块`library`，在`library/src/main/ets/components`目录提供接收ArkTS-Dyn WebContextMenuParam的方法。

  ArkTS-Dyn示例：

  ```TypeScript
  // library/src/main/ets/components/MainPage.ets
  export function handleWebContextMenuParamDynamic(param_: any) {
    let param: WebContextMenuParam = param_ as WebContextMenuParam;
    console.info('x: ' + param.x());
    console.info('y: ' + param.y());
    console.info('LinkUrl: ' + param.getLinkUrl());
    console.info('SourceUrl: ' + param.getSourceUrl());
  }
  ```

ArkTS-Sta中使用ArkTS-Dyn的WebContextMenuParam对象。

- 在ArkTS-Dyn模块创建得到ArkTS-Dyn WebContextMenuParam对象，传给ArkTS-Sta子模块`library`中。

  ArkTS-Dyn示例：

  ```TypeScript
  import { webview } from '@kit.ArkWeb';
  import { handleWebContextMenuParamStatic } from 'library';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: $rawfile('index.html'), controller: this.controller })
          .onContextMenuShow((event: OnContextMenuShowEvent): boolean => {
            console.info('onContextMenuShow invoked');
            handleWebContextMenuParamStatic(event.param);
            return false;
          })
      }
    }
  }
  ```
  加载的html文件。
  ```html
  <!-- index.html -->
  <!DOCTYPE html>
  <html lang="en">
  <body>
    <h1>onContextMenuShow</h1>
    <a href="http://www.example.com" style="font-size:27px">链接www.example.com</a>
    // rawfile下放任意一张图片命名为example.png
    <div><img src="example.png"></div>
    <p>选中文字鼠标右键弹出菜单</p>
  </body>
  </html>
  ```

- 创建ArkTS-Sta子模块`library`，在`library/src/main/ets/components`目录提供接收ArkTS-Dyn WebContextMenuParam的方法。

  ArkTS-Sta示例：

  ```TypeScript
  // library/src/main/ets/components/MainPage.ets
  'use static'
  import { WebContextMenuParam } from '@kit.ArkUI';
  import { transfer } from '@kit.ArkTS';

  export function handleWebContextMenuParamStatic(dynObject: Object) {
    try {
        let param: WebContextMenuParam = transfer.transferStatic(dynObject, "ArkWeb.WebContextMenuParam") as WebContextMenuParam;
        console.info('x: ' + param.x());
        console.info('y: ' + param.y());
        console.info('LinkUrl: ' + param.getLinkUrl());
        console.info('SourceUrl: ' + param.getSourceUrl());
    } catch (e: Error) {
        console.error('transferStatic catch error：-----------' + e.message);
    }
  }
  ```

## shouldOfferLinkToText

shouldOfferLinkToText(): boolean

检查当前选中的文本是否可用于生成Text Fragment链接。Text Fragment链接是包含**#:~:text=**片段的URL，用于在打开链接时滚动到并高亮特定文本段落。

建议在[onContextMenuShow](./arkts-basic-components-web-events.md#oncontextmenushow9)事件回调中使用此接口，以决定是否显示“复制指向高亮的链接”菜单项。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Web.Webview.Core

**返回值：**

| 类型      | 说明                                       |
| ------- | ---------------------------------------- |
| boolean | true表示当前选中文本可用于生成Text Fragment链接；false表示不可用。 |

**示例：**
 
示例代码请参考[onContextMenuUpdate](./arkts-basic-components-web-events.md#oncontextmenuupdate)。

## getTextFragmentGeneratedLink

getTextFragmentGeneratedLink(): string

获取指向当前网页高亮文本的Text Fragment链接URL。返回的URL包含符合W3C Text Fragments规范的**#:~:text=**片段。

建议在[onContextMenuShow](./arkts-basic-components-web-events.md#oncontextmenushow9)事件回调中使用此接口。调用此接口前，建议先调用[shouldOfferLinkToText](./arkts-basic-components-web-WebContextMenuParam.md#shouldofferlinktotext)检查当前选中文本是否支持链接生成。若选中文本不支持链接生成，返回空字符串。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Web.Webview.Core

**返回值：**

| 类型     | 说明                                       |
| ------ | ---------------------------------------- |
| string | 返回完整的Text Fragment URL字符串；如果不可用则返回空字符串。 |

**示例：**
 
示例代码请参考[onContextMenuUpdate](./arkts-basic-components-web-events.md#oncontextmenuupdate)。

## isOverTextFragment

isOverTextFragment(): boolean

检查当前网页是否存在Text Fragment高亮。使用此接口判断是否应显示“撤销突出显示”和“重新分享链接”菜单项。
 
建议在[onContextMenuShow](./arkts-basic-components-web-events.md#oncontextmenushow9)事件回调中使用此接口。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Web.Webview.Core

**返回值：**

| 类型      | 说明                                       |
| ------- | ---------------------------------------- |
| boolean | 如果当前页面存在Text Fragment高亮，返回true；否则返回false。 |

**示例：**

Text Fragment相关接口使用示例请参考[onContextMenuUpdate](./arkts-basic-components-web-events.md#oncontextmenuupdate)。