# 属性
<!--Kit: ArkWeb-->
<!--Subsystem: Web-->
<!--Owner: @hwt00888022; @aohui; @runlei-->
<!--Designer: @dzichou; @yaomingliu; @shulssins-->
<!--Tester: @ghiker-->
<!--Adviser: @HelloShuo-->

通用属性仅支持[aspectRatio](../apis-arkui/arkui-ts/ts-universal-attributes-layout-constraints.md#aspectratio)、[backdropBlur](../apis-arkui/arkui-ts/ts-universal-attributes-background.md#backdropblur)、[backgroundColor](../apis-arkui/arkui-ts/ts-universal-attributes-background.md#backgroundcolor)、[bindContentCover](../apis-arkui/arkui-ts/ts-universal-attributes-modal-transition.md#bindcontentcover)、[bindContextMenu](../apis-arkui/arkui-ts/ts-universal-attributes-menu.md#bindcontextmenu8)、[bindMenu](../apis-arkui/arkui-ts/ts-universal-attributes-menu.md#bindmenu)、[bindSheet](../apis-arkui/arkui-ts/ts-universal-attributes-sheet-transition.md#bindsheet)、[borderColor](../apis-arkui/arkui-ts/ts-universal-attributes-border.md#bordercolor)、[borderRadius](../apis-arkui/arkui-ts/ts-universal-attributes-border.md#borderradius)、[borderStyle](../apis-arkui/arkui-ts/ts-universal-attributes-border.md#borderstyle)、[borderWidth](../apis-arkui/arkui-ts/ts-universal-attributes-border.md#borderwidth)、[clip](../apis-arkui/arkui-ts/ts-universal-attributes-sharp-clipping.md#clip12)、[constraintSize](../apis-arkui/arkui-ts/ts-universal-attributes-size.md#constraintsize)、[defaultFocus](../apis-arkui/arkui-ts/ts-universal-attributes-focus.md#defaultfocus9)、[focusable](../apis-arkui/arkui-ts/ts-universal-attributes-focus.md#focusable)、[tabIndex](../apis-arkui/arkui-ts/ts-universal-attributes-focus.md#tabindex9)、[groupDefaultFocus](../apis-arkui/arkui-ts/ts-universal-attributes-focus.md#groupdefaultfocus9)、[displayPriority](../apis-arkui/arkui-ts/ts-universal-attributes-layout-constraints.md#displaypriority)、[enabled](../apis-arkui/arkui-ts/ts-universal-attributes-enable.md#enabled)、[flexBasis](../apis-arkui/arkui-ts/ts-universal-attributes-flex-layout.md#flexbasis)、[flexShrink](../apis-arkui/arkui-ts/ts-universal-attributes-flex-layout.md#flexshrink)、[layoutWeight](../apis-arkui/arkui-ts/ts-universal-attributes-size.md#layoutweight)、[id](../apis-arkui/arkui-ts/ts-universal-attributes-component-id.md#id)、[gridOffset](../apis-arkui/arkui-ts/ts-universal-attributes-grid.md#属性)、[gridSpan](../apis-arkui/arkui-ts/ts-universal-attributes-grid.md#属性)、[useSizeType](../apis-arkui/arkui-ts/ts-universal-attributes-grid.md#属性)、[height](../apis-arkui/arkui-ts/ts-universal-attributes-size.md#height)、[touchable](../apis-arkui/arkui-ts/ts-universal-attributes-click.md#touchabledeprecated)、[margin](../apis-arkui/arkui-ts/ts-universal-attributes-size.md#margin)、[markAnchor](../apis-arkui/arkui-ts/ts-universal-attributes-location.md#markanchor)、[offset](../apis-arkui/arkui-ts/ts-universal-attributes-location.md#offset)、[width](../apis-arkui/arkui-ts/ts-universal-attributes-size.md#width)、[zIndex](../apis-arkui/arkui-ts/ts-universal-attributes-z-order.md#zindex)、[visibility](../apis-arkui/arkui-ts/ts-universal-attributes-visibility.md#visibility)、[scale](../apis-arkui/arkui-ts/ts-universal-attributes-transformation.md#scale)、[translate](../apis-arkui/arkui-ts/ts-universal-attributes-transformation.md#translate)、[responseRegion](../apis-arkui/arkui-ts/ts-universal-attributes-touch-target.md#responseregion)、[size](../apis-arkui/arkui-ts/ts-universal-attributes-size.md#size)、[opacity](../apis-arkui/arkui-ts/ts-universal-attributes-opacity.md#opacity)、[shadow](../apis-arkui/arkui-ts/ts-universal-attributes-image-effect.md#shadow)、[sharedTransition](../apis-arkui/arkui-ts/ts-transition-animation-shared-elements.md)、[transition](../apis-arkui/arkui-ts/ts-transition-animation-component.md)、[position](../apis-arkui/arkui-ts/ts-universal-attributes-location.md#position)、[direction](../apis-arkui/arkui-ts/ts-universal-attributes-location.md#direction)。

> **说明：**
>
> - 本模块同时支持ArkTS-Dyn、ArkTS-Sta。
>
> - 该组件从API version 8开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
>
> - 示例效果请以真机运行为准。

## 概述
Web组件属性用于在ArkUI声明式语法下以链式调用的方式配置Web组件的网页加载行为、安全策略、运行环境与交互能力，是定制Web组件行为的主要入口。其中通用的样式与布局类属性（如尺寸、边距、背景、可见性等）请参考[尺寸设置](../apis-arkui/arkui-ts/ts-universal-attributes-size.md)，本章仅描述Web组件特有的属性；运行期动态控制类能力（如加载URL、前进后退、注册/反注册JS对象、运行JavaScript、注入CSS等）请配合[WebviewController](./arkts-apis-webview-WebviewController.md)使用。

## domStorageAccess

ArkTS-Dyn: domStorageAccess(domStorageAccess: boolean)

ArkTS-Sta: domStorageAccess(domStorageAccess: boolean | undefined)

设置是否开启文档对象模型存储接口（DOM Storage API）权限，当属性没有显式调用时，默认不开启文档对象模型存储接口（DOM Storage API）权限。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 8

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名              | 类型    | 必填   | 说明                                 |
| ---------------- | ------- | ---- | ------------------------------------ |
| domStorageAccess | ArkTS-Dyn: boolean <br/>ArkTS-Sta: boolean \|  undefined| 是    | 设置是否开启文档对象模型存储接口（DOM Storage API）权限。<br>true表示开启，false表示不开启。<br>ArkTS-Dyn：传入undefined或null时为false。<br>ArkTS-Sta：传入undefined时为false。|

> **说明：**
>
> - 网页中使用到文档对象模型存储接口（DOM Storage API），需将其设置为true，才可正常加载网页。

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .domStorageAccess(true)
      }
    }
  }
  ```

ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Entry, Component, Web, Column } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .domStorageAccess(true)
      }
    }
  }
  ```

## fileAccess

ArkTS-Dyn: fileAccess(fileAccess: boolean)

ArkTS-Sta: fileAccess(fileAccess: boolean | undefined)

设置是否开启应用中文件系统的访问。[$rawfile(filepath/filename)](../../quick-start/resource-categories-and-access.md#资源访问)中的文件不受该属性影响而被限制访问。API version 11及以前，当属性没有显式调用时，默认开启应用中文件系统的访问。API version 12及以后，当属性没有显式调用时，默认不开启应用中文件系统的访问。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 8

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名        | 类型    | 必填   | 说明                   |
| ---------- | ------- | ---- | ---------------------- |
| fileAccess | ArkTS-Dyn: boolean <br/>ArkTS-Sta: boolean \|  undefined| 是    | 设置是否开启应用中文件系统的访问。<br>true表示开启，false表示不开启。<br>同时，当fileAccess为false的时候，仅只读资源目录`/data/storage/el1/bundle/entry/resources/resfile`里面的资源依然可以通过file协议访问，不受fileAccess管控。<br>ArkTS-Dyn：API version 11及以前，传入undefined或null时为true，API version 12及以后传入undefined或null时为false。<br>ArkTS-Sta：传入undefined时为false|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .fileAccess(true)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Entry, Component, Web, Column } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .fileAccess(true)
      }
    }
  }
  ```

## imageAccess

ArkTS-Dyn: imageAccess(imageAccess: boolean)

ArkTS-Sta: imageAccess(imageAccess: boolean | undefined)

设置是否允许自动加载图片资源。当属性没有显式调用时，默认允许。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 8

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名         | 类型    | 必填   | 说明            |
| ----------- | ------- | ---- | --------------- |
| imageAccess | ArkTS-Dyn: boolean<br/>ArkTS-Sta: boolean \|  undefined | 是    | 设置是否允许自动加载图片资源。<br>true 表示允许，false 表示不允许。<br>传入 undefined 或 null 时为 false。 |

**示例：**

ArkTS-Dyn示例：

  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .imageAccess(true)
      }
    }
  }
  ```

ArkTS-Sta示例：

  ```ts
  // xxx.ets
  'use static'
  import { Web, Column, Component, Entry } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .imageAccess(true)
      }
    }
  }
  ```

## javaScriptProxy

ArkTS-Dyn: javaScriptProxy(javaScriptProxy: JavaScriptProxy)

ArkTS-Sta: javaScriptProxy(javaScriptProxy: JavaScriptProxy | undefined)

将javaScriptProxy中的ArkTS对象注册到Web组件中，该对象将使用JavaScriptProxy中指定的名称注册到网页的所有框架中，包括所有iframe，这使得JavaScript可以调用javaScriptProxy中ArkTS对象的方法。

> **说明：**
>
> javaScriptProxy接口需要和[deleteJavaScriptRegister<sup>9+</sup>](./arkts-apis-webview-WebviewController.md#deletejavascriptregister)接口配合使用，防止内存泄漏。
> javaScriptProxy对象的所有参数不支持更新。
> 注册javaScriptProxy对象时，同步与异步列表请至少选择一项不为空，可同时注册两类方法。
> 此接口只支持注册一个对象，若需要注册多个对象请使用[registerJavaScriptProxy<sup>9+</sup>](./arkts-apis-webview-WebviewController.md#registerjavascriptproxy)。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 8

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名        | 类型                                     | 必填   | 说明                                     |
| ---------- | ---------------------------------------- | ---- |---------------------------------------- |
| javaScriptProxy     | ArkTS-Dyn: [JavaScriptProxy](./arkts-basic-components-web-i.md#javascriptproxy12)  <br/>ArkTS-Sta: [JavaScriptProxy](./arkts-basic-components-web-i.md#javascriptproxy12) \| undefined| 是    |  参与注册的对象。只能声明方法，不能声明属性。 <br>ArkTS-Dyn：传入undefined或null时不将javaScriptProxy中的ArkTS对象注册到Web组件中。 <br>ArkTS-Sta：传入undefined时不将javaScriptProxy中的ArkTS对象注册到Web组件中。|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';
  import { BusinessError } from '@kit.BasicServicesKit';

  class TestObj {
    constructor() {
    }

    test(data1: string, data2: string, data3: string): string {
      console.info("data1:" + data1);
      console.info("data2:" + data2);
      console.info("data3:" + data3);
      return "AceString";
    }

    asyncTest(data: string): void {
      console.info("async data:" + data);
    }

    toString(): void {
      console.info('toString' + "interface instead.");
    }
  }

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    testObj = new TestObj();
    build() {
      Column() {
        Button('deleteJavaScriptRegister')
          .onClick(() => {
            try {
              this.controller.deleteJavaScriptRegister("objName");
            } catch (error) {
              console.error(`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}`);
            }
          })
        Web({ src: 'www.example.com', controller: this.controller })
          .javaScriptAccess(true)
          .javaScriptProxy({
            object: this.testObj,
            name: "objName",
            methodList: ["test", "toString"],
            asyncMethodList: ["asyncTest"],
            controller: this.controller,
        })
      }
    }
  }
  ```

ArkTS-Sta示例：
```ts
'use static'
import { Entry, Text, Column, Component, Button, Web, JavaScriptProxy, WebKeyboardAvoidMode, State } from '@kit.ArkUI';
import { webview } from '@kit.ArkWeb';
import { BusinessError } from '@kit.BasicServicesKit';

class TestObj {
  constructor() {
  }

  test(data1: string, data2: string, data3: string): string {
    console.info("data1:" + data1);
    console.info("data2:" + data2);
    console.info("data3:" + data3);
    return "AceString";
  }

  asyncTest(data: string): void {
    console.info("async data:" + data);
  }

  testString(): void {
    console.info('toString' + "interface instead.");
  }
}

@Entry
@Component
struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);
  @State testObj: TestObj = new TestObj();
  build() {
    Column() {
      Button('deleteJavaScriptRegister')
        .onClick(() => {
          try {
            this.controller.deleteJavaScriptRegister("objName");
          } catch (error) {
            console.error(`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}`);
          }
        })
      Web({ src: 'www.example.com', controller: this.controller })
        .javaScriptAccess(true)
        .javaScriptProxy({
          jsObject: this.testObj,
          name: "objName",
          methodList: ["test", "testString"],
          asyncMethodList: ["asyncTest"],
          controller: this.controller,
        } as JavaScriptProxy)
    }
  }
}
```

## javaScriptAccess

ArkTS-Dyn: javaScriptAccess(javaScriptAccess: boolean)

ArkTS-Sta: javaScriptAccess(javaScriptAccess: boolean | undefined)

设置是否允许执行JavaScript脚本。当属性没有显式调用时，默认允许。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 8

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名              | 类型    | 必填   | 说明                |
| ---------------- | ------- | ---- | ------------------- |
| javaScriptAccess | ArkTS-Dyn: boolean<br/>ArkTS-Sta: boolean \|  undefined | 是    | 是否允许执行JavaScript脚本。<br>true表示允许，false表示不允许。<br>ArkTS-Dyn：传入undefined或null时为false。<br>ArkTS-Sta：传入undefined时为false。|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .javaScriptAccess(true)
      }
    }
  }
  ```

ArkTS-Sta示例：
```ts
  // xxx.ets
  'use static'
  import { webview } from '@kit.ArkWeb';
  import { Entry, Column, Component, Web } from '@kit.ArkUI';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);
    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .javaScriptAccess(true)
      }
    }
  }
```

## overScrollMode<sup>11+</sup>

ArkTS-Dyn: overScrollMode(mode: OverScrollMode)

ArkTS-Sta: overScrollMode(mode: OverScrollMode | undefined)

设置Web过滚动模式。开启时，用户在Web根页面滑动到边缘时，Web会通过弹性动画弹回界面，根页面上的内部页面不会触发回弹。该属性没有显式调用时，默认关闭。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 11

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名  | 类型                                    | 必填   | 说明               |
| ---- | --------------------------------------- | ---- | ------------------ |
| mode | ArkTS-Dyn: [OverScrollMode](./arkts-basic-components-web-e.md#overscrollmode11) <br/>ArkTS-Sta: [OverScrollMode](./arkts-basic-components-web-e.md#overscrollmode11) \|  undefined| 是    | 设置Web的过滚动模式为关闭或开启。<br>ArkTS-Dyn：传入undefined或null时为OverScrollMode.NEVER。<br>ArkTS-Sta：传入undefined时为OverScrollMode.NEVER。|

**示例：**

ArkTS-Dyn示例：

  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State mode: OverScrollMode = OverScrollMode.ALWAYS;
    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .overScrollMode(this.mode)
      }
    }
  }
  ```

ArkTS-Sta示例：

  ```ts
  // xxx.ets
  'use static'
  import { Web, Column, Component, Entry, State, OverScrollMode } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);
    @State mode: OverScrollMode = OverScrollMode.ALWAYS;

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .overScrollMode(this.mode)
      }
    }
  }
  ```

## mixedMode

ArkTS-Dyn: mixedMode(mixedMode: MixedMode)

ArkTS-Sta: mixedMode(mixedMode: MixedMode | undefined)

设定当安全源尝试从非安全源加载资源时的行为。当属性没有显式调用时，默认值为MixedMode.None，即禁止安全源从非安全源加载内容。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 8

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名       | 类型                        | 必填   | 说明      |
| --------- | --------------------------- | ---- | --------- |
| mixedMode |ArkTS-Dyn: [MixedMode](./arkts-basic-components-web-e.md#mixedmode)<br/>ArkTS-Sta: [MixedMode](./arkts-basic-components-web-e.md#mixedmode) \|  undefined| 是    | 要设置的混合内容模式。<br>ArkTS-Dyn：传入undefined或null时为MixedMode.All。<br>ArkTS-Sta：传入undefined时为MixedMode.All。|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State mode: MixedMode = MixedMode.All;
    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .mixedMode(this.mode)
      }
    }
  }
  ```

ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { webview } from '@kit.ArkWeb';
  import { Entry, Column, Component, Web, State, MixedMode } from '@kit.ArkUI';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);
    @State mode: MixedMode = MixedMode.ALL;
    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .mixedMode(this.mode)
      }
    }
  }
  ```

## onlineImageAccess

ArkTS-Dyn: onlineImageAccess(onlineImageAccess: boolean)

ArkTS-Sta: onlineImageAccess(onlineImageAccess: boolean | undefined)

设置是否允许从网络加载图片资源（通过 HTTP 和 HTTPS 访问的资源）。当属性没有显式调用时，默认允许。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 8

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名               | 类型    | 必填   | 说明             |
| ----------------- | ------- | ---- | ---------------- |
| onlineImageAccess | ArkTS-Dyn: boolean<br/>ArkTS-Sta: boolean \|  undefined | 是    | 设置是否允许从网络加载图片资源。<br>true 表示允许，false 表示不允许。<br>ArkTS-Dyn：传入 undefined 或 null 时为 false。<br>ArkTS-Sta：传入 undefined 时为 false。 |

**示例：**

ArkTS-Dyn示例：

  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .onlineImageAccess(true)
      }
    }
  }
  ```

ArkTS-Sta示例：

  ```ts
  // xxx.ets
  'use static'
  import { Web, Column, Component, Entry } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: ('www.example.com'), controller: this.controller })
          .onlineImageAccess(true)
      }
    }
  }
  ```

## zoomAccess

ArkTS-Dyn: zoomAccess(zoomAccess: boolean)

ArkTS-Sta: zoomAccess(zoomAccess: boolean | undefined)

设置是否支持手势进行缩放。该属性没有显式调用时，默认支持。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 8

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名        | 类型    | 必填   | 说明          |
| ---------- | ------- | ---- | ------------- |
| zoomAccess | ArkTS-Dyn: boolean <br/>ArkTS-Sta: boolean \|  undefined| 是    | 设置是否支持手势进行缩放。<br>true表示支持，false表示不支持。<br>ArkTS-Dyn：传入undefined或null时为false。<br>ArkTS-Sta：传入undefined时为false。|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .zoomAccess(true)
      }
    }
  }
  ```

ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Web, Column, Component, Entry } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .zoomAccess(true)
      }
    }
  }
  ```


## overviewModeAccess

ArkTS-Dyn: overviewModeAccess(overviewModeAccess: boolean)

ArkTS-Sta: overviewModeAccess(overviewModeAccess: boolean | undefined)

设置是否使用概览模式加载网页，即缩小内容以适应屏幕宽度。当属性没有显式调用时，默认允许使用概览模式加载网页。

**系统能力：** SystemCapability.Web.Webview.Core

**设备行为差异：** 该接口在PC/2in1设备中无效果，在其他设备中可正常调用。

**ArkTS-Dyn起始版本：** 8

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名                | 类型    | 必填   | 说明            |
| ------------------ | ------- | ---- | --------------- |
| overviewModeAccess | ArkTS-Dyn: boolean <br/>ArkTS-Sta: boolean \|  undefined| 是    | 设置是否使用概览模式加载网页。<br>true表示使用，false表示不使用。<br>ArkTS-Dyn：传入undefined或null时为false。<br>ArkTS-Sta：传入undefined时为false。|

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .overviewModeAccess(true)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { $rawfile, Entry, Component, Web, Column } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);

  build() {
    Column() {
      Web({ src: 'www.example.com', controller: this.controller })
        .overviewModeAccess(true)
      }
    }
  }
  ```

## databaseAccess

ArkTS-Dyn: databaseAccess(databaseAccess: boolean)

ArkTS-Sta: databaseAccess(databaseAccess: boolean | undefined)

设置Web SQL数据库存储API权限，若未显式调用，此权限默认关闭。

> **说明：**
>
> - 本接口在ArkWeb内核升级到M132版本后因内核废弃Web SQL，对Web SQL数据库的控制失效。ArkWeb内核版本参考ArkWeb简介[约束与限制](../../web/web-component-overview.md#约束与限制)。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 8

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名            | 类型    | 必填   | 说明              |
| -------------- | ------- | ---- | ----------------- |
| databaseAccess | ArkTS-Dyn: boolean <br/>ArkTS-Sta: boolean \|  undefined| 是    | 设置是否开启Web SQL数据库存储API权限。<br>true表示开启，false表示关闭。<br>ArkTS-Dyn：传入undefined或null时为false。<br>ArkTS-Sta：传入undefined时为false。|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .databaseAccess(true)
      }
    }
  }
  ```

ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Entry, Column, Component, Web } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .databaseAccess(true)
      }
    }
  }
  ```

## geolocationAccess

ArkTS-Dyn: geolocationAccess(geolocationAccess: boolean)

ArkTS-Sta: geolocationAccess(geolocationAccess: boolean | undefined)

设置是否开启获取地理位置权限。当属性没有显式调用时，默认开启。具体使用方式参考[管理位置权限](../../web/web-geolocation-permission.md)。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 8

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名               | 类型    | 必填   | 说明            |
| ----------------- | ------- | ---- | --------------- |
| geolocationAccess | ArkTS-Dyn: boolean<br/>ArkTS-Sta: boolean \|  undefined| 是    | 设置是否开启获取地理位置权限。<br>true表示开启，false表示不开启。<br>ArkTS-Dyn：传入undefined或null时为false。<br>ArkTS-Sta：传入undefined时为false。 |

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .geolocationAccess(true)
      }
    }
  }
  ```
ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Entry, Column, Component, Web } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .geolocationAccess(true)
      }
    }
  }
  ```

## mediaPlayGestureAccess<sup>9+</sup>

ArkTS-Dyn: mediaPlayGestureAccess(access: boolean)

ArkTS-Sta: mediaPlayGestureAccess(access: boolean | undefined)

设置有声视频的自动播放是否需要用户手动点击，静音视频播放不受该接口管控。当该属性未显式设置时，默认需要用户手动点击。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名    | 类型    | 必填   | 说明                |
| ------ | ------- | ---- | ------------------- |
| access | ArkTS-Dyn: boolean<br/>ArkTS-Sta: boolean \|  undefined| 是    | 设置有声视频的自动播放是否需要用户手动点击。<br>true表示需要用户手动点击，false表示不需要，能自动播放。<br>ArkTS-Dyn：传入 undefined 或 null 时为 false。<br>ArkTS-Sta：传入 undefined 时为 false。|

**示例：**

ArkTS-Dyn示例：

  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State access: boolean = true;

    build() {
      Column() {
        Web({ src: $rawfile('index.html'), controller: this.controller })
          .mediaPlayGestureAccess(this.access)
      }
    }
  }
  ```


ArkTS-Sta示例：

  ```ts
  // xxx.ets
  'use static'
  import { $rawfile, Web, Column, Component, Entry } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: $rawfile('index.html'), controller: this.controller })
          .mediaPlayGestureAccess(true)
      }
    }
  }
  ```

加载的html文件。
  ```html
  <!--index.html-->
  <!DOCTYPE html>
  <html>
  <head>
      <title>视频播放页面</title>
  </head>
  <body>
  <h1>视频播放</h1>
  <video id="testVideo" controls autoplay>
      // 需要在video标签中配置autoplay属性，允许视频自动播放
      // 在resources的rawfile目录放置任意一个mp4媒体文件，并将其命名为example.mp4
      <source src="example.mp4" type="video/mp4">
  </video>
  </body>
  </html>
  ```

## multiWindowAccess<sup>9+</sup>

ArkTS-Dyn: multiWindowAccess(multiWindow: boolean)

ArkTS-Sta: multiWindowAccess(multiWindow: boolean | undefined)

设置是否开启多窗口权限。当属性没有显式调用时，默认不开启。

