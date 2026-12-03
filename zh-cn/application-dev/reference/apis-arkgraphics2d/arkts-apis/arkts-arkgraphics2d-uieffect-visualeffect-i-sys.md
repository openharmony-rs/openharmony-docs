# VisualEffect（系统接口）

```TypeScript
interface VisualEffect
```

VisualEffect效果类，用于将背景颜色混合、边框光照、颜色渐变等效果添加到组件上。在调用VisualEffect的方法前，需要先通过[createEffect](arkts-arkgraphics2d-uieffect-createeffect-f.md)创建一个VisualEffect实例。

**起始版本：** 12

<!--Device-uiEffect-interface VisualEffect--><!--Device-uiEffect-interface VisualEffect-End-->

**系统能力：** SystemCapability.Graphics.Drawing

## 导入模块

```TypeScript
import { uiEffect } from '@kit.ArkGraphics2D';
```

## backgroundColorBlender

```TypeScript
backgroundColorBlender(blender: BrightnessBlender): VisualEffect
```

用于改变组件背景颜色的blender，目前仅支持提亮混合器。

**起始版本：** 12

**卡片能力：** 从API版本22开始，该接口支持在ArkTS卡片中使用。

<!--Device-VisualEffect-backgroundColorBlender(blender: BrightnessBlender): VisualEffect--><!--Device-VisualEffect-backgroundColorBlender(blender: BrightnessBlender): VisualEffect-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| blender | [BrightnessBlender](arkts-arkgraphics2d-uieffect-brightnessblender-i-sys.md) | 是 | 用于混合背景颜色的blender。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [VisualEffect](arkts-arkgraphics2d-uieffect-visualeffect-i-sys.md) | 返回添加了背景颜色更改效果的VisualEffect。 |

<!--Del-->
**示例**

```TypeScript
import { uiEffect } from '@kit.ArkGraphics2D';
let blender: uiEffect.BrightnessBlender =
  uiEffect.createBrightnessBlender({cubicRate:1.0, quadraticRate:1.0, linearRate:1.0, degree:1.0, saturation:1.0,
    positiveCoefficient:[2.3, 4.5, 2.0], negativeCoefficient:[0.5, 2.0, 0.5], fraction:0.0});
let visualEffect = uiEffect.createEffect();
// 将混合器添加至组件上以改变组件背景颜色
visualEffect.backgroundColorBlender(blender);
```

<!--DelEnd-->

## borderLight

```TypeScript
borderLight(lightPosition: common2D.Point3d, lightColor: common2D.Color, lightIntensity: number,
      borderWidth: number): VisualEffect
```

为圆角矩形组件边框添加3D光照效果。

**起始版本：** 20

