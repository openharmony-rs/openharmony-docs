# Enums

<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @piggyguy; @jiyujia926; @hehongyang3-->
<!--Designer: @piggyguy; @s10021109; @hehongyang3-->
<!--Tester: @fredyuan912-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=0a45eb71ca7475bb798ae65d1d730c87ed044673 translatedAt=2026-11-26T12:17:45.767Z pushedAt=2026-11-27T09:24:32.938Z nl=1 -->

This document summarizes the public enums in ArkUI development, for developers to look up the meanings and applicable scenarios of enum values.

>**NOTE**
>
>The initial APIs of this module are supported since API version 7. Newly added APIs will be marked with a superscript to indicate their earliest API version.

## AccessibilityHoverType<sup>12+</sup>

**Atomic service API**: This API can be used in atomic services since API version 12.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name        | Value| Description                                                        |
| ------------ | - | ------------------------------------------------------------ |
| HOVER_ENTER  | 0 | A finger is pressed.        |
| HOVER_MOVE   | 1 | The touch moves.        |
| HOVER_EXIT   | 2 | A finger is lifted.             |
| HOVER_CANCEL | 3 | The current event is interrupted and canceled. |

## Alignment

Defines the alignment mode for child elements in the container drawing area.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name       | Value| Description      |
| ----------- | - | -------- |
| TopStart    | 0 | Top start.  |
| Top         | 1 | Horizontally centered on the top. |
| TopEnd      | 2 | Top end.   |
| Start       | 3 | Vertically centered start.|
| Center      | 4 | Horizontally and vertically centered.|
| End         | 5 | Vertically centered end. |
| BottomStart | 6 | Bottom start.  |
| Bottom      | 7 |Horizontally centered on the bottom. |
| BottomEnd   | 8 | Bottom end.   |

## AnimationPropertyType<sup>20+</sup>

Enumerates animatable property types for component animations.

**Atomic service API**: This API can be used in atomic services since API version 20.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name   |  Value  | Description                  |
| ------  | ---- | -------------------- |
| ROTATION | 0 | Rotation angles for the x, y, and z axes. Parameters: 3. Unit: degrees (°).|
| TRANSLATION | 1 | Translation offsets for the x and y axes. Parameters: 2. Unit: px.|
| SCALE | 2 | Scale factors for the x and y axes. Parameters: 2. Value range: (-∞, +∞).|
| OPACITY | 3 | Opacity value. Parameters: 1. Value range: [0, 1].|

## AnimationStatus

Sets the animation playback status.

**Widget capability**: This API can be used in ArkTS widgets since API version 10.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name     |Value| Description       |
| ------- |-| --------- |
| Initial |0| The animation is in the initial state.  |
| Running |1| The animation is being played.|
| Paused  |2| The animation is paused.|
| Stopped |3| The animation is stopped.|

## AppRotation<sup>12+</sup>

Defines the rotation angle of the application's orientation.

**Atomic service API**: This API can be used in atomic services since API version 12.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name    |Value| Description                           |
| ------ |-----| ----------------------------- |
| ROTATION_0 |0| 0 degrees.|
| ROTATION_90 |1|90 degrees.|
| ROTATION_180 |2| 180 degrees.|
| ROTATION_270 |3| 270 degrees.|

## ArrowPointPosition<sup>11+</sup>

Sets the position of the bubble arrow.

**Atomic service API**: This API can be used in atomic services since API version 12.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name           | Value          | Description                                    |
| ------------- | -------------------------------------- | -------------------------------------- |
| START | 'Start' | On the leftmost side of the parent component in the horizontal layout; on the top of the parent component in the vertical layout.|
| CENTER | 'Center' | In the center of the parent component.|
| END | 'End' | On the rightmost side of the parent component in the horizontal layout; at the bottom of the parent component in the vertical layout.|

## Axis

Defines the axis direction.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name        | Value| Description    |
| ---------- | -- | ------ |
| Vertical   | 0 | Vertical direction.|
| Horizontal | 1 | Horizontal direction.|

## AxisAction<sup>17+</sup>

Enumerates the types of axis actions for axis events.

**Atomic service API**: This API can be used in atomic services since API version 17.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name   | Value  | Description                              |
| ------- | ---- | ---------------------------------- |
| NONE   | 0    | No axis event.|
| BEGIN  | 1    | The axis event begins.|
| UPDATE | 2    | The axis event is in progress.|
| END    | 3    | The axis event ends.|
| CANCEL | 4    | The axis event is canceled.|

## AxisModel<sup>15+</sup>

Enumerates the axis types for focus axis events.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name   | Value  | Description                              |
| ------- | ---- | ---------------------------------- |
| ABS_X  | 0    | Game controller x-axis.<br>**Atomic service API**: This API can be used in atomic services since API version 15.|
| ABS_Y  | 1    | Game controller y-axis.<br>**Atomic service API**: This API can be used in atomic services since API version 15.|
| ABS_Z  | 2    | Game controller z-axis.<br>**Atomic service API**: This API can be used in atomic services since API version 15.|
| ABS_RZ | 3    | Game controller rz-axis.<br>**Atomic service API**: This API can be used in atomic services since API version 15.|
| ABS_GAS | 4    | Game controller GAS-axis.<br>**Atomic service API**: This API can be used in atomic services since API version 15.|
| ABS_BRAKE | 5    | Game controller BRAKE-axis.<br>**Atomic service API**: This API can be used in atomic services since API version 15.|
| ABS_HAT0X | 6    | Game controller HAT0X-axis.<br>**Atomic service API**: This API can be used in atomic services since API version 15.|
| ABS_HAT0Y | 7    | Game controller HAT0Y-axis.<br>**Atomic service API**: This API can be used in atomic services since API version 15.|
| ABS_RX<sup>23+</sup> | 8 | Game controller RX-axis.<br>**Atomic service API**: This API can be used in atomic services since API version 23.|
| ABS_RY<sup>23+</sup> | 9 | Game controller RY-axis.<br>**Atomic service API**: This API can be used in atomic services since API version 23.|
| ABS_THROTTLE<sup>23+</sup> | 10 | Game controller THROTTLE-axis.<br>**Atomic service API**: This API can be used in atomic services since API version 23.|
| ABS_RUDDER<sup>23+</sup> | 11 | Game controller RUDDER-axis.<br>**Atomic service API**: This API can be used in atomic services since API version 23.|
| ABS_WHEEL<sup>23+</sup> | 12 | Game controller WHEEL-axis.<br>**Atomic service API**: This API can be used in atomic services since API version 23.|
| ABS_HAT1X<sup>23+</sup> | 13 | Game controller HAT1X-axis.<br>**Atomic service API**: This API can be used in atomic services since API version 23.|
| ABS_HAT1Y<sup>23+</sup> | 14 | Game controller HAT1Y-axis.<br>**Atomic service API**: This API can be used in atomic services since API version 23.|
| ABS_HAT2X<sup>23+</sup> | 15 | Game controller HAT2X-axis.<br>**Atomic service API**: This API can be used in atomic services since API version 23.|
| ABS_HAT2Y<sup>23+</sup> | 16 | Game controller HAT2Y-axis.<br>**Atomic service API**: This API can be used in atomic services since API version 23.|
| ABS_HAT3X<sup>23+</sup> | 17 | Game controller HAT3X-axis.<br>**Atomic service API**: This API can be used in atomic services since API version 23.|
| ABS_HAT3Y<sup>23+</sup> | 18 | Game controller HAT3Y-axis.<br>**Atomic service API**: This API can be used in atomic services since API version 23.|

## AxisType<sup>22+</sup>

Enumerates the axis types for axis events.

**Atomic service API**: This API can be used in atomic services since API version 22.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name   | Value  | Description                              |
| ------- | ---- | ---------------------------------- |
| VERTICAL_AXIS   | 0    | Vertical scroll axis.|
| HORIZONTAL_AXIS  | 1    | Horizontal scroll axis.|
| PINCH_AXIS | 2    | Pinch axis.|

## RawInputEventType

Enumerates the raw input event types.

**Since**: 26.0.0

**Atomic service API**: This API can be used in atomic services since API version 26.0.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

| Name  | Value | Description      |
| ------ | --- | ---------- |
| TOUCH  | 0   | Touch event.|
| MOUSE  | 1   | Mouse event.|

## BarState

Sets the scroll bar status.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name  | Value| Description                |
| ---- | --- | ------------------ |
| Off  | 0 | Not displayed.              |
| Auto | 1 | Displayed when the screen is touched and hidden after 2s.|
| On   | 2 | Always displayed.             |

## BorderStyle

Sets the border style of an element.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name  | Value| Description                           |
| ------ | --- | ----------------------------- |
| Dotted | 0 | Dotted border. The radius of a dot is half of **borderWidth**.|
| Dashed | 1 | Dashed border.                |
| Solid  | 2 |Solid border.                     |

## ClickEffectLevel<sup>10+</sup>

Sets the click effect level and animation parameters.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name   | Value | Description                            |
| ------ | --- | ----------------------------- |
| LIGHT  | 0 | Small area (light), spring animation, stiffness: 410, damping: 38, initial velocity: 1, default scale 90%. |
| MIDDLE | 1 | Medium area (stable), spring animation, stiffness: 350, damping: 35, initial velocity: 0.5, default scale 95%. |
| HEAVY  | 2 | Large area (heavy), spring animation, stiffness: 240, damping: 28, initial velocity: 0, default scale 95%. |

## Color

Sets the color type.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name                    | Value           | Description                                                        |
| ------------------------ | ------------- | ------------------------------------------------------------ |
| Black                    | 0x000000      | ![black](figures/black.png) |
| Blue                     | 0x0000ff      | ![blue](figures/blue.png) |
| Brown                    | 0xa52a2a      | ![brown](figures/brown.png) |
| Gray                     | 0x808080      | ![gray](figures/gray.png) |
| Grey                     | 0x808080      | ![gray](figures/gray.png) |
| Green                    | 0x008000      | ![green](figures/green.png) |
| Orange                   | 0xffa500      | ![orange](figures/orange.png) |
| Pink                     | 0xffc0cb      | ![pink](figures/pink.png) |
| Red                      | 0xff0000      | ![red](figures/red.png) |
| White                    | 0xffffff      | ![white](figures/white.png) |
| Yellow                   | 0xffff00      | ![yellow](figures/yellow.png) |
| Transparent<sup>9+</sup> | rgba(0,0,0,0) | Transparent                                                      |

## ColorSpace<sup>20+</sup>

Enumerates color space types for specifying color rendering modes.

**Atomic service API**: This API can be used in atomic services since API version 20.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name   |  Value  | Description                  |
| ------  | ---- | -------------------- |
| SRGB | 0 | Standard RGB color space, suitable for most display devices.|
| DISPLAY_P3 | 1 | Display P3 color space with wider gamut, designed for high-end display devices.|

## ColoringStrategy<sup>10+</sup>