使能多窗口权限时，需要实现onWindowNew事件，示例代码参考[onWindowNew](./arkts-basic-components-web-events.md#onwindownew9)。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名         | 类型    | 必填   | 说明         |
| ----------- | ------- | ---- | ------------ |
| multiWindow | ArkTS-Dyn: boolean <br/>ArkTS-Sta: boolean \|  undefined| 是    | 设置是否开启多窗口权限。<br>true表示开启，false表示不开启。 |

## horizontalScrollBarAccess<sup>9+</sup>

ArkTS-Dyn: horizontalScrollBarAccess(horizontalScrollBar: boolean)

ArkTS-Sta: horizontalScrollBarAccess(horizontalScrollBar: boolean | undefined)

设置是否显示横向滚动条，包括系统默认滚动条和用户自定义滚动条。该属性没有显式调用时，默认显示。

> **说明：**
>
> - 通过[@State](../../ui/state-management/arkts-state.md)变量控制横向滚动条的隐藏/显示后，需要调用[controller.refresh()](./arkts-apis-webview-WebviewController.md#refresh)生效。
> - 通过[@State](../../ui/state-management/arkts-state.md)变量频繁动态改变时，建议切换开关变量和Web组件一一对应。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名                 | 类型    | 必填   | 说明         |
| ------------------- | ------- | ---- | ------------ |
| horizontalScrollBar | ArkTS-Dyn: boolean <br/>ArkTS-Sta: boolean \|  undefined| 是    | 设置是否显示横向滚动条。<br>true表示显示，false表示不显示。<br>ArkTS-Dyn：传入undefined或null时为false。<br>ArkTS-Sta：传入undefined时为false。|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';
  import { BusinessError } from '@kit.BasicServicesKit';
  
  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State isShow: boolean = true;
    @State btnMsg: string = '隐藏滚动条';
  
    build() {
      Column() {
        // 通过@State变量改变横向滚动条的隐藏/显示后，需调用this.controller.refresh()后生效
        Button('refresh')
          .onClick(() => {
            if (this.isShow) {
              this.isShow = false;
              this.btnMsg = '显示滚动条';
            } else {
              this.isShow = true;
              this.btnMsg = '隐藏滚动条';
            }
            try {
              this.controller.refresh();
            } catch (error) {
              console.error(`Failed to refresh Web. Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
            }
          }).height('10%').width('40%')
        Web({ src: $rawfile('index.html'), controller: this.controller }).height('90%')
          .horizontalScrollBarAccess(this.isShow)
      }
    }
  }
  ```

ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { $rawfile, Web, Column, Component, Entry, State, Button } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';
  import { BusinessError } from '@kit.BasicServicesKit';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);
    @State isShow: boolean = true;
    @State btnMsg: string = '隐藏滚动条';

    build() {
      Column() {
        // 通过@State变量改变横向滚动条的隐藏/显示后，需调用this.controller.refresh()后生效。
        Button('refresh')
          .onClick(() => {
            if (this.isShow) {
              this.isShow = false;
              this.btnMsg = '隐藏滚动条';
            } else {
              this.isShow = true;
              this.btnMsg = '显示滚动条';
            }
            try {
              this.controller.refresh();
            } catch (error) {
              console.error(`Failed to refresh Web. Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
            }
          }).height('10%').width('40%')
        Web({ src: $rawfile('index.html'), controller: this.controller }).height('90%')
          .horizontalScrollBarAccess(this.isShow)
      }
    }
  }
  ```

  加载的html文件。
  ```html
  <!--index.html-->
  <!DOCTYPE html>
  <html>
  <head>
      <meta name="viewport" id="viewport" content="width=device-width,initial-scale=1.0">
      <title>Demo</title>
      <style>
          body {
            width:3000px;
            height:6000px;
            padding-right:170px;
            padding-left:170px;
            border:5px solid blueviolet;
          }
      </style>
  </head>
  <body>
  Scroll Test
  </body>
  </html>
  ```

## verticalScrollBarAccess<sup>9+</sup>

ArkTS-Dyn: verticalScrollBarAccess(verticalScrollBar: boolean)

ArkTS-Sta: verticalScrollBarAccess(verticalScrollBar: boolean | undefined)

设置是否显示纵向滚动条，包括系统默认滚动条和用户自定义滚动条。该属性没有显式调用时，默认显示。

> **说明：**
>
> - 通过@State变量控制纵向滚动条的隐藏/显示后，需要调用controller.refresh()生效。
> - 通过@State变量频繁动态改变时，建议切换开关变量和Web组件一一对应。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名               | 类型    | 必填   | 说明         |
| ----------------- | ------- | ---- | ------------ |
| verticalScrollBar | ArkTS-Dyn: boolean <br/>ArkTS-Sta: boolean \|  undefined| 是    | 设置是否显示纵向滚动条。<br>true表示显示，false表示不显示。<br>ArkTS-Dyn：传入undefined或null时为false。<br>ArkTS-Sta：传入undefined时为false。|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';
  import { BusinessError } from '@kit.BasicServicesKit';
  
  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State isShow: boolean = true;
    @State btnMsg: string = '隐藏滚动条';
  
    build() {
      Column() {
        // 通过@State变量改变纵向滚动条的隐藏/显示后，需调用this.controller.refresh()后生效
        Button(this.btnMsg)
          .onClick(() => {
            if (this.isShow) {
              this.isShow = false;
              this.btnMsg = '显示滚动条';
            } else {
              this.isShow = true;
              this.btnMsg = '隐藏滚动条';
            }
            try {
              this.controller.refresh();
            } catch (error) {
              console.error(`Failed to refresh Web. Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
            }
          }).height('10%').width('40%')
        Web({ src: $rawfile('index.html'), controller: this.controller }).height('90%')
          .verticalScrollBarAccess(this.isShow)
      }
    }
  }
  ```


ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { $rawfile, Web, Column, Component, Entry, State, Button } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';
  import { BusinessError } from '@kit.BasicServicesKit';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);
    @State isShow: boolean = true;
    @State btnMsg: string = '隐藏滚动条';

    build() {
      Column() {
        // 通过@State变量改变纵向滚动条的隐藏/显示后，需调用this.controller.refresh()后生效。
        Button(this.btnMsg)
          .onClick((): void => {
            if (this.isShow) {
              this.isShow = false;
              this.btnMsg = '隐藏滚动条';
            } else {
              this.isShow = true;
              this.btnMsg = '显示滚动条';
            }
            try {
              this.controller.refresh();
            } catch (error) {
              console.error(`Failed to refresh Web. Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
            }
          }).height('10%').width('40%')
        Web({ src: $rawfile('index.html'), controller: this.controller }).height('90%')
          .verticalScrollBarAccess(this.isShow)
      }
    }
  }
  ```

  加载的html文件。
  ```html
  <!--index.html-->
  <!DOCTYPE html>
  <html>
  <head>
      <meta name="viewport" id="viewport" content="width=device-width,initial-scale=1.0">
      <title>Demo</title>
      <style>
          body {
            width:3000px;
            height:6000px;
            padding-right:170px;
            padding-left:170px;
            border:5px solid blueviolet;
          }
      </style>
  </head>
  <body>
  Scroll Test
  </body>
  </html>
  ```

## caretColor

ArkTS-Dyn: caretColor(value: ResourceColor)

ArkTS-Sta: caretColor(value: ResourceColor | undefined)

设置Web组件网页文本输入光标及文本选择手柄的颜色。

> **说明：**
>
> - 未设置此属性或重置后，输入光标使用网页CSS `caret-color`的结果；CSS为`auto`或未设置时，使用内核默认光标颜色（当前为`#0A59F7`）。选择手柄使用当前主题颜色。
> - 非零API颜色的优先级高于网页CSS `caret-color`，包括CSS显式颜色和`transparent`。
> - 解析后的精确颜色值`0x00000000`用于重置API颜色覆盖，恢复CSS及主题的默认行为。可使用字符串`#00000000`重置；ArkTS-Dyn传入`undefined`或`null`、ArkTS-Sta传入`undefined`时也会重置该属性。数值`0`会按颜色解析规则补全透明度，不能用于此重置操作。
> - 本属性影响输入光标、选择手柄的外圈及连接线，不改变手柄内圈或文字选区背景。
> - 应用需自行配置适合深色和浅色模式的颜色，例如提供对应主题的颜色资源，或监听模式变化后重新设置颜色。本属性不自动选择适配颜色或保证对比度。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Web.Webview.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| value | ArkTS-Dyn: [ResourceColor](../apis-arkui/arkui-ts/ts-types.md#resourcecolor)<br>ArkTS-Sta: [ResourceColor](../apis-arkui/arkui-ts/ts-types.md#resourcecolor) \| undefined | 是 | 网页文本输入光标及选择手柄的颜色。非零颜色覆盖网页CSS光标色；字符串`#00000000`重置颜色覆盖。<br>ArkTS-Dyn：传入undefined或null时重置。<br>ArkTS-Sta：传入undefined时重置。 |

**示例：**

点击按钮设置颜色后，点击网页输入框观察光标，或长按选择文字观察手柄。点击重置按钮后，输入光标恢复网页CSS指定的蓝色，选择手柄恢复当前主题颜色。动态示例使用透明颜色字符串重置，静态示例使用undefined重置。

ArkTS-Dyn示例：


```ts
import { webview } from '@kit.ArkWeb';

@Entry
@Component
struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController();
  @State caretColorValue: ResourceColor = '#FFFF0000';

  build() {
    Column() {
      Row() {
        Button('红色')
          .onClick(() => {
            this.caretColorValue = '#FFFF0000';
          })
        Button('绿色')
          .onClick(() => {
            this.caretColorValue = '#FF00FF00';
          })
        Button('重置')
          .onClick(() => {
            this.caretColorValue = '#00000000';
          })
      }
      Web({ src: $rawfile('caret_color_zh.html'), controller: this.controller })
        .caretColor(this.caretColorValue)
        .width('100%')
        .layoutWeight(1)
    }.width('100%').height('100%')
  }
}
```

ArkTS-Sta示例：


```ts
'use static'

import { $rawfile, Button, Column, Component, Entry, ResourceColor, Row, State, Web } from '@kit.ArkUI';
import { webview } from '@kit.ArkWeb';

@Entry
@Component
struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);
  @State caretColorValue: ResourceColor | undefined = '#FFFF0000';

  build() {
    Column() {
      Row() {
        Button('红色')
          .onClick(() => {
            this.caretColorValue = '#FFFF0000';
          })
        Button('绿色')
          .onClick(() => {
            this.caretColorValue = '#FF00FF00';
          })
        Button('重置')
          .onClick(() => {
            this.caretColorValue = undefined;
          })
      }
      Web({ src: $rawfile('caret_color_zh.html'), controller: this.controller })
        .caretColor(this.caretColorValue)
        .width('100%')
        .layoutWeight(1)
    }.width('100%').height('100%')
  }
}
```

加载的HTML文件位于`entry/src/main/resources/rawfile/caret_color_zh.html`。


```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    input {
      width: 90%;
      font-size: 24px;
      caret-color: blue;
    }
  </style>
</head>
<body>
  <input value="点击输入文字，或长按选择这些文字">
</body>
</html>
```

## cacheMode

ArkTS-Dyn: cacheMode(cacheMode: CacheMode)

ArkTS-Sta: cacheMode(cacheMode: CacheMode | undefined)

设置缓存模式。当属性没有显式调用时，默认为`CacheMode.Default`。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 8

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名       | 类型                        | 必填   | 说明      |
| --------- | --------------------------- | ---- | --------- |
| cacheMode | ArkTS-Dyn: [CacheMode](./arkts-basic-components-web-e.md#cachemode)<br/>ArkTS-Sta: [CacheMode](./arkts-basic-components-web-e.md#cachemode) \|  undefined | 是    | 要设置的缓存模式。<br>ArkTS-Dyn：传入undefined或null时为CacheMode.Default。<br>ArkTS-Sta：传入undefined时为CacheMode.Default。|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State mode: CacheMode = CacheMode.None;

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .cacheMode(this.mode)
      }
    }
  }
  ```

ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { webview } from '@kit.ArkWeb';
  import { Entry, Column, Component, Web, State, CacheMode } from '@kit.ArkUI';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);
    @State mode: CacheMode = CacheMode.NONE;

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .cacheMode(this.mode)
      }
    }
  }
  ```

## copyOptions<sup>11+</sup>

ArkTS-Dyn: copyOptions(value: CopyOptions)

ArkTS-Sta: copyOptions(value: CopyOptions | undefined)

设置剪贴板复制范围选项。该属性没有显式调用时，默认支持复制后在当前设备所有应用内粘贴。

> **说明：**
>
> 当设置为CopyOptions.None时，[dataDetectorConfig](#datadetectorconfig20)中的enablePreviewMenu配置项无效。当[enableDataDetector](#enabledatadetector20)设置为true且此属性设置为CopyOptions.LocalDevice时，AI菜单功能将被激活。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 11

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名       | 类型                        | 必填   | 说明      |
| --------- | --------------------------- | ---- | --------- |
| value | ArkTS-Dyn: [CopyOptions](../apis-arkui/arkui-ts/ts-appendix-enums.md#copyoptions9)<br/>ArkTS-Sta: [CopyOptions](../apis-arkui/arkui-ts/ts-appendix-enums.md#copyoptions9) \|  undefined| 是    | 要设置的剪贴板复制范围选项。<br>ArkTS-Dyn：传入undefined或null时为CopyOptions.None。<br>ArkTS-Sta：传入undefined时为CopyOptions.None。|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .copyOptions(CopyOptions.None)
      }
    }
  }
  ```

ArkTS-Sta示例：
```ts
  // xxx.ets
  'use static'
  import { Web, Column, Component, Entry, CopyOptions } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .copyOptions(CopyOptions.None)
      }
    }
  }
```

## textZoomRatio<sup>9+</sup>

ArkTS-Dyn: textZoomRatio(textZoomRatio: number)

ArkTS-Sta: textZoomRatio(textZoomRatio: int | undefined)

设置页面的文本缩放百分比。当属性没有显式调用时，默认缩放百分比为100%。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名           | 类型   | 必填   | 说明                             |
| ------------- | ------ | ---- | -------------------------------- |
| textZoomRatio | ArkTS-Dyn: number <br> ArkTS-Sta: int \|  undefined| 是    | 要设置的页面的文本缩放百分比，100表示原始大小，大于100表示放大，小于100表示缩小。<br>取值为整数，范围为(0, 2147483647]。|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State ratio: number = 150;

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .textZoomRatio(this.ratio)
      }
    }
  }
  ```

ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Web, Column, Component, Entry, State } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);
    @State ratio: int = 150;

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .textZoomRatio(this.ratio)
      }
    }
  }
  ```

## initialScale<sup>9+</sup>

ArkTS-Dyn: initialScale(percent: number)

ArkTS-Sta: initialScale(percent: double | undefined)

设置整体页面的缩放百分比。该属性没有显式调用时，默认为100。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名     | 类型   | 必填   | 说明                          |
| ------- | ------ | ---- | ----------------------------- |
| percent | ArkTS-Dyn: number<br>ArkTS-Sta: double \|  undefined| 是    | 要设置的整体页面的缩放百分比。<br>取值范围：(0, 1000]。<br>ArkTS-Dyn：传入undefined或null时属性设置不生效。<br>ArkTS-Sta：传入undefined时属性设置不生效。|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State percent: number = 100;

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .initialScale(this.percent)
      }
    }
  }
  ```
ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'

  import { Web, Column, Component, Entry, State } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);
    @State percent: double = 100;

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .initialScale(this.percent)
      }
    }
  }
  ```

## blockNetwork<sup>9+</sup>

ArkTS-Dyn: blockNetwork(block: boolean)

ArkTS-Sta: blockNetwork(block: boolean | undefined)

设置Web组件是否阻止从网络加载资源。当属性没有显式调用时，默认允许从网络加载资源。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23
**参数：**

| 参数名   | 类型    | 必填   | 说明                |
| ----- | ------- | ---- | ------------------- |
| block | ArkTS-Dyn: boolean<br/>ArkTS-Sta: boolean \|  undefined | 是    | 设置Web组件是否允许从网络加载资源。<br>true表示不允许从网络加载资源，false表示允许从网络加载资源。<br>ArkTS-Dyn：传入undefined或null时为false。<br>ArkTS-Sta：传入undefined时为false。|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State block: boolean = true;

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .blockNetwork(this.block)
      }
    }
  }
  ```

ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { webview } from '@kit.ArkWeb';
  import { Entry, Column, Component, Web, State } from '@kit.ArkUI';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);
    @State block: boolean = true;

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .blockNetwork(this.block)
      }
    }
  }
  ```

## defaultFixedFontSize<sup>9+</sup>

ArkTS-Dyn: defaultFixedFontSize(size: number)

ArkTS-Sta: defaultFixedFontSize(size: int | undefined)

设置网页的默认等宽字体大小。对于html前端使用monospace字体且未指定font-size样式的元素，将按此值渲染字体大小。

当属性没有显式调用时，默认等宽字体大小为13。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名  | 类型   | 必填   | 说明                                     |
| ---- | ------ | ---- | ---------------------------------------- |
| size | ArkTS-Dyn: number<br>ArkTS-Sta: int \|  undefined| 是    | 设置网页的默认等宽字体大小，单位px。<br>输入值的范围为[-2^31, 2^31-1]，实际渲染时超过72px的值按照72px进行渲染，低于1px的值按照1px进行渲染。<br>ArkTS-Dyn：传入null或undefined时为13。 <br>ArkTS-Sta：传入undefined时为13。|

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State fontSize: number = 16;

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .defaultFixedFontSize(this.fontSize)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Entry, Component, Web, Column, State } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);
  @State fontSize: Int = 16;

  build() {
    Column() {
      Web({ src: 'www.example.com', controller: this.controller })
        .defaultFixedFontSize(this.fontSize)
      }
    }
  }
  ```

## defaultFontSize<sup>9+</sup>

ArkTS-Dyn: defaultFontSize(size: number)

ArkTS-Sta: defaultFontSize(size: int | undefined)

设置网页的默认字体大小。对于html前端使用非monospace字体且未指定font-size样式的元素，将按此值渲染字体大小。

当属性没有显式调用时，网页的默认字体大小为16。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名  | 类型   | 必填   | 说明                                     |
| ---- | ------ | ---- | ---------------------------------------- |
| size | ArkTS-Dyn: number<br>ArkTS-Sta: int \|  undefined| 是    | 设置网页的默认字体大小，单位px。<br>输入值的范围为[-2^31, 2^31-1]，实际渲染时超过72px的值按照72px进行渲染，低于1px的值按照1px进行渲染。<br>ArkTS-Dyn：传入null或undefined时为16。<br>ArkTS-Sta：传入undefined时为16。|

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State fontSize: number = 13;

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .defaultFontSize(this.fontSize)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Entry, Component, Web, Column, State } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);
  @State fontSize: Int = 13;

  build() {
    Column() {
      Web({ src: 'www.example.com', controller: this.controller })
        .defaultFontSize(this.fontSize)
      }
    }
  }
  ```

## minFontSize<sup>9+</sup>

ArkTS-Dyn: minFontSize(size: number)

ArkTS-Sta: minFontSize(size: int | undefined)

设置网页字体大小最小值。对于html前端元素，若元素字体大小低于该接口设置值，将采用接口设置值渲染字体大小。

当属性没有显式调用时，默认网页字体大小最小值为8。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名  | 类型   | 必填   | 说明                                     |
| ---- | ------ | ---- | ---------------------------------------- |
| size | ArkTS-Dyn: number<br>ArkTS-Sta: int \|  undefined| 是    | 设置网页字体大小最小值，单位px。<br>输入值的范围为[-2^31, 2^31-1]，实际渲染时超过72px的值按照72px进行渲染，低于1px的值按照1px进行渲染。<br>ArkTS-Dyn：传入null或undefined时为8。 <br>ArkTS-Sta：传入undefined时为8。|

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State fontSize: number = 13;

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .minFontSize(this.fontSize)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Entry, Component, Web, Column, State } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);
  @State fontSize: Int = 13;

  build() {
    Column() {
      Web({ src: 'www.example.com', controller: this.controller })
        .minFontSize(this.fontSize)
      }
    }
  }
  ```

## minLogicalFontSize<sup>9+</sup>

ArkTS-Dyn: minLogicalFontSize(size: number)

ArkTS-Sta: minLogicalFontSize(size: int | undefined)

设置网页逻辑字体大小最小值。

对于html前端未指定font-size样式的元素：
1. 若元素字体大小低于该接口设置值，将采用接口设置值渲染字体大小。
2. 若minLogicalFontSize和minFontSize同时设置时，对于未指定font-size样式元素，将采用两者中的较大值。


当属性没有显式调用时，默认网页逻辑字体大小最小值为8。


**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名  | 类型   | 必填   | 说明                                     |
| ---- | ------ | ---- | ---------------------------------------- |
| size | ArkTS-Dyn: number<br>ArkTS-Sta: int \|  undefined| 是    | 设置网页逻辑字体大小最小值，单位px。<br>输入值的范围为[-2^31, 2^31-1]，实际渲染时超过72px的值按照72px进行渲染，低于1px的值按照1px进行渲染。<br>ArkTS-Dyn：传入null或undefined时为8。<br>ArkTS-Sta：传入undefined时为8。 |

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State fontSize: number = 13;

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .minLogicalFontSize(this.fontSize)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { State, Entry, Column, Component, Web } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);
    @State fontSize: Int = 13;

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .minLogicalFontSize(this.fontSize)
      }
    }
  }
  ```

## webFixedFont<sup>9+</sup>

ArkTS-Dyn: webFixedFont(family: string)

ArkTS-Sta: webFixedFont(family: string | undefined)

设置网页的fixed font字体库，用于渲染html前端使用monospace字体的元素。

当属性没有显式调用时，默认网页的fixed font字体库为monospace。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23


**参数：**

| 参数名    | 类型   | 必填   | 说明                     |
| ------ | ------ | ---- | ------------------------ |
| family | ArkTS-Dyn: string <br/>ArkTS-Sta: string \|  undefined| 是    | 设置网页的fixed font字体库，传入值为字体名称字符串，如"monospace"、"Arial"等。<br>ArkTS-Dyn：传入null或undefined时为monospace。<br>ArkTS-Sta：传入undefined时为monospace。|

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State family: string = "monospace";

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .webFixedFont(this.family)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Entry, Component, Web, Column, State } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);
  @State family: string = "monospace";

  build() {
    Column() {
      Web({ src: 'www.example.com', controller: this.controller })
        .webFixedFont(this.family)
      }
    }
  }
  ```

## webSansSerifFont<sup>9+</sup>

ArkTS-Dyn: webSansSerifFont(family: string)

ArkTS-Sta: webSansSerifFont(family: string | undefined)

设置网页的sans-serif font字体库，用于渲染html前端使用sans-serif字体的元素。

当属性没有显式调用时，默认网页的sans-serif font字体库为sans-serif。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名    | 类型   | 必填   | 说明                     |
| ------ | ------ | ---- | ------------------------ |
| family | ArkTS-Dyn: string <br/>ArkTS-Sta: string \|  undefined| 是    | 设置网页的sans-serif font字体库。 <br>ArkTS-Dyn：传入null或undefined时为sans-serif。<br>ArkTS-Sta：传入undefined时为sans-serif。|

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State family: string = "sans-serif";

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .webSansSerifFont(this.family)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Entry, Component, Web, Column, State } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);
  @State family: string = "sans-serif";

  build() {
    Column() {
      Web({ src: 'www.example.com', controller: this.controller })
        .webSansSerifFont(this.family)
      }
    }
  }
  ```

## webSerifFont<sup>9+</sup>

ArkTS-Dyn: webSerifFont(family: string)

ArkTS-Sta: webSerifFont(family: string | undefined)

设置网页的serif font字体库，用于渲染html前端使用serif字体的元素。

当属性没有显式调用时，默认网页的serif font字体库为serif。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名    | 类型   | 必填   | 说明                     |
| ------ | ------ | ---- | ------------------------ |
| family | ArkTS-Dyn: string <br/>ArkTS-Sta: string \|  undefined| 是    | 设置网页的serif font字体库。<br>ArkTS-Dyn：传入null或undefined时为serif。<br>ArkTS-Sta：传入undefined时为serif。 |

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State family: string = "serif";

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .webSerifFont(this.family)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { State, Entry, Column, Component, Web } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);
  @State family: string = "serif";

  build() {
    Column() {
      Web({ src: 'www.example.com', controller: this.controller })
        .webSerifFont(this.family)
      }
    }
  }
  ```

## webStandardFont<sup>9+</sup>

ArkTS-Dyn: webStandardFont(family: string)

ArkTS-Sta: webStandardFont(family: string | undefined)

设置网页的standard font字体库，用于渲染html前端未指定字体样式的元素。

当属性没有显式调用时，默认网页的standard font字体库为sans-serif。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名    | 类型   | 必填   | 说明                   |
| ------ | ------ | ---- | ---------------------- |
| family | ArkTS-Dyn: string <br/>ArkTS-Sta: string \|  undefined| 是    | 设置网页的standard font字体库。<br>ArkTS-Dyn：传入null或undefined时为sans-serif。 <br>ArkTS-Sta：传入undefined时为sans-serif。|

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State family: string = "sans-serif";

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .webStandardFont(this.family)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Entry, Component, Web, Column, State } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);
  @State family: string = "sans-serif";

  build() {
    Column() {
      Web({ src: 'www.example.com', controller: this.controller })
        .webStandardFont(this.family)
      }
    }
  }
  ```

## webFantasyFont<sup>9+</sup>

ArkTS-Dyn: webFantasyFont(family: string)

ArkTS-Sta: webFantasyFont(family: string | undefined)

设置网页的fantasy font字体库，用于渲染html前端使用fantasy字体的元素。

当属性没有显式调用时，默认网页的fantasy font字体库为fantasy。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名    | 类型   | 必填   | 说明                     |
| ------ | ------ | ---- | ------------------------ |
| family | ArkTS-Dyn: string <br/>ArkTS-Sta: string \|  undefined| 是    | 设置网页的fantasy font字体库。 <br>ArkTS-Dyn：传入null或undefined时为fantasy。<br>ArkTS-Sta：传入undefined时为fantasy。|

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';
  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State family: string = "fantasy";

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .webFantasyFont(this.family)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Entry, Component, Web, Column, State } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';
  @Entry
  @Component
  struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);
  @State family: string = "fantasy";

  build() {
    Column() {
      Web({ src: 'www.example.com', controller: this.controller })
        .webFantasyFont(this.family)
      }
    }
  }
  ```

## webCursiveFont<sup>9+</sup>

ArkTS-Dyn: webCursiveFont(family: string)

ArkTS-Sta: webCursiveFont(family: string | undefined)

设置网页的cursive font字体库，用于渲染html前端使用cursive字体的元素。

当属性没有显式调用时，默认网页的cursive font字体库为cursive。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名    | 类型   | 必填   | 说明                     |
| ------ | ------ | ---- | ------------------------ |
| family | ArkTS-Dyn: string <br/>ArkTS-Sta: string \|  undefined| 是    | 设置网页的cursive font字体库。<br>ArkTS-Dyn：传入null或undefined时为cursive。 <br>ArkTS-Sta：传入undefined时为cursive。|

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State family: string = "cursive";

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .webCursiveFont(this.family)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Entry, Component, Web, Column, State } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);
  @State family: string = "cursive";

  build() {
    Column() {
      Web({ src: 'www.example.com', controller: this.controller })
        .webCursiveFont(this.family)
      }
    }
  }
  ```

## darkMode<sup>9+</sup>

ArkTS-Dyn: darkMode(mode: WebDarkMode)

ArkTS-Sta: darkMode(mode: WebDarkMode | undefined)

设置Web深色模式。当属性没有显式调用时，默认关闭。

当深色模式开启时，Web将启用媒体查询prefers-color-scheme中网页所定义的深色样式，若网页未定义深色样式，则保持原状。如需开启强制深色模式，建议配合[forceDarkAccess](#forcedarkaccess9)使用。深色模式具体用法可参考[Web深色模式适配](../../web/web-set-dark-mode.md)。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名  | 类型                             | 必填   | 说明                     |
| ---- | -------------------------------- | ---- | ------------------------ |
| mode | ArkTS-Dyn: [WebDarkMode](./arkts-basic-components-web-e.md#webdarkmode9) <br/>ArkTS-Sta: [WebDarkMode](./arkts-basic-components-web-e.md#webdarkmode9) \|  undefined| 是    | 设置Web的深色模式为关闭、开启或跟随系统。<br>ArkTS-Dyn：传入null或undefined时为`WebDarkMode.Off`。<br>ArkTS-Sta：传入undefined时为`WebDarkMode.Off`。|

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State mode: WebDarkMode = WebDarkMode.On;

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .darkMode(this.mode)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Entry, Component, Web, Column, State, WebDarkMode } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);
  @State mode: WebDarkMode = WebDarkMode.ON;

  build() {
    Column() {
      Web({ src: 'www.example.com', controller: this.controller })
        .darkMode(this.mode)
      }
    }
  }
  ```

## forceDarkAccess<sup>9+</sup>

ArkTS-Dyn: forceDarkAccess(access: boolean)

ArkTS-Sta: forceDarkAccess(access: boolean | undefined)

