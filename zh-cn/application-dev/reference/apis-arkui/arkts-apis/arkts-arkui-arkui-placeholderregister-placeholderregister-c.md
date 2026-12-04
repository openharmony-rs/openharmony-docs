# PlaceholderRegister

```TypeScript
export class PlaceholderRegister
```

滚动占位模板的注册表，提供占位模板的注册、注销和查询能力。每个UI实例持有独立的注册表，在一个UI实例中注册的占位模板对其他UI实例不可见。请勿自行构造PlaceholderRegister实例，应通过getPlaceholderRegister()获取当前UI实例的注册表。

**起始版本：** 26.1.0

<!--Device-unnamed-export class PlaceholderRegister--><!--Device-unnamed-export class PlaceholderRegister-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { PlaceholderOptions, PlaceholderProvider, PlaceholderRegister } from '@kit.ArkUI';
```

## isRegistered

```TypeScript
isRegistered(id: string): boolean
```

查询当前UI实例下是否已注册指定id的占位模板。

该接口为只读查询，不改变注册状态，也不影响后续占位行为。无论框架当前是否为该模板保留预构建的占位实例，模板的注册状态均保持不变。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-PlaceholderRegister-isRegistered(id: string): boolean--><!--Device-PlaceholderRegister-isRegistered(id: string): boolean-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | 需要查询的占位模板id。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | true表示当前UI实例已注册该id，false表示未注册。 |

## register

```TypeScript
register(id: string, builder: WrappedBuilder<[]>): void
```

注册滚动占位模板，将占位builder绑定到指定id，供可滚动组件的scrollPlaceholder属性按id引用。

占位模板须为全局、无参的@Builder({ isPlaceholder: true })函数，且只做只读静态渲染：不得访问响应式状态，不得注册手势或业务回调。传入的builder须经过wrapBuilder包装。

重复注册相同id时，会原子地发布新版本的模板；已派发的占位任务在上屏前会先与模板版本做校验。

框架在注册时校验编译产物中携带的受限Builder标记：未在编译期标记@Builder({ isPlaceholder: true })的builder（包括通过绕过编译期类型检查的动态方式传入的builder）会被拒绝注册，该id不会注册成功，scrollPlaceholder的provider命中该id时使用系统默认占位。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-PlaceholderRegister-register(id: string, builder: WrappedBuilder<[]>): void--><!--Device-PlaceholderRegister-register(id: string, builder: WrappedBuilder<[]>): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | 占位模板的id，scrollPlaceholder的PlaceholderProvider通过该id引用模板。 |
| builder | [WrappedBuilder](../arkts-components/arkts-arkui-common-comp-wrappedbuilder-c.md)&lt;[]&gt; | 是 | 经wrapBuilder包装后的全局无参占位builder，不接受裸builder函数。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [100031](../errorcode-scroll.md#100031-占位模板注册被拒绝) | Registration rejected: the builder is not marked with **@Builder({ isPlaceholder: true })**. The ID is not registered. |

## unregister

```TypeScript
unregister(id: string): void
```

注销当前UI实例下指定id的占位模板。

模板注销后，该id不再能被匹配：scrollPlaceholder的provider命中该id时使用系统默认占位，已为该模板派发的占位任务不会上屏。注销未注册的id时，静默处理，不产生异常。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-PlaceholderRegister-unregister(id: string): void--><!--Device-PlaceholderRegister-unregister(id: string): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | 需要注销的占位模板id。 |