Enumerates the coloring strategies.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name    | Value| Description             |
| ------ | --- | --------------- |
| INVERT | invert | The foreground colors are the inverse of the component background colors. This strategy is only applicable when set within the [foregroundColor](ts-universal-attributes-foreground-color.md#foregroundcolor) attribute.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| AVERAGE<sup>11+</sup> | average | The shadow colors of the component are the average color obtained from the component background shadow area. This strategy is only applicable when set within the [shadow](ts-universal-attributes-image-effect.md#shadow) attribute whose input parameter type is ShadowOptions.<br>**Atomic service API**: This API can be used in atomic services since API version 12.|
| PRIMARY<sup>11+</sup> | primary | The shadow colors of the component are the primary color obtained from the component background shadow area. This strategy is only applicable when set within the [shadow](ts-universal-attributes-image-effect.md#shadow) attribute whose input parameter type is ShadowOptions.<br>**Atomic service API**: This API can be used in atomic services since API version 12.|

## CopyOptions<sup>9+</sup>

Sets the copy options.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name         | Value| Description      |
| ----------- | --- | -------- |
| None        | 0 | Copy disabled.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 9.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| InApp       | 1 | Copy and paste within the current application only.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 9.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| LocalDevice | 2 | Copy and paste across all applications on the device.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 9.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| CROSS_DEVICE<sup>(deprecated)</sup> | 3 | Cross-device copy.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 11.<br>Note: This API is supported since API version 11 and deprecated since API version 12.<br>**Model restriction**: This API can be used only in the stage model.|

## CheckBoxShape<sup>11+</sup>

Sets the shape of check boxes.

**Widget capability**: This API can be used in ArkTS widgets since API version 11.

**Atomic service API**: This API can be used in atomic services since API version 12.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name          | Value  | Description    |
| -------------- | ---- | -------- |
| CIRCLE         | 0    | Circle.    |
| ROUNDED_SQUARE | 1    | Rounded square.|

## CrownAction<sup>18+</sup>

Enumerates the crown actions.

**Atomic service API**: This API can be used in atomic services since API version 18.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

|Name               | Value| Description                                  |
|-------------------| -- | ------------------------------------- |
| BEGIN<sup>(deprecated)</sup> | 0 | The crown starts rotating.<br>**Note:** Supported from API version 18 and deprecated from API version 24. |
| UPDATE            | 1  | The crown is rotating.                           |
| END                | 2  | The crown stops rotating.                         |

## CrownSensitivity<sup>18+</sup>

Enumerates the sensitivity levels for crown rotation.

**Atomic service API**: This API can be used in atomic services since API version 18.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name          | Value | Description                                     |
| -------------- | -- | ---------------------------------------- |
| LOW            | 0   | Low sensitivity.                                |
| MEDIUM         | 1   | Medium sensitivity.                                |
| HIGH           | 2   | High sensitivity.                                |

## Curve

Enumerates the interpolation curves. For details about the animation, see <!--RP1-->[Bezier Curve](../../../../design/ux-design/animation-attributes.md)<!--RP1End-->.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name                 | Value| Description                                      |
| ------------------- | ------- | --------------------------------- |
| Linear              | 0 | The animation maintains a constant speed throughout the process.                       |
| Ease                | 1 | The animation starts slowly, accelerates, and then decelerates before ending. The curve is CubicBezier(0.25, 0.1, 0.25, 1.0).|
| EaseIn              | 2 | The animation starts at a low speed and then picks up speed until the end. The cubic-bezier curve (0.42, 0.0, 1.0, 1.0) is used.|
| EaseOut             | 3 | The animation ends at a low speed. The cubic-bezier curve (0.0, 0.0, 0.58, 1.0) is used.|
| EaseInOut           | 4 | The animation starts and ends at a low speed. The cubic-bezier curve (0.42, 0.0, 0.58, 1.0) is used.|
| FastOutSlowIn       | 5 | The animation uses the standard cubic-bezier curve (0.4, 0.0, 0.2, 1.0).  |
| LinearOutSlowIn     | 6 | The animation uses the deceleration cubic-bezier curve (0.0, 0.0, 0.2, 1.0).  |
| FastOutLinearIn     | 7 | The animation uses the acceleration cubic-bezier curve (0.4, 0.0, 1.0, 1.0).  |
| ExtremeDeceleration | 8 | The animation uses the extreme deceleration cubic-bezier curve (0.0, 0.0, 0.0, 1.0).   |
| Sharp               | 9 | The animation uses the sharp cubic-bezier curve (0.33, 0.0, 0.67, 1.0).|
| Rhythm              | 10 | The animation uses the rhythm cubic-bezier curve (0.7, 0.0, 0.2, 1.0).  |
| Smooth              | 11 | The animation uses the smooth cubic-bezier curve (0.4, 0.0, 0.4, 1.0).  |
| Friction            | 12 | The animation uses the friction cubic-bezier curve (0.2, 0.0, 0.2, 1.0).   |

## DialogButtonStyle<sup>10+</sup>

Sets the button style for dialog boxes.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name     | Value  | Description                             |
| --------- | ---- | --------------------------------- |
| DEFAULT   | 0    | Blue text on white background (blue text on black background in dark theme).|
| HIGHLIGHT | 1    | White text on blue background.                       |

## DialogDisplayMode

Enumerates the display modes of the dialog box in the subwindow.

**Since**: 26.0.0

**Atomic service API**: This API can be used in atomic services since API version 26.0.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

| Name        | Value  | Description                |
| ------------ | ---- | -------------------- |
| SCREEN_BASED | 0    | The dialog box is displayed in the center of the screen.|
| WINDOW_BASED | 1    | The dialog box is displayed in the center of the application window.|

## Direction

Defines the horizontal layout direction of elements.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Value  | Description         |
| ---- | ---- | ----------- |
| Ltr  | 0 | Elements are arranged from left to right.  |
| Rtl  | 1 |Elements are arranged from right to left.  |
| Auto | 2 |The default layout direction is used.|

## DividerMode<sup>19+</sup>

Enumerates divider modes.

**Atomic service API**: This API can be used in atomic services since API version 19.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name           | Value| Description                                      |
| ------------------ | - | ---------------------------------------- |
| FLOATING_ABOVE_MENU| 0 | The divider floats above the menu without affecting the layout height. This is the default mode.     |
| EMBEDDED_IN_MENU   | 1 | The divider is embedded in the menu and affects the layout height.   |

## Edge

Controls the alignment position of the scrollable component in the layout.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name                            | Value| Description                                                        |
| -------------------------------- | --- | ------------------------------------------------------------ |
| Top                              | 0 | Top edge in the vertical direction.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| Center<sup>(deprecated) </sup>   | 1 | Center position in the vertical direction.<br> This API is deprecated since API version 9.           |
| Bottom                           | 2 | Bottom edge in the vertical direction.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| Baseline<sup>(deprecated) </sup> | 3 | Text baseline position in the cross axis direction.<br> This API is deprecated since API version 9.     |
| Start                            | 4 | Start position in the horizontal direction.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| Middle<sup>(deprecated) </sup>   | 5 | Center position in the horizontal direction.<br> This API is deprecated since API version 9.           |
| End                              | 6 | End position in the horizontal direction.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|

## EdgeEffect

Defines the sliding effect of the scrollable container.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name    | Value| Description                                      |
| ------ | --- | ---------------------------------------- |
| Spring | 0 | Spring effect. When at one of the edges, the component can move beyond the bounds based on initial velocity or through touches, and produces a bounce effect when the user releases their finger.<br>In API version 22 and earlier versions, the spring effect of the scrollable component does not take effect when the scrollbar is dragged.<br>In API version 23 and later versions, the spring effect of the scrollable component takes effect when the scrollbar is dragged by fingers, but does not take effect when the scrollbar is dragged by a mouse.|
| Fade   | 1 | Fade effect. When at one of the edges, the component produces a fade effect.                    |
| None   | 2 | No effect when the component is at one of the edges.                              |

## EllipsisMode<sup>11+</sup>

Sets the position of ellipsis.

**Widget capability:** This API can be used in ArkTS widgets since API version 26.1.0.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Value| Description                                  |
| ----- | --- | -------------------------------------- |
| START  | 0 | An ellipsis is used at the start of the line of text. This applies to single-line text scenarios.<br>**Atomic service API**: This API can be used in atomic services since API version 12.|
| CENTER | 1 | An ellipsis is used at the center of the line of text. This applies to single-line text scenarios.<br>**Atomic service API**: This API can be used in atomic services since API version 12.|
| END | 2 | An ellipsis is used at the end of the line of text. This applies to single-line and multi-line text scenarios.<br>**Atomic service API**: This API can be used in atomic services since API version 12.|
| MULTILINE_START<sup>24+</sup> | 3 | An ellipsis is used at the start of the line of text. This applies to single-line and multi-line text scenarios.<br>**Atomic service API**: This API can be used in atomic services since API version 24.|
| MULTILINE_CENTER<sup>24+</sup> | 4 | An ellipsis is used at the center of the line of text. This applies to single-line and multi-line text scenarios.<br>**Atomic service API**: This API can be used in atomic services since API version 24.|

## EmbeddedType<sup>12+</sup>
Enumerates the types of the providers that can be started by the **EmbeddedComponent**.

**Atomic service API**: This API can be used in atomic services since API version 12.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name                 | Value| Description                                               |
| --------------------- | - | ---------------------------------------------------- |
| EMBEDDED_UI_EXTENSION | 0 | EmbeddedUIExtensionAbility.|

## EventQueryType<sup>19+</sup>

Enumerates interaction event types that can be queried.

**Atomic service API**: This API can be used in atomic services since API version 19.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name| Value| Description|
| -------- | -------- | -------- |
| ON_CLICK  | 0 | Click event.|

## FunctionKey<sup>10+</sup>

Enumerates the input method function keys.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name  | Value| Description          |
| ---- | ------------ | ------------ |
| ESC  | 0 | Esc key on the keyboard.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| F1   | 1 | F1 key on the keyboard.<br>**Atomic service API**: This API can be used in atomic services since API version 11. |
| F2   | 2 | F2 key on the keyboard.<br>**Atomic service API**: This API can be used in atomic services since API version 11. |
| F3   | 3 | F3 key on the keyboard.<br>**Atomic service API**: This API can be used in atomic services since API version 11. |
| F4   | 4 | F4 key on the keyboard.<br>**Atomic service API**: This API can be used in atomic services since API version 11. |
| F5   | 5 | F5 key on the keyboard.<br>**Atomic service API**: This API can be used in atomic services since API version 11. |
| F6   | 6 | F6 key on the keyboard.<br>**Atomic service API**: This API can be used in atomic services since API version 11. |
| F7   | 7 | F7 key on the keyboard.<br>**Atomic service API**: This API can be used in atomic services since API version 11. |
| F8   | 8 | F8 key on the keyboard.<br>**Atomic service API**: This API can be used in atomic services since API version 11. |
| F9   | 9 | F9 key on the keyboard.<br>**Atomic service API**: This API can be used in atomic services since API version 11. |
| F10  | 10 | F10 key on the keyboard.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| F11  | 11 | F11 key on the keyboard.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| F12  | 12 | F12 key on the keyboard.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| TAB<sup>12+</sup>  | 13 | Tab key on the keyboard.<br>**Atomic service API**: This API can be used in atomic services since API version 12.|
| DPAD_UP<sup>12+</sup>   | 14 | Up arrow key on the keyboard.<br>**Atomic service API**: This API can be used in atomic services since API version 12.|
| DPAD_DOWN<sup>12+</sup> | 15 | Down arrow key on the keyboard.<br>**Atomic service API**: This API can be used in atomic services since API version 12.|
| DPAD_LEFT<sup>12+</sup> | 16 | Left arrow key on the keyboard.<br>**Atomic service API**: This API can be used in atomic services since API version 12.|
| DPAD_RIGHT<sup>12+</sup> | 17 | Right arrow key on the keyboard.<br>**Atomic service API**: This API can be used in atomic services since API version 12.|
| CAPS_LOCK | 18 | CapsLock key on the keyboard.<br/>**Since:** 26.1.0 <br/>**Atomic service API:** Since API version 26.1.0, this API is supported in atomic services.|
| SCROLL_LOCK | 19 | ScrollLock key on the keyboard.<br/>**Since:** 26.1.0 <br/>**Atomic service API:** Since API version 26.1.0, this API is supported in atomic services.|
| PAUSE_BREAK | 20 | Pause/Break key on the keyboard.<br/>**Since:** 26.1.0 <br/>**Atomic service API:** Since API version 26.1.0, this API is supported in atomic services.|
| NUM_LOCK | 21 | NumLock key on the keyboard.<br/>**Since:** 26.1.0 <br/>**Atomic service API:** Since API version 26.1.0, this API is supported in atomic services.|
| INSERT | 22 | Insert key on the keyboard.<br/>**Since:** 26.1.0 <br/>**Atomic service API:** Since API version 26.1.0, this API is supported in atomic services.|
| DELETE | 23 | Delete key on the keyboard.<br/>**Since:** 26.1.0 <br/>**Atomic service API:** Since API version 26.1.0, this API is supported in atomic services.|
| HOME | 24 | Home key on the keyboard.<br/>**Since:** 26.1.0 <br/>**Atomic service API:** Since API version 26.1.0, this API is supported in atomic services.|
| END | 25 | End key on the keyboard.<br/>**Since:** 26.1.0 <br/>**Atomic service API:** Since API version 26.1.0, this API is supported in atomic services.|
| PAGE_UP | 26 | PageUp key on the keyboard.<br/>**Since:** 26.1.0 <br/>**Atomic service API:** Since API version 26.1.0, this API is supported in atomic services.|
| PAGE_DOWN | 27 | PageDown key on the keyboard.<br/>**Since:** 26.1.0 <br/>**Atomic service API:** Since API version 26.1.0, this API is supported in atomic services.|
| ENTER | 28 | Enter key on the keyboard.<br/>**Since:** 26.1.0 <br/>**Atomic service API:** Since API version 26.1.0, this API is supported in atomic services.|
| BACKSPACE | 29 | Backspace key on the keyboard.<br/>**Since:** 26.1.0 <br/>**Atomic service API:** Since API version 26.1.0, this API is supported in atomic services.|


## FillMode

Sets the status before and after execution of the animation in the current playback direction. The status after execution of the animation is jointly determined by the **fillMode** and **reverse** attributes. For example, if **fillMode** is set to **Forwards**, the target will retain the state defined by the last keyframe encountered during execution. In this case, if **reverse** is set to **false**, the target will retain the state defined by the last keyframe encountered in the forward direction, that is, the last image; if **reverse** is set to **true**, the target will retain the state defined by the last keyframe encountered in the backward direction, that is, the first image.

**Widget capability**: This API can be used in ArkTS widgets since API version 10.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name       |Value| Description                                      |
| --------- |-| ---------------------------------------- |
| None      |0| If the animation is not executed, no style is applied to the target. After the animation is played, the initial default state is restored.    |
| Forwards  |1| The target component retains the state set by the last keyframe encountered during execution of the animation.                  |
| Backwards |2| The animation applies the values defined in the first relevant keyframe once it is applied to the target component, and retains the values during the period set by **delay**. The first relevant keyframe depends on the value of **playMode**. If **playMode** is **Normal** or **Alternate**, the first relevant keyframe is in the **from** state. If **playMode** is **Reverse** or **AlternateReverse**, the first relevant keyframe is in the **to** state.|
| Both      |3| The animation follows the rules for both **Forwards** and **Backwards**, extending the animation attributes in both directions.|

## FlexAlign

Sets the alignment mode of an element on the main axis of the container.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name          | Value| Description                                      |
| ------------ | ------ | ---------------------------------------- |
| Start        | 0 | The child components are aligned with the start edge of the main axis. The first component is aligned with the main-start, and subsequent components are aligned with the previous one.   |
| Center       | 1 | The child components are aligned in the center of the main axis. The space between the first component and the main-start is the same as that between the last component and the main-end.  |
| End          | 2 | The child components are aligned with the end edge of the main axis. The last component is aligned with the main-end, and other components are aligned with the next one.     |
| SpaceBetween | 3 | The child components are evenly distributed along the main axis. The space between any two adjacent components is the same. The first component is aligned with the main-start, the last component is aligned with the main-end, and the remaining components are distributed so that the space between any two adjacent components is the same.|
| SpaceAround  | 4 | The child components are evenly distributed along the main axis. The space between any two adjacent components is the same. The space between the first component and main-start, and that between the last component and main-end are both half the size of the space between two adjacent components.|
| SpaceEvenly  | 5 | The child components are evenly distributed along the main axis. The space between the first component and main-start, the space between the last component and main-end, and the space between any two adjacent components are the same.|

## FlexDirection

Sets the direction in which child components are arranged in the **Flex** component, that is, the direction of the main axis.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name           | Value| Description              |
| ------------- | ------ | ---------------- |
| Row           | 0 | The child components are arranged in the same direction as the main axis runs along the rows. |
| RowReverse    | 1 | The child components are arranged opposite to the **Row** direction. |
| Column        | 2 | The child components are arranged in the same direction as the main axis runs down the columns. |
| ColumnReverse | 3 | The child components are arranged opposite to the **Column** direction.|

## FlexWrap

Sets whether elements are arranged in a single row/column or multiple rows/columns in the **Flex** container.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name         | Value| Description                         |
| ----------- | ------ | --------------------------- |
| NoWrap      | 0 | The child components in the flex container are arranged in a single line. If any of them have minimum size constraints applied, the flex container does not forcibly shrink them when overflow occurs. |
| Wrap        | 1 | The child components in the flex container are arranged in multiple lines, and they may overflow.  |
| WrapReverse | 2 | The child components in the flex container are reversely arranged in multiple lines, and they may overflow.|

## FontStyle

Sets the font style.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name    |Value| Description      |
| ------ |-| -------- |
| Normal |0| Standard font style.|
| Italic |1| Italic font style.|

## FontWeight

Sets the font weight.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name   |   Value  |  Description  |
| ------- | ----- |----------- |
| Lighter | - |100 font weight (thin).|
| Normal  | - |400 font weight (normal).|
| Regular | - |400 font weight (normal), which is the same as the Normal effect.|
| Medium  | - |500 font weight (medium).|
| Bold    | - |700 font weight (bold).  |
| Bolder  | - |900 font weight (extra bold).|

**FontWeight** is one of the types of the input parameter **value** of the [fontWeight](./ts-basic-components-text.md#fontweight) attribute. When **value** is of the **FontWeight**, **number**, or [ResourceStr](./ts-types.md#resourcestr) type, the mapping is as follows:

| FontWeight | number | ResourceStr |
| ---------------- | ------ | ------ |
| Lighter | 100 |'lighter' |
| Normal  | 400 |'normal' |
| Regular | 400 |'regular' |
| Medium  | 500 |'medium' |
| Bold    | 700 |'bold'   |
| Bolder  | 900 |'bolder' |

## FoldStatus<sup>11+</sup>

Sets the folding status of the device.

**Atomic service API**: This API can be used in atomic services since API version 12.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name                     |Value| Description        |
| ----------------------  |----| ---------- |
| FOLD_STATUS_UNKNOWN     |0| The folding status of the device is unknown.|
| FOLD_STATUS_EXPANDED    |1| The device is fully open.  |
| FOLD_STATUS_FOLDED      |2| The device is folded (completely closed).  |
| FOLD_STATUS_HALF_FOLDED |3| The device is half-folded, somewhere between fully open and completely folded.|

## FocusDrawLevel<sup>19+</sup>

Enumerates the drawing levels of the focus box for a node.

**Widget capability**: This API can be used in ArkTS widgets since API version 19.

**Atomic service API**: This API can be used in atomic services since API version 19.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name          | Value | Description                                     |
| -------------- | -- | ---------------------------------------- |
| SELF           | 0   | The focus box is drawn on the node's own layer.                                |
| TOP            | 1   | The focus box is drawn on the topmost layer of the current instance's z-order.                                |

## FocusWrapMode<sup>20+</sup>

Enumerates focus wrapping modes for cross-axis directional navigation.

**Atomic service API**: This API can be used in atomic services since API version 20.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name           | Value  | Description                                                        |
| --------------- | ---- | ------------------------------------------------------------ |
| DEFAULT         | 0    | Cross-axis directional navigation does not wrap focus.                                      |
| WRAP_WITH_ARROW | 1    | Cross-axis directional navigation wraps focus.<br>In irregular grid layouts, when moving focus along the cross axis, the system prioritizes focusable items within the same row.|

## GradientDirection

Sets the direction of the linear gradient.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name          | Value | Description    |
| ----------- | - | ----- |
| Left        | 0 | From right to left. |
| Top         | 1 | From bottom to top. |
| Right       | 2 | From left to right. |
| Bottom      | 3 | From top to bottom. |
| LeftTop     | 4 | From top left to bottom right.   |
| LeftBottom  | 5 | From bottom left to top right.   |
| RightTop    | 6 | From top right to bottom left.   |
| RightBottom | 7 | From bottom right to top left.   |
| None        | 8 | None.    |

## GestureCollectIntervention

Enumerates the intervention types for gesture and event collection, applicable to scenarios where gestures need to be retained or discarded by priority during gesture and event collection.

**Since**: 26.0.0

**Atomic service API**: This API can be used in atomic services since API version 26.0.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

| Name         | Value| Description   |
| ----------- | - | ----- |
| CONTINUE        | 0 | Continues the normal gesture and event collection flow. No intervention is performed.|
| DISCARD_LOWER         | 1 | Discards all low-priority gestures and events to be collected. The gestures of the left sibling node and ancestor nodes (parent nodes and above) are discarded. Only the gestures already collected on the current node and higher-priority nodes are retained.|
| DISCARD_HIGHER       | 2 | Discards all collected high-priority gestures and events. The gestures of the right sibling node and the current node are discarded. Continues processing the collection flow for lower-priority gestures (left sibling and ancestor nodes).|
| DISCARD_SELF      | 3 | Discards the gestures and events of the current node. The gestures and events of the current node are excluded from the gesture tree. The gestures of the sibling nodes (left and right) and the ancestor nodes are still collected.|
| DISCARD_LOWER_PRIORITY_SIBLINGS     | 4 | Discards the gestures and events to be collected from the left sibling node. The gestures and events of the current node and the collected gestures and events of the right sibling node are retained. Continues processing the collection flow for the parent and ancestor nodes.  |

## GestureShortcut

Enumerates the smart gesture response priorities of the component.

**Since**: 26.0.0

**Atomic service API**: This API can be used in atomic services since API version 26.0.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

| Name| Value| Description|
| ---- | -- | ---- |
| PRIMARY | 0 | Smart gesture response priority. This is the only value supported by the current smart gesture response configuration.|

## SmartGestureAction

Enumerates smart gesture action types.

**Since**: 26.0.0

**Atomic service API**: This API can be used in atomic services since API version 26.0.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

| Name| Value| Description|
| ---- | -- | ---- |
| NONE | 0 | No action.|
| PAGE_FORWARD | 1 | Page forward, including downward and rightward swipes.|
| SCROLL_FORWARD | 2 | Scroll forward, including downward and rightward swipes.|
| SELECT | 3 | Select the component.|
| CLICK | 4 | Click the component.|
| BACK_PRESS | 5 | Go back.|

## OperateIntention

Enumerates the original operation intentions of smart gestures.

**Since**: 26.0.0

**Atomic service API**: This API can be used in atomic services since API version 26.0.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

| Name| Value| Description|
| ---- | -- | ---- |
| TAP | 0 | Tap gesture.|
| SLIDE_FORWARD | 1 | Slide gesture.|
| BACK_PRESS | 2 | Wrist flip gesture.|

## HorizontalAlign

Sets the horizontal alignment mode of child components.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name    | Value| Description          |
| ------ | ------ | ------------ |
| Start  | 0 | Aligned with the start edge in the same direction as the language in use.|
| Center | 1 | Aligned with the center. This is the default alignment mode.|
| End    | 2 | Aligned with the end edge in the same direction as the language in use. |

## HoverEffect<sup>8+</sup>

Sets the hover effect of the component.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name       | Value| Description            |
| --------- | --- | -------------- |
| None      | 0 | No effect.        |
| Scale     | 2 | Zoom-in and zoom-out effect.       |
| Highlight | 3 | Background fade-in and fade-out effect.  |
| Auto      | 4 | Default hover effect.|

## HitTestMode<sup>9+</sup>

Sets the response logic and node blocking rules for the hit test.

> **NOTE**
>
> When multiple nodes in a **Stack** component have overlapping touch areas, if the touch point hits a child component of the topmost node, only the topmost node will undergo hit testing by default. In this case, hit test for lower-layer nodes can only be triggered by setting the [hitTestBehavior](./ts-universal-attributes-hit-test-behavior.md#hittestbehavior) of the topmost node to **HitTestMode.Transparent**.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name         | Value| Description                                      |
| ----------- | --- | ---------------------------------------- |
| Default     | 0 | Default hit test mode. The node itself and its child nodes respond to the hit test, but block the hit test of sibling nodes. It does not affect the hit test of ancestor nodes.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 26.0.0.<br>**Atomic service API**: This API can be used in atomic services since API version 11. |
| Block       | 1 | The node itself responds to the hit test and blocks the hit test of child nodes, sibling nodes, and ancestor nodes.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 26.0.0.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| Transparent | 2 | Both the node itself and its child nodes respond to the hit test and do not block the hit test of sibling nodes and ancestor nodes.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 26.0.0.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| None        | 3 | The node itself does not respond to the hit test and does not block the hit test of child nodes, sibling nodes, and ancestor nodes.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 26.0.0.<br>**Atomic service API**: This API can be used in atomic services since API version 11.     |
| BLOCK_HIERARCHY<sup>20+</sup>   | 4 | The node itself and its child nodes respond to the hit test, preventing all sibling nodes and parent nodes with lower priority from participating in the hit test.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 26.0.0.<br>**Atomic service API**: This API can be used in atomic services since API version 20.<br>**Model restriction**: This API can be used only in the stage model.|
| BLOCK_DESCENDANTS<sup>20+</sup> | 5 | The node itself does not respond to the hit test, and all descendants (children, grandchildren, etc.) also do not respond to the hit test. It does not affect the hit test of ancestor nodes.<br/>**Widget capability:** This API can be used in ArkTS widgets since API version 26.0.0.<br/>**Atomic service API:** This API can be used in atomic services since API version 20.<br/>**Model restriction:** This API can be used only in the stage model.  |

## HeightBreakpoint<sup>13+</sup>

Enumerates the height breakpoint values corresponding to different window aspect ratio thresholds. The values are returned through [getWindowHeightBreakpoint](../arkts-apis-uicontext-uicontext.md#getwindowheightbreakpoint13).

**Atomic service API**: This API can be used in atomic services since API version 13.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

The following table lists default aspect ratio breakpoint thresholds for typical devices, serving as a reference for responsive layout design based on window aspect ratios. Device manufacturers may customize these thresholds through product-specific configurations when needed.

| Name    | Value  | Description                  |
| -------- | ---- | ---------------------- |
| HEIGHT_SM | 0   | The window aspect ratio is less than 0.8.|
| HEIGHT_MD | 1   | The window aspect ratio is greater than or equal to 0.8 and less than 1.2.|
| HEIGHT_LG | 2   | The window aspect ratio is greater than or equal to 1.2.|

## ImageFit

Sets the image filling effect.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name       | Value   | Description                             |
| --------- | ----- | ------------------------------- |
| Fill      | 0  | The image or video is scaled without maintaining the aspect ratio to fill the display boundaries, with horizontal center alignment.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 9.<br>**Atomic service API**: This API can be used in atomic services since API version 11.<br>![ImageFit-Examples04](figures/image_fit_fill.png) |
| Contain   | 1  | The image or video is scaled with its aspect ratio retained to fit entirely within the display boundaries, with horizontal center alignment.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 9.<br>**Atomic service API**: This API can be used in atomic services since API version 11.<br>![ImageFit-Examples01](figures/image_fit_contain.png) |
| Cover     | 2  | The image or video is scaled while maintaining the aspect ratio so that both sides are greater than or equal to the display boundaries, aligned horizontally in the center.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 9.<br>**Atomic service API**: This API can be used in atomic services since API version 11.<br>![ImageFit-Examples02](figures/image_fit_cover.png) |
| Auto      | 3  | The image or video is scaled appropriately based on its own dimensions and the component's size to fill the view while maintaining the aspect ratio, aligned horizontally in the center.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 9.<br>**Atomic service API**: This API can be used in atomic services since API version 11.<br>![ImageFit-Examples03](figures/image_fit_auto.png) |
| None      | 5  | The image is displayed at its original size, aligned horizontally in the center.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 9.<br>**Atomic service API**: This API can be used in atomic services since API version 11.<br>![ImageFit-Examples06](figures/image_fit_none.png) |
| ScaleDown | 6  | The image or video is displayed while maintaining the aspect ratio, only scaling down or keeping the original size, aligned horizontally in the center.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 9.<br>**Atomic service API**: This API can be used in atomic services since API version 11.<br>![ImageFit-Examples05](figures/image_fit_scaleDown.png) |
| TOP_START<sup>12+</sup> | 7  | The image or video is displayed at the top start position of the component in the original size.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 12.<br>**Atomic service API**: This API can be used in atomic services since API version 12.<br>**Model restriction**: This API can be used only in the stage model.<br>![ImageFit-Examples07](figures/image_fit_top_start.png) |
| TOP<sup>12+</sup>       | 8  | The image or video is displayed at the top center position of the component in the original size.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 12.<br>**Atomic service API**: This API can be used in atomic services since API version 12.<br>**Model restriction**: This API can be used only in the stage model.<br>![ImageFit-Examples08](figures/image_fit_top.png)  |
| TOP_END<sup>12+</sup>   | 9  | The image or video is displayed at the top end position of the component in the original size.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 12.<br>**Atomic service API**: This API can be used in atomic services since API version 12.<br>**Model restriction**: This API can be used only in the stage model.<br>![ImageFit-Examples09](figures/image_fit_top_end.png) |
| START<sup>12+</sup>     | 10  | The image or video is displayed at the start position (vertically centered) of the component in the original size.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 12.<br>**Atomic service API**: This API can be used in atomic services since API version 12.<br>**Model restriction**: This API can be used only in the stage model.<br>![ImageFit-Examples10](figures/image_fit_start.png) |
| CENTER<sup>12+</sup>    | 11  | The image or video is displayed at the center position of the component in the original size.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 12.<br>**Atomic service API**: This API can be used in atomic services since API version 12.<br>**Model restriction**: This API can be used only in the stage model.<br>![ImageFit-Examples11](figures/image_fit_center.png) |
| END<sup>12+</sup>       | 12  | The image or video is displayed at the end position (vertically centered) of the component in the original size.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 12.<br>**Atomic service API**: This API can be used in atomic services since API version 12.<br>**Model restriction**: This API can be used only in the stage model.<br>![ImageFit-Examples12](figures/image_fit_end.png) |
| BOTTOM_START<sup>12+</sup> | 13  | The image or video is displayed at the bottom start position of the component in the original size.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 12.<br>**Atomic service API**: This API can be used in atomic services since API version 12.<br>**Model restriction**: This API can be used only in the stage model.<br>![ImageFit-Examples13](figures/image_fit_bottom_start.png) |
| BOTTOM<sup>12+</sup>    | 14  | The image or video is displayed at the bottom center position of the component in the original size.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 12.<br>**Atomic service API**: This API can be used in atomic services since API version 12.<br>**Model restriction**: This API can be used only in the stage model.<br>![ImageFit-Examples14](figures/image_fit_bottom.png) |
| BOTTOM_END<sup>12+</sup>| 15  | The image or video is displayed at the bottom end position of the component in the original size.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 12.<br>**Atomic service API**: This API can be used in atomic services since API version 12.<br>**Model restriction**: This API can be used only in the stage model.<br>![ImageFit-Examples15](figures/image_fit_bottom_end.png) |
| MATRIX<sup>15+</sup>| 16  | The image, with the use of [imageMatrix](ts-basic-components-image.md#imagematrix15), is displayed in the specified position of the **Image component**, keeping its original size. SVG images are not supported.<br>**Atomic service API**: This API can be used in atomic services since API version 15.<br>**Model restriction**: This API can be used only in the stage model.|

## ItemAlign

Sets the alignment mode of an element on the cross axis of the container.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name      | Value| Description                                      |
| -------- | ------ | ---------------------------------------- |
| Auto     | 0 | The default configuration of the flex container is used.                          |
| Start    | 1 | The element in the flex container is aligned with the cross-start edge.                   |
| Center   | 2 | The element in the flex container is centered along the cross axis.                   |
| End      | 3 | The element in the flex container is aligned with the cross-end edge.                   |
| Stretch  | 4 | The element stretches to fill along the cross axis direction in a Flex container. When the container is Flex and **Wrap** is set to **FlexWrap.Wrap** or **FlexWrap.WrapReverse**, the element stretches to the size of the element with the longest cross axis length in the current row/column. In other cases, the element stretches to the container size regardless of whether the element size is set. |
| Baseline | 5 | The element aligns with the text baseline along the cross axis direction in a Flex container.                  |

## ImageRepeat

Sets the image repeat pattern.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name      |Value| Description           |
| -------- |-| ------------- |
| NoRepeat |0| The image is not repeatedly drawn.     |
| X        |1| The image is repeatedly drawn only along the horizontal axis.|
| Y        |2| Images are repeatedly drawn only on the vertical axis.|
| XY       |3| The image is repeatedly drawn along both axes. |

## ImageSize

Sets the width and height effect of an image.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name   | Value   | Description                                 |
| ------- | -------------------------- | ----------------------------------- |
| Cover   | 1  | The image is scaled with its aspect ratio retained for both sides to be greater than or equal to the display boundaries.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 9.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| Contain | 2  | The image is scaled with its aspect ratio retained for the content to be completely displayed within the display boundaries.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 9.<br> **Atomic service API**: This API can be used in atomic services since API version 11.     |
| Auto    | 0  | The original image aspect ratio is retained.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 9.<br> **Atomic service API**: This API can be used in atomic services since API version 11.                        |
| FILL<sup>12+</sup> | 3  | The image is scaled to fill the display area, and its aspect ratio is not retained.<br>**Atomic service API**: This API can be used in atomic services since API version 12.<br>**Model restriction**: This API can be used only in the stage model.|

## ImageSpanAlignment<sup>10+</sup>

Sets the alignment mode of the image relative to the line height.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name    | Value| Description                          |
| -------- | ------------------------------ |------------------------------ |
| TOP      | 1 | The image is top aligned with the line.<br>**Atomic service API**: This API can be used in atomic services since API version 11.  |
| CENTER   | 2 | The image is center aligned with the line.<br>**Atomic service API**: This API can be used in atomic services since API version 11.      |
| BOTTOM   | 3 | The image is bottom aligned with the line.<br>**Atomic service API**: This API can be used in atomic services since API version 11.  |
| BASELINE | 4 | The image is bottom aligned with the text baseline.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| FOLLOW_PARAGRAPH<sup>20+</sup>  | 5 |The alignment mode follows the parent component of the **Text** component.<br>**Atomic service API**: This API can be used in atomic services since API version 20.|

## InteractionHand<sup>15+</sup>

Enumerates how an input event is triggered.

**Atomic service API**: This API can be used in atomic services since API version 15.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name    | Value  | Description                  |
| -------- | ---- | ---------------------- |
| NONE     | 0   | Unspecified.|
| LEFT     | 1   | Left-hand interaction.|
| RIGHT    | 2   | Right-hand interaction.|

## KeySource

Sets the device type that triggers the button event.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name      | Value| Description        |
| -------- | ---------- | ---------- |
| Unknown  | 0 | Unknown input device. |
| Keyboard | 4 | The input device is a keyboard.|
| JOYSTICK<sup>15+</sup> | 5 | The input device is a joystick.<br>**Atomic service API**: This API can be used in atomic services since API version 15.<br>**Model restriction**: This API can be used only in the stage model.|

## KeyType

Sets the status type of a button operation.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name  | Value| Description   |
| ---- | ----- | ----- |
| Down | 0 | The key is pressed.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| Up   | 1 | The key is released.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| CANCEL   | 3 | The key event is canceled. In the [global monitoring of basic input events](ts-inputeventmonitor.md), blocking the **Up** event propagation automatically dispatches a **CANCEL** event.<br>**Since**: 26.0.0<br>**Atomic service API**: This API can be used in atomic services since API version 26.0.0.<br>**Model restriction**: This API can be used only in the stage model.|

## LineJoinStyle

Sets the line connection style.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name| Value| Description|
| -------- | ---- | ------------- |
| Miter | 0 | Miter is used to connect paths. |
| Round | 1 | Round is used to connect paths. |
| Bevel | 2 | Bevel is used to connect paths. |

## LocalizedAlignment<sup>20+</sup>

Enumerated type that supports the align and [layoutGravity](ts-universal-attributes-location.md#layoutgravity20) attributes.

**Widget capability**: This API can be used in ArkTS widgets since API version 20.

**Atomic service API**: This API can be used in atomic services since API version 20.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name         | Value           | Description      |
| ------------- | ------------- | ------------- |
| TOP_START     | 'top_start'   | Top start.  |
| TOP           | 'top'         | Horizontally centered on the top. |
| TOP_END       | 'top_end'     | Top end.   |
| START         | 'start'       | Vertically centered start.|
| CENTER        | 'center'      | Horizontally and vertically centered.|
| END           | 'end'         | Vertically centered end. |
| BOTTOM_START  | 'bottom_start'| Bottom start.  |
| BOTTOM        | 'bottom'      | Horizontally centered on the bottom. |
| BOTTOM_END    | 'bottom_end'  | Bottom end.   |

## LineCapStyle

Sets the line endpoint style.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name| Value| Description|
| ------ | ---- | ------------- |
| Butt   | 0 | The ends of the line are squared off, and the line does not extend beyond its two endpoints.   |
| Round  | 1 | The line is extended at the endpoints by a half circle whose diameter is equal to the line width. |
| Square | 2 | The line is extended at the endpoints by a rectangle whose width is equal to half the line width and height equal to the line width.  |

## LineBreakStrategy<sup>12+</sup>

Sets the line break rule.

**Atomic service API**: This API can be used in atomic services since API version 12.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name        | Value| Description                                                        |
| ------------ | --- | ------------------------------------------------------------ |
| GREEDY       | 0 | Places as many words on a line as possible and moves to the next line only if no more words can fit into the same line.|
| HIGH_QUALITY | 1 | Fills in lines as much as possible on the basis of **BALANCED**, which may result in a large blank area on the last line.|
| BALANCED     | 2 | Without splitting words, the width of each line in a paragraph is the same as much as possible.  |

## MouseButton<sup>8+</sup>

Enumerates the mouse button types.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name     | Value| Description      |
| ------- | -------- | -------- |
| Left    | 1 | Left button on the mouse.   |
| Right   | 2 | Right button on the mouse.   |
| Middle  | 4 | Middle button on the mouse.   |
| Back    | 8 | Back button on the left of the mouse.|
| Forward | 16 | Forward button on the left of the mouse.|
| None    | 0 | No button.    |

## MouseAction<sup>8+</sup>

Sets the action type of a mouse operation.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name     |  Value | Description     |
| ------- | ----- |  ------- |
| Press   |   1   | The mouse button is pressed.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| Release |   2   | The mouse button is released.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| Move    |   3   | The mouse cursor moves.<br>**Atomic service API**: This API can be used in atomic services since API version 11.  |
| Hover   |   -   | Mouse hover.<br/>**Note:** This enum value is invalid.<br/>**Atomic service API:** Since API version 11, this API is supported in atomic services.   |
| ENTER_WINDOW<sup>23+</sup>   |   4   | The mouse pointer moves into the window.<br>**Model restriction**: This API can be used only in the stage model.<br>**Atomic service API**: This API can be used in atomic services since API version 23.  |
| LEAVE_WINDOW<sup>23+</sup>   |   5   | The mouse pointer moves out of the window.<br>**Model restriction**: This API can be used only in the stage model.<br>**Atomic service API**: This API can be used in atomic services since API version 23.  |
| CANCEL<sup>18+</sup>  |  13  | The mouse button action is canceled. It is triggered in the following scenarios:<br>1. Component focus loss: This action is triggered when a currently focused component loses focus due to a system event (such as pop-up interruption or app switching).<br>2. Event interruption: During a mouse operation, if a higher-priority event occurs (such as a system-level gesture or forced event stream recycling), the current mouse operation is forcibly terminated.<br>3. Abnormal state exit: In scenarios such as component destruction or abnormal rendering environment, unfinished mouse events are marked as canceled.<br>**Model restriction**: This API can be used only in the stage model.<br>**Atomic service API**: This API can be used in atomic services since API version 18.|

## ModifierKey<sup>10+</sup>

Enumerates the input method modifier keys.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name   | Value| Description          |
| ----- | ------------ | ------------ |
| CTRL  | 0 | Ctrl key on the keyboard. |
| SHIFT | 1 | Shift key on the keyboard.|
| ALT   | 2 | Alt key on the keyboard.  |

## MarqueeUpdateStrategy<sup>12+</sup>

Sets the scrolling strategy for the marquee after its attributes are updated.

**Atomic service API**: This API can be used in atomic services since API version 12.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name      | Value     | Description                    |
| ---------- | ------------------------ | ------------------------ |
| DEFAULT | 0 | After the marquee attributes are updated, the marquee scrolls from the start position.    |
| PRESERVE_POSITION  | 1 | After the marquee attributes are updated, the marquee scrolls from the current position.|

## NestedScrollMode<sup>10+</sup>

Sets the nested mode of a nested scrollable component.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name    | Value| Description                            |
| ------ | --- | ------------------------------ |
| SELF_ONLY   | 0 | The scrolling is contained within the component, and no scroll chaining occurs, that is, the parent component does not scroll when the component scrolling reaches the boundary. |
| SELF_FIRST | 1 | The component scrolls first, and when it hits the boundary, the parent component scrolls. When the parent component hits the boundary, its edge effect is displayed. If no edge effect is specified for the parent component, the edge effect of the child component is displayed instead.       |
| PARENT_FIRST  | 2 | The parent component scrolls first, and when it hits the boundary, the component scrolls. When the component hits the boundary, its edge effect is displayed. If no edge effect is specified for the component, the edge effect of the parent component is displayed instead.|
| PARALLEL  | 3 | The component and its parent component scroll at the same time. When both the component and its parent component hit the boundary, the edge effect of the component is displayed. If no edge effect is specified for the component, the edge effect of the parent component is displayed instead.|

## Nullable\<T><sup>11+</sup>

type Nullable\<T> = T \| undefined

The value of this type can be the type specified by the generic parameter **T**, or **undefined**.

**Atomic service API**: This API can be used in atomic services since API version 12.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Type| Description                      |
| ---- | -------------------------- |
| T | Type specified by the generic parameter T. |
| undefined | The object is **undefined**.|

## ObscuredReasons<sup>10+</sup>

Sets how the component content is obscured.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name       | Value| Description                    |
| ----------- | -- | ------------------------ |
| PLACEHOLDER | 0 |The content is replaced by a placeholder.|

## OptionWidthMode<sup>11+</sup>

Sets the width mode of the drop-down menu.

**Atomic service API**: This API can be used in atomic services since API version 12.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name       | Value      | Description                          |
| ----------- | ------------------------------ | ------------------------------ |
| FIT_CONTENT | 'fit_content' | If this value is set, the width of the drop-down menu is 2 columns by default.           |
| FIT_TRIGGER | 'fit_trigger' | Inherits the width of the drop-down list button.|

## PlayMode

Sets the animation playback mode.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name              | Value| Description                                      |
| ---------------- | ----- | ----------------------------------- |
| Normal           | 0 | The animation is played forwards.                                |
| Reverse          | 1 | The animation is played backwards.                                 |
| Alternate        | 2 | The animation is played forwards for an odd number of times (1, 3, 5...) and backwards for an even number of times (2, 4, 6...).|
| AlternateReverse | 3 | The animation is played backwards for an odd number of times (1, 3, 5...) and forwards for an even number of times (2, 4, 6...).|

## Placement<sup>8+</sup>

Sets the position of the bubble.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name                    | Value | Description                                                         |
| ------------------------ | ----- | ------------------------------------------------------------ |
| Left                     | 0 | The bubble is on the left of the component, aligned with the left center of the component.                   |
| Right                    | 1 | The bubble is on the right of the component, aligned with the right center of the component.                   |
| Top                      | 2 | The bubble is on the top of the component, aligned with the top center of the component.                   |
| Bottom                   | 3 | The bubble is on the bottom of the component, aligned with the bottom center of the component.                   |
| TopLeft                  | 4 | The bubble is on the top of the component. Since API version 9, it is aligned with the left edge of the component. |
| TopRight                 | 5 | The bubble is on the top of the component. Since API version 9, it is aligned with the right edge of the component. |
| BottomLeft               | 6 | The bubble is on the bottom of the component. Since API version 9, it is aligned with the left edge of the component. |
| BottomRight              | 7 | The bubble is on the bottom of the component. Since API version 9, it is aligned with the right edge of the component. |
| LeftTop<sup>9+</sup>     | 8 | The bubble is on the left of the component, aligned with the top edge of the component.                   |
| LeftBottom<sup>9+</sup>  | 9 | The bubble is on the left of the component, aligned with the bottom edge of the component.                   |
| RightTop<sup>9+</sup>    | 10 | The bubble is on the right of the component, aligned with the top edge of the component.                   |
| RightBottom<sup>9+</sup> | 11 | The bubble is on the right of the component, aligned with the bottom edge of the component.                   |

## PixelRoundCalcPolicy<sup>11+</sup>

Enumerates the pixel rounding policies for component boundaries.

**Widget capability**: This API can be used in ArkTS widgets since API version 11.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name    |Value| Description                           |
| ------ | ----|----------------------------- |
| NO_FORCE_ROUND |0| The value is not rounded off.|
| FORCE_CEIL |1| Rounded-up calculation.|
| FORCE_FLOOR |2| Rounded-down calculation.|

## PageFlipMode<sup>15+</sup>

Enumerates the modes for flipping pages using the mouse wheel.

**Widget capability**: This API can be used in ArkTS widgets since API version 15.

**Atomic service API**: This API can be used in atomic services since API version 15.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name    | Value  | Description                  |
| -------- | ---- | ---------------------- |
| CONTINUOUS | 0   | Continuous page flipping mode where multiple pages are turned continuously when the user scrolls the mouse wheel without interruption.|
| SINGLE | 1   | Single-page flipping mode where the mouse wheel event is ignored until the current page flipping animation is complete.|

## PixelRoundMode<sup>18+</sup>

Enumerates pixel rounding modes.

**Widget capability**: This API can be used in ArkTS widgets since API version 18.

**Atomic service API**: This API can be used in atomic services since API version 18.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name   |  Value  | Description                  |
| ------  |---- | -------------------- |
| PIXEL_ROUND_ON_LAYOUT_FINISH | 0 | Performs pixel rounding after the component finishes measuring its size and position. Default value.|
| PIXEL_ROUND_AFTER_MEASURE |  1 | Performs pixel rounding after the component finishes measuring its size.|

## PresetFillType<sup>22+</sup>

Enumerates column count policies for different [breakpoints](../../../ui/arkts-layout-development-grid-layout.md#breakpoints).

**Atomic service API**: This API can be used in atomic services since API version 22.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name           | Value  | Description                                                        |
| --------------- | ---- | ------------------------------------------------------------ |
| BREAKPOINT_DEFAULT         | 0    | For the **List** and **Swiper** components: one column is displayed when the component width falls within the sm or smaller breakpoint range, two columns when it falls within the md breakpoint range, and three columns when it falls within the lg or larger breakpoint range.<br> For the **Grid**, **WaterFlow**, **LazyVWaterFlowLayout**, and **LazyVGridLayout** components: two columns are displayed when the component width falls within the sm or smaller breakpoint range, three columns when it falls within the md breakpoint range, and five columns when it falls within the lg or larger breakpoint range. The **LazyVWaterFlowLayout** component is supported since API version 26.0.0, and the **LazyVGridLayout** component is supported since API version 26.1.0.<br> **LazyVWaterFlowLayout** and **LazyVGridLayout** determine the breakpoint based on the content area width, which is the available width obtained by subtracting the left and right padding and the left and right border widths that occupy the layout from the component width. |
| BREAKPOINT_SM1MD2LG3 | 1    | Displays 1 column when the component width falls within the sm and smaller breakpoint range, 2 columns within the md breakpoint range, and 3 columns within the lg and larger breakpoint range. |
| BREAKPOINT_SM2MD3LG5 | 2    | Displays 2 columns when the component width falls within the sm and smaller breakpoint range, 3 columns within the md breakpoint range, and 5 columns within the lg and larger breakpoint range. |

## RelateType

Sets the padding mode of a child component.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name  | Value  | Description            |
| ---- | ---- | -------------- |
| FILL | 0 | The current child component is scaled to fill the parent component.|
| FIT  | 1 | The current child component is scaled to adapt to the parent component.|

## ResponseRegionSupportedTool<sup>22+</sup>

Sets the type of the input tool applicable to the touch target.

**Atomic service API**: This API can be used in atomic services since API version 22.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name  | Value| Description                            |
| ------ | -----|------------------------------- |
| ALL    | 0 | All input tool types.  |
| FINGER | 1 | Finger.  |
| PEN    | 2 | Stylus.|
| MOUSE  | 3 | Mouse.  |

## ResponseType<sup>8+</sup>

Sets how menu display is triggered.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name        | Description           |
| ---------- | ------------- |
| LongPress  | The menu is displayed when the component is long-pressed.  |
| RightClick | The menu is displayed when the component is right-clicked.|

## RenderFit<sup>10+</sup>

Enumerates the modes in which the final state of the component's content is rendered during its width and height animation process.

**Widget capability**: This API can be used in ArkTS widgets since API version 18.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name                         | Value                         | Description                                                                             |
| --------------------------- | -- | ---------------------------------------------------------------------------------- |
| CENTER                      | 0                           | The component's content stays at the final size and is always aligned with the center of the component.               ![renderfit_center](figures/renderfit_center.png) |
| TOP                         | 1                           | The component's content stays at the final size and is always aligned with the top center of the component.             ![renderfit_top](figures/renderfit_top.png) |
| BOTTOM                      | 2                           | The component's content stays at the final size and is always aligned with the bottom center of the component.             ![renderfit_bottom](figures/renderfit_bottom.png) |
| LEFT                        | 3                           | The component's content stays at the final size and is always aligned with the left of the component.               ![renderfit_left](figures/renderfit_left.png) |
| RIGHT                       | 4                           | The component's content stays at the final size and is always aligned with the right of the component.              ![renderfit_right](figures/renderfit_right.png) |
| TOP_LEFT                    | 5                           | The component's content stays at the final size and is always aligned with the upper left corner of the component.              ![renderfit_top_left](figures/renderfit_top_left.png) |
| TOP_RIGHT                   | 6                           | The component's content stays at the final size and is always aligned with the upper right corner of the component.             ![renderfit_top_right](figures/renderfit_top_right.png) |
| BOTTOM_LEFT                 | 7                           | The component's content stays at the final size and is always aligned with the lower left corner of the component.              ![renderfit_bottom_left](figures/renderfit_bottom_left.png) |
| BOTTOM_RIGHT                | 8                           | The component's content stays at the final size and is always aligned with the lower right corner of the component.              ![renderfit_bottom_right](figures/renderfit_bottom_right.png) |
| RESIZE_FILL                 | 9                           | The component's content is always resized to fill the component's content box, without considering its aspect ratio in the final state.              ![renderfit_resize_fill](figures/renderfit_resize_fill.png) |
| RESIZE_CONTAIN              | 10                          | While maintaining its aspect ratio in the final state, the component's content is scaled to fit within the component's content box. It is always aligned with the center of the component.   ![renderfit_resize_contain](figures/renderfit_resize_contain.png) |
| RESIZE_CONTAIN_TOP_LEFT     | 11                          | While maintaining its aspect ratio in the final state, the component's content is scaled to fit within the component's content box. When there is remaining space in the width direction of the component, the content is left-aligned with the component. When there is remaining space in the height direction of the component, the content is top-aligned with the component.   ![renderfit_resize_contain_top_left](figures/renderfit_resize_contain_top_left.png) |
| RESIZE_CONTAIN_BOTTOM_RIGHT | 12                          | While maintaining its aspect ratio in the final state, the component's content is scaled to fit within the component's content box. When there is remaining space in the width direction of the component, the content is right-aligned with the component. When there is remaining space in the height direction of the component, the content is bottom-aligned with the component.   ![renderfit_resize_contain_bottom_right](figures/renderfit_resize_contain_bottom_right.png) |
| RESIZE_COVER                | 13                          | While maintaining its aspect ratio in the final state, the component's content is scaled to cover the component's entire content box. It is always aligned with the center of the component, so that its middle part is displayed.   ![renderfit_resize_cover](figures/renderfit_resize_cover.png) |
| RESIZE_COVER_TOP_LEFT       | 14                          | While maintaining its aspect ratio in the final state, the component's content is scaled to cover the component's entire content box. When there is remaining space in the width direction, the content is left-aligned with the component, so that its left part is displayed. When there is remaining space in the height direction, the content is top-aligned with the component, so that its top part is displayed.   ![renderfit_resize_cover_top_left](figures/renderfit_resize_cover_top_left.png) |
| RESIZE_COVER_BOTTOM_RIGHT   | 15                          | While maintaining its aspect ratio in the final state, the component's content is scaled to cover the component's entire content box. When there is remaining space in the width direction, the content is right-aligned with the component, so that its right part is displayed. When there is remaining space in the height direction, the content is bottom-aligned with the component, so that its bottom part is displayed.   ![renderfit_resize_cover_bottom_right](figures/renderfit_resize_cover_bottom_right.png) |


> **NOTE**
>
> - In the illustrative diagrams, the blue area indicates the content, and the orange area indicates the component content box.
> - Different render fit modes create different effects during the width and height animation process. Choose the one that best fits your need.

## RenderStrategy<sup>22+</sup>

Enumerates rendering strategies for drawing rounded corners.

**Atomic service API**: This API can be used in atomic services since API version 22.

**Widget capability**: This API can be used in ArkTS widgets since API version 22.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name                                | Value| Description                                      |
| ---------------------------------- | --- | ---------------------------------------- |
| FAST | 0 | Online rendering mode. The content to be rendered is clipped with rounded corners and directly rendered to the main canvas.<br> Note: Online rendering may cause display anomalies in certain scenarios. For example, when blur effects are applied within rounded corner components, background colors may interact and create gradient overlay effects. For detailed behavior, see [Example 3: Configuring Offscreen Rounded Corners](./ts-universal-attributes-border.md#example-3-configuring-offscreen-rounded-corners).|
| OFFSCREEN | 1 | Offscreen rendering mode. The content to be rendered is first rendered to the offscreen canvas without rounded corners, and then clipped with rounded corners and rendered to the main canvas.<br> **NOTE**<br>1. Compared with online rendering, offscreen rendering requires additional performance overhead.<br>2. In offscreen rendering, the content is first rendered on an additional canvas, and then rendered on the main canvas.<br>3. Use offscreen rendering primarily for multi-layer components requiring rounded corners. For single components, it has effect only when the [clip](./ts-universal-attributes-sharp-clipping.md#clip12) attribute, [background](./ts-universal-attributes-background.md), or [foreground color](./ts-universal-attributes-foreground-color.md) is configured. |

## ScrollSource<sup>12+</sup>

Enumerates the sources of scroll operations.

**Atomic service API**: This API can be used in atomic services since API version 12.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name    |  Value | Description                                      |
| ------ | ------ | ---------------------------------------- |
| DRAG   |  0  | Drag event.|
| FLING |  1  | Inertia scrolling after the drag ends.|
| EDGE_EFFECT  |  2  | Edge scrolling effect with **EdgeEffect.Spring**.|
| OTHER_USER_INPUT  |  3  | Other user inputs aside from dragging, such as those from the mouse wheel and keyboard events.|
| SCROLL_BAR  |  4  | Drag event from the scrollbar.|
| SCROLL_BAR_FLING  |  5  | Inertia scrolling with velocity after the scrollbar is released.|
| SCROLLER  |  6  | Non-animated methods of the **Scroller** object.|
| SCROLLER_ANIMATION  |  7  | Animated methods of the **Scroller** object.|

## SharedTransitionEffectType

Sets the animation type.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name      | Description                                      |
| -------- | ---------------------------------------- |
| Static   | The target page element remains in a fixed position, with configurable opacity animation.<br>Currently, this effect only takes effect when configured for redirection to the target page.|
| Exchange | The source page element moves to the position of the target page element and scales accordingly.                 |

## TouchPadEventPhase

Enumerates the phases of a touchpad event.

**Since:** 26.1.0

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name   | Value | Description                        |
| ------ | ----- | ---------------------------------- |
| BEGIN  | 0     | The touch point starts to make contact. |
| MOVE   | 1     | The touch point moves.             |
| END    | 2     | The touch point ends contact.      |
| CANCEL | 3     | The touch point event is canceled. |

## TouchType

Sets the trigger status type of a touch operation.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name   | Value  | Description                              |
| ------- | ---- | ---------------------------------- |
| Down   | 0    | A finger is pressed.<br>**Atomic service API**: This API can be used in atomic services since API version 11.       |
| Up     | 1    | A finger is lifted.<br>**Atomic service API**: This API can be used in atomic services since API version 11.       |
| Move   | 2    | A finger moves on the screen in pressed state.<br>**Atomic service API**: This API can be used in atomic services since API version 11.       |
| Cancel | 3    | A touch event is canceled. For example: 1. When a finger is held on the screen and the Home key is tapped to return to the home screen, **Cancel** is triggered; 2. <!--RP2--><!--RP2End-->When a stylus operation occurs during a finger touch, the finger touch operation receives a Cancel event.<br/>**Atomic service API:** This API can be used in atomic services since API version 11.      |
| HOVER_ENTER<sup>20+</sup> | 9    | A finger is pressed in accessibility mode.<br>**Atomic service API**: This API can be used in atomic services since API version 20.<br>**Model restriction**: This API can be used only in the stage model.       |
| HOVER_MOVE<sup>20+</sup>   | 10    | The touch moves in accessibility mode.<br>**Atomic service API**: This API can be used in atomic services since API version 20.<br>**Model restriction**: This API can be used only in the stage model.       |
| HOVER_EXIT<sup>20+</sup> | 11    | A finger is lifted in accessibility mode.<br>**Atomic service API**: This API can be used in atomic services since API version 20.<br>**Model restriction**: This API can be used only in the stage model.       |
| HOVER_CANCEL<sup>20+</sup> | 12    | The current event is canceled in accessibility mode.<br>**Atomic service API**: This API can be used in atomic services since API version 20.<br>**Model restriction**: This API can be used only in the stage model.       |

## TitleHeight<sup>9+</sup>

Sets the recommended height of the title bar.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name         | Value|Description                        |
| ----------- | ----| -------------------------- |
| MainOnly    | 0 | Recommended height (56 vp) of the title bar when only the main title is available.     |
| MainWithSub | 1 | Recommended height (82 vp) of the title bar when both the main title and subtitle exist.|

## TransitionType

Sets the transition type.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name    | Value| Description                            |
| ------ | ----- | ------------------------- |
| All    | 0 | The transition takes effect in all scenarios.|
| Insert | 1 | The transition takes effect when a component is inserted or displayed.|
| Delete | 2 | The transition takes effect when a component is deleted or hidden.|

## CompetitionStrategy<sup>24+</sup>

Defines whether the dispatched event is a competitive gesture. In the competitive scenario, only one of the original node and target node of the gesture responds. In the non-competitive scenario, both the original node and target node of the gesture can respond.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 24.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name               | Value | Description                        |
| ------------------- | --- | ---------------------------- |
| DEFAULT | 0   | Indicates that the dispatched event is a non‑competitive gesture.|
| COMPETITION | 1   | Indicates that the dispatched event is a competitive gesture.|

## TextAlign

Sets the horizontal alignment of the text.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name    |  Value | Description                                      |
| ------ | ------ | ---------------------------------------- |
| Start                     |  0  | Aligned with the start.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 9.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| Center                    |  1  | Horizontally centered.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 9.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| End                       |  2  | Aligned with the end.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 9.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| JUSTIFY<sup>10+</sup>     |  3  | Aligned with both margins.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 10.<br>**Atomic service API**: This API can be used in atomic services since API version 11.<br>**Model restriction**: This API can be used only in the stage model.|
| LEFT<sup>23+</sup>        |  4  | Left aligned.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 23.<br>**Atomic service API**: This API can be used in atomic services since API version 23.<br>**Model restriction**: This API can be used only in the stage model.|
| RIGHT<sup>23+</sup>       |  5  | Right aligned.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 23.<br>**Atomic service API**: This API can be used in atomic services since API version 23.<br>**Model restriction**: This API can be used only in the stage model.|

## TextOverflow

Sets the display mode when the text is too long.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name                   | Value| Description                 |
| --------------------- | ------------ | ------------------- |
| None                  | 0 | Overflowing content is clipped at the limit of the maximum line width.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 9.|
| Clip                  | 1 | Overflowing content is clipped at the limit of the maximum line width. Same effect as **None**.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 9.|
| Ellipsis              | 2 | An ellipsis (...) is used to represent text overflow.<br>**Widget capability**: This API can be used in ArkTS widgets since API version 9.|
| MARQUEE<sup>10+</sup> | 3 | Text continuously scrolls when text overflow occurs.<br>**Model restriction**: This API can be used only in the stage model.|

## TextDecorationType

Sets the text decoration type.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name         | Value| Description       |
| ----------- | ----------- | --------- |
| None        | 0 | No text decorations.|
| Underline   | 1 | Line below the text. |
| Overline    | 2 | Line above the text. |
| LineThrough | 3 | Line through the text.|

## TextCase

Sets the text case.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name       | Value| Description        |
| --------- | ----------- | ---------- |
| Normal    | 0 | The original case of the text is retained.|
| LowerCase | 1 | All letters in the text are in lowercase.  |
| UpperCase | 2 | All letters in the text are in uppercase.  |

## TextHeightAdaptivePolicy<sup>10+</sup>

Sets the mode of adjusting the text font size to adapt to the layout.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name                     | Value| Description                      |
| ----------------------- | ----------- | ------------------------ |
| MAX_LINES_FIRST         | 0 | Sets the text height adaptation mode to [maxLines](ts-basic-components-textarea.md#maxlines10) first.|
| MIN_FONT_SIZE_FIRST     | 1 | Prioritize the **minFontSize** settings.    |
| LAYOUT_CONSTRAINT_FIRST | 2 | Prioritize the layout constraint settings in terms of height.|

## TextContentStyle<sup>10+</sup>

Sets the polymorphic style of the text box.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name   | Value| Description                                                        |
| ------- | ----------- | ------------------------------------------------------------ |
| DEFAULT | - | Default style. The cursor width is 1.5 vp, and the cursor height is related to the text selection highlight height and font size. |
| INLINE  | - | Inline input style, also known as inline mode. The text selection highlight height is the same as the input box height.<br/>Inline input is used in scenarios where there is a clear distinction between editing and non-editing states, for example, renaming in a file list view.<br/>The **showError** attribute is not supported.<br/>In inline mode, dragging text is not supported. |

## TextSelectableMode<sup>12+</sup>

Sets whether text can be selected and focused on.

**Atomic service API**: This API can be used in atomic services since API version 12.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name        | Value| Description                                                        |
| ------------ | --- | ------------------------------------------------------------ |
| SELECTABLE_UNFOCUSABLE  | 0 | The text is selectable, but not focusable. Setting the **selection**, **bindSelectionMenu**, or **copyOption** attribute does not affect the behavior.|
| SELECTABLE_FOCUSABLE | 1 | The text is selectable and focusable. It obtains focus when touched.|
| UNSELECTABLE     | 2 | The text is not selectable nor focusable. The **selection**, **bindSelectionMenu**, and **copyOption** attributes do not work in this case. |

## TextDecorationStyle<sup>12+</sup>

Sets the style of the text decoration.

**Atomic service API**: This API can be used in atomic services since API version 12.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name         | Value| Description       |
| ----------- | --- | --------- |
| SOLID   | 0 | Single solid line (default value). |
| DOUBLE | 1 | Double solid line.|
| DOTTED    | 2 | Dotted line. |
| DASHED        | 3 | Dashed line.|
| WAVY        | 4 | Wavy line.|

## TipsAnchorType<sup>20+</sup>

Enumerates anchor types of the tooltip.

**Atomic service API**: This API can be used in atomic services since API version 20.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name   |  Description                  |
| ------  | -------------------- |
| TARGET | The tooltip follows the target component.|
| CURSOR | The tooltip follows the cursor position.|

## VerticalAlign

Sets the vertical alignment mode of child components.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name    | Value| Description          |
| ------ | ------ | ------------ |
| Top    | 0 | Top aligned.       |
| Center | 1 | Center aligned. This is the default alignment mode.|
| Bottom | 2 | Bottom aligned.       |

## Visibility

Defines the visibility and layout placeholder status of the component.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name     | Value| Description              |
| ------- | ---------------- | ---------------- |
| Visible | 0 | The component is visible.             |
| Hidden  | 1 | The component is hidden, and a placeholder is used for it in the layout.   |
| None    | 2 | The component is hidden. It is not involved in the layout, and no placeholder is used for it.|

## Week

Enumerates the days of the week.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name   | Value | Description   |
| ---- | - | ---- |
| Mon  | 0 | Monday.  |
| Tue  | 1 | Tuesday.  |
| Wed  | 2 | Wednesday.  |
| Thur | 3 | Thursday.  |
| Fri  | 4 | Friday.  |
| Sat  | 5 | Saturday.  |
| Sun  | 6 | Sunday.  |

## WidthBreakpoint<sup>13+</sup>

Enumerates the width breakpoint values corresponding to different window width thresholds. The values are returned through [getWindowWidthBreakpoint](../arkts-apis-uicontext-uicontext.md#getwindowwidthbreakpoint13).

**Atomic service API**: This API can be used in atomic services since API version 13.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

The following table lists default width breakpoint thresholds for typical devices, serving as a reference for responsive layout design based on window width breakpoints. Device manufacturers may customize these thresholds through product-specific configurations when needed.

| Name    | Value  | Description                  |
| -------- | ---- | ---------------------- |
| WIDTH_XS | 0   | The window width is less than 320 vp.|
| WIDTH_SM | 1   | The window width is greater than or equal to 320 vp and less than 600 vp.|
| WIDTH_MD | 2   | The window width is greater than or equal to 600 vp and less than 840 vp.|
| WIDTH_LG | 3   | The window width is greater than or equal to 840 vp and less than 1440 vp.|
| WIDTH_XL | 4   | The window width is greater than or equal to 1440 vp.|

## WordBreak<sup>11+</sup>

Sets the word break rule.

**Widget capability:** This API can be used in ArkTS widgets since API version 26.1.0.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Value| Description                                  |
| ----- | --- | -------------------------------------- |
| NORMAL  | 0 | Word breaks can occur between any two characters for Chinese, Japanese, and Korean (CJK) text, but can occur only at a space character for non-CJK text (such as English).<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| BREAK_ALL | 1 | Line breaks can occur between any two characters for non-CJK text. For CJK text, the effect is the same as that of **NORMAL**.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| BREAK_WORD | 2 | This option has the same effect as **BREAK_ALL** for non-CJK text, except that it preferentially wraps lines at appropriate characters (for example, spaces). If no breakpoints are found, it breaks between any two characters. For CJK text, the effect is the same as that of **NORMAL**.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| HYPHENATION<sup>18+</sup> | 3 | Attempts are made to hyphenate words at the end of each line using a hyphen. If a hyphen cannot be added, this option behaves like **BREAK_WORD**.<br>**Atomic service API**: This API can be used in atomic services since API version 18.|

## XComponentType<sup>10+</sup>

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name                             | Value | Description                                                         |
| -------------------------------- | - | ------------------------------------------------------------ |
| SURFACE                          | 0 | Used for EGL/OpenGLES and media data writing, displaying developer-customized rendering content on the screen independently. When the background color is set to black, the display subsystem (DSS) is used.<br/>**Atomic service API:** This API can be used in atomic services since API version 11. |
| COMPONENT<sup>(deprecated)</sup> | 1 | Uses [XComponent](../../apis-arkui/arkui-ts/ts-basic-components-xcomponent.md) as a container component, supporting non-UI logic execution within it to dynamically load display content.<br/>**NOTE**<br/>This API is supported since API version 10 and deprecated since API version 12. You are advised to use other container components instead.<br/>**Atomic service API:** This API can be used in atomic services since API version 11. |
| TEXTURE                          | 2 | Used for EGL/OpenGLES and media data writing. The developer-customized rendering content is composited with the XComponent component's content and then displayed on the screen. 1. Frame synchronization is maintained, and the GPU texture and other ArkUI drawing instructions are sent to the render service (RenderService) in the same frame. 2. Animations and system components are unified. 3. GPU compositing is used, which may consume more power compared to the display subsystem (DSS) path used by surface.<br/>**Atomic service API:** This API can be used in atomic services since API version 11. |
| NODE<sup>(deprecated)</sup>      | 3 | Placeholder container for Native UI nodes. Page components developed by developers through native APIs can be displayed within this container area.<br/>**NOTE**<br/>This API is supported since API version 12 and deprecated since API version 20. You are advised to use the [ContentSlot](../../../ui/rendering-control/arkts-rendering-control-contentslot.md) component instead.<br/>**Atomic service API:** This API can be used in atomic services since API version 12. |

## InputEventSubTypeMask

Enumerates input event subtype masks, used to identify different input event subtypes.

**Since**: 26.0.0

**Atomic service API**: This API can be used in atomic services since API version 26.0.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

| Name| Value| Description|
| -------- | -------- | ---- |
| LEFT_MOUSE_DOWN | 1 << 0 | Left mouse button pressed.|
| LEFT_MOUSE_UP | 1 << 1 | Left mouse button released.|
| RIGHT_MOUSE_DOWN | 1 << 2 | Right mouse button pressed.|
| RIGHT_MOUSE_UP | 1 << 3 | Right mouse button released.|
| MIDDLE_MOUSE_DOWN | 1 << 4 | Middle mouse button pressed.|
| MIDDLE_MOUSE_UP | 1 << 5 | Middle mouse button released.|
| LEFT_MOUSE_DRAGGING | 1 << 6 | Left mouse button pressed and dragged.|
| RIGHT_MOUSE_DRAGGING | 1 << 7 | Right mouse button pressed and dragged.|
| MIDDLE_MOUSE_DRAGGING | 1 << 8 | Middle mouse button pressed and dragged.|
| TOUCH_DOWN | 1 << 9 | Touch press.|
| TOUCH_UP | 1 << 10 | Touch release.|
| KEY_DOWN | 1 << 11 | Physical key pressed.|
| KEY_UP | 1 << 12 | Physical key released.|

## InputEventInterceptAction

Enumerates the input event interception actions, used to control whether input events continue to be delivered to the UI framework, applicable to scenarios where input events need to be allowed or blocked based on business rules.

**Since**: 26.0.0

**Atomic service API**: This API can be used in atomic services since API version 26.0.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

| Name| Value| Description|
| -------- | -------- | ---- |
| CONTINUE | 0 | The event is permitted to propagate to the UI framework.|
| BLOCK | 1 | The event is blocked from propagating to the UI framework.|

## ImmersiveStrategy

Defines the immersive strategy for the safe area.

**Since:** 26.1.0

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

| Name | Value | Description |
| ------ | ---- | ---------- |
| AVOID_CUTOUT | 0 | Avoids the cutout area.<br/>The priority of this strategy is lower than that of the **avoid_cutout** configuration item in **module.json5**. If **avoid_cutout** is configured in the metadata of **module.json5**, the effect of this configuration item takes precedence. For details about the configuration, see [Safe Area](ts-universal-attributes-expand-safe-area.md). |
| AVOID_FLOAT_NAV | 1 | Avoids the three-key navigation bar area. |
| GRID_EXPAND_SAFE_AREA | 2 | Expands the clipped content of the [Grid](ts-container-grid.md) component to the safe area. If [clipContent](ts-container-scrollable-common.md#clipcontent14) is explicitly set on the **Grid** component, the explicit setting takes precedence over this configuration. |
| LIST_EXPAND_SAFE_AREA | 3 | Expands the clipped content of the [List](ts-container-list.md) component to the safe area. If [clipContent](ts-container-scrollable-common.md#clipcontent14) is explicitly set on the **List** component, the explicit setting takes precedence over this configuration. |
| SCROLL_EXPAND_SAFE_AREA | 4 | Expands the clipped content of the [Scroll](ts-container-scroll.md) component to the safe area. If [clipContent](ts-container-scrollable-common.md#clipcontent14) is explicitly set on the **Scroll** component, the explicit setting takes precedence over this configuration. |
| WATER_FLOW_EXPAND_SAFE_AREA | 5 | Expands the clipped content of the [WaterFlow](ts-container-waterflow.md) component to the safe area. If [clipContent](ts-container-scrollable-common.md#clipcontent14) is explicitly set on the **WaterFlow** component, the explicit setting takes precedence over this configuration. |
| AVOID_WINDOW_CONTROLS | 6 | In the [freeform window](../../../windowmanager/window-terminology.md#freeform-window) state, when the window title bar is hidden through the [setWindowDecorVisible](../arkts-apis-window-Window.md#setwindowdecorvisible11) API, this strategy is set to avoid the three window buttons, that is, the maximize/restore, minimize, and close buttons in the upper right corner of the window. |
| BIND_SHEET_EXPAND_SAFE_AREA | 7 | Expands the title area of [bindSheet](ts-universal-attributes-sheet-transition.md#bindsheet) as the safe area of the content area. After this strategy is applied through [UIContext.applyDefaultImmersiveStrategy](../arkts-apis-uicontext-uicontext.md#applydefaultimmersivestrategy), the default value of [SheetOptions](ts-universal-attributes-sheet-transition.md#sheetoptions).titleBarHoverMode of **bindSheet** is [SheetTitleBarHoverMode.SAFE_AREA_PADDING](ts-universal-attributes-sheet-transition.md#sheettitlebarhovermode). |
| NAVIGATION_EXPAND_SAFE_AREA | 8 | Expands the title bar and toolbar of the **Navigation**/**NavDestination** component as the safe area of the content area. If the title bar or toolbar style is explicitly set on the **Navigation**/**NavDestination** component, the explicit setting takes precedence over this configuration. |
| TABS_EXPAND_SAFE_AREA | 9 | Extends the **TabBar** of the **Tabs** component to the safe area of the content area. After this strategy is applied through [UIContext.applyDefaultImmersiveStrategy](../arkts-apis-uicontext-uicontext.md#applydefaultimmersivestrategy), a **Tabs** component for which [barOverlap](ts-container-tabs.md#baroverlap) is not explicitly set uses the [BarOverlapMode.SAFE_AREA_PADDING](ts-container-tabs.md#baroverlapmode) mode by default. |

## ShadowClipMode

Enumerates the clipping mode when the shadow is not filled.

**Since:** 26.1.0

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

| Name | Value | Description |
| ------ | ---- | ---------- |
| DEFAULT_SHAPE | 0 | Clips the shadow based on the default shape (priority order: [shadowShape](ts-universal-attributes-image-effect.md#shadowshape) > [clipShape](ts-universal-attributes-sharp-clipping.md#clipshape12) > component boundary). |
| BOUNDS_SHAPE | 1 | Clips the shadow based on the component boundary. |

## AgentControlMode

Enumerates the input control modes for events generated by the agent, which are used for the [agentControlMode](ts-universal-attributes-agent-control-mode.md#agentcontrolmode) attribute.

**Since:** 26.1.0

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

| Name | Value | Description |
| -------- | -------- | -------- |
| ALLOW | 0 | Allows input operations generated by the agent without user confirmation. |
| DENY | 1 | Prevents input operations generated by the agent. |
<!--no_check-->