设置网页是否开启强制深色模式。该属性仅在[darkMode](#darkmode9)开启深色模式时生效。当属性没有显式调用时，默认网页不开启强制深色模式。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名    | 类型    | 必填   | 说明            |
| ------ | ------- | ---- | --------------- |
| access | ArkTS-Dyn: boolean <br/>ArkTS-Sta: boolean \|  undefined| 是    | 设置网页是否开启强制深色模式。<br>true表示开启，false表示设置不开启。<br>ArkTS-Dyn：传入null或undefined时为false。<br>ArkTS-Sta：传入undefined时为false。 |

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State mode: WebDarkMode = WebDarkMode.On;
    @State access: boolean = true;

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .darkMode(this.mode)
          .forceDarkAccess(this.access)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Entry, Component, Web, Column, State, WebDarkMode } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);
  @State mode: WebDarkMode = WebDarkMode.ON;
  @State access: boolean = true;

  build() {
    Column() {
      Web({ src: 'www.example.com', controller: this.controller })
        .darkMode(this.mode)
        .forceDarkAccess(this.access)
      }
    }
  }
  ```

## pinchSmooth<sup>9+</sup>

ArkTS-Dyn: pinchSmooth(isEnabled: boolean)

ArkTS-Sta: pinchSmooth(isEnabled: boolean | undefined)

设置网页是否开启捏合流畅模式。该属性没有显式调用时，默认不开启捏合流畅模式。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名       | 类型    | 必填   | 说明          |
| --------- | ------- | ---- | ------------- |
| isEnabled | ArkTS-Dyn: boolean <br/>ArkTS-Sta: boolean \|  undefined| 是    | 网页是否开启捏合流畅模式。<br>true表示设置网页开启捏合流畅模式，false表示设置网页不开启捏合流畅模式。 <br>ArkTS-Dyn：传入undefined或null时为false。<br>ArkTS-Sta：传入undefined时为false。|

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .pinchSmooth(true)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Entry, Component, Web, Column } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);

  build() {
    Column() {
      Web({ src: 'www.example.com', controller: this.controller })
        .pinchSmooth(true)
      }
    }
  }
  ```

## allowWindowOpenMethod<sup>10+</sup>

ArkTS-Dyn: allowWindowOpenMethod(flag: boolean)

ArkTS-Sta: allowWindowOpenMethod(flag: boolean | undefined)

设置网页是否可以通过JavaScript自动打开新窗口。

> **说明：**
>
> - 该属性仅在[javaScriptAccess](#javascriptaccess)开启时生效。
> - 该属性在[multiWindowAccess](#multiwindowaccess9)开启时打开新窗口，关闭时打开本地窗口。
> - 该属性的默认值与系统属性`persist.web.allowWindowOpenMethod.enabled`保持一致，如果未设置系统属性则默认值为false。
> - 通过`hdc shell param get persist.web.allowWindowOpenMethod.enabled` 检查是否开启系统属性`persist.web.allowWindowOpenMethod.enabled`。若属性值为1代表开启系统属性；若属性值为0或不存在，代表未开启系统属性，可通过命令`hdc shell param set persist.web.allowWindowOpenMethod.enabled 1` 开启系统属性。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 10

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名  | 类型    | 必填    | 说明                      |
| ---- | ------- | ---- | ------------------------- |
| flag | ArkTS-Dyn: boolean <br/>ArkTS-Sta: boolean \|  undefined| 是    | <br>true表示网页可以通过JavaScript自动打开新窗口，该属性为false时，用户行为仍可通过JavaScript自动打开新窗口，但非用户行为不能通过JavaScript自动打开新窗口。<br>此处的用户行为是指，在用户对Web组件进行点击等操作后，同时在5秒内请求打开新窗口（window.open）的行为。<br>默认值与系统属性关联，当系统属性`persist.web.allowWindowOpenMethod.enabled`为true时，默认值为true，如果未设置系统属性则默认值为false。 |

**示例：**

ArkTS-Dyn示例：
```ts
// xxx.ets
import { webview } from '@kit.ArkWeb';

// 在同一界面有两个Web组件。在WebComponent新开窗口时，会跳转到NewWebViewComp。
@CustomDialog
struct NewWebViewComp {
    controller?: CustomDialogController;
    webviewController1: webview.WebviewController = new webview.WebviewController();

    build() {
        Column() {
            Web({ src: "", controller: this.webviewController1 })
                .javaScriptAccess(true)
                .multiWindowAccess(false)
                .onWindowExit(() => {
                    console.info("NewWebViewComp onWindowExit");
                    if (this.controller) {
                        this.controller.close();
                    }
                })
                .onActivateContent(() => {
                    // 该Web需要展示到前台，建议应用在这里进行tab或window切换的动作
                    console.info("NewWebViewComp onActivateContent")
                })
        }
    }
}

@Entry
@Component
struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    dialogController: CustomDialogController | null = null;

    build() {
        Column() {
            Web({ src: $rawfile("index.html"), controller: this.controller })
                .javaScriptAccess(true)
                // 需要使能multiWindowAccess
                .multiWindowAccess(true)
                .allowWindowOpenMethod(true)
                .onWindowNew((event) => {
                    if (this.dialogController) {
                        this.dialogController.close()
                    }
                    let popController: webview.WebviewController = new webview.WebviewController();
                    // 将新窗口对应WebviewController返回给Web内核。
                    // 若不调用event.handler.setWebController接口，会造成渲染进程阻塞。
                    // 如果没有创建新窗口，调用event.handler.setWebController接口时设置成null，通知Web没有创建新窗口。
                    event.handler.setWebController(popController);
                    this.dialogController = new CustomDialogController({
                        builder: NewWebViewComp({ webviewController1: popController }),
                        // isModal设置为false，防止新窗口被销毁而无法触发onActivateContent回调
                        isModal: false
                    })
                    this.dialogController.open();
                })
        }
    }
}
```

ArkTS-Sta示例：
```ts
// xxx.ets
'use static'
import { $rawfile, Component, Entry, Web, Column, CustomDialogController, CustomDialog } from '@kit.ArkUI';
import { webview } from '@kit.ArkWeb';

// 在同一界面有两个Web组件。在WebComponent新开窗口时，会跳转到NewWebViewComp。
@CustomDialog
struct NewWebViewComp {
  controller?: CustomDialogController;
  webviewController1: webview.WebviewController = new webview.WebviewController(undefined);

  build() {
    Column() {
      Web({ src: "", controller: this.webviewController1 })
        .javaScriptAccess(true)
        .multiWindowAccess(false)
        .onWindowExit(() => {
          console.info("NewWebViewComp onWindowExit");
          if (this.controller) {
            this.controller?.close();
          }
        })
        .onActivateContent(() => {
            //该Web需要展示到前台，建议应用在这里进行tab或window切换的动作。
            console.info("NewWebViewComp onActivateContent")
        })
    }
  }
}

@Entry
@Component
struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);
  dialogController: CustomDialogController | null = null;

  build() {
    Column() {
      Web({ src: $rawfile("index.html"), controller: this.controller })
        .javaScriptAccess(true)
        // 需要使能multiWindowAccess。
        .multiWindowAccess(true)
        .allowWindowOpenMethod(true)
        .onWindowNew((event) => {
          if (this.dialogController) {
            this.dialogController?.close();
          }
          let popController: webview.WebviewController = new webview.WebviewController(undefined);
          this.dialogController = new CustomDialogController({
            builder: NewWebViewComp({ webviewController1: popController }),
            // isModal设置为false，防止新窗口被销毁而无法触发onActivateContent回调。
            isModal: false
          })
          this.dialogController?.open();
          // 将新窗口对应WebviewController返回给Web内核。
          // 若不调用event.handler.setWebController接口，会造成render进程阻塞。
          // 如果没有创建新窗口，调用event.handler.setWebController接口时设置成null，通知Web没有创建新窗口。
          event.handler.setWebController(popController);
        })
    }
  }
}
```
**HTML示例：**

```html
<!-- index.html -->
<!DOCTYPE html>
<html>
<body>
<div>
    <button type="button" onclick="delayOpenwindow(5000)">delayOpenwindow_5s</button>
</div>

<script>
    function openwindowAll(){
        open("https://www.example.com","_blank","height=400,width=600,top=100,left=100,scrollbars=no")
    }
    function delayOpenwindow(t){
        setTimeout(openwindowAll, t);
    }
</script>
</body>
</html>
```

## mediaOptions<sup>10+</sup>

ArkTS-Dyn: mediaOptions(options: WebMediaOptions)

ArkTS-Sta: mediaOptions(options: WebMediaOptions | undefined)

设置Web媒体播放的策略，其中包括：Web中的音频在重新获焦后能够自动续播的有效期、应用内多个Web实例的音频是否独占。当该属性未显式设置时，默认Web中的音频重新获焦后无法自动续播、应用内多个Web实例的音频是独占的。

> **说明：**
>
> - 同一Web实例中的多个音频均视为同一音频。
> - 该媒体播放策略将同时管控有声视频。
> - 建议为所有Web组件设置相同的[audioExclusive](./arkts-basic-components-web-i.md#webmediaoptions10)值。
> - 音视频互相打断在应用内和应用间生效，续播只在应用间生效。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 10

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名     | 类型                                  | 必填   | 说明                                     |
| ------- | ------------------------------------- | ---- | ---------------------------------------- |
| options | ArkTS-Dyn: [WebMediaOptions](./arkts-basic-components-web-i.md#webmediaoptions10) <br/>ArkTS-Sta: [WebMediaOptions](./arkts-basic-components-web-i.md#webmediaoptions10) \|  undefined | 是    | 设置Web的媒体策略。<br>属性参数更新后需重新播放音频方可生效。<br>ArkTS-Dyn：传入undefined或null时为`{resumeInterval: 0, audioExclusive: true}` <br>ArkTS-Sta：传入undefined时为`{resumeInterval: 0, audioExclusive: true}`|

**示例：**

ArkTS-Dyn示例：

  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State options: WebMediaOptions = {resumeInterval: 10, audioExclusive: true};

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .mediaOptions(this.options)
      }
    }
  }
  ```

ArkTS-Sta示例：

  ```ts
  // xxx.ets
  'use static'
  import { Web, Column, Component, Entry, State, WebMediaOptions, AudioSessionType } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);
    @State options: WebMediaOptions =
      { resumeInterval: 10, audioExclusive: true, audioSessionType: AudioSessionType.AMBIENT } as WebMediaOptions;

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .mediaOptions(this.options)
      }
    }
  }
  ```

## javaScriptOnDocumentStart<sup>11+</sup>

ArkTS-Dyn: javaScriptOnDocumentStart(scripts: Array\<ScriptItem>)

ArkTS-Sta: javaScriptOnDocumentStart(scripts: Array\<ScriptItem> | undefined)

将JavaScript脚本注入到Web组件中，当指定页面或者文档开始加载时，该脚本将在其来源与scriptRules匹配的任何页面中执行。当属性没有显式调用时，默认不将JavaScript脚本注入到Web组件中。

> **说明：**
>
> - 网页文档根元素（HTML Element）创建后、但尚未加载任何其他内容之前注入脚本。
>
> - 该脚本按照字典序执行，非数组本身顺序，若需数组本身顺序，建议使用[runJavaScriptOnDocumentStart](#runjavascriptondocumentstart15)接口。
>
> - 内容相同的脚本多次注入时将被静默去重，不展示，不提醒，使用首次注入时的scriptRules。
>
> - 本接口不支持[UrlRegexRule](./arkts-basic-components-web-i.md#urlregexrule23)。
>
> - 建议使用[runJavaScriptOnDocumentStart](#runjavascriptondocumentstart15)代替。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 11

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名     | 类型                                | 必填   | 说明               |
| ------- | ----------------------------------- | ---- | ------------------ |
| scripts | ArkTS-Dyn: Array\<[ScriptItem](./arkts-basic-components-web-i.md#scriptitem11)> <br/>ArkTS-Sta: Array\<[ScriptItem](./arkts-basic-components-web-i.md#scriptitem11)> \|  undefined | 是    | 需要注入的ScriptItem数组。<br>ArkTS-Dyn：传入undefined或null时不将JavaScript脚本注入到Web组件中。<br>ArkTS-Sta：传入undefined时不将JavaScript脚本注入到Web组件中。 |

**ets示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct Index {
      controller: webview.WebviewController = new webview.WebviewController();
      private localStorage: string =
          "if (typeof(Storage) !== 'undefined') {" +
          "   localStorage.setItem('color', 'Red');" +
          "}";
      @State scripts: Array<ScriptItem> = [
          { script: this.localStorage, scriptRules: ["*"] }
      ];

      build() {
          Column({ space: 20 }) {
              Web({ src: $rawfile('index.html'), controller: this.controller })
                  .javaScriptAccess(true)
                  .domStorageAccess(true)
                  .backgroundColor(Color.Grey)
                  .javaScriptOnDocumentStart(this.scripts)
                  .width('100%')
                  .height('100%')
          }
      }
  }
  ```

ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { webview } from '@kit.ArkWeb';
  import { Entry, Column, Component, Web, State, ScriptItem, $rawfile, Color } from '@kit.ArkUI';

  @Entry
  @Component
  struct Index {
    controller: webview.WebviewController = new webview.WebviewController(undefined);
    private localStorage: string =
      "if (typeof(Storage) !== 'undefined') {" +
        "   localStorage.setItem('color', 'Red');" +
        "}";
    @State scripts: Array<ScriptItem> = [
      { script: this.localStorage, scriptRules: ["*"] }
    ] as ScriptItem[];

    build() {
      Column() {
        Web({ src: $rawfile('index.html'), controller: this.controller })
          .javaScriptAccess(true)
          .domStorageAccess(true)
          .backgroundColor(Color.Grey)
          .javaScriptOnDocumentStart(this.scripts)
          .width('100%')
          .height('100%')
      }
    }
  }
  ```

**HTML示例：**

```html
<!-- index.html -->
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
  </head>
  <body style="font-size: 30px;" onload='bodyOnLoadLocalStorage()'>
      Hello world!
      <div id="result"></div>
  </body>
  <script type="text/javascript">
    function bodyOnLoadLocalStorage() {
      if (typeof(Storage) !== 'undefined') {
        document.getElementById('result').innerHTML = localStorage.getItem('color');
      } else {
        document.getElementById('result').innerHTML = 'Your browser does not support localStorage.';
      }
    }
  </script>
</html>
```

## javaScriptOnDocumentEnd<sup>11+</sup>

ArkTS-Dyn: javaScriptOnDocumentEnd(scripts: Array\<ScriptItem>)

ArkTS-Sta: javaScriptOnDocumentEnd(scripts: Array\<ScriptItem> | undefined)

将JavaScript脚本注入到Web组件中，当指定页面或者文档加载完成时，该脚本将在其来源与scriptRules匹配的任何页面中执行。当属性没有显式调用时，默认不将JavaScript脚本注入到Web组件中。

> **说明：**
>
> - 该脚本将在页面的任何JavaScript代码之后运行，并且DOM树此时已经加载、渲染完毕。
>
> - 该脚本按照字典序执行，非数组本身顺序。
>
> - 内容相同的脚本多次注入时将被静默去重，不展示，不提醒，使用首次注入时的scriptRules。
>
> - 本接口不支持[UrlRegexRule](./arkts-basic-components-web-i.md#urlregexrule23)。
>
> - 建议使用[runJavaScriptOnDocumentEnd](#runjavascriptondocumentend15)代替。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 11

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名     | 类型                                | 必填   | 说明               |
| ------- | ----------------------------------- | ---- | ------------------ |
| scripts | ArkTS-Dyn: Array\<[ScriptItem](./arkts-basic-components-web-i.md#scriptitem11)> <br/>ArkTS-Sta: Array\<[ScriptItem](./arkts-basic-components-web-i.md#scriptitem11)> \|  undefined| 是    | 需要注入的ScriptItem数组。<br>ArkTS-Dyn：传入undefined或null时不将JavaScript脚本注入到Web组件中。 <br>ArkTS-Sta：传入undefined时不将JavaScript脚本注入到Web组件中。|

**示例：**

ArkTS-Dyn示例：
```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct Index {
    controller: webview.WebviewController = new webview.WebviewController();
    private jsStr: string =
      "window.document.getElementById(\"result\").innerHTML = 'this is msg from javaScriptOnDocumentEnd'";
    @State scripts: Array<ScriptItem> = [
      { script: this.jsStr, scriptRules: ["*"] }
    ];

    build() {
      Column({ space: 20 }) {
        Web({ src: $rawfile('index.html'), controller: this.controller })
          .javaScriptAccess(true)
          .domStorageAccess(true)
          .backgroundColor(Color.Grey)
          .javaScriptOnDocumentEnd(this.scripts)
          .width('100%')
          .height('100%')
      }
    }
  }
```

ArkTS-Sta示例：
```ts
// xxx.ets
'use static'
import { webview } from '@kit.ArkWeb';
import { Entry, Column, Component, Web, State, ScriptItem, $rawfile, Color } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  controller: webview.WebviewController = new webview.WebviewController(undefined);
  private jsStr: string =
    "window.document.getElementById(\"result\").innerHTML = 'this is msg from javaScriptOnDocumentEnd'";
  @State scripts: Array<ScriptItem> = [
    { script: this.jsStr, scriptRules: ["*"] }
  ] as ScriptItem[];

  build() {
    Column() {
      Web({ src: $rawfile('index.html'), controller: this.controller })
        .javaScriptAccess(true)
        .domStorageAccess(true)
        .backgroundColor(Color.Grey)
        .javaScriptOnDocumentEnd(this.scripts)
        .width('100%')
        .height('100%')
    }
  }
}
```

```html
<!--index.html-->
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
</head>
<body style="font-size: 30px;">
Hello world!
<div id="result">test msg</div>
</body>
</html>
```

## runJavaScriptOnDocumentStart<sup>15+</sup>

ArkTS-Dyn: runJavaScriptOnDocumentStart(scripts: Array\<ScriptItem>)

ArkTS-Sta: runJavaScriptOnDocumentStart(scripts: Array\<ScriptItem> | undefined)

将JavaScript脚本注入到Web组件中，当指定页面或者文档开始加载时，该脚本将在其来源与scriptRules匹配的任何页面中执行。当属性没有显式调用时，默认不将JavaScript脚本注入到Web组件中。

> **说明：**
>
> - 网页文档根元素（HTML Element）创建后、但尚未加载任何其他内容之前注入脚本。
>
> - 该脚本按照数组本身顺序执行。
>
> - 内容相同的脚本多次注入时将被静默去重，不展示，不提醒，使用首次注入时的scriptRules。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 15

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名     | 类型                                | 必填   | 说明               |
| ------- | ----------------------------------- | ---- | ------------------ |
| scripts | ArkTS-Dyn: Array\<[ScriptItem](./arkts-basic-components-web-i.md#scriptitem11)> <br/>ArkTS-Sta: Array\<[ScriptItem](./arkts-basic-components-web-i.md#scriptitem11)> \|  undefined| 是    | 需要注入的ScriptItem数组。<br>ArkTS-Dyn：传入undefined或null时不将JavaScript脚本注入到Web组件中。 <br>ArkTS-Sta：传入undefined时不将JavaScript脚本注入到Web组件中。|

**ets示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct Index {
      controller: webview.WebviewController = new webview.WebviewController();
      private localStorage: string =
          "if (typeof(Storage) !== 'undefined') {" +
          "   localStorage.setItem('color', 'Red');" +
          "}";
      private localStorage2: string =
          "console.info('runJavaScriptOnDocumentStart urlRegexRules Matching succeeded.')";
      @State scripts: Array<ScriptItem> = [
          { script: this.localStorage, scriptRules: ["*"] },
          { script: this.localStorage2, scriptRules: [], urlRegexRules: [{secondLevelDomain: "", rule: ".*index.html"}] }
      ];

      build() {
          Column({ space: 20 }) {
              Web({ src: $rawfile('index.html'), controller: this.controller })
                  .javaScriptAccess(true)
                  .domStorageAccess(true)
                  .backgroundColor(Color.Grey)
                  .runJavaScriptOnDocumentStart(this.scripts)
                  .width('100%')
                  .height('100%')
          }
      }
  }
  ```

ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { webview } from '@kit.ArkWeb';
  import { Web, Column, Component, Entry, State, ScriptItem, $rawfile, Color } from '@kit.ArkUI';

  @Entry
  @Component
  struct Index {
    controller: webview.WebviewController = new webview.WebviewController(undefined);
    private localStorage: string =
      "if (typeof(Storage) !== 'undefined') {" +
        "   localStorage.setItem('color', 'Red');" +
        "}";
    private localStorage2: string =
        "console.info('runJavaScriptOnDocumentStart urlRegexRules Matching succeeded.')";
    @State scripts: Array<ScriptItem> = [
      { script: this.localStorage, scriptRules: ["*"] } as ScriptItem,
      { script: this.localStorage2, scriptRules: [], urlRegexRules: [{secondLevelDomain: "", rule: ".*index.html"}] } as ScriptItem
    ];

    build() {
      Column() {
        Web({ src: $rawfile('index.html'), controller: this.controller })
          .javaScriptAccess(true)
          .domStorageAccess(true)
          .backgroundColor(Color.Grey)
          .runJavaScriptOnDocumentStart(this.scripts)
          .width('100%')
          .height('100%')
      }
    }
  }
  ```

**HTML示例：**

```html
<!-- index.html -->
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
  </head>
  <body style="font-size: 30px;" onload='bodyOnLoadLocalStorage()'>
      Hello world!
      <div id="result"></div>
  </body>
  <script type="text/javascript">
    function bodyOnLoadLocalStorage() {
      if (typeof(Storage) !== 'undefined') {
        document.getElementById('result').innerHTML = localStorage.getItem('color');
      } else {
        document.getElementById('result').innerHTML = 'Your browser does not support localStorage.';
      }
    }
  </script>
</html>
```

## runJavaScriptOnDocumentEnd<sup>15+</sup>

ArkTS-Dyn: runJavaScriptOnDocumentEnd(scripts: Array\<ScriptItem>)

ArkTS-Sta: runJavaScriptOnDocumentEnd(scripts: Array\<ScriptItem> | undefined)

将JavaScript脚本注入到Web组件中，当指定页面或者文档加载完成时，该脚本将在其来源与scriptRules匹配的任何页面中执行。当属性没有显式调用时，默认不将JavaScript脚本注入到Web组件中。

> **说明：**
>
> - 该脚本将在页面的任何JavaScript代码之后运行，并且DOM树此时已经加载、渲染完毕。
>
> - 该脚本按照数组本身顺序执行。
>
> - 内容相同的脚本多次注入时将被静默去重，不展示，不提醒，使用首次注入时的scriptRules。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 15

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名     | 类型                                | 必填   | 说明               |
| ------- | ----------------------------------- | ---- | ------------------ |
| scripts | ArkTS-Dyn: Array\<[ScriptItem](./arkts-basic-components-web-i.md#scriptitem11)> <br/>ArkTS-Sta: Array\<[ScriptItem](./arkts-basic-components-web-i.md#scriptitem11)> \|  undefined| 是    | 需要注入的ScriptItem数组。<br>ArkTS-Dyn：传入undefined或null时不将JavaScript脚本注入到Web组件中。<br>ArkTS-Sta：传入undefined时不将JavaScript脚本注入到Web组件中。 |

**示例：**

ArkTS-Dyn示例：
```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct Index {
    controller: webview.WebviewController = new webview.WebviewController();
    private jsStr: string =
      "window.document.getElementById(\"result\").innerHTML = 'this is msg from runJavaScriptOnDocumentEnd'";
    private jsStr2: string = "console.info('runJavaScriptOnDocumentEnd urlRegexRules Matching succeeded.')";
    @State scripts: Array<ScriptItem> = [
      { script: this.jsStr, scriptRules: ["*"] },
      { script: this.jsStr2, scriptRules: [], urlRegexRules: [{secondLevelDomain: "", rule: ".*index.html"}] }
    ];

    build() {
      Column({ space: 20 }) {
        Web({ src: $rawfile('index.html'), controller: this.controller })
          .javaScriptAccess(true)
          .domStorageAccess(true)
          .backgroundColor(Color.Grey)
          .runJavaScriptOnDocumentEnd(this.scripts)
          .width('100%')
          .height('100%')
      }
    }
  }
```

ArkTS-Sta示例：
```ts
// xxx.ets
'use static'
import { webview } from '@kit.ArkWeb';
import { Web, Column, Component, Entry, State, ScriptItem, $rawfile, Color } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  controller: webview.WebviewController = new webview.WebviewController(undefined);
  private jsStr: string =
    "window.document.getElementById(\"result\").innerHTML = 'this is msg from runJavaScriptOnDocumentEnd'";
  @State scripts: Array<ScriptItem> = [
    { script: this.jsStr, scriptRules: ["*"] } as ScriptItem
  ];

  build() {
    Column() {
      Web({ src: $rawfile('index.html'), controller: this.controller })
        .javaScriptAccess(true)
        .domStorageAccess(true)
        .backgroundColor(Color.Grey)
        .runJavaScriptOnDocumentEnd(this.scripts)
        .width('100%')
        .height('100%')
    }
  }
}
```

```html
<!--index.html-->
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
</head>
<body style="font-size: 30px;">
Hello world!
<div id="result">test msg</div>
</body>
</html>
```

## runJavaScriptOnHeadEnd<sup>15+</sup>

ArkTS-Dyn: runJavaScriptOnHeadEnd(scripts: Array\<ScriptItem>)

ArkTS-Sta: runJavaScriptOnHeadEnd(scripts: Array\<ScriptItem> | undefined)

将JavaScript脚本注入到Web组件中，当页面DOM树head标签解析完成时，该脚本将在其来源与scriptRules匹配的任何页面中执行。当属性没有显式调用时，默认不将JavaScript脚本注入到Web组件中。

> **说明：**
>
> - 该脚本按照数组本身顺序执行。
>
> - 内容相同的脚本多次注入时将被静默去重，不展示，不提醒，使用首次注入时的scriptRules。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 15

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名     | 类型                                | 必填   | 说明               |
| ------- | ----------------------------------- | ---- | ------------------ |
| scripts | ArkTS-Dyn: Array\<[ScriptItem](./arkts-basic-components-web-i.md#scriptitem11)> <br/>ArkTS-Sta: Array\<[ScriptItem](./arkts-basic-components-web-i.md#scriptitem11)> \|  undefined| 是    | 需要注入的ScriptItem数组。<br>ArkTS-Dyn：传入undefined或null时不将JavaScript脚本注入到Web组件中。<br>ArkTS-Sta：传入undefined时不将JavaScript脚本注入到Web组件中。 |

**示例：**

ArkTS-Dyn示例：
```ts
// xxx.ets
import { webview } from '@kit.ArkWeb';

