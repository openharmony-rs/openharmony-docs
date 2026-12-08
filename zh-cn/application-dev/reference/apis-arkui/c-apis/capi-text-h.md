# text.h

## 概述

定义Text相关的枚举和接口，用于配置文本样式、控制跑马灯效果、实现文本实体识别以及管理文本控制器等功能。适用于需要自定义文本显示效果、实现动态文本交互、识别文本中特殊实体（如地址、电话号码） 以及精确控制文本字体粗细等场景。通过这些配置接口，开发者可以灵活控制文本组件的显示效果和交互行为，提升用户体验。

**引用文件：** <arkui/text.h>

**库：** libace_ndk.z.so

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**相关模块：** [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_ArkUI_TextDataDetectorConfig](capi-arkui-nativemodule-oh-arkui-textdatadetectorconfig.md) | OH_ArkUI_TextDataDetectorConfig | 定义文本实体识别的配置，通过设置需要识别的实体类型（如电话号码、网址、邮箱、地址、日期等），在文本组件中启用对应的实体检测功能，检测到的实体将以可交互形式呈现。适用于聊天消息中自动识别联系方式、文档中提取链接等场景。 |
| [ArkUI_TextMarqueeOptions](capi-arkui-nativemodule-arkui-textmarqueeoptions.md) | ArkUI_TextMarqueeOptions | 定义文本跑马灯模式配置项，用于配置文本跑马灯效果的各项显示参数。适用于需要在有限空间内循环展示较长文本内容的场景，如通知栏滚动消息、标题滚动展示等，可有效解决文本超出显示区域时的展示问题。 |
| [OH_ArkUI_TextController](capi-arkui-nativemodule-oh-arkui-textcontroller.md) | OH_ArkUI_TextController | 定义文本组件的控制器，用于在Native侧对文本组件进行控制和交互。 可通过[OH_ArkUI_TextController_Create](capi-text-h.md#oh_arkui_textcontroller_create)创建控制器对象，创建后必须在使用完毕后调用[OH_ArkUI_TextController_Destroy](capi-text-h.md#oh_arkui_textcontroller_destroy) 接口销毁对象以释放资源，二者必须成对使用，否则会导致内存泄漏。 创建控制器后，可使用[OH_ArkUI_TextController_SetStyledString](capi-native-type-h.md#oh_arkui_textcontroller_setstyledstring)等接口设置文本组件的属性字符串， 实现对文本内容的动态管理和样式控制。适用于需要在Native层操作文本组件的场景。 |
| [OH_ArkUI_FontWeightConfigs](capi-arkui-nativemodule-oh-arkui-fontweightconfigs.md) | OH_ArkUI_FontWeightConfigs | 定义文本的字体粗细配置，适用于需要精确控制文本字体粗细或需要文本字体粗细跟随设备字体设置变化的应用场景。可以通过[OH_ArkUI_FontWeightConfigs_Create](capi-text-h.md#oh_arkui_fontweightconfigs_create) 接口创建文本字体粗细配置对象，使用完毕后必须调用[OH_ArkUI_FontWeightConfigs_Destroy](capi-text-h.md#oh_arkui_fontweightconfigs_destroy)接口销毁对象以释放资源，避免内存泄漏。配置创建后，可通过以下接口进行设置和查询：通过 [OH_ArkUI_FontWeightConfigs_SetEnableVariableFontWeight](capi-text-h.md#oh_arkui_fontweightconfigs_setenablevariablefontweight)接口设置是否启用可变字重调节，通过 [OH_ArkUI_FontWeightConfigs_GetEnableVariableFontWeight](capi-text-h.md#oh_arkui_fontweightconfigs_getenablevariablefontweight)接口获取是否启用了可变字重调节，通过 [OH_ArkUI_FontWeightConfigs_SetEnableDeviceFontWeightCategory](capi-text-h.md#oh_arkui_fontweightconfigs_setenabledevicefontweightcategory)接口设置文本字体粗细是否跟随设备的字体粗细级别更新，通过 [OH_ArkUI_FontWeightConfigs_GetEnableDeviceFontWeightCategory](capi-text-h.md#oh_arkui_fontweightconfigs_getenabledevicefontweightcategory)接口获取文本字体粗细是否跟随设备的字体粗细级别更新。当该配置对象被使用且不为空指针时， 若用户未通过接口显式设置，各项配置将使用默认值（可变字重调节默认为禁用，文本字体粗细跟随设备字体粗细级别更新默认为启用）。当该配置为空指针时，不应用默认值，文本字体粗细行为与父组件保持一致。 |
| [OH_ArkUI_FontConfigs](capi-arkui-nativemodule-oh-arkui-fontconfigs.md) | OH_ArkUI_FontConfigs | 定义文本的字体配置，当前支持通过相关接口设置和获取字体粗细配置，适用于需要自定义字体粗细显示效果的场景。 可以通过[OH_ArkUI_FontConfigs_Create](capi-text-h.md#oh_arkui_fontconfigs_create)接口创建字体配置对象，通过[OH_ArkUI_FontConfigs_Destroy](capi-text-h.md#oh_arkui_fontconfigs_destroy)接口销毁字体配置对象。 配置创建后通过[OH_ArkUI_FontConfigs_SetFontWeightConfigs](capi-text-h.md#oh_arkui_fontconfigs_setfontweightconfigs)接口设置字体粗细配置， 通过[OH_ArkUI_FontConfigs_GetFontWeightConfigs](capi-text-h.md#oh_arkui_fontconfigs_getfontweightconfigs)接口获取字体粗细配置。 |
| [OH_ArkUI_NativeModule_LineSpacingOptions](capi-arkui-nativemodule-oh-arkui-nativemodule-linespacingoptions.md) | OH_ArkUI_NativeModule_LineSpacingOptions | 定义文本行间距选项对象，用于配置文本行间距是否仅在行与行之间生效。可以通过[OH_ArkUI_NativeModule_LineSpacingOptions_Create](capi-text-h.md#oh_arkui_nativemodule_linespacingoptions_create)接口创建行间距选项对象， 创建后必须在使用完毕后调用[OH_ArkUI_NativeModule_LineSpacingOptions_Destroy](capi-text-h.md#oh_arkui_nativemodule_linespacingoptions_destroy)接口销毁对象以释放资源。二者必须成对使用，否则会导致内存泄漏。创建对象后，可使用 [OH_ArkUI_NativeModule_LineSpacingOptions_SetOnlyBetweenLines](capi-text-h.md#oh_arkui_nativemodule_linespacingoptions_setonlybetweenlines)接口设置行间距是否仅在行与行之间生效，通过 [OH_ArkUI_NativeModule_LineSpacingOptions_GetOnlyBetweenLines](capi-text-h.md#oh_arkui_nativemodule_linespacingoptions_getonlybetweenlines)接口获取行间距配置。适用于需要精确控制文本行间距显示效果的场景， 如排版要求首尾行不加行间距的文本显示。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [ArkUI_FontStyle](#arkui_fontstyle) | ArkUI_FontStyle | 定义字体样式枚举值。 |
| [ArkUI_FontWeight](#arkui_fontweight) | ArkUI_FontWeight | 定义字体粗细/字重枚举值。 |
| [ArkUI_TextHeightAdaptivePolicy](#arkui_textheightadaptivepolicy) | ArkUI_TextHeightAdaptivePolicy | 定义文本自适应高度的方式。 |
| [ArkUI_TextDataDetectorType](#arkui_textdatadetectortype) | ArkUI_TextDataDetectorType | 定义文本识别的实体类型。 |
| [ArkUI_MarqueeStartPolicy](#arkui_marqueestartpolicy) | ArkUI_MarqueeStartPolicy | 定义跑马灯启动策略枚举。 |
| [ArkUI_MarqueeUpdatePolicy](#arkui_marqueeupdatepolicy) | ArkUI_MarqueeUpdatePolicy | 定义跑马灯更新策略枚举。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [ArkUI_TextMarqueeOptions\* OH_ArkUI_TextMarqueeOptions_Create()](#oh_arkui_textmarqueeoptions_create) | 创建文本跑马灯模式配置项。当该对象不再使用时，请调用[OH_ArkUI_TextMarqueeOptions_Dispose](capi-text-h.md#oh_arkui_textmarqueeoptions_dispose)销毁，以释放资源避免内存泄漏。 |
| [void OH_ArkUI_TextMarqueeOptions_Dispose(ArkUI_TextMarqueeOptions\* option)](#oh_arkui_textmarqueeoptions_dispose) | 销毁文本跑马灯模式配置项指针。与[OH_ArkUI_TextMarqueeOptions_Create](capi-text-h.md#oh_arkui_textmarqueeoptions_create)成对使用，否则会导致内存泄漏。 |
| [void OH_ArkUI_TextMarqueeOptions_SetStart(ArkUI_TextMarqueeOptions\* option, bool start)](#oh_arkui_textmarqueeoptions_setstart) | 设置文本跑马灯模式配置项是否播放。 |
| [bool OH_ArkUI_TextMarqueeOptions_GetStart(ArkUI_TextMarqueeOptions\* option)](#oh_arkui_textmarqueeoptions_getstart) | 获取文本跑马灯模式配置项是否播放。 |
| [void OH_ArkUI_TextMarqueeOptions_SetStep(ArkUI_TextMarqueeOptions\* option, float step)](#oh_arkui_textmarqueeoptions_setstep) | 设置文本跑马灯模式配置项的步长。 |
| [float OH_ArkUI_TextMarqueeOptions_GetStep(ArkUI_TextMarqueeOptions\* option)](#oh_arkui_textmarqueeoptions_getstep) | 获取文本跑马灯模式配置项的步长。 |
| [void OH_ArkUI_TextMarqueeOptions_SetSpacing(ArkUI_TextMarqueeOptions\* option, float spacing)](#oh_arkui_textmarqueeoptions_setspacing) | 设置文本跑马灯模式配置项的首尾间距。 |
| [float OH_ArkUI_TextMarqueeOptions_GetSpacing(ArkUI_TextMarqueeOptions\* option)](#oh_arkui_textmarqueeoptions_getspacing) | 获取文本跑马灯模式配置项的首尾间距。 |
| [void OH_ArkUI_TextMarqueeOptions_SetLoop(ArkUI_TextMarqueeOptions\* option, int32_t loop)](#oh_arkui_textmarqueeoptions_setloop) | 设置文本跑马灯模式配置项的重复滚动次数，小于等于零时无限循环。 |
| [int32_t OH_ArkUI_TextMarqueeOptions_GetLoop(ArkUI_TextMarqueeOptions\* option)](#oh_arkui_textmarqueeoptions_getloop) | 获取文本跑马灯模式配置项的重复滚动的次数。 |
| [void OH_ArkUI_TextMarqueeOptions_SetFromStart(ArkUI_TextMarqueeOptions\* option, bool fromStart)](#oh_arkui_textmarqueeoptions_setfromstart) | 设置文本跑马灯模式配置项的运行方向。 |
| [bool OH_ArkUI_TextMarqueeOptions_GetFromStart(ArkUI_TextMarqueeOptions\* option)](#oh_arkui_textmarqueeoptions_getfromstart) | 获取文本跑马灯模式配置项的运行方向。 |
| [void OH_ArkUI_TextMarqueeOptions_SetDelay(ArkUI_TextMarqueeOptions\* option, int32_t delay)](#oh_arkui_textmarqueeoptions_setdelay) | 设置文本跑马灯模式配置项的每轮滚动延迟时间。 |
| [int32_t OH_ArkUI_TextMarqueeOptions_GetDelay(ArkUI_TextMarqueeOptions\* option)](#oh_arkui_textmarqueeoptions_getdelay) | 获取文本跑马灯模式配置项的每轮滚动延迟时间。 |
| [void OH_ArkUI_TextMarqueeOptions_SetFadeout(ArkUI_TextMarqueeOptions\* option, bool fadeout)](#oh_arkui_textmarqueeoptions_setfadeout) | 设置文本跑马灯模式配置项是否支持文字超长时的渐隐效果。当Text内容超出显示范围时，未完全展现的文字边缘将应用渐隐效果。 <br>若两端均有文字未完全显示，则两端同时应用渐隐效果。 <br>在渐隐效果开启状态下，[ArkUI_NodeAttributeType](capi-arkui-nodeattributetype.md#arkui_nodeattributetype)中的NODE_CLIP属性将自动锁定为true，不允许设置为false。 |
| [bool OH_ArkUI_TextMarqueeOptions_GetFadeout(ArkUI_TextMarqueeOptions\* option)](#oh_arkui_textmarqueeoptions_getfadeout) | 获取文本跑马灯模式配置项是否支持文字超长时的渐隐效果。 |
| [void OH_ArkUI_TextMarqueeOptions_SetStartPolicy(ArkUI_TextMarqueeOptions\* option, ArkUI_MarqueeStartPolicy startPolicy)](#oh_arkui_textmarqueeoptions_setstartpolicy) | 设置文本跑马灯模式配置项的启动策略。 |
| [ArkUI_MarqueeStartPolicy OH_ArkUI_TextMarqueeOptions_GetStartPolicy(ArkUI_TextMarqueeOptions\* option)](#oh_arkui_textmarqueeoptions_getstartpolicy) | 获取文本跑马灯模式配置项的启动策略。 |
| [void OH_ArkUI_TextMarqueeOptions_SetUpdatePolicy(ArkUI_TextMarqueeOptions\* option, ArkUI_MarqueeUpdatePolicy updatePolicy)](#oh_arkui_textmarqueeoptions_setupdatepolicy) | 设置文本跑马灯模式配置项的更新策略。 |
| [ArkUI_MarqueeUpdatePolicy OH_ArkUI_TextMarqueeOptions_GetUpdatePolicy(ArkUI_TextMarqueeOptions\* option)](#oh_arkui_textmarqueeoptions_getupdatepolicy) | 获取文本跑马灯模式配置项的更新策略。 |
| [OH_ArkUI_TextDataDetectorConfig\* OH_ArkUI_TextDataDetectorConfig_Create()](#oh_arkui_textdatadetectorconfig_create) | 创建一个文本实体识别配置对象。当该对象不再使用时，请调用[OH_ArkUI_TextDataDetectorConfig_Destroy](capi-text-h.md#oh_arkui_textdatadetectorconfig_destroy)销毁，以释放资源避免内存泄漏。 |
| [void OH_ArkUI_TextDataDetectorConfig_Destroy(OH_ArkUI_TextDataDetectorConfig\* config)](#oh_arkui_textdatadetectorconfig_destroy) | 销毁文本实体识别配置对象。 |
| [OH_ArkUI_TextController\* OH_ArkUI_TextController_Create()](#oh_arkui_textcontroller_create) | 创建一个文本控制器对象。当该对象不再使用时，请调用[OH_ArkUI_TextController_Destroy](capi-text-h.md#oh_arkui_textcontroller_destroy)销毁，以释放资源避免内存泄漏。 |
| [void OH_ArkUI_TextController_Destroy(OH_ArkUI_TextController\* controller)](#oh_arkui_textcontroller_destroy) | 销毁文本控制器对象。与[OH_ArkUI_TextController_Create](capi-text-h.md#oh_arkui_textcontroller_create)成对使用，否则会导致内存泄漏。 |
| [OH_ArkUI_FontWeightConfigs\* OH_ArkUI_FontWeightConfigs_Create()](#oh_arkui_fontweightconfigs_create) | 创建文本字体粗细配置对象。当该对象不再使用时，请调用[OH_ArkUI_FontWeightConfigs_Destroy](capi-text-h.md#oh_arkui_fontweightconfigs_destroy)销毁，以释放资源避免内存泄漏。 |
| [void OH_ArkUI_FontWeightConfigs_Destroy(OH_ArkUI_FontWeightConfigs\* option)](#oh_arkui_fontweightconfigs_destroy) | 销毁文本字体粗细配置对象。与[OH_ArkUI_FontWeightConfigs_Create](capi-text-h.md#oh_arkui_fontweightconfigs_create)成对使用，否则会导致内存泄漏。 若该对象已被SetFontWeightConfigs设置到FontConfigs中，应在销毁FontConfigs之后再销毁FontWeightConfigs， 或在确保FontConfigs不再使用后再销毁FontWeightConfigs，以避免FontConfigs持有无效指针。 |
| [void OH_ArkUI_FontWeightConfigs_SetEnableVariableFontWeight(OH_ArkUI_FontWeightConfigs\* option, bool enable)](#oh_arkui_fontweightconfigs_setenablevariablefontweight) | 设置是否启用可变字重调节。可变字重调节允许字体在100到900之间以任意整数值显示字重，实现更细腻的字体粗细控制。 |
| [bool OH_ArkUI_FontWeightConfigs_GetEnableVariableFontWeight(OH_ArkUI_FontWeightConfigs\* option)](#oh_arkui_fontweightconfigs_getenablevariablefontweight) | 获取文本字体粗细配置对象是否启用了可变字重调节。 |
| [void OH_ArkUI_FontWeightConfigs_SetEnableDeviceFontWeightCategory(OH_ArkUI_FontWeightConfigs\* option, bool enable)](#oh_arkui_fontweightconfigs_setenabledevicefontweightcategory) | 设置设备的字体粗细级别改变时文本字体粗细是否自动更新。设备的字体粗细级别是指系统设置中的全局字体粗细配置，用户可在系统设置中调整。 |
| [bool OH_ArkUI_FontWeightConfigs_GetEnableDeviceFontWeightCategory(OH_ArkUI_FontWeightConfigs\* option)](#oh_arkui_fontweightconfigs_getenabledevicefontweightcategory) | 获取文本字体粗细是否跟随设备的字体粗细级别更新。 |
| [OH_ArkUI_FontConfigs\* OH_ArkUI_FontConfigs_Create()](#oh_arkui_fontconfigs_create) | 创建文本字体配置对象。当该对象不再使用时，请调用[OH_ArkUI_FontConfigs_Destroy](capi-text-h.md#oh_arkui_fontconfigs_destroy)销毁，以释放资源避免内存泄漏。 |
| [void OH_ArkUI_FontConfigs_Destroy(OH_ArkUI_FontConfigs\* option)](#oh_arkui_fontconfigs_destroy) | 销毁文本字体配置对象。与[OH_ArkUI_FontConfigs_Create](capi-text-h.md#oh_arkui_fontconfigs_create)成对使用，否则会导致内存泄漏。销毁FontConfigs前， 应先销毁通过SetFontWeightConfigs设置的FontWeightConfigs对象（如果不再使用），或确保FontWeightConfigs的生命周期长于FontConfigs，以避免悬空指针问题。 |
| [void OH_ArkUI_FontConfigs_SetFontWeightConfigs(OH_ArkUI_FontConfigs\* option, OH_ArkUI_FontWeightConfigs\* fontWeightConfigs)](#oh_arkui_fontconfigs_setfontweightconfigs) | 设置文本字体配置对象的文本字体粗细配置。 |
| [OH_ArkUI_FontWeightConfigs\* OH_ArkUI_FontConfigs_GetFontWeightConfigs(OH_ArkUI_FontConfigs\* option)](#oh_arkui_fontconfigs_getfontweightconfigs) | 获取文本字体配置对象的文本字体粗细配置。 |
| [OH_ArkUI_NativeModule_LineSpacingOptions \*OH_ArkUI_NativeModule_LineSpacingOptions_Create()](#oh_arkui_nativemodule_linespacingoptions_create) | 创建文本行间距选项对象。使用完毕后需要调用[OH_ArkUI_NativeModule_LineSpacingOptions_Destroy](capi-text-h.md#oh_arkui_nativemodule_linespacingoptions_destroy)销毁对象。 |
| [void OH_ArkUI_NativeModule_LineSpacingOptions_Destroy(OH_ArkUI_NativeModule_LineSpacingOptions \*options)](#oh_arkui_nativemodule_linespacingoptions_destroy) | 销毁文本行间距选项对象。 |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_LineSpacingOptions_SetOnlyBetweenLines(OH_ArkUI_NativeModule_LineSpacingOptions \*options, bool onlyBetweenLines)](#oh_arkui_nativemodule_linespacingoptions_setonlybetweenlines) | 设置文本行间距选项的onlyBetweenLines参数。当设置为true时，行间距仅在行之间应用，首行上方和尾行下方无额外的行间距。当设置为false时，首行上方和尾行下方也会存在行间距。 |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_LineSpacingOptions_GetOnlyBetweenLines(const OH_ArkUI_NativeModule_LineSpacingOptions \*options, bool \*onlyBetweenLines)](#oh_arkui_nativemodule_linespacingoptions_getonlybetweenlines) | 获取文本行间距选项的onlyBetweenLines参数。 |

## 枚举类型说明

### ArkUI_FontStyle

```c
enum ArkUI_FontStyle
```

**描述：**

定义字体样式枚举值。

<!--Device-enum ArkUI_FontStyle--><!--Device-enum ArkUI_FontStyle-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_FONT_STYLE_NORMAL = 0 | 标准字体样式。<br><!--Device-ARKUI_FONT_STYLE_NORMAL = 0--><!--Device-ARKUI_FONT_STYLE_NORMAL = 0-End--> |
| ARKUI_FONT_STYLE_ITALIC | 斜体字体样式。<br><!--Device-ARKUI_FONT_STYLE_ITALIC--><!--Device-ARKUI_FONT_STYLE_ITALIC-End--> |

### ArkUI_FontWeight

```c
enum ArkUI_FontWeight
```

**描述：**

定义字体粗细/字重枚举值。

<!--Device-enum ArkUI_FontWeight--><!--Device-enum ArkUI_FontWeight-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_FONT_WEIGHT_W100 = 0 | 100<br><!--Device-ARKUI_FONT_WEIGHT_W100 = 0--><!--Device-ARKUI_FONT_WEIGHT_W100 = 0-End--> |
| ARKUI_FONT_WEIGHT_W200 | 200<br><!--Device-ARKUI_FONT_WEIGHT_W200--><!--Device-ARKUI_FONT_WEIGHT_W200-End--> |
| ARKUI_FONT_WEIGHT_W300 | 300<br><!--Device-ARKUI_FONT_WEIGHT_W300--><!--Device-ARKUI_FONT_WEIGHT_W300-End--> |
| ARKUI_FONT_WEIGHT_W400 | 400<br><!--Device-ARKUI_FONT_WEIGHT_W400--><!--Device-ARKUI_FONT_WEIGHT_W400-End--> |
| ARKUI_FONT_WEIGHT_W500 | 500<br><!--Device-ARKUI_FONT_WEIGHT_W500--><!--Device-ARKUI_FONT_WEIGHT_W500-End--> |
| ARKUI_FONT_WEIGHT_W600 | 600<br><!--Device-ARKUI_FONT_WEIGHT_W600--><!--Device-ARKUI_FONT_WEIGHT_W600-End--> |
| ARKUI_FONT_WEIGHT_W700 | 700<br><!--Device-ARKUI_FONT_WEIGHT_W700--><!--Device-ARKUI_FONT_WEIGHT_W700-End--> |
| ARKUI_FONT_WEIGHT_W800 | 800<br><!--Device-ARKUI_FONT_WEIGHT_W800--><!--Device-ARKUI_FONT_WEIGHT_W800-End--> |
| ARKUI_FONT_WEIGHT_W900 | 900<br><!--Device-ARKUI_FONT_WEIGHT_W900--><!--Device-ARKUI_FONT_WEIGHT_W900-End--> |
| ARKUI_FONT_WEIGHT_BOLD | 字体较粗。<br><!--Device-ARKUI_FONT_WEIGHT_BOLD--><!--Device-ARKUI_FONT_WEIGHT_BOLD-End--> |
| ARKUI_FONT_WEIGHT_NORMAL | 字体粗细正常，与ARKUI_FONT_WEIGHT_NORMAL相同。<br><!--Device-ARKUI_FONT_WEIGHT_NORMAL--><!--Device-ARKUI_FONT_WEIGHT_NORMAL-End--> |
| ARKUI_FONT_WEIGHT_BOLDER | 字体非常粗。<br><!--Device-ARKUI_FONT_WEIGHT_BOLDER--><!--Device-ARKUI_FONT_WEIGHT_BOLDER-End--> |
| ARKUI_FONT_WEIGHT_LIGHTER | 字体较细。<br><!--Device-ARKUI_FONT_WEIGHT_LIGHTER--><!--Device-ARKUI_FONT_WEIGHT_LIGHTER-End--> |
| ARKUI_FONT_WEIGHT_MEDIUM | 字体粗细适中。<br><!--Device-ARKUI_FONT_WEIGHT_MEDIUM--><!--Device-ARKUI_FONT_WEIGHT_MEDIUM-End--> |
| ARKUI_FONT_WEIGHT_REGULAR | 字体粗细正常，与ARKUI_FONT_WEIGHT_NORMAL相同。<br><!--Device-ARKUI_FONT_WEIGHT_REGULAR--><!--Device-ARKUI_FONT_WEIGHT_REGULAR-End--> |

### ArkUI_TextHeightAdaptivePolicy

```c
enum ArkUI_TextHeightAdaptivePolicy
```

**描述：**

定义文本自适应高度的方式。

<!--Device-enum ArkUI_TextHeightAdaptivePolicy--><!--Device-enum ArkUI_TextHeightAdaptivePolicy-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_TEXT_HEIGHT_ADAPTIVE_POLICY_MAX_LINES_FIRST = 0 | 设置文本高度自适应方式为以MaxLines优先。优先保持最大行数（maxLines）设置，当文本内容超出显示区域时，优先满足maxLines限制，超出部分可能被截断或通过其他方式处理。<br><!--Device-ARKUI_TEXT_HEIGHT_ADAPTIVE_POLICY_MAX_LINES_FIRST = 0--><!--Device-ARKUI_TEXT_HEIGHT_ADAPTIVE_POLICY_MAX_LINES_FIRST = 0-End--> |
| ARKUI_TEXT_HEIGHT_ADAPTIVE_POLICY_MIN_FONT_SIZE_FIRST | 设置文本高度自适应方式为以缩小字体优先。当文本内容超出显示区域时，优先通过缩小字体大小来适应高度限制，确保文本完整显示，字体大小会在允许范围内自动调整。<br><!--Device-ARKUI_TEXT_HEIGHT_ADAPTIVE_POLICY_MIN_FONT_SIZE_FIRST--><!--Device-ARKUI_TEXT_HEIGHT_ADAPTIVE_POLICY_MIN_FONT_SIZE_FIRST-End--> |
| ARKUI_TEXT_HEIGHT_ADAPTIVE_POLICY_LAYOUT_CONSTRAINT_FIRST | 设置文本高度自适应方式为以布局约束（高度）优先。严格遵循布局约束的高度设置，不自动调整文本高度或字体大小，超出部分可能被截断或通过其他方式处理。<br><!--Device-ARKUI_TEXT_HEIGHT_ADAPTIVE_POLICY_LAYOUT_CONSTRAINT_FIRST--><!--Device-ARKUI_TEXT_HEIGHT_ADAPTIVE_POLICY_LAYOUT_CONSTRAINT_FIRST-End--> |

### ArkUI_TextDataDetectorType

```c
enum ArkUI_TextDataDetectorType
```

**描述：**

定义文本识别的实体类型。

<!--Device-enum ArkUI_TextDataDetectorType--><!--Device-enum ArkUI_TextDataDetectorType-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_TEXT_DATA_DETECTOR_TYPE_PHONE_NUMBER = 0 | 电话号码。<br><!--Device-ARKUI_TEXT_DATA_DETECTOR_TYPE_PHONE_NUMBER = 0--><!--Device-ARKUI_TEXT_DATA_DETECTOR_TYPE_PHONE_NUMBER = 0-End--> |
| ARKUI_TEXT_DATA_DETECTOR_TYPE_URL | 链接。<br><!--Device-ARKUI_TEXT_DATA_DETECTOR_TYPE_URL--><!--Device-ARKUI_TEXT_DATA_DETECTOR_TYPE_URL-End--> |
| ARKUI_TEXT_DATA_DETECTOR_TYPE_EMAIL | 邮箱。<br><!--Device-ARKUI_TEXT_DATA_DETECTOR_TYPE_EMAIL--><!--Device-ARKUI_TEXT_DATA_DETECTOR_TYPE_EMAIL-End--> |
| ARKUI_TEXT_DATA_DETECTOR_TYPE_ADDRESS | 地址。<br><!--Device-ARKUI_TEXT_DATA_DETECTOR_TYPE_ADDRESS--><!--Device-ARKUI_TEXT_DATA_DETECTOR_TYPE_ADDRESS-End--> |

### ArkUI_MarqueeStartPolicy

```c
enum ArkUI_MarqueeStartPolicy
```

**描述：**

定义跑马灯启动策略枚举。

<!--Device-enum ArkUI_MarqueeStartPolicy--><!--Device-enum ArkUI_MarqueeStartPolicy-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_MARQUEESTARTPOLICY_DEFAULT = 0 | 默认持续滚动。<br><!--Device-ARKUI_MARQUEESTARTPOLICY_DEFAULT = 0--><!--Device-ARKUI_MARQUEESTARTPOLICY_DEFAULT = 0-End--> |
| ARKUI_MARQUEESTARTPOLICY_ONFOCUS = 1 | 获焦以及鼠标悬浮时开始滚动。<br><!--Device-ARKUI_MARQUEESTARTPOLICY_ONFOCUS = 1--><!--Device-ARKUI_MARQUEESTARTPOLICY_ONFOCUS = 1-End--> |

### ArkUI_MarqueeUpdatePolicy

```c
enum ArkUI_MarqueeUpdatePolicy
```

**描述：**

定义跑马灯更新策略枚举。

<!--Device-enum ArkUI_MarqueeUpdatePolicy--><!--Device-enum ArkUI_MarqueeUpdatePolicy-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_MARQUEEUPDATEPOLICY_DEFAULT = 0 | 跑马灯组件属性更新后，从开始位置，运行跑马灯效果。<br><!--Device-ARKUI_MARQUEEUPDATEPOLICY_DEFAULT = 0--><!--Device-ARKUI_MARQUEEUPDATEPOLICY_DEFAULT = 0-End--> |
| ARKUI_MARQUEEUPDATEPOLICY_PRESERVEPOSITION = 1 | 跑马灯组件属性更新后，保持当前位置，运行跑马灯效果。<br><!--Device-ARKUI_MARQUEEUPDATEPOLICY_PRESERVEPOSITION = 1--><!--Device-ARKUI_MARQUEEUPDATEPOLICY_PRESERVEPOSITION = 1-End--> |


## 函数说明

### OH_ArkUI_TextMarqueeOptions_Create()

```c
ArkUI_TextMarqueeOptions* OH_ArkUI_TextMarqueeOptions_Create()
```

**描述：**

创建文本跑马灯模式配置项。当该对象不再使用时，请调用[OH_ArkUI_TextMarqueeOptions_Dispose](capi-text-h.md#oh_arkui_textmarqueeoptions_dispose)销毁，以释放资源避免内存泄漏。

<!--Device-ArkUI_TextMarqueeOptions* OH_ArkUI_TextMarqueeOptions_Create()--><!--Device-ArkUI_TextMarqueeOptions* OH_ArkUI_TextMarqueeOptions_Create()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_TextMarqueeOptions\*](capi-arkui-nativemodule-arkui-textmarqueeoptions.md) | 返回指向文本跑马灯模式配置项对象的指针。如果创建失败，返回空指针。使用后需调用[OH_ArkUI_TextMarqueeOptions_Dispose](capi-text-h.md#oh_arkui_textmarqueeoptions_dispose)销毁。 |

### OH_ArkUI_TextMarqueeOptions_Dispose()

```c
void OH_ArkUI_TextMarqueeOptions_Dispose(ArkUI_TextMarqueeOptions* option)
```

**描述：**

销毁文本跑马灯模式配置项指针。与[OH_ArkUI_TextMarqueeOptions_Create](capi-text-h.md#oh_arkui_textmarqueeoptions_create)成对使用，否则会导致内存泄漏。

<!--Device-void OH_ArkUI_TextMarqueeOptions_Dispose(ArkUI_TextMarqueeOptions* option)--><!--Device-void OH_ArkUI_TextMarqueeOptions_Dispose(ArkUI_TextMarqueeOptions* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextMarqueeOptions](capi-arkui-nativemodule-arkui-textmarqueeoptions.md)\* option | 需要销毁的文本跑马灯模式配置项对象指针。 |

### OH_ArkUI_TextMarqueeOptions_SetStart()

```c
void OH_ArkUI_TextMarqueeOptions_SetStart(ArkUI_TextMarqueeOptions* option, bool start)
```

**描述：**

设置文本跑马灯模式配置项是否播放。

<!--Device-void OH_ArkUI_TextMarqueeOptions_SetStart(ArkUI_TextMarqueeOptions* option, bool start)--><!--Device-void OH_ArkUI_TextMarqueeOptions_SetStart(ArkUI_TextMarqueeOptions* option, bool start)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextMarqueeOptions](capi-arkui-nativemodule-arkui-textmarqueeoptions.md)\* option | 文本跑马灯模式配置项。 |
| bool start | 是否播放。true表示播放，false表示不播放。默认值：true。 |

### OH_ArkUI_TextMarqueeOptions_GetStart()

```c
bool OH_ArkUI_TextMarqueeOptions_GetStart(ArkUI_TextMarqueeOptions* option)
```

**描述：**

获取文本跑马灯模式配置项是否播放。

<!--Device-bool OH_ArkUI_TextMarqueeOptions_GetStart(ArkUI_TextMarqueeOptions* option)--><!--Device-bool OH_ArkUI_TextMarqueeOptions_GetStart(ArkUI_TextMarqueeOptions* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextMarqueeOptions](capi-arkui-nativemodule-arkui-textmarqueeoptions.md)\* option | 文本跑马灯模式配置项。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | 是否播放。true表示播放，false表示不播放。 |

### OH_ArkUI_TextMarqueeOptions_SetStep()

```c
void OH_ArkUI_TextMarqueeOptions_SetStep(ArkUI_TextMarqueeOptions* option, float step)
```

**描述：**

设置文本跑马灯模式配置项的步长。

<!--Device-void OH_ArkUI_TextMarqueeOptions_SetStep(ArkUI_TextMarqueeOptions* option, float step)--><!--Device-void OH_ArkUI_TextMarqueeOptions_SetStep(ArkUI_TextMarqueeOptions* option, float step)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextMarqueeOptions](capi-arkui-nativemodule-arkui-textmarqueeoptions.md)\* option | 文本跑马灯模式配置项。 |
| float step | 步长。单位：vp。取值范围：(0, 文本长度]，超出取值范围时取4.0vp。默认值：4.0vp。设置步长后，跑马灯每次移动的距离为该步长值，步长越大滚动速度越快。 |

### OH_ArkUI_TextMarqueeOptions_GetStep()

```c
float OH_ArkUI_TextMarqueeOptions_GetStep(ArkUI_TextMarqueeOptions* option)
```

**描述：**

获取文本跑马灯模式配置项的步长。

<!--Device-float OH_ArkUI_TextMarqueeOptions_GetStep(ArkUI_TextMarqueeOptions* option)--><!--Device-float OH_ArkUI_TextMarqueeOptions_GetStep(ArkUI_TextMarqueeOptions* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextMarqueeOptions](capi-arkui-nativemodule-arkui-textmarqueeoptions.md)\* option | 文本跑马灯模式配置项。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| float | 步长。单位：vp。 |

### OH_ArkUI_TextMarqueeOptions_SetSpacing()

```c
void OH_ArkUI_TextMarqueeOptions_SetSpacing(ArkUI_TextMarqueeOptions* option, float spacing)
```

**描述：**

设置文本跑马灯模式配置项的首尾间距。

<!--Device-void OH_ArkUI_TextMarqueeOptions_SetSpacing(ArkUI_TextMarqueeOptions* option, float spacing)--><!--Device-void OH_ArkUI_TextMarqueeOptions_SetSpacing(ArkUI_TextMarqueeOptions* option, float spacing)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextMarqueeOptions](capi-arkui-nativemodule-arkui-textmarqueeoptions.md)\* option | 文本跑马灯模式配置项。 |
| float spacing | 首尾间距。单位：vp。取值范围：[0, +∞)，超出取值范围时取48.0vp。默认值：48.0vp。设置后，跑马灯滚动一轮结束时，首尾文字之间的间隔距离为该间距值。建议根据显示区域宽度设置。 |

### OH_ArkUI_TextMarqueeOptions_GetSpacing()

```c
float OH_ArkUI_TextMarqueeOptions_GetSpacing(ArkUI_TextMarqueeOptions* option)
```

**描述：**

获取文本跑马灯模式配置项的首尾间距。

<!--Device-float OH_ArkUI_TextMarqueeOptions_GetSpacing(ArkUI_TextMarqueeOptions* option)--><!--Device-float OH_ArkUI_TextMarqueeOptions_GetSpacing(ArkUI_TextMarqueeOptions* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextMarqueeOptions](capi-arkui-nativemodule-arkui-textmarqueeoptions.md)\* option | 文本跑马灯模式配置项。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| float | 首尾间距。单位：vp。 |

### OH_ArkUI_TextMarqueeOptions_SetLoop()

```c
void OH_ArkUI_TextMarqueeOptions_SetLoop(ArkUI_TextMarqueeOptions* option, int32_t loop)
```

**描述：**

设置文本跑马灯模式配置项的重复滚动次数，小于等于零时无限循环。

<!--Device-void OH_ArkUI_TextMarqueeOptions_SetLoop(ArkUI_TextMarqueeOptions* option, int32_t loop)--><!--Device-void OH_ArkUI_TextMarqueeOptions_SetLoop(ArkUI_TextMarqueeOptions* option, int32_t loop)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextMarqueeOptions](capi-arkui-nativemodule-arkui-textmarqueeoptions.md)\* option | 文本跑马灯模式配置项。 |
| int32_t loop | 重复滚动的次数。小于等于零时无限循环。 |

### OH_ArkUI_TextMarqueeOptions_GetLoop()

```c
int32_t OH_ArkUI_TextMarqueeOptions_GetLoop(ArkUI_TextMarqueeOptions* option)
```

**描述：**

获取文本跑马灯模式配置项的重复滚动的次数。

<!--Device-int32_t OH_ArkUI_TextMarqueeOptions_GetLoop(ArkUI_TextMarqueeOptions* option)--><!--Device-int32_t OH_ArkUI_TextMarqueeOptions_GetLoop(ArkUI_TextMarqueeOptions* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextMarqueeOptions](capi-arkui-nativemodule-arkui-textmarqueeoptions.md)\* option | 文本跑马灯模式配置项。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 重复滚动的次数。 |

### OH_ArkUI_TextMarqueeOptions_SetFromStart()

```c
void OH_ArkUI_TextMarqueeOptions_SetFromStart(ArkUI_TextMarqueeOptions* option, bool fromStart)
```

**描述：**

设置文本跑马灯模式配置项的运行方向。

<!--Device-void OH_ArkUI_TextMarqueeOptions_SetFromStart(ArkUI_TextMarqueeOptions* option, bool fromStart)--><!--Device-void OH_ArkUI_TextMarqueeOptions_SetFromStart(ArkUI_TextMarqueeOptions* option, bool fromStart)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextMarqueeOptions](capi-arkui-nativemodule-arkui-textmarqueeoptions.md)\* option | 文本跑马灯模式配置项。 |
| bool fromStart | 跑马灯运行方向。true表示从头开始滚动，false表示反向滚动。默认值：true。 |

### OH_ArkUI_TextMarqueeOptions_GetFromStart()

```c
bool OH_ArkUI_TextMarqueeOptions_GetFromStart(ArkUI_TextMarqueeOptions* option)
```

**描述：**

获取文本跑马灯模式配置项的运行方向。

<!--Device-bool OH_ArkUI_TextMarqueeOptions_GetFromStart(ArkUI_TextMarqueeOptions* option)--><!--Device-bool OH_ArkUI_TextMarqueeOptions_GetFromStart(ArkUI_TextMarqueeOptions* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextMarqueeOptions](capi-arkui-nativemodule-arkui-textmarqueeoptions.md)\* option | 文本跑马灯模式配置项。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | 跑马灯运行方向。true表示从头开始滚动，false表示反向滚动。 |

### OH_ArkUI_TextMarqueeOptions_SetDelay()

```c
void OH_ArkUI_TextMarqueeOptions_SetDelay(ArkUI_TextMarqueeOptions* option, int32_t delay)
```

**描述：**

设置文本跑马灯模式配置项的每轮滚动延迟时间。

<!--Device-void OH_ArkUI_TextMarqueeOptions_SetDelay(ArkUI_TextMarqueeOptions* option, int32_t delay)--><!--Device-void OH_ArkUI_TextMarqueeOptions_SetDelay(ArkUI_TextMarqueeOptions* option, int32_t delay)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextMarqueeOptions](capi-arkui-nativemodule-arkui-textmarqueeoptions.md)\* option | 文本跑马灯模式配置项。 |
| int32_t delay | 每轮滚动延迟时间，单位为毫秒。取值范围：[0, +∞)。默认值：0。 |

### OH_ArkUI_TextMarqueeOptions_GetDelay()

```c
int32_t OH_ArkUI_TextMarqueeOptions_GetDelay(ArkUI_TextMarqueeOptions* option)
```

**描述：**

获取文本跑马灯模式配置项的每轮滚动延迟时间。

<!--Device-int32_t OH_ArkUI_TextMarqueeOptions_GetDelay(ArkUI_TextMarqueeOptions* option)--><!--Device-int32_t OH_ArkUI_TextMarqueeOptions_GetDelay(ArkUI_TextMarqueeOptions* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextMarqueeOptions](capi-arkui-nativemodule-arkui-textmarqueeoptions.md)\* option | 文本跑马灯模式配置项。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 每轮滚动延迟时间，单位为毫秒。 |

### OH_ArkUI_TextMarqueeOptions_SetFadeout()

```c
void OH_ArkUI_TextMarqueeOptions_SetFadeout(ArkUI_TextMarqueeOptions* option, bool fadeout)
```

**描述：**

设置文本跑马灯模式配置项是否支持文字超长时的渐隐效果。当Text内容超出显示范围时，未完全展现的文字边缘将应用渐隐效果。 <br>若两端均有文字未完全显示，则两端同时应用渐隐效果。 <br>在渐隐效果开启状态下，[ArkUI_NodeAttributeType](capi-arkui-nodeattributetype.md#arkui_nodeattributetype)中的NODE_CLIP属性将自动锁定为true，不允许设置为false。

<!--Device-void OH_ArkUI_TextMarqueeOptions_SetFadeout(ArkUI_TextMarqueeOptions* option, bool fadeout)--><!--Device-void OH_ArkUI_TextMarqueeOptions_SetFadeout(ArkUI_TextMarqueeOptions* option, bool fadeout)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextMarqueeOptions](capi-arkui-nativemodule-arkui-textmarqueeoptions.md)\* option | 文本跑马灯模式配置项。 |
| bool fadeout | 跑马灯是否支持文字超长时的渐隐效果。 <br>true表示支持渐隐效果，此时NODE_CLIP属性将自动锁定为true，不允许设置为false。 <br>false表示不支持渐隐效果。 |

### OH_ArkUI_TextMarqueeOptions_GetFadeout()

```c
bool OH_ArkUI_TextMarqueeOptions_GetFadeout(ArkUI_TextMarqueeOptions* option)
```

**描述：**

获取文本跑马灯模式配置项是否支持文字超长时的渐隐效果。

<!--Device-bool OH_ArkUI_TextMarqueeOptions_GetFadeout(ArkUI_TextMarqueeOptions* option)--><!--Device-bool OH_ArkUI_TextMarqueeOptions_GetFadeout(ArkUI_TextMarqueeOptions* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextMarqueeOptions](capi-arkui-nativemodule-arkui-textmarqueeoptions.md)\* option | 文本跑马灯模式配置项。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | 是否支持文字超长时的渐隐效果。true表示支持渐隐效果，false表示不支持渐隐效果。 |

### OH_ArkUI_TextMarqueeOptions_SetStartPolicy()

```c
void OH_ArkUI_TextMarqueeOptions_SetStartPolicy(ArkUI_TextMarqueeOptions* option, ArkUI_MarqueeStartPolicy startPolicy)
```

**描述：**

设置文本跑马灯模式配置项的启动策略。

<!--Device-void OH_ArkUI_TextMarqueeOptions_SetStartPolicy(ArkUI_TextMarqueeOptions* option, ArkUI_MarqueeStartPolicy startPolicy)--><!--Device-void OH_ArkUI_TextMarqueeOptions_SetStartPolicy(ArkUI_TextMarqueeOptions* option, ArkUI_MarqueeStartPolicy startPolicy)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextMarqueeOptions](capi-arkui-nativemodule-arkui-textmarqueeoptions.md)\* option | 文本跑马灯模式配置项。 |
| [ArkUI_MarqueeStartPolicy](capi-text-h.md#arkui_marqueestartpolicy) startPolicy | 启动策略。 |

### OH_ArkUI_TextMarqueeOptions_GetStartPolicy()

```c
ArkUI_MarqueeStartPolicy OH_ArkUI_TextMarqueeOptions_GetStartPolicy(ArkUI_TextMarqueeOptions* option)
```

**描述：**

获取文本跑马灯模式配置项的启动策略。

<!--Device-ArkUI_MarqueeStartPolicy OH_ArkUI_TextMarqueeOptions_GetStartPolicy(ArkUI_TextMarqueeOptions* option)--><!--Device-ArkUI_MarqueeStartPolicy OH_ArkUI_TextMarqueeOptions_GetStartPolicy(ArkUI_TextMarqueeOptions* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextMarqueeOptions](capi-arkui-nativemodule-arkui-textmarqueeoptions.md)\* option | 文本跑马灯模式配置项。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_MarqueeStartPolicy](capi-text-h.md#arkui_marqueestartpolicy) | 启动策略。 |

### OH_ArkUI_TextMarqueeOptions_SetUpdatePolicy()

```c
void OH_ArkUI_TextMarqueeOptions_SetUpdatePolicy(ArkUI_TextMarqueeOptions* option, ArkUI_MarqueeUpdatePolicy updatePolicy)
```

**描述：**

设置文本跑马灯模式配置项的更新策略。

<!--Device-void OH_ArkUI_TextMarqueeOptions_SetUpdatePolicy(ArkUI_TextMarqueeOptions* option, ArkUI_MarqueeUpdatePolicy updatePolicy)--><!--Device-void OH_ArkUI_TextMarqueeOptions_SetUpdatePolicy(ArkUI_TextMarqueeOptions* option, ArkUI_MarqueeUpdatePolicy updatePolicy)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextMarqueeOptions](capi-arkui-nativemodule-arkui-textmarqueeoptions.md)\* option | 文本跑马灯模式配置项。 |
| [ArkUI_MarqueeUpdatePolicy](capi-text-h.md#arkui_marqueeupdatepolicy) updatePolicy | 更新策略。 |

### OH_ArkUI_TextMarqueeOptions_GetUpdatePolicy()

```c
ArkUI_MarqueeUpdatePolicy OH_ArkUI_TextMarqueeOptions_GetUpdatePolicy(ArkUI_TextMarqueeOptions* option)
```

**描述：**

获取文本跑马灯模式配置项的更新策略。

<!--Device-ArkUI_MarqueeUpdatePolicy OH_ArkUI_TextMarqueeOptions_GetUpdatePolicy(ArkUI_TextMarqueeOptions* option)--><!--Device-ArkUI_MarqueeUpdatePolicy OH_ArkUI_TextMarqueeOptions_GetUpdatePolicy(ArkUI_TextMarqueeOptions* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextMarqueeOptions](capi-arkui-nativemodule-arkui-textmarqueeoptions.md)\* option | 文本跑马灯模式配置项。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_MarqueeUpdatePolicy](capi-text-h.md#arkui_marqueeupdatepolicy) | 更新策略。 |

### OH_ArkUI_TextDataDetectorConfig_Create()

```c
OH_ArkUI_TextDataDetectorConfig* OH_ArkUI_TextDataDetectorConfig_Create()
```

**描述：**

创建一个文本实体识别配置对象。当该对象不再使用时，请调用[OH_ArkUI_TextDataDetectorConfig_Destroy](capi-text-h.md#oh_arkui_textdatadetectorconfig_destroy)销毁，以释放资源避免内存泄漏。

<!--Device-OH_ArkUI_TextDataDetectorConfig* OH_ArkUI_TextDataDetectorConfig_Create()--><!--Device-OH_ArkUI_TextDataDetectorConfig* OH_ArkUI_TextDataDetectorConfig_Create()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_ArkUI_TextDataDetectorConfig\*](capi-arkui-nativemodule-oh-arkui-textdatadetectorconfig.md) | 指向[OH_ArkUI_TextDataDetectorConfig](capi-arkui-nativemodule-oh-arkui-textdatadetectorconfig.md)对象的指针。如果创建失败，返回空指针。使用后需调用[OH_ArkUI_TextDataDetectorConfig_Destroy](capi-text-h.md#oh_arkui_textdatadetectorconfig_destroy)销毁。 |

### OH_ArkUI_TextDataDetectorConfig_Destroy()

```c
void OH_ArkUI_TextDataDetectorConfig_Destroy(OH_ArkUI_TextDataDetectorConfig* config)
```

**描述：**

销毁文本实体识别配置对象。

<!--Device-void OH_ArkUI_TextDataDetectorConfig_Destroy(OH_ArkUI_TextDataDetectorConfig* config)--><!--Device-void OH_ArkUI_TextDataDetectorConfig_Destroy(OH_ArkUI_TextDataDetectorConfig* config)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_TextDataDetectorConfig](capi-arkui-nativemodule-oh-arkui-textdatadetectorconfig.md)\* config | 指向[OH_ArkUI_TextDataDetectorConfig](capi-arkui-nativemodule-oh-arkui-textdatadetectorconfig.md)对象的指针。 |

### OH_ArkUI_TextController_Create()

```c
OH_ArkUI_TextController* OH_ArkUI_TextController_Create()
```

**描述：**

创建一个文本控制器对象。当该对象不再使用时，请调用[OH_ArkUI_TextController_Destroy](capi-text-h.md#oh_arkui_textcontroller_destroy)销毁，以释放资源避免内存泄漏。

<!--Device-OH_ArkUI_TextController* OH_ArkUI_TextController_Create()--><!--Device-OH_ArkUI_TextController* OH_ArkUI_TextController_Create()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.0.0

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_ArkUI_TextController\*](capi-arkui-nativemodule-oh-arkui-textcontroller.md) | 指向文本组件控制器对象的指针。如果创建失败，返回空指针。使用后需调用[OH_ArkUI_TextController_Destroy](capi-text-h.md#oh_arkui_textcontroller_destroy)销毁。 |

### OH_ArkUI_TextController_Destroy()

```c
void OH_ArkUI_TextController_Destroy(OH_ArkUI_TextController* controller)
```

**描述：**

销毁文本控制器对象。与[OH_ArkUI_TextController_Create](capi-text-h.md#oh_arkui_textcontroller_create)成对使用，否则会导致内存泄漏。

<!--Device-void OH_ArkUI_TextController_Destroy(OH_ArkUI_TextController* controller)--><!--Device-void OH_ArkUI_TextController_Destroy(OH_ArkUI_TextController* controller)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_TextController](capi-arkui-nativemodule-oh-arkui-textcontroller.md)\* controller | 指向文本组件控制器对象的指针。 |

### OH_ArkUI_FontWeightConfigs_Create()

```c
OH_ArkUI_FontWeightConfigs* OH_ArkUI_FontWeightConfigs_Create()
```

**描述：**

创建文本字体粗细配置对象。当该对象不再使用时，请调用[OH_ArkUI_FontWeightConfigs_Destroy](capi-text-h.md#oh_arkui_fontweightconfigs_destroy)销毁，以释放资源避免内存泄漏。

<!--Device-OH_ArkUI_FontWeightConfigs* OH_ArkUI_FontWeightConfigs_Create()--><!--Device-OH_ArkUI_FontWeightConfigs* OH_ArkUI_FontWeightConfigs_Create()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_ArkUI_FontWeightConfigs\*](capi-arkui-nativemodule-oh-arkui-fontweightconfigs.md) | 指向文本字体粗细配置对象的指针。如果创建失败，返回空指针。使用后需调用[OH_ArkUI_FontWeightConfigs_Destroy](capi-text-h.md#oh_arkui_fontweightconfigs_destroy)销毁。当配置对象为空指针时，不应用默认值，文本字体粗细行为与父组件保持一致。 |

### OH_ArkUI_FontWeightConfigs_Destroy()

```c
void OH_ArkUI_FontWeightConfigs_Destroy(OH_ArkUI_FontWeightConfigs* option)
```

**描述：**

销毁文本字体粗细配置对象。与[OH_ArkUI_FontWeightConfigs_Create](capi-text-h.md#oh_arkui_fontweightconfigs_create)成对使用，否则会导致内存泄漏。 若该对象已被SetFontWeightConfigs设置到FontConfigs中，应在销毁FontConfigs之后再销毁FontWeightConfigs， 或在确保FontConfigs不再使用后再销毁FontWeightConfigs，以避免FontConfigs持有无效指针。

<!--Device-void OH_ArkUI_FontWeightConfigs_Destroy(OH_ArkUI_FontWeightConfigs* option)--><!--Device-void OH_ArkUI_FontWeightConfigs_Destroy(OH_ArkUI_FontWeightConfigs* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_FontWeightConfigs](capi-arkui-nativemodule-oh-arkui-fontweightconfigs.md)\* option | 指向要销毁的文本字体粗细配置对象的指针。 |

### OH_ArkUI_FontWeightConfigs_SetEnableVariableFontWeight()

```c
void OH_ArkUI_FontWeightConfigs_SetEnableVariableFontWeight(OH_ArkUI_FontWeightConfigs* option, bool enable)
```

**描述：**

设置是否启用可变字重调节。可变字重调节允许字体在100到900之间以任意整数值显示字重，实现更细腻的字体粗细控制。

<!--Device-void OH_ArkUI_FontWeightConfigs_SetEnableVariableFontWeight(OH_ArkUI_FontWeightConfigs* option, bool enable)--><!--Device-void OH_ArkUI_FontWeightConfigs_SetEnableVariableFontWeight(OH_ArkUI_FontWeightConfigs* option, bool enable)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_FontWeightConfigs](capi-arkui-nativemodule-oh-arkui-fontweightconfigs.md)\* option | 指向待修改的文本字体粗细配置对象的指针。 |
| bool enable | 是否启用可变字重调节。 true表示启用可变字重调节。此时如果设置的字重weight取值为[100, 900]范围内任意整数，则字重取值为weight，否则取默认值400。 false表示禁用可变字重调节。此时如果设置的字重weight取值为[100, 900]范围内的整百数值，字重取值为weight；weight是非整百数值时，字重取默认值400。 默认值为false。 |

### OH_ArkUI_FontWeightConfigs_GetEnableVariableFontWeight()

```c
bool OH_ArkUI_FontWeightConfigs_GetEnableVariableFontWeight(OH_ArkUI_FontWeightConfigs* option)
```

**描述：**

获取文本字体粗细配置对象是否启用了可变字重调节。

<!--Device-bool OH_ArkUI_FontWeightConfigs_GetEnableVariableFontWeight(OH_ArkUI_FontWeightConfigs* option)--><!--Device-bool OH_ArkUI_FontWeightConfigs_GetEnableVariableFontWeight(OH_ArkUI_FontWeightConfigs* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_FontWeightConfigs](capi-arkui-nativemodule-oh-arkui-fontweightconfigs.md)\* option | 指向文本字体粗细配置对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | 是否启用可变字重调节。<br>true表示启用可变字重调节。此时如果通过相关接口设置的字重weight取值为[100, 900]范围内任意整数，则字重取值为weight，否则取默认值400。<br>false表示禁用可变字重调节。此时如果设置的字重weight取值为[100, 900]范围内的整百数值，字重取值为weight；weight是非整百数值时，字重取默认值400。<br>字重weight取值为[100, 900]范围外的值，字重取默认值400。 |

### OH_ArkUI_FontWeightConfigs_SetEnableDeviceFontWeightCategory()

```c
void OH_ArkUI_FontWeightConfigs_SetEnableDeviceFontWeightCategory(OH_ArkUI_FontWeightConfigs* option, bool enable)
```

**描述：**

设置设备的字体粗细级别改变时文本字体粗细是否自动更新。设备的字体粗细级别是指系统设置中的全局字体粗细配置，用户可在系统设置中调整。

<!--Device-void OH_ArkUI_FontWeightConfigs_SetEnableDeviceFontWeightCategory(OH_ArkUI_FontWeightConfigs* option, bool enable)--><!--Device-void OH_ArkUI_FontWeightConfigs_SetEnableDeviceFontWeightCategory(OH_ArkUI_FontWeightConfigs* option, bool enable)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_FontWeightConfigs](capi-arkui-nativemodule-oh-arkui-fontweightconfigs.md)\* option | 指向待修改的文本字体粗细配置对象的指针。 |
| bool enable | 是否启用文本字体粗细跟随设备的字体粗细级别更新。true表示当设备的字体粗细级别改变时，文本字体粗细将自动更新。false表示当设备的字体粗细级别改变时，文本字体粗细不会自动更新。默认值为true。 |

### OH_ArkUI_FontWeightConfigs_GetEnableDeviceFontWeightCategory()

```c
bool OH_ArkUI_FontWeightConfigs_GetEnableDeviceFontWeightCategory(OH_ArkUI_FontWeightConfigs* option)
```

**描述：**

获取文本字体粗细是否跟随设备的字体粗细级别更新。

<!--Device-bool OH_ArkUI_FontWeightConfigs_GetEnableDeviceFontWeightCategory(OH_ArkUI_FontWeightConfigs* option)--><!--Device-bool OH_ArkUI_FontWeightConfigs_GetEnableDeviceFontWeightCategory(OH_ArkUI_FontWeightConfigs* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_FontWeightConfigs](capi-arkui-nativemodule-oh-arkui-fontweightconfigs.md)\* option | 指向文本字体粗细配置对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | 文本字体粗细是否跟随设备的字体粗细级别更新。<br>true表示当设备的字体粗细级别改变时，文本字体粗细将自动更新。<br>false表示当设备的字体粗细级别改变时，文本字体粗细不会自动更新。 |

### OH_ArkUI_FontConfigs_Create()

```c
OH_ArkUI_FontConfigs* OH_ArkUI_FontConfigs_Create()
```

**描述：**

创建文本字体配置对象。当该对象不再使用时，请调用[OH_ArkUI_FontConfigs_Destroy](capi-text-h.md#oh_arkui_fontconfigs_destroy)销毁，以释放资源避免内存泄漏。

<!--Device-OH_ArkUI_FontConfigs* OH_ArkUI_FontConfigs_Create()--><!--Device-OH_ArkUI_FontConfigs* OH_ArkUI_FontConfigs_Create()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_ArkUI_FontConfigs\*](capi-arkui-nativemodule-oh-arkui-fontconfigs.md) | 返回指向文本字体配置对象的指针。如果创建失败，返回空指针。使用后需调用[OH_ArkUI_FontConfigs_Destroy](capi-text-h.md#oh_arkui_fontconfigs_destroy)销毁。 |

### OH_ArkUI_FontConfigs_Destroy()

```c
void OH_ArkUI_FontConfigs_Destroy(OH_ArkUI_FontConfigs* option)
```

**描述：**

销毁文本字体配置对象。与[OH_ArkUI_FontConfigs_Create](capi-text-h.md#oh_arkui_fontconfigs_create)成对使用，否则会导致内存泄漏。销毁FontConfigs前， 应先销毁通过SetFontWeightConfigs设置的FontWeightConfigs对象（如果不再使用），或确保FontWeightConfigs的生命周期长于FontConfigs，以避免悬空指针问题。

<!--Device-void OH_ArkUI_FontConfigs_Destroy(OH_ArkUI_FontConfigs* option)--><!--Device-void OH_ArkUI_FontConfigs_Destroy(OH_ArkUI_FontConfigs* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_FontConfigs](capi-arkui-nativemodule-oh-arkui-fontconfigs.md)\* option | 指向要销毁的文本字体配置对象的指针。 |

### OH_ArkUI_FontConfigs_SetFontWeightConfigs()

```c
void OH_ArkUI_FontConfigs_SetFontWeightConfigs(OH_ArkUI_FontConfigs* option, OH_ArkUI_FontWeightConfigs* fontWeightConfigs)
```

**描述：**

设置文本字体配置对象的文本字体粗细配置。

<!--Device-void OH_ArkUI_FontConfigs_SetFontWeightConfigs(OH_ArkUI_FontConfigs* option, OH_ArkUI_FontWeightConfigs* fontWeightConfigs)--><!--Device-void OH_ArkUI_FontConfigs_SetFontWeightConfigs(OH_ArkUI_FontConfigs* option, OH_ArkUI_FontWeightConfigs* fontWeightConfigs)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_FontConfigs](capi-arkui-nativemodule-oh-arkui-fontconfigs.md)\* option | 指向待修改的文本字体配置对象的指针。 |
| [OH_ArkUI_FontWeightConfigs](capi-arkui-nativemodule-oh-arkui-fontweightconfigs.md)\* fontWeightConfigs | 文本字体粗细配置。 当该配置不为空指针时，若用户未显式设置，各项配置将使用默认值（可变字重调节默认为禁用，文本字体粗细跟随设备字体粗细级别更新默认为启用）；字重weight可通过相关接口设置，取值范围为[100, 900]。 当该配置为空指针时，不应用上述默认值，文本字体粗细行为与父组件保持一致。 |

### OH_ArkUI_FontConfigs_GetFontWeightConfigs()

```c
OH_ArkUI_FontWeightConfigs* OH_ArkUI_FontConfigs_GetFontWeightConfigs(OH_ArkUI_FontConfigs* option)
```

**描述：**

获取文本字体配置对象的文本字体粗细配置。

<!--Device-OH_ArkUI_FontWeightConfigs* OH_ArkUI_FontConfigs_GetFontWeightConfigs(OH_ArkUI_FontConfigs* option)--><!--Device-OH_ArkUI_FontWeightConfigs* OH_ArkUI_FontConfigs_GetFontWeightConfigs(OH_ArkUI_FontConfigs* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_FontConfigs](capi-arkui-nativemodule-oh-arkui-fontconfigs.md)\* option | 指向文本字体配置对象的指针。若未设置或设置时为空指针，则返回空指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_ArkUI_FontWeightConfigs\*](capi-arkui-nativemodule-oh-arkui-fontweightconfigs.md) | 文本字体粗细配置。 |

### OH_ArkUI_NativeModule_LineSpacingOptions_Create()

```c
OH_ArkUI_NativeModule_LineSpacingOptions *OH_ArkUI_NativeModule_LineSpacingOptions_Create()
```

**描述：**

创建文本行间距选项对象。使用完毕后需要调用[OH_ArkUI_NativeModule_LineSpacingOptions_Destroy](capi-text-h.md#oh_arkui_nativemodule_linespacingoptions_destroy)销毁对象。

<!--Device-OH_ArkUI_NativeModule_LineSpacingOptions *OH_ArkUI_NativeModule_LineSpacingOptions_Create()--><!--Device-OH_ArkUI_NativeModule_LineSpacingOptions *OH_ArkUI_NativeModule_LineSpacingOptions_Create()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.0.1

**资源释放：** [OH_ArkUI_NativeModule_LineSpacingOptions_Destroy](#oh_arkui_nativemodule_linespacingoptions_destroy)

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_ArkUI_NativeModule_LineSpacingOptions \*](capi-arkui-nativemodule-oh-arkui-nativemodule-linespacingoptions.md) | 返回指向[OH_ArkUI_NativeModule_LineSpacingOptions](capi-arkui-nativemodule-oh-arkui-nativemodule-linespacingoptions.md)对象的指针。 |

### OH_ArkUI_NativeModule_LineSpacingOptions_Destroy()

```c
void OH_ArkUI_NativeModule_LineSpacingOptions_Destroy(OH_ArkUI_NativeModule_LineSpacingOptions *options)
```

**描述：**

销毁文本行间距选项对象。

<!--Device-void OH_ArkUI_NativeModule_LineSpacingOptions_Destroy(OH_ArkUI_NativeModule_LineSpacingOptions *options)--><!--Device-void OH_ArkUI_NativeModule_LineSpacingOptions_Destroy(OH_ArkUI_NativeModule_LineSpacingOptions *options)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_NativeModule_LineSpacingOptions](capi-arkui-nativemodule-oh-arkui-nativemodule-linespacingoptions.md) \*options | 指向[OH_ArkUI_NativeModule_LineSpacingOptions](capi-arkui-nativemodule-oh-arkui-nativemodule-linespacingoptions.md)对象的指针。 |

### OH_ArkUI_NativeModule_LineSpacingOptions_SetOnlyBetweenLines()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_LineSpacingOptions_SetOnlyBetweenLines(OH_ArkUI_NativeModule_LineSpacingOptions *options, bool onlyBetweenLines)
```

**描述：**

设置文本行间距选项的onlyBetweenLines参数。当设置为true时，行间距仅在行之间应用，首行上方和尾行下方无额外的行间距。当设置为false时，首行上方和尾行下方也会存在行间距。

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LineSpacingOptions_SetOnlyBetweenLines(OH_ArkUI_NativeModule_LineSpacingOptions *options, bool onlyBetweenLines)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LineSpacingOptions_SetOnlyBetweenLines(OH_ArkUI_NativeModule_LineSpacingOptions *options, bool onlyBetweenLines)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_NativeModule_LineSpacingOptions](capi-arkui-nativemodule-oh-arkui-nativemodule-linespacingoptions.md) \*options | 指向[OH_ArkUI_NativeModule_LineSpacingOptions](capi-arkui-nativemodule-oh-arkui-nativemodule-linespacingoptions.md)对象的指针。 |
| bool onlyBetweenLines | 行间距是否仅在行与行之间应用。true表示仅在行之间应用行间距，false表示首行上方和尾行下方也会存在行间距。 默认值为false。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 表示操作成功。[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 表示options参数为空。 |

### OH_ArkUI_NativeModule_LineSpacingOptions_GetOnlyBetweenLines()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_LineSpacingOptions_GetOnlyBetweenLines(const OH_ArkUI_NativeModule_LineSpacingOptions *options, bool *onlyBetweenLines)
```

**描述：**

获取文本行间距选项的onlyBetweenLines参数。

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LineSpacingOptions_GetOnlyBetweenLines(const OH_ArkUI_NativeModule_LineSpacingOptions *options, bool *onlyBetweenLines)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LineSpacingOptions_GetOnlyBetweenLines(const OH_ArkUI_NativeModule_LineSpacingOptions *options, bool *onlyBetweenLines)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_ArkUI_NativeModule_LineSpacingOptions](capi-arkui-nativemodule-oh-arkui-nativemodule-linespacingoptions.md) \*options | 指向[OH_ArkUI_NativeModule_LineSpacingOptions](capi-arkui-nativemodule-oh-arkui-nativemodule-linespacingoptions.md)对象的指针。 |
| bool \*onlyBetweenLines | 输出参数，指向bool类型变量的指针，用于接收值。true表示仅在行之间应用行间距，false表示首行上方和尾行下方也会存在行间距。默认值为false。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 表示操作成功。[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 表示任意参数为空。 |


