# @Param

```TypeScript
declare const Param: PropertyDecorator
```

@Param在[状态管理V2](../../../ui/state-management/arkts-state-management-overview.md#状态管理v2)中用于接收外部输入，实现父子组件之间的单向数据同步。适用于父组件需要向子组件单向传递状态数据的场景，能够简化组件间通信，保证数据流向清晰。@Param装饰的变量不允许在组件内部直接修改，如需子组件向父组件同步数据，请配合[@Event](arkts-arkui-common-comp-event-d.md#event)使用。

开发指南参考：[@Param：组件外部输入](../../../ui/state-management/arkts-new-param.md)。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本23开始，该接口支持在ArkTS卡片中使用。

<!--Device-unnamed-declare const Param: PropertyDecorator--><!--Device-unnamed-declare const Param: PropertyDecorator-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
