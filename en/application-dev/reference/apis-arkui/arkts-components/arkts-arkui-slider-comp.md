# Slider

The **Slider** component is used to quickly adjust settings, such as the volume and brightness. It supports style customization, direction configuration, interaction modes, and accessibility, which helps resolve UI consistency issues and improve development efficiency, thereby enhancing user experience and reducing development costs.

> **NOTE:** 
> 
> - Since API version 26.0.0, when material parameters are passed to the **Slider** component, the preset visual parameters inside the component are used. The passed material parameters serve only as a switch flag for enabling the system material and do not affect the actual visual effect. They mainly affect the visual attributes of the
> **Slider** component, such as the slider size, slider style, and shadow. When **undefined** is passed, the system
> material does not take effect, and the original slider style is displayed.

## Child Components

Not supported

## Slider

```TypeScript
Slider(options?: SliderOptions)
```

Creates the Slider component.

**Since:** 7

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-SliderInterface-(options?: SliderOptions): SliderAttribute--><!--Device-SliderInterface-(options?: SliderOptions): SliderAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [SliderOptions](arkts-arkui-slider-comp-slideroptions-i.md) | No | Parameters of the slider. If not passed in, the default value of each attribute in **SliderOptions** is used. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [ColorMetricsLinearGradient](arkts-arkui-slider-comp-colormetricslineargradient-c.md) | Sets the linear gradient background color of the track. |
| [SliderAttribute](arkts-arkui-slider-comp-attribute.md#sliderattribute) | All the [universal attributes](arkts-arkui-common-comp.md) except **responseRegion** are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [ColorMetricsStop](arkts-arkui-slider-comp-colormetricsstop-i.md) | Describes the linear gradient color stop type. |
| [SlideRange](arkts-arkui-slider-comp-sliderange-i.md) | Defines the valid sliding range. |
| [SliderBlockStyle](arkts-arkui-slider-comp-sliderblockstyle-i.md) | Describes the style of the slider in the block direction. |
| [SliderConfiguration](arkts-arkui-slider-comp-sliderconfiguration-i.md) | You need a custom class to implement the **ContentModifier** API. It inherits from [CommonConfiguration](arkts-arkui-common-comp-commonconfiguration-i.md). |
| [SliderCustomContentOptions](arkts-arkui-slider-comp-slidercustomcontentoptions-i.md) | Provides accessibility configuration of the slider prefix and suffix. |
| [SliderOptions](arkts-arkui-slider-comp-slideroptions-i.md) | Provides information about the slider. |
| [SliderPrefixOptions](arkts-arkui-slider-comp-sliderprefixoptions-i.md) | Provides accessibility configuration of the slider prefix. |
| [SliderShowStepOptions](arkts-arkui-slider-comp-slidershowstepoptions-i.md) | Provides accessibility text mapping for the slider step markers. |
| [SliderStepItemAccessibility](arkts-arkui-slider-comp-sliderstepitemaccessibility-i.md) | Provides accessibility configuration of the slider step markers. |
| [SliderSuffixOptions](arkts-arkui-slider-comp-slidersuffixoptions-i.md) | Provides accessibility configuration of the slider suffix. |

### Types

| Name | Description |
| --- | --- |
| [SliderTriggerChangeCallback](arkts-arkui-slider-comp-slidertriggerchangecallback-t.md) | Defines the callback type used in **SliderConfiguration**. |

### Enums

| Name | Description |
| --- | --- |
| [SliderBlockType](arkts-arkui-slider-comp-sliderblocktype-e.md) | Enumerates the types of the slider in the block direction. |
| [SliderChangeMode](arkts-arkui-slider-comp-sliderchangemode-e.md) | Enumerates the slider states, including pressed, dragged, released, and moved when the slider is tapped. |
| [SliderInteraction](arkts-arkui-slider-comp-sliderinteraction-e.md) | Interaction mode between the user and the slider. |
| [SliderStyle](arkts-arkui-slider-comp-sliderstyle-e.md) | Enumerates the display styles of the slider thumb relative to the track. For details, see [How Are the Slider Thumb and Track of the Slider Component Aligned?](../../../ui/arkts-select-component-faq.md#how-are-the-slider-thumb-and-track-of-the-slider-component-aligned). |
