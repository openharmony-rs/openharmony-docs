# DialogSheet

```TypeScript
declare interface DialogSheet
```

Dialog sheet的配置项。

**起始版本：** 26.0.1

<!--Device-dialog-declare interface DialogSheet--><!--Device-dialog-declare interface DialogSheet-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { dialog, DialogBaseAlignment, DialogButtonOrientation, DialogState, DialogResult, DialogDismissal, DialogBaseController, HandednessFollowMode } from '@kit.ArkUI';
```

## action

```TypeScript
action: VoidCallback
```

单击选项时执行的回调。

**类型：** [VoidCallback](arkts-arkui-voidcallback-t.md)

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-DialogSheet-action: VoidCallback--><!--Device-DialogSheet-action: VoidCallback-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## icon

```TypeScript
icon?: ResourceStr
```

图标内容。

**类型：** [ResourceStr](arkts-arkui-resourcestr-t.md)

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-DialogSheet-icon?: ResourceStr--><!--Device-DialogSheet-icon?: ResourceStr-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## title

```TypeScript
title: ResourceStr
```

标题内容。

**类型：** [ResourceStr](arkts-arkui-resourcestr-t.md)

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-DialogSheet-title: ResourceStr--><!--Device-DialogSheet-title: ResourceStr-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
