# Filter（系统接口）

```TypeScript
interface Filter
```

Filter效果类，用于将模糊、边缘像素扩展、水波纹等效果添加到组件上。在调用Filter的方法前，需要先通过[createFilter](arkts-arkgraphics2d-uieffect-createfilter-f.md)创建一个Filter实例。

**起始版本：** 12

<!--Device-uiEffect-interface Filter--><!--Device-uiEffect-interface Filter-End-->

**系统能力：** SystemCapability.Graphics.Drawing

## 导入模块

```TypeScript
import { uiEffect } from '@kit.ArkGraphics2D';
```

## bezierWarp

```TypeScript
bezierWarp(controlPoints: Array<common2D.Point>): Filter
```

将贝塞尔曲线变形的效果添加至组件上。该效果通过在图层边界上创建封闭的贝塞尔曲线，实现对图像的精准扭曲和形状调整。贝塞尔曲线共有四段，首尾顺次相连，每段包含一个顶点和两个切点。典型应用场景包括人脸形变特效、卡片透视变形等。

**起始版本：** 20

<!--Device-Filter-bezierWarp(controlPoints: Array<common2D.Point>): Filter--><!--Device-Filter-bezierWarp(controlPoints: Array<common2D.Point>): Filter-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| controlPoints | Array&lt;[common2D.Point](arkts-arkgraphics2d-common2d-point-i.md)&gt; | 是 | 12个贝塞尔形变控制点，数组长度必须为12，更改控制点的位置可改变形成边缘的曲线形状，从而扭曲图像。控制点坐标使用归一化坐标系（默认范围为[0, 1]），且坐标值可大于1或小于0。数组长度不为12时效果不生效。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](arkts-arkgraphics2d-uieffect-filter-i.md) | 返回挂载了贝塞尔曲线变形效果的Filter。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |

<!--Del-->
**示例**

```TypeScript
import { common2D, uiEffect } from '@kit.ArkGraphics2D';

@Entry
@Component
struct BezierWarpExample {
  @State valueBezier: Array<common2D.Point> = [
    { x: 0, y: 0 }, { x: 1 / 3, y: 0 }, { x: 2 / 3, y: 0 }, // top edge
    { x: 0.5, y: 0 }, { x: 0.5, y: 1 / 3 }, { x: 1, y: 2 / 3 }, // right edge
    { x: 1, y: 1 }, { x: 2 / 3, y: 1 }, { x: 1 / 3, y: 1 }, // bottom edge
    { x: 0, y: 1 }, { x: 0, y: 2 / 3 }, { x: 0, y: 1 / 3 }]; // left edge

  build() {
    Column() {
      Image($rawfile('test.jpg'))
        // 将贝塞尔曲线变形的效果添加至组件上
        .foregroundFilter(uiEffect.createFilter().bezierWarp(this.valueBezier))
    }
  }
}
```

<!--DelEnd-->

## blurBubblesRise

```TypeScript
blurBubblesRise(param: BlurBubblesRiseEffectParam): Filter
```

应用模糊气泡上升效果到图像，模拟气泡在液体中上升的梦幻模糊扭曲效果。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-Filter-blurBubblesRise(param: BlurBubblesRiseEffectParam): Filter--><!--Device-Filter-blurBubblesRise(param: BlurBubblesRiseEffectParam): Filter-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| param | [BlurBubblesRiseEffectParam](arkts-arkgraphics2d-uieffect-blurbubblesriseeffectparam-i-sys.md) | 是 | 模糊气泡上升效果的参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](arkts-arkgraphics2d-uieffect-filter-i.md) | 返回模糊气泡上升滤镜。 |

<!--Del-->
**示例**

```TypeScript
import { uiEffect } from '@kit.ArkGraphics2D';
import { image } from '@kit.ImageKit';

@Entry
@Component
struct BlurBubblesRiseExample {
  private context: Context | undefined = this.getUIContext().getHostContext();
  @State blurIntensity: number = 0.8;
  @State mixStrength: number = 0.6;
  @State progress: number = 0.5;
  @State maskImage: image.PixelMap | null = null;

  aboutToAppear() {
    if (this.context) {
      this.getImagePixelMap(this.context)
    }
  }

  getImagePixelMap(context: Context) {
    let resourceMgr = context.resourceManager;
    resourceMgr?.getMediaContent($r('app.media.drawBlurMask').id)
      .then((val: Uint8Array) => {
        let buffer: ArrayBuffer = val.buffer.slice(0, val.buffer.byteLength);
        let imageSource: image.ImageSource = image.createImageSource(buffer);
        imageSource.createPixelMap().then((pixelmap: image.PixelMap) => {
          this.maskImage = pixelmap as PixelMap;
        }).finally(() => {
          imageSource.release();
        });
      });
  }

  build() {
    Stack() {
      Image($r('app.media.test'))
        .width('100%')
        .height('100%')
        // 应用模糊气泡上升效果到图像，模拟气泡在液体中上升的梦幻模糊扭曲效果
        .foregroundFilter(uiEffect.createFilter().blurBubblesRise({
          blurIntensity: this.blurIntensity,
          mixStrength: this.mixStrength,
          progress: this.progress,
          maskImage: this.maskImage
        }))
    }
    .width('100%')
    .height('100%')
  }
}
```

<!--DelEnd-->

## colorGradient

```TypeScript
colorGradient(colors: Array<Color>, positions: Array<common2D.Point>, strengths: Array<number>,
        alphaMask?: Mask): Filter
```

为组件内容添加颜色渐变效果。

**起始版本：** 20