@Entry
@Component
struct Index {
  controller: webview.WebviewController = new webview.WebviewController();
  private jsStr: string =
    "window.document.getElementById(\"result\").innerHTML = 'this is msg from runJavaScriptOnHeadEnd'";
  private jsStr2: string = "console.info('runJavaScriptOnHeadEnd urlRegexRules Matching succeeded.')";
  @State scripts: Array<ScriptItem> = [
    { script: this.jsStr, scriptRules: ["*"] },
    { script: this.jsStr2, scriptRules: [], urlRegexRules: [{secondLevelDomain: "", rule: ".*index.html"}] }
  ];

  build() {
    Column({ space: 20 }) {
      Web({ src: $rawfile('index.html'), controller: this.controller })
        .javaScriptAccess(true)
        .domStorageAccess(true)
        .backgroundColor(Color.Grey)
        .runJavaScriptOnHeadEnd(this.scripts)
        .width('100%')
        .height('100%')
    }
  }
}
```


ArkTS-Sta示例：
```ts
// xxx.ets
'use static'
import { webview } from '@kit.ArkWeb';
import { Web, Column, Component, Entry, State, ScriptItem, $rawfile, Color } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  controller: webview.WebviewController = new webview.WebviewController(undefined);
  private jsStr: string =
    "window.document.getElementById(\"result\").innerHTML = 'this is msg from runJavaScriptOnHeadEnd'";
  private jsStr2: string = "console.info('runJavaScriptOnHeadEnd urlRegexRules Matching succeeded.')";
  @State scripts: Array<ScriptItem> = [
    { script: this.jsStr, scriptRules: ["*"] } as ScriptItem,
    { script: this.jsStr2, scriptRules: [], urlRegexRules: [{secondLevelDomain: "", rule: ".*index.html"}] } as ScriptItem
  ];

  build() {
    Column() {
      Web({ src: $rawfile('index.html'), controller: this.controller })
        .javaScriptAccess(true)
        .domStorageAccess(true)
        .backgroundColor(Color.Grey)
        .runJavaScriptOnHeadEnd(this.scripts)
        .width('100%')
        .height('100%')
    }
  }
}
```

```html
<!--index.html-->
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
</head>
<body style="font-size: 30px;">
Hello world!
<div id="result">test msg</div>
</body>
</html>
```

## layoutMode<sup>11+</sup>

ArkTS-Dyn: layoutMode(mode: WebLayoutMode)

ArkTS-Sta: layoutMode(mode: WebLayoutMode | undefined)

设置Web布局模式。当属性没有显式调用时，默认Web布局跟随系统模式（WebLayoutMode.NONE）。常见问题请参考[Web组件大小自适应页面内容布局](../../web/web-fit-content.md)。
> **说明：**
>
> 目前只支持两种Web布局模式，分别为
> - Web布局跟随系统（`WebLayoutMode.NONE`）。
> - Web组件高度基于前端页面高度的自适应网页布局（`WebLayoutMode.FIT_CONTENT`）。
>
> Web组件高度基于前端页面自适应布局有如下限制：
> - 当layoutMode设置为WebLayoutMode.FIT_CONTENT
>    - [forceDisplayScrollBar](#forcedisplayscrollbar14)不支持常驻
>    - [blankScreenDetectionConfig](#blankscreendetectionconfig22)不生效
> - 如果Web组件宽或长度超过7680px，请在Web组件创建的时候指定`RenderMode.SYNC_RENDER`模式，否则会整个白屏。
> - Web组件创建后不支持动态切换layoutMode模式。
> - Web组件宽高规格：指定`RenderMode.ASYNC_RENDER`模式时，分别不超过7680px。
> - 频繁更改页面宽高会触发Web组件重新布局，影响体验。
> - 不支持瀑布流网页（下拉到底部加载更多）。
> - 不支持宽度自适应，仅支持高度自适应。
> - 由于高度自适应网页高度，您无法通过修改组件高度属性来修改组件高度。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 11

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名  | 类型                                  | 必填   | 说明                  |
| ---- | ------------------------------------- | ---- | --------------------- |
| mode | ArkTS-Dyn: [WebLayoutMode](./arkts-basic-components-web-e.md#weblayoutmode11) <br/>ArkTS-Sta: [WebLayoutMode](./arkts-basic-components-web-e.md#weblayoutmode11) \|  undefined| 是    | 设置Web布局模式，跟随系统或自适应布局。<br>ArkTS-Dyn：传入null或undefined时为`WebLayoutMode.NONE`。 <br>ArkTS-Sta：传入undefined时为`WebLayoutMode.NONE`。|

**示例：**

  1. 指明layoutMode为`WebLayoutMode.FIT_CONTENT`模式，为避免默认渲染模式下(`RenderMode.ASYNC_RENDER`)视口高度超过7680px导致页面渲染出错，需要显式指明渲染模式(`RenderMode.SYNC_RENDER`)。

     ArkTS-Dyn示例：
     ```ts
     // xxx.ets
     import { webview } from '@kit.ArkWeb';

     @Entry
     @Component
     struct WebComponent {
       controller: webview.WebviewController = new webview.WebviewController();
       mode: WebLayoutMode = WebLayoutMode.FIT_CONTENT;

       build() {
         Column() {
           Web({ src: 'www.example.com', controller: this.controller, renderMode: RenderMode.SYNC_RENDER })
             .layoutMode(this.mode)
         }
       }
     }
     ```

     ArkTS-Sta示例：
     ```ts
     // xxx.ets
     'use static'
     import { Entry, Component, Web, Column, WebLayoutMode, RenderMode } from '@kit.ArkUI';
     import { webview } from '@kit.ArkWeb';

     @Entry
     @Component
     struct WebComponent {
     controller: webview.WebviewController = new webview.WebviewController(undefined);
     mode: WebLayoutMode = WebLayoutMode.FIT_CONTENT;

     build() {
       Column() {
         Web({ src: 'www.example.com', controller: this.controller, renderMode: RenderMode.SYNC_RENDER })
           .layoutMode(this.mode)
         }
       }
     }
     ```

  2. 指明layoutMode为`WebLayoutMode.FIT_CONTENT`模式，为避免嵌套滚动场景下，Web滚动到边缘时会优先触发过滚动的过界回弹效果影响用户体验，建议指定[overScrollMode](#overscrollmode11)为`OverScrollMode.NEVER`。

     ArkTS-Dyn示例：
     ```ts
     // xxx.ets
     import { webview } from '@kit.ArkWeb';

     @Entry
     @Component
     struct WebComponent {
       controller: webview.WebviewController = new webview.WebviewController();
       layoutMode: WebLayoutMode = WebLayoutMode.FIT_CONTENT;
       @State overScrollMode: OverScrollMode = OverScrollMode.NEVER;

       build() {
         Column() {
           Web({ src: 'www.example.com', controller: this.controller, renderMode: RenderMode.SYNC_RENDER })
             .layoutMode(this.layoutMode)
             .overScrollMode(this.overScrollMode)
         }
       }
     }
     ```

     ArkTS-Sta示例：
     ```ts
     // xxx.ets
     'use static'
     import { State,Entry, Component, Web, Column, WebLayoutMode, RenderMode, OverScrollMode } from '@kit.ArkUI';
     import { webview } from '@kit.ArkWeb';

     @Entry
     @Component
     struct WebComponent {
     controller: webview.WebviewController = new webview.WebviewController(undefined);
     layoutMode: WebLayoutMode = WebLayoutMode.FIT_CONTENT;
     @State overScrollMode: OverScrollMode = OverScrollMode.NEVER;

     build() {
       Column() {
         Web({ src: 'www.example.com', controller: this.controller, renderMode: RenderMode.SYNC_RENDER })
           .layoutMode(this.layoutMode)
           .overScrollMode(this.overScrollMode)
         }
       }
     }
     ```

## nestedScroll<sup>11+</sup>

ArkTS-Dyn: nestedScroll(value: NestedScrollOptions | NestedScrollOptionsExt)

ArkTS-Sta: nestedScroll(value: NestedScrollOptions | NestedScrollOptionsExt | undefined)

调用以设置嵌套滚动选项。

> **说明：**
>
> - 可以设置上下左右四个方向，或者设置向前、向后两个方向的嵌套滚动模式，实现与父组件的滚动联动。
> - 支持嵌套滚动的容器：[Grid](../apis-arkui/arkui-ts/ts-container-grid.md)、[List](../apis-arkui/arkui-ts/ts-container-list.md)、[Scroll](../apis-arkui/arkui-ts/ts-container-scroll.md)、[Swiper](../apis-arkui/arkui-ts/ts-container-swiper.md)、[Tabs](../apis-arkui/arkui-ts/ts-container-tabs.md)、[WaterFlow](../apis-arkui/arkui-ts/ts-container-waterflow.md)、[Refresh](../apis-arkui/arkui-ts/ts-container-refresh.md)、[bindSheet](../apis-arkui/arkui-ts/ts-universal-attributes-sheet-transition.md#bindsheet)。
> - 支持嵌套滚动的输入事件：使用手势、鼠标、触控板。
> - 嵌套滚动场景下，由于Web滚动到边缘时会优先触发过滚动的过界回弹效果，建议设置[overScrollMode](#overscrollmode11)为`OverScrollMode.NEVER`，避免影响此场景的用户体验。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 11

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名   | 类型                                     | 必填   | 说明             |
| ----- | ---------------------------------------- | ---- | ---------------- |
| value | ArkTS-Dyn: [NestedScrollOptions](../apis-arkui/arkui-ts/ts-container-scrollable-common.md#nestedscrolloptions10对象说明) \| [NestedScrollOptionsExt](./arkts-basic-components-web-i.md#nestedscrolloptionsext14)<sup>14+</sup> <br/>ArkTS-Sta: [NestedScrollOptions](../apis-arkui/arkui-ts/ts-container-scrollable-common.md#nestedscrolloptions10对象说明) \| [NestedScrollOptionsExt](./arkts-basic-components-web-i.md#nestedscrolloptionsext14)<sup>14+</sup> \|  undefined| 是    | 可滚动组件滚动时的嵌套滚动选项。<br> value为NestedScrollOptions（向前、向后两个方向）类型时，scrollForward、scrollBackward默认滚动选项为[NestedScrollMode.SELF_FIRST](../apis-arkui/arkui-ts/ts-appendix-enums.md#nestedscrollmode10)。 <br> value为NestedScrollOptionsExt（上下左右四个方向）类型时，scrollUp、scrollDown、scrollLeft、scrollRight默认滚动选项为NestedScrollMode.SELF_FIRST。|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';
  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .nestedScroll({
            scrollForward: NestedScrollMode.SELF_FIRST,
            scrollBackward: NestedScrollMode.SELF_FIRST,
          })
      }
    }
  }
  ```


ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Web, Column, Component, Entry, NestedScrollMode, NestedScrollOptions } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .nestedScroll({
            scrollForward: NestedScrollMode.SELF_FIRST,
            scrollBackward: NestedScrollMode.SELF_FIRST
          } as NestedScrollOptions)
      }
    }
  }
  ```

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';
  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController()
    build() {
      Scroll(){
        Column() {
          Text("嵌套Web")
            .height("25%")
            .width("100%")
            .fontSize(30)
            .backgroundColor(Color.Yellow)
          Web({ src: $rawfile('index.html'),
                controller: this.controller })
            .nestedScroll({
              scrollUp: NestedScrollMode.SELF_FIRST,
              scrollDown: NestedScrollMode.PARENT_FIRST,
              scrollLeft: NestedScrollMode.SELF_FIRST,
              scrollRight: NestedScrollMode.SELF_FIRST,
            })
        }
      }
    }
  }
  ```

ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { $rawfile, Web, Column, Component, Entry, NestedScrollMode, Scroll, Text } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';
  import { NestedScrollOptionsExt, Color } from '@kit.ArkUI';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined)

    build() {
      Scroll() {
        Column() {
          Text("嵌套Web")
            .height("25%")
            .width("100%")
            .fontSize(30)
            .backgroundColor(Color.Yellow)
          Web({
            src: $rawfile('index.html'),
            controller: this.controller
          })
            .nestedScroll({
              scrollUp: NestedScrollMode.SELF_FIRST,
              scrollDown: NestedScrollMode.PARENT_FIRST,
              scrollLeft: NestedScrollMode.SELF_FIRST,
              scrollRight: NestedScrollMode.SELF_FIRST,
            } as NestedScrollOptionsExt)
        }
      }
    }
  }
  ```

  加载的html文件。
  ```html
  <!-- index.html -->
  <!DOCTYPE html>
  <html>
  <head>
      <meta name="viewport" id="viewport" content="width=device-width, initial-scale=1.0">
      <style>
          .blue {
            background-color: lightblue;
          }
          .green {
            background-color: lightgreen;
          }
          .blue, .green {
          font-size:16px;
          height:200px;
          text-align: center;       /* 水平居中 */
          line-height: 200px;       /* 垂直居中（值等于容器高度） */
          }
      </style>
  </head>
  <body>
  <div class="blue" >webArea</div>
  <div class="green">webArea</div>
  <div class="blue">webArea</div>
  <div class="green">webArea</div>
  <div class="blue">webArea</div>
  <div class="green">webArea</div>
  <div class="blue">webArea</div>
  </body>
  </html>
  ```

## enableScrollDirectionalLock

ArkTS-Dyn: enableScrollDirectionalLock(value: boolean, type: ScrollDirectionalLockType) 

ArkTS-Sta: enableScrollDirectionalLock(value: boolean | undefined, type: ScrollDirectionalLockType | undefined)

设置Web组件滑动方向锁定，防止用户在斜向滑动时同时触发水平和垂直滚动，提升滚动体验。不调用该方法设置时，默认在嵌套滚动场景下支持滑动方向锁定。ALL模式适用于所有需要锁定滑动的场景，NESTED_SCROLL模式仅适用于嵌套滚动场景。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 26.0.0

**ArkTS-Sta起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型     | 必填 | 说明|
| ------ | ---------------- | ---- | -------- |
| value  | boolean                   | 是   | 是否支持滑动方向锁定。`true` 表示滑动方向锁定，滚动视图会根据用户初始滑动的方向来锁定滚动轴，`false` 表示不锁定。        |
| type   | [ScrollDirectionalLockType](./arkts-basic-components-web-e.md#scrolldirectionallocktype) | 是   | 设置Web组件在哪些场景下希望滑动方向锁定。ALL表示所有场景都支持滑动锁定，NESTED_SCROLL表示在嵌套滚动场景下支持滑动锁定。 |

**示例：**

ArkTS-Dyn示例：
```ts
// xxx.ets
import { webview } from '@kit.ArkWeb';

@Entry
@Component
struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController();

  build() {
    Column() {
      Web({ src: 'www.example.com', controller: this.controller })
        .width('100%')
        .height('100%')
        // 在所有场景下支持滑动方向的锁定
        .enableScrollDirectionalLock(true, ScrollDirectionalLockType.ALL)
    }
  }
}
```

ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Web, Column, Component, Entry, $rawfile, ScrollDirectionalLockType } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
          .width('100%')
          .height('100%')
          // 在所有场景下支持滑动方向的锁定
          .enableScrollDirectionalLock(true, ScrollDirectionalLockType.ALL)
      }
    }
  }
  ```
  
  加载的html文件。
  ```html
  <!--index.html-->
  <!DOCTYPE html>
  <html>
  <head>
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
      <title>Demo</title>
      <style>
        body {
          width:2560px;
          height:2560px;
          padding-right:170px;
          padding-left:170px;
          border:5px solid blueviolet;
        }
      </style>
  </head>
  <body>
  Scroll Test
  </body>
  </html>
  ```

## bypassVsyncCondition<sup>20+</sup>

ArkTS-Dyn: bypassVsyncCondition(condition: WebBypassVsyncCondition)

ArkTS-Sta: bypassVsyncCondition(condition: WebBypassVsyncCondition | undefined)

当开发者调用scrollBy接口进行页面滚动时，可以通过bypassVsyncCondition接口设置渲染流程跳过vsync（垂直同步）调度，直接触发绘制。该属性没有显式调用时，默认不跳过vsync调度。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 20

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名  | 类型                                  | 必填   | 说明                  |
| ---- | ------------------------------------- | ---- | --------------------- |
| condition | ArkTS-Dyn: [WebBypassVsyncCondition](./arkts-basic-components-web-e.md#webbypassvsynccondition20) <br/>ArkTS-Sta: [WebBypassVsyncCondition](./arkts-basic-components-web-e.md#webbypassvsynccondition20) \| undefined | 是    | 触发渲染流程跳过vsync调度的条件。 <br> 传入undefined或null时为NONE。|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    condition: WebBypassVsyncCondition = WebBypassVsyncCondition.SCROLLBY_FROM_ZERO_OFFSET;

    build() {
      Column() {
        Button('scrollBy')
          .onClick(() => {
            this.controller.scrollBy(0, 5);
          })
        Web({ src: 'www.example.com', controller: this.controller })
          .bypassVsyncCondition(this.condition)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  import { Web, Button, Column, Component, Entry, WebBypassVsyncCondition } from '@ohos.arkui.component';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);
    condition: WebBypassVsyncCondition = WebBypassVsyncCondition.SCROLLBY_FROM_ZERO_OFFSET;

    build() {
      Column() {
        Button('scrollBy')
          .onClick(() => {
            this.controller.scrollBy(0, 5);
          })
        Web({ src: 'www.example.com', controller: this.controller })
          .bypassVsyncCondition(this.condition)
      }
    }
  }
  ```

## enableNativeEmbedMode<sup>11+</sup>

ArkTS-Dyn: enableNativeEmbedMode(enabled: boolean)

ArkTS-Sta: enableNativeEmbedMode(enabled: boolean | undefined)

设置是否开启同层渲染功能。当该方法没有显式调用时，默认不开启同层渲染功能。

> **说明：**
>
> [registerNativeEmbedRule](#registernativeembedrule12)和[nativeEmbedOptions](#nativeembedoptions16)等接口依赖此属性开启时才生效。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 11

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名   | 类型                      | 必填   | 说明             |
| ----- | ---------------------------------------- | ---- | ---------------- |
| enabled |  ArkTS-Dyn: boolean <br/>ArkTS-Sta: boolean \|  undefined| 是    | 是否开启同层渲染功能。<br>true表示开启同层渲染功能，false表示不开启同层渲染功能。<br>ArkTS-Dyn：传入undefined或null时为false。 <br>ArkTS-Sta：传入undefined时为false。|

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';
  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .enableNativeEmbedMode(true)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Entry, Component, Web, Column } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';
  @Entry
  @Component
  struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);

  build() {
    Column() {
      Web({ src: 'www.example.com', controller: this.controller })
        .enableNativeEmbedMode(true)
      }
    }
  }
  ```
## forceDisplayScrollBar<sup>14+</sup>

ArkTS-Dyn: forceDisplayScrollBar(enabled: boolean)

ArkTS-Sta: forceDisplayScrollBar(enabled: boolean | undefined)


设置滚动条是否常驻。在常驻状态下，当页面大小超过一页时，滚动条出现且不消失。该属性没有显式调用时，默认设置滚动条不常驻。

全量展开模式下不支持滚动条常驻，即layoutMode为WebLayoutMode.FIT_CONTENT模式时，参数enabled为false。

> **说明：**
>
> - 该接口在当前应用的所有Web组件中全局生效。多个Web组件设置不同值时，以首次设置的值为准。
> - 建议使用[setScrollbarMode](./arkts-apis-webview-WebviewController.md#setscrollbarmode23)设置当前应用所有Web组件的滚动条模式。若同时调用setScrollbarMode接口，forceDisplayScrollBar接口设置不生效。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 14

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名  | 类型 | 必填 | 说明           |
| ------- | -------- | ---- | ------------------ |
| enabled | ArkTS-Dyn: boolean  <br/>ArkTS-Sta: boolean \|  undefined| 是   | 滚动条是否常驻。<br>true表示滚动条常驻，false表示滚动条不常驻。<br>当layoutMode为WebLayoutMode.FIT_CONTENT模式时，enabled参数强制为false，设置true也不生效。<br>ArkTS-Dyn：传入undefined或null时属性设置不生效。<br>ArkTS-Sta：传入undefined时属性设置不生效。 |


**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: $rawfile('index.html'), controller: this.controller })
          .forceDisplayScrollBar(true)
      }
    }
  }
  ```

  加载的html文件。
  ```html
  <!--index.html-->
  <!DOCTYPE html>
  <html>
  <head>
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
      <title>Demo</title>
      <style>
        body {
          width:2560px;
          height:2560px;
          padding-right:170px;
          padding-left:170px;
          border:5px solid blueviolet;
        }
      </style>
  </head>
  <body>
  Scroll Test
  </body>
  </html>
  ```
## registerNativeEmbedRule<sup>12+</sup>

ArkTS-Dyn: registerNativeEmbedRule(tag: string, type: string)

ArkTS-Sta: registerNativeEmbedRule(tag: string | undefined, type: string | undefined)

注册使用同层渲染的HTML标签名和类型。标签名仅支持使用<object\>和<embed\>。标签类型只能使用ASCII可显示字符。

若指定类型与W3C定义的<object\>或<embed\>标准类型重合，ArkWeb内核将其识别为非同层标签。

本接口同样受enableNativeEmbedMode接口控制，在未使能同层渲染时本接口无效。在不使用本接口的情况下，ArkWeb内核默认将"native/"前缀类型的<embed\>标签识别为同层标签。

具体使用详情请参考[同层渲染](../../web/web-same-layer.md#web页面中同层渲染输入框)指南。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 12

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名  | 类型   | 必填   | 说明             |
|------|--------| ---- |------------------|
| tag  | ArkTS-Dyn: string <br/>ArkTS-Sta: string \|  undefined| 是    | 标签名。             |
| type | ArkTS-Dyn: string <br/>ArkTS-Sta: string \|  undefined| 是   | 标签类型，内核使用前缀匹配此参数。 |

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';
  import { NodeController, BuilderNode, NodeRenderType, FrameNode, UIContext } from '@kit.ArkUI';

  declare class Params {
    text: string;
    width: number;
    height: number;
  }

  declare class NodeControllerParams {
    surfaceId: string;
    renderType: NodeRenderType;
    width: number;
    height: number;
  }

  class MyNodeController extends NodeController {
    private rootNode: BuilderNode<[Params]> | undefined | null;
    private surfaceId_: string = "";
    private renderType_: NodeRenderType = NodeRenderType.RENDER_TYPE_DISPLAY;
    private width_: number = 0;
    private height_: number = 0;

    setRenderOption(params: NodeControllerParams) {
      this.surfaceId_ = params.surfaceId;
      this.renderType_ = params.renderType;
      this.width_ = params.width;
      this.height_ = params.height;
    }

    makeNode(uiContext: UIContext): FrameNode | null {
      this.rootNode = new BuilderNode(uiContext, { surfaceId: this.surfaceId_, type: this.renderType_ });
      this.rootNode.build(wrapBuilder(ButtonBuilder), { text: "myButton", width: this.width_, height: this.height_ });
      return this.rootNode.getFrameNode();
    }

    postInputEvent(event: TouchEvent | MouseEvent | undefined): boolean {
      return this.rootNode?.postInputEvent(event) as boolean;
    }
  }

  @Component
  struct ButtonComponent {
    @Prop params: Params;
    @State bkColor: Color = Color.Red;

    build() {
      Column() {
        Button(this.params.text)
          .height(50)
          .width(200)
          .border({ width: 2, color: Color.Red })
          .backgroundColor(this.bkColor)
      }
      .width(this.params.width)
      .height(this.params.height)
    }
  }

  @Builder
  function ButtonBuilder(params: Params) {
    ButtonComponent({ params: params })
      .backgroundColor(Color.Green)
  }

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    private nodeController: MyNodeController = new MyNodeController();
    uiContext: UIContext = this.getUIContext();

    build() {
      Column() {
        Stack() {
          NodeContainer(this.nodeController)
          Web({ src: $rawfile('index.html'), controller: this.controller })
             // 配置同层渲染开关开启。
            .enableNativeEmbedMode(true)
             // 注册同层标签为<object>，类型为"native"前缀。
            .registerNativeEmbedRule("object", "native")
             // 获取<object>标签的生命周期变化数据。
            .onNativeEmbedLifecycleChange((object) => {
              if (object.status == NativeEmbedStatus.CREATE) {
                this.nodeController.setRenderOption({
                  surfaceId: object.surfaceId as string,
                  renderType: NodeRenderType.RENDER_TYPE_TEXTURE,
                  width: this.uiContext!.px2vp(object.info?.width),
                  height: this.uiContext!.px2vp(object.info?.height)
                });
                this.nodeController.rebuild();
              }
            })
        }
      }
    }
  }
  ```


  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'

  import { webview } from '@kit.ArkWeb';
  import { UIContext, $rawfile, Entry, Component, Web, Column, Button, State,
    TouchEvent, NodeController, BuilderNode, NodeRenderType, PropRef, FrameNode,
    Color, Stack, NodeContainer, NativeEmbedStatus, NativeEmbedDataInfo, wrapBuilder } from '@kit.ArkUI';

  export class Params {
    text: string = '';
    width: double = 0;
    height: double = 0;
  }

  export class NodeControllerParams {
    surfaceId: string = '';
    renderType: NodeRenderType = NodeRenderType.RENDER_TYPE_DISPLAY;
    width: double = 0;
    height: double = 0;
  }

  export class MyNodeController extends NodeController {
    private rootNode: BuilderNode<Params> | undefined | null;
    private surfaceId_: string = "";
    private renderType_: NodeRenderType = NodeRenderType.RENDER_TYPE_DISPLAY;
    private width_: double = 0;
    private height_: double = 0;

    setRenderOption(params: NodeControllerParams) {
      this.surfaceId_ = params.surfaceId;
      this.renderType_ = params.renderType;
      this.width_ = params.width;
      this.height_ = params.height;
    }

    makeNode(uiContext: UIContext): FrameNode | null {
      this.rootNode = new BuilderNode<Params>(uiContext, { surfaceId: this.surfaceId_, type: this.renderType_ });
      this.rootNode?.build(wrapBuilder(ButtonBuilder), { text: "myButton", width: this.width_, height: this.height_ });
      return this.rootNode?.getFrameNode() ?? null;
    }

    postInputEvent(event: TouchEvent): boolean {
      return this.rootNode?.postInputEvent(event) as boolean;
    }
  }

  @Component
  struct ButtonComponent {
    @PropRef params: Params;
    @State bkColor: Color = Color.Red;

    build() {
      Column() {
        Button(this.params.text)
          .height(50)
          .width(200)
          .border({ width: 2, color: Color.Red })
          .backgroundColor(this.bkColor)
      }
      .width(this.params.width)
      .height(this.params.height)
    }
  }

  @Builder
  function ButtonBuilder(params: Params) {
    ButtonComponent({ params: params })
      .backgroundColor(Color.Green)
  }

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    private nodeController: MyNodeController = new MyNodeController();
    uiContext: UIContext = this.getUIContext();

    build() {
      Column() {
        Stack() {
          NodeContainer(this.nodeController)
          Web({ src: $rawfile('index.html'), controller: this.controller })
             // 配置同层渲染开关开启。
            .enableNativeEmbedMode(true)
             // 注册同层标签为<object>，类型为"native"前缀。
            .registerNativeEmbedRule("object", "native")
             // 获取<object>标签的生命周期变化数据。
            .onNativeEmbedLifecycleChange((object: NativeEmbedDataInfo):void => {
              if (object.status == NativeEmbedStatus.CREATE) {
                this.nodeController.setRenderOption({
                  surfaceId: object.surfaceId as string,
                  renderType: NodeRenderType.RENDER_TYPE_TEXTURE,
                  width: this.uiContext!.px2vp(object.info?.width as int),
                  height: this.uiContext!.px2vp(object.info?.height as int)
                } as NodeControllerParams);
                this.nodeController.rebuild();
              }
            })
        }
      }
    }
  }
  ```

  加载的html文件。
  ```html
  <!--index.html-->
  <!DOCTYPE html>
  <html>
  <head>
      <title>同层渲染测试</title>
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
  </head>
  <body>
  <div>
      <div id="bodyId">
          <object id="nativeButton" type ="native/button" width="300" height="300" style="background-color:red">
          </object>
      </div>
  </div>
  </body>
  </html>
  ```
## defaultTextEncodingFormat<sup>12+</sup>

ArkTS-Dyn: defaultTextEncodingFormat(textEncodingFormat: string)

ArkTS-Sta: defaultTextEncodingFormat(textEncodingFormat: string | undefined)

设置网页的默认字符编码。当属性没有显式调用时，网页的默认字符编码为"UTF-8"。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 12

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名  | 类型   | 必填   | 说明                                     |
| ---- | ------ | ---- | ---------------------------------------- |
| textEncodingFormat | ArkTS-Dyn: string <br/>ArkTS-Sta: string \|  undefined| 是    | 默认字符编码。 <br>ArkTS-Dyn：传入null或undefined时为"UTF-8"。<br>ArkTS-Sta：传入undefined时为"UTF-8"。|

  **示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: $rawfile('index.html'), controller: this.controller })
          // 设置高
          .height(500)
          .defaultTextEncodingFormat("UTF-8")
          .javaScriptAccess(true)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { $rawfile, Entry, Component, Web, Column } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);

  build() {
    Column() {
      Web({ src: $rawfile('index.html'), controller: this.controller })
      // 设置高
        .height(500)
        .defaultTextEncodingFormat("UTF-8")
        .javaScriptAccess(true)
      }
    }
  }
  ```

  加载的html文件。
  ```html
  <!--index.html-->
  <!DOCTYPE html>
  <html>
  <head>
      <meta name="viewport" content="width=device-width" />
      <title>My test html5 page</title>
  </head>
  <body>
      <p>hello world, 你好世界!</p>
  </body>
  </html>
  ```
