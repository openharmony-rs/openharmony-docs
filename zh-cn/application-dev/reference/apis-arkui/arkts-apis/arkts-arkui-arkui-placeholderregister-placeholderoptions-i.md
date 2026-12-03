# PlaceholderOptions

```TypeScript
export interface PlaceholderOptions
```

描述滚动组件单个列表项的占位信息。真实列表项需要分帧创建时，可滚动组件会先显示该项的占位组件。

**起始版本：** 26.1.0

<!--Device-unnamed-export interface PlaceholderOptions--><!--Device-unnamed-export interface PlaceholderOptions-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { PlaceholderOptions, PlaceholderProvider, PlaceholderRegister } from '@kit.ArkUI';
```

## id

```TypeScript
id?: string
```

占位模板的id。注册表通过UI实例的getPlaceholderRegister()获取，占位builder通过其register方法注册。未设置、设置为空字符串或未注册时，使用系统默认占位。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-PlaceholderOptions-id?: string--><!--Device-PlaceholderOptions-id?: string-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## size

```TypeScript
size?: SizeOptions
```

占位的建议尺寸。真实列表项创建完成后会按列表项的正常布局约束重新布局，建议尺寸越接近真实列表项的尺寸，替换时的视觉跳动越小。

**类型：** [SizeOptions](arkts-arkui-sizeoptions-i.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-PlaceholderOptions-size?: SizeOptions--><!--Device-PlaceholderOptions-size?: SizeOptions-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
