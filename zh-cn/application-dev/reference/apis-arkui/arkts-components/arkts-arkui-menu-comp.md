# Menu

以垂直列表形式显示的菜单。Menu组件支持配置菜单项、子菜单、图标、分隔线等内容，可用于展示操作选项、功能入口等场景。

> **说明：** 

> - Menu组件需和[bindMenu](arkts-arkui-common-comp-commonmethod-c.md#bindmenu-1)或[bindContextMenu](arkts-arkui-common-comp-commonmethod-c.md#bindcontextmenu-1)方法配合使用，不支持作为普通组件单独使用。

## 子组件

包含[MenuItem](arkts-arkui-menuitem-comp.md)、[MenuItemGroup](arkts-arkui-menuitemgroup-comp.md)子组件。

## Menu

```TypeScript
Menu()
```

作为菜单的固定容器，无参数。

> **说明：** 
> 
> - 菜单和菜单项宽度计算规则：
> 
> 
> 
> - 布局过程中，期望每个菜单项的宽度一致。若子组件设置了宽度，则以[constraintSize](arkts-arkui-common-comp-commonmethod-c.md#constraintsize)为准。
> 
> 
> 
> - Menu不设置宽度的情况：Menu会对子组件MenuItem、MenuItemGroup设置默认2栅格的宽度，若菜单项内容区比2栅格宽，则会自适应撑开。
> 
> 
> 
> - Menu设置宽度的情况：Menu会对子组件MenuItem、MenuItemGroup设置减去padding后的固定宽度。
> 
> 
> 
> - Menu支持设置的最小宽度为64vp。
> 
> - Menu不支持的通用属性：[外描边设置](arkts-arkui-common-comp-commonmethod-c.md)下的属性、[shadow](arkts-arkui-common-comp-commonmethod-c.md#shadow-1)。

**起始版本：** 9

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-MenuInterface-(): MenuAttribute--><!--Device-MenuInterface-(): MenuAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [MenuAttribute](arkts-arkui-menu-comp-attribute.md) | 除支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)外，还支持以下属性： |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [SubMenuExpandingMode](arkts-arkui-menu-comp-submenuexpandingmode-e.md) | Menu子菜单展开样式枚举。 |