## metaViewport<sup>12+</sup>

ArkTS-Dyn: metaViewport(enabled: boolean)

ArkTS-Sta: metaViewport(enabled: boolean | undefined)

设置meta标签的viewport属性是否可用。当属性没有显式调用时，默认支持meta标签的viewport属性。

> **说明：**
>
> - 当前通过User-Agent中是否含有"Mobile"字段来判断是否开启前端HTML页面中meta标签的viewport属性。当User-Agent中不含有"Mobile"字段时，meta标签中viewport属性默认关闭，此时可通过显式设置metaViewport属性为true来覆盖关闭状态。

**系统能力：** SystemCapability.Web.Webview.Core

**设备行为差异：** 该接口在Phone、Wearable、TV设备中可正常调用，在PC/2in1设备中无效果，在Tablet设备中，设置为true或false均会解析meta标签viewport-fit属性。当`viewport-fit=cover`时，可通过CSS属性获取安全区域大小。

**ArkTS-Dyn起始版本：** 12

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型 | 必填 | 说明                         |
| ------ | -------- | ---- | -------------------------------- |
| enabled | ArkTS-Dyn: boolean  <br/>ArkTS-Sta: boolean \|  undefined| 是   | 是否支持meta标签的viewport属性。<br>true表示支持meta标签的viewport属性，将解析viewport属性，并根据viewport属性布局。<br>false表示不支持meta标签的viewport属性，将不解析viewport属性，进行默认布局。<br>ArkTS-Dyn：传入null或undefined时为true。<br>ArkTS-Sta：传入undefined时为true。 |

**示例：**

  ArkTS-Dyn示例：
```ts
// xxx.ets
import { webview } from '@kit.ArkWeb';

@Entry
@Component
struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController();

  build() {
    Column() {
      Web({ src: $rawfile('index.html'), controller: this.controller })
        .metaViewport(true)
    }
  }
}
```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { $rawfile, Entry, Component, Web, Column } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);

  build() {
    Column() {
      Web({ src: $rawfile('index.html'), controller: this.controller })
        .metaViewport(true)
      }
    }
  }
  ```

```html
<!--index.html-->
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body>
    <p>hello world, 你好世界!</p>
</body>
</html>
```

## textAutosizing<sup>12+</sup>

ArkTS-Dyn: textAutosizing(textAutosizing: boolean)

ArkTS-Sta: textAutosizing(textAutosizing: boolean | undefined)

设置Web组件是否开启文本字体大小自动调整。当属性没有显式调用时，Web组件默认开启文本字体大小自动调整。

文本字体大小自动调整生效后，对于字号过小的文本将自动加大字号至16px~32px，避免屏幕较小（默认视口宽度 < 980px）的设备因为缺少移动端适配出现字体过小的可读性问题。

> **说明：**
>
> - 文本字体大小自动调整生效需要满足的前置条件：
>   - 设备形态为：Phone、Tablet、Wearable、TV。
>   - Web组件视口宽度 < 980px。
>   - 页面文本量大，页面文本的字号*字符数 ≥ 3920。
>   - 前端无metaViewport设置，或metaViewport设置中无"width"和"initial-scale"属性。

**系统能力：** SystemCapability.Web.Webview.Core

**设备行为差异：** 该接口在PC/2in1设备中无效果，在其他设备中可正常调用。


**ArkTS-Dyn起始版本：** 12

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名  | 类型   | 必填   | 说明                                     |
| ---- | ------ | ---- | ---------------------------------------- |
| textAutosizing | ArkTS-Dyn: boolean <br/>ArkTS-Sta: boolean \|  undefined| 是    | 文本自动调整大小。<br>true表示文本自动调整大小，false表示文本不自动调整大小。 <br>ArkTS-Dyn：传入undefined或null时为true。<br>ArkTS-Sta：传入undefined时为true。|

  **示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .textAutosizing(false)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Entry, Component, Web, Column } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);

  build() {
    Column() {
      Web({ src: 'www.example.com', controller: this.controller })
        .textAutosizing(false)
      }
    }
  }
  ```
## enableNativeMediaPlayer<sup>12+</sup>

ArkTS-Dyn: enableNativeMediaPlayer(config: NativeMediaPlayerConfig)

ArkTS-Sta: enableNativeMediaPlayer(config: NativeMediaPlayerConfig | undefined)

开启[应用接管网页媒体播放功能](../../web/app-takeovers-web-media.md)。当属性没有显式调用时，默认不开启接管网页媒体播放功能。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 12

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名  | 类型   | 必填   | 说明 |
| ---- | ------ | ---- | ---------------------|
| config | ArkTS-Dyn: [NativeMediaPlayerConfig](./arkts-basic-components-web-i.md#nativemediaplayerconfig12)<br/>ArkTS-Sta: [NativeMediaPlayerConfig](./arkts-basic-components-web-i.md#nativemediaplayerconfig12) \|  undefined | 是    | 应用接管网页媒体播放功能的配置对象。包含以下属性：enable（boolean 类型，是否开启该功能，默认为 false），shouldOverlay（boolean 类型，当功能开启后，应用接管网页视频的播放器画面是否覆盖网页内容，默认为 false）。<br>ArkTS-Dyn：传入 undefined 或 null 时为`{enable: false, shouldOverlay: false}`。<br>ArkTS-Sta：传入 undefined 时为`{enable: false, shouldOverlay: false}`。|

  **示例：**

ArkTS-Dyn示例：

  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .enableNativeMediaPlayer({enable: true, shouldOverlay: false})
      }
    }
  }
  ```

ArkTS-Sta示例：

  ```ts
  // xxx.ets
  'use static'
  import { Web, Column, Component, Entry } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .enableNativeMediaPlayer({ enable: true, shouldOverlay: false })
      }
    }
  }
  ```

## onAdsBlocked<sup>12+</sup>

ArkTS-Dyn: onAdsBlocked(callback: OnAdsBlockedCallback)

ArkTS-Sta: onAdsBlocked(callback: OnAdsBlockedCallback | undefined)

一个页面发生广告过滤后，通过此回调接口通知过滤的详细信息。由于页面可能随时发生变化并不断产生网络请求，为了减少通知频次、降低对页面加载过程的影响，仅在页面加载完成时进行首次通知，此后发生的过滤将间隔1秒钟上报，无广告过滤则无通知。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 12

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名    | 类型   | 必填   | 说明                  |
| ------ | ------ | ---- | --------------------- |
| callback       |ArkTS-Dyn: [OnAdsBlockedCallback](./arkts-basic-components-web-t.md#onadsblockedcallback12)<br/>ArkTS-Sta: [OnAdsBlockedCallback](./arkts-basic-components-web-t.md#onadsblockedcallback12) \|  undefined| 是 | 广告过滤的回调。 |

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    @State totalAdsBlockCounts: number = 0;
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: 'https://www.example.com', controller: this.controller })
        .onAdsBlocked((details: AdsBlockedDetails) => {
          if (details) {
            console.info(' Blocked ' + details.adsBlocked.length + ' in ' + details.url);
            let adList: Array<string> = Array.from(new Set(details.adsBlocked));
            this.totalAdsBlockCounts += adList.length;
            console.info('Total blocked counts :' + this.totalAdsBlockCounts);
          }
        })
      }
    }
  }
  ```

ArkTS-Sta示例：
```ts
'use static'
import { Entry, Column, Component, Web, AdsBlockedDetails, State } from '@kit.ArkUI';
import { webview } from '@kit.ArkWeb';

@Entry
@Component
struct WebComponent {
  @State totalAdsBlockCounts: number = 0;
  controller: webview.WebviewController = new webview.WebviewController(undefined);

  build() {
    Column() {
      Web({ src: 'https://www.example.com', controller: this.controller })
        .onAdsBlocked((details: AdsBlockedDetails) => {
          if (details) {
            console.info(' Blocked ' + details.adsBlocked.length + ' in ' + details.url);
            let adList: Array<string> = Array.from(details.adsBlocked);
            this.totalAdsBlockCounts += adList.length;
            console.info('Total blocked counts :' + this.totalAdsBlockCounts);
          }
        })
    }
  }
}
```

## keyboardAvoidMode<sup>12+</sup>

ArkTS-Dyn: keyboardAvoidMode(mode: WebKeyboardAvoidMode)

ArkTS-Sta: keyboardAvoidMode(mode: WebKeyboardAvoidMode | undefined)

Web组件自定义软件键盘避让模式。若未显式调用该属性或入参值为undefined时，默认开启软件键盘避让行为。

当UIContext设置的键盘避让模式为[KeyboardAvoidMode.RESIZE](../apis-arkui/arkts-apis-uicontext-e.md#keyboardavoidmode11)模式时，该接口功能不生效。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 12

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名              | 类型                              | 必填   | 说明          |
| ------------------- | ------------------------------   | ------ | ------------- |
| mode | ArkTS-Dyn: [WebKeyboardAvoidMode](./arkts-basic-components-web-e.md#webkeyboardavoidmode12) <br/>ArkTS-Sta: [WebKeyboardAvoidMode](./arkts-basic-components-web-e.md#webkeyboardavoidmode12) \|  undefined| 是 | Web软键盘避让模式。<br>嵌套滚动场景下不推荐使用web软键盘避让，包括RESIZE_VISUAL与RESIZE_CONTENT。<br>默认值：`WebKeyboardAvoidMode.RESIZE_CONTENT`避让行为。|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State avoidMode: WebKeyboardAvoidMode = WebKeyboardAvoidMode.RESIZE_VISUAL;

    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
        .keyboardAvoidMode(this.avoidMode)
      }
    }
  }
  ```


ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { $rawfile, Web, State, Column, Component, Entry, WebKeyboardAvoidMode } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);
    @State avoidMode: WebKeyboardAvoidMode = WebKeyboardAvoidMode.RESIZE_VISUAL;

    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
          .keyboardAvoidMode(this.avoidMode)
      }
    }
  }
  ```

  加载的html文件。
  ```html
  <!--index.html-->
  <!DOCTYPE html>
  <html>
  <head>
    <title>测试网页</title>
  </head>
  <body>
    <input type="text" placeholder="Text">
  </body>
  </html>
  ```

## editMenuOptions<sup>12+</sup>

ArkTS-Dyn: editMenuOptions(editMenu: EditMenuOptions)

ArkTS-Sta: editMenuOptions(editMenu: EditMenuOptions | undefined)

设置Web组件自定义文本选择菜单。

