# CloseSwipeActionOptions

```TypeScript
declare interface CloseSwipeActionOptions
```

收起[EXPANDED](arkts-arkui-listitem-comp-swipeactionstate-e.md)状态[ListItem](arkts-arkui-listitem-comp.md)回调事件集合，用于设置收起动画完成后回调事件。

**起始版本：** 11

<!--Device-unnamed-declare interface CloseSwipeActionOptions--><!--Device-unnamed-declare interface CloseSwipeActionOptions-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## onFinish

```TypeScript
onFinish?: ()=>void
```

在收起动画完成后触发。未设置此属性时不触发回调。

**类型：** ()=&gt;void

**起始版本：** 11

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-CloseSwipeActionOptions-onFinish?: ()=>void--><!--Device-CloseSwipeActionOptions-onFinish?: ()=>void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
