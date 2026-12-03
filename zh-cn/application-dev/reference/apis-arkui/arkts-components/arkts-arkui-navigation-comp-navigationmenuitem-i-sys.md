# NavigationMenuItem（系统接口）

```TypeScript
declare interface NavigationMenuItem
```

导航菜单项，包括菜单图标和菜单信息。

**起始版本：** 8

<!--Device-unnamed-declare interface NavigationMenuItem--><!--Device-unnamed-declare interface NavigationMenuItem-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## materialColor

```TypeScript
materialColor?: ResourceColor
```

菜单项的独立系统材质颜色。仅当标题栏整体系统材质已设置时生效。设置后，覆盖整体系统材质的 materialColor。

**类型：** [ResourceColor](../arkts-apis/arkts-arkui-resourcecolor-t.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-NavigationMenuItem-materialColor?: ResourceColor--><!--Device-NavigationMenuItem-materialColor?: ResourceColor-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**系统接口：** 此接口为系统接口。