> **说明：**
> 本接口与bindSelectionMenu功能类似，差异如下：
> - editMenuOptions：在系统默认菜单风格基础上添加扩展项，触发条件不变。
> - [bindSelectionMenu](#bindselectionmenu13)：完全自定义菜单风格和触发条件，由开发者定义。
> 两者不宜同时使用，建议根据自定义程度需求选择。

用户可以通过该属性设置自定义的文本菜单。

在[onCreateMenu](../apis-arkui/arkui-ts/ts-text-common.md#oncreatemenu12)中，可以修改、增加、删除菜单选项，如果希望不显示文本菜单，需要返回空数组。

在[onMenuItemClick](../apis-arkui/arkui-ts/ts-text-common.md#onmenuitemclick12)中，可以自定义菜单选项的回调函数。该函数在菜单选项被点击后触发，并根据返回值决定是否执行系统默认的回调。返回true不执行系统回调，返回false继续执行系统回调。

在[onPrepareMenu<sup>20+</sup>](../apis-arkui/arkui-ts/ts-text-common.md#属性-1)中，当文本选择区域变化后显示菜单之前触发该回调，可在该回调中进行修改、增加、删除菜单选项，实现动态更新菜单。

本接口在与[selectionMenuOptions<sup>(deprecated)</sup>](#selectionmenuoptionsdeprecated)同时使用时，会使selectionMenuOptions<sup>(deprecated)</sup>不生效。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 12

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名              | 类型                              | 必填   | 说明          |
| ------------------- | ------------------------------   | ------ | ------------- |
| editMenu | ArkTS-Dyn: [EditMenuOptions](../apis-arkui/arkui-ts/ts-text-common.md#editmenuoptions12) <br/>ArkTS-Sta: [EditMenuOptions](../apis-arkui/arkui-ts/ts-text-common.md#editmenuoptions12) \|  undefined| 是     | Web自定义文本菜单选项。<br>菜单项数量，及菜单的content大小、icon图标尺寸，与ArkUI [Menu](../apis-arkui/arkui-ts/ts-basic-components-menu.md)组件保持一致。<br>菜单中系统自带的id枚举值（[TextMenuItemId](../apis-arkui/arkui-ts/ts-text-common.md#textmenuitemid12)）在Web中仅支持CUT、COPY、PASTE、SELECT_ALL、TRANSLATE、SEARCH、AI_WRITER七项。<br>onMenuItemClick函数中textRange参数在Web中无意义，传入值为-1。|

**示例**

ArkTS-Dyn示例：

```ts
// xxx.ets
import { webview } from '@kit.ArkWeb';

let selectText:string = '';
class TestClass {
  setSelectText(param: String) {
    selectText = param.toString();
  }
}

@Entry
@Component
struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController();
  @State testObj: TestClass = new TestClass();

  onCreateMenu(menuItems: Array<TextMenuItem>): Array<TextMenuItem> {
    let items = menuItems.filter((menuItem) => {
      // 过滤用户需要的系统按键
      return (
        menuItem.id.equals(TextMenuItemId.CUT) ||
        menuItem.id.equals(TextMenuItemId.COPY) ||
        menuItem.id.equals((TextMenuItemId.PASTE)) ||
        menuItem.id.equals((TextMenuItemId.TRANSLATE)) ||
        menuItem.id.equals((TextMenuItemId.SEARCH)) ||
        menuItem.id.equals((TextMenuItemId.AI_WRITER))
      )
    });
    let customItem1: TextMenuItem = {
      content: 'customItem1',
      id: TextMenuItemId.of('customItem1'),
      icon: $r('app.media.icon')
    };
    let customItem2: TextMenuItem = {
      content: $r('app.string.customItem2'),
      id: TextMenuItemId.of('customItem2'),
      icon: $r('app.media.icon')
    };
    items.push(customItem1);// 在选项列表后添加新选项
    items.unshift(customItem2);// 在选项列表前添加选项

    return items;
  }

  onMenuItemClick(menuItem: TextMenuItem, textRange: TextRange): boolean {
    if (menuItem.id.equals(TextMenuItemId.CUT)) {
      // 用户自定义行为
      console.info("拦截 id：CUT")
      // 返回true表示拦截此菜单项，不执行系统默认的剪切操作
      return true;
    } else if (menuItem.id.equals(TextMenuItemId.COPY)) {
      // 用户自定义行为
      console.info("不拦截 id：COPY")
      // 返回false表示不拦截此菜单项，执行系统默认的复制操作
      return false;
    } else if (menuItem.id.equals(TextMenuItemId.of('customItem1'))) {
      // 用户自定义行为
      console.info("拦截 id：customItem1")
      return true;// 用户自定义菜单选项返回true时点击后不关闭菜单，返回false时关闭菜单
    } else if (menuItem.id.equals((TextMenuItemId.of($r('app.string.customItem2'))))){
      // 用户自定义行为
      console.info("拦截 id：app.string.customItem2")
      return true;
    }
    return false;// 返回默认值false
  }

   onPrepareMenu = (menuItems: Array<TextMenuItem>) => {
    let item1: TextMenuItem = {
      content: 'prepare1',
      id: TextMenuItemId.of('prepareMenu1'),
    };
    let item2: TextMenuItem = {
      content: 'prepare2' + selectText,
      id: TextMenuItemId.of('prepareMenu2'),
    };
    menuItems.push(item1);// 在选项列表后添加新选项
    menuItems.unshift(item2);// 在选项列表前添加选项

    return menuItems;
  }

  @State EditMenuOptions: EditMenuOptions =
    { onCreateMenu: this.onCreateMenu, onMenuItemClick: this.onMenuItemClick, onPrepareMenu:this.onPrepareMenu }

  build() {
    Column() {
      Web({ src: $rawfile("index.html"), controller: this.controller })
        .editMenuOptions(this.EditMenuOptions)
        .javaScriptProxy({
          object: this.testObj,
          name: "testObjName",
          methodList: ["setSelectText"],
          controller: this.controller,
        })
    }
  }
}
```

ArkTS-Sta示例：

```ts
// xxx.ets
'use static'
import { $rawfile, Web, Column, Component, Entry, State, Menu, $r } from '@kit.ArkUI';
import { webview } from '@kit.ArkWeb';
import { MenuItem, TextMenuItem, TextMenuItemId, TextRange, EditMenuOptions } from '@kit.ArkUI';

let selectText: string = '';
class TestClass {
  setSelectText(param: String) {
    selectText = param.toString();
  }
}

@Entry
@Component
struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);
  @State testObj: TestClass = new TestClass();

  onCreateMenu(menuItems: Array<TextMenuItem>): Array<TextMenuItem> {
    let items = menuItems.filter((menuItem) => {
      // 过滤用户需要的系统按键。
      return (
        menuItem.id.equals(TextMenuItemId.CUT) ||
        menuItem.id.equals(TextMenuItemId.COPY) ||
        menuItem.id.equals((TextMenuItemId.PASTE)) ||
        menuItem.id.equals((TextMenuItemId.TRANSLATE)) ||
        menuItem.id.equals((TextMenuItemId.SEARCH)) ||
        menuItem.id.equals((TextMenuItemId.AI_WRITER))
      )
    });
    let customItem1: TextMenuItem = {
      content: 'customItem1',
      id: TextMenuItemId.of('customItem1'),
      icon: $r('app.media.icon')
    };
    let customItem2: TextMenuItem = {
      content: $r('app.string.customItem2'),
      id: TextMenuItemId.of('customItem2'),
      icon: $r('app.media.icon')
    };
    items.push(customItem1); // 在选项列表后添加新选项。
    items.unshift(customItem2); // 在选项列表前添加选项。

    return items;
  }

  onMenuItemClick(menuItem: TextMenuItem, textRange: TextRange): boolean {
    if (menuItem.id.equals(TextMenuItemId.CUT)) {
      // 用户自定义行为。
      console.info("拦截 id：CUT")
      // 返回true表示拦截此菜单项，不执行系统默认的剪切操作
      return true;
    } else if (menuItem.id.equals(TextMenuItemId.COPY)) {
      // 用户自定义行为。
      console.info("不拦截 id：COPY")
      // 返回false表示不拦截此菜单项，执行系统默认的复制操作
      return false;
    } else if (menuItem.id.equals(TextMenuItemId.of('customItem1'))) {
      // 用户自定义行为。
      console.info("拦截 id：customItem1")
      return true; // 用户自定义菜单选项返回true时点击后不关闭菜单，返回false时关闭菜单。
    } else if (menuItem.id.equals(TextMenuItemId.of('customItem2'))) {
      // 用户自定义行为。
      console.info("拦截 id：app.string.customItem2")
      return true;
    }
    return false; // 返回默认值false。
  }

  @State EditMenuOptions: EditMenuOptions = {
    onCreateMenu: (items: Array<TextMenuItem>) => this.onCreateMenu(items),
    onMenuItemClick: (item: TextMenuItem, range: TextRange) => this.onMenuItemClick(item, range),
  } as EditMenuOptions;

  build() {
    Column() {
      Web({ src: $rawfile("index.html"), controller: this.controller })
        .editMenuOptions(this.EditMenuOptions)
        .javaScriptProxy({
          jsObject: this.testObj,
          name: "testObjName",
          methodList: ["setSelectText"],
          controller: this.controller,
        })
    }
  }
}
```

 加载的html文件。
```html
<!--index.html-->
<!DOCTYPE html>
<html>
  <head>
      <title>测试网页</title>
  </head>
  <body>
    <h1>editMenuOptions Demo</h1>
    <span>edit menu options</span>
    <script>
      document.addEventListener('selectionchange', () => {
        var selection = window.getSelection();
        if (selection.rangeCount > 0) {
          var selectedText = selection.toString();
          testObjName.setSelectText(selectedText);
        }
      });
  </script>
  </body>
</html>
```

## enableHapticFeedback<sup>13+</sup>

ArkTS-Dyn: enableHapticFeedback(enabled: boolean)

ArkTS-Sta: enableHapticFeedback(enabled: boolean | undefined)

设置Web组件长按文本选择是否开启振动。需配置"ohos.permission.VIBRATE"。该属性没有显式调用时，默认开启振动。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 13

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名     | 类型        | 必填   | 说明 |
| --------- | ---------   | ------ | ------------- |
| enabled   | ArkTS-Dyn: boolean <br/>ArkTS-Sta: boolean \|  undefined| 是  | 是否开启振动。<br>true表示开启振动，false表示不开启振动。<br>ArkTS-Dyn：传入undefined或null时保持默认值，即开启振动。<br>ArkTS-Sta：传入undefined时保持默认值，即开启振动。 |

**示例：**

ArkTS-Dyn示例：
```ts
// xxx.ets
import { webview } from '@kit.ArkWeb';

@Entry
@Component
struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController();

  build() {
    Column() {
      Web({ src: $rawfile("index.html"), controller: this.controller })
      .enableHapticFeedback(true)
    }
  }
}
```

ArkTS-Sta示例：
```ts
// xxx.ets
'use static'
import { $rawfile, Web, Column, Component, Entry } from '@kit.ArkUI';
import { webview } from '@kit.ArkWeb';

@Entry
@Component
struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);

  build() {
    Column() {
      Web({ src: $rawfile("index.html"), controller: this.controller })
        .enableHapticFeedback(true)
    }
  }
}
```

 加载的html文件。
```html
<!--index.html-->
<!DOCTYPE html>
<html>
  <head>
      <title>测试网页</title>
  </head>
  <body>
    <h1>enableHapticFeedback Demo</h1>
    <span>enable haptic feedback</span>
  </body>
</html>
```

## bindSelectionMenu<sup>13+</sup>

ArkTS-Dyn: bindSelectionMenu(elementType: WebElementType, content: CustomBuilder, responseType: WebResponseType, options?: SelectionMenuOptionsExt)

ArkTS-Sta: bindSelectionMenu(elementType: WebElementType | undefined, content: CustomBuilder | undefined, responseType: WebResponseType | undefined, options?: SelectionMenuOptionsExt | undefined)

设置自定义选择菜单。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 13

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名       | 类型                             | 必填 | 说明                                |
| ------------ | ------------------------------- | ---- | ----------------------------------- |
| elementType     | ArkTS-Dyn: [WebElementType](./arkts-basic-components-web-e.md#webelementtype13)<br/>ArkTS-Sta: [WebElementType](./arkts-basic-components-web-e.md#webelementtype13) \|  undefined| 是   | 菜单的类型。   |
| content      | ArkTS-Dyn: [CustomBuilder](../apis-arkui/arkui-ts/ts-types.md#custombuilder8) <br/>ArkTS-Sta: [CustomBuilder](../apis-arkui/arkui-ts/ts-types.md#custombuilder8) \|  undefined| 是   | 菜单的内容。   |
| responseType | ArkTS-Dyn: [WebResponseType](./arkts-basic-components-web-e.md#webresponsetype13)<br/>ArkTS-Sta: [WebResponseType](./arkts-basic-components-web-e.md#webresponsetype13) \|  undefined| 是   | 菜单的响应类型。 |
| options      | ArkTS-Dyn: [SelectionMenuOptionsExt](./arkts-basic-components-web-i.md#selectionmenuoptionsext13)<br/>ArkTS-Sta: [SelectionMenuOptionsExt](./arkts-basic-components-web-i.md#selectionmenuoptionsext13) \|  undefined| 否   | 菜单的选项。传入undefined或null时使用默认配置。|

**示例：**

ArkTS-Dyn示例：
```ts
// xxx.ets
import { webview } from '@kit.ArkWeb';
import { pasteboard } from '@kit.BasicServicesKit';
import { BusinessError } from '@kit.BasicServicesKit';

interface PreviewBuilderParam {
  width: number;
  height: number;
  url:Resource | string | undefined;
}

interface PreviewBuilderParamForImage {
  previewImage: Resource | string | undefined;
  width: number;
  height: number;
}


@Builder function PreviewBuilderGlobalForImage($$: PreviewBuilderParamForImage) {
  Column() {
    Image($$.previewImage)
      .objectFit(ImageFit.Fill)
      .autoResize(true)
  }.width($$.width).height($$.height)
}

@Entry
@Component
struct SelectionMenuLongPress {
  controller: webview.WebviewController = new webview.WebviewController();
  previewController: webview.WebviewController = new webview.WebviewController();
  @Builder PreviewBuilder($$: PreviewBuilderParam){
    Column() {
      Stack(){
        Text("") // 可选择是否展示url
          .padding(5)
          .width('100%')
          .textAlign(TextAlign.Start)
          .backgroundColor(Color.White)
          .copyOption(CopyOptions.LocalDevice)
          .maxLines(1)
          .textOverflow({overflow:TextOverflow.Ellipsis})
        Progress({ value: this.progressValue, total: 100, type: ProgressType.Linear }) // 展示进度条
          .style({ strokeWidth: 3, enableSmoothEffect: true })
          .backgroundColor(Color.White)
          .opacity(this.progressVisible?1:0)
          .backgroundColor(Color.White)
      }.alignContent(Alignment.Bottom)
      Web({src:$$.url,controller: new webview.WebviewController()})
        .javaScriptAccess(true)
        .fileAccess(true)
        .onlineImageAccess(true)
        .imageAccess(true)
        .domStorageAccess(true)
        .onPageBegin(()=>{
          this.progressValue = 0;
          this.progressVisible = true;
        })
        .onProgressChange((event)=>{
          this.progressValue = event.newProgress;
        })
        .onPageEnd(()=>{
          this.progressVisible = false;
        })
        .hitTestBehavior(HitTestMode.None) // 使预览Web不响应手势
    }.width($$.width).height($$.height) // 设置预览宽高
  }

  private result: WebContextMenuResult | undefined = undefined;
  @State previewImage: Resource | string | undefined = undefined;
  @State previewWidth: number = 1;
  @State previewHeight: number = 1;
  @State previewWidthImage: number = 1;
  @State previewHeightImage: number = 1;
  @State linkURL:string = "";
  @State progressValue:number = 0;
  @State progressVisible:boolean = true;
  uiContext: UIContext = this.getUIContext();
  enablePaste = false;

  clearSelection() {
    try {
      this.controller.runJavaScript(
        'clearSelection()',
        (error, result) => {
          if (error) {
            console.error(`run clearSelection JavaScript error, ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}`);
            return;
          }
          if (result) {
            console.info(`The clearSelection() return value is: ${result}`);
          }
        });
    } catch (error) {
      console.error(`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}`);
    }
  }


  @Builder
  LinkMenuBuilder() {
    Menu() {
      MenuItem({ content: '复制链接', })
        .onClick(() => {
          const pasteboardData = pasteboard.createData(pasteboard.MIMETYPE_TEXT_PLAIN, this.linkURL);
          const systemPasteboard = pasteboard.getSystemPasteboard();
          systemPasteboard.setData(pasteboardData);
        })
      MenuItem({content:'打开链接'})
        .onClick(()=>{
          this.controller.loadUrl(this.linkURL);
        })
    }
  }
  @Builder
  ImageMenuBuilder() {
    Menu() {
      MenuItem({ content: '复制图片', })
        .onClick(() => {
          this.result?.copyImage();
          this.result?.closeContextMenu();
        })
    }
  }
  @Builder
  TextMenuBuilder() {
    Menu() {
      MenuItem({ content: '复制', })
        .onClick(() => {
          try {
            this.controller.runJavaScript(
              'copySelectedText()',
              (error, result) => {
                if (error) {
                  console.error(`run copySelectedText JavaScript error, ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}`);
                  return;
                }
                if (result) {
                  console.info(`The copySelectedText() return value is: ${result}`);
                }
              });
          } catch (error) {
            console.error(`Failed to clear selection. Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
          }
          this.clearSelection()
        }).backgroundColor(Color.Pink)
    }
  }
  build() {
    Column() {
      Web({ src: $rawfile("index.html"), controller: this.controller })
        .javaScriptAccess(true)
        .fileAccess(true)
        .onlineImageAccess(true)
        .imageAccess(true)
        .domStorageAccess(true)
        .bindSelectionMenu(WebElementType.TEXT, this.TextMenuBuilder, WebResponseType.LONG_PRESS,
          {
            onAppear: () => {},
            onDisappear: () => {},
            menuType: MenuType.SELECTION_MENU,
          })
        .bindSelectionMenu(WebElementType.LINK, this.LinkMenuBuilder, WebResponseType.LONG_PRESS,
          {
            onAppear: () => {},
            onDisappear: () => {
              this.result?.closeContextMenu();
            },
            preview: this.PreviewBuilder({
              width: 500,
              height: 400,
              url:this.linkURL
            }),
            menuType: MenuType.PREVIEW_MENU
          })
        .bindSelectionMenu(WebElementType.IMAGE, this.ImageMenuBuilder, WebResponseType.LONG_PRESS,
          {
            onAppear: () => {},
            onDisappear: () => {
              this.result?.closeContextMenu();
            },
            preview: PreviewBuilderGlobalForImage({
              previewImage: this.previewImage,
              width: this.previewWidthImage,
              height: this.previewHeightImage,
            }),
            menuType: MenuType.PREVIEW_MENU,
          })
        .zoomAccess(true)
        .onContextMenuShow((event) => {
          if (event) {
            this.result = event.result;
            this.previewWidthImage = this.uiContext!.px2vp(event.param.getPreviewWidth());
            this.previewHeightImage = this.uiContext!.px2vp(event.param.getPreviewHeight());
            if (event.param.getSourceUrl().indexOf("resource://rawfile/") == 0) {
              this.previewImage = $rawfile(event.param.getSourceUrl().substring(19));
            } else {
              this.previewImage = event.param.getSourceUrl();
            }
            this.linkURL = event.param.getLinkUrl()
            // 返回true表示拦截系统默认的上下文菜单，使用自定义菜单
            return true;
          }
          return false;
        })
    }

  }
  // 侧滑返回
  onBackPress(): boolean | void {
    if (this.controller.accessStep(-1)) {
      this.controller.backward();
      return true;
    } else {
      return false;
    }
  }
}
```


ArkTS-Sta示例：
```ts
'use static'
import { webview } from '@kit.ArkWeb';
import { BusinessError } from '@kit.BasicServicesKit';
import { $rawfile, Web, Column, Component, Entry, Image, ImageFit, Builder, State, Menu, Color, Stack, Text } from '@kit.ArkUI';
import { UIContext } from '@ohos.arkui.UIContext';
import { MenuItem, Resource, WebElementType, WebResponseType, MenuType, WebContextMenuResult } from '@kit.ArkUI';
import { MenuItemOptions, DrawableDescriptor, ImageContent, PixelMap, HitTestMode } from '@kit.ArkUI';
import { OnContextMenuShowEvent, $$, TextAlign, CopyOptions, Progress, Alignment, TextOverflow, ProgressType } from '@kit.ArkUI';
import pasteboard from '@ohos.pasteboard';

interface PreviewBuilderParam {
  width: number;
  height: number;
  url:Resource | string;
}

interface PreviewBuilderParamForImage {
  previewImage: PixelMap | DrawableDescriptor | ImageContent | String | Resource;
  width: number;
  height: number;
}

@Entry
@Component
struct SelectionMenuLongPress {
  controller: webview.WebviewController = new webview.WebviewController(undefined);
  previewController: webview.WebviewController = new webview.WebviewController(undefined);
  @Builder PreviewBuilder($$: PreviewBuilderParam){
    Column() {
      Stack(){
        Text("") // 可选择是否展示url
          .padding(5)
          .width('100%')
          .textAlign(TextAlign.Start)
          .backgroundColor(Color.White)
          .copyOption(CopyOptions.LocalDevice)
          .maxLines(1)
          .textOverflow({overflow:TextOverflow.Ellipsis})
          Progress({ value: this.progressValue, total: 100, type: ProgressType.Linear }) // 展示进度条
          .backgroundColor(Color.White)
          .opacity(this.progressVisible?1:0)
          .backgroundColor(Color.White)
      }.alignContent(Alignment.Bottom)
      Web({src:$$.url,controller: new webview.WebviewController()})
        .javaScriptAccess(true)
        .fileAccess(true)
        .onlineImageAccess(true)
        .imageAccess(true)
        .domStorageAccess(true)
        .onPageBegin(()=>{
          this.progressValue = 0;
          this.progressVisible = true;
        })
        .onProgressChange((event)=>{
          this.progressValue = event.newProgress;
        })
        .onPageEnd(()=>{
          this.progressVisible = false;
        })
        .hitTestBehavior(HitTestMode.None) // 使预览Web不响应手势
    }.width($$.width).height($$.height) // 设置预览宽高
  }

  private result: WebContextMenuResult | undefined = undefined;
  @State previewImage: PixelMap | DrawableDescriptor | ImageContent | String | Resource = '';
  @State previewWidth: number = 1;
  @State previewHeight: number = 1;
  @State previewWidthImage: number = 1;
  @State previewHeightImage: number = 1;
  @State linkURL:string = "";
  @State progressValue:number = 0;
  @State progressVisible:boolean = true;
  uiContext: UIContext = this.getUIContext();

  clearSelection() {
    try {
      this.controller.runJavaScript(
        'clearSelection()',
        (error, result) => {
          if (error) {
            console.error(`run clearSelection JavaScript error, ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}`);
            return;
          }
          if (result) {
            console.info(`The clearSelection() return value is: ${result}`);
          }
        });
    } catch (error) {
      console.error(`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}`);
    }
  }

  @Builder PreviewBuilderGlobalForImage($$: PreviewBuilderParamForImage) {
    Column() {
      Image($$.previewImage)
        .objectFit(ImageFit.Fill)
        .autoResize(true)
    }.width($$.width).height($$.height)
  }

  @Builder
  LinkMenuBuilder() {
    Menu() {
      MenuItem({ content: '复制链接', } as MenuItemOptions)
        .onClick(() => {
          const pasteboardData = pasteboard.createData(pasteboard.MIMETYPE_TEXT_PLAIN, this.linkURL);
          const systemPasteboard = pasteboard.getSystemPasteboard();
          systemPasteboard.setData(pasteboardData);
        })
      MenuItem({content:'打开链接'} as MenuItemOptions)
        .onClick(()=>{
          this.controller.loadUrl(this.linkURL);
        })
    }
  }
  @Builder
  ImageMenuBuilder() {
    Menu() {
      MenuItem({ content: '复制图片', } as MenuItemOptions)
        .onClick(() => {
          this.result?.copyImage();
          this.result?.closeContextMenu();
        })
    }
  }
  @Builder
  TextMenuBuilder() {
    Menu() {
      MenuItem({ content: '复制', } as MenuItemOptions)
        .onClick(() => {
          try {
            this.controller.runJavaScript(
              'copySelectedText()',
              (error, result) => {
                if (error) {
                  console.error(`run copySelectedText JavaScript error, ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}`);
                  return;
                }
                if (result) {
                  console.info(`The copySelectedText() return value is: ${result}`);
                }
              });
          } catch (error) {
            console.error(`Failed to clear selection. Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
          }
          this.clearSelection()
        }).backgroundColor(Color.Pink)
    }
  }
  build() {
    Column() {
      Web({ src: $rawfile("index.html"), controller: this.controller })
        .javaScriptAccess(true)
        .fileAccess(true)
        .onlineImageAccess(true)
        .imageAccess(true)
        .domStorageAccess(true)
        .bindSelectionMenu(WebElementType.TEXT, this.TextMenuBuilder, WebResponseType.LONG_PRESS,
          {
            onAppear: () => {},
            onDisappear: () => {},
            menuType: MenuType.SELECTION_MENU,
          })
        .bindSelectionMenu(WebElementType.LINK, this.LinkMenuBuilder, WebResponseType.LONG_PRESS,
          {
            onAppear: () => {},
            onDisappear: () => {
              this.result?.closeContextMenu();
            },
            preview: () => {
              this.PreviewBuilder({
                width: 500,
                height: 400,
                url: this.linkURL
              })
            },
            menuType: MenuType.PREVIEW_MENU
          })
        .bindSelectionMenu(WebElementType.IMAGE, this.ImageMenuBuilder, WebResponseType.LONG_PRESS,
          {
            onAppear: () => {},
            onDisappear: () => {
              this.result?.closeContextMenu();
            },
            preview: () => {
              this.PreviewBuilderGlobalForImage({
                previewImage: this.previewImage,
                width: this.previewWidthImage,
                height: this.previewHeightImage,
              })
            },
            menuType: MenuType.PREVIEW_MENU
          })
        .zoomAccess(true)
        .onContextMenuShow((event) => {
          if (event) {
            this.result = event.result;
            this.previewWidthImage = this.uiContext!.px2vp(event.param.getPreviewWidth());
            this.previewHeightImage = this.uiContext!.px2vp(event.param.getPreviewHeight());
            if (event.param.getSourceUrl().indexOf("resource://rawfile/") == 0) {
              this.previewImage = $rawfile(event.param.getSourceUrl().substring(19));
            } else {
              this.previewImage = event.param.getSourceUrl();
            }
            this.linkURL = event.param.getLinkUrl()
            // 返回true表示拦截系统默认的上下文菜单，使用自定义菜单
            return true;
          }
          return false;
        })
    }

  }
  // 侧滑返回
  onBackPress(): boolean {
    if (this.controller.accessStep(-1)) {
      this.controller.backward();
      return true;
    } else {
      return false;
    }
  }
}
```

 加载的html文件。
```html
<!--index.html-->
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>长按复制文本</title>
    <style>
        .container {
            background-color: white;
            padding: 30px;
            margin: 20px 0;
        }

        .context {
            line-height: 1.8;
            font-size: 18px;
        }

        .context span {
            border-radius: 8px;
            background-color: #f8f9fa;
        }

        .context a {
            color: #3498db;
            text-decoration: none;
            font-size: 18px;
            font-weight: 600;
            padding: 12px 24px;
            border: 2px solid #3498db;
            border-radius: 30px;
            display: inline-block;
            position: relative;
            overflow: hidden;
            margin-bottom: 20px;
        }

        .context img {
            max-width: 100%;
            height: auto;
            display: block;
            margin-bottom: 20px;
        }

        .context:hover img {
            transform: scale(1.05);
        }
    </style>
</head>
<body>
<div class="container">

    <div class="context">
        <!--img.png为html同目录下图片-->
        <img src="img.png">
    </div>

    <div class="context">
        <a  href="https://www.example.com">长按链接唤起菜单</a>
    </div>

    <div class="context">
        <span>在这个数字时代，文本复制功能变得日益重要。无论是引用名言、保存重要信息，还是分享有趣的内容，复制文本都是我们日常操作的一部分。</span>
    </div>

</div>
<br>

<script>
    function copySelectedText() {
        const selectedText = window.getSelection().toString();
        if (selectedText.length > 0) {
            // 使用Clipboard API复制文本
            navigator.clipboard.writeText(selectedText)
                .then(() => {
                    showNotification();
                })
                .catch(err => {
                    console.error('复制失败:', err);
                });
        }
    }
     function clearSelection() {
        if (window.getSelection) {
            window.getSelection().removeAllRanges();
        }
    }
</script>
  </body>
</html>
```

## blurOnKeyboardHideMode<sup>14+</sup>

ArkTS-Dyn: blurOnKeyboardHideMode(mode: BlurOnKeyboardHideMode)

ArkTS-Sta: blurOnKeyboardHideMode(mode: BlurOnKeyboardHideMode | undefined)

设置当软键盘收起时Web元素失焦模式。若未显式调用该属性或入参值为undefined时，默认按[BlurOnKeyboardHideMode.SILENT](./arkts-basic-components-web-e.md#bluronkeyboardhidemode14)模式处理。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 14

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名  | 类型                                    | 必填   | 说明               |
| ---- | --------------------------------------- | ---- | ------------------ |
| mode | ArkTS-Dyn: [BlurOnKeyboardHideMode](./arkts-basic-components-web-e.md#bluronkeyboardhidemode14) <br/>ArkTS-Sta: [BlurOnKeyboardHideMode](./arkts-basic-components-web-e.md#bluronkeyboardhidemode14) \|  undefined| 是    | 设置当软键盘收起时Web元素失焦关闭或开启。默认值：`BlurOnKeyboardHideMode.SILENT`。|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State blurMode: BlurOnKeyboardHideMode = BlurOnKeyboardHideMode.BLUR;
    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
          .blurOnKeyboardHideMode(this.blurMode)
      }
    }
  }
  ```

ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { $rawfile, Web, Column, Component, Entry, BlurOnKeyboardHideMode, State } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);
    @State blurMode: BlurOnKeyboardHideMode = BlurOnKeyboardHideMode.BLUR;

    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
          .blurOnKeyboardHideMode(this.blurMode)
      }
    }
  }
  ```

 加载的html文件。
```html
<!--index.html-->
<!DOCTYPE html>
<html>
  <head>
      <title>测试网页</title>
  </head>
  <body>
    <h1>blurOnKeyboardHideMode Demo</h1>
    <input type="text" id="input_a">
    <script>
      const inputElement = document.getElementById('input_a');
      inputElement.addEventListener('blur', function() {
        console.info('Input has lost focus');
      });
    </script>
  </body>
</html>
```

## enableFollowSystemFontWeight<sup>18+</sup>

ArkTS-Dyn: enableFollowSystemFontWeight(follow: boolean)

ArkTS-Sta: enableFollowSystemFontWeight(follow: boolean | undefined)

设置Web组件是否开启字重跟随系统设置变化。当属性没有显式调用时，Web组件默认字重不跟随系统设置变化。

> **说明：**
>
> 目前该能力只支持前端文本元素跟随变化，暂不支持canvas元素、内嵌docx和pdf格式中的文本跟随变化。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 18

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名       | 类型                             | 必填 | 说明                                |
| ------------ | ------------------------------- | ---- | ----------------------------------- |
| follow | ArkTS-Dyn: boolean <br/>ArkTS-Sta: boolean \|  undefined| 是    | 设置Web组件是否开启字重跟随系统设置变化。<br>true表示字重跟随系统设置中的字体粗细变化，系统设置改变时字重跟随变化。false表示字重不再跟随系统设置中的字体粗细变化，系统设置改变时维持当前字重不变。<br>ArkTS-Dyn：传入undefined或null时为false。<br>ArkTS-Sta：传入undefined时为false。 |

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    build() {
      Column() {
        Web({ src: "www.example.com", controller: this.controller })
          .enableFollowSystemFontWeight(true)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Entry, Component, Web, Column } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);
    build() {
      Column() {
        Web({ src: "www.example.com", controller: this.controller })
          .enableFollowSystemFontWeight(true)
      }
    }
  }
  ```

## optimizeParserBudget<sup>15+</sup>

ArkTS-Dyn: optimizeParserBudget(optimizeParserBudget: boolean)

ArkTS-Sta: optimizeParserBudget(optimizeParserBudget: boolean | undefined)

设置是否开启分段解析HTML优化。当属性没有显式调用时，默认使用解析时间作为HTML分段解析的分段点。

ArkWeb内核在解析HTML文档结构时采取分段解析策略，旨在避免过多占用主线程资源，并使网页具有渐进式加载能力。ArkWeb内核默认使用解析时间作为分段点，当单次解析时间超过阈值时，会中断解析，随后进行布局和渲染操作。

开启优化后，ArkWeb内核将不仅检查解析时间是否超出限制，还会额外判断解析的Token（HTML文档的最小解析单位，例如`<div>`、`attr="xxx"`等）数量是否超过内核规定的阈值，并下调此阈值。当页面的FCP（First Contentful Paint 首次内容绘制）触发时会恢复成默认的中断判断逻辑。这将使得网页在FCP到来之前的解析操作更频繁，从而提高首帧内容被提前解析完成并进入渲染阶段的可能性，同时有效缩减首帧渲染的工作量，最终实现FCP时间提前。

由于页面的FCP触发时会恢复成默认分段解析逻辑，因此分段解析HTML优化仅对每个Web组件加载的首个页面生效。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 15

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名        | 类型    | 必填   | 说明                   |
| ---------- | ------- | ---- | ---------------------- |
| optimizeParserBudget | ArkTS-Dyn: boolean<br/>ArkTS-Sta: boolean \|  undefined | 是    | 设置开启分段解析HTML优化。<br>true表示使用解析个数代替解析时间作为HTML分段解析的分段点，并减少每段解析的个数上限。false表示使用解析时间作为HTML分段解析的分段点。<br>ArkTS-Dyn：传入undefined或null时为false。<br>ArkTS-Sta：传入undefined时为false。|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController()
    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .optimizeParserBudget(true)
      }
    }
  }
  ```

ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { webview } from '@kit.ArkWeb';
  import { Web, Column, Component, Entry } from '@kit.ArkUI';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined)
    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .optimizeParserBudget(true)
      }
    }
  }
  ```

## enableWebAVSession<sup>18+</sup>

ArkTS-Dyn: enableWebAVSession(enabled: boolean)

ArkTS-Sta: enableWebAVSession(enabled: boolean | undefined)

设置是否支持应用对接到播控中心。当属性没有显式设置时，默认支持应用对接到播控中心。

> **说明：**
>
> - 当enabled为false时，Web音视频不接入播控中心。若应用退至后台后，网页音频继续播放，Web组件代理申请AUDIO_PLAYBACK类型长时任务。API版本26.0.0及以上，系统会在通知栏显示对应的[长时任务](../../task-management/continuous-task.md)通知；删除该通知会停止对应的长时任务。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 18

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名  | 类型 | 必填 | 说明           |
| ------- | -------- | ---- | ------------------ |
| enabled | ArkTS-Dyn: boolean<br/>ArkTS-Sta: boolean \|  undefined | 是   | 设置是否支持应用对接到播控中心。<br>true表示支持应用对接到播控中心，false表示不支持应用对接到播控中心。<br>ArkTS-Dyn：传入undefined或null时为true。<br>ArkTS-Sta：传入undefined时为true。|

**示例：**

ArkTS-Dyn示例：

  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    build() {
      Column() {
        Web({ src: $rawfile('index.html'), controller: this.controller })
          .enableWebAVSession(true)
      }
    }
  }
  ```

ArkTS-Sta示例：

  ```ts
  // xxx.ets
  'use static'
  import { $rawfile, Web, Column, Component, Entry } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: $rawfile('index.html'), controller: this.controller })
          .enableWebAVSession(true)
      }
    }
  }
  ```

  加载的html文件。
  ```html
  <!--index.html-->
  <!DOCTYPE html>
  <html>
  <head>
      <title>视频播放页面</title>
  </head>
  <body>
      <h1>视频播放</h1>
      <video id="testVideo" controls>
          <!--在resources的rawfile目录中放置任意一个mp4媒体文件，并将其命名为example.mp4-->
          <source src="example.mp4" type="video/mp4">
      </video>
  </body>
  </html>
  ```

## nativeEmbedOptions<sup>16+</sup>

ArkTS-Dyn: nativeEmbedOptions(options?: EmbedOptions)

ArkTS-Sta: nativeEmbedOptions(options?: EmbedOptions | undefined)

设置同层渲染相关配置，该属性仅在[enableNativeEmbedMode](#enablenativeembedmode11)开启时生效，不支持动态修改。当属性没有显式调用时，默认为`{supportDefaultIntrinsicSize: false}`。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 16

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名       | 类型                             | 必填 | 说明                                |
| ------------ | ------------------------------- | ---- | ----------------------------------- |
| options | ArkTS-Dyn: [EmbedOptions](./arkts-basic-components-web-i.md#embedoptions16) <br/>ArkTS-Sta: [EmbedOptions](./arkts-basic-components-web-i.md#embedoptions16) \|  undefined| 否    | 同层渲染相关配置。<br>ArkTS-Dyn：传入undefined或null时为`{supportDefaultIntrinsicSize: false}`。 <br>ArkTS-Sta：传入undefined时为`{supportDefaultIntrinsicSize: false}`。|

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    options: EmbedOptions = {supportDefaultIntrinsicSize: true};

    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
          .enableNativeEmbedMode(true)
          .nativeEmbedOptions(this.options)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { $rawfile,Entry, Component, Web, Column, EmbedOptions } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);
  options: EmbedOptions = {supportDefaultIntrinsicSize: true} as EmbedOptions;

  build() {
    Column() {
      Web({ src: $rawfile("index.html"), controller: this.controller })
        .enableNativeEmbedMode(true)
        .nativeEmbedOptions(this.options)
      }
    }
  }
  ```

加载的html文件
  ```html
  <!-- index.html -->
  <!DOCTYPE html>
  <html>
  <head>
      <title>同层渲染固定大小测试html</title>
  </head>
  <body>
  <div>
      <embed id="input" type = "native/view" style = "background-color:red"/>
  </div>
  </body>
  </html>
  ```
## enableDataDetector<sup>20+</sup>

ArkTS-Dyn: enableDataDetector(enable: boolean)

ArkTS-Sta: enableDataDetector(enable: boolean | undefined)

设置是否识别网页文本特殊实体，如邮件、电话、网址等。该接口依赖设备底层具备文本识别能力，否则设置无效。该属性没有显式调用时，默认不启用。

> **说明：**
>
> [dataDetectorConfig](#datadetectorconfig20)和[enableSelectedDataDetector](#enableselecteddatadetector22)等属性依赖此属性开启时才能正常生效。

当enableDataDetector设置为true，同时不设置[dataDetectorConfig](#datadetectorconfig20)属性时，默认识别所有类型的实体，所识别实体的color和decoration会被更改为如下样式：
<!--code_no_check-->
```ts
color: '#ff0a59f7',
decoration:{
  type: TextDecorationType.Underline,
  color: '#ff0a59f7',
  style: TextDecorationStyle.SOLID
}
```

当enableDataDetector设置为true且[copyOptions](#copyoptions11)设置为CopyOptions.LocalDevice时，AI菜单功能将被激活。此时，在网页中选中文本后，文本选择菜单能够展示对应的AI菜单项，包括[TextMenuItemId](../apis-arkui/arkui-ts/ts-text-common.md#textmenuitemid12)中的url（打开链接）、email（新建邮件）、phoneNumber（呼叫）、address（导航至该位置）、dateTime（新建日程提醒）。

AI菜单生效时，需在选中范围内，包括一个完整的AI实体，才能展示对应的选项。该菜单项与[TextMenuItemId](../apis-arkui/arkui-ts/ts-text-common.md#textmenuitemid12)中的askAI菜单项不同时出现。

示例使用场景详见[使用Web组件的智能分词能力](../../web/web-data-detector.md)。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 20

**ArkTS-Sta起始版本：** 23

**参数：** 

| 参数名 | 类型    | 必填 | 说明                              |
| ------ | ------- | ---- | --------------------------------- |
| enable  | ArkTS-Dyn: boolean<br/>ArkTS-Sta: boolean \|  undefined | 是   | 是否启用Web文本识别，true表示启用，false表示不启用。<br>传入undefined或null时属性设置不生效。 |

> **说明：** 
> 
> 动态更新enableDataDetector的启用状态不会即时影响当前页面，需通过刷新页面来使新配置生效。

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
          .enableDataDetector(true)
      }
    }
  }
  ```
  ArkTS-Sta示例：
  ```ts
  'use static'

  // xxx.ets
  import { Entry, Component, Column, Web, $rawfile } from '@ohos.arkui.component'
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
          .enableDataDetector(true)
      }
    }
  }
  ```
加载的html文件
  ```html
  <!-- index.html -->
  <!DOCTYPE html>
  <html>
  <head>
      <title>enableDataDetector示例</title>
  </head>
  <body>
      <p> 电话：400-123-4567 </p>
      <p> 邮箱：example@example.com </p>
  </body>
  </html>
  ```

## dataDetectorConfig<sup>20+</sup>

ArkTS-Dyn: dataDetectorConfig(config: TextDataDetectorConfig)

ArkTS-Sta: dataDetectorConfig(config: TextDataDetectorConfig | undefined)

设置文本识别配置。

需配合[enableDataDetector](#enabledatadetector20)一起使用，设置enableDataDetector为true时，dataDetectorConfig的配置才能生效。

当两个实体A、B重叠时，按以下规则保留实体：

1. 若A&nbsp;⊂&nbsp;B，则保留B，反之则保留A。

2. 当A&nbsp;⊄&nbsp;B且B&nbsp;⊄&nbsp;A时，若A.start&nbsp;<&nbsp;B.start，则保留A，反之则保留B。


**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 20

**ArkTS-Sta起始版本：** 23

**参数：** 

| 参数名 | 类型                                                        | 必填 | 说明                                                         |
| ------ | ----------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| config | <br/>ArkTS-Dyn: [TextDataDetectorConfig](../apis-arkui/arkui-ts/ts-text-common.md#textdatadetectorconfig11对象说明)<br/>ArkTS-Sta: [TextDataDetectorConfig](../apis-arkui/arkui-ts/ts-text-common.md#textdatadetectorconfig11对象说明) \| undefined | 是   | 文本识别配置。|

> **说明：**
>
> TextDataDetectorConfig中的onDetectResultUpdate在Web组件中不支持，设置的回调不会调用。
>
> [copyOptions](#copyoptions11)设置为CopyOptions.None时，TextDataDetectorConfig中的enablePreviewMenu配置项无效。
> 
> 动态更新TextDataDetectorConfig的配置不会即时影响当前页面，需通过刷新页面来使新配置生效。

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
          .enableDataDetector(true)
          .dataDetectorConfig({
            types: [
              TextDataDetectorType.PHONE_NUMBER,
              TextDataDetectorType.EMAIL
            ],
            color: Color.Red,
            decoration: {
              type: TextDecorationType.LineThrough,
              color: Color.Green,
              style: TextDecorationStyle.WAVY
            }
          })
      }
    }
  }
  ```
  ArkTS-Sta示例：
  ```ts
  'use static'

  // xxx.ets
  import {
    Entry,
    Component,
    Column,
    Web,
    $rawfile,
    TextDataDetectorType,
    TextDecorationType,
    TextDecorationStyle,
    Color
  } from '@ohos.arkui.component'
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
          .enableDataDetector(true)
          .dataDetectorConfig({
            types: [
              TextDataDetectorType.PHONE_NUMBER,
              TextDataDetectorType.EMAIL
            ],
            color: Color.Red,
            decoration: {
              type: TextDecorationType.LineThrough,
              color: Color.Green,
              style: TextDecorationStyle.WAVY
            }
          })
      }
    }
  }
  ```
加载的html文件
  ```html
  <!-- index.html -->
  <!DOCTYPE html>
  <html>
  <head>
      <title>dataDetectorConfig示例</title>
  </head>
  <body>
      <p> 电话：400-123-4567 </p>
      <p> 邮箱：12345678901@example.com </p>
      <p> 网址：www.example.com（此项不识别）</p>
  </body>
  </html>
  ```

## enableSelectedDataDetector<sup>22+</sup>

ArkTS-Dyn: enableSelectedDataDetector(enable: boolean)

ArkTS-Sta: enableSelectedDataDetector(enable: boolean | undefined)

设置是否启用文本选择的AI菜单功能，启用后可识别选区中的邮件、电话、网址、日期、地址等，并在文本选择菜单中展示对应的AI菜单项。当属性没有显式调用时，默认启用AI菜单功能。

AI菜单功能启用时，在网页中选中文本后，文本选择菜单能够展示对应的AI菜单项，包括[TextMenuItemId](../apis-arkui/arkui-ts/ts-text-common.md#textmenuitemid12)中的url（打开链接）、email（新建邮件）、phoneNumber（呼叫）、address（导航前往）、dateTime（新建日程）。

AI菜单生效时，需在选中范围内，包括一个完整的AI实体，即邮件、电话、网址、日期、地址等才能展示对应的选项。该菜单项与[TextMenuItemId](../apis-arkui/arkui-ts/ts-text-common.md#textmenuitemid12)中的askAI菜单项不同时出现。

示例使用场景详见[使用Web组件的智能分词能力](../../web/web-data-detector.md)。

> **说明：**
>
> 当enableSelectedDataDetector未配置或设置为true时，将遵循[dataDetectorConfig](#datadetectorconfig20)中types的配置；若[dataDetectorConfig](#datadetectorconfig20)也未配置，则默认识别所有类型。
>
> 当enableSelectedDataDetector设置为false时，不激活实体文本选择AI菜单项。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 22

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型    | 必填 | 说明                              |
| ------ | ------- | ---- | --------------------------------- |
| enable  | ArkTS-Dyn: boolean<br/>ArkTS-Sta: boolean \|  undefined | 是   | 是否启用Web文本识别，true表示启用，false表示不启用。<br>传入undefined或null时属性重置为默认值。 |

> **说明：**  
> 
> 当enableSelectedDataDetector未配置或设置为true时，将遵循[dataDetectorConfig](#datadetectorconfig20)中types的配置；若[dataDetectorConfig](#datadetectorconfig20)也未配置，则默认识别所有类型。 
>  
> 当enableSelectedDataDetector设置为false时，不激活实体文本选择AI菜单项。

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
          .enableSelectedDataDetector(true)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // enableSelectedDataDetector.ets
  'use static'
  import { Web, Column, Component, Entry, $rawfile} from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
          .enableSelectedDataDetector(true)
      }
    }
  }
  ```

