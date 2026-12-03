# RelativeContainer

Defines a relative layout component used for element alignment in complex scenarios. By setting the alignment rules of child components, it aligns child components relative to the container or other child components. It is suitable for complex UIs that require flexible layout and fewer nesting levels.

Child components can define their alignment rules within the container using [alignRules](arkts-arkui-common-comp-commonmethod-c.md#alignrules-1).

> **NOTE:** 
> 
> * In the **RelativeContainer** component, when [width](arkts-arkui-common-comp-commonmethod-c.md#width-1) and [height](arkts-arkui-common-comp-commonmethod-c.md#height-1) are not set, the layout behavior of the corresponding attributes is the same as when they are set to 100%.
> 
> * Since API version 11, in the **RelativeContainer** component, setting [width](arkts-arkui-common-comp-commonmethod-c.md#width-1) and [height](arkts-arkui-common-comp-commonmethod-c.md#height-1) to "auto"means adapting to child components. When width is set to "auto", if a child component uses the container as an anchor in the horizontal direction, "auto" does not take effect (that is, it is treated as if width is not set).The same applies to the vertical direction.
> 
> * Since API version 20, in the **RelativeContainer** component, setting [width](arkts-arkui-common-comp-commonmethod-c.md#width-2) and [height](arkts-arkui-common-comp-commonmethod-c.md#height-2) to **LayoutPolicy.wrapContent** means adapting to child components while being constrained by the ancestor node size, and setting them to
> **LayoutPolicy.fixAtIdealSize** means adapting to child components without being constrained by the ancestor node
> size. When **width** is set to **wrapContent** or **fixAtIdealSize**, if a child component directly or indirectly
> uses the container as an anchor in the horizontal direction, the container size in that direction does not adapt to
> that component. The same applies to the vertical direction.
> 
> * The [margin](arkts-arkui-common-comp-commonmethod-c.md#margin) of a child component in **RelativeContainer** differs from the universal margin attribute. It refers to the distance from the child component to the anchor in that direction. For example,when **alignRules** sets a left anchor, **margin.left** indicates the distance from the child component to the left anchor. If **alignRules** does not set an anchor in a certain boundary direction (for example, neither **left** nor
> **right** anchor is set), the **margin** in that direction does not take effect.

## Child Components

Multiple child components are supported.

## RelativeContainer

```TypeScript
RelativeContainer()
```

The **RelativeContainer** component is a container component used for relative layout of elements in complex scenarios.

**Since:** 9

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-RelativeContainerInterface-(): RelativeContainerAttribute--><!--Device-RelativeContainerInterface-(): RelativeContainerAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## Summary

### Classes

| Name | Description |
| --- | --- |
| [RelativeContainerAttribute](arkts-arkui-relativecontainer-comp-attribute.md#relativecontainerattribute) | The [universal attributes](arkts-arkui-common-comp-commonmethod-c.md) are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [BarrierStyle](arkts-arkui-relativecontainer-comp-barrierstyle-i.md) | Defines the style of a barrier, which is used to define the ID, direction, and dependent components of a barrier. Child components can reference the barrier by its ID as an anchor for alignment and positioning. |
| [GuideLinePosition](arkts-arkui-relativecontainer-comp-guidelineposition-i.md) | Defines the position of a guideline. |
| [GuideLineStyle](arkts-arkui-relativecontainer-comp-guidelinestyle-i.md) | Defines the style of a guideline, which used to define the ID, direction, and position of a guideline, helping child components to be positioned and aligned in the **RelativeContainer**. |
| [LocalizedBarrierStyle](arkts-arkui-relativecontainer-comp-localizedbarrierstyle-i.md) | Defines the style of a localized barrier, which is used to define the ID, direction, and dependent components of a barrier that supports mirror mode. Child components can reference the barrier by its ID as an anchor for alignment and positioning. |

### Enums

| Name | Description |
| --- | --- |
| [BarrierDirection](arkts-arkui-relativecontainer-comp-barrierdirection-e.md) | Defines the direction of a barrier. |
| [LocalizedBarrierDirection](arkts-arkui-relativecontainer-comp-localizedbarrierdirection-e.md) | Enumerates the directions of barriers with mirror mode support. |
