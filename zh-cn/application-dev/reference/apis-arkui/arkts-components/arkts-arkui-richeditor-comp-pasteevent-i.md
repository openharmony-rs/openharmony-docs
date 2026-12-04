# PasteEvent

```TypeScript
declare interface PasteEvent
```

定义用户粘贴事件。

**起始版本：** 11

<!--Device-unnamed-declare interface PasteEvent--><!--Device-unnamed-declare interface PasteEvent-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## preventDefault

```TypeScript
preventDefault?: Callback<void>
```

阻止系统默认粘贴事件。

省略时，执行系统默认粘贴行为。

**类型：** [Callback](arkts-arkui-common-comp-callback-i.md)&lt;void&gt;

**起始版本：** 11

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-PasteEvent-preventDefault?: Callback<void>--><!--Device-PasteEvent-preventDefault?: Callback<void>-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