<!--Device-Filter-colorGradient(colors: Array<Color>, positions: Array<common2D.Point>, strengths: Array<double>,        alphaMask?: Mask): Filter--><!--Device-Filter-colorGradient(colors: Array<Color>, positions: Array<common2D.Point>, strengths: Array<double>,        alphaMask?: Mask): Filter-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| colors | Array&lt;Color&gt; | 是 | 颜色数组，多个颜色的渐变。数组长度取值范围为[0, 12], 每一个颜色值取值范围需大于等于0。数组长度等于0或大于12时无效果，colors、positions和strengths的数组长度不相等时无效果。 |
| positions | Array&lt;[common2D.Point](arkts-arkgraphics2d-common2d-point-i.md)&gt; | 是 | 位置数组，颜色对应的分布位置。数组长度取值范围为[0, 12]。数组长度等于0或大于12时无效果，colors、positions和strengths的数组长度不相等时无效果。 |
| strengths | Array&lt;number&gt; | 是 | 强度数组，颜色对应的扩散强度。数组长度取值范围为[0, 12], 每一个强度值取值范围需大于等于0。数组长度等于0或大于12时无效果，colors、positions和strengths的数组长度不相等时无效果。 |
| alphaMask | [Mask](arkts-arkgraphics2d-uieffect-mask-c-sys.md) | 否 | 控制渐变效果透明度分布的遮罩。可通过Mask类的创建方法（如createRippleMask、createRadialGradientMask等）创建Mask实例。当需要控制颜色渐变效果的透明度分布（如局部透明或动态透明效果）时传入此参数。不设置时，颜色渐变效果的透明度完全由colors参数决定。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](arkts-arkgraphics2d-uieffect-filter-i.md) | 返回挂载了颜色渐变效果的Filter。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |

<!--Del-->
**示例**

```TypeScript
import { common2D, uiEffect } from '@kit.ArkGraphics2D';

@Entry
@Component
struct ColorGradientExample {
  @State gradientColors: Array<uiEffect.Color> = [
    {red: 1.0, green: 0.8, blue: 0.5, alpha: 0.8},
    {red: 1.0, green: 1.5, blue: 0.5, alpha: 1.0}
  ];

  @State gradientPositions: Array<common2D.Point> = [
    {x: 0.2, y: 0.2},
    {x: 0.8, y: 0.6}
  ];

  @State gradientStrengths: Array<number> = [0.3, 0.3];

  build() {
    Column() {
      Row()
        .width('100%')
        .height('100%')
        // 为组件内容添加颜色渐变效果
        .backgroundFilter(uiEffect.createFilter().colorGradient(this.gradientColors, this.gradientPositions, this.gradientStrengths))
    }
  }
}
```

<!--DelEnd-->

## contentLight

```TypeScript
contentLight(lightPosition: common2D.Point3d, lightColor: common2D.Color, lightIntensity: number,
      displacementMap?: Mask): Filter
```

为组件内容添加3D光照效果。

**起始版本：** 20

<!--Device-Filter-contentLight(lightPosition: common2D.Point3d, lightColor: common2D.Color, lightIntensity: double,      displacementMap?: Mask): Filter--><!--Device-Filter-contentLight(lightPosition: common2D.Point3d, lightColor: common2D.Color, lightIntensity: double,      displacementMap?: Mask): Filter-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| lightPosition | [common2D.Point3d](arkts-arkgraphics2d-common2d-point3d-i.md) | 是 | 光源在组件空间的位置，[-1, -1, 0]为组件左上角，[1, 1, 0]为组件的右下角，z轴分量越大光源离组件平面越远，可照射区域越大。x分量取值范围为[-10, 10]，y分量取值范围为[-10, 10]，z分量取值范围为[0, 10]，超出范围会自动截断。 |
| lightColor | [common2D.Color](arkts-arkgraphics2d-common2d-color-i.md) | 是 | 光源颜色，RGBA各分量取值范围为[0, 1]，超出范围会自动截断。 |
| lightIntensity | number | 是 | 光源强度，取值范围为[0, 1]，数值越大光源亮度越大，超出范围会自动截断。 |
| displacementMap | [Mask](arkts-arkgraphics2d-uieffect-mask-c-sys.md) | 否 | 置换贴图参数，该参数暂不生效，不建议传入。不设置时对功能无影响。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](arkts-arkgraphics2d-uieffect-filter-i.md) | 返回了具有内容光照效果的Filter。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |

<!--Del-->
**示例**

```TypeScript
import { common2D, uiEffect } from '@kit.ArkGraphics2D';

@Entry
@Component
struct Index {
  @State contentLightPosition: common2D.Point3d = {
    x: 0, y: 0, z: 2
  };
  @State contentLightColor: common2D.Color = {
    red: 1,
    green: 1,
    blue: 1,
    alpha: 1
  };
  @State lightIntensity: number = 1;

  build() {
    Column() {
      Stack() {
        Image($r('app.media.man'))
          .width('646px')
          .height('900px')
          .borderRadius(10)
          // 为组件内容添加3D光照效果
          .foregroundFilter(uiEffect.createFilter().contentLight(this.contentLightPosition, this.contentLightColor, this.lightIntensity))
      }
      .width('100%')
      .height('55%')
    }
    .height('100%')
    .width('100%')
    .justifyContent(FlexAlign.Center)
    .backgroundColor('#555')
  }
}
```

<!--DelEnd-->

## directionLight

```TypeScript
directionLight(direction: common2D.Point3d, color: Color, intensity: number, mask?: Mask, factor?: number): Filter
```

为组件内容提供基于Mask和平行光的光照效果。平行光从统一方向照射组件平面，所有光线方向一致，不因距离衰减，光照强度在组件各处均匀分布，适合模拟太阳光等远距离光源场景。与contentLight的点光源不同，平行光无需指定光源具体位置。通过Mask可控制光照细节，通过factor可结合高度图增强浮雕效果。

