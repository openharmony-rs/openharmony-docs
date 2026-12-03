# @ohos.arkui.placeholderRegister

## 导入模块

```TypeScript
import { PlaceholderOptions, PlaceholderProvider, PlaceholderRegister } from '@kit.ArkUI';
```

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [PlaceholderRegister](arkts-arkui-arkui-placeholderregister-placeholderregister-c.md) | 滚动占位模板的注册表，提供占位模板的注册、注销和查询能力。每个UI实例持有独立的注册表，在一个UI实例中注册的占位模板对其他UI实例不可见。请勿自行构造PlaceholderRegister实例，应通过getPlaceholderRegister()获取当前UI实例的注册表。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [PlaceholderOptions](arkts-arkui-arkui-placeholderregister-placeholderoptions-i.md) | 描述滚动组件单个列表项的占位信息。真实列表项需要分帧创建时，可滚动组件会先显示该项的占位组件。 |

### 类型

| 名称 | 说明 |
| --- | --- |
| [PlaceholderProvider](arkts-arkui-placeholderprovider-t.md) | 提供可滚动组件子项的占位信息。 |
