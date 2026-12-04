# IridescenceParam（系统接口）

```TypeScript
interface IridescenceParam
```

光谱相关的参数。

**起始版本：** 26.1.0

<!--Device-effectKit-interface IridescenceParam--><!--Device-effectKit-interface IridescenceParam-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { effectKit } from '@kit.ArkGraphics2D';
```

## direction

```TypeScript
direction: common2D.Point
```

光谱流动方向，与光谱条纹垂直。坐标原点为图像左上角，x轴向右为正，y轴向下为正。取值为(0, 0)时，光谱条纹沿竖直方向排列。

**类型：** [common2D.Point](arkts-arkgraphics2d-common2d-point-i.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-IridescenceParam-direction: common2D.Point--><!--Device-IridescenceParam-direction: common2D.Point-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**系统接口：** 此接口为系统接口。

## frequency

```TypeScript
frequency: number
```

光谱条纹的空间频率，即沿direction方向每10px内的光谱周期数。一个光谱周期指沿direction方向完成一次完整光谱颜色变化的空间长度：周期内颜色连续变化，经过一个周期后回到相同颜色。周期宽度为10.0/frequency px。例如，取值为1.0表示每10px一个周期（周期宽度为10px），取值为0.5表示每20px一个周期。值越大，周期数越多、条纹越密集。取值范围为[0.0, +∞)，负值按0.0处理。取值为0时，不生成光谱条纹。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-IridescenceParam-frequency: double--><!--Device-IridescenceParam-frequency: double-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**系统接口：** 此接口为系统接口。

## progress

```TypeScript
progress: number
```

光谱的流动进度，取值范围为[0.0, 1.0]，超出取值范围时按边界值截断。随着值增大，颜色沿direction指定的方向移动；从0.0增大至1.0时，恰好移动一个周期。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-IridescenceParam-progress: double--><!--Device-IridescenceParam-progress: double-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**系统接口：** 此接口为系统接口。
