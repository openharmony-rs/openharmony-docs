# RefreshStatus

```TypeScript
declare enum RefreshStatus
```

RefreshStatus刷新状态枚举。

**起始版本：** 8

<!--Device-unnamed-declare enum RefreshStatus--><!--Device-unnamed-declare enum RefreshStatus-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## Done

```TypeScript
Done = 4
```

刷新结束，返回初始状态（顶部）。

**起始版本：** 8

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-RefreshStatus-Done = 4--><!--Device-RefreshStatus-Done = 4-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## Drag

```TypeScript
Drag = 1
```

下拉中，下拉距离小于刷新距离。

若此时松手，组件进入Inactive状态；若此时继续下拉使下拉距离超过刷新距离，组件进入OverDrag状态。

**起始版本：** 8

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-RefreshStatus-Drag = 1--><!--Device-RefreshStatus-Drag = 1-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## Inactive

```TypeScript
Inactive = 0
```

默认未下拉状态。

**起始版本：** 8

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-RefreshStatus-Inactive = 0--><!--Device-RefreshStatus-Inactive = 0-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## OverDrag

```TypeScript
OverDrag = 2
```

下拉中，下拉距离超过刷新距离。

若此时松手，组件进入Refresh状态；若此时上滑使下拉距离小于刷新距离，组件进入Drag状态。

**起始版本：** 8

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-RefreshStatus-OverDrag = 2--><!--Device-RefreshStatus-OverDrag = 2-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## Refresh

```TypeScript
Refresh = 3
```

下拉结束，回弹至刷新距离，进入刷新中状态。

**起始版本：** 8

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-RefreshStatus-Refresh = 3--><!--Device-RefreshStatus-Refresh = 3-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
