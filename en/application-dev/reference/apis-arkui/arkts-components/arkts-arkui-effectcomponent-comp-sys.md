# EffectComponent (System API)

The **EffectComponent** component defines combined special effects for child components to optimize the special effect drawing performance.

> **NOTE:** 
> 
> - Currently, this component only supports the drawing combination optimization of the background blur effect of child components.
> 
> - When performing drawing combination on the background blur effect of a child component, replace the child component's **backgroundBlurStyle(BlurStyle)** attribute with **useEffect(true)**.

## EffectComponent

```TypeScript
EffectComponent()
```

Creates an **EffectComponent** component.

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

<!--Device-EffectComponentInterface-(): EffectComponentAttribute--><!--Device-EffectComponentInterface-(): EffectComponentAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**System API:** This is a system API.

## EffectComponent

```TypeScript
EffectComponent(options?: EffectComponentOptions)
```

Creates an effect rendering merging component. When no parameter is passed or the parameter is **EffectLayer.NONE**, it is used to merge the rendering of the background blur effect of child components. When an explicit parameter is passed, it indicates that the current rendering layer is placed on a special layer.

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

<!--Device-EffectComponentInterface-(options?: EffectComponentOptions): EffectComponentAttribute--><!--Device-EffectComponentInterface-(options?: EffectComponentOptions): EffectComponentAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [EffectComponentOptions](arkts-arkui-effectcomponent-comp-effectcomponentoptions-i-sys.md) | No | EffectComponent constructor parameter. |

## Summary

<!--Del-->
### Classes(System API)

| Name | Description |
| --- | --- |
| [EffectComponentAttribute](arkts-arkui-effectcomponent-comp-attribute.md#effectcomponentattribute-system-api) | The universal attributes are supported. Currently, this component only works with the **backgroundBlurStyle** attribute. |
<!--DelEnd-->

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [EffectComponentOptions](arkts-arkui-effectcomponent-comp-effectcomponentoptions-i-sys.md) | Sets the construction parameters of the current EffectComponent, including the rendering layer of the EffectComponent. |
<!--DelEnd-->

<!--Del-->
### Enums(System API)

| Name | Description |
| --- | --- |
| [EffectLayer](arkts-arkui-effectcomponent-comp-effectlayer-e-sys.md) | Rendering layer of the EffectComponent. |
<!--DelEnd-->