**起始版本：** 20

<!--Device-Filter-directionLight(direction: common2D.Point3d, color: Color, intensity: double, mask?: Mask, factor?: double): Filter--><!--Device-Filter-directionLight(direction: common2D.Point3d, color: Color, intensity: double, mask?: Mask, factor?: double): Filter-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| direction | [common2D.Point3d](arkts-arkgraphics2d-common2d-point3d-i.md) | 是 | 入射光的方向，通过三维坐标表示光线的入射方向。 |
| color | Color | 是 | 光照颜色。 |
| intensity | number | 是 | 光照强度，取值范围为[0, +∞)，数值越大光源亮度越大。 @param { Mask } [mask] - 置换贴图，用于描述二维图像表面的三维细节。可通过Mask类的创建方法（如createRippleMask、createRadialGradientMask等）创建Mask实例。当需要增强局部细节和光照反射效果（如浮雕、凹凸纹理）时传入此参数。通过法线或高度图实现，若输入为高度图需与factor参数配合使用。不设置时默认为空，表现为全局无细节的平面光照效果。 @param { double } [factor] - 采样缩放系数。当使用高度图作为mask且需要控制高度缩放时传入此参数。不设置时mask作为法线图采样直接使用；设置了值时mask作为高度图采样，实际高度值为mask采样值与factor的乘积。 @returns { Filter } - 返回挂载了由置换贴图控制的光照效果的Filter。 @throws { BusinessError } 202 - Permission verification failed. A non-system application calls a system API. @syscap SystemCapability.Graphics.Drawing @systemapi @since 20 dynamic @since 23 static |
| mask | [Mask](arkts-arkgraphics2d-uieffect-mask-c-sys.md) | 否 |  |
| factor | number | 否 |  |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) |  |

<!--Del-->
**示例**

```TypeScript
import { uiEffect, common2D } from '@kit.ArkGraphics2D';

@Entry
@Component
struct Index {
  @State rippleMaskCenter: common2D.Point = {x:0.5, y:0.5};
  @State rippleMaskRadius: number = 0.0;
  @State rippleMaskWidth: number = 0.0;
  @State color: Color = Color.Transparent;

  build() {
    Column() {
      RelativeContainer() {
        Image($r('app.media.back')).width('100%').height('100%')
        Stack()
          .width('100%')
          .height('100%')
          .backgroundColor(this.color)
          // 为组件内容提供基于Mask和平行光的光照效果
          .backgroundFilter(uiEffect.createFilter()
            .directionLight(
              {x:0, y:0, z:-1}, {red:2.0, green:2.0, blue:2.0, alpha:1.0}, 0.5,
              uiEffect.Mask.createRippleMask(this.rippleMaskCenter, this.rippleMaskRadius, this.rippleMaskWidth, 0.0)
              ))
          .onClick(() => {
            this.getUIContext().animateTo({duration: 1000}, () => {
              this.rippleMaskWidth = 1.0;
            })
          })
      }
    }.alignItems(HorizontalAlign.Center).borderWidth(2)
  }
}
```

<!--DelEnd-->

## displacementDistort

```TypeScript
displacementDistort(displacementMap: Mask, factor?: [number, number]): Filter
```

为组件内容添加扭曲效果。

**起始版本：** 20

<!--Device-Filter-displacementDistort(displacementMap: Mask, factor?: [double, double]): Filter--><!--Device-Filter-displacementDistort(displacementMap: Mask, factor?: [double, double]): Filter-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| displacementMap | [Mask](arkts-arkgraphics2d-uieffect-mask-c-sys.md) | 是 | 置换贴图，用于控制扭曲的方向和强度。可通过Mask类的创建方法（如createRippleMask、createPixelMapMask等）创建Mask实例。与factor相乘后共同决定扭曲程度。 |
| factor | [number, number] | 否 | 指定水平、竖直方向扭曲程度系数。当需要控制扭曲的方向和强度（如单向扭曲或差异扭曲）时传入此参数。系数的绝对值越大，扭曲程度越明显，建议取值范围为[-10.0, 10.0]。不设置时默认值为[1.0, 1.0]，表示水平和竖直方向均应用默认扭曲强度。设置为[0.0, 0.0]时，无扭曲效果。Mask的灰度值控制扭曲的方向和强度，factor与Mask灰度值相乘后共同决定最终的扭曲程度，即实际扭曲值 = Mask灰度值 × factor值。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](arkts-arkgraphics2d-uieffect-filter-i.md) | 返回挂载了扭曲效果的Filter。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |

<!--Del-->
**示例**

```TypeScript
import { uiEffect } from '@kit.ArkGraphics2D';

@Entry
@Component
struct DisplacementDistortExample {
  @State distortMask: uiEffect.Mask = uiEffect.Mask.createRippleMask({x: 0.5, y: 0.5}, 0.2, 0.3, 0.0);

  build() {
    Stack() {
      Image($rawfile('test.png'))
      Row()
        .width('100%')
        .height('100%')
        // 为组件内容添加扭曲效果
        .backgroundFilter(uiEffect.createFilter().displacementDistort(this.distortMask, [5.0, 5.0]))
    }
  }
}
```

<!--DelEnd-->

## distort

```TypeScript
distort(distortionK: number): Filter
```

将透镜畸变效果添加至组件上。

**起始版本：** 13

<!--Device-Filter-distort(distortionK: double): Filter--><!--Device-Filter-distort(distortionK: double): Filter-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| distortionK | number | 是 | 畸变系数，表示透镜畸变的程度，取值范围为[-1, 1]。畸变系数设置小于-1的值时，按值为-1处理；设置大于1的值时，按值为1处理。畸变系数小于0时，效果为桶形畸变；大于0时，效果为枕形畸变；越接近0时，畸变程度越小，等于0时，没有畸变效果。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](arkts-arkgraphics2d-uieffect-filter-i.md) | 返回挂载了透镜畸变效果的Filter。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |

<!--Del-->
**示例**

```TypeScript
// 将透镜畸变效果添加至组件上
let filter = uiEffect.createFilter();
filter.distort(-0.5);
```

<!--DelEnd-->

## edgeLight

```TypeScript
edgeLight(alpha: number, color?: Color, mask?: Mask, bloom?: boolean): Filter
```

为组件内容检测边缘，并添加边缘高亮效果。该效果自动检测组件内容的边缘轮廓并叠加高亮描边。

**起始版本：** 20

<!--Device-Filter-edgeLight(alpha: double, color?: Color, mask?: Mask, bloom?: boolean): Filter--><!--Device-Filter-edgeLight(alpha: double, color?: Color, mask?: Mask, bloom?: boolean): Filter-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| alpha | number | 是 | 指定描边高光透明度，越大描边越明显。取值范围为[0, 1]。设置为0时无描边；设置小于0的值时，按值为0处理；设置大于1的值时，按值为1处理。 |
| color | Color | 否 | 指定描边高光颜色，RGB各分量取值范围为[0, +∞)。当需要自定义描边高光颜色（如强调特定颜色效果）时传入此参数。不设置时，默认使用组件内容的原始颜色。设置了color参数时，Color中的alpha不发挥作用，仅使用rgb。 @param { Mask } [mask] - 指定描边高光强度遮罩。可通过Mask类的创建方法（如createRippleMask、createRadialGradientMask等）创建Mask实例。当需要控制描边高光效果的作用区域（如局部高光而非全局高光）时传入此参数。不设置时，默认组件内容全部有描边高光效果。 @param { boolean } [bloom] - 指定描边是否发光。当需要增强视觉效果时设置为true；当需要简洁描边效果时设置为false。不设置时默认为true（带发光效果）。小于16*16的图片默认只有描边效果，无发光效果，此参数失去作用。 @returns { Filter } - 返回挂载了描边高光效果的Filter。 @throws { BusinessError } 202 - Permission verification failed. A non-system application calls a system API. @syscap SystemCapability.Graphics.Drawing @systemapi @since 20 dynamic @since 23 static |
| mask | [Mask](arkts-arkgraphics2d-uieffect-mask-c-sys.md) | 否 |  |
| bloom | boolean | 否 |  |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) |  |

<!--Del-->
**示例**

```TypeScript
import { uiEffect } from '@kit.ArkGraphics2D';

@Entry
@Component
struct EdgeLightExample {
  @State edgeLightColor: uiEffect.Color = {red: 0.0, green: 1.0, blue: 0.0, alpha: 1.0};

  @State edgeLightMask: uiEffect.Mask = uiEffect.Mask.createRippleMask({x: 0.5, y: 0.5}, 0.2, 0.5, 0.5);

  build() {
    Stack() {
      Image($rawfile('test.png'))
      Row()
        .width('100%')
        .height('100%')
        // 为组件内容检测边缘，并添加边缘高亮效果
        .backgroundFilter(uiEffect.createFilter().edgeLight(1.0, this.edgeLightColor, this.edgeLightMask, false))
    }
  }
}
```

<!--DelEnd-->

## emboss

```TypeScript
emboss(picture: image.PixelMap, outlineWidth: number, embossParam: EmbossParam): Filter
```

为组件内容添加浮雕效果。该效果提取内容中非透明区域的轮廓生成透明描边以呈现浮雕反光，并模拟折射、边缘光照、压暗、点光源和方向光等多重光效。支持调整描边宽度以及多重光效参数。

> **说明：** 
> 
> 建议作为材质滤镜或背景滤镜使用。
> 
> 输入内容应为仅包含单个主体、轮廓清晰的抠图图像，主体部分完全不透明，背景区域完全透明，
> 不符合该标准的输入内容可能产生异常效果。
> 
> 输入PixelMap的像素格式应为RGBA_8888、BGRA_8888、RGBA_F16或RGBA_1010102，
> 不符合该标准的像素格式会导致输出异常。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-Filter-emboss(picture: image.PixelMap, outlineWidth: double, embossParam: EmbossParam): Filter--><!--Device-Filter-emboss(picture: image.PixelMap, outlineWidth: double, embossParam: EmbossParam): Filter-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| picture | [image.PixelMap](../../apis-image-kit/arkts-apis/arkts-image-image-pixelmap-i.md) | 是 | 用于确定效果施加范围的图片，图片中主体区域不透明，其余区域透明。 |
| outlineWidth | number | 是 | 描边宽度，单位为px。主体向外扩展出宽度为outlineWidth的透明描边，超过作用图像范围自动截断。取值范围为[0.0, +∞)。 @param { EmbossParam } embossParam - 浮雕多重光效参数，包括折射、边缘光照、压暗、点光源和方向光等。 @returns { Filter } - 返回挂载了浮雕效果的Filter。 @syscap SystemCapability.Graphics.Drawing @systemapi @stagemodelonly @since 26.1.0 dynamic&static |
| embossParam | [EmbossParam](arkts-arkgraphics2d-uieffect-embossparam-i-sys.md) | 是 |  |

## flyInFlyOutEffect

```TypeScript
flyInFlyOutEffect(degree: number, flyMode: FlyMode): Filter
```

将飞入飞出形变效果添加至组件上。典型应用场景包括页面切换动画、窗口进出动画、对话框弹出动画、列表项进出动画等。

**起始版本：** 12

