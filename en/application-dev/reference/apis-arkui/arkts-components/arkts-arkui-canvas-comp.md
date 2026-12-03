# Canvas

The **Canvas** component can be used to customize drawings.

## Child Components

Not supported.

## Canvas

```TypeScript
Canvas(context?: CanvasRenderingContext2D | DrawingRenderingContext)
```

Creates a **Canvas** component. The maximum allowed size cannot exceed 10000 px × 10000 px. If the size exceeds this limit, the **Canvas** component will fail to be created.

The **Canvas** component created using this API does not respond to drawing instructions when the component is invisible. Invisible scenarios mainly include the page where the component is located entering the background, the component sliding out of the window, and setting the [visibility](arkts-arkui-common-comp-commonmethod-c.md#visibility) attribute to hidden. Scenarios where the component is obscured by other components or other windows are not included.

**Since:** 8

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-CanvasInterface-(context?: CanvasRenderingContext2D | DrawingRenderingContext): CanvasAttribute--><!--Device-CanvasInterface-(context?: CanvasRenderingContext2D | DrawingRenderingContext): CanvasAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| context | [CanvasRenderingContext2D](arkts-arkui-canvas-comp-canvasrenderingcontext2d-c.md) &#124; [DrawingRenderingContext](arkts-arkui-canvas-comp-drawingrenderingcontext-c.md) | No | 2D rendering context for a canvas. <br>**CanvasRenderingContext2D**: Canvases cannot share one **CanvasRenderingContext2D** object. For details, see [CanvasRenderingContext2D](arkts-arkui-canvas-comp-canvasrenderingcontext2d-c.md). **DrawingRenderingContext**: Canvases cannot share one **DrawingRenderingContext** object. For details, see [DrawingRenderingContext](arkts-arkui-canvas-comp-drawingrenderingcontext-c.md). <br>If the value is **null** or **undefined**, **context** is considered unset. |

## Canvas

```TypeScript
Canvas(context: CanvasRenderingContext2D | DrawingRenderingContext, imageAIOptions: ImageAIOptions)
```

When creating a **Canvas** component, the maximum area cannot exceed 10000 px × 10000 px. If the size exceeds this limit, the **Canvas** component will fail to be created. You can specify a **CanvasRenderingContext2D** or **DrawingRenderingContext** object, along with AI analysis options.

The **Canvas** component created using this API does not respond to drawing instructions when the component is invisible. Invisible scenarios mainly include the page where the component is located entering the background, the component sliding out of the window, and setting the [visibility](arkts-arkui-common-comp-commonmethod-c.md#visibility) attribute to hidden. Scenarios where the component is obscured by other components or other windows are not included.

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-CanvasInterface-(context: CanvasRenderingContext2D | DrawingRenderingContext, imageAIOptions: ImageAIOptions): CanvasAttribute--><!--Device-CanvasInterface-(context: CanvasRenderingContext2D | DrawingRenderingContext, imageAIOptions: ImageAIOptions): CanvasAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| context | [CanvasRenderingContext2D](arkts-arkui-canvas-comp-canvasrenderingcontext2d-c.md) &#124; [DrawingRenderingContext](arkts-arkui-canvas-comp-drawingrenderingcontext-c.md) | Yes | 2D rendering context for a canvas. <br>**CanvasRenderingContext2D**: Canvases cannot share one **CanvasRenderingContext2D** object. For details, see [CanvasRenderingContext2D](arkts-arkui-canvas-comp-canvasrenderingcontext2d-c.md). **DrawingRenderingContext**: Canvases cannot share one **DrawingRenderingContext** object. For details, see [DrawingRenderingContext](arkts-arkui-canvas-comp-drawingrenderingcontext-c.md). <br>If the value is **null** or **undefined**, **context** is considered unset. |
| imageAIOptions | [ImageAIOptions](../arkts-apis/arkts-arkui-imageaioptions-i.md) | Yes | AI image analysis options. You can configure the analysis type or bind an analyzer controller through this parameter. <br>If the value is **null** or **undefined**, the default value of **ImageAIOptions** is used. The default value is **{ type: [ImageAnalyzerType.SUBJECT, ImageAnalyzerType.TEXT], aiController: new ImageAnalyzerController() }**, indicating that subject recognition and text recognition are enabled. |

## Canvas

```TypeScript
Canvas(params: CanvasParams)
```

Creates a **Canvas** component that does not cache commands using **CanvasParams**. When creating a **Canvas** component, the maximum area cannot exceed 10000 px × 10000 px. If the area exceeds this limit, the **Canvas** component cannot be created properly. When the **Canvas** component does not have a fixed size set, it expands to its maximum available size by default.

> **NOTE:** 
> 
> * The **Canvas** component created using this API returns a [DrawingRenderingContext](arkts-arkui-canvas-comp-drawingrenderingcontext-c.md) object in the input parameter of the [onReady](arkts-arkui-canvas-comp-attribute.md#onready) callback, which can be used for drawing on the **Canvas** component.
> 
> * The **Canvas** component created using this API does not respond to drawing instructions when the component is invisible.
> 
> * Invisible scenarios mainly include the page where the component is located entering the background, the component sliding out of the window, and setting the [visibility](arkts-arkui-common-comp-commonmethod-c.md#visibility) attribute to hidden. Scenarios where the component is obscured by other components or other windows are not included.

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 23.

<!--Device-CanvasInterface-(params: CanvasParams): CanvasAttribute--><!--Device-CanvasInterface-(params: CanvasParams): CanvasAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| params | [CanvasParams](arkts-arkui-canvas-comp-canvasparams-i.md) | Yes | Construction parameters of the **Canvas** component, used to create a **Canvas** component that does not cache drawing instructions. For details about the configuration parameters, see [CanvasParams](arkts-arkui-canvas-comp-canvasparams-i.md). |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [CanvasAttribute](arkts-arkui-canvas-comp-attribute.md#canvasattribute) | The [universal attributes](arkts-arkui-common-comp-commonmethod-c.md) are supported. |
| [CanvasGradient](arkts-arkui-canvas-comp-canvasgradient-c.md) | A gradient object that allows multiple color breakpoints to be set through the **addColorStop** method, achieving smooth color transitions. It is suitable for canvas filling and stroking scenarios. |
| [CanvasPath](arkts-arkui-canvas-comp-canvaspath-c.md) | Path object, which provides basic methods for drawing paths. For details about the path-related APIs, see the description in **CanvasRenderingContext2D**. |
| [CanvasRenderer](arkts-arkui-canvas-comp-canvasrenderer-c.md) | After the **CanvasRenderingContext2D** object is bound to the **Canvas** component, you can draw shapes, texts, and images on the **Canvas** component. |
| [CanvasRenderingContext2D](arkts-arkui-canvas-comp-canvasrenderingcontext2d-c.md) | **CanvasRenderingContext2D** is the 2D drawing context object of the **Canvas** component, used for custom drawing on the **Canvas** component. It supports drawing shapes (rectangles, circles, ellipses, paths, etc.), text, images, gradients, shadows, and many other drawing types, and is suitable for scenarios such as data visualization, game development, image editing, and custom UI drawing. With this object, developers can flexibly control the drawing process to achieve complex 2D graphic effects. |
| [DrawingRenderingContext](arkts-arkui-canvas-comp-drawingrenderingcontext-c.md) | **DrawingRenderingContext** provides a rendering context for drawing rectangles, text, images, and other objects on a canvas. |
| [ImageBitmap](arkts-arkui-canvas-comp-imagebitmap-c.md) | An **ImageBitmap** object stores pixel data rendered on a canvas. Since API version 11, when an application creates a [worker thread](../../../arkts-utils/worker-introduction.md), it can use **postMessage** to transfer the **ImageBitmap** instance to the worker thread for drawing, and use **onmessage** to receive the drawing results sent by the worker thread for display. |
| [ImageData](arkts-arkui-canvas-comp-imagedata-c.md) | The **ImageData** object stores pixel data rendered on a canvas, supporting reading, modifying, and manipulating pixels. It is suitable for scenarios such as image processing, pixel-level editing, and special effect filters. With **ImageData**, you can precisely control each pixel of an image, implement custom image processing algorithms, and provide flexible pixel-level data access for canvas drawing. |
| [OffscreenCanvas](arkts-arkui-canvas-comp-offscreencanvas-c.md) | The **OffscreenCanvas** component is used to draw custom graphics. |
| [OffscreenCanvasRenderingContext2D](arkts-arkui-canvas-comp-offscreencanvasrenderingcontext2d-c.md) | Use **OffscreenCanvasRenderingContext2D** to draw shapes, images, and text offscreen onto a canvas. Offscreen drawing is a process where content to draw is first drawn into a buffer, then converted into an image, and finally drawn onto the canvas at once. Offscreen drawing uses the CPU for rendering, which is relatively slow. Therefore, avoid using offscreen drawing in scenarios that require high rendering speed. |
| [Path2D](arkts-arkui-canvas-comp-path2d-c.md) | A path object that supports path description and combination through its APIs, and can be drawn through the **stroke** or **fill** API of **Canvas**. **Path2D** supports path reuse, combination of multiple paths, and creation of paths based on SVG path strings. It is suitable for scenarios where the same path needs to be drawn multiple times, complex graphics need to be dynamically combined, or graphics need to be drawn based on SVG path data. |
| [RenderingContextSettings](arkts-arkui-canvas-comp-renderingcontextsettings-c.md) | Configures the settings of a **CanvasRenderingContext2D** object, including whether to enable anti-aliasing. |

### Interfaces

| Name | Description |
| --- | --- |
| [CanvasParams](arkts-arkui-canvas-comp-canvasparams-i.md) | Defines the parameters of the **Canvas** component. |
| [CanvasPattern](arkts-arkui-canvas-comp-canvaspattern-i.md) | **CanvasPattern** represents an object, created by the [createPattern](arkts-arkui-canvas-comp-canvasrenderer-c.md#createpattern) API, describing an image filling pattern based on the image and repetition mode. It is suitable for scenarios where pattern filling or background textures are needed on a canvas, simplifying pattern filling implementation and improving drawing efficiency. |
| [RenderingContextOptions](arkts-arkui-canvas-comp-renderingcontextoptions-i.md) | Defines the specific configuration parameters for the rendering context. |
| [Size](arkts-arkui-canvas-comp-size-i.md) | Provides size information of the **DrawingRenderingContext** object. |
| [TextMetrics](arkts-arkui-canvas-comp-textmetrics-i.md) | Size information of the text. |

### Types

| Name | Description |
| --- | --- |
| [CanvasDirection](arkts-arkui-canvas-comp-canvasdirection-t.md) | Defines the current text direction. The value type is a union of the types listed in the table below. |
| [CanvasFillRule](arkts-arkui-canvas-comp-canvasfillrule-t.md) | Defines the fill pattern algorithm used to determine whether a point is inside or outside a path. The value type is a union of the types listed in the table below. |
| [CanvasLineCap](arkts-arkui-canvas-comp-canvaslinecap-t.md) | Specifies the attribute of drawing the end of each line segment. |
| [CanvasLineJoin](arkts-arkui-canvas-comp-canvaslinejoin-t.md) | Defines the type of join between two non-zero-length segments (lines, arcs, and curves). The value type is a union of the types listed in the table below. |
| [CanvasTextAlign](arkts-arkui-canvas-comp-canvastextalign-t.md) | Defines the type of text alignment. The value type is a union of the types listed in the table below. |
| [CanvasTextBaseline](arkts-arkui-canvas-comp-canvastextbaseline-t.md) | Defines the text baseline type. The value type is a union of the types listed in the table below. |
| [DrawingCanvas](arkts-arkui-canvas-comp-drawingcanvas-t.md) | Defines a canvas object for drawing content on the **XComponent** component. |
| [FrameNode](arkts-arkui-canvas-comp-framenode-t.md) | Import the frame node type object for Canvas. |
| [ImageSmoothingQuality](arkts-arkui-canvas-comp-imagesmoothingquality-t.md) | Sets the image smoothness attribute. |

## Examples

Draw an image using drawImage, obtain an ImageData object through the getImageData API, and then draw the image data onto the canvas using the putImageData API.

```TypeScript
// xxx.ets
@Entry
@Component
struct Translate {
  private settings: RenderingContextSettings = new RenderingContextSettings(true);
  private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
  // Replace "common/images/1234.png" with the image resource file you use.
  private img: ImageBitmap = new ImageBitmap("common/images/1234.png");

  build() {
    Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
      Canvas(this.context)
        .width('100%')
        .height('100%')
        .backgroundColor('#ffff00')
        .onReady(() => {
          this.context.drawImage(this.img, 0, 0, 130, 130)
          let imageData = this.context.getImageData(50, 50, 130, 130)
          this.context.putImageData(imageData, 150, 150)
        })
    }
    .width('100%')
    .height('100%')
  }
}
```

Create a CanvasPattern object via createPattern, set the matrix parameter in the onReady callback and on button click respectively, and call the setTransform method to apply the matrix transformation.

> NOTE
> 
> The resources used in this example are not located in the src > main > resource directory. Starting from DevEco Studio 6.0.0 Beta2, the resources that are located outside the resources directory are not packaged by default when a project or module is created. To package these resources, go to buildOption > resOptions > copyCodeResource in the module's build-profile.json5 file, and set enable to true. For details, see the description of [copyCodeResource](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/ide-hvigor-build-profile#section754823013348) in resOptions.

```TypeScript
// xxx.ets
@Entry
@Component
struct CanvasPatternPage {
  private settings: RenderingContextSettings = new RenderingContextSettings(true);
  private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
  private matrix: Matrix2D = new Matrix2D();
  // Replace "common/pattern.jpg" with the image resource file you use.
  private img: ImageBitmap = new ImageBitmap('common/pattern.jpg');
  private pattern: CanvasPattern | null = null;

  build() {
      Column() {
        Button('Click to set transform')
          .onClick(() => {
            this.matrix.scaleY = 1
            this.matrix.scaleX = 1
            this.matrix.translateX = 50
            this.matrix.translateY = 200
            if (this.pattern) {
              this.pattern.setTransform(this.matrix)
            }
            this.context.fillRect(0, 0, 480, 720)
          })
          .width('45%')
          .margin('5px')
        Canvas(this.context)
          .width('100%')
          .height('80%')
          .backgroundColor('#FFFFFF')
          .onReady(() => {
            this.pattern = this.context.createPattern(this.img, 'no-repeat')
            this.matrix.scaleY = 0.5
            this.matrix.scaleX = 0.5
            this.matrix.translateX = 50
            this.matrix.translateY = 50
            if (this.pattern) {
              this.context.fillStyle = this.pattern
              this.pattern.setTransform(this.matrix)
            }
            this.context.fillRect(0, 0, 480, 720)
          })
      }
      .width('100%')
      .height('100%')
  }
}
```
