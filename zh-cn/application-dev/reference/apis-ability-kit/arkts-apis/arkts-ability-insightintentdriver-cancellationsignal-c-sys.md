# CancellationSignal（系统接口）

```TypeScript
class CancellationSignal
```

取消信号，用于取消在途的意图执行。调用方创建实例后，通过[ExecuteParam.cancellationSignal](arkts-ability-insightintentdriver-executeparam-i-sys.md#cancellationsignal)传入[execute](arkts-ability-insightintentdriver-execute-f-sys.md)，此后可调用cancel()取消该执行。仅当意图声明了可取消能力（意图定义的**cancellable**字段）时才会建立取消链路：对未声明该能力的意图传入本signal将在提交时以401拒绝。

- cancel()幂等（仅首次调用生效），返回void且不抛错：当绑定的执行不存在或已结束时，cancel()为静默no-op，  
最终结果一律经execute()的Promise收敛（取消收敛后以16000139拒绝）。  
- 一个signal同一时刻至多绑定一个在途执行；绑定执行收敛后，signal可复用于后续的execute()。  
- signal一旦取消则永久保持取消状态。向execute()传入已取消的signal会立即以16000139拒绝，不派发执行（fail fast）。  
- 系统侧取消（超时、资源约束）不会置位本signal；调用方通过execute()的Promise拒绝感知此类取消。

**起始版本：** 26.1.0

<!--Device-insightIntentDriver-class CancellationSignal--><!--Device-insightIntentDriver-class CancellationSignal-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { insightIntentDriver } from '@kit.AbilityKit';
```

## cancel

```TypeScript
cancel(): void
```

取消与本信号绑定的在途意图执行（若存在）。

本方法立即置位本地取消标志（isCancelled()立刻返回true，无需等待IPC往返），随后向系统提交取消请求，系统执行与超时完全相同的取消链路。本方法在请求提交后即返回：不等待实现方完成清理。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-CancellationSignal-cancel(): void--><!--Device-CancellationSignal-cancel(): void-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |

## constructor

```TypeScript
constructor()
```

创建一个CancellationSignal实例。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-CancellationSignal-constructor()--><!--Device-CancellationSignal-constructor()-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |

## isCancelled

```TypeScript
isCancelled(): boolean
```

检查本信号是否已被取消。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-CancellationSignal-isCancelled(): boolean--><!--Device-CancellationSignal-isCancelled(): boolean-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 若cancel()已被调用则为true。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