<!--Device-Filter-flyInFlyOutEffect(degree: double, flyMode: FlyMode): Filter--><!--Device-Filter-flyInFlyOutEffect(degree: double, flyMode: FlyMode): Filter-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| degree | number | 是 | 表示控制飞入飞出形变的程度，取值范围为[0, 1]。越靠近1，变形程度越明显。超出取值范围形变不会出现效果。 |
| flyMode | [FlyMode](arkts-arkgraphics2d-uieffect-flymode-e-sys.md) | 是 | 飞入飞出的场景模式。BOTTOM表示从设备底部飞入飞出形变场景。TOP表示从设备顶部飞入飞出形变场景。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](arkts-arkgraphics2d-uieffect-filter-i.md) | 返回挂载了飞入飞出形变效果的Filter。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |

<!--Del-->
**示例**

```TypeScript
// 将飞入飞出形变效果添加至组件上
let filter = uiEffect.createFilter();
filter.flyInFlyOutEffect(0.5, uiEffect.FlyMode.TOP);
```

<!--DelEnd-->

## haloBloom

```TypeScript
haloBloom(tintColor: Color, bloomFactor: number, glowExposure: number): Filter
```

对图像应用柔和光晕泛光效果，在明亮区域周围产生柔和的光晕。

> **说明：** 
> 
> 建议作为前景滤镜使用。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-Filter-haloBloom(tintColor: Color, bloomFactor: double, glowExposure: double): Filter--><!--Device-Filter-haloBloom(tintColor: Color, bloomFactor: double, glowExposure: double): Filter-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| tintColor | Color | 是 | 指定应用于光晕泛光的颜色色调。该值无限制，推荐范围为 [0, 1)。Alpha 通道无效。小于 0 或大于等于 1 的值无实际效果。当红、绿、蓝三个分量均设为 0 时，不应用色调，光晕泛光保留原始颜色。 @param { double } bloomFactor - 控制光晕泛光的亮度。该值无限制，推荐范围为 [0, 10]。设为 0 时，光晕泛光无可见效果。 @param { double } glowExposure - 控制光晕泛光的扩散范围。该值无限制，推荐范围为 [0, 10]。设为 0 时，光晕泛光无可见效果。 @returns { Filter } - 返回附加了光晕泛光效果的 Filter。 @syscap SystemCapability.Graphics.Drawing @systemapi @stagemodelonly @since 26.0.1 dynamic&static |
| bloomFactor | number | 是 |  |
| glowExposure | number | 是 |  |

<!--Del-->
**示例**

```TypeScript
import { uiEffect } from '@kit.ArkGraphics2D';

@Entry
@Component
struct example {
  @State tintColor: uiEffect.Color = { red: 1.0, green: 0.0, blue: 0.75, alpha: 1.0 };
  @State bloomFactor: number = 0.5;
  @State glowExposure: number = 0.5;

  build() {
    RelativeContainer() {
      Stack() {
        Image($r("app.media.startIcon"))
          .width(200)
          .height(200)
          .foregroundFilter(uiEffect.createFilter().haloBloom(
            this.tintColor,
            this.bloomFactor,
            this.glowExposure
          ))
      }
    }
  }
}
```

<!--DelEnd-->

## heatDistortion

```TypeScript
heatDistortion(param: HeatDistortionEffectParam): Filter
```

应用热浪扭曲效果到图像，模拟热空气流动产生的视觉扭曲效果。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-Filter-heatDistortion(param: HeatDistortionEffectParam): Filter--><!--Device-Filter-heatDistortion(param: HeatDistortionEffectParam): Filter-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| param | [HeatDistortionEffectParam](arkts-arkgraphics2d-uieffect-heatdistortioneffectparam-i-sys.md) | 是 | 热浪扭曲效果的参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](arkts-arkgraphics2d-uieffect-filter-i.md) | 返回添加了热浪扭曲效果的Filter。 |

<!--Del-->
**示例**

```TypeScript
import { uiEffect } from '@kit.ArkGraphics2D';

@Entry
@Component
struct HeatDistortionExample {
  @State intensity: number = 0.8;
  @State noiseScale: number = 2.0;
  @State riseWeight: number = 0.5;
  @State progress: number = 0.3;

  build() {
    Stack() {
      Image($r('app.media.test'))
        .width('100%')
        .height('100%')
        // 应用热浪扭曲效果到图像，模拟热空气流动产生的视觉扭曲
        .foregroundFilter(uiEffect.createFilter().heatDistortion({
          intensity: this.intensity,
          noiseScale: this.noiseScale,
          riseWeight: this.riseWeight,
          progress: this.progress
        }))
    }
    .width('100%')
    .height('100%')
  }
}
```

<!--DelEnd-->

## mapColorByBrightness

```TypeScript
mapColorByBrightness(colors: Array<Color>, positions: Array<number>): Filter
```

根据输入的颜色数组和对应的亮度锚点位置，将图片的亮度分布映射为指定的颜色渐变效果。颜色映射为循环方式，如输入5个颜色并按亮度锚点位置从小到大排序，则颜色映射顺序依次为第1个、第2个、第3个、第4个、第5个，然后循环回到第1个。

> **说明：** 
> 
> 建议作为前景滤镜使用。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-Filter-mapColorByBrightness(colors: Array<Color>, positions: Array<double>): Filter--><!--Device-Filter-mapColorByBrightness(colors: Array<Color>, positions: Array<double>): Filter-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| colors | Array&lt;Color&gt; | 是 | 应用的颜色数组。每个颜色的各分量值（包括alpha）均参与映射，且必须大于等于0.0，推荐使用范围为[0.0, 1.0]。小于0.0时无效果。大于1.0时按1.0处理。数组长度范围为1到5，数组长度小于1时无效果；数组长度为1时为纯色效果；数组长度大于5时，效果仅应用前5个颜色。 |
| positions | Array&lt;number&gt; | 是 | 每个颜色对应的亮度锚点位置。亮度值越小对应图片中越暗的区域，0.0对应最暗（黑色），1.0对应最亮（白色）。取值范围为[0.0, 1.0]，超出范围时按边界值处理。数组长度必须与colors数组的长度一致，不一致时无效果。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](arkts-arkgraphics2d-uieffect-filter-i.md) | 返回挂载了颜色亮度映射效果的Filter。 |

