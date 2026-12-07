# ToolBarV2
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @song-song-song-->
<!--Designer: @fenglinbailu-->
<!--Tester: @weixin_45530366-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=9bba9b410878285528aa2cd920a938cc7b49eb31 translatedAt=2026-11-26T12:23:38.222Z pushedAt=2026-11-27T09:24:32.952Z nl=1 -->

A toolbar is used to display operation options for the current screen content, and is suitable for scenarios where quick operation entries need to be provided to users. A regular toolbar displays a maximum of five entries; any excess entries are collapsed into a "More" item, which is displayed at the far right. It is suitable for scenarios where quick operations on the current page content are required, helping users quickly access frequently used functions and improve operation efficiency.<br />
This component is implemented based on [State Management (V2)](../../../ui/state-management/arkts-state-management-overview.md#state-management-v2). Compared with [State Management (V1)](../../../ui/state-management/arkts-state-management-overview.md#state-management-v1), State Management (V2) enhances the deep observation and management capabilities of data objects and is no longer limited to the component hierarchy. With State Management (V2), developers can use this component to control the data and state of the toolbar more flexibly, achieving more efficient UI refresh.<br>
Since API version 26.1.0, when **ToolBarV2** sets the [AdvancedToolBarV2Modifier](#advancedtoolbarv2modifier) parameter, the advanced toolbar feature can be used, which supports configuring advanced toolbar items through [AdvancedToolBarV2Item](#advancedtoolbarv2item) (inherited from [ToolBarV2Item](#toolbarv2item)). A toolbar configured with advanced items is more flexible, supporting the configuration of the toolbar title, overflow menu, and item grouping, and can adapt its layout based on the available space of the toolbar. The advanced toolbar supports both horizontal (default) and vertical layout directions, which can be set through the [direction](#direction) API.<br>

> **NOTE**
>
> - This component is supported since API version 18. Newly added content in later versions is marked with a superscript to indicate its initial version.
>
> - This component can only be used in the stage model.
>
> - If **ToolBarV2** sets [universal attributes](ts-component-general-attributes.md) and [universal events](ts-component-general-events.md), the compilation toolchain additionally generates a **\_\_Common\_\_** node and mounts the universal attributes or universal events on **\_\_Common\_\_** instead of directly applying them to **ToolBarV2**. This may cause the universal attributes or universal events set by developers to take no effect or not meet expectations. Therefore, it is not recommended to set universal attributes and universal events for **ToolBarV2**.
>
> - When the system switches between light and dark modes, the normal toolbar background color does not automatically follow the switch.

## Modules to Import

```ts
import { ToolBarV2 } from '@kit.ArkUI';
```

## Child Components

Not supported


## ToolBarV2

ToolBarV2({toolBarList: ToolBarV2Item\[], activatedIndex?: number, dividerModifier?: DividerModifier, toolBarModifier?: ToolBarV2Modifier, advancedToolBarModifier?: AdvancedToolBarV2Modifier})

Creates a toolbar.

**Decorator**: @ComponentV2

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name                  | Type                                                              | Mandatory| Decorator              | Description                                                          |
| -------------------- | ---------------------------------------------------------------- | -- |---------------------|--------------------------------------------------------------|
| toolBarList          | [ToolBarV2Item](#toolbarv2item)\[]                               | Yes  | @Param<br/>@Require | List of toolbar child items. A maximum of 5 items are displayed; any excess items are collapsed into the "More" item.<br />**Atomic service API:** Since API version 18, this API supports use in atomic services.|
| activatedIndex    | number                                                           | No  | @Param              | Index of the activated child item.<br />Default value: **-1**, indicating that no toolbar child item is in the activated state.<br />Value range: [-1, 4].<br />**Atomic service API:** Since API version 18, this API supports use in atomic services.|
| dividerModifier | [DividerModifier](ts-universal-attributes-attribute-modifier.md#custom-modifier) | No  | @Param              | Attribute of the divider at the top of the toolbar. It can be used to set the divider height, color, and so on. After it is set, a divider of the specified style is displayed at the top of the toolbar.<br />Takes no effect by default.<br />**Atomic service API:** Since API version 18, this API supports use in atomic services.|
| toolBarModifier | [ToolBarV2Modifier](#toolbarv2modifier)                          | No  | @Param              | Toolbar attribute. It can be used to set the toolbar height, background color, padding (which takes effect only when the number of toolbar child items is less than 5), and whether to display the pressed state. After it is set, the toolbar appearance is customized according to the specified style.<br />Takes no effect by default.<br />**Atomic service API:** Since API version 18, this API supports use in atomic services.|
| advancedToolBarModifier | [AdvancedToolBarV2Modifier](#advancedtoolbarv2modifier) | No | @Param | Advanced toolbar attribute. It merges the layout attributes, style configuration, and overflow menu style into a single modifier, and can be used to set the main-axis length, cross-axis length, and layout direction of the toolbar. The main axis refers to the length along the layout direction (the width in horizontal layout), and the cross axis refers to the length perpendicular to the layout direction (the height in horizontal layout). The overflow menu refers to the menu that collapses the remaining child items when the toolbar space is insufficient. The overflow menu button is carried by the child item of [AdvancedToolBarV2Item](#advancedtoolbarv2item) whose **isShowOverflowMenu** is **true**, and the menu style can be set through [overflowMenuStyle](#overflowmenustyle). After it is set, the toolbar appearance is customized according to the specified style, and advanced toolbar features can be used (such as configuring [AdvancedToolBarV2Item](#advancedtoolbarv2item), the overflow menu, and item groups).<br />Takes no effect by default.<br />**Since:** 26.1.0<br />**Model restriction:** This API can only be used in the stage model.<br />**Atomic service API:** Since API version 26.1.0, this API supports use in atomic services. |

## ToolBarV2Item

Defines an item in the toolbar.

**Decorator**: @ObservedV2

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

### Properties

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name                          | Type                                             | Read-Only| Optional| Description                                                                                                                                                                                                                 |
| ---------------------------- | ----------------------------------------------- | -- | -- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| content                      | [ToolBarV2ItemText](#toolbarv2itemtext)         | No | No| Text of the toolbar item.<br>Decorator: @Trace                                                                                                                                                                                                          |
| action                       | [ToolBarV2ItemAction](#toolbarv2itemaction)     | No  | Yes  | Click event of the toolbar item.<br></div>By default, there is no click event.<br>Decorator: @Trace                                                                                                                                                                                      |
| icon                         | [ToolBarV2ItemIconType](#toolbarv2itemicontype) | No  | Yes | Icon of the toolbar item.<br></div>By default, there is no icon.<br>Decorator: @Trace                                                                                                                                                                                        |
| state | [ToolBarV2ItemState](#toolbarv2itemstate) | No | Yes | State of the toolbar item.<br />Default value: **ToolBarV2ItemState.ENABLE**.<br />**Decorator:** @Trace |
| accessibilityText     | [ResourceStr](ts-types.md#resourcestr)          | No  | Yes | Accessibility text of the toolbar item. If a component does not contain text information, it will not be announced by the screen reader when selected. In this case, the screen reader user cannot know which component is selected. To solve this problem, you can set accessibility text for components without text information. When such a component is selected, the screen reader announces the specified accessibility text, informing the user which component is selected.<br></div>Default value: value of **content**<br>Decorator: @Trace                                           |
| accessibilityDescription | [ResourceStr](ts-types.md#resourcestr)          | No | Yes|  Accessible description of the toolbar item. You can provide comprehensive text explanations to help users understand the operation they are about to perform and its potential consequences, especially when these cannot be inferred from the component's attributes and accessibility text alone. If a component contains both text information and the accessible description, the text is announced first and then the accessible description, when the component is selected.<br>Default value: **"Double-tap to activate"**<br>Decorator: @Trace                       |
| accessibilityLevel  | string                                          | No  | Yes | Accessibility level of the toolbar item. Controls whether the current item can be recognized by the accessibility service.<br ></div>Supported values:<br />**"auto"**: The current value is converted to **"yes"**.<br />**"yes"**: The current component can be recognized by the accessibility service.<br />**"no"**: The current component cannot be recognized by the accessibility service.<br />**"no-hide-descendants"**: The current component and all its child components cannot be recognized by the accessibility service.<br />Default value: **"auto"**<br />**Decorator:** @Trace |

### constructor

constructor(options: ToolBarV2ItemOptions)

A constructor used to create a **ToolBarV2Item** instance.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

**Parameters**

| Name      | Type                                           | Mandatory| Description      |
| :------ |:----------------------------------------------| :- | :------- |
| options | [ToolBarV2ItemOptions](#toolbarv2itemoptions) | Yes | Configuration options of the toolbar item.|

## ToolBarV2ItemOptions

Defines the options for initializing a **ToolBarV2Item** object.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name                      | Type                                             | Read-Only| Optional| Description                                                                                                                                                                                                                 |
|:-------------------------| :---------------------------------------------- |:---|:---|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| content                  | [ToolBarV2ItemText](#toolbarv2itemtext)         | No | No | Text of the toolbar item.                                                                                                                                                                                                          |
| action                   | [ToolBarV2ItemAction](#toolbarv2itemaction)     | No | Yes | Click event of the toolbar item.<br>By default, there is no click event.                                                                                                                                                                                           |
| icon                     | [ToolBarV2ItemIconType](#toolbarv2itemicontype) | No | Yes | Icon of the toolbar item.<br>By default, there is no icon.                                                                                                                                                                                            |
| state                    | [ToolBarV2ItemState](#toolbarv2itemstate)       | No  | Yes  | State of the toolbar item.<br>Default value: **ToolBarV2ItemState.ENABLE**.<br>                                                                                                                                                                  |
| accessibilityText        | [ResourceStr](ts-types.md#resourcestr)          | No  | Yes  | Accessibility text, that is, accessible label name, of the toolbar item. If a component does not contain text information, it will not be announced by the screen reader when selected. In this case, the screen reader user cannot know which component is selected. To solve this problem, you can set accessibility text for components without text information. When such a component is selected, the screen reader announces the specified accessibility text, informing the user which component is selected.<br>Default value: value of **content**<br>                                          |
| accessibilityDescription | [ResourceStr](ts-types.md#resourcestr)          | No  | Yes  | Accessible description of the toolbar item. You can provide comprehensive text explanations to help users understand the operation they are about to perform and its potential consequences, especially when these cannot be inferred from the component's attributes and accessibility text alone. If a component contains both text information and the accessible description, the text is announced first and then the accessible description, when the component is selected.<br>Default value: **"Double-tap to activate"**                        |
| accessibilityLevel       | string                                          | No  | Yes  | Accessibility level of the toolbar item, which controls whether the current item can be recognized by the accessibility service.<br ></div>Supported values:<br />**"auto"**: The current value is converted to **"yes"**.<br />**"yes"**: The current component can be recognized by the accessibility service.<br />**"no"**: The current component cannot be recognized by the accessibility service.<br />**"no-hide-descendants"**: The current component and all its child components cannot be recognized by the accessibility service.<br />Default value: **"auto"**<br /> |

## ToolBarV2ItemText

Defines the text of a toolbar item.

**Decorator**: @ObservedV2

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

### Properties

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name                 | Type                                                         | Read-Only| Optional| Description                                                      |
|:--------------------|:------------------------------------------------------------|:---|:---|:---------------------------------------------------------|
| text                | [ResourceStr](ts-types.md#resourcestr)                      | No | No | Text of the toolbar item.<br>Decorator: @Trace                                               |
| color               | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | No | Yes | Font color of the toolbar item.<br>Default value: **$r('sys.color.font_primary')**.<br>Decorator: @Trace      |
| activatedColor | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | No  | Yes  | Font color of the toolbar item in the activated state.<br>Default value: **$r('sys.color.font_emphasize')**.<br>Decorator: @Trace |

### constructor

constructor(options: ToolBarV2ItemTextOptions)

A constructor used to create a **ToolBarV2ItemText** instance.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

**Parameters**

| Name      | Type                                                   | Mandatory| Description        |
| :------ |:------------------------------------------------------| :- | :--------- |
| options | [ToolBarV2ItemTextOptions](#toolbarv2itemtextoptions) | Yes | Configuration options of the text content.|

## ToolBarV2ItemTextOptions

Defines the options for initializing a **ToolBarV2ItemText** object.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name                 | Type                                                         | Read-Only| Optional| Description                                                      |
| :------------------ |:------------------------------------------------------------|:---|:---|:---------------------------------------------------------|
| text                | [ResourceStr](ts-types.md#resourcestr)                      | No | No | Text of the toolbar item.                                               |
| color          | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | No | Yes | Font color of the toolbar item.<br>Default value: **$r('sys.color.font_primary')**.      |
| activatedColor | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | No  | Yes  | Font color of the toolbar item in the activated state.<br>Default value: **$r('sys.color.font_emphasize')**. |

## ToolBarV2ItemAction

type ToolBarV2ItemAction = (index: number) => void

Defines the callback for the click event of a toolbar item.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

**Parameters**

| Name | Type | Mandatory | Description |
|:------|:-------|:---|----|
| index | number | Yes | Index of the toolbar item that triggers the click event. |

## ToolBarV2ItemImage

Defines the icon content of a toolbar item.

**Decorator**: @ObservedV2

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

### Properties

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name                | Type                                                         | Read-Only| Optional| Description                                                      |
|:-------------------|:------------------------------------------------------------|:---|:---| :---------------------------------------------------------|
| src                | [ResourceStr](ts-types.md#resourcestr)                      | No | No|  Icon of the toolbar item.<br>Decorator: @Trace                                               |
| color              | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | No | Yes|  Color of the icon.<br>Default value: **$r('sys.color.icon_primary')**.<br>Decorator: @Trace      |
| activatedColor     | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | No | Yes| Color of the icon when the toolbar item is activated.<br>Default value: **$r('sys.color.icon_emphasize')**.<br>Decorator: @Trace|

### constructor

constructor(options: ToolBarV2ItemImageOptions)

A constructor used to create a **ToolBarV2ItemImage** instance.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

**Parameters**

| Name      | Type                                                   | Mandatory| Description        |
| :------ | :------------------------------------------------------ | :- | :--------- |
| options | [ToolBarV2ItemImageOptions](#toolbarv2itemimageoptions) | Yes | Configuration options for the icon content of the toolbar item.|

## ToolBarV2ItemImageOptions

Defines the options for initializing a **ToolBarV2ItemImage** object.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name                 | Type                                                         | Read-Only| Optional| Description                                                      |
|:--------------------|:------------------------------------------------------------|:---|:---|:---------------------------------------------------------|
| src                 | [ResourceStr](ts-types.md#resourcestr)                      | No | No | Icon of the toolbar item.                                               |
| color               | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | No | Yes | Color of the icon.<br>Default value: **$r('sys.color.icon_primary')**.      |
| activatedColor | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | No | Yes | Color of the icon when the toolbar item is activated.<br>Default value: **$r('sys.color.icon_emphasize')**.|

## ToolBarV2SymbolGlyph

Defines the symbol icon options.

**Decorator**: @ObservedV2

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

### Attributes

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name        | Type                                                                   | Read-Only | Optional | Description                                                                                   |
| :-------- | :------------------------------------------------------------------- |:---|:---|  :----------------------------------------------------------------------------------- |
| normal    | [SymbolGlyphModifier](ts-universal-attributes-attribute-symbolglyphmodifier.md#symbolglyphmodifier) | No  | No  | Normal style of the toolbar symbol icon.<br>Decorator: @Trace   |
| activated | [SymbolGlyphModifier](ts-universal-attributes-attribute-symbolglyphmodifier.md#symbolglyphmodifier) | No  | Yes  | Activated style of the toolbar symbol icon.<br>Default value:<br>**fontColor**: **\$r('sys.color.icon\_emphasize')**, **fontSize**: **24vp**<br>Decorator: @Trace |

### constructor

constructor(options: ToolBarV2SymbolGlyphOptions)

A constructor used to create a **ToolBarV2SymbolGlyph** object.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

**Parameters**

| Name | Type                                                        | Mandatory | Description          |
| :------ | :---------------------------------------------------------- | :- | :---------- |
| options | [ToolBarV2SymbolGlyphOptions](#toolbarv2symbolglyphoptions) | Yes  | Configuration options of the symbol icon. |

## ToolBarV2SymbolGlyphOptions

Defines the attributes of the symbol icon.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name        | Type                                                                   | Read-Only | Optional | Description                                                                                   |
| --------- | -------------------------------------------------------------------- | -- | -- | ------------------------------------------------------------------------------------ |
| normal    | [SymbolGlyphModifier](ts-universal-attributes-attribute-symbolglyphmodifier.md#symbolglyphmodifier) | No | No  | Normal style of the toolbar symbol icon.   |
| activated | [SymbolGlyphModifier](ts-universal-attributes-attribute-symbolglyphmodifier.md#symbolglyphmodifier) | No | Yes  | Activated style of the toolbar symbol icon.<br>Default value:<br>fontColor: \$r('sys.color.icon\_emphasize'), fontSize: 24vp |

## ToolBarV2ItemIconType

type ToolBarV2ItemIconType = ToolBarV2ItemImage | ToolBarV2SymbolGlyph

Defines the union type for the icon content of a toolbar item.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Type                                           | Description           |
|:----------------------------------------------| :------------ |
| [ToolBarV2ItemImage](#toolbarv2itemimage)     | Type for defining a common icon.    |
| [ToolBarV2SymbolGlyph](#toolbarv2symbolglyph) | Type for defining a symbol icon.|

## ToolBarV2ItemState

Enumerates the states of the toolbar item.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name       | Value | Description              |
| -------- | - | --------------- |
| ENABLE   | 1 | The toolbar item is enabled.  |
| DISABLE  | 2 | The toolbar item is disabled.   |
| ACTIVATE | 3 | The toolbar item is activated. |

## ToolBarV2Modifier

Provides methods for setting the toolbar height (**height**), background color (**backgroundColor**), left and right padding (**padding**, which takes effect only when the number of items is fewer than five), and whether to display the pressed state effect (**stateEffect**).

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

### backgroundColor

backgroundColor(backgroundColor: ColorMetrics): ToolBarV2Modifier

Sets the background color of the toolbar. This method can be called for custom drawing.


**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

**Parameters**

| Name            | Type                                                         | Mandatory| Description                                                               |
| --------------- |-------------------------------------------------------------| -- | ----------------------------------------------------------------- |
| backgroundColor | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | Yes | Toolbar background color<br>Default value: **\$r('sys.color.ohos\_id\_color\_toolbar\_bg')**|

**Return value**

| Type                                     | Description                                     |
|-----------------------------------------|-----------------------------------------|
| [ToolBarV2Modifier](#toolbarv2modifier) | **ToolBarV2Modifier** object after setting the background color, which can be used for chained calls to further customize the toolbar style. |

### padding

padding(padding: LengthMetrics): ToolBarV2Modifier

Sets the left and right padding of the toolbar. This method can be called for custom drawing.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

**Parameters**

| Name    | Type                                                           | Mandatory| Description                                                                 |
| ------- |---------------------------------------------------------------| -- | ------------------------------------------------------------------- |
| padding | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | Yes | Left and right padding of the toolbar. This takes effect only when the number of items is fewer than 5; otherwise, the setting is invalid.<br />Default unit: vp.<br />When the number of items is fewer than 5, the default left and right padding of the toolbar is 24 vp. When the number of items reaches or exceeds 5, the default left and right padding of the toolbar is 0 vp. |

**Return value**

| Type                                      | Description                              |
|-----------------------------------------|---------------------------------|
| [ToolBarV2Modifier](#toolbarv2modifier) | **ToolBarV2Modifier** object with the padding set, which can be used for chained calls to further customize the toolbar style. |
### height

height(height: LengthMetrics): ToolBarV2Modifier

Sets the height of the toolbar. This method can be called for custom drawing. This height does not include the divider height.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

**Parameters**

| Name   | Type                                                                | Mandatory| Description                               |
| ------ | ------------------------------------------------------------------ | -- | --------------------------------- |
| height | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | Yes | Toolbar height.<br />Default unit: vp.<br />The toolbar height defaults to 56 vp (excluding the divider). |

**Return value**

| Type                                     | Description                            |
|-----------------------------------------|--------------------------------|
| [ToolBarV2Modifier](#toolbarv2modifier) | **ToolBarV2Modifier** object after setting the height, which can be used for chained calls to other methods to further customize the toolbar style. |

### stateEffect

stateEffect(stateEffect: boolean): ToolBarV2Modifier

Sets whether to display the pressed state effect.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

**Parameters**

| Name        | Type     | Mandatory| Description                                                    |
| ----------- | ------- | -- |--------------------------------------------------------|
| stateEffect | boolean | Yes | Whether to display the pressed state effect on the toolbar.<br>**true**: Display the pressed state effect.<br>**false**: Do not display the pressed state effect.<br> Default value: **true**|

**Return value**

| Type                                     | Description                                 |
|-----------------------------------------|-------------------------------------|
| [ToolBarV2Modifier](#toolbarv2modifier) | **ToolBarV2Modifier** object with the pressed state effect set, which can be used for chained calls to other methods to further customize the toolbar style. |

## ToolBarV2ItemPlacement

Enumerates the placement positions of toolbar items.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name      | Value| Description             |
| -------- | - | --------------- |
| MAIN      | 0 | Middle area (default). Used for the primary toolbar actions displayed in the main content area. |
| LEADING   | 1 | Leading half. Used for the primary actions placed before the main content.           |
| TRAILING  | 2 | Trailing half. Used for the secondary or overflow actions placed after the main content.      |

**Example**

See the example of the [AdvancedToolBarV2Item](#advancedtoolbarv2item) API.

## AdvancedToolBarV2Item

Defines an advanced toolbar item, which inherits from [ToolBarV2Item](#toolbarv2item) and extends it with advanced layout capabilities, including support for custom builders, placement, display priority, activated background color, item size, dividers, text visibility, overflow menu, and sub-item grouping.

Sub-items with the same non-empty [groupID](#advancedtoolbarv2itemparams) form a group. Group-level configuration (placement) is read from the first sub-item in the array that carries the **groupID**.

**Since:** 26.1.0

**Decorator**: @ObservedV2

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

### Attributes

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.


| Name       | Type                                                                  | Read-Only| Optional| Description                                                                                  |
| :-------- | :------------------------------------------------------------------- |:---|:---|  :----------------------------------------------------------------------------------- |
| builder                  | [CustomBuilder](ts-types.md#custombuilder8)       | No   | Yes   | Custom content builder of the toolbar item. After it is set, the text and icon take no effect.<br />Default value: **undefined**.<br />When the value is undefined, the custom builder is not used, and the text and icon take effect normally.<br />Decorator: @Trace                                                                                                          |
| placement                | [ToolBarV2ItemPlacement](#toolbarv2itemplacement) | No   | Yes   | Placement position of the toolbar item.<br />Default value: **ToolBarV2ItemPlacement.MAIN**.<br />Decorator: @Trace                                                                                                                              |
| displayPriority          | number                                            | No   | Yes   | Display priority of the toolbar item in the layout container. A larger value indicates a higher priority. When toolbar space is insufficient, items with lower display priority are collapsed into the overflow menu first; when the value is 0, the item is always collapsed into the overflow menu; when the value is negative or non-finite, it is treated as the default value.<br />Value range: [0, +∞).<br />Default value: **1**.<br />Decorator: @Trace                                                                                               |
| activatedBackgroundColor | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | No | Yes | Background color of the child item in the activated state ([ACTIVATE](#toolbarv2itemstate)). It takes effect when the item is rendered with only an icon; when the item renders both an icon and text, this attribute is ignored without error. When not specified, it is transparent by default. It is recommended to use $r('sys.color.comp_background_emphasize').<br />Default value: **Color.Transparent**.<br />Decorator: @Trace |
| id                       | string                                            | No   | Yes   | Unique identifier of the toolbar item.<br />Default value: **undefined**.<br />When the value is **undefined**, no unique identifier is set.<br />Decorator: @Trace                                                                                                                                                                        |
| itemSize                 | [Size](../js-apis-arkui-graphics.md#size)          | No   | Yes   | Size of the toolbar item (width × height).<br />Horizontal direction: 56vp (width) × 48vp (height); vertical direction: 48vp (width) × 56vp (height).<br />Default value: main axis 56vp × cross axis 48vp.<br />Decorator: @Trace                                                              |
| isShowSeparator          | boolean                                           | No   | Yes   | Whether to display a divider after this item. **true** indicates that a divider is displayed after this item (not displayed after the last toolbar item); **false** indicates that no divider is displayed after this item.<br />Default value: **false**.<br />Decorator: @Trace                                                                                          |
| isShowText               | boolean                                           | No   | Yes   | Whether to display the text content of the item. **true** indicates that the text content of the item is displayed; **false** indicates that the text specified by **content** is not displayed, but **content** is still used for accessibility and overflow menu recognition. It is used in icon-only display scenarios.<br />Default value: **true**.<br />Decorator: @Trace                                   |
| titleConfigs             | [ToolBarV2TitleConfigs](#toolbarv2titleconfigs) | No   | Yes   | Advanced toolbar title configuration. After it is set, this item serves only as a configuration carrier for the title, is no longer rendered as a normal item, and takes effect only in horizontal layout; when used as a title carrier, the required field **content** still needs to be passed, but this content is not rendered as item text. It is recommended to set **titleConfigs** on only one item (when multiple are set at the same time, only one title takes effect).<br />Default value: **undefined**.<br />When the value is **undefined**, this item is not rendered as a title.<br />Decorator: @Trace |
| isShowOverflowMenu       | boolean                                           | No   | Yes   | Whether to use this item as the toolbar overflow menu button. **true** indicates that this item serves as the overflow menu button, is displayed when there are collapsed items, and the overflow menu pops up when clicked; **false** indicates that it does not serve as the overflow menu button.<br />When the icon of this item is [ToolBarV2SymbolGlyph](#toolbarv2symbolglyph), it is used as the button icon; otherwise, the default more icon is displayed. When serving as the overflow menu button, the **action** of this item takes no effect.<br />It is recommended to set it on only one item whose [ToolBarV2ItemPlacement](#toolbarv2itemplacement) is **TRAILING**.<br />Default value: **false**.<br />Decorator: @Trace |
| groupID                  | string                                            | No   | Yes   | Group identifier. Items with the same non-empty **groupID** are rendered as one visible group. The group-level configuration carries this from the first item in the array.<br />Default value: **undefined**.<br />When the value is **undefined**, this item does not participate in grouping.<br />Decorator: @Trace                                                              |
| groupStyle               | [ToolBarV2ItemGroupStyle](#toolbarv2itemgroupstyle) | No   | Yes   | Style configuration of the group to which the item belongs. The value on the first item with the same **groupID** that sets **groupStyle** takes effect, and the values on subsequent items with the same **groupID** are ignored.<br />Default value: **undefined**.<br />When the value is **undefined**, no group style configuration is set.<br />Decorator: @Trace                                                                                  |

### constructor

constructor(params: AdvancedToolBarV2ItemParams)

Constructor of **AdvancedToolBarV2Item**.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

**Parameters**

| Name    | Type                                                       | Mandatory| Description         |
| :------ | :---------------------------------------------------------- | :- | :---------- |
| params  | [AdvancedToolBarV2ItemParams](#advancedtoolbarv2itemparams) | Yes   | Configuration options of the toolbar item. |

**Example**

This example enables the advanced toolbar feature by setting [AdvancedToolBarV2Modifier](#advancedtoolbarv2modifier), and uses [AdvancedToolBarV2Item](#advancedtoolbarv2item) to configure the placement ([ToolBarV2ItemPlacement](#toolbarv2itemplacement)) (**LEADING**/**MAIN**/**TRAILING**) and **groupID** grouping, demonstrating the placement effect of items in different areas and the grouped display.

```ts
import {
  AdvancedToolBarV2Item, AdvancedToolBarV2Modifier, ToolBarV2ItemPlacement, ToolBarV2ItemText,
  ToolBarV2ItemImage, ToolBarV2, LengthMetrics
} from '@kit.ArkUI';

@Entry
@ComponentV2
struct Index {
  @Local toolbarList: AdvancedToolBarV2Item[] = [];
  private advancedToolBarModifier: AdvancedToolBarV2Modifier =
    new AdvancedToolBarV2Modifier().mainAxisLength(LengthMetrics.vp(350));

  aboutToAppear() {
    // Group 1: items with the same groupID form one visible group.
    // Middle area (default): the main operations displayed in the main content area.
    this.toolbarList.push(
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'Copy' }),
        icon: new ToolBarV2ItemImage({ src: $r('sys.media.ohos_ic_public_copy') }),
        groupID: 'group1',
        action: () => {
        },
      })
    );
    this.toolbarList.push(
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'Paste' }),
        icon: new ToolBarV2ItemImage({ src: $r('sys.media.ohos_ic_public_paste') }),
        groupID: 'group1',
        action: () => {
        },
      })
    );
    // Leading half: operations placed before the main content.
    this.toolbarList.push(
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'Select all' }),
        icon: new ToolBarV2ItemImage({ src: $r('sys.media.ohos_ic_public_select_all') }),
        placement: ToolBarV2ItemPlacement.LEADING,
        action: () => {
        },
      })
    );
    // Trailing half: operations placed after the main content.
    this.toolbarList.push(
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'Share' }),
        icon: new ToolBarV2ItemImage({ src: $r('sys.media.ohos_ic_public_share') }),
        placement: ToolBarV2ItemPlacement.TRAILING,
        action: () => {
        },
      })
    );
  }

  build() {
    Row() {
      Stack() {
        Column() {
          ToolBarV2({
            advancedToolBarModifier: this.advancedToolBarModifier,
            toolBarList: this.toolbarList,
          })
        }
      }
      .backgroundColor('#F0FAFF')
      .align(Alignment.Bottom)
      .width('100%')
      .height('50%')
      .padding({ bottom: 10 })
    }
  }
}
```

<!--Del--> <!--DelEnd-->

## AdvancedToolBarV2ItemParams

Used to construct an **AdvancedToolBarV2Item** object. It inherits from [ToolBarV2ItemOptions](#toolbarv2itemoptions) and extends it with advanced fields.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name                     | Type                                              | Read-Only | Optional | Description                                                                                                                                                                                                                  |
| :----------------------- | :------------------------------------------------ | :--- | :--- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| builder                  | [CustomBuilder](ts-types.md#custombuilder8)       | No   | Yes   | Custom content builder of the toolbar item. After it is set, the text and icon take no effect.<br />Default value: **undefined**.<br />When the value is undefined, the custom builder is not used, and the text and icon take effect normally.                                                                                                                                  |
| placement                | [ToolBarV2ItemPlacement](#toolbarv2itemplacement) | No   | Yes   | Placement position of the toolbar item.<br />Default value: **ToolBarV2ItemPlacement.MAIN**.                                                                                                                                                     |
| displayPriority          | number                                            | No   | Yes   | Display priority of the toolbar item in the layout container. A larger value indicates a higher priority. When toolbar space is insufficient, items with lower display priority are collapsed into the overflow menu first. When the value is 0, the item is always collapsed into the overflow menu. When the value is negative or non-finite, it is treated as the default value.<br />Value range: [0, +∞).<br />Default value: **1**.                                                                                                                       |
| activatedBackgroundColor | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | No | Yes | Background color of the child item in the activated state ([ACTIVATE](#toolbarv2itemstate)). It takes effect when the item is rendered as an icon only. When the item renders both an icon and text, this attribute is ignored without reporting an error. When not specified, it is transparent by default. It is recommended to use $r('sys.color.comp_background_emphasize').<br />Default value: **Color.Transparent**.                                 |
| id                       | string                                            | No   | Yes   | Unique identifier of the toolbar item.<br />Default value: **undefined**.<br />When the value is **undefined**, no unique identifier is set.                                                                                                                                                                       |
| itemSize                 | [Size](../js-apis-arkui-graphics.md#size)          | No   | Yes   | Size of the toolbar item (width × height).<br />Horizontal direction: 56vp (width) × 48vp (height); vertical direction: 48vp (width) × 56vp (height).<br />Default value: main axis 56vp × cross axis 48vp.                                                                                  |
| isShowSeparator          | boolean                                           | No   | Yes   | Whether to display a divider after this item. **true** indicates that a divider is displayed after this item (not displayed after the last toolbar item); **false** indicates that no divider is displayed after this item.<br />Default value: **false**.                                                                                                            |
| isShowText               | boolean                                           | No   | Yes   | Whether to display the text content of the item. **true** indicates that the text content of the item is displayed; **false** indicates that the text specified by **content** is not displayed, but **content** is still used for accessibility and overflow menu identification.<br />Default value: **true**.                                                |
| titleConfigs             | [ToolBarV2TitleConfigs](#toolbarv2titleconfigs) | No   | Yes   | Advanced toolbar title configuration. After it is set, this item serves only as the configuration carrier of the title and is no longer rendered as a normal item. It takes effect only in horizontal layout. When used as a title carrier, the required field content still needs to be passed, but this content is not rendered as item text. It is recommended to set **titleConfigs** on only one item (when multiple are set at the same time, only one title takes effect).<br />Default value: **undefined**.<br />When the value is **undefined**, this item is not rendered as a title. |
| isShowOverflowMenu       | boolean                                           | No   | Yes   | Whether to use this item as the toolbar overflow menu button. **true** indicates that this item serves as the overflow menu button, which is displayed when there are collapsed items and pops up the overflow menu when clicked; **false** indicates that it does not serve as the overflow menu button.<br />When the icon of this item is [ToolBarV2SymbolGlyph](#toolbarv2symbolglyph), it is used as the button icon; otherwise, the default more icon is displayed. When used as the overflow menu button, the **action** of this item takes no effect.<br />It is recommended to set it on only one item whose [ToolBarV2ItemPlacement](#toolbarv2itemplacement) is **TRAILING**.<br />Default value: **false**. |
| groupID                  | string                                            | No   | Yes   | Group identifier. Items with the same non-empty **groupID** are rendered as one visible group. The group-level configuration carries this from the first item with this groupID in the array.<br />Default value: **undefined**.<br />When the value is undefined, this item does not participate in grouping.                                                                                                                                   |
| groupStyle               | [ToolBarV2ItemGroupStyle](#toolbarv2itemgroupstyle) | No   | Yes   | Style configuration of the group to which the item belongs. The value on the first item with the same **groupID** on which **groupStyle** is set takes effect, and the values on subsequent items with the same **groupID** are ignored.<br />Default value: **undefined**.<br />When the value is **undefined**, no group style configuration is set.                                                                                  |

## ToolBarV2TitleConfigs

Defines the title configuration of an advanced toolbar. After it is set, the item carrying this configuration serves only as the configuration carrier of the title and is no longer rendered as a normal item.

When toolbar space is insufficient, the title width is compressed first; when space is still insufficient, items are collapsed into the overflow menu in ascending order of **displayPriority**. The title takes effect only in horizontal layout (when direction is [Axis](ts-appendix-enums.md#axis).Horizontal). When no subtitle is configured, the title is displayed on a single line; when a subtitle (**subTitleContent**) is configured, the main title is displayed on the upper line and the subtitle on the lower line, and the subtitle follows the **placement** and **visible** of the title. Both the main title and the subtitle are displayed on a single line, and are displayed with an ellipsis when the available width is exceeded.

> **NOTE**
>
> - A normal item refers to an item that is rendered as a button in the toolbar based on its own **content**, **icon**, or **builder**, is clickable, and participates in collapse and overflow menu collection. When used as a title carrier, the item does not display the **content** text or **icon**, does not respond to the **action** click event, and does not participate in collapse and overflow menu collection; item-level fields such as **state**, **builder**, **itemSize**, **isShowSeparator**, **isShowText**, **activatedBackgroundColor**, **displayPriority**, **isShowOverflowMenu**, **accessibilityText**, **accessibilityDescription**, and **accessibilityLevel** all take no effect.
> - The title area is determined by **titleConfigs.placement**, and the default value is **ToolBarV2ItemPlacement.LEADING**; the placement of the carrying item itself takes no effect.
> - **content** is a required field of **ToolBarV2ItemOptions**. It still needs to be passed when used as a title carrier, but the passed content is not rendered as item text; the title text is determined by **titleConfigs.content**.
> - The title and the overflow menu button are not collapsible items by default and are not collapsed or hidden; when space is extremely insufficient, the two may overlap. The display effect can be ensured by reducing **titleConfigs.style.minLength** or setting **titleConfigs.visible** to **false** to hide the title.

**Since:** 26.1.0

**Decorator**: @ObservedV2

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

### Attributes

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name      | Type                                              | Read-Only | Optional | Description                                                                                                                                                                        |
| :-------- | :------------------------------------------------ | :--- | :--- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| content   | [ResourceStr](ts-types.md#resourcestr)            | No   | No   | Text content of the toolbar title.<br />When the value is **undefined**, an empty string, a whitespace-only string, or when resource parsing fails, the subtitle is not displayed and the title falls back to a single-line layout.<br />Decorator: @Trace                                                                                                        |
| subTitleContent | [ResourceStr](ts-types.md#resourcestr) | No   | Yes   | Subtitle text content displayed below the title.<br />Default value: **undefined**.<br />When the value is **undefined**, an empty string, a whitespace-only string, or resource parsing fails, the subtitle is not displayed, and the title falls back to a single-line layout.|
| placement | [ToolBarV2ItemPlacement](#toolbarv2itemplacement) | No   | Yes   | Area where the title is located.<br />Default value: **ToolBarV2ItemPlacement.LEADING**.<br />Decorator: @Trace |
| visible   | boolean                                           | No   | Yes   | Whether to display the title. The value **true** indicates displayed; the value **false** indicates not displayed, and no layout space is occupied.<br />Default value: **true**.<br />Decorator: @Trace                                                                    |
| style     | [ToolBarV2TitleStyle](#toolbarv2titlestyle)       | No   | Yes   | Style of the title.<br />Default value: **undefined**.<br />When the value is **undefined**, the default style is used.<br />Decorator: @Trace                                                                              |
| subTitleStyle | [ToolBarV2TitleStyle](#toolbarv2titlestyle) | No   | Yes   | Style of the subtitle.<br />Default value: **undefined**.<br />When the value is **undefined**, the default subtitle style is used: **fontSize** defaults to 14fp, **fontColor** defaults to $r('sys.color.font_secondary'), **fontWeight** defaults to **FontWeight.Regular**; **minLength** takes no effect on the subtitle.<br />Decorator: @Trace |

### constructor

constructor(options?: ToolBarV2TitleOptions)

Constructor of **ToolBarV2TitleConfigs**.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

**Parameters**

| Name | Type                                            | Mandatory | Description               |
| :------------- | :---------------------------------------------- | :------- | :------------------------ |
| options        | [ToolBarV2TitleOptions](#toolbarv2titleoptions) | No       | Toolbar title configuration information. |

## ToolBarV2TitleOptions

Constructs a **ToolBarV2TitleConfigs** object.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name | Type | Read-Only | Optional | Description |
| :-------- | :------------------------------------------------ | :--- | :--- | :-------------------------------------------------------------------------- |
| content | [ResourceStr](ts-types.md#resourcestr) | No | Yes | Text content of the toolbar title.<br />Default value: empty string.<br />When the value is **undefined**, an empty string, a whitespace-only string, or when resource parsing fails, the subtitle is not displayed and the title falls back to a single-line layout. |
| subTitleContent | [ResourceStr](ts-types.md#resourcestr) | No | Yes | Subtitle text content displayed below the title.<br />Default value: **undefined**.<br />When the value is **undefined**, an empty string, a whitespace-only string, or resource parsing fails, the subtitle is not displayed and the title falls back to a single-line layout. |
| placement | [ToolBarV2ItemPlacement](#toolbarv2itemplacement) | No | Yes | Area where the title is located.<br />Default value: **ToolBarV2ItemPlacement.LEADING**. |
| visible | boolean | No | Yes | Whether to display the title. The value true indicates that the title is displayed; the value false indicates that the title is not displayed and does not occupy layout space.<br />Default value: **true**. |
| style | [ToolBarV2TitleStyle](#toolbarv2titlestyle) | No | Yes | Style of the title.<br />Default value: **undefined**.<br />When the value is **undefined**, the default style is used. |
| subTitleStyle | [ToolBarV2TitleStyle](#toolbarv2titlestyle) | No | Yes | Style of the subtitle.<br />Default value: **undefined**.<br />When the value is **undefined**, the default subtitle style is used: **fontSize** defaults to **14fp**, **fontColor** defaults to $r('sys.color.font_secondary'), and **fontWeight** defaults to **FontWeight.Regular**. **minLength** takes no effect on the subtitle. |

## ToolBarV2TitleStyle

Defines the style of the advanced toolbar title. This style class is used for both the main title (**style**) and the subtitle (**subTitleStyle**).

**Since:** 26.1.0

**Decorator**: @ObservedV2

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

### Attributes

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name                     | Type                                              | Read-Only | Optional | Description                                                                                                                                                                                                                  |
| :----------------------- | :------------------------------------------------ | :--- | :--- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| fontSize   | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | No   | Yes   | Font size of the title.<br>Default unit: vp.<br>The default font size of the title is 20fp, and the default font size of the subtitle is 14fp.<br>Decorator: @Trace                                                          |
| fontColor  | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12)   | No   | Yes   | Font color of the title.<br>Default value: **$r('sys.color.font_primary')**.<br>Decorator: @Trace                                            |
| fontWeight | [FontWeight](ts-appendix-enums.md#fontweight)                 | No   | Yes   | Font weight of the title.<br>The default font weight of the title is **FontWeight.Bold**, and the default font weight of the subtitle is **FontWeight.Regular**.<br>Decorator: @Trace                                                        |
| minLength  | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | No   | Yes   | Minimum width of the title.<br>Default unit: vp.<br>Prioritize compressing the title width when toolbar space is insufficient, down to this value.<br>Default value: **48vp**.<br>Decorator: @Trace        |

### constructor

constructor(options?: ToolBarV2TitleStyleOptions)

Constructor of **ToolBarV2TitleStyle**.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

**Parameters**

| Name   | Type                                                            | Mandatory | Description         |
| :------- | :-------------------------------------------------------------- | :--- | :----------- |
| options | [ToolBarV2TitleStyleOptions](#toolbarv2titlestyleoptions) | No   | Title style information. |

## ToolBarV2TitleStyleOptions

Constructs a **ToolBarV2TitleStyle** object.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name       | Type                                                          | Read-Only | Optional | Description                                                       |
| :--------- | :------------------------------------------------------------ | :--- | :--- | :--------------------------------------------------------- |
| fontSize   | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | No   | Yes  | Font size of the title.<br />Default unit: vp.<br />The default font size of the title is 20fp, and the default font size of the subtitle is 14fp.               |
| fontColor  | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12)   | No   | Yes  | Font color of the title.<br />Default value: **$r('sys.color.font_primary')**. |
| fontWeight | [FontWeight](ts-appendix-enums.md#fontweight)                 | No   | Yes  | Font weight of the title.<br />The default font weight of the title is **FontWeight.Bold**, and the default font weight of the subtitle is **FontWeight.Regular**.              |
| minLength  | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | No   | Yes  | Minimum width of the title.<br />Default unit: vp.<br />Prioritize compressing the title width when toolbar space is insufficient, compressing it to at least this value.<br />Default value: **48vp**.               |

## ToolBarV2OverflowMenuStyle

Defines the style of the overflow menu of an advanced toolbar. The overflow menu is used to collapse items when toolbar space is insufficient, and the menu items are arranged by **displayPriority** in descending order.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name                     | Type                                              | Read-Only | Optional | Description                                                                                                                                                                                                                  |
| :----------------------- | :------------------------------------------------ | :--- | :--- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| font                 | [Font](ts-types.md#font)                                                               | No   | Yes   | Font style of the overflow menu.<br />Default value: **{ weight: FontWeight.Medium }**.                                                                            |
| fontColor            | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12)                            | No   | Yes   | Font color of the overflow menu.<br />Default value: **$r('sys.color.font_primary')**.                                                                              |
| radius               | [Dimension](ts-types.md#dimension10) \| [BorderRadiuses](ts-types.md#borderradiuses9) | No   | Yes   | Corner radius of the overflow menu.<br />Default value: **16vp**.                                                                                                      |
| menuItemDivider      | [DividerStyleOptions](ts-types.md#dividerstyleoptions12)                               | No   | Yes   | Divider style between menu items in the overflow menu.<br />Default value: { strokeWidth: 0.5vp, startMargin: 0, endMargin: 0, color: $r('sys.color.comp_divider') }.     |
| menuItemGroupDivider | [DividerStyleOptions](ts-types.md#dividerstyleoptions12)                               | No   | Yes   | Divider style of the menu item group in the overflow menu. When this attribute is set and there are collapsed items with a **groupID**, the overflow menu items are rendered by group (**MenuItemGroup**) based on the **groupID** of the toolbar child items, and this style applies to the top and bottom dividers of each group. When it is not set or there are no collapsed items with a **groupID**, the menu items are displayed in a flat layout without group dividers.<br />Default value: not set, and group dividers are not displayed.                                                                |

## ToolBarV2ResizeMode

Elastic resize mode of a toolbar zone, used to configure the resize policy of the leading, main, and trailing zones when the available space changes.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Value | Description |
| ---- | -- | ---- |
| NONE | 0 | Elastic resize is disabled. |
| ENABLED | 1 | All resizable sides of the zone are enabled for elastic resize. |
| START_PREFERRED | 2 | When both sides allow elastic resize, the start side is preferred. |
| END_PREFERRED | 3 | When both sides allow elastic resize, the end side is preferred. |

## ToolBarV2ResizeConfigsOptions

Constructor parameters for the toolbar elastic resize configuration, used to construct a **ToolBarV2ResizeConfigs** instance.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| leading | [ToolBarV2ResizeMode](#toolbarv2resizemode) | No | Yes | Resize configuration of the leading zone.<br/>Default value: ToolBarV2ResizeMode.NONE.<br/>Invalid values are treated as the default value. |
| main | [ToolBarV2ResizeMode](#toolbarv2resizemode) | No | Yes | Resize configuration of the main zone.<br/>Default value: ToolBarV2ResizeMode.NONE.<br/>Invalid values are treated as the default value. |
| trailing | [ToolBarV2ResizeMode](#toolbarv2resizemode) | No | Yes | Resize configuration of the trailing zone.<br/>Default value: ToolBarV2ResizeMode.NONE.<br/>Invalid values are treated as the default value. |

## ToolBarV2ResizeConfigs

Elastic resize configuration of toolbar zones. The resize modes of the leading, main, and trailing zones can be set separately.

**Since:** 26.1.0

**Decorator**: @ObservedV2

**System capability**: SystemCapability.ArkUI.ArkUI.Full

### Attributes

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| leading | [ToolBarV2ResizeMode](#toolbarv2resizemode) | No | Yes | Resize configuration of the leading zone.<br/>Default value: ToolBarV2ResizeMode.NONE.<br/>Invalid values are treated as the default value.<br/>**Decorator**: @Trace |
| main | [ToolBarV2ResizeMode](#toolbarv2resizemode) | No | Yes | Resize configuration of the main zone.<br/>Default value: ToolBarV2ResizeMode.NONE.<br/>Invalid values are treated as the default value.<br/>**Decorator**: @Trace |
| trailing | [ToolBarV2ResizeMode](#toolbarv2resizemode) | No | Yes | Resize configuration of the trailing zone.<br/>Default value: ToolBarV2ResizeMode.NONE.<br/>Invalid values are treated as the default value.<br/>**Decorator**: @Trace |

### constructor

constructor(options?: ToolBarV2ResizeConfigsOptions)

Constructs a **ToolBarV2ResizeConfigs** instance.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| options | [ToolBarV2ResizeConfigsOptions](#toolbarv2resizeconfigsoptions) | No | Constructor parameters for the toolbar elastic resize configuration. Default value: undefined, which means the default value of each property is used when this parameter is not passed. |

## AdvancedToolBarV2Modifier

AdvancedToolBarV2Modifier is the advanced modifier of **ToolBarV2**. It merges layout attributes, style configuration, and overflow menu style into a single modifier class, and provides methods for setting the toolbar main-axis length (**mainAxisLength**), cross-axis length (**crossAxisLength**), layout direction (**direction**), style configuration (**style**), and overflow menu style (**overflowMenuStyle**). The methods support chained calls.

**Since:** 26.1.0

**Decorator**: @ObservedV2

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

### mainAxisLength

mainAxisLength(value: LengthMetrics): AdvancedToolBarV2Modifier

Sets the toolbar length along the layout direction.

Horizontal direction: controls the width. Vertical direction: controls the height.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

**Parameters**

| Name | Type                                                            | Mandatory | Description                                 |
| ------ | --------------------------------------------------------------- | :--- | ------------------------------------ |
| value  | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | Yes   | Length along the layout direction.<br />Default unit: vp. |

**Return value**

| Type                                                     | Description                                       |
| -------------------------------------------------------- | ------------------------------------------ |
| [AdvancedToolBarV2Modifier](#advancedtoolbarv2modifier) | Modifier object, which can be used for chained calls to other methods. |

### crossAxisLength

crossAxisLength(value: LengthMetrics): AdvancedToolBarV2Modifier

Sets the width of the toolbar perpendicular to the layout direction.

Horizontal direction: controls the height. Vertical direction: controls the width. When not set, the cross axis adapts to the content.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

**Parameters**

| Name | Type                                                            | Mandatory | Description                           |
| ------ | --------------------------------------------------------------- | :--- | ------------------------------ |
| value  | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | Yes   | Width value perpendicular to the layout direction.<br />Default unit: vp. |

**Return value**

| Type                                                     | Description                                       |
| -------------------------------------------------------- | ------------------------------------------ |
| [AdvancedToolBarV2Modifier](#advancedtoolbarv2modifier) | Modifier object, which can be used for chained calls to other methods. |

### direction

direction(value: Axis): AdvancedToolBarV2Modifier

Sets the layout direction of the toolbar. If this API is not called, the default value is Axis.Horizontal.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

**Parameters:**

| Name | Type                               | Mandatory | Description                           |
| ------ | ---------------------------------- | :--- | ------------------------------ |
| value  | [Axis](ts-appendix-enums.md#axis) | Yes   | Layout direction. In horizontal layout (**Axis.Horizontal**), items are arranged in rows; in vertical layout (**Axis.Vertical**), items are arranged in columns. |

**Return value**

| Type                                                     | Description                                       |
| -------------------------------------------------------- | ------------------------------------------ |
| [AdvancedToolBarV2Modifier](#advancedtoolbarv2modifier) | Modifier object, which can be used for chained calls to other methods. |

### overflowMenuStyle

overflowMenuStyle(menuStyle: ToolBarV2OverflowMenuStyle): AdvancedToolBarV2Modifier

Sets the style of the toolbar overflow menu. If this API is not used, the overflow menu uses the system default style.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

**Parameters**

| Name | Type                                                      | Mandatory | Description             |
| :------------- | :-------------------------------------------------------- | :------- | :---------------------- |
| menuStyle      | [ToolBarV2OverflowMenuStyle](#toolbarv2overflowmenustyle) | Yes      | Style of the overflow menu. |

**Return value**

| Type                                                     | Description                                       |
| -------------------------------------------------------- | ------------------------------------------------- |
| [AdvancedToolBarV2Modifier](#advancedtoolbarv2modifier) | Modifier object, which can be used for chained calls to other methods. |

**Example**

See the example of the [AdvancedToolBarV2Item](#advancedtoolbarv2item) API.


### style

style(styleConfigs: ToolBarV2StyleConfigs): AdvancedToolBarV2Modifier

Sets the toolbar style configuration. This API can control the background, padding, group spacing, border, and activated/disabled state colors of child items.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

**Parameters**

| Name | Type                                            | Mandatory | Description                 |
| :------------- | :---------------------------------------------- | :------- | :-------------------------- |
| styleConfigs   | [ToolBarV2StyleConfigs](#toolbarv2styleconfigs) | Yes      | Style configuration object. |

**Return value**

| Type                                                     | Description                                       |
| -------------------------------------------------------- | ------------------------------------------------ |
| [AdvancedToolBarV2Modifier](#advancedtoolbarv2modifier) | Modifier object, which can be used for chained calls to other methods. |

### resizeConfigs

resizeConfigs(configs: ToolBarV2ResizeConfigs): AdvancedToolBarV2Modifier

Sets the elastic resize configuration of toolbar zones.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| configs | [ToolBarV2ResizeConfigs](#toolbarv2resizeconfigs) | Yes | Elastic resize configuration object. |

**Return value**

| Type | Description |
| ---- | ---- |
| [AdvancedToolBarV2Modifier](#advancedtoolbarv2modifier) | This advanced modifier. |

**Example**

See the example of the [AdvancedToolBarV2Item](#advancedtoolbarv2item) API.

## ToolBarV2PaddingOptions

Defines the padding configuration of the toolbar along the main axis.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name          | Type                                                           | Read-Only | Optional | Description                                                                   |
| :------------ | :------------------------------------------------------------- | :-------- | :------- | :---------------------------------------------------------------------------- |
| mainAxisStart | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)  | No        | Yes      | Padding at the start of the main axis. Left padding in the horizontal direction, and top padding in the vertical direction.<br />Default unit: vp. |
| mainAxisEnd   | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)  | No        | Yes      | Padding at the end of the main axis. Right padding in the horizontal direction, and bottom padding in the vertical direction.<br />Default unit: vp. |

## ToolBarV2ItemGroupStyleOptions

Constructs a **ToolBarV2ItemGroupStyle** object.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name             | Type                                                            | Read-Only | Optional | Description                                                                                                                       |
| :--------------- | :-------------------------------------------------------------- | :--- | :--- | :------------------------------------------------------------------------------------------------------------------------- |
| placement        | [ToolBarV2ItemPlacement](#toolbarv2itemplacement)              | No   | Yes   | Placement position of the group in the toolbar. The group placement takes precedence over that of an individual item in the group.<br />Default value: **ToolBarV2ItemPlacement.MAIN**.          |
| space            | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | No   | Yes   | Spacing between items in the group.<br />Default unit: vp.<br />Default value: **0vp**.                                                                                   |
| backgroundColor  | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12)     | No   | Yes   | Background color of the group container.<br />Default value: **$r('sys.color.comp_background_primary')**.                                                   |
| padding          | [ToolBarV2PaddingOptions](#toolbarv2paddingoptions)             | No   | Yes   | Padding of the group container.<br />Default value: **undefined**.<br />When the value is **undefined**, it defaults to **12vp**. When set to a negative value, it defaults to **0vp**.                                                                                 |
| borderRadius     | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | No   | Yes   | Corner radius of the group container.<br />Default unit: vp.<br />Default value: **undefined**.<br />When the value is **undefined**, it defaults to half the toolbar's cross-axis length.                                                                               |
| borderWidth      | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | No   | Yes   | Border width of the group container.<br />Default unit: vp.<br />Default value: **undefined**.<br />When the value is **undefined**, no group border width is set.                                                                               |
| borderColor      | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12)     | No   | Yes   | Border color of the group container.<br />Default value: **undefined**.<br />When the value is **undefined**, no group border color is set.                                                                               |
| stateEffect      | boolean                                                         | No   | Yes   | Whether to display the pressed state effect of items in the group. **true** indicates that the pressed state effect is displayed; **false** indicates that the pressed state effect is not displayed.<br />Default value: true.                                                                        |

## ToolBarV2ItemGroupStyle

Defines the style configuration of a toolbar item group.

**Since:** 26.1.0

**Decorator**: @ObservedV2

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

### Attributes

**Since:** 26.1.0

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name             | Type                                                            | Read-Only | Optional | Description                                                                                                                       |
| :--------------- | :-------------------------------------------------------------- | :--- | :--- | :------------------------------------------------------------------------------------------------------------------------- |
| placement        | [ToolBarV2ItemPlacement](#toolbarv2itemplacement)              | No   | Yes   | Placement position of the group in the toolbar. The group placement takes precedence over that of an individual item in the group.<br />Default value: **ToolBarV2ItemPlacement.MAIN**.<br />Decorator: @Trace |
| space            | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | No   | Yes   | Spacing between items in the group.<br />Default unit: vp.<br />Default value: **0vp**.<br />Decorator: @Trace                                                          |
| backgroundColor  | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12)     | No   | Yes   | Background color of the group container.<br />Default value: **$r('sys.color.comp_background_primary')**.<br />Decorator: @Trace                          |
| padding          | [ToolBarV2PaddingOptions](#toolbarv2paddingoptions)             | No   | Yes   | Padding of the group container.<br />Default value: **undefined**.<br />When the value is **undefined**, it defaults to **12vp**. When set to a negative value, it defaults to **0vp**.<br />Decorator: @Trace                                                        |
| borderRadius     | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | No   | Yes   | Corner radius of the group container.<br />Default unit: vp.<br />Default value: **undefined**.<br />When the value is **undefined**, it defaults to half the toolbar's cross-axis length.<br />Decorator: @Trace                                                      |
| borderWidth      | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | No   | Yes   | Border width of the group container.<br />Default unit: vp.<br />Default value: **undefined**.<br />When the value is **undefined**, no group border width is set.<br />Decorator: @Trace                                                      |
| borderColor      | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12)     | No   | Yes   | Border color of the group container.<br />Default value: **undefined**.<br />When the value is **undefined**, no group border color is set.<br />Decorator: @Trace                                                      |
| stateEffect      | boolean                                                         | No   | Yes   | Whether to display the pressed state effect of items in the group. **true** indicates to display the pressed state effect; **false** indicates not to display the pressed state effect.<br />Default value: **true**.<br />Decorator: @Trace                                               |

### constructor

constructor(options?: ToolBarV2ItemGroupStyleOptions)

Constructor of **ToolBarV2ItemGroupStyle**.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

**Parameters**

| Name | Type                                                            | Mandatory | Description               |
| :------------- | :-------------------------------------------------------------- | :------- | :----------------------- |
| options        | [ToolBarV2ItemGroupStyleOptions](#toolbarv2itemgroupstyleoptions) | No       | Group style configuration information. |

## ToolBarV2StyleOptions

Constructs a **ToolBarV2StyleConfigs** object.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name                  | Type                                                            | Read-Only | Optional | Description                                                                                                                                                                                                                  |
| :-------------------- | :-------------------------------------------------------------- | :--- | :--- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| padding               | [ToolBarV2PaddingOptions](#toolbarv2paddingoptions)             | No   | Yes   | Toolbar padding. Each side can be set independently.<br />Default value: **undefined**.<br />When the value is undefined, it defaults to 4vp. When set to a negative value, it defaults to 0vp.                                                                                                                                                                 |
| backgroundColor       | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12)     | No   | Yes   | Toolbar background color.<br />Default value: **$r('sys.color.comp_background_primary')**.                                                                                                                                                  |
| backgroundBlurStyle   | [BlurStyle](ts-universal-attributes-background.md#blurstyle9)   | No   | Yes   | Toolbar background blur style.                                                                                                                                                                                                  |
| groupSpace            | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | No   | Yes   | Group spacing. Indicates the spacing between groups, between standalone items, and between groups and standalone items.<br />Default unit: vp.<br />Default value: **12vp**, value range [8vp, 20vp], clamped to the boundary value when out of range.                                                                                                                                       |
| itemSize              | [Size](../js-apis-arkui-graphics.md#size)                       | No   | Yes   | Size of the toolbar item.<br />Horizontal direction: 56vp (width) × 48vp (height); vertical direction: 48vp (width) × 56vp (height).<br />Default value: main axis 56vp × cross axis 48vp.                                                                                       |
| fontSize              | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | No   | Yes   | Font size of the toolbar item text.<br />Default unit: vp.<br />Default value: **$r('sys.float.ohos_id_text_size_caption')**.                                                                                                                                    |
| borderWidth           | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | No   | Yes   | Toolbar border width.<br />Default unit: vp.<br />Default value: **undefined**.<br />When the value is **undefined**, the toolbar border width is not set.                                                                                                                                                                              |
| borderColor           | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12)     | No   | Yes   | Toolbar border color.<br />Default value: **undefined**.<br />When the value is **undefined**, the toolbar border color is not set.                                                                                                                                                                              |
| borderRadius          | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | No   | Yes   | Toolbar corner radius.<br />Default unit: vp.<br />Default value: **undefined**.<br />When the value is **undefined**, it defaults to half the toolbar's cross-axis length.                                                                                                                                                                              |
| stateEffect           | boolean                                                         | No   | Yes   | Whether to enable the pressed state effect. **true** indicates that the pressed state effect is enabled; **false** indicates that the pressed state effect is not enabled.<br />Default value: **true**.                                                                                                                                                                               |

## ToolBarV2StyleConfigs

Defines the toolbar style configuration.

**Since:** 26.1.0

**Decorator**: @ObservedV2

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

### Attributes

**Since:** 26.1.0

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name                  | Type                                                            | Read-Only | Optional | Description                                                                                                                                                                                                                  |
| :-------------------- | :-------------------------------------------------------------- | :--- | :--- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| padding               | [ToolBarV2PaddingOptions](#toolbarv2paddingoptions)             | No   | Yes   | Toolbar padding. Each side can be set independently.<br />Default value: **undefined**.<br />When the value is **undefined**, it defaults to **4vp**. When set to a negative value, it defaults to **0vp**.<br />Decorator: @Trace                                                                                                                                        |
| backgroundColor       | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12)     | No   | Yes   | Toolbar background color.<br />Default value: **$r('sys.color.comp_background_primary')**.<br />Decorator: @Trace                                                                                                                          |
| backgroundBlurStyle   | [BlurStyle](ts-universal-attributes-background.md#blurstyle9)   | No   | Yes   | Toolbar background blur style.<br />Default value: **undefined**.<br />When the value is undefined, the background blur style is not set.<br />Decorator: @Trace                                                                                                                                                  |
| groupSpace            | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | No   | Yes   | Group spacing. Indicates the spacing between groups, between standalone items, and between groups and standalone items.<br />Default unit: vp.<br />Default value: **12vp**, value range [8vp, 20vp], clamped to the boundary value when out of range.<br />Decorator: @Trace                                                                                                               |
| itemSize              | [Size](../js-apis-arkui-graphics.md#size)                       | No   | Yes   | Size of the toolbar item.<br />Horizontal direction: 56vp (width) × 48vp (height); vertical direction: 48vp (width) × 56vp (height).<br />Default value: main axis 56vp × cross axis 48vp.<br />Decorator: @Trace                                                                 |
| fontSize              | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | No   | Yes   | Font size of the toolbar item text.<br />Default unit: vp.<br />Default value: **$r('sys.float.ohos_id_text_size_caption')**.<br />Decorator: @Trace                                                                                                            |
| borderWidth           | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | No   | Yes   | Toolbar border width.<br />Default unit: vp.<br />Default value: **undefined**.<br />When the value is **undefined**, the toolbar border width is not set.<br />Decorator: @Trace                                                                                                                                                      |
| borderColor           | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12)     | No   | Yes   | Toolbar border color.<br />Default value: **undefined**.<br />When the value is **undefined**, the toolbar border color is not set.<br />Decorator: @Trace                                                                                                                                                      |
| borderRadius          | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | No   | Yes   | Toolbar corner radius.<br />Default unit: vp.<br />Default value: **undefined**.<br />When the value is undefined, it defaults to half the toolbar's cross-axis length.<br />Decorator: @Trace                                                                                                                                                      |
| stateEffect           | boolean                                                         | No   | Yes   | Whether to enable the pressed state effect. **true** indicates that the pressed state effect is enabled; **false** indicates that the pressed state effect is not enabled.<br />Default value: **true**.<br />Decorator: @Trace                                                                                                                                                       |

### constructor

constructor(options?: ToolBarV2StyleOptions)

Constructor of **ToolBarV2StyleConfigs**.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

**Parameters**

| Name | Type                                            | Mandatory | Description                          |
| :------------- | :---------------------------------------------- | :------- | :----------------------------------- |
| options        | [ToolBarV2StyleOptions](#toolbarv2styleoptions) | No       | Toolbar style configuration information. |

## Example

### Example 1: Setting Toolbar Items to Different States

This example shows the various display effects when the **state** property of toolbar items is set to **ENABLE**, **DISABLE**, or **ACTIVATE**.

```ts
import { ToolBarV2ItemImage, ToolBarV2ItemState, ToolBarV2ItemText, ToolBarV2Item, ToolBarV2 } from '@kit.ArkUI';

@Entry
@ComponentV2
struct Index {
  @Local toolbarList: ToolBarV2Item[] = []

  aboutToAppear() {
    this.toolbarList.push(new ToolBarV2Item({
      content: new ToolBarV2ItemText(
        {
          text: Long long long long long'
        }
      ),
      icon: new ToolBarV2ItemImage({
        src: $r('sys.media.ohos_ic_public_share')
      }),
      action: () => {
      },
    }))
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText(
          {
            text: 'Copy'
          }
        ),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_copy')
        }),
        action: () => {
        },
        state: ToolBarV2ItemState.DISABLE
      })
    )
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText(
          {
            text: 'Paste'
          }
        ),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_paste')
        }),
        action: () => {
        },
        state: ToolBarV2ItemState.ACTIVATE
      })
    )
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText(
          {
            text: 'All'
          }
        ),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_select_all')
        }),
        action: () => {
        },
      })
    )
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText(
          {
            text: 'Share'
          }
        ),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_share')
        }),
        action: () => {
        },
      })
    )
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText(
          {
            text: 'Share'
          }
        ),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_share')
        }),
        action: () => {
        },
      })
    )
  }

  build() {
    Row() {
      Stack() {
        Column() {
          ToolBarV2({
            activatedIndex: 2,
            toolBarList: this.toolbarList,
          })
        }
      }.align(Alignment.Bottom)
      .width('100%').height('100%')
    }
  }
}
```

![en-us\_image\_toolbar\_example01](figures/image-toolbar-example01.png)

### Example 2: Customizing the Toolbar Style

This example demonstrates how to customize the toolbar's height, background color, and pressed state effect using **ToolBarV2Modifier**.

```ts
import {
  SymbolGlyphModifier,
  DividerModifier,
  LengthMetrics,
  ColorMetrics,
  ToolBarV2Item,
  ToolBarV2Modifier,
  ToolBarV2ItemText,
  ToolBarV2ItemImage,
  ToolBarV2,
  ToolBarV2ItemState,
  ToolBarV2SymbolGlyph
} from '@kit.ArkUI';

@Entry
@ComponentV2
struct Index {
  @Local toolbarList: ToolBarV2Item[] = [];
  private toolBarModifier: ToolBarV2Modifier =
    new ToolBarV2Modifier().height(LengthMetrics.vp(52))
      .backgroundColor(ColorMetrics.resourceColor(Color.Transparent))
      .stateEffect(false);
  @Local dividerModifier: DividerModifier = new DividerModifier().height(0);

  aboutToAppear() {
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: 'Long long long long long long long long text',
          activatedColor: ColorMetrics.resourceColor($r('sys.color.font_primary'))
        }),
        icon: new ToolBarV2SymbolGlyph({
          normal: new SymbolGlyphModifier($r('sys.symbol.ohos_star')).fontColor([Color.Green]),
          activated: new SymbolGlyphModifier($r('sys.symbol.ohos_star')).fontColor([Color.Red]),
        }),
        action: () => {
        },
        state: ToolBarV2ItemState.ACTIVATE,
      })
    )
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: 'Copy',
          activatedColor: ColorMetrics.resourceColor('#ffec5d5d')
        }),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_copy'),
          color: ColorMetrics.resourceColor('#ff18cb53'),
          activatedColor: ColorMetrics.resourceColor('#ffec5d5d'),
        }),
        action: () => {
        },
        state: ToolBarV2ItemState.DISABLE,
      }))
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: 'Paste',
          color: ColorMetrics.resourceColor('#ff18cb53')
        }),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_paste'),
        }),
        action: () => {
        },
        state: ToolBarV2ItemState.ACTIVATE,
      })
    )
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: 'All',
        }),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_select_all'),
        }),
        action: () => {
        },
        state: ToolBarV2ItemState.ACTIVATE,
      }))
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: 'Share',
        }),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_share'),
        }),
        action: () => {
        },
      }))
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: 'Share',
        }),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_share'),
        }),
        action: () => {
        },
      })
    )
  }

  build() {
    Row() {
      Stack() {
        Column() {
          ToolBarV2({
            toolBarModifier: this.toolBarModifier,
            dividerModifier: this.dividerModifier,
            activatedIndex: 0,
            toolBarList: this.toolbarList,
          })
            .height(52)
        }
      }.align(Alignment.Bottom)
      .width('100%').height('100%')
    }
  }
}
```

![en-us\_image\_toolbar\_example02](figures/image-toolbar-example02.png)

### Example 3: Implementing Screen Reader Announcement

This example customizes the screen reader announcement text by setting the **accessibilityText**, **accessibilityDescription**, and **accessibilityLevel** properties of the toolbar item.

```ts
import {
  DividerModifier,
  LengthMetrics,
  ColorMetrics,
  ToolBarV2Item,
  ToolBarV2Modifier,
  ToolBarV2ItemText,
  ToolBarV2ItemImage,
  ToolBarV2,
  ToolBarV2ItemState,
} from '@kit.ArkUI';

@Entry
@ComponentV2
struct Index {
  @Local toolbarList: ToolBarV2Item[] = [];
  private toolBarModifier: ToolBarV2Modifier =
    new ToolBarV2Modifier().height(LengthMetrics.vp(52))
      .backgroundColor(ColorMetrics.resourceColor(Color.Transparent))
      .stateEffect(false);
  @Local dividerModifier: DividerModifier = new DividerModifier().height(0);

  aboutToAppear() {
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: Long long long long long'
        }),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_share')
        }),
        action: () => {
        },
        accessibilityText: 'Clip', // Screen reader announcement text for the item.
        accessibilityDescription: 'Double-tap to clip', // Screen reader announcement description for the item.
        accessibilityLevel: 'yes'  // Configure this element to be focused by accessibility screen readers.
      })
    )
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: 'Copy',
        }),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_copy'),
        }),
        action: () => {
        },
        state: ToolBarV2ItemState.DISABLE,
        accessibilityLevel: 'no'  // Configure this element not to be focused by accessibility screen readers.
      }))
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: 'Paste',
        }),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_paste'),
        }),
        action: () => {
        },
        state: ToolBarV2ItemState.ACTIVATE,
      })
    )
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: 'All',
        }),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_select_all'),
        }),
        action: () => {
        },
      }))
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: 'Share',
        }),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_share'),
        }),
        action: () => {
        },
      }))
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: 'Share',
        }),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_share'),
        }),
        action: () => {
        },
      })
    )
  }

  build() {
    Row() {
      Stack() {
        Column() {
          ToolBarV2({
            toolBarModifier: this.toolBarModifier,
            dividerModifier: this.dividerModifier,
            activatedIndex: 0,
            toolBarList: this.toolbarList,
          })
            .height(52)
        }
      }.align(Alignment.Bottom)
      .width('100%').height('100%')
    }
  }
}
```

![en-us\_image\_toolbar\_example01](figures/image-toolbar-example01.png)
