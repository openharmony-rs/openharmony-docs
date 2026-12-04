# EditableSaveButtonV2Options

```TypeScript
export declare interface EditableSaveButtonV2Options
```

保存按钮配置选项接口。

**起始版本：** 26.0.0

<!--Device-unnamed-export declare interface EditableSaveButtonV2Options--><!--Device-unnamed-export declare interface EditableSaveButtonV2Options-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { EditableLeftIconTypeV2, EditableTitleBarV2, EditableLeftIconV2, EditableLeftIconV2Options, EditableTitleV2, EditableTitleV2Options, EditableTitleBarItemV2, EditableTitleBarItemV2Options, EditableTitleBarMenuItemV2, EditableTitleBarMenuItemV2Options, EditableSaveButtonV2, EditableSaveButtonV2Options, EditableTitleBarStyleV2, EditableTitleBarStyleV2Options } from '@kit.ArkUI';
```

## defaultFocus

```TypeScript
defaultFocus?: boolean
```

是否默认获取焦点。

true：获焦。

false：不获焦。

默认值：false。

**类型：** boolean

**默认值：** false

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-EditableSaveButtonV2Options-defaultFocus?: boolean--><!--Device-EditableSaveButtonV2Options-defaultFocus?: boolean-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## isRequired

```TypeScript
isRequired?: boolean
```

是否显示保存按钮。

true：显示保存按钮。

false：不显示保存按钮。

默认值：true。

**类型：** boolean

**默认值：** true

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-EditableSaveButtonV2Options-isRequired?: boolean--><!--Device-EditableSaveButtonV2Options-isRequired?: boolean-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## onAction

```TypeScript
onAction?: OnActionCallback
```

点击保存按钮的回调函数。未设置时点击按钮无响应。

**类型：** [OnActionCallback](arkts-arkui-editabletitlebarv2-onactioncallback-t.md)

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-EditableSaveButtonV2Options-onAction?: OnActionCallback--><!--Device-EditableSaveButtonV2Options-onAction?: OnActionCallback-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
