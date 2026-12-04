# CopyEvent

```TypeScript
declare interface CopyEvent
```

定义用户复制事件。

**起始版本：** 12

<!--Device-unnamed-declare interface CopyEvent--><!--Device-unnamed-declare interface CopyEvent-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## preventDefault

```TypeScript
preventDefault?: Callback<void>
```

阻止系统默认复制事件。

省略时，执行系统默认复制行为。

**类型：** [Callback](arkts-arkui-common-comp-callback-i.md)&lt;void&gt;

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-CopyEvent-preventDefault?: Callback<void>--><!--Device-CopyEvent-preventDefault?: Callback<void>-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
