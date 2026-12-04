# RichEditorGesture（系统接口）

```TypeScript
declare interface RichEditorGesture
```

用户手势事件。

**起始版本：** 11

<!--Device-unnamed-declare interface RichEditorGesture--><!--Device-unnamed-declare interface RichEditorGesture-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## onDoubleClick

```TypeScript
onDoubleClick?: Callback<GestureEvent>
```

双击事件回调函数，在用户双击操作完成时触发。回调参数为[GestureEvent](arkts-arkui-tapgesture-comp-gestureevent-i.md)对象，包含手势事件信息。

**类型：** [Callback](arkts-arkui-common-comp-callback-i.md)&lt;[GestureEvent](arkts-arkui-tapgesture-comp-gestureevent-i.md)&gt;

**起始版本：** 14

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-RichEditorGesture-onDoubleClick?: Callback<GestureEvent>--><!--Device-RichEditorGesture-onDoubleClick?: Callback<GestureEvent>-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**系统接口：** 此接口为系统接口。