<!--Del-->
**示例**

```TypeScript
import { uiEffect } from '@kit.ArkGraphics2D';

@Entry
@Component
struct Index {
  @State colors: Array<uiEffect.Color> = [
    { red: 0.0, green: 0.0, blue: 0.0, alpha: 1.0 },
    { red: 1.0, green: 0.1, blue: 0.1, alpha: 1.0 },
    { red: 1.0, green: 1.0, blue: 1.0, alpha: 1.0 }
  ];
  @State positions: Array<number> = [0.0, 0.5, 1.0];

  build() {
    RelativeContainer() {
      Stack() {
        Image($r("app.media.startIcon"))
          .width(200)
          .height(200)
          // 根据图片的明暗程度进行颜色渐变映射
          .foregroundFilter(uiEffect.createFilter().mapColorByBrightness(this.colors, this.positions))
      }
    }
    .height('100%')
    .width('100%')
  }
}
```

<!--DelEnd-->

## maskDispersion

```TypeScript
maskDispersion(dispersionMap: Mask, alpha: number, rFactor?: [number, number], gFactor?: [number, number],
      bFactor?: [number, number]): Filter
```

为组件内容添加由置换贴图控制的色散效果，模拟光线通过棱镜时的色散现象。典型应用场景包括炫彩特效、棱镜折射模拟等。

**起始版本：** 20

<!--Device-Filter-maskDispersion(dispersionMap: Mask, alpha: double, rFactor?: [double, double], gFactor?: [double, double],      bFactor?: [double, double]): Filter--><!--Device-Filter-maskDispersion(dispersionMap: Mask, alpha: double, rFactor?: [double, double], gFactor?: [double, double],      bFactor?: [double, double]): Filter-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| dispersionMap | [Mask](arkts-arkgraphics2d-uieffect-mask-c-sys.md) | 是 | 置换贴图，用于控制色散的强度、方向和透明度。建议使用PixelMapMask类型的置换贴图，可通过自定义图片纹理实现对色散区域和强度的精细控制。可通过createPixelMapMask方法创建Mask实例。 |
| alpha | number | 是 | 色散整体透明度，透明度越小效果越透明。取值范围为[0, 1.0]。透明度设置为0时色散效果不生效；透明度设置小于0的值时，按值为0处理；设置大于1.0的值时，按值为1.0处理。 |
| rFactor | [number, number] | 否 | X/Y方向上R通道的色散基础偏移。当需要自定义红色通道的色散强度和方向时传入此参数，偏移越大红色色散效果越明显。不传入时默认值为[0.0, 0.0]，无R通道色散偏移。每个方向上的取值范围为[-1.0, 1.0]，超出范围自动截断。 |
| gFactor | [number, number] | 否 | X/Y方向上G通道的色散基础偏移。当需要自定义绿色通道的色散强度和方向时传入此参数。不传入时默认值为[0.0, 0.0]，无G通道色散偏移。取值范围同rFactor，为[-1.0, 1.0]，超出范围自动截断。 |
| bFactor | [number, number] | 否 | X/Y方向上B通道的色散基础偏移。当需要自定义蓝色通道的色散强度和方向时传入此参数。不传入时默认值为[0.0, 0.0]，无B通道色散偏移。取值范围同rFactor，为[-1.0, 1.0]，超出范围自动截断。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](arkts-arkgraphics2d-uieffect-filter-i.md) | 返回挂载了由置换贴图控制的色散效果的Filter。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |

<!--Del-->
**示例**

```TypeScript
import {image} from '@kit.ImageKit';
import {common2D, uiEffect} from '@kit.ArkGraphics2D';
import {common} from '@kit.AbilityKit';

@Entry
@Component
struct MaskDispersion {
  @State pixelMap: PixelMap | null = null;
  @State src: common2D.Rect = { left: 0, top: 0, right: 1.0, bottom: 1.0 };
  @State dst: common2D.Rect = { left: 0, top: 0, right: 1.0, bottom: 1.0 };
  @State fillColor: uiEffect.Color = { red: 0, green: 0, blue: 0, alpha: 0 };

  onPageShow(): void {
    let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
    context.resourceManager.getMediaByName('mask_alpha').then(val => {
      let buffer = val.buffer.slice(0, val.buffer.byteLength);
      let imageSource = image.createImageSource(buffer);
      imageSource.createPixelMap().then(pixelMap => {
        this.pixelMap = pixelMap;
      }).finally(() => {
        imageSource.release();
      })
    })
  }

  build() {
    if (this.pixelMap) {
      Stack() {
        Image($rawfile('test.png'))
        Row()
          .width('100%')
          .height('100%')
          // 为组件内容添加由置换贴图控制的色散效果
          .backgroundFilter(uiEffect.createFilter().maskDispersion(
            uiEffect.Mask.createPixelMapMask(this.pixelMap!, this.src, this.dst, this.fillColor),
            1.0,
            [0.5, -0.5],
            [0.0, 0.0],
            [-0.5, 0.5]))
      }
    } else {
      Stack() {
        Image($rawfile('test.png'))
      }
    }
  }
}
```

<!--DelEnd-->

## maskTransition

```TypeScript
maskTransition(alphaMask: Mask, factor?: number, inverse?: boolean): Filter
```

为组件内容提供基于Mask的转场效果，可用于页面切换动画、场景过渡效果等场景。

