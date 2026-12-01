# Tabs (系统接口)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @Hu_ZeQi-->
<!--Designer: @Hu_ZeQi-->
<!--Tester: @gouyuanyuan-->
<!--Adviser: @Brilliantry_Rui-->

通过页签进行内容视图切换的容器组件，每个页签对应一个内容视图。适用于应用底部导航栏、顶部页签切换、侧边栏导航等需要在不同内容视图间快速切换的场景。使用Tabs组件可以简化多视图导航的实现，提升用户切换效率。

> **说明：**
>
> 该组件从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
>
> 当前页面仅包含本模块的系统接口，其他公开接口参见[Tabs](ts-container-tabs.md)。

## 属性

### enableSidebarImmersiveMaterial

enableSidebarImmersiveMaterial(value: Optional\<boolean\>)

设置侧边栏是否启用沉浸式材质，未通过该接口设置时，默认为false，侧边页签栏使用原有背景渲染。

> **说明：**
>
> - 仅当[barStyle](ts-container-tabs.md#barstyle)为[TabBarStyle](ts-container-tabs.md#tabbarstyle).SIDEBAR或TabBarStyle.SIDEBAR_ADAPTABLE、且页签栏以侧边栏形态展示时生效；其他形态下该属性不生效。
> 
> - 设置为true时，侧边页签栏应用超厚（[ULTRA_THICK](../arkts-apis-uimaterial.md#immersivestyle)）沉浸式材质，与使用沉浸式系统材质的系统组件（如Dialog、DatePicker）视觉风格一致；设置为false或不设置时，侧边页签栏使用原有背景渲染。
> 
> - barStyle为TabBarStyle.SIDEBAR_ADAPTABLE时，页签栏形态随容器宽度变化在侧边栏与底部页签栏之间切换，材质随形态自动应用与重置。

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | -------- | ---- | ---------- |
| value | Optional\<boolean\> | 是 | 侧边栏是否启用沉浸式材质。true表示侧边页签栏应用沉浸式材质，false表示侧边页签栏使用原有背景渲染。 |
