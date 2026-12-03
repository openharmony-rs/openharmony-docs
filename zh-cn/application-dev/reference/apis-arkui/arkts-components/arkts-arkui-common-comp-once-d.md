# @Once

```TypeScript
declare const Once: PropertyDecorator
```

@Once作为辅助装饰器，用于状态管理V2中，需要搭配[@Param](../../../ui/state-management/arkts-new-param.md)使用，适用于仅从外部初始化一次且不接受后续同步变化的场景。若未与@Param配合使用，@Once单独使用将编译报错。

开发指南参考：[@Once：初始化同步一次](../../../ui/state-management/arkts-new-once.md)。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本23开始，该接口支持在ArkTS卡片中使用。

<!--Device-unnamed-declare const Once: PropertyDecorator--><!--Device-unnamed-declare const Once: PropertyDecorator-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