不建议在屏幕尺寸发生改变的过程中使用此效果，如：旋转屏幕，折叠屏开合屏幕等。

**起始版本：** 20

<!--Device-Filter-maskTransition(alphaMask: Mask, factor?: double, inverse?: boolean): Filter--><!--Device-Filter-maskTransition(alphaMask: Mask, factor?: double, inverse?: boolean): Filter-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| alphaMask | [Mask](arkts-arkgraphics2d-uieffect-mask-c-sys.md) | 是 | 通过遮罩指定转场效果的作用区域。可通过Mask类的创建方法（如createRippleMask、createRadialGradientMask等）创建Mask实例。Mask的灰度值决定转场效果的作用程度，灰度值越大的区域转场效果越明显。 |
| factor | number | 否 | 转场过渡系数。当需要控制转场进度（如动画中途或动态调整）时传入此参数，值越大画面越接近转场后页面。不设置时默认值为1.0（转场完成状态）。取值范围为[0.0, 1.0]，超出范围自动截断到[0.0, 1.0]。 |
| inverse | boolean | 否 | 是否启用反向转场。当需要反向转场效果（如从后页面向前页面过渡）时设置为true；当需要正向转场效果（从前页面向后页面过渡）时设置为false。默认值为false（正向转场）。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](arkts-arkgraphics2d-uieffect-filter-i.md) | 返回挂载了转场效果的Filter。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |

<!--Del-->
**示例**

```TypeScript
import { uiEffect, common2D } from '@kit.ArkGraphics2D';

@Entry
@Component
struct Index {
  context = this.getUIContext();
  @State alpha: number = 0;
  @State enterNewPage:boolean = false;
  @State rippleMaskCenter: common2D.Point = {x:0.5, y:0.5};
  @State rippleMaskRadius: number = 0.1;
  build() {
    Stack() {
      // 转场前页面
      Image($r('app.media.before')).width('100%').height('100%')
        if (this.enterNewPage) {
          // 转场后页面
          Column().width('100%').height('100%').backgroundImage($r('app.media.after'))
            // 为组件内容提供基于Mask的转场效果
            .backgroundFilter(uiEffect.createFilter()
              .maskTransition(
                uiEffect.Mask.createRadialGradientMask(this.rippleMaskCenter, this.rippleMaskRadius,this.rippleMaskRadius, [[1, 0], [1, 1]]),
                this.alpha))
            .onAppear(() => {
              this.context.animateTo({ duration: 1000 }, () => {
                this.rippleMaskRadius = 1.3;
              })
              this.context.animateTo({ duration: 800 }, () => {
                this.alpha = 1;
              })
            })
        }
    }.borderWidth(2)
    .onClick(()=>{
      this.enterNewPage = !this.enterNewPage;
      if (this.enterNewPage) {
        this.alpha = 0;
        this.rippleMaskRadius = 0.1;
      }
    })
  }
}
```

<!--DelEnd-->

## pixelStretch

```TypeScript
pixelStretch(stretchSizes: Array<number>, tileMode: TileMode): Filter
```

将边缘像素扩展效果添加至组件上。

**起始版本：** 12

<!--Device-Filter-pixelStretch(stretchSizes: Array<double>, tileMode: TileMode): Filter--><!--Device-Filter-pixelStretch(stretchSizes: Array<double>, tileMode: TileMode): Filter-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| stretchSizes | Array&lt;number&gt; | 是 | 上下左右四个方向边缘像素扩展的百分比比例，取值范围为[-1, 1]。正值表示向外扩展，上下左右四个方向分别用指定原图比例的边缘像素填充。负值表示内缩，但是最终图像大小不变。注意四个方向对应的参数需统一为非正值或非负值，否则效果无效。 |
| tileMode | TileMode | 是 | 边缘像素扩展的像素填充模式。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](arkts-arkgraphics2d-uieffect-filter-i.md) | 返回挂载了边缘像素扩展效果的Filter。 |

<!--Del-->
**示例**

```TypeScript
// 将边缘像素扩展效果添加至组件上
let filter = uiEffect.createFilter();
filter.pixelStretch([0.2, 0.2, 0.2, 0.2], uiEffect.TileMode.CLAMP);
```

<!--DelEnd-->

## radiusGradientBlur

```TypeScript
radiusGradientBlur(radius: number, gradientParam: LinearGradientBlurOptions): Filter
```

为组件内容添加半径线性渐变模糊效果。

**起始版本：** 19

<!--Device-Filter-radiusGradientBlur(radius: double, gradientParam: LinearGradientBlurOptions): Filter--><!--Device-Filter-radiusGradientBlur(radius: double, gradientParam: LinearGradientBlurOptions): Filter-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| radius | number | 是 | 模糊半径，单位为px，模糊半径越大越模糊。取值范围为[0, 128]。模糊半径设置为0时不模糊；模糊半径设置小于0的值时，按值为0处理；设置大于128的值时，按值为128处理。 |
| gradientParam | LinearGradientBlurOptions | 是 | 线性渐变参数，包含两个部分fractionStops和direction。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](arkts-arkgraphics2d-uieffect-filter-i.md) | 返回挂载了半径线性渐变模糊效果的Filter。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |

<!--Del-->
**示例**

```TypeScript
import { uiEffect } from '@kit.ArkGraphics2D';

@Entry
@Component
struct RadiusGradientBlurExample {
  @State blurRadiusExample: number = 64;
  @State linearGradientBlurOptionsExample: LinearGradientBlurOptions =
    {fractionStops: [[0.0, 0.0], [1.0, 1.0]], direction: GradientDirection.Bottom};

  build() {
    Column() {
      Image($rawfile('test.png'))
        // 为组件内容添加半径线性渐变模糊效果
        .compositingFilter(uiEffect.createFilter().radiusGradientBlur(this.blurRadiusExample,
          this.linearGradientBlurOptionsExample))
    }
  }
}
```

