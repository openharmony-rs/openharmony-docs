# SpotLight

```TypeScript
export interface SpotLight extends Light
```

聚光灯类型，继承自[Light](arkts-arkgraphics3d-scenenodes-light-i.md)。

聚光灯会朝某个方向发出锥形光，强度随着圆锥角度的衰减由innerAngle和outerAngle两个参数定义。另外与点光源类似，强度也会随着距离光源位置的增加而衰减。

**继承/实现关系：** SpotLight extends [Light](arkts-arkgraphics3d-scenenodes-light-i.md)

**起始版本：** 12

<!--Device-unnamed-export interface SpotLight extends Light--><!--Device-unnamed-export interface SpotLight extends Light-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

## innerAngle

```TypeScript
innerAngle?: number
```

从聚光灯中心到开始衰减的角度，对应圆锥的半顶角，在这个圆锥体内光强不随角度衰减。单位为弧度（rad），默认值为0。有效取值范围为[0, outerAngle]。当设置值小于0时，生效值为0；当设置值大于outerAngle时，生效值为outerAngle。

**类型：** number

**默认值：** 0

**起始版本：** 23

<!--Device-SpotLight-innerAngle?: double--><!--Device-SpotLight-innerAngle?: double-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

## outerAngle

```TypeScript
outerAngle?: number
```

从聚光灯中心到衰减结束的角度，对应圆锥的半顶角，在这个圆锥体外不再有光强度。单位为弧度（rad），默认值为PI/4。有效取值范围为[innerAngle, PI/2]。当设置值大于PI/2时，生效值为PI/2；当设置值小于innerAngle时，生效值为innerAngle。

**类型：** number

**默认值：** PI / 4.0

**起始版本：** 23

<!--Device-SpotLight-outerAngle?: double--><!--Device-SpotLight-outerAngle?: double-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D