<!--Device-VisualEffect-borderLight(lightPosition: common2D.Point3d, lightColor: common2D.Color, lightIntensity: double,      borderWidth: double): VisualEffect--><!--Device-VisualEffect-borderLight(lightPosition: common2D.Point3d, lightColor: common2D.Color, lightIntensity: double,      borderWidth: double): VisualEffect-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| lightPosition | [common2D.Point3d](arkts-arkgraphics2d-common2d-point3d-i.md) | 是 | 光源在组件空间的3D位置，[-1, -1, 0]为组件左上角，[1, 1, 0]为组件的右下角，z轴分量越大，光源离组件平面越远，可照射区域越大。x轴分量取值范围为[-10, 10]，y轴分量取值范围为[-10, 10]，z轴分量取值范围为[0, 10]，超出范围会自动截断。 |
| lightColor | [common2D.Color](arkts-arkgraphics2d-common2d-color-i.md) | 是 | 光源颜色，各元素取值范围为[0, 1]，超出范围会自动截断。 |
| lightIntensity | number | 是 | 光源强度，取值范围为[0, 1]，数值越大光源亮度越大，超出范围会自动截断。 |
| borderWidth | number | 是 | 组件边框的受光宽度，取值范围为[0.0, 30.0]，超出范围会自动截断。设置为0.0时，组件边框无光照效果，数值越大，光可照亮的区域越宽。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [VisualEffect](arkts-arkgraphics2d-uieffect-visualeffect-i-sys.md) | 返回了具有边框光照效果的VisualEffect。 |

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
  @State borderLightPosition: common2D.Point3d = {
    x: 0, y: 0, z: 2
  };
  @State borderLightColor: common2D.Color = {
    red: 1, green: 1, blue: 1, alpha: 1
  };
  @State lightIntensity: number = 1;
  @State borderWidth_: number = 20;

  build() {
    Column() {
      Stack() {
        Image($r('app.media.man'))
          .width('646px')
          .height('900px')
          .borderRadius(10)
        Column()
          .width('646px')
          .height('900px')
          .borderRadius(10)
          // 为圆角矩形组件边框添加3D光照效果
          .visualEffect(uiEffect.createEffect().borderLight(this.borderLightPosition, this.borderLightColor, this.lightIntensity,
            this.borderWidth_))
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

## colorGradient

```TypeScript
colorGradient(colors: Array<Color>, positions: Array<common2D.Point>, strengths: Array<number>,
      alphaMask?: Mask): VisualEffect
```

此方法为组件添加颜色渐变效果。

**起始版本：** 20

<!--Device-VisualEffect-colorGradient(colors: Array<Color>, positions: Array<common2D.Point>, strengths: Array<double>,      alphaMask?: Mask): VisualEffect--><!--Device-VisualEffect-colorGradient(colors: Array<Color>, positions: Array<common2D.Point>, strengths: Array<double>,      alphaMask?: Mask): VisualEffect-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| colors | Array&lt;Color&gt; | 是 | 颜色数组，用于实现多颜色渐变。数组长度范围0到12，每个颜色值取值范围需大于等于0。数组长度为0或大于12，或colors、positions和strengths的数组长度不一致，则无颜色渐变效果。 |
| positions | Array&lt;[common2D.Point](arkts-arkgraphics2d-common2d-point-i.md)&gt; | 是 | 位置数组，颜色对应的位置。数组长度范围为0到12。数组长度为0或大于12，或colors、positions和strengths的数组长度不一致，则无颜色渐变效果。 |
| strengths | Array&lt;number&gt; | 是 | 强度数组，表示颜色对应的强度。数组长度范围为0到12，每一个强度值需大于等于0。数组长度为0或大于12，或colors、positions和strengths的数组长度不一致时，则无颜色渐变效果。 |
| alphaMask | [Mask](arkts-arkgraphics2d-uieffect-mask-c-sys.md) | 否 | 遮罩alpha，颜色对应的alpha遮罩。可通过Mask类的创建方法（如createRippleMask、createRadialGradientMask等）创建Mask实例。当需要控制颜色渐变效果的透明度分布（如局部透明或动态透明效果）时传入此参数。不设置时，颜色渐变效果的透明度完全由colors参数决定。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [VisualEffect](arkts-arkgraphics2d-uieffect-visualeffect-i-sys.md) | 返回具有颜色渐变效果的VisualEffect。 |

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
  build() {
    Stack() {
      Stack() {}
      // 此方法为组件添加颜色渐变效果
      .visualEffect(uiEffect.createEffect()
        .colorGradient(
          [
            {red: 1.0, green: 0.0, blue: 0.0, alpha: 1.0},
            {red: 0.0, green: 1.0, blue: 0.0, alpha: 1.0},
            {red: 0.0, green: 0.0, blue: 1.0, alpha: 1.0},
            {red: 1.0, green: 1.0, blue: 1.0, alpha: 1.0},
          ],
          [
            {x: 0.1, y: 0.1},
            {x: 0.1, y: 0.9},
            {x: 0.9, y: 0.1},
            {x: 0.9, y: 0.9},
          ],
          [12.4, 7.8, 7.8, 10.0],
          uiEffect.Mask.createRippleMask({x: 0.5, y: 0.5}, 0.2, 0.1)
        )
      )
      .width('1024px')
      .height('1024px')
    }
    .width('100%')
    .height('100%')
  }
}
```

<!--DelEnd-->

## distortionCollapse

```TypeScript
distortionCollapse(distortionParam: DistortionParam): VisualEffect
```

为组件添加非线性形变效果。典型应用场景包括页面坍塌动画、窗口关闭特效、卡片翻转动画、场景过渡效果等。

1. 该视效支持控件范围外的绘制，但仍会受到父控件Clip的影响。
2. 因包含前景Filter，未与EffectComponent组合使用时不兼容组件自身及子组件的部分视效（如BrightnessBlender或systemMaterial）。
3. 支持对系统材质进行扭曲，但是与EffectComponent组合使用时，会导致系统材质的背景扭曲。
4. 调用distortionCollapse时，会创建与形变后区域等大的离屏画布，再将当前组件（含子组件）
的内容绘制到离屏画布上，再对画布上的已有内容进行形变绘制。
5. 使用该实现方式时，如果不与EffectComponent组合使用，将导致systemMaterial、
backgroundEffect、brightness、blur等需要截屏的接口无法截取到正确的画面。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-VisualEffect-distortionCollapse(distortionParam: DistortionParam): VisualEffect--><!--Device-VisualEffect-distortionCollapse(distortionParam: DistortionParam): VisualEffect-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| distortionParam | [DistortionParam](../../apis-arkui/arkts-components/arkts-arkui-distortioncomponent-comp-distortionparam-i-sys.md) | 是 | 非线性形变效果的参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [VisualEffect](arkts-arkgraphics2d-uieffect-visualeffect-i-sys.md) | 返回添加了非线性形变效果的VisualEffect。 |

<!--Del-->
**示例**

```TypeScript
import { uiEffect } from '@kit.ArkGraphics2D';

@Entry
@Component
struct Index {
  private distortionParam: DistortionParam = {
    topLeft: {x: 0.09, y: 0.007},
    topRight: {x: 0.91, y: 0.007},
    bottomRight: {x: 1.09, y: 0.702},
    bottomLeft: {x: -0.09, y: 0.702},
    barrelDistortion: {x: 0.551, y: 0.551, z: 0.092, w: 0.092},
  }

  build() {
    Column() {
      Image($r('app.media.man')).width('80%').height('80%')
        .visualEffect(uiEffect.createEffect().distortionCollapse(this.distortionParam))
    }
    .justifyContent(FlexAlign.Center)
    .height('100%')
    .width('100%')
  }
}
```

<!--DelEnd-->

## glassMarbleEffect

```TypeScript
glassMarbleEffect(material: GlassMarbleMaterialParam, marbleShell: GlassMarbleSphereParam | Mask,
      content?: GlassMarbleContentParam): VisualEffect
```

为组件添加玻璃弹珠效果。玻璃弹珠效果将玻璃弹珠与材质参数以及可选的内容层进行合成，产生具有折射、色散、光晕、阴影和发光的真实玻璃质感视觉效果。

> **说明：** 
> 
> 作用于组件的背景层。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-VisualEffect-glassMarbleEffect(material: GlassMarbleMaterialParam, marbleShell: GlassMarbleSphereParam | Mask,      content?: GlassMarbleContentParam): VisualEffect--><!--Device-VisualEffect-glassMarbleEffect(material: GlassMarbleMaterialParam, marbleShell: GlassMarbleSphereParam | Mask,      content?: GlassMarbleContentParam): VisualEffect-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| material | [GlassMarbleMaterialParam](arkts-arkgraphics2d-uieffect-glassmarblematerialparam-i-sys.md) | 是 | 材质参数，控制背景色、透明度、反射贴图、阴影、焦散和形状缩放。 |
| marbleShell | [GlassMarbleSphereParam](arkts-arkgraphics2d-uieffect-glassmarblesphereparam-i-sys.md) &#124; [Mask](arkts-arkgraphics2d-uieffect-mask-c-sys.md) | 是 | 必选的形状参数；可以是球体几何参数（圆心和半径），也可以是预置的资源图遮罩。 |
| content | [GlassMarbleContentParam](arkts-arkgraphics2d-uieffect-glassmarblecontentparam-i-sys.md) | 否 | 可选的内容参数，包括内容遮罩、混合内容的着色颜色、缩放、饱和度和色散。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [VisualEffect](arkts-arkgraphics2d-uieffect-visualeffect-i-sys.md) | 返回附加了玻璃弹珠效果的VisualEffect。 |

<!--Del-->
**示例**

```TypeScript
import { image } from '@kit.ImageKit';
import { uiEffect } from '@kit.ArkGraphics2D';
import { common } from '@kit.AbilityKit';

@Entry
@Component
struct GlassMarbleEffectExample {
  @State reflectionMap: image.PixelMap | null = null;
  @State contentMask: image.PixelMap | null = null;

  aboutToAppear(): void {
    let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
    context.resourceManager.getMediaContent($r('app.media.reflection').id).then((val: Uint8Array) => {
      let buffer: ArrayBuffer = val.buffer.slice(0, val.buffer.byteLength);
      let imageSource: image.ImageSource = image.createImageSource(buffer);
      imageSource.createPixelMap().then((pixelMap: image.PixelMap) => {
        this.reflectionMap = pixelMap;
      });
    });
    context.resourceManager.getMediaContent($r('app.media.content_mask').id).then((val: Uint8Array) => {
      let buffer: ArrayBuffer = val.buffer.slice(0, val.buffer.byteLength);
      let imageSource: image.ImageSource = image.createImageSource(buffer);
      imageSource.createPixelMap().then((pixelMap: image.PixelMap) => {
        this.contentMask = pixelMap;
      });
    });
  }

  build() {
    Column() {
      Image($r('app.media.bg'))
        .width('100%')
        .height('100%')
        // 为组件添加玻璃弹珠效果。
        .visualEffect(uiEffect.createEffect().glassMarbleEffect(
          {
            averageBgColor: { red: 0.5, green: 0.5, blue: 0.5, alpha: 1.0 },
            opacity: 0.8,
            shadowOffset: 0.1,
            shadowRadius: 0.5,
            shadowEdgeSoftness: 0.5,
            shadowOpacity: 0.5,
            causticOffset: 0.0,
            causticRadius: 0.5,
            causticEdgeSoftness: 0.5,
            causticOpacity: 0.5,
            shapeScale: 0.9,
            reflectionMap: this.reflectionMap!
          },
          { center: [0.5, 0.5], radius: 0.5 },
          {
            contentMask: uiEffect.Mask.createPixelMapMask(this.contentMask!),
            contentTintColor: { red: 1.0, green: 1.0, blue: 1.0, alpha: 0.5 },
            contentScale: 0.8,
            contentSaturation: 0.8,
            contentDispersion: 0.2
          }
        ))
    }
    .width('100%')
    .height('100%')
  }
}
```

<!--DelEnd-->

## iridescence

```TypeScript
iridescence(picture: image.PixelMap, iridescenceParam: IridescenceParam, outlineWidth?: number,
      shadowOptions?: ShadowOptions): VisualEffect
```

为组件内容添加镭射效果。该效果根据光谱参数在组件内容上生成光谱条纹，支持调整描边宽度、光谱条纹密度、光谱方向、流动进度以及阴影配置。

> **说明：** 
> 
> 作用于组件的背景层。
> 
> 输入内容应为仅包含单个主体、轮廓清晰的抠图图像，主体部分完全不透明，背景区域完全透明，
> 不符合该标准的输入内容可能产生异常效果。
> 
> 输入PixelMap的像素格式应为RGBA_8888、BGRA_8888、RGBA_F16或RGBA_1010102，
> 不符合该标准的像素格式会导致输出异常。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-VisualEffect-iridescence(picture: image.PixelMap, iridescenceParam: IridescenceParam, outlineWidth?: double,      shadowOptions?: ShadowOptions): VisualEffect--><!--Device-VisualEffect-iridescence(picture: image.PixelMap, iridescenceParam: IridescenceParam, outlineWidth?: double,      shadowOptions?: ShadowOptions): VisualEffect-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| picture | [image.PixelMap](../../apis-image-kit/arkts-apis/arkts-image-image-pixelmap-i.md) | 是 | 用于确定效果施加范围的图片，图片中主体区域不透明，其余区域透明。 |
| iridescenceParam | [IridescenceParam](arkts-arkgraphics2d-uieffect-iridescenceparam-i-sys.md) | 是 | 光谱相关的参数，用于设置光谱条纹密度、光谱方向和进度。 |
| outlineWidth | number | 否 | 可选参数，描边宽度，单位为px。主体向外扩展出宽度为outlineWidth的白色边缘，超过作用图像范围自动截断。取值范围为[0.0, +∞)，默认值为0.0。 @param { ShadowOptions } [shadowOptions] - 可选参数，阴影配置参数，不传时使用默认阴影配置。 @returns { VisualEffect } - 返回挂载了镭射效果的VisualEffect。 @syscap SystemCapability.Graphics.Drawing @systemapi @stagemodelonly @since 26.1.0 dynamic&static |
| shadowOptions | [ShadowOptions](arkts-arkgraphics2d-uieffect-shadowoptions-i-sys.md) | 否 |  |

## liquidMaterial

```TypeScript
liquidMaterial(param : LiquidMaterialEffectParam, useEffectMask: Mask, distortMask?: Mask,
      brightnessParam?: BrightnessParam): VisualEffect
```

此方法为组件添加材质效果。材质效果通过模拟物理材质的光学特性（折射、反射）和动态扰动效果，实现玻璃、金属等材质的视觉呈现。可用于模拟玻璃质感UI、流体材质动画、磨砂玻璃效果等场景。

**起始版本：** 22

<!--Device-VisualEffect-liquidMaterial(param : LiquidMaterialEffectParam, useEffectMask: Mask, distortMask?: Mask,      brightnessParam?: BrightnessParam): VisualEffect--><!--Device-VisualEffect-liquidMaterial(param : LiquidMaterialEffectParam, useEffectMask: Mask, distortMask?: Mask,      brightnessParam?: BrightnessParam): VisualEffect-End-->

**系统能力：** SystemCapability.Graphics.Drawing

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| param | [LiquidMaterialEffectParam](arkts-arkgraphics2d-uieffect-liquidmaterialeffectparam-i-sys.md) | 是 | 材质所需相关变量，用于控制材质显示，包含材质开关、折射系数、反射系数和扰动系数。 |
| useEffectMask | [Mask](arkts-arkgraphics2d-uieffect-mask-c-sys.md) | 是 | 声明是否使用模糊缓存。使用createUseEffectMask(true)创建的Mask实例使用模糊缓存，适用于需要复用模糊结果的场景以提升性能；使用createUseEffectMask(false)创建的Mask实例不使用模糊缓存，适用于模糊效果频繁变化的场景。 |
| distortMask | [Mask](arkts-arkgraphics2d-uieffect-mask-c-sys.md) | 否 | 材质扰动效果需要的扰动纹理，由pixelMap创建的Mask实例的图片纹理决定扰动效果的图案和方向。可通过createPixelMapMask方法创建Mask实例。当材质的扰动系数（distortFactor）不为0时，需要设置此参数否则无扰动效果；当材质的扰动系数为0或此参数不设置时，无扰动效果。默认不设置。 |
| brightnessParam | [BrightnessParam](arkts-arkgraphics2d-uieffect-brightnessparam-i-sys.md) | 否 | 为材质增加提亮效果。当需要增强材质的视觉亮度（如高亮显示、发光效果）时传入此参数。不设置时默认不添加提亮效果，材质保持原始亮度。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [VisualEffect](arkts-arkgraphics2d-uieffect-visualeffect-i-sys.md) | 返回具有材质效果的VisualEffect。 |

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
struct Index {
  @State distortProgress: number = 0.;
  @State rippleProgress: number = 0.;
  @State distortFactor: number = 0.;
  @State materialFactor: number = 1.;
  @State refractionFactor: number = 1.;
  @State reflectionFactor: number = 1.;
  @State tintColorR: number = 1.;
  @State tintColorG: number = 1.;
  @State tintColorB: number = 1.;
  @State tintColorA: number = 1.;

  private getMaterialVisualEffect(): uiEffect.VisualEffect {
    let effect: uiEffect.VisualEffect = uiEffect.createEffect();
    effect.liquidMaterial({
      enable: true,
      distortProgress: this.distortProgress,
      rippleProgress: this.rippleProgress,
      distortFactor: this.distortFactor,
      materialFactor: this.materialFactor,
      refractionFactor: this.refractionFactor,
      reflectionFactor: this.reflectionFactor,
      tintColor: [this.tintColorR, this.tintColorG, this.tintColorB, this.tintColorA],
      ripplePosition: undefined,
    },
      uiEffect.Mask.createUseEffectMask(true),
      );
    return effect;
  }

  build() {
    Stack() {
      EffectComponent() {
        Column()
          .position({ x: 200 + 'px', y: 200 + 'px' })
          .height(553 + 'px')
          .width(553 + 'px')
          .borderRadius(12)
          .visualEffect(this.getMaterialVisualEffect())
      }
      .backgroundEffect({
        radius: 15,
      }, { disableSystemAdaptation: true })
      .width('100%').height('100%').align(Alignment.Center)
    }
    .backgroundImage($r('app.media.bg6'), ImageRepeat.NoRepeat)
    .width('100%').height('100%').align(Alignment.Center)
  }
}
```

<!--DelEnd-->
