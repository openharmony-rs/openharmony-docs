# ChipGroupV2 (系统接口)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @song-song-song-->
<!--Designer: @fenglinbailu-->
<!--Tester: @weixin_45530366-->
<!--Adviser: @Brilliantry_Rui-->

ChipGroupV2组件提供操作块群组容器，支持单选或多选、自定义样式和间距、以及尾部自定义内容。该组件适用于文件或资源内容的分类、标签选择、筛选等场景，可帮助开发者快速构建美观且交互丰富的标签组界面。

该组件基于[状态管理（V2）](../../../ui/state-management/arkts-state-management-overview.md#状态管理v2)实现，相较于[状态管理（V1）](../../../ui/state-management/arkts-state-management-overview.md#状态管理v1)，状态管理（V2）增强了对数据对象的深度观察与管理能力，不再局限于组件层级。借助状态管理（V2），开发者可以更灵活地控制组件的数据和状态，实现更高效的用户界面刷新。

> **说明：**
>
> - 本模块接口仅可在Stage模型下使用。
>
> - 当前页面仅包含本模块的系统接口，其他公开接口参见[ChipGroupV2](ohos-arkui-advanced-ChipGroupV2.md)。

**起始版本：** 26.0.0

## ChipGroupV2ItemStyleConfig

ChipGroupV2ItemStyleConfig定义了ChipV2的共通属性配置。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| activatedVibrancyMode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | 否 | 是 | 设置组件激活状态下提亮压暗模式。设置后前景图标、文本做提亮或压暗，以提升通透材质背景下可读性。<br>仅在中高算力设备上生效，可通过[uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel)接口获取设备算力等级。<br>默认值：VibrancyMode.DISABLED。当值为undefined时使用默认值。<br>**起始版本：** 26.1.0<br>**系统接口：** 此接口为系统接口。 |

## ChipGroupV2ItemStyle

ChipGroupV2ItemStyle定义了ChipV2的共通属性类。

**起始版本：** 26.0.0

**装饰器类型：** @ObservedV2

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| activatedVibrancyMode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | 否 | 是 | 设置组件激活状态下提亮压暗模式。设置后前景图标、文本做提亮或压暗，以提升通透材质背景下可读性。<br>仅在中高算力设备上生效，可通过[uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel)接口获取设备算力等级。<br>默认值：VibrancyMode.DISABLED。当值为undefined时使用默认值。<br>**装饰器类型：** @Trace<br>**起始版本：** 26.1.0<br>**系统接口：** 此接口为系统接口。 |