加载的html文件
  ```html
  <!-- index.html -->
  <!DOCTYPE html>
  <html>
  <head>
      <title>enableSelectedDataDetector示例</title>
  </head>
  <body>
      <p> 电话：400-123-4567 </p>
      <p> 邮箱：example@example.com </p>
  </body>
  </html>
  ```

## gestureFocusMode<sup>20+</sup>

ArkTS-Dyn: gestureFocusMode(mode: GestureFocusMode)

ArkTS-Sta: gestureFocusMode(mode: GestureFocusMode | undefined)

设置Web组件手势获焦模式，用于控制Web组件的焦点响应行为。该属性没有显式调用时，默认表示手势按下时，任何手势均会使Web组件获焦。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 20

**ArkTS-Sta起始版本：** 23

**参数：** 

| 参数名              | 类型                              | 必填   | 说明          |
| ------------------- | ------------------------------   | ------ | ------------- |
| mode | ArkTS-Dyn: [GestureFocusMode](./arkts-basic-components-web-e.md#gesturefocusmode20) <br/>ArkTS-Sta: [GestureFocusMode](./arkts-basic-components-web-e.md#gesturefocusmode20) \| undefined| 是     | 设置Web组件手势获焦模式。传入undefined或null时为GestureFocusMode.DEFAULT。|

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State mode: GestureFocusMode = GestureFocusMode.DEFAULT;
    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
          .gestureFocusMode(this.mode)
      }
    }
  }
  ```

  ArkTS-sta示例：
  ```ts
  // xxx.ets
  'use static'

  import { Entry, Component, Web, Column, State, GestureFocusMode, $rawfile } from '@kit.ArkUI';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);
    @State mode: GestureFocusMode = GestureFocusMode.DEFAULT;
    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
          .gestureFocusMode(this.mode)
      }
    }
  }
  ```

  加载的html文件。
  ```html
  <!--index.html-->
  <!DOCTYPE html>
  <html>
  <head>
    <title>测试网页</title>
  </head>
  <body>
    <input type="text" placeholder="Text">
  </body>
  </html>
  ```

## rotateRenderEffect<sup>22+</sup>

ArkTS-Dyn: rotateRenderEffect(effect: WebRotateEffect)

ArkTS-Sta: rotateRenderEffect(effect: WebRotateEffect | undefined)

设置Web组件旋转时，宽高动画过程中组件内容的填充方式。若未显式调用属性，默认保持动画终态的内容大小，内容始终与组件左上角对齐。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 22

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名              | 类型                              | 必填   | 说明          |
| ------------------- | ------------------------------   | ------ | ------------- |
| effect | ArkTS-Dyn: [WebRotateEffect](./arkts-basic-components-web-e.md#webrotateeffect22) <br/>ArkTS-Sta: [WebRotateEffect](./arkts-basic-components-web-e.md#webrotateeffect22) \| undefined| 是     | 设置Web组件旋转时，宽高动画过程中组件内容的填充方式。|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State effect: WebRotateEffect = WebRotateEffect.TOPLEFT_EFFECT;
    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
          .rotateRenderEffect(this.effect)
      }
    }
  }
  ```

ArkTS-Sta示例：
  ```ts
  // xxx.ets
  import { Entry, Column, Component, Web, WebRotateEffect } from '@ohos.arkui.component'
  import { State } from '@ohos.arkui.stateManagement';
  import webview from '@ohos.web.webview';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);
    @State effect: WebRotateEffect = WebRotateEffect.TOPLEFT_EFFECT;
    build() {
      Column() {
        Web({ src: 'resource://rawfile/index.html', controller: this.controller })
          .rotateRenderEffect(this.effect)
      }
    }
  }
  ```

  加载的html文件。
  ```html
  <!--index.html-->
  <!DOCTYPE html>
  <html>
  <head>
    <title>测试网页</title>
  </head>
  <body>
    <p>测试网页</p>
  </body>
  </html>
  ```

## forceEnableZoom<sup>21+</sup>

ArkTS-Dyn: forceEnableZoom(enable: boolean)

ArkTS-Sta: forceEnableZoom(enable: boolean | undefined)

设置Web组件是否启用强制缩放功能。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 21

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名        | 类型    | 必填   | 说明          |
| ---------- | ------- | ---- | ------------- |
| enable | ArkTS-Dyn: boolean<br/>ArkTS-Sta: boolean \|  undefined | 是    | 设置是否遵从网页中`<meta name="viewport">`标签设置的缩放限制。<br>设置为`true`时，不遵从网页缩放限制；设置为`false`时，遵从网页缩放限制。<br>传入`undefined`与`null`时属性设置不生效。 |

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
          .forceEnableZoom(true)
      }
    }
  }
  ```

ArkTS-Sta示例：
  ```ts
  // xxx.ets
  import { Entry, Column, Component, Web } from '@ohos.arkui.component'
  import webview from '@ohos.web.webview';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: 'resource://rawfile/index.html', controller: this.controller })
          .forceEnableZoom(true)
      }
    }
  }
  ```

  加载的html文件。
  ```html
  <!--index.html-->
  <!DOCTYPE html>
  <html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, minimum-scale=1.0, user-scalable=no">
    <title>测试网页</title>
  </head>
  <body>
    <h1>forceEnableZoom Demo</h1>
    <span>You can scale page when forceEnableZoom is true.</span>
  </body>
  </html>
  ```

## backToTop<sup>22+</sup>

ArkTS-Dyn: backToTop(backToTop: boolean)

ArkTS-Sta: backToTop(backToTop: boolean | undefined)

设置Web组件是否启用点击状态栏网页回到顶部功能。当属性没有显式调用时，默认开启状态栏网页回到顶部功能。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 22

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型    | 必填 | 说明                              |
| ------ | ------- | ---- | --------------------------------- |
| backToTop  | ArkTS-Dyn: boolean<br/>ArkTS-Sta: boolean \|  undefined | 是   | 是否启用Web点击状态栏回顶，true表示启用，false表示不启用。<br>传入undefined或null时为true。|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
          .backToTop(true)
      }
    }
  }
  ```

ArkTS-Sta示例：
  ```ts
  // backToTop.ets
  import { webview } from '@kit.ArkWeb';
  import { Web, Column, Component, Entry, $rawfile} from '@kit.ArkUI';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
          .backToTop(true)
      }
    }
  }
  ```

  加载的html文件：
  ```html
  <!-- index.html -->
  <!DOCTYPE html>
  <html>
  <head>
      <meta name="viewport" id="viewport" content="width=device-width, initial-scale=1.0">
      <style>
          .blue {
            background-color: lightblue;
          }
          .green {
            background-color: lightgreen;
          }
          .blue, .green {
           font-size:16px;
           height:200px;
           text-align: center;       /* 水平居中 */
           line-height: 200px;       /* 垂直居中（值等于容器高度） */
          }
      </style>
  </head>
  <body>
  <div class="blue" >webArea</div>
  <div class="green">webArea</div>
  <div class="blue">webArea</div>
  <div class="green">webArea</div>
  <div class="blue">webArea</div>
  <div class="green">webArea</div>
  <div class="blue">webArea</div>
  <div class="green">webArea</div>
  <div class="blue">webArea</div>
  </body>
  </html>
  ```

## blankScreenDetectionConfig<sup>22+</sup>

ArkTS-Dyn: blankScreenDetectionConfig(detectConfig: BlankScreenDetectionConfig)

ArkTS-Sta: blankScreenDetectionConfig(detectConfig: BlankScreenDetectionConfig | undefined)

设置白屏检测的策略配置，如使能开关、检测时间和检测策略等。当属性没有显式调用时，默认关闭白屏检测。

> **说明：**
>
> - 根据detectConfig的配置，在网页加载后检测到白屏或者近似白屏现象，可触发回调[onDetectedBlankScreen](./arkts-basic-components-web-events.md#ondetectedblankscreen22)。
> - 设置后下次导航生效。
> - 当用户与网页发生交互后，不再会继续检查是否白屏。
> - 不支持layoutMode为WebLayoutMode.FIT_CONTENT的场景。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 22

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名        | 类型    | 必填   | 说明          |
| ---------- | ------- | ---- | ------------- |
| detectConfig | ArkTS-Dyn: [BlankScreenDetectionConfig](./arkts-basic-components-web-i.md#blankscreendetectionconfig22)<br/>ArkTS-Sta: [BlankScreenDetectionConfig](./arkts-basic-components-web-i.md#blankscreendetectionconfig22) \|  undefined | 是    | 白屏检测的策略配置。 |

**示例：**

ArkTS-Dyn示例：
  ```ts
  // blankScreenDetectionConfig.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .blankScreenDetectionConfig({
            enable: true,
            detectionTiming: [2, 4, 6, 8],
            contentfulNodesCountThreshold: 4,
            detectionMethods:[BlankScreenDetectionMethod.DETECTION_CONTENTFUL_NODES_SEVENTEEN]
          })
          .onDetectedBlankScreen((event: BlankScreenDetectionEventInfo)=>{
            console.info(`Found blank screen on ${event.url}.`);
            console.info(`The blank screen reason is ${event.blankScreenReason}.`);
            console.info(`The blank screen detail is ${event.blankScreenDetails?.detectedContentfulNodesCount}.`);
          })
      }
    }
  }
  ```

ArkTS-Sta示例：
  ```ts
  // onDetectedBlankScreen.ets
  import { webview } from '@kit.ArkWeb';
  import { Entry, Text, Column, Component, Web, BlankScreenDetectionEventInfo,BlankScreenDetectionMethod } from '@ohos.arkui.component'
  import { State } from '@ohos.arkui.stateManagement'
  import web_webview from '@ohos.web.webview';
  @Entry
  @Component
  struct WebComponent {
    controller: web_webview.WebviewController = new web_webview.WebviewController(undefined);

    build() {
      Column() {

        Web({ src: "https://www.example.com/", controller: this.controller })
          .onDetectedBlankScreen((event: BlankScreenDetectionEventInfo | undefined) =>{
            if (event) {
              console.info(`Found blank screen on ${event.url}.`);
              console.info(`Found blank screen reason is ${event.blankScreenReason}.`);
              console.info(`Found blank screen blankScreenDetails is ${event.blankScreenDetails?.detectedContentfulNodesCount}.`);
            }
          })
          .blankScreenDetectionConfig({
            enable:true,
            detectionTiming:[2,4,6,8],
            detectionMethods:[BlankScreenDetectionMethod.DETECTION_CONTENTFUL_NODES_SEVENTEEN],
            contentfulNodesCountThreshold:17
          })
      }
    }
  }
  ```
## enableBlankScreenMonitor

enableBlankScreenMonitor(enable: boolean)

设置是否开启白屏检测。开启白屏检测后，Web组件检测到白屏时会触发回调[onMonitoredBlankScreen](./arkts-basic-components-web-events.md#onmonitoredblankscreen)。当属性没有显式调用时，默认关闭白屏检测。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Web.Webview.Core

**参数：**

| 参数名        | 类型    | 必填   | 说明          |
| ---------- | ------- | ---- | ------------- |
| enable | boolean | 是 | 是否开启白屏检测。true表示开启，false表示关闭。 |

**示例：**

  ```ts
  // enableBlankScreenMonitor.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .enableBlankScreenMonitor(true)
          .onMonitoredBlankScreen((event: MonitoredBlankScreenEventInfo)=>{
            console.info(`Monitored blank screen on ${event.url}.`);
            console.info(`The blank screen reason is ${event.reason}.`);
            console.info(`The extra message is ${event.extraMsg}.`);
          })
      }
    }
  }
  ```

## enableImageAnalyzer<sup>23+</sup>

ArkTS-Dyn: enableImageAnalyzer(enable: boolean)

ArkTS-Sta: enableImageAnalyzer(enable: boolean | undefined)

设置是否启用网页图片AI分析，当前支持图片文字识别功能。属性未显式调用时，该功能默认开启。

> **说明：** 
>
> 长按或鼠标悬停在图片文字上时，触发图片AI分析，可以选中图片中的文字。能够触发分析的图片规格如下。
>
> - 图片的原始长宽均不小于100px。
>
> - 在[设备类型](../../quick-start/module-configuration-file.md#devicetypes标签)不为2in1的设备上，需要图片渲染宽度超过网页宽度的80%。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 23

**ArkTS-Sta起始版本：** 23

**参数：** 

| 参数名 | 类型    | 必填 | 说明                              |
| ------ | ------- | ---- | --------------------------------- |
| enable  | ArkTS-Dyn: boolean<br/>ArkTS-Sta: boolean \| undefined | 是   | 是否启用网页图片AI分析，true表示启用，false表示不启用。<br>传入undefined或null时重置为true。|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
          .enableImageAnalyzer(true) // 如果需要关闭图片分析能力，需要显式设置为false
      }
    }
  }
  ```

ArkTS-Sta示例：
  ```ts
  'use static'

  // xxx.ets
  import { Entry, Component, Column, Web, $rawfile } from '@ohos.arkui.component'
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
          .enableImageAnalyzer(true) // 如果需要关闭图片分析能力，需要显式设置为false
      }
    }
  }
  ```

  加载的html文件：
  ```html
  <!-- index.html -->
  <!DOCTYPE html>
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" id="viewport" content="width=device-width, initial-scale=1.0">
    <style>
      .image-container {
        width: 90%;
      }
      .image-container img {
        width: 100%;
        height: auto;
      }
    </style>
  </head>
  <body>
    <div class="image-container">
      <!--example.jpg为html同目录下图片-->
      <img src="example.jpg" alt="待AI分析的图片">
    </div>
  </body>
  </html>
  ```

## enableAutoFill<sup>23+</sup>

ArkTS-Dyn: enableAutoFill(value: boolean)

ArkTS-Sta: enableAutoFill(value: boolean | undefined)

设置是否启用网页自动填充。不显示调用该属性时，默认开启。

<!--RP1-->
> **说明：**
>
> 本接口的自动填充功能，依赖“智能填充服务”和“密码填充服务”的支持。
<!--RP1End-->

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 23

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型    | 必填 | 说明                              |
| ------ | ------- | ---- | --------------------------------- |
| value  | ArkTS-Dyn: boolean<br/>ArkTS-Sta: boolean \|  undefined | 是   | 是否启用网页自动填充，true表示启用，false表示不启用。<br>传入undefined或null时为true。|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
          .enableAutoFill(true)

      }
    }
  }
  ```

ArkTS-Sta示例：
  ```ts
  // xxx.ets
  import { Entry, Column, Component, Web, $rawfile } from '@ohos.arkui.component'
  import web_webview from '@ohos.web.webview';

  @Entry
  @Component
  struct WebComponent {
    controller: web_webview.WebviewController = new web_webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
          .enableAutoFill(true)

      }
    }
  }
  ```

  加载的html文件：
  ```html
  <!-- index.html -->
  <!DOCTYPE html>
  <html>
    <head>
      <meta content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=0;" name="viewport"/>
      <title>自动填充测试</title>
    </head>
    <body>
      <h4 align="center">自动填充测试</h4>
      <form method="post" action="">
        <div align="center">
          <label for="name" style="width: 120px; display: inline-block; text-align: end;">姓名:</label>
          <input type="text" id="name" autocomplete="name"/><br/><br/>
          <label for="tel-national" style="width: 120px; display: inline-block; text-align: end;">手机号:</label>
          <input type="text" id="tel-national" autocomplete="tel-national"/><br/><br/>
        </div>
        <div align="center">
          <button type="submit" style="width: 80px">提交</button>
        </div>
      </form>
    </body>
  </html>
  ```

## enableDefaultContextMenu<sup>24+</sup>

enableDefaultContextMenu(enable: boolean)

设置是否启用默认右键上下文菜单。不调用该方法时，默认不启用。默认菜单仅支持CUT、COPY、PASTE、SELECT_ALL菜单项。

> **说明：**
>
> - 当设置了[onContextMenuShow](./arkts-basic-components-web-events.md#oncontextmenushow9)回调并在回调中返回true时，本接口的设置不生效。
> - 默认菜单项会受[editMenuOptions](#editmenuoptions12)控制，通过该属性可以自定义菜单选项。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Web.Webview.Core

**参数：**

| 参数名  | 类型    | 必填 | 说明                                    |
| ------- | ------- | ---- | --------------------------------------- |
| enable  | boolean | 是   | 是否启用默认右键上下文菜单，true表示启用，false表示不启用。<br>传入undefined或null时为false。 |

**示例：**

  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .enableDefaultContextMenu(true)
      }
    }
  }
  ```

## password<sup>(deprecated)</sup>

password(password: boolean)

设置是否应保存密码。该接口为空接口。

> **说明：**
>
> 从API version 8开始支持，从API version 10开始废弃，建议使用[enableAutoFill<sup>23+</sup>](#enableautofill23)替代。

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 8

**系统能力：** SystemCapability.Web.Webview.Core

**参数：**

| 参数名          | 类型   | 必填  | 说明                             |
| ------------ | ------ | ---- | -------------------------------- |
| password | boolean | 是   | 设置为true时，表示允许Web保存密码。<br>设置为false时，表示不允许Web保存密码。<br>传入undefined或null时为false。 |

## textZoomAtio<sup>(deprecated)</sup>

textZoomAtio(textZoomAtio: number)

设置页面的文本缩放百分比。

> **说明：**
>
> 从API version 8开始支持，从API version 9开始废弃，建议使用[textZoomRatio<sup>9+</sup>](#textzoomratio9)替代。

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 8

**系统能力：** SystemCapability.Web.Webview.Core

**参数：**

| 参数名          | 类型   | 必填  | 说明                             |
| ------------ | ------ | ---- | -------------------------------- |
| textZoomAtio | number | 是   | 要设置的页面的文本缩放百分比。100表示原始大小，大于100表示放大，小于100表示缩小。<br>取值范围为(0, 2147483647]。|

**示例：**

  ```ts
  // xxx.ets
  @Entry
  @Component
  struct WebComponent {
    controller: WebController = new WebController()
    @State ratio: number = 150
    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .textZoomAtio(this.ratio)
      }
    }
  }
  ```

## userAgent<sup>(deprecated)</sup>

userAgent(userAgent: string)

设置用户代理。

> **说明：**
>
> 从API version 8开始支持，从API version 10开始废弃。建议使用[setCustomUserAgent](./arkts-apis-webview-WebviewController.md#setcustomuseragent10)<sup>10+</sup>替代。

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 8

**系统能力：** SystemCapability.Web.Webview.Core

**参数：**

| 参数名       | 类型   | 必填   | 说明      |
| --------- | ------ | ---- | --------- |
| userAgent | string | 是    | 要设置的用户代理。 |

**示例：**

  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State userAgent:string = 'Mozilla/5.0 (Phone; OpenHarmony 5.0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/114.0.0.0 Safari/537.36 ArkWeb/4.1.6.1 Mobile DemoApp';

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .userAgent(this.userAgent)
      }
    }
  }
  ```

## tableData<sup>(deprecated)</sup>

tableData(tableData: boolean)

设置是否应保存表单数据。当属性没有显式调用时，默认允许Web保存表单数据。该接口为空接口。