<!--DelEnd-->

## spinBlur

```TypeScript
spinBlur(center: common2D.Point, angle: number, samples: number): Filter
```

对图像应用旋转模糊效果，在指定中心点周围产生旋转运动拖影。

> **说明：** 
> 
> 建议作为前景滤镜使用。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-Filter-spinBlur(center: common2D.Point, angle: double, samples: int): Filter--><!--Device-Filter-spinBlur(center: common2D.Point, angle: double, samples: int): Filter-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| center | [common2D.Point](arkts-arkgraphics2d-common2d-point-i.md) | 是 | 以归一化坐标指定模糊中心点。[0, 0] 表示左上角，[0.5, 0.5] 表示中心，[1, 1] 表示右下角。 |
| angle | number | 是 | 以弧度指定旋转模糊的角度范围。该值无限制，推荐范围为 [-2π, 2π]。正值表示顺时针旋转，负值表示逆时针旋转。 |
| samples | number | 是 | 指定旋转模糊的采样数量。该值会被截断到 [0, 128] 范围内。值越大效果越平滑，但处理开销也越大；通常 32 即可满足需求。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](arkts-arkgraphics2d-uieffect-filter-i.md) | 返回附加了旋转模糊效果的 Filter。 |

<!--Del-->
**示例**

```TypeScript
import { common2D, uiEffect } from '@kit.ArkGraphics2D';

@Entry
@Component
struct example {
  @State center: common2D.Point = { x: 0.5, y: 0.5 };
  @State angle: number = 1.5; // in radians
  @State samples: number = 32;

  build() {
    RelativeContainer() {
      Stack() {
        Image($r("app.media.startIcon"))
          .width(200)
          .height(200)
          .foregroundFilter(uiEffect.createFilter().spinBlur(
            this.center,
            this.angle,
            this.samples
          ))
      }
    }
  }
}
```

<!--DelEnd-->

## variableRadiusBlur

```TypeScript
variableRadiusBlur(radius: number, radiusMap: Mask): Filter
```

为组件内容提供基于Mask的渐变模糊效果。

**起始版本：** 20

<!--Device-Filter-variableRadiusBlur(radius: double, radiusMap: Mask): Filter--><!--Device-Filter-variableRadiusBlur(radius: double, radiusMap: Mask): Filter-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| radius | number | 是 | 最大模糊半径，单位为px，该值越大越模糊。取值范围为[0, 128]。模糊半径设置为0时不模糊；模糊半径设置小于0的值时，按值为0处理；设置大于128的值时，按值为128处理。 |
| radiusMap | [Mask](arkts-arkgraphics2d-uieffect-mask-c-sys.md) | 是 | 代表模糊程度的Mask对象。Mask的灰度值代表对应位置的模糊程度，灰度值越大越模糊。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](arkts-arkgraphics2d-uieffect-filter-i.md) | 返回当前效果的Filter对象。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |

<!--Del-->
**示例**

```TypeScript
import { uiEffect } from '@kit.ArkGraphics2D';

@Entry
@Component
struct VariableRadiusBlurExample {
  @State blurMask: uiEffect.Mask = uiEffect.Mask.createRippleMask({x: 0.5, y: 0.5}, 0.2, 0.1);

  build() {
    Stack() {
      Image($rawfile('test.png'))
      Row()
        .width('100%')
        .height('100%')
        // 为组件内容提供基于Mask的渐变模糊效果
        .backgroundFilter(uiEffect.createFilter().variableRadiusBlur(64, this.blurMask))
    }
  }
}
```

<!--DelEnd-->

## waterRipple

```TypeScript
waterRipple(progress: number, waveCount: number, x: number, y: number, rippleMode: WaterRippleMode): Filter
```

将水波纹效果添加至组件上。

**起始版本：** 12

<!--Device-Filter-waterRipple(progress: double, waveCount: int, x: double, y: double, rippleMode: WaterRippleMode): Filter--><!--Device-Filter-waterRipple(progress: double, waveCount: int, x: double, y: double, rippleMode: WaterRippleMode): Filter-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| progress | number | 是 | 表示水波纹的进度，取值范围为[0, 1]。水波纹进度越趋向于1，水波纹展示越完全。超出取值范围水波纹不会出现效果。 |
| waveCount | number | 是 | 水波纹波动时波纹的个数，取值范围为[1, 3]。水波纹的个数只能取整数，如果为浮点数或超出取值范围，水波纹不会出现效果。 |
| x | number | 是 | 水波纹中心在屏幕中第一次出现的x轴位置。水波纹对屏幕进行归一化处理，左上角的坐标为（0, 0），右上角坐标为（1, 0）。当x取值为负值时，代表在屏幕左侧。 |
| y | number | 是 | 水波纹中心在屏幕中第一次出现的y轴位置。水波纹对屏幕进行归一化处理，左上角的坐标为（0, 0），左下角坐标为（0, 1）。当y取值为负值时，代表在屏幕上方。 |
| rippleMode | [WaterRippleMode](arkts-arkgraphics2d-uieffect-waterripplemode-e-sys.md) | 是 | 水波纹的场景模式。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](arkts-arkgraphics2d-uieffect-filter-i.md) | 返回挂载了水波纹效果的Filter。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |

<!--Del-->
**示例**

```TypeScript
// 将水波纹效果添加至组件上
let filter = uiEffect.createFilter();
filter.waterRipple(0.5, 2, 0.5, 0.5, uiEffect.WaterRippleMode.SMALL2SMALL);
```

<!--DelEnd-->
