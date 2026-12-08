# text_common.h

## Overview

Defines common text enumerations and APIs, covering text alignment, decoration line styles, copy and paste, overflow handling, line break policies, and menu customization. It is applicable to scenarios such as text boxes and text display, helping you flexibly control text styles and interaction behavior while reducing development complexity.

**File to Include**: <arkui/text_common.h>

**Library**: libace_ndk.z.so

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Related module**: [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [ArkUI_StyledString_Descriptor](capi-arkui-nativemodule-arkui-styledstring-descriptor.md) | ArkUI_StyledString_Descriptor | Defines the styled string descriptor object supported by the text component, which is used for style setting and management of text content. It applies to scenarios such as rich text display and style customization. |
| [ArkUI_ShowCounterConfig](capi-arkui-nativemodule-arkui-showcounterconfig.md) | ArkUI_ShowCounterConfig | Defines the counter configuration of a text input box for managing character counting. It applies to scenarios where character count limits and real-time prompts are required for user input, helping users track input progress and prevent exceeding the character limit. |
| [ArkUI_TextContentBaseController](capi-arkui-nativemodule-arkui-textcontentbasecontroller.md) | ArkUI_TextContentBaseController | Defines a text content base controller, providing content control capabilities for text components and supporting operations such as obtaining, setting, and updating text content. It is suitable for scenarios that require dynamic content management and real-time control of text components, helping you manage text display content more flexibly. |
| [ArkUI_TextMenuItem](capi-arkui-nativemodule-arkui-textmenuitem.md) | ArkUI_TextMenuItem | Defines a text menu item, used to represent a single menu item in a text selection menu. This struct supports setting attributes such as the title, icon, and enabled state of the menu item. It is applicable to scenarios where you need to customize text selection menu content and menu item extension, helping you flexibly customize the text selection menu. |
| [ArkUI_TextMenuItemArray](capi-arkui-nativemodule-arkui-textmenuitemarray.md) | ArkUI_TextMenuItemArray | Defines an array of text menu items, which carries data of multiple text menu items in a text selection menu or context menu scenario. |
| [ArkUI_TextEditMenuOptions](capi-arkui-nativemodule-arkui-texteditmenuoptions.md) | ArkUI_TextEditMenuOptions | Defines editable text menu extension options, used to extend the functionality of the text editing menu. It is applicable to scenarios where you need to customize text editing menu operations. |
| [ArkUI_TextSelectionMenuOptions](capi-arkui-nativemodule-arkui-textselectionmenuoptions.md) | ArkUI_TextSelectionMenuOptions | Defines the options of a custom text selection menu, supporting custom configuration of menu content, styles, and behavior. It is applicable to scenarios where the text selection menu interaction needs to be customized. |
| [OH_ArkUI_DecorationStyleOptions](capi-arkui-nativemodule-oh-arkui-decorationstyleoptions.md) | OH_ArkUI_DecorationStyleOptions | Defines decoration style options, which are used to add decorative line effects to text. You can set the type (such as underline, strikethrough, and overline), style (such as solid, dashed, and wavy), and color of the decorative line. Typical use cases include adding an underline to link text, adding a strikethrough to deleted content, and adding an overline to important text. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [ArkUI_TextAlignment](#arkui_textalignment) | ArkUI_TextAlignment | Enumerates text horizontal alignment styles. |
| [ArkUI_TextVerticalAlignment](#arkui_textverticalalignment) | ArkUI_TextVerticalAlignment | Enumerates text vertical alignment styles. |
| [ArkUI_TextContentAlign](#arkui_textcontentalign) | ArkUI_TextContentAlign | Enumerates vertical alignment styles in the text content area. |
| [ArkUI_TextDirection](#arkui_textdirection) | ArkUI_TextDirection | Enumerates text layout directions. |
| [ArkUI_EnterKeyType](#arkui_enterkeytype) | ArkUI_EnterKeyType | Enumerates the types of the **Enter** key for single-line text input. |
| [ArkUI_TextDecorationType](#arkui_textdecorationtype) | ArkUI_TextDecorationType | Enumerates text decoration types. |
| [ArkUI_TextDecorationStyle](#arkui_textdecorationstyle) | ArkUI_TextDecorationStyle | Enumerates text decoration styles. |
| [ArkUI_TextCase](#arkui_textcase) | ArkUI_TextCase | Enumerates text cases. |
| [ArkUI_TextCopyOptions](#arkui_textcopyoptions) | ArkUI_TextCopyOptions | Enumerates copy options, which define whether copy and paste is allowed for text content. |
| [ArkUI_TextOverflow](#arkui_textoverflow) | ArkUI_TextOverflow | Enumerates the display modes when the text is too long. |
| [ArkUI_WordBreak](#arkui_wordbreak) | ArkUI_WordBreak | Enumerates word break rules. |
| [ArkUI_EllipsisMode](#arkui_ellipsismode) | ArkUI_EllipsisMode | Enumerates ellipsis positions. |
| [ArkUI_KeyboardAppearance](#arkui_keyboardappearance) | ArkUI_KeyboardAppearance | Enumerates the appearance of the keyboard when the text box is focused. |
| [ArkUI_TextMenuItemId](#arkui_textmenuitemid) | ArkUI_TextMenuItemId | Enumerates the IDs of text menu items. |
| [OH_ArkUI_LineBreakStrategy](#oh_arkui_linebreakstrategy) | OH_ArkUI_LineBreakStrategy | Enumerates line break policies. |
| [OH_ArkUI_StrokeJoinStyle](#oh_arkui_strokejoinstyle) | OH_ArkUI_StrokeJoinStyle | Enumerates the join styles of a text stroke. |
| [ArkUI_TextSpanType](#arkui_textspantype) | ArkUI_TextSpanType | Enumerates the recognition types of a custom text selection menu. |
| [ArkUI_TextResponseType](#arkui_textresponsetype) | ArkUI_TextResponseType | Enumerates the response types of a custom text selection menu. |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef void (\*ArkUI_TextCreateMenuCallback)(ArkUI_TextMenuItemArray\* items, void\* userData)](#arkui_textcreatemenucallback) | ArkUI_TextCreateMenuCallback | Callback for the text menu creation event. This callback is triggered when a text menu is created, allowing you to set menu data in it. |
| [typedef void (\*ArkUI_TextPrepareMenuCallback)(ArkUI_TextMenuItemArray\* items, void\* userData)](#arkui_textpreparemenucallback) | ArkUI_TextPrepareMenuCallback | Callback for the text menu preparation event. This callback is called when the text selection area changes and before the menu is displayed, allowing you to set menu data in it. |
| [typedef bool (\*ArkUI_TextMenuItemClickCallback)(const ArkUI_TextMenuItem\* item, int32_t start, int32_t end, void\* userData)](#arkui_textmenuitemclickcallback) | ArkUI_TextMenuItemClickCallback | The text menu item click callback function. |
| [ArkUI_ShowCounterConfig\* OH_ArkUI_ShowCounterConfig_Create()](#oh_arkui_showcounterconfig_create) | - | Creates a text input counter configuration object. When this object is no longer used, call [OH_ArkUI_ShowCounterConfig_Dispose](capi-text-common-h.md#oh_arkui_showcounterconfig_dispose) to dispose of it. |
| [void OH_ArkUI_ShowCounterConfig_Dispose(ArkUI_ShowCounterConfig\* config)](#oh_arkui_showcounterconfig_dispose) | - | Disposes of the text input counter configuration object created by [OH_ArkUI_ShowCounterConfig_Create](capi-text-common-h.md#oh_arkui_showcounterconfig_create). |
| [void OH_ArkUI_ShowCounterConfig_SetCounterTextColor(ArkUI_ShowCounterConfig\* config, uint32_t color)](#oh_arkui_showcounterconfig_setcountertextcolor) | - | Sets the text color of the counter when the text input has not reached the maximum character limit. If this API is not called, the default color is **0x66182431**, displayed as gray. |
| [void OH_ArkUI_ShowCounterConfig_SetCounterTextOverflowColor(ArkUI_ShowCounterConfig\* config, uint32_t color)](#oh_arkui_showcounterconfig_setcountertextoverflowcolor) | - | Sets the text color of the counter when the text input exceeds the maximum character limit. If this API is not called, the default color is **0x99FA2A2D**, displayed as red. |
| [uint32_t OH_ArkUI_ShowCounterConfig_GetCounterTextColor(ArkUI_ShowCounterConfig\* config)](#oh_arkui_showcounterconfig_getcountertextcolor) | - | Obtains the text color of the counter when the text input has not reached the maximum character limit. |
| [uint32_t OH_ArkUI_ShowCounterConfig_GetCounterTextOverflowColor(ArkUI_ShowCounterConfig\* config)](#oh_arkui_showcounterconfig_getcountertextoverflowcolor) | - | Obtains the text color of the counter when the text input exceeds the maximum character limit. |
| [ArkUI_TextMenuItem\* OH_ArkUI_TextMenuItem_Create()](#oh_arkui_textmenuitem_create) | - | Creates a text menu item object for customizing the text selection menu or extending the system menu. It is applicable when custom menu items need to be added, such as sharing to a specific platform or performing custom editing operations. When this object is no longer used, call [OH_ArkUI_TextMenuItem_Dispose](capi-text-common-h.md#oh_arkui_textmenuitem_dispose) to dispose of it. |
| [void OH_ArkUI_TextMenuItem_Dispose(ArkUI_TextMenuItem\* textMenuItem)](#oh_arkui_textmenuitem_dispose) | - | Disposes of the text menu item object created by [OH_ArkUI_TextMenuItem_Create](capi-text-common-h.md#oh_arkui_textmenuitem_create). |
| [ArkUI_TextEditMenuOptions\* OH_ArkUI_TextEditMenuOptions_Create()](#oh_arkui_texteditmenuoptions_create) | - | Creates a text menu extension object for extending the text editing menu functionality. It is applicable when custom menu items need to be added to the text editing component, such as inserting special characters or performing quick formatting. When this object is no longer used, call [OH_ArkUI_TextEditMenuOptions_Dispose](capi-text-common-h.md#oh_arkui_texteditmenuoptions_dispose) to dispose of it. |
| [void OH_ArkUI_TextEditMenuOptions_Dispose(ArkUI_TextEditMenuOptions\* editMenuOptions)](#oh_arkui_texteditmenuoptions_dispose) | - | Disposes of the text menu extension object created by [OH_ArkUI_TextEditMenuOptions_Create](capi-text-common-h.md#oh_arkui_texteditmenuoptions_create). |
| [ArkUI_TextSelectionMenuOptions\* OH_ArkUI_TextSelectionMenuOptions_Create()](#oh_arkui_textselectionmenuoptions_create) | - | Creates a custom text selection menu object for configuring the content and behavior of the text selection menu. It is applicable when the text selection menu needs to be fully customized, such as replacing the default menu and adding application-specific operations. When this object is no longer used, call [OH_ArkUI_TextSelectionMenuOptions_Dispose](capi-text-common-h.md#oh_arkui_textselectionmenuoptions_dispose) to dispose of it. |
| [void OH_ArkUI_TextSelectionMenuOptions_Dispose(ArkUI_TextSelectionMenuOptions\* selectionMenuOptions)](#oh_arkui_textselectionmenuoptions_dispose) | - | Disposes of the custom text selection menu object created by [OH_ArkUI_TextSelectionMenuOptions_Create](capi-text-common-h.md#oh_arkui_textselectionmenuoptions_create). |
| [ArkUI_TextContentBaseController\* OH_ArkUI_TextContentBaseController_Create()](#oh_arkui_textcontentbasecontroller_create) | - | Creates a text content base controller object. When this object is no longer used, call [OH_ArkUI_TextContentBaseController_Dispose](capi-text-common-h.md#oh_arkui_textcontentbasecontroller_dispose) to dispose of it. |
| [void OH_ArkUI_TextContentBaseController_Dispose(ArkUI_TextContentBaseController\* controller)](#oh_arkui_textcontentbasecontroller_dispose) | - | Disposes of the text content base controller object created by [OH_ArkUI_TextContentBaseController_Create](capi-text-common-h.md#oh_arkui_textcontentbasecontroller_create). |
| [void OH_ArkUI_TextContentBaseController_DeleteBackward(ArkUI_TextContentBaseController\* controller)](#oh_arkui_textcontentbasecontroller_deletebackward) | - | Deletes the character before the cursor in editing state; deletes the last character of the text box component in other states. |
| [void OH_ArkUI_TextContentBaseController_ScrollToVisible(ArkUI_TextContentBaseController \*controller, int32_t start, int32_t end)](#oh_arkui_textcontentbasecontroller_scrolltovisible) | - | Passes the start and end indexes to the bound text box component, and scrolls the text within the range to the visible area. |
| [OH_ArkUI_DecorationStyleOptions\* OH_ArkUI_DecorationStyleOptions_Create()](#oh_arkui_decorationstyleoptions_create) | - | Creates a decoration style object for setting the type, style, and color of text decorative lines. It is applicable when decoration effects such as underlines or strikethroughs need to be added to text, for example, in rich text editors, hyperlink text, or price tags. When this object is no longer used, call [OH_ArkUI_DecorationStyleOptions_Destroy](capi-text-common-h.md#oh_arkui_decorationstyleoptions_destroy) to destroy it. |
| [void OH_ArkUI_DecorationStyleOptions_Destroy(OH_ArkUI_DecorationStyleOptions\* options)](#oh_arkui_decorationstyleoptions_destroy) | - | Destroys the decoration style object created by [OH_ArkUI_DecorationStyleOptions_Create](capi-text-common-h.md#oh_arkui_decorationstyleoptions_create). |

## Enum type description

### ArkUI_TextAlignment

```c
enum ArkUI_TextAlignment
```

**Description**

Enumerates text horizontal alignment styles.

<!--Device-enum ArkUI_TextAlignment--><!--Device-enum ArkUI_TextAlignment-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_TEXT_ALIGNMENT_START = 0 | Aligned with the start.<br><!--Device-ARKUI_TEXT_ALIGNMENT_START = 0--><!--Device-ARKUI_TEXT_ALIGNMENT_START = 0-End--> |
| ARKUI_TEXT_ALIGNMENT_CENTER | Horizontally centered.<br><!--Device-ARKUI_TEXT_ALIGNMENT_CENTER--><!--Device-ARKUI_TEXT_ALIGNMENT_CENTER-End--> |
| ARKUI_TEXT_ALIGNMENT_END | Aligned with the end.<br><!--Device-ARKUI_TEXT_ALIGNMENT_END--><!--Device-ARKUI_TEXT_ALIGNMENT_END-End--> |
| ARKUI_TEXT_ALIGNMENT_JUSTIFY | Aligned with both margins.<br><!--Device-ARKUI_TEXT_ALIGNMENT_JUSTIFY--><!--Device-ARKUI_TEXT_ALIGNMENT_JUSTIFY-End--> |
| ARKUI_TEXT_ALIGNMENT_LEFT_TO_RIGHT = 4 | Aligned with left to right.<br>**Since**: 23<br><!--Device-ARKUI_TEXT_ALIGNMENT_LEFT_TO_RIGHT = 4--><!--Device-ARKUI_TEXT_ALIGNMENT_LEFT_TO_RIGHT = 4-End--> |
| ARKUI_TEXT_ALIGNMENT_RIGHT_TO_LEFT = 5 | Aligned with right to left.<br>**Since**: 23<br><!--Device-ARKUI_TEXT_ALIGNMENT_RIGHT_TO_LEFT = 5--><!--Device-ARKUI_TEXT_ALIGNMENT_RIGHT_TO_LEFT = 5-End--> |

### ArkUI_TextVerticalAlignment

```c
enum ArkUI_TextVerticalAlignment
```

**Description**

Enumerates text vertical alignment styles.

<!--Device-enum ArkUI_TextVerticalAlignment--><!--Device-enum ArkUI_TextVerticalAlignment-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

| Enum item | Description |
| -- | -- |
| ARKUI_TEXT_VERTICAL_ALIGNMENT_BASELINE = 0 | Aligned to the baseline.<br><!--Device-ARKUI_TEXT_VERTICAL_ALIGNMENT_BASELINE = 0--><!--Device-ARKUI_TEXT_VERTICAL_ALIGNMENT_BASELINE = 0-End--> |
| ARKUI_TEXT_VERTICAL_ALIGNMENT_BOTTOM | Bottom aligned.<br><!--Device-ARKUI_TEXT_VERTICAL_ALIGNMENT_BOTTOM--><!--Device-ARKUI_TEXT_VERTICAL_ALIGNMENT_BOTTOM-End--> |
| ARKUI_TEXT_VERTICAL_ALIGNMENT_CENTER | Center aligned.<br><!--Device-ARKUI_TEXT_VERTICAL_ALIGNMENT_CENTER--><!--Device-ARKUI_TEXT_VERTICAL_ALIGNMENT_CENTER-End--> |
| ARKUI_TEXT_VERTICAL_ALIGNMENT_TOP | Top aligned.<br><!--Device-ARKUI_TEXT_VERTICAL_ALIGNMENT_TOP--><!--Device-ARKUI_TEXT_VERTICAL_ALIGNMENT_TOP-End--> |

### ArkUI_TextContentAlign

```c
enum ArkUI_TextContentAlign
```

**Description**

Enumerates vertical alignment styles in the text content area.

<!--Device-enum ArkUI_TextContentAlign--><!--Device-enum ArkUI_TextContentAlign-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

| Enum item | Description |
| -- | -- |
| ARKUI_TEXT_CONTENT_ALIGN_TOP = 0 | Top aligned.<br><!--Device-ARKUI_TEXT_CONTENT_ALIGN_TOP = 0--><!--Device-ARKUI_TEXT_CONTENT_ALIGN_TOP = 0-End--> |
| ARKUI_TEXT_CONTENT_ALIGN_CENTER = 1 | Center aligned.<br><!--Device-ARKUI_TEXT_CONTENT_ALIGN_CENTER = 1--><!--Device-ARKUI_TEXT_CONTENT_ALIGN_CENTER = 1-End--> |
| ARKUI_TEXT_CONTENT_ALIGN_BOTTOM = 2 | Bottom aligned.<br><!--Device-ARKUI_TEXT_CONTENT_ALIGN_BOTTOM = 2--><!--Device-ARKUI_TEXT_CONTENT_ALIGN_BOTTOM = 2-End--> |

### ArkUI_TextDirection

```c
enum ArkUI_TextDirection
```

**Description**

Enumerates text layout directions.

<!--Device-enum ArkUI_TextDirection--><!--Device-enum ArkUI_TextDirection-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 23

| Enum item | Description |
| -- | -- |
| ARKUI_TEXT_DIRECTION_LTR = 0 | The text direction is left to right.<br><!--Device-ARKUI_TEXT_DIRECTION_LTR = 0--><!--Device-ARKUI_TEXT_DIRECTION_LTR = 0-End--> |
| ARKUI_TEXT_DIRECTION_RTL = 1 | The text direction is right to left.<br><!--Device-ARKUI_TEXT_DIRECTION_RTL = 1--><!--Device-ARKUI_TEXT_DIRECTION_RTL = 1-End--> |
| ARKUI_TEXT_DIRECTION_DEFAULT = 2 | The text direction follows the component layout.<br><!--Device-ARKUI_TEXT_DIRECTION_DEFAULT = 2--><!--Device-ARKUI_TEXT_DIRECTION_DEFAULT = 2-End--> |
| ARKUI_TEXT_DIRECTION_AUTO = 3 | The text direction follows the actual text.<br><!--Device-ARKUI_TEXT_DIRECTION_AUTO = 3--><!--Device-ARKUI_TEXT_DIRECTION_AUTO = 3-End--> |

### ArkUI_EnterKeyType

```c
enum ArkUI_EnterKeyType
```

**Description**

Enumerates the types of the **Enter** key for single-line text input.

<!--Device-enum ArkUI_EnterKeyType--><!--Device-enum ArkUI_EnterKeyType-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_ENTER_KEY_TYPE_GO = 2 | The Enter key is labeled "Go."<br><!--Device-ARKUI_ENTER_KEY_TYPE_GO = 2--><!--Device-ARKUI_ENTER_KEY_TYPE_GO = 2-End--> |
| ARKUI_ENTER_KEY_TYPE_SEARCH = 3 | The Enter key is labeled "Search."<br><!--Device-ARKUI_ENTER_KEY_TYPE_SEARCH = 3--><!--Device-ARKUI_ENTER_KEY_TYPE_SEARCH = 3-End--> |
| ARKUI_ENTER_KEY_TYPE_SEND | The Enter key is labeled "Send."<br><!--Device-ARKUI_ENTER_KEY_TYPE_SEND--><!--Device-ARKUI_ENTER_KEY_TYPE_SEND-End--> |
| ARKUI_ENTER_KEY_TYPE_NEXT | The Enter key is labeled "Next."<br><!--Device-ARKUI_ENTER_KEY_TYPE_NEXT--><!--Device-ARKUI_ENTER_KEY_TYPE_NEXT-End--> |
| ARKUI_ENTER_KEY_TYPE_DONE | The Enter key is labeled "Done."<br><!--Device-ARKUI_ENTER_KEY_TYPE_DONE--><!--Device-ARKUI_ENTER_KEY_TYPE_DONE-End--> |
| ARKUI_ENTER_KEY_TYPE_PREVIOUS | The Enter key is labeled "Previous."<br><!--Device-ARKUI_ENTER_KEY_TYPE_PREVIOUS--><!--Device-ARKUI_ENTER_KEY_TYPE_PREVIOUS-End--> |
| ARKUI_ENTER_KEY_TYPE_NEW_LINE | The Enter key is labeled "New Line."<br><!--Device-ARKUI_ENTER_KEY_TYPE_NEW_LINE--><!--Device-ARKUI_ENTER_KEY_TYPE_NEW_LINE-End--> |

### ArkUI_TextDecorationType

```c
enum ArkUI_TextDecorationType
```

**Description**

Enumerates text decoration types.

<!--Device-enum ArkUI_TextDecorationType--><!--Device-enum ArkUI_TextDecorationType-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_TEXT_DECORATION_TYPE_NONE = 0 | No text decoration.<br><!--Device-ARKUI_TEXT_DECORATION_TYPE_NONE = 0--><!--Device-ARKUI_TEXT_DECORATION_TYPE_NONE = 0-End--> |
| ARKUI_TEXT_DECORATION_TYPE_UNDERLINE | Line under the text.<br><!--Device-ARKUI_TEXT_DECORATION_TYPE_UNDERLINE--><!--Device-ARKUI_TEXT_DECORATION_TYPE_UNDERLINE-End--> |
| ARKUI_TEXT_DECORATION_TYPE_OVERLINE | Line over the text.<br><!--Device-ARKUI_TEXT_DECORATION_TYPE_OVERLINE--><!--Device-ARKUI_TEXT_DECORATION_TYPE_OVERLINE-End--> |
| ARKUI_TEXT_DECORATION_TYPE_LINE_THROUGH | Line through the text.<br><!--Device-ARKUI_TEXT_DECORATION_TYPE_LINE_THROUGH--><!--Device-ARKUI_TEXT_DECORATION_TYPE_LINE_THROUGH-End--> |

### ArkUI_TextDecorationStyle

```c
enum ArkUI_TextDecorationStyle
```

**Description**

Enumerates text decoration styles.

<!--Device-enum ArkUI_TextDecorationStyle--><!--Device-enum ArkUI_TextDecorationStyle-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_TEXT_DECORATION_STYLE_SOLID = 0 | Single solid line.<br><!--Device-ARKUI_TEXT_DECORATION_STYLE_SOLID = 0--><!--Device-ARKUI_TEXT_DECORATION_STYLE_SOLID = 0-End--> |
| ARKUI_TEXT_DECORATION_STYLE_DOUBLE | Double solid line.<br><!--Device-ARKUI_TEXT_DECORATION_STYLE_DOUBLE--><!--Device-ARKUI_TEXT_DECORATION_STYLE_DOUBLE-End--> |
| ARKUI_TEXT_DECORATION_STYLE_DOTTED | Dotted line.<br><!--Device-ARKUI_TEXT_DECORATION_STYLE_DOTTED--><!--Device-ARKUI_TEXT_DECORATION_STYLE_DOTTED-End--> |
| ARKUI_TEXT_DECORATION_STYLE_DASHED | Dashed line.<br><!--Device-ARKUI_TEXT_DECORATION_STYLE_DASHED--><!--Device-ARKUI_TEXT_DECORATION_STYLE_DASHED-End--> |
| ARKUI_TEXT_DECORATION_STYLE_WAVY | Wavy line.<br><!--Device-ARKUI_TEXT_DECORATION_STYLE_WAVY--><!--Device-ARKUI_TEXT_DECORATION_STYLE_WAVY-End--> |

### ArkUI_TextCase

```c
enum ArkUI_TextCase
```

**Description**

Enumerates text cases.

<!--Device-enum ArkUI_TextCase--><!--Device-enum ArkUI_TextCase-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_TEXT_CASE_NORMAL = 0 | The original case of the text is retained.<br><!--Device-ARKUI_TEXT_CASE_NORMAL = 0--><!--Device-ARKUI_TEXT_CASE_NORMAL = 0-End--> |
| ARKUI_TEXT_CASE_LOWER | All letters in the text are in lowercase.<br><!--Device-ARKUI_TEXT_CASE_LOWER--><!--Device-ARKUI_TEXT_CASE_LOWER-End--> |
| ARKUI_TEXT_CASE_UPPER | All letters in the text are in uppercase.<br><!--Device-ARKUI_TEXT_CASE_UPPER--><!--Device-ARKUI_TEXT_CASE_UPPER-End--> |

### ArkUI_TextCopyOptions

```c
enum ArkUI_TextCopyOptions
```

**Description**

Enumerates copy options, which define whether copy and paste is allowed for text content.

<!--Device-enum ArkUI_TextCopyOptions--><!--Device-enum ArkUI_TextCopyOptions-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_TEXT_COPY_OPTIONS_NONE = 0 | Copy is not allowed.<br><!--Device-ARKUI_TEXT_COPY_OPTIONS_NONE = 0--><!--Device-ARKUI_TEXT_COPY_OPTIONS_NONE = 0-End--> |
| ARKUI_TEXT_COPY_OPTIONS_IN_APP | Intra-application copy is allowed.<br><!--Device-ARKUI_TEXT_COPY_OPTIONS_IN_APP--><!--Device-ARKUI_TEXT_COPY_OPTIONS_IN_APP-End--> |
| ARKUI_TEXT_COPY_OPTIONS_LOCAL_DEVICE | Intra-device copy is allowed.<br><!--Device-ARKUI_TEXT_COPY_OPTIONS_LOCAL_DEVICE--><!--Device-ARKUI_TEXT_COPY_OPTIONS_LOCAL_DEVICE-End--> |
| ARKUI_TEXT_COPY_OPTIONS_CROSS_DEVICE | Cross-device copy is allowed.<br><!--Device-ARKUI_TEXT_COPY_OPTIONS_CROSS_DEVICE--><!--Device-ARKUI_TEXT_COPY_OPTIONS_CROSS_DEVICE-End--> |

### ArkUI_TextOverflow

```c
enum ArkUI_TextOverflow
```

**Description**

Enumerates the display modes when the text is too long.

<!--Device-enum ArkUI_TextOverflow--><!--Device-enum ArkUI_TextOverflow-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_TEXT_OVERFLOW_NONE = 0 | Extra-long text is not clipped.<br><!--Device-ARKUI_TEXT_OVERFLOW_NONE = 0--><!--Device-ARKUI_TEXT_OVERFLOW_NONE = 0-End--> |
| ARKUI_TEXT_OVERFLOW_CLIP | Extra-long text is clipped.<br><!--Device-ARKUI_TEXT_OVERFLOW_CLIP--><!--Device-ARKUI_TEXT_OVERFLOW_CLIP-End--> |
| ARKUI_TEXT_OVERFLOW_ELLIPSIS | An ellipsis (...) is used to represent text overflow.<br><!--Device-ARKUI_TEXT_OVERFLOW_ELLIPSIS--><!--Device-ARKUI_TEXT_OVERFLOW_ELLIPSIS-End--> |
| ARKUI_TEXT_OVERFLOW_MARQUEE | Text continuously scrolls when text overflow occurs.<br><!--Device-ARKUI_TEXT_OVERFLOW_MARQUEE--><!--Device-ARKUI_TEXT_OVERFLOW_MARQUEE-End--> |

### ArkUI_WordBreak

```c
enum ArkUI_WordBreak
```

**Description**

Enumerates word break rules.

<!--Device-enum ArkUI_WordBreak--><!--Device-enum ArkUI_WordBreak-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_WORD_BREAK_NORMAL = 0 | Word breaks can occur between any two characters for Chinese, Japanese, and Korean (CJK) text, but can occur only at a space character for non-CJK text (such as English).<br><!--Device-ARKUI_WORD_BREAK_NORMAL = 0--><!--Device-ARKUI_WORD_BREAK_NORMAL = 0-End--> |
| ARKUI_WORD_BREAK_BREAK_ALL | Word breaks can occur between any two characters for non-CJK text. CJK text behavior is the same as for <b>NORMAL</b>.<br><!--Device-ARKUI_WORD_BREAK_BREAK_ALL--><!--Device-ARKUI_WORD_BREAK_BREAK_ALL-End--> |
| ARKUI_WORD_BREAK_BREAK_WORD | This option has the same effect as <b>BREAK_ALL</b> for non-CJK text, except that if it preferentially wraps lines at appropriate characters (for example, spaces) whenever possible. CJK text behavior is the same as for <b>NORMAL</b>.<br><!--Device-ARKUI_WORD_BREAK_BREAK_WORD--><!--Device-ARKUI_WORD_BREAK_BREAK_WORD-End--> |
| ARKUI_WORD_BREAK_HYPHENATION | Line breaks can occur between any two syllabic units for non-CJK text. CJK text behavior is the same as for <b>NORMAL</b>.<br>**Since**: 18<br><!--Device-ARKUI_WORD_BREAK_HYPHENATION--><!--Device-ARKUI_WORD_BREAK_HYPHENATION-End--> |

### ArkUI_EllipsisMode

```c
enum ArkUI_EllipsisMode
```

**Description**

Enumerates ellipsis positions.

<!--Device-enum ArkUI_EllipsisMode--><!--Device-enum ArkUI_EllipsisMode-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_ELLIPSIS_MODE_START = 0 | An ellipsis is used at the start of the line of text.<br><!--Device-ARKUI_ELLIPSIS_MODE_START = 0--><!--Device-ARKUI_ELLIPSIS_MODE_START = 0-End--> |
| ARKUI_ELLIPSIS_MODE_CENTER | An ellipsis is used at the center of the line of text.<br><!--Device-ARKUI_ELLIPSIS_MODE_CENTER--><!--Device-ARKUI_ELLIPSIS_MODE_CENTER-End--> |
| ARKUI_ELLIPSIS_MODE_END | An ellipsis is used at the end of the line of text.<br><!--Device-ARKUI_ELLIPSIS_MODE_END--><!--Device-ARKUI_ELLIPSIS_MODE_END-End--> |
| ARKUI_ELLIPSIS_MODE_MULTILINE_START | An ellipsis is used at the start of the line of text for multiline and single line.<br>**Since**: 24<br><!--Device-ARKUI_ELLIPSIS_MODE_MULTILINE_START--><!--Device-ARKUI_ELLIPSIS_MODE_MULTILINE_START-End--> |
| ARKUI_ELLIPSIS_MODE_MULTILINE_CENTER | An ellipsis is used at the center of the line of text for multiline and single line.<br>**Since**: 24<br><!--Device-ARKUI_ELLIPSIS_MODE_MULTILINE_CENTER--><!--Device-ARKUI_ELLIPSIS_MODE_MULTILINE_CENTER-End--> |

### ArkUI_KeyboardAppearance

```c
enum ArkUI_KeyboardAppearance
```

**Description**

Enumerates the appearance of the keyboard when the text box is focused.

<!--Device-enum ArkUI_KeyboardAppearance--><!--Device-enum ArkUI_KeyboardAppearance-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 15

| Enum item | Description |
| -- | -- |
| ARKUI_KEYBOARD_APPEARANCE_NONE_IMMERSIVE = 0 | Default appearance mode, won't adopt immersive styles.<br>**Since**: 15<br><!--Device-ARKUI_KEYBOARD_APPEARANCE_NONE_IMMERSIVE = 0--><!--Device-ARKUI_KEYBOARD_APPEARANCE_NONE_IMMERSIVE = 0-End--> |
| ARKUI_KEYBOARD_APPEARANCE_IMMERSIVE = 1 | Immersive mode.<br>**Since**: 15<br><!--Device-ARKUI_KEYBOARD_APPEARANCE_IMMERSIVE = 1--><!--Device-ARKUI_KEYBOARD_APPEARANCE_IMMERSIVE = 1-End--> |
| ARKUI_KEYBOARD_APPEARANCE_LIGHT_IMMERSIVE = 2 | Light immersive style.<br>**Since**: 15<br><!--Device-ARKUI_KEYBOARD_APPEARANCE_LIGHT_IMMERSIVE = 2--><!--Device-ARKUI_KEYBOARD_APPEARANCE_LIGHT_IMMERSIVE = 2-End--> |
| ARKUI_KEYBOARD_APPEARANCE_DARK_IMMERSIVE = 3 | Dark immersive style.<br>**Since**: 15<br><!--Device-ARKUI_KEYBOARD_APPEARANCE_DARK_IMMERSIVE = 3--><!--Device-ARKUI_KEYBOARD_APPEARANCE_DARK_IMMERSIVE = 3-End--> |

### ArkUI_TextMenuItemId

```c
enum ArkUI_TextMenuItemId
```

**Description**

Enumerates the IDs of text menu items.

<!--Device-enum ArkUI_TextMenuItemId--><!--Device-enum ArkUI_TextMenuItemId-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 22

| Enum item | Description |
| -- | -- |
| ARKUI_TEXT_MENU_ITEM_ID_CUT = 0 | Cut.<br><!--Device-ARKUI_TEXT_MENU_ITEM_ID_CUT = 0--><!--Device-ARKUI_TEXT_MENU_ITEM_ID_CUT = 0-End--> |
| ARKUI_TEXT_MENU_ITEM_ID_COPY = 1 | Copy.<br><!--Device-ARKUI_TEXT_MENU_ITEM_ID_COPY = 1--><!--Device-ARKUI_TEXT_MENU_ITEM_ID_COPY = 1-End--> |
| ARKUI_TEXT_MENU_ITEM_ID_PASTE = 2 | Paste.<br><!--Device-ARKUI_TEXT_MENU_ITEM_ID_PASTE = 2--><!--Device-ARKUI_TEXT_MENU_ITEM_ID_PASTE = 2-End--> |
| ARKUI_TEXT_MENU_ITEM_ID_SELECT_ALL = 3 | Select all.<br><!--Device-ARKUI_TEXT_MENU_ITEM_ID_SELECT_ALL = 3--><!--Device-ARKUI_TEXT_MENU_ITEM_ID_SELECT_ALL = 3-End--> |
| ARKUI_TEXT_MENU_ITEM_ID_COLLABORATION_SERVICE = 4 | Collaboration service that provides cross-device interaction capabilities, such as cross-device camera access.<br><!--Device-ARKUI_TEXT_MENU_ITEM_ID_COLLABORATION_SERVICE = 4--><!--Device-ARKUI_TEXT_MENU_ITEM_ID_COLLABORATION_SERVICE = 4-End--> |
| ARKUI_TEXT_MENU_ITEM_ID_CAMERA_INPUT = 5 | Camera input.<br><!--Device-ARKUI_TEXT_MENU_ITEM_ID_CAMERA_INPUT = 5--><!--Device-ARKUI_TEXT_MENU_ITEM_ID_CAMERA_INPUT = 5-End--> |
| ARKUI_TEXT_MENU_ITEM_ID_AI_WRITER = 6 | AI-assisted writing. This menu item depends on a large language model to take effect.<br><!--Device-ARKUI_TEXT_MENU_ITEM_ID_AI_WRITER = 6--><!--Device-ARKUI_TEXT_MENU_ITEM_ID_AI_WRITER = 6-End--> |
| ARKUI_TEXT_MENU_ITEM_ID_TRANSLATE = 7 | ID for the translate menu item. The translation service is provided for the selected text.<br><!--Device-ARKUI_TEXT_MENU_ITEM_ID_TRANSLATE = 7--><!--Device-ARKUI_TEXT_MENU_ITEM_ID_TRANSLATE = 7-End--> |
| ARKUI_TEXT_MENU_ITEM_ID_SEARCH = 8 | Search. This menu item launches a browser to search for the selected text.<br><!--Device-ARKUI_TEXT_MENU_ITEM_ID_SEARCH = 8--><!--Device-ARKUI_TEXT_MENU_ITEM_ID_SEARCH = 8-End--> |
| ARKUI_TEXT_MENU_ITEM_ID_SHARE = 9 | ID for the share menu item. This menu item launches a window for sharing the selected text.<br><!--Device-ARKUI_TEXT_MENU_ITEM_ID_SHARE = 9--><!--Device-ARKUI_TEXT_MENU_ITEM_ID_SHARE = 9-End--> |
| ARKUI_TEXT_MENU_ITEM_ID_URL = 10 | ID for the URL menu item. This menu item provides the redirection service for the selected URL, launching a browser search or application page.<br><!--Device-ARKUI_TEXT_MENU_ITEM_ID_URL = 10--><!--Device-ARKUI_TEXT_MENU_ITEM_ID_URL = 10-End--> |
| ARKUI_TEXT_MENU_ITEM_ID_EMAIL = 11 | ID for the email menu item. This menu item provides the redirection service for the selected email address, launching the email application.<br><!--Device-ARKUI_TEXT_MENU_ITEM_ID_EMAIL = 11--><!--Device-ARKUI_TEXT_MENU_ITEM_ID_EMAIL = 11-End--> |
| ARKUI_TEXT_MENU_ITEM_ID_PHONE_NUMBER = 12 | ID for the phone call menu item. This menu item provides the redirection service for the selected phone number, launching the phone dialer page.<br><!--Device-ARKUI_TEXT_MENU_ITEM_ID_PHONE_NUMBER = 12--><!--Device-ARKUI_TEXT_MENU_ITEM_ID_PHONE_NUMBER = 12-End--> |
| ARKUI_TEXT_MENU_ITEM_ID_ADDRESS = 13 | ID for the navigation menu item. This menu item provides the redirection service for the selected address, launching the map application.<br><!--Device-ARKUI_TEXT_MENU_ITEM_ID_ADDRESS = 13--><!--Device-ARKUI_TEXT_MENU_ITEM_ID_ADDRESS = 13-End--> |
| ARKUI_TEXT_MENU_ITEM_ID_DATA_TIME = 14 | ID for the event creation menu item. This menu item provides the redirection service for the selected date and time, launching the page for creating a calendar event.<br><!--Device-ARKUI_TEXT_MENU_ITEM_ID_DATA_TIME = 14--><!--Device-ARKUI_TEXT_MENU_ITEM_ID_DATA_TIME = 14-End--> |
| ARKUI_TEXT_MENU_ITEM_ID_ASK_AI = 15 | Ask AI. This menu item provides the AI query capability for the selected text. This menu item depends on a large language model to take effect.<br><!--Device-ARKUI_TEXT_MENU_ITEM_ID_ASK_AI = 15--><!--Device-ARKUI_TEXT_MENU_ITEM_ID_ASK_AI = 15-End--> |
| ARKUI_TEXT_MENU_ITEM_ID_AUTO_FILL = 16 | Autofill. For example, the account and password can be automatically filled.<br>**Since**: 24<br><!--Device-ARKUI_TEXT_MENU_ITEM_ID_AUTO_FILL = 16--><!--Device-ARKUI_TEXT_MENU_ITEM_ID_AUTO_FILL = 16-End--> |
| ARKUI_TEXT_MENU_ITEM_ID_PASSWORD_VAULT = 17 | Password vault.<br>**Since**: 24<br><!--Device-ARKUI_TEXT_MENU_ITEM_ID_PASSWORD_VAULT = 17--><!--Device-ARKUI_TEXT_MENU_ITEM_ID_PASSWORD_VAULT = 17-End--> |
| ARKUI_TEXT_MENU_ITEM_ID_TRANSLATE_INPUT = 18 | Quick translation.<br>**Since**: 26.1.0<br><!--Device-ARKUI_TEXT_MENU_ITEM_ID_TRANSLATE_INPUT = 18--><!--Device-ARKUI_TEXT_MENU_ITEM_ID_TRANSLATE_INPUT = 18-End--> |
| ARKUI_TEXT_MENU_ITEM_ID_APP_RESERVED_BEGIN = 10000 | Start ID of a custom menu item. In addition to the built-in menu item IDs, you can also customize menu item IDs.<br><!--Device-ARKUI_TEXT_MENU_ITEM_ID_APP_RESERVED_BEGIN = 10000--><!--Device-ARKUI_TEXT_MENU_ITEM_ID_APP_RESERVED_BEGIN = 10000-End--> |
| ARKUI_TEXT_MENU_ITEM_ID_APP_RESERVED_END = 20000 | End ID of a custom menu item. In addition to the built-in menu item IDs, you can also customize menu item IDs.<br><!--Device-ARKUI_TEXT_MENU_ITEM_ID_APP_RESERVED_END = 20000--><!--Device-ARKUI_TEXT_MENU_ITEM_ID_APP_RESERVED_END = 20000-End--> |

### OH_ArkUI_LineBreakStrategy

```c
enum OH_ArkUI_LineBreakStrategy
```

**Description**

Enumerates line break policies.

<!--Device-enum OH_ArkUI_LineBreakStrategy--><!--Device-enum OH_ArkUI_LineBreakStrategy-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

| Enum item | Description |
| -- | -- |
| OH_ARKUI_LINE_BREAK_STRATEGY_GREEDY = 0 | Greedy mode.<br>Places as many words on a line as possible and moves to the next line only if no more words can fit into the same line.<br>**Since**: 24<br><!--Device-OH_ARKUI_LINE_BREAK_STRATEGY_GREEDY = 0--><!--Device-OH_ARKUI_LINE_BREAK_STRATEGY_GREEDY = 0-End--> |
| OH_ARKUI_LINE_BREAK_STRATEGY_HIGH_QUALITY = 1 | High-quality mode.<br>Fills in lines as much as possible on the basis of **BALANCED**, which may results in a large blank area on the last line.<br>**Since**: 24<br><!--Device-OH_ARKUI_LINE_BREAK_STRATEGY_HIGH_QUALITY = 1--><!--Device-OH_ARKUI_LINE_BREAK_STRATEGY_HIGH_QUALITY = 1-End--> |
| OH_ARKUI_LINE_BREAK_STRATEGY_BALANCE = 2 | Balance mode.<br>Without splitting words, the width of each line in a paragraph is the same as much as possible.<br>**Since**: 24<br><!--Device-OH_ARKUI_LINE_BREAK_STRATEGY_BALANCE = 2--><!--Device-OH_ARKUI_LINE_BREAK_STRATEGY_BALANCE = 2-End--> |

### OH_ArkUI_StrokeJoinStyle

```c
enum OH_ArkUI_StrokeJoinStyle
```

**Description**

Enumerates the join styles of a text stroke.

<!--Device-enum OH_ArkUI_StrokeJoinStyle--><!--Device-enum OH_ArkUI_StrokeJoinStyle-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_ARKUI_STROKE_JOIN_STYLE_MITER_JOIN = 0 | Miter join. The text stroke joins with a sharp corner.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_STROKE_JOIN_STYLE_MITER_JOIN = 0--><!--Device-OH_ARKUI_STROKE_JOIN_STYLE_MITER_JOIN = 0-End--> |
| OH_ARKUI_STROKE_JOIN_STYLE_ROUND_JOIN = 1 | Round join. The text stroke joins with a rounded corner.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_STROKE_JOIN_STYLE_ROUND_JOIN = 1--><!--Device-OH_ARKUI_STROKE_JOIN_STYLE_ROUND_JOIN = 1-End--> |
| OH_ARKUI_STROKE_JOIN_STYLE_BEVEL_JOIN = 2 | Bevel join. The text stroke joins with a beveled corner.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_STROKE_JOIN_STYLE_BEVEL_JOIN = 2--><!--Device-OH_ARKUI_STROKE_JOIN_STYLE_BEVEL_JOIN = 2-End--> |

### ArkUI_TextSpanType

```c
enum ArkUI_TextSpanType
```

**Description**

Enumerates the recognition types of a custom text selection menu.

<!--Device-enum ArkUI_TextSpanType--><!--Device-enum ArkUI_TextSpanType-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 22

| Enum item | Description |
| -- | -- |
| ARKUI_TEXT_SPAN_TYPE_TEXT = 0 | The span type only contains text.<br><!--Device-ARKUI_TEXT_SPAN_TYPE_TEXT = 0--><!--Device-ARKUI_TEXT_SPAN_TYPE_TEXT = 0-End--> |
| ARKUI_TEXT_SPAN_TYPE_IMAGE = 1 | The span type only contains image.<br><!--Device-ARKUI_TEXT_SPAN_TYPE_IMAGE = 1--><!--Device-ARKUI_TEXT_SPAN_TYPE_IMAGE = 1-End--> |
| ARKUI_TEXT_SPAN_TYPE_MIXED = 2 | The span type contains both text and image.<br><!--Device-ARKUI_TEXT_SPAN_TYPE_MIXED = 2--><!--Device-ARKUI_TEXT_SPAN_TYPE_MIXED = 2-End--> |
| ARKUI_TEXT_SPAN_TYPE_DEFAULT = 3 | If this type and other types are set, the menu corresponding to the type of the selected text is displayed after the text is selected. If this type is set but other types are not set, the menu corresponding to this type is displayed after the text is selected. For example, if there are two menus whose recognition types are **ARKUI_TEXT_SPAN_TYPE_TEXT** and **ARKUI_TEXT_SPAN_TYPE_DEFAULT** respectively, the menu corresponding to **ARKUI_TEXT_SPAN_TYPE_TEXT** is displayed when the text is selected, and the menu corresponding to **ARKUI_TEXT_SPAN_TYPE_DEFAULT** is displayed when the image is selected.<br><!--Device-ARKUI_TEXT_SPAN_TYPE_DEFAULT = 3--><!--Device-ARKUI_TEXT_SPAN_TYPE_DEFAULT = 3-End--> |

### ArkUI_TextResponseType

```c
enum ArkUI_TextResponseType
```

**Description**

Enumerates the response types of a custom text selection menu.

<!--Device-enum ArkUI_TextResponseType--><!--Device-enum ArkUI_TextResponseType-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 22

| Enum item | Description |
| -- | -- |
| ARKUI_TEXT_RESPONSE_TYPE_RIGHT_CLICK = 0 | The menu is displayed when the component is right-clicked.<br><!--Device-ARKUI_TEXT_RESPONSE_TYPE_RIGHT_CLICK = 0--><!--Device-ARKUI_TEXT_RESPONSE_TYPE_RIGHT_CLICK = 0-End--> |
| ARKUI_TEXT_RESPONSE_TYPE_LONG_PRESS = 1 | The menu is displayed when the component is long-pressed.<br><!--Device-ARKUI_TEXT_RESPONSE_TYPE_LONG_PRESS = 1--><!--Device-ARKUI_TEXT_RESPONSE_TYPE_LONG_PRESS = 1-End--> |
| ARKUI_TEXT_RESPONSE_TYPE_SELECT = 2 | The menu is displayed when the component is selected.<br><!--Device-ARKUI_TEXT_RESPONSE_TYPE_SELECT = 2--><!--Device-ARKUI_TEXT_RESPONSE_TYPE_SELECT = 2-End--> |
| ARKUI_TEXT_RESPONSE_TYPE_DEFAULT = 3 | If this type and other types are set, the menu corresponding to the type is displayed when the operation of another type is triggered. If this type is set but other types are not set, the menu corresponding to this type is displayed when the operation of another type is triggered. For example, if there are two menus whose response types are **ARKUI_TEXT_RESPONSE_TYPE_RIGHT_CLICK** and **ARKUI_TEXT_RESPONSE_TYPE_DEFAULT** respectively, the menu corresponding to **ARKUI_TEXT_RESPONSE_TYPE_RIGHT_CLICK** is displayed when you right-click the menu, and the menu corresponding to **ARKUI_TEXT_RESPONSE_TYPE_DEFAULT** is displayed when you hold down the right mouse button.<br><!--Device-ARKUI_TEXT_RESPONSE_TYPE_DEFAULT = 3--><!--Device-ARKUI_TEXT_RESPONSE_TYPE_DEFAULT = 3-End--> |


## Function description

### ArkUI_TextCreateMenuCallback()

```c
typedef void (*ArkUI_TextCreateMenuCallback)(ArkUI_TextMenuItemArray* items, void* userData)
```

**Description**

Callback for the text menu creation event. This callback is triggered when a text menu is created, allowing you toset menu data in it.

<!--Device-typedef void (*ArkUI_TextCreateMenuCallback)(ArkUI_TextMenuItemArray* items, void* userData)--><!--Device-typedef void (*ArkUI_TextCreateMenuCallback)(ArkUI_TextMenuItemArray* items, void* userData)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_TextMenuItemArray](capi-arkui-nativemodule-arkui-textmenuitemarray.md)\* items | Pointer to the **ArkUI_TextMenuItemArray** object, which is created and released by the system. You can call [OH_ArkUI_TextMenuItemArray_Insert](capi-native-type-h.md#oh_arkui_textmenuitemarray_insert) and [OH_ArkUI_TextMenuItemArray_Erase](capi-native-type-h.md#oh_arkui_textmenuitemarray_erase) to modify the array in the callback. |
| void\* userData | Pointer to the user-defined data, which is passed by you when registering the callback and returned as-is when the callback is triggered. It is used to obtain context data in the callback. The value **null**<br>indicates that no custom data is passed. |

### ArkUI_TextPrepareMenuCallback()

```c
typedef void (*ArkUI_TextPrepareMenuCallback)(ArkUI_TextMenuItemArray* items, void* userData)
```

**Description**

Callback for the text menu preparation event. This callback is called when the text selection area changes andbefore the menu is displayed, allowing you to set menu data in it.

<!--Device-typedef void (*ArkUI_TextPrepareMenuCallback)(ArkUI_TextMenuItemArray* items, void* userData)--><!--Device-typedef void (*ArkUI_TextPrepareMenuCallback)(ArkUI_TextMenuItemArray* items, void* userData)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_TextMenuItemArray](capi-arkui-nativemodule-arkui-textmenuitemarray.md)\* items | Pointer to the **ArkUI_TextMenuItemArray** object, which is created and released by the system. You can call [OH_ArkUI_TextMenuItemArray_Insert](capi-native-type-h.md#oh_arkui_textmenuitemarray_insert) and [OH_ArkUI_TextMenuItemArray_Erase](capi-native-type-h.md#oh_arkui_textmenuitemarray_erase) to modify the array in the callback. |
| void\* userData | Pointer to the user-defined data, which is passed by you when registering the callback and returned as-is when the callback is triggered. It is used to obtain context data in the callback. The value **null**<br>means no custom data is passed. |

### ArkUI_TextMenuItemClickCallback()

```c
typedef bool (*ArkUI_TextMenuItemClickCallback)(const ArkUI_TextMenuItem* item, int32_t start, int32_t end, void* userData)
```

**Description**

The text menu item click callback function.

<!--Device-typedef bool (*ArkUI_TextMenuItemClickCallback)(const ArkUI_TextMenuItem* item, int32_t start, int32_t end, void* userData)--><!--Device-typedef bool (*ArkUI_TextMenuItemClickCallback)(const ArkUI_TextMenuItem* item, int32_t start, int32_t end, void* userData)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_TextMenuItem](capi-arkui-nativemodule-arkui-textmenuitem.md)\* item | The menu item click. |
| int32_t start | The start offset of the selected content. |
| int32_t end | The end offset of the selected content. |
| void\* userData | The user data. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | bool Return True, the event is consumed, false otherwise. |

### OH_ArkUI_ShowCounterConfig_Create()

```c
ArkUI_ShowCounterConfig* OH_ArkUI_ShowCounterConfig_Create()
```

**Description**

Creates a text input counter configuration object. When this object is no longer used, call [OH_ArkUI_ShowCounterConfig_Dispose](capi-text-common-h.md#oh_arkui_showcounterconfig_dispose) to dispose of it.

<!--Device-ArkUI_ShowCounterConfig* OH_ArkUI_ShowCounterConfig_Create()--><!--Device-ArkUI_ShowCounterConfig* OH_ArkUI_ShowCounterConfig_Create()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 22

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ShowCounterConfig\*](capi-arkui-nativemodule-arkui-showcounterconfig.md) | Pointer to the text input counter configuration object. |

### OH_ArkUI_ShowCounterConfig_Dispose()

```c
void OH_ArkUI_ShowCounterConfig_Dispose(ArkUI_ShowCounterConfig* config)
```

**Description**

Disposes of the text input counter configuration object created by [OH_ArkUI_ShowCounterConfig_Create](capi-text-common-h.md#oh_arkui_showcounterconfig_create).

<!--Device-void OH_ArkUI_ShowCounterConfig_Dispose(ArkUI_ShowCounterConfig* config)--><!--Device-void OH_ArkUI_ShowCounterConfig_Dispose(ArkUI_ShowCounterConfig* config)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ShowCounterConfig](capi-arkui-nativemodule-arkui-showcounterconfig.md)\* config | Pointer to the text input counter configuration object to be disposed of. |

### OH_ArkUI_ShowCounterConfig_SetCounterTextColor()

```c
void OH_ArkUI_ShowCounterConfig_SetCounterTextColor(ArkUI_ShowCounterConfig* config, uint32_t color)
```

**Description**

Sets the text color of the counter when the text input has not reached the maximum character limit. If this API is not called, the default color is **0x66182431**, displayed as gray.

<!--Device-void OH_ArkUI_ShowCounterConfig_SetCounterTextColor(ArkUI_ShowCounterConfig* config, uint32_t color)--><!--Device-void OH_ArkUI_ShowCounterConfig_SetCounterTextColor(ArkUI_ShowCounterConfig* config, uint32_t color)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ShowCounterConfig](capi-arkui-nativemodule-arkui-showcounterconfig.md)\* config | Pointer to the text input counter configuration object. It must be created using **<br>OH_ArkUI_ShowCounterConfig_Create()** before use. |
| uint32_t color | Text color of the counter when the text input has not reached the maximum character limit, in 0xARGB format. |

### OH_ArkUI_ShowCounterConfig_SetCounterTextOverflowColor()

```c
void OH_ArkUI_ShowCounterConfig_SetCounterTextOverflowColor(ArkUI_ShowCounterConfig* config, uint32_t color)
```

**Description**

Sets the text color of the counter when the text input exceeds the maximum character limit. If this API is not called, the default color is **0x99FA2A2D**, displayed as red.

<!--Device-void OH_ArkUI_ShowCounterConfig_SetCounterTextOverflowColor(ArkUI_ShowCounterConfig* config, uint32_t color)--><!--Device-void OH_ArkUI_ShowCounterConfig_SetCounterTextOverflowColor(ArkUI_ShowCounterConfig* config, uint32_t color)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ShowCounterConfig](capi-arkui-nativemodule-arkui-showcounterconfig.md)\* config | Pointer to the text input counter configuration object. |
| uint32_t color | Text color of the counter when the text input exceeds the maximum character limit, in 0xARGB format. |

### OH_ArkUI_ShowCounterConfig_GetCounterTextColor()

```c
uint32_t OH_ArkUI_ShowCounterConfig_GetCounterTextColor(ArkUI_ShowCounterConfig* config)
```

**Description**

Obtains the text color of the counter when the text input has not reached the maximum character limit.

<!--Device-uint32_t OH_ArkUI_ShowCounterConfig_GetCounterTextColor(ArkUI_ShowCounterConfig* config)--><!--Device-uint32_t OH_ArkUI_ShowCounterConfig_GetCounterTextColor(ArkUI_ShowCounterConfig* config)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ShowCounterConfig](capi-arkui-nativemodule-arkui-showcounterconfig.md)\* config | Pointer to the text input counter configuration object. |

**Returns**:

| Type | Description |
| -- | -- |
| uint32_t | Text color of the counter when the text input has not reached the maximum character limit, in 0xARGB format. **0** is returned if the color is not set using [OH_ArkUI_ShowCounterConfig_SetCounterTextColor](capi-text-common-h.md#oh_arkui_showcounterconfig_setcountertextcolor); otherwise, the set color value is returned. |

### OH_ArkUI_ShowCounterConfig_GetCounterTextOverflowColor()

```c
uint32_t OH_ArkUI_ShowCounterConfig_GetCounterTextOverflowColor(ArkUI_ShowCounterConfig* config)
```

**Description**

Obtains the text color of the counter when the text input exceeds the maximum character limit.

<!--Device-uint32_t OH_ArkUI_ShowCounterConfig_GetCounterTextOverflowColor(ArkUI_ShowCounterConfig* config)--><!--Device-uint32_t OH_ArkUI_ShowCounterConfig_GetCounterTextOverflowColor(ArkUI_ShowCounterConfig* config)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ShowCounterConfig](capi-arkui-nativemodule-arkui-showcounterconfig.md)\* config | Pointer to the text input counter configuration object. |

**Returns**:

| Type | Description |
| -- | -- |
| uint32_t | Text color of the counter when the text input exceeds the maximum character limit, in 0xARGB format. **0** is returned if the color is not set using [OH_ArkUI_ShowCounterConfig_SetCounterTextOverflowColor](capi-text-common-h.md#oh_arkui_showcounterconfig_setcountertextoverflowcolor); otherwise, the set color value is returned. |

### OH_ArkUI_TextMenuItem_Create()

```c
ArkUI_TextMenuItem* OH_ArkUI_TextMenuItem_Create()
```

**Description**

Creates a text menu item object for customizing the text selection menu or extending the system menu. It is applicable when custom menu items need to be added, such as sharing to a specific platform or performing custom editing operations. When this object is no longer used, call [OH_ArkUI_TextMenuItem_Dispose](capi-text-common-h.md#oh_arkui_textmenuitem_dispose) to dispose of it.

<!--Device-ArkUI_TextMenuItem* OH_ArkUI_TextMenuItem_Create()--><!--Device-ArkUI_TextMenuItem* OH_ArkUI_TextMenuItem_Create()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 22

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_TextMenuItem\*](capi-arkui-nativemodule-arkui-textmenuitem.md) | Pointer to the text menu item object, used to represent a single menu item in the text selection menu. |

### OH_ArkUI_TextMenuItem_Dispose()

```c
void OH_ArkUI_TextMenuItem_Dispose(ArkUI_TextMenuItem* textMenuItem)
```

**Description**

Disposes of the text menu item object created by [OH_ArkUI_TextMenuItem_Create](capi-text-common-h.md#oh_arkui_textmenuitem_create).

<!--Device-void OH_ArkUI_TextMenuItem_Dispose(ArkUI_TextMenuItem* textMenuItem)--><!--Device-void OH_ArkUI_TextMenuItem_Dispose(ArkUI_TextMenuItem* textMenuItem)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_TextMenuItem](capi-arkui-nativemodule-arkui-textmenuitem.md)\* textMenuItem | Pointer to the **ArkUI_TextMenuItem** object. |

### OH_ArkUI_TextEditMenuOptions_Create()

```c
ArkUI_TextEditMenuOptions* OH_ArkUI_TextEditMenuOptions_Create()
```

**Description**

Creates a text menu extension object for extending the text editing menu functionality. It is applicable when custom menu items need to be added to the text editing component, such as inserting special characters or performing quick formatting. When this object is no longer used, call [OH_ArkUI_TextEditMenuOptions_Dispose](capi-text-common-h.md#oh_arkui_texteditmenuoptions_dispose) to dispose of it.

<!--Device-ArkUI_TextEditMenuOptions* OH_ArkUI_TextEditMenuOptions_Create()--><!--Device-ArkUI_TextEditMenuOptions* OH_ArkUI_TextEditMenuOptions_Create()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 22

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_TextEditMenuOptions\*](capi-arkui-nativemodule-arkui-texteditmenuoptions.md) | Pointer to the text menu extension object, used to extend the functionality of the text editing menu. |

### OH_ArkUI_TextEditMenuOptions_Dispose()

```c
void OH_ArkUI_TextEditMenuOptions_Dispose(ArkUI_TextEditMenuOptions* editMenuOptions)
```

**Description**

Disposes of the text menu extension object created by [OH_ArkUI_TextEditMenuOptions_Create](capi-text-common-h.md#oh_arkui_texteditmenuoptions_create).

<!--Device-void OH_ArkUI_TextEditMenuOptions_Dispose(ArkUI_TextEditMenuOptions* editMenuOptions)--><!--Device-void OH_ArkUI_TextEditMenuOptions_Dispose(ArkUI_TextEditMenuOptions* editMenuOptions)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_TextEditMenuOptions](capi-arkui-nativemodule-arkui-texteditmenuoptions.md)\* editMenuOptions | Pointer to the **ArkUI_TextEditMenuOptions** object. |

### OH_ArkUI_TextSelectionMenuOptions_Create()

```c
ArkUI_TextSelectionMenuOptions* OH_ArkUI_TextSelectionMenuOptions_Create()
```

**Description**

Creates a custom text selection menu object for configuring the content and behavior of the text selection menu. It is applicable when the text selection menu needs to be fully customized, such as replacing the default menu and adding application-specific operations. When this object is no longer used, call [OH_ArkUI_TextSelectionMenuOptions_Dispose](capi-text-common-h.md#oh_arkui_textselectionmenuoptions_dispose) to dispose of it.

<!--Device-ArkUI_TextSelectionMenuOptions* OH_ArkUI_TextSelectionMenuOptions_Create()--><!--Device-ArkUI_TextSelectionMenuOptions* OH_ArkUI_TextSelectionMenuOptions_Create()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 22

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_TextSelectionMenuOptions\*](capi-arkui-nativemodule-arkui-textselectionmenuoptions.md) | Pointer to the custom text selection menu object, used for custom configuration of menu content, styles, and behavior. |

### OH_ArkUI_TextSelectionMenuOptions_Dispose()

```c
void OH_ArkUI_TextSelectionMenuOptions_Dispose(ArkUI_TextSelectionMenuOptions* selectionMenuOptions)
```

**Description**

Disposes of the custom text selection menu object created by [OH_ArkUI_TextSelectionMenuOptions_Create](capi-text-common-h.md#oh_arkui_textselectionmenuoptions_create).

<!--Device-void OH_ArkUI_TextSelectionMenuOptions_Dispose(ArkUI_TextSelectionMenuOptions* selectionMenuOptions)--><!--Device-void OH_ArkUI_TextSelectionMenuOptions_Dispose(ArkUI_TextSelectionMenuOptions* selectionMenuOptions)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_TextSelectionMenuOptions](capi-arkui-nativemodule-arkui-textselectionmenuoptions.md)\* selectionMenuOptions | Pointer to the **ArkUI_TextSelectionMenuOptions** object. |

### OH_ArkUI_TextContentBaseController_Create()

```c
ArkUI_TextContentBaseController* OH_ArkUI_TextContentBaseController_Create()
```

**Description**

Creates a text content base controller object. When this object is no longer used, call [OH_ArkUI_TextContentBaseController_Dispose](capi-text-common-h.md#oh_arkui_textcontentbasecontroller_dispose) to dispose of it.

<!--Device-ArkUI_TextContentBaseController* OH_ArkUI_TextContentBaseController_Create()--><!--Device-ArkUI_TextContentBaseController* OH_ArkUI_TextContentBaseController_Create()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 23

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_TextContentBaseController\*](capi-arkui-nativemodule-arkui-textcontentbasecontroller.md) | Pointer to the text content base controller object, used for content control of text components, supporting operations such as obtaining, setting, and updating text content. |

### OH_ArkUI_TextContentBaseController_Dispose()

```c
void OH_ArkUI_TextContentBaseController_Dispose(ArkUI_TextContentBaseController* controller)
```

**Description**

Disposes of the text content base controller object created by [OH_ArkUI_TextContentBaseController_Create](capi-text-common-h.md#oh_arkui_textcontentbasecontroller_create).

<!--Device-void OH_ArkUI_TextContentBaseController_Dispose(ArkUI_TextContentBaseController* controller)--><!--Device-void OH_ArkUI_TextContentBaseController_Dispose(ArkUI_TextContentBaseController* controller)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_TextContentBaseController](capi-arkui-nativemodule-arkui-textcontentbasecontroller.md)\* controller | Pointer to the controller object to be disposed. |

### OH_ArkUI_TextContentBaseController_DeleteBackward()

```c
void OH_ArkUI_TextContentBaseController_DeleteBackward(ArkUI_TextContentBaseController* controller)
```

**Description**

Deletes the character before the cursor in editing state; deletes the last character of the text box component in other states.

<!--Device-void OH_ArkUI_TextContentBaseController_DeleteBackward(ArkUI_TextContentBaseController* controller)--><!--Device-void OH_ArkUI_TextContentBaseController_DeleteBackward(ArkUI_TextContentBaseController* controller)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_TextContentBaseController](capi-arkui-nativemodule-arkui-textcontentbasecontroller.md)\* controller | Pointer to the configuration object to be modified. |

### OH_ArkUI_TextContentBaseController_ScrollToVisible()

```c
void OH_ArkUI_TextContentBaseController_ScrollToVisible(ArkUI_TextContentBaseController *controller, int32_t start, int32_t end)
```

**Description**

Passes the start and end indexes to the bound text box component, and scrolls the text within the range to the visible area.

<!--Device-void OH_ArkUI_TextContentBaseController_ScrollToVisible(ArkUI_TextContentBaseController *controller, int32_t start, int32_t end)--><!--Device-void OH_ArkUI_TextContentBaseController_ScrollToVisible(ArkUI_TextContentBaseController *controller, int32_t start, int32_t end)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_TextContentBaseController](capi-arkui-nativemodule-arkui-textcontentbasecontroller.md) \*controller | Pointer to the configuration object to be modified. |
| int32_t start | Start text index. The start index must be less than or equal to the end index. Otherwise, the API call is invalid. The value range is [0, Total length of the text in the text box]. If the start index is less than 0, the start index is regarded as 0. If the start index is greater than the total length, the start indexis regarded as the total length. |
| int32_t end | End text index. The end index must be greater than or equal to the start index. Otherwise, the API call is invalid. The value range is [0, Total length of the text in the text box]. If the end index is less than 0, the end index is regarded as 0. If the end index is greater than the total length, the end index is regarded as the total length. |

### OH_ArkUI_DecorationStyleOptions_Create()

```c
OH_ArkUI_DecorationStyleOptions* OH_ArkUI_DecorationStyleOptions_Create()
```

**Description**

Creates a decoration style object for setting the type, style, and color of text decorative lines. It is applicable when decoration effects such as underlines or strikethroughs need to be added to text, for example, in rich text editors, hyperlink text, or price tags. When this object is no longer used, call [OH_ArkUI_DecorationStyleOptions_Destroy](capi-text-common-h.md#oh_arkui_decorationstyleoptions_destroy) to destroy it.

<!--Device-OH_ArkUI_DecorationStyleOptions* OH_ArkUI_DecorationStyleOptions_Create()--><!--Device-OH_ArkUI_DecorationStyleOptions* OH_ArkUI_DecorationStyleOptions_Create()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Returns**:

| Type | Description |
| -- | -- |
| [OH_ArkUI_DecorationStyleOptions\*](capi-arkui-nativemodule-oh-arkui-decorationstyleoptions.md) | Pointer to the decoration style object, used to define the decorative line style. |

### OH_ArkUI_DecorationStyleOptions_Destroy()

```c
void OH_ArkUI_DecorationStyleOptions_Destroy(OH_ArkUI_DecorationStyleOptions* options)
```

**Description**

Destroys the decoration style object created by [OH_ArkUI_DecorationStyleOptions_Create](capi-text-common-h.md#oh_arkui_decorationstyleoptions_create).

<!--Device-void OH_ArkUI_DecorationStyleOptions_Destroy(OH_ArkUI_DecorationStyleOptions* options)--><!--Device-void OH_ArkUI_DecorationStyleOptions_Destroy(OH_ArkUI_DecorationStyleOptions* options)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_DecorationStyleOptions](capi-arkui-nativemodule-oh-arkui-decorationstyleoptions.md)\* options | Pointer to the option object to be destroyed. |


