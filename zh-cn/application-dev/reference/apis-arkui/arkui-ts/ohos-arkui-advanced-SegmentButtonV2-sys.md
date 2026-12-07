# SegmentButtonV2 (系统接口)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @song-song-song-->
<!--Designer: @fenglinbailu-->
<!--Tester: @weixin_45530366-->
<!--Adviser: @Brilliantry_Rui-->

分段按钮组件用于创建页签型、单选或多选的胶囊型分段按钮，支持文本、图标、Symbol等多种选项类型及图文混合配置，可自定义字体、颜色、圆角等样式。页签型分段按钮适用于页签切换场景，单选胶囊型分段按钮适用于单选切换场景，多选胶囊型分段按钮适用于多选筛选场景。

> **说明：**
>
> - 该组件从API version 18开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
>
> - 当前页面仅包含本模块的系统接口，其他公开接口参见[SegmentButtonV2](ohos-arkui-advanced-SegmentButtonV2.md)。

## TabSegmentButtonV2

TabSegmentButtonV2页签类分段按钮。

**装饰器类型：** @ComponentV2

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 必填 | 装饰器类型 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| selectedVibrancyMode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | 否 | @Param | 设置选中态的提亮压暗模式。设置后选中态背板和前景设计元素（图标/文本）做提亮或压暗，以提升通透材质背景下可读性。<br>仅在中高算力设备上生效，可通过[uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel)接口获取设备算力等级。<br>默认值：VibrancyMode.DISABLED。当值未配置、undefined或无效时使用默认值。<br>该成员只读，不支持更改。<br>**起始版本：** 26.1.0<br>**模型约束：** 此接口仅可在Stage模型下使用。<br>**系统接口：** 此接口为系统接口。 |

## CapsuleSegmentButtonV2

CapsuleSegmentButtonV2胶囊类分段按钮。

**装饰器类型：** @ComponentV2

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 必填 | 装饰器类型 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| selectedVibrancyMode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | 否 | @Param | 设置选中态的提亮压暗模式。设置后选中态背板和前景设计元素（图标/文本）做提亮或压暗，以提升通透材质背景下可读性。<br>仅在中高算力设备上生效，可通过[uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel)接口获取设备算力等级。<br>默认值：VibrancyMode.DISABLED。当值未配置、undefined或无效时使用默认值。<br>该成员只读，不支持更改。<br>**起始版本：** 26.1.0<br>**模型约束：** 此接口仅可在Stage模型下使用。<br>**系统接口：** 此接口为系统接口。 |

## MultiCapsuleSegmentButtonV2

MultiCapsuleSegmentButtonV2胶囊类多选分段按钮。

**装饰器类型：** @ComponentV2

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 必填 | 装饰器类型 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| selectedVibrancyMode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | 否 | @Param | 设置选中态的提亮压暗模式。设置后选中态背板和前景设计元素（图标/文本）做提亮或压暗，以提升通透材质背景下可读性。<br>仅在中高算力设备上生效，可通过[uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel)接口获取设备算力等级。<br>默认值：VibrancyMode.DISABLED。当值未配置、undefined或无效时使用默认值。<br>该成员只读，不支持更改。<br>**起始版本：** 26.1.0<br>**模型约束：** 此接口仅可在Stage模型下使用。<br>**系统接口：** 此接口为系统接口。 |