> **说明：**
>
> 从API version 8开始支持，从API version 10开始废弃，建议使用[enableAutoFill<sup>23+</sup>](#enableautofill23)替代。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 8

**参数：**

| 参数名          | 类型   | 必填  | 说明                             |
| ------------ | ------ | ---- | -------------------------------- |
| tableData | boolean | 是   | 设置为true时，表示允许Web保存表单数据。<br>设置为false时，表示不允许Web保存表单数据。<br>传入undefined或null时为true。 |

## wideViewModeAccess<sup>(deprecated)</sup>

wideViewModeAccess(wideViewModeAccess: boolean)

设置Web是否支持html中meta标签的viewport属性。该接口为空接口。

> **说明：**
>
> 从API version 8开始支持，从API version 10开始废弃，建议使用[metaViewport<sup>12+</sup>](#metaviewport12)替代。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS模式**: 该接口仅适用于ArkTS-Dyn。

**参数：**

| 参数名              | 类型                                                         | 必填   | 说明          |
| ------------------- | ----------------------------------------------------------    | ---- | ------------- |
| wideViewModeAccess | boolean | 是    | 设置Web是否支持html中meta标签的viewport属性。<br/>true表示支持html中meta标签的viewport属性，false表示不支持html中meta标签的viewport属性。|

## selectionMenuOptions<sup>(deprecated)</sup>

selectionMenuOptions(expandedMenuOptions: Array\<ExpandedMenuItemOptions>)

Web组件自定义菜单扩展项接口，允许用户设置扩展项的文本内容、图标、回调方法。

该接口只支持选中纯文本，当选中内容包含图片及其他非文本内容时，action信息中会显示乱码。

> **说明：**
>
> 本接口在与[editMenuOptions](#editmenuoptions12)同时使用时，本接口不生效。
>
> 从API version 12开始支持，从API version 20开始废弃。建议使用[editMenuOptions<sup>12+</sup>](#editmenuoptions12)替代。

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 12

**参数：**

| 参数名              | 类型                                                         | 必填   | 说明          |
| ------------------- | ----------------------------------------------------------    | ---- | ------------- |
| expandedMenuOptions | Array<[ExpandedMenuItemOptions](./arkts-basic-components-web-i.md#expandedmenuitemoptionsdeprecated)> | 是    | 扩展菜单选项。<br/>菜单项数量，及菜单的content大小、startIcon图标尺寸，与ArkUI [Menu](../apis-arkui/arkui-ts/ts-basic-components-menu.md)组件保持一致。|

**示例：**

  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State menuOptionArray: Array<ExpandedMenuItemOptions> = [
      {content: 'Apple', startIcon: $r('app.media.icon'), action: (selectedText) => {
        console.info('select info ' + selectedText.toString());
      }},
      {content: '香蕉', startIcon: $r('app.media.icon'), action: (selectedText) => {
        console.info('select info ' + selectedText.toString());
      }}
    ];

    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
        .selectionMenuOptions(this.menuOptionArray)
      }
    }
  }
  ```

  加载的html文件。
  ```html
  <!--index.html-->
  <!DOCTYPE html>
  <html>
  <head>
    <title>测试网页</title>
  </head>
  <body>
    <h1>selectionMenuOptions Demo</h1>
    <span>selection menu options</span>
  </body>
  </html>
  ```

## zoomControlAccess<sup>22+</sup>

ArkTS-Dyn: zoomControlAccess(zoomControlAccess: boolean)

ArkTS-Sta: zoomControlAccess(zoomControlAccess: boolean | undefined)

设置是否允许通过组合按键（Ctrl+'-/+'或Ctrl+鼠标滚轮/触摸板）进行缩放。

当属性没有显式调用时，默认允许通过组合按键进行缩放。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 22

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名        | 类型    | 必填   | 说明          |
| ---------- | ------- | ---- | ------------- |
| zoomControlAccess | ArkTS-Dyn: boolean <br/>ArkTS-Sta: boolean \| undefined | 是    | 设置是否允许通过组合按键进行缩放。true表示支持，false表示不支持。传入null或undefined时为false。|

**示例：**

ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
          .zoomControlAccess(true)
      }
    }
  }
  ```

ArkTS-Sta示例：
  ```ts
  // xxx.ets
  import { Entry, Column, Component, Web } from '@ohos.arkui.component'
  import webview from '@ohos.web.webview';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: 'resource://rawfile/index.html', controller: this.controller })
          .zoomControlAccess(true)
      }
    }
  }
  ```

  加载的html文件。
  ```html
  <!--index.html-->
  <!DOCTYPE html>
  <html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>测试网页</title>
  </head>
  <body>
    <h1>zoomControlAccess Demo</h1>
    <span>You can zoom in/out page when zoomControlAccess is true.</span>
  </body>
  </html>
  ```

## scrollbarLayoutPolicy

scrollbarLayoutPolicy(policy: ScrollbarLayoutPolicy)

选择Web组件内垂直滚动条的布局方式，用于适配不同语言的书写方向。CONTENT模式适用于需要跟随网页CSS direction属性的场景，SYSTEM模式适用于多语言应用中需要跟随系统语言方向设置的场景，如阿拉伯语、希伯来语等从右到左书写的语言。

**系统能力：** SystemCapability.Web.Webview.Core

**模型约束：** 此接口仅可在Stage模型下使用。

**起始版本：** 26.0.0

**参数：**

| 参数名 | 类型| 必填 | 说明 |
| ------ | -------------- | ---- | -------------- |
| policy | [ScrollbarLayoutPolicy](./arkts-basic-components-web-e.md#scrollbarlayoutpolicy) | 是   | 设置Web组件内垂直滚动条布局模式。可选值：CONTENT（跟随网页css的direction属性设置），SYSTEM（根据系统语种的左右书写方向进行布局，对于从右向左书写的语言，滚动条将布局在左侧。对于网页内嵌套的多层滚动条均适用）。|

**示例：**

ArkTS-Dyn示例：
```ts
// xxx.ets
import { webview } from '@kit.ArkWeb';

@Entry
@Component
struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController();

  build() {
    Column() {
      Web({ src: 'www.example.com', controller: this.controller })
        .width('100%')
        .height('100%')
        // 设置为SYSTEM表示跟随系统语言方向布局。设置为CONTENT表示沿用Web样式布局
        .scrollbarLayoutPolicy(ScrollbarLayoutPolicy.SYSTEM)
    }
  }
}
```

ArkTS-Sta示例：
```ts
// xxx.ets
'use static'
import { Web, Column, Component, Entry, $rawfile, ScrollbarLayoutPolicy } from '@kit.ArkUI';
import { webview } from '@kit.ArkWeb';

@Entry
@Component
struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);

  build() {
    Column() {
      Web({ src: $rawfile("index.html"), controller: this.controller })
        .width('100%')
        .height('100%')
        // 设置为SYSTEM表示跟随系统语言方向布局。设置为CONTENT表示沿用Web样式布局
        .scrollbarLayoutPolicy(ScrollbarLayoutPolicy.SYSTEM)
    }
  }
}
```

加载的html文件。
```html
<!--index.html-->
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Demo</title>
    <style>
      body {
        width:2560px;
        height:2560px;
        padding-right:170px;
        padding-left:170px;
        border:5px solid blueviolet;
      }
    </style>
</head>
<body>
Scroll Test
</body>
</html>
```

## enableDrag

ArkTS-Dyn: enableDrag(value: boolean)

ArkTS-Sta: enableDrag(value: boolean | undefined)

设置是否启用拖拽功能。不调用该属性时，默认启用网页拖拽功能。

 **ArkTS-Dyn起始版本：** 26.0.0

 **ArkTS-Sta起始版本：** 26.0.0

 **模型约束：** 此接口仅可在Stage模型下使用。

 **系统能力：** SystemCapability.Web.Webview.Core

 **参数：** 

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ------- | ---- | --------------------------------- |
| value | ArkTS-Dyn: boolean<br/>ArkTS-Sta: boolean \| undefined | 是 | 是否启用网页拖拽功能，true表示启用，false表示不启用。传入undefined或null时为true。 |

 **示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct Index {
  private controller: webview.WebviewController = new webview.WebviewController();

  build() {
    Column() {
      Web({ src: $rawfile('test.html'), controller: this.controller })
        .enableDrag(false)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  import { Entry, Column, Component, Web, $rawfile } from '@ohos.arkui.component';
  import web_webview from '@ohos.web.webview';

  @Entry
  @Component
  struct WebComponent {
    controller: web_webview.WebviewController = new web_webview.WebviewController(undefined);

  build() {
    Column() {
      Web({ src: $rawfile("test.html"), controller: this.controller })
      .enableDrag(false)

      }
    }
  }
  ```

  加载的html文件。
```html
<!--test.html-->
<!DOCTYPE html>
<html>
  <head><meta charset="UTF-8"><title>拖拽测试</title></head>
  <body>
    <div id="drag" draggable="true" style="width:100px;height:100px;background:red;margin:20px;"></div>
    <div id="drop" style="width:200px;height:200px;background:gray;margin:20px;"></div>
    <script>
      drag.ondragstart=e=>e.dataTransfer.setData('text/plain','');
      drop.ondragover=e=>e.preventDefault();
      drop.ondrop=e=>{e.preventDefault(); drop.style.background='green';};
      drag.ondragend=()=>{drop.style.background='gray';};
    </script>
  </body>
</html>
```

## aiSessionOptions

ArkTS-Dyn: aiSessionOptions(aiSessions: Array&lt;AISessionEvent&gt;)

ArkTS-Sta: aiSessionOptions(aiSessions: Array&lt;AISessionEvent&gt; | undefined)

自定义Web组件的前端AI会话配置，用于注册多个自定义AI会话。

**系统能力：** SystemCapability.Web.Webview.Core

**ArkTS-Dyn起始版本：** 26.0.0

**ArkTS-Sta起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| aiSessions |  ArkTS-Dyn: Array&lt;[AISessionEvent](./arkts-basic-components-web-i.md#aisessionevent)&gt;<br/>ArkTS-Sta: Array&lt;[AISessionEvent](./arkts-basic-components-web-i.md#aisessionevent)&gt; \|  undefined | 是 | 前端AI会话配置对象数组，每个对象包含AI会话类型及对应的生命周期回调方法。当前仅支持[AISessionType](./arkts-basic-components-web-e.md#aisessiontype)中包含的模型。 |

**示例：**

ArkTS-Dyn示例：
```ts
// xxx.ets
import { webview } from '@kit.ArkWeb';

@Entry
@Component
struct DemoPage {
  private webController: webview.WebviewController = new webview.WebviewController();
  sessions: Map<string, string> = new Map<string, string>();

  onCreateAISession = (id: string, params: string, result: OnAISessionCallback): boolean => {
    this.sessions.set(id, params); // 模拟创建AI会话
    console.info(`[AISession]onCreateAISession params: ${params}`);
    // 通知调用方AI会话创建成功
    result(AISessionResultType.SUCCESS, "AISession created");
    return true;
  }

  onExecuteAIAction = (id: string, params: string, result: OnAISessionCallback): void => {
    this.sessions.get(id); // 模拟取出会话，并执行动作
    console.info(`[AISession]onExecuteAIAction params: ${params}`);
    // 模拟流式返回AI执行结果：多次调用RUNNING表示任务执行中、返回数据块，最后返回SUCCESS表示任务完成
    result(AISessionResultType.RUNNING, "AISession chunk 1\n");
    result(AISessionResultType.RUNNING, "AISession chunk 2\n");
    result(AISessionResultType.SUCCESS, "AISession chunk end\n");
  }

  onDestroyAISession = (id: string): void => {
    this.sessions.delete(id); // 模拟销毁会话并释放资源
  }

  @State options: AISessionEvent = {
    aiSessionType: AISessionType.SUMMARIZER,
    onCreateAISession: this.onCreateAISession,
    onExecuteAIAction: this.onExecuteAIAction,
    onDestroyAISession: this.onDestroyAISession
  }

  build() {
    Column() {
      Web({ src: $rawfile('index.html'), controller: this.webController })
        .aiSessionOptions([this.options])
    }
    .width('100%')
    .height('100%')
  }
}

```

ArkTS-Sta示例：
```ts
'use static'

// xxx.ets
import {
  $rawfile,
  AISessionEvent,
  AISessionResultType,
  AISessionType,
  Column,
  Component,
  Entry,
  OnAISessionCallback,
  Web
} from '@ohos.arkui.component';
import webview from '@ohos.web.webview';

@Entry
@Component
struct Index {
  webController: webview.WebviewController = new webview.WebviewController(undefined)
  sessions: Map<string, string> = new Map<string, string>();
  options: AISessionEvent = {
    aiSessionType: AISessionType.SUMMARIZER,
    onCreateAISession: (id: string, params: string, result: OnAISessionCallback): boolean => {
      this.sessions.set(id, params); // 模拟创建AI会话
      console.info(`[AISession]onCreateAISession params: ${params}`);
      // 通知调用方AI会话创建成功
      result(AISessionResultType.SUCCESS, "AISession created");
      return true;
    },
    onExecuteAIAction: (id: string, params: string, result: OnAISessionCallback): void => {
      this.sessions.get(id); // 模拟取出会话，并执行动作
      console.info(`[AISession]onExecuteAIAction params: ${params}`);
      // 模拟流式返回AI执行结果：多次调用RUNNING表示任务执行中、返回数据块，最后返回SUCCESS表示任务完成
      result(AISessionResultType.RUNNING, "AISession chunk 1\n");
      result(AISessionResultType.RUNNING, "AISession chunk 2\n");
      result(AISessionResultType.SUCCESS, "AISession chunk end\n");
    },
    onDestroyAISession: (id: string): void => {
      this.sessions.delete(id); // 模拟销毁会话并释放资源
    }
  }

  build() {
    Column() {
      Web({ src: $rawfile('index.html'), controller: this.webController })
        .aiSessionOptions([this.options])
    }
    .width('100%')
    .height('100%')
  }
}
```

加载的html文件
```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width,initial-scale=1.0">
  <title>Summarizer API Test</title>
</head>
<body style="max-width:600px;margin:20px auto;padding:0 16px;">
  <p id="status">checking...</p>
  <button id="initBtn" onclick="init()">Create Session</button>
  <br><br>
  <textarea id="input" rows="6" style="width:100%;font:inherit" placeholder="paste text to summarize"></textarea>
  <br><br>
  <button id="btn" onclick="run()" disabled>Summarize</button>
  <pre id="result"></pre>
  <script>
    let s;
    (async () => {
      const d = document.getElementById('status');
      if (!('Summarizer' in self)) { d.textContent = 'API not supported'; return; }
      const a = await Summarizer.availability();
      d.textContent = 'Summarizer: ' + a;
      if (a === 'unavailable') document.getElementById('initBtn').disabled = true;
    })();

    async function init() {
      const d = document.getElementById('status'), ib = document.getElementById('initBtn');
      ib.disabled = true;
      d.textContent = 'creating...';
      try {
        s = await Summarizer.create({
          type: 'tldr', length: 'medium', format: 'plain-text',
          monitor(m) { m.addEventListener('downloadprogress', e => { d.textContent = 'downloading ' + (e.loaded * 100 | 0) + '%' }); }
        });
        d.textContent = 'ready';
        document.getElementById('btn').disabled = false;
      } catch (e) { d.textContent = 'Error: ' + e.message; ib.disabled = false; }
    }

    async function run() {
      const t = document.getElementById('input').value.trim();
      if (!t || !s) return;
      const btn = document.getElementById('btn'), r = document.getElementById('result');
      btn.disabled = true;
      r.textContent = '...';
      try { r.textContent = await s.summarize(t); }
      catch (e) { r.textContent = 'Error: ' + e.message; }
      btn.disabled = false;
    }
  </script>
</body>
</html>
```

## keyboardAppearance

ArkTS-Dyn: keyboardAppearance(mode: WebKeyboardAppearanceMode)

ArkTS-Sta: keyboardAppearance(mode: WebKeyboardAppearanceMode | undefined)

设置键盘外观模式，用于控制Web组件内输入框弹出键盘的外观样式，包括沉浸式和非沉浸式模式。不调用该方法时，默认跟随系统的沉浸式模式。

**系统能力：** SystemCapability.Web.Webview.Core

**模型约束：** 此接口仅可在Stage模型下使用。

**ArkTS-Dyn起始版本：** 26.0.0

**ArkTS-Sta起始版本：** 26.0.0

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | --------- | ---- | ---- |
| mode | ArkTS-Dyn: [WebKeyboardAppearanceMode](./arkts-basic-components-web-e.md#webkeyboardappearancemode)<br/>ArkTS-Sta: [WebKeyboardAppearanceMode](./arkts-basic-components-web-e.md#webkeyboardappearancemode)\|  undefined| 是   | 键盘外观。<br>ArkTS-Dyn：传入undefined或null时，跟随系统的沉浸式模式。<br>ArkTS-Sta：传入undefined时，跟随系统的沉浸式模式。|

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();
    @State appearanceMode: WebKeyboardAppearanceMode = WebKeyboardAppearanceMode.DARK_IMMERSIVE;

    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
        .keyboardAppearance(this.appearanceMode)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Entry, Column, Component, Web, $rawfile, WebKeyboardAppearanceMode } from '@ohos.arkui.component';
  import { State } from '@ohos.arkui.stateManagement';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);
    @State appearanceMode: WebKeyboardAppearanceMode = WebKeyboardAppearanceMode.DARK_IMMERSIVE;

    build() {
      Column() {
        Web({ src: $rawfile("index.html"), controller: this.controller })
        .keyboardAppearance(this.appearanceMode)
      }
    }
  }
  ```

  加载的html文件。
  ```html
  <!--index.html-->
  <!DOCTYPE html>
  <html>
  <head>
    <title>测试网页</title>
  </head>
  <body>
    <input type="text" placeholder="Text">
  </body>
  </html>
  ```

## enableFullscreenVideoOverlay

ArkTS-Dyn: enableFullscreenVideoOverlay(enabled: boolean)

ArkTS-Sta: enableFullscreenVideoOverlay(enabled: boolean | undefined)

设置Web组件是否开启覆盖式全屏播放功能。当属性没有显式调用时，默认不开启该能力。

> **说明：**
>
> - 当前只支持H264、H265解码格式的视频。
> - 只有视频元素发出的全屏请求才会响应。

**ArkTS-Dyn起始版本：** 26.0.0

**ArkTS-Sta起始版本：** 26.0.0

**系统能力：** SystemCapability.Web.Webview.Core

**设备行为差异：** 该接口在PC/2in1设备中无效果，在其他设备中可正常调用。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | -------- | ---- | -------------------------------- |
| enabled | ArkTS-Dyn: boolean<br/>ArkTS-Sta: boolean \| undefined | 是   | 设置 Web 组件是否开启覆盖式全屏播放功能。<br>true 表示开启该功能。<br>false 表示不开启。<br>传入 undefined 或 null 时为 false。 |

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
        .enableFullscreenVideoOverlay(true)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Entry, Component, Web, Column } from '@ohos.arkui.component';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
        .enableFullscreenVideoOverlay(true)
      }
    }
  }
  ```

## enableMediaNetworkProxy

ArkTS-Dyn: enableMediaNetworkProxy(enabled: boolean)

ArkTS-Sta: enableMediaNetworkProxy(enabled: boolean | undefined)

设置Web组件是否开启媒体资源网络请求代理功能。当属性没有显式调用时，默认不开启该能力。

> **说明：**
>
> - 当前只支持HLS流媒体视频。

**ArkTS-Dyn起始版本：** 26.0.0

**ArkTS-Sta起始版本：** 26.0.0

**系统能力：** SystemCapability.Web.Webview.Core

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | -------- | ---- | -------------------------------- |
| enabled | ArkTS-Dyn: boolean<br/>ArkTS-Sta: boolean \| undefined | 是   | 设置Web组件是否开启媒体资源网络请求代理功能。<br>true表示开启该功能。<br>false表示不开启。 |

**示例：**

  ArkTS-Dyn示例：
  ```ts
  // xxx.ets
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
        .enableMediaNetworkProxy(true)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  // xxx.ets
  'use static'
  import { Entry, Component, Web, Column } from '@ohos.arkui.component';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
        .enableMediaNetworkProxy(true)
      }
    }
  }
  ```

## flingSpeedLimit

ArkTS-Dyn: flingSpeedLimit(speedLimit: number)

ArkTS-Sta: flingSpeedLimit(speedLimit: double | undefined)

设置Web组件惯性滚动的速度上限，单位为vp/s。该属性没有显式调用时，PC设备默认为9000，非PC设备默认为17000。

> **说明：**
>
> - 通过本接口设置的值优先于通过前端viewport max-fling-speed-x/y接口设置的值。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Web.Webview.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| speedLimit | ArkTS-Dyn: number<br/>ArkTS-Sta: double \| undefined | 是 | 惯性滚动的速度上限，单位为vp/s。<br>取值范围为(0, +∞)。<br>传入范围外的值、undefined或null时，使用默认值。 |

**示例：**

  ArkTS-Dyn示例：
  ```ts
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .flingSpeedLimit(5000)
      }
    }
  }
  ```

  ArkTS-Sta示例：
  ```ts
  'use static'
  import { Entry, Component, Web, Column } from '@ohos.arkui.component';
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebComponent {
    controller: webview.WebviewController = new webview.WebviewController(undefined);

    build() {
      Column() {
        Web({ src: 'www.example.com', controller: this.controller })
          .flingSpeedLimit(5000)
      }
    }
  }
  ```

## visitedLinkPersistEnabled

ArkTS-Dyn: visitedLinkPersistEnabled(enabled: boolean): WebAttribute

ArkTS-Sta: visitedLinkPersistEnabled(enabled: boolean | undefined): this

设置是否开启Web组件已访问链接的持久化保留。当属性没有显式调用时，默认不开启。

开启后，已访问链接记录存储在数据库文件中，应用重启后记录仍保留，已访问链接着色在应用重启后保持一致。关闭后，新产生的已访问链接记录仅存储在共享内存中，应用退出后不保留。

> **说明：**
>
> - 未设置本属性时，默认为`false`。已访问链接记录仅存储在共享内存中。
>
> - 开启持久化后，记录按应用隔离，存储上限为20000条访问记录，保存期限为30天。访问同一个链接产生的多条访问记录分别计数。
>
> - 超过保存期限或数量上限的记录由后台线程自动清理。清理异步执行，数量可能短暂超过上限。
>
> - Web组件处于隐私模式（设置`incognitoMode: true`）时，本属性不生效，已访问链接记录仅存储在共享内存中，不会写入磁盘。
>
> - 如需主动删除指定日期之后发生变化的已访问链接记录，可调用[removeVisitedLinksSince](./arkts-apis-webview-WebviewController.md#removevisitedlinkssince)。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Web.Webview.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| enabled | ArkTS-Dyn: boolean<br>ArkTS-Sta: boolean \| undefined | 是 | 是否开启已访问链接持久化。`true`表示开启，`false`表示关闭。ArkTS-Sta中传入`undefined`时设置为`false`。 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| ArkTS-Dyn: WebAttribute<br>ArkTS-Sta: this | 当前Web组件的属性对象。 |

**示例：**

ArkTS-Dyn示例：

```ts
// xxx.ets
import { webview } from '@kit.ArkWeb';

@Entry
@Component
struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController();

  build() {
    Column() {
      Web({ src: 'https://www.example.com', controller: this.controller })
        .visitedLinkPersistEnabled(true)
    }
  }
}
```

ArkTS-Sta示例：

```ts
// xxx.ets
'use static'
import { Web, Column, Component, Entry } from '@kit.ArkUI';
import { webview } from '@kit.ArkWeb';

@Entry
@Component
struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController(undefined);

  build() {
    Column() {
      Web({ src: 'https://www.example.com', controller: this.controller })
        .visitedLinkPersistEnabled(true)
    }
  }
}
```

## adaptToHandedness

ArkTS-Dyn: adaptToHandedness(mode: WebHandednessFollowMode)

ArkTS-Sta: adaptToHandedness(mode: WebHandednessFollowMode)

设置Web组件内网页弹框（时间选择器/文件选择器等）握持指向性适配模式。各模式的含义见[WebHandednessFollowMode](./arkts-basic-components-web-e.md#webhandednessfollowmode)枚举定义。

> **说明：**
>
> - `FOLLOW_ANCHOR`仅对网页内date/time/datetime-local/file类型的input元素触发的弹框生效，且仅在宽屏设备（应用窗口宽度大于600vp且高度大于480vp，或宽度大于840vp）上生效；非宽屏设备上不生效，弹框保持未设置该属性时的布局。
>
> - 网页内input元素也可通过`data-arkweb-adaptToHandedness`属性单点控制该元素的弹框握持指向性行为：取值为`none`时，该元素弹框不做握持指向性适配；取值为`FOLLOW_ANCHOR`、未设置该属性或取值为非法值时，该元素均遵循Web组件的`adaptToHandedness`设置。该属性取值不区分大小写，`-`与`_`视为等价。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Web.Webview.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| mode | [WebHandednessFollowMode](./arkts-basic-components-web-e.md#webhandednessfollowmode) | 是 | 握持指向性适配模式。 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| ArkTS-Dyn: WebAttribute<br>ArkTS-Sta: this | 当前Web组件的属性对象。 |

**示例：**

ArkTS-Dyn示例：

```ts
// xxx.ets
import { webview } from '@kit.ArkWeb';

@Entry
@Component
struct Index {
  controller: webview.WebviewController = new webview.WebviewController();
  build() {
    Column() {
      Web({ src: 'resource://rawfile/test.html', controller: this.controller })
        .adaptToHandedness(WebHandednessFollowMode.FOLLOW_ANCHOR)
    }
  }
}
```

ArkTS-Sta示例：

```ts
// xxx.ets
'use static'

import { Entry, Column, Component, Web, WebHandednessFollowMode } from '@ohos.arkui.component';
import { webview } from '@kit.ArkWeb';

@Entry
@Component
struct Index {
  controller: webview.WebviewController = new webview.WebviewController();
  build() {
    Column(undefined) {
      Web({ src: 'resource://rawfile/test.html', controller: this.controller })
        .adaptToHandedness(WebHandednessFollowMode.FOLLOW_ANCHOR)
    }
  }
}
```

加载的html文件。

```html
<!--test.html-->
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>adaptToHandedness 简易对照测试</title>
    <style>
        body { font-family: sans-serif; padding: 8px; margin: 0; }
        h2 { font-size: 13px; margin: 8px 4px 4px; }
        .grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 6px; }
        .item { padding: 5px; border: 1px solid #999; border-radius: 6px; box-sizing: border-box; }
        .desc { font-size: 10px; color: #333; margin-bottom: 3px; font-weight: bold; }
        input { width: 100%; padding: 5px; font-size: 11px; box-sizing: border-box; border: 1px solid #ccc; border-radius: 4px; }
    </style>
</head>
<body>

<!-- data-arkweb-adaptToHandedness="none" 可单点屏蔽弹框跟随 input 的行为 -->
<h2>组一：input[type=time]</h2>
<div class="grid">
    <div class="item"><div class="desc">时间1：不设置</div>
        <input type="time" id="time1" value="10:30" /></div>
    <div class="item"><div class="desc">时间2：none</div>
        <input type="time" id="time2" value="10:30" data-arkweb-adaptToHandedness="none" /></div>
</div>

<h2>组二：input[type=file]</h2>
<div class="grid">
    <div class="item"><div class="desc">文件1：FOLLOW_ANCHOR</div>
        <input type="file" id="file1" data-arkweb-adaptToHandedness="FOLLOW_ANCHOR" /></div>
    <div class="item"><div class="desc">文件2：none</div>
        <input type="file" id="file2" data-arkweb-adaptToHandedness="none" /></div>
</div>

</body>
</html>
```
