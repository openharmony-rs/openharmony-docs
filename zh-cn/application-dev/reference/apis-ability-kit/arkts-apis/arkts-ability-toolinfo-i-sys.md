# ToolInfo（系统接口）

```TypeScript
export interface ToolInfo
```

ToolInfo用于描述系统命令行工具（CLI）的基本信息，包括工具名称、版本、描述、可执行路径、输入输出模式等。

**起始版本：** 26.1.0

<!--Device-unnamed-export interface ToolInfo--><!--Device-unnamed-export interface ToolInfo-End-->

**系统能力：** SystemCapability.Ability.AgentRuntime.Core

## cancelable

```TypeScript
readonly cancelable?: boolean
```

标识当前工具是否支持通过cancelSession进行协作式取消，默认为false。true表示可接收取消信号，false表示不支持接收取消信号。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ToolInfo-readonly cancelable?: boolean--><!--Device-ToolInfo-readonly cancelable?: boolean-End-->

**系统能力：** SystemCapability.Ability.AgentRuntime.Core

**系统接口：** 此接口为系统接口。

## isLongRunningHint

```TypeScript
readonly isLongRunningHint?: boolean
```

标识当前工具是否为长时工具，默认为false。注意：本字段仅作为状态声明，不会改变execTool的超时行为。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ToolInfo-readonly isLongRunningHint?: boolean--><!--Device-ToolInfo-readonly isLongRunningHint?: boolean-End-->

**系统能力：** SystemCapability.Ability.AgentRuntime.Core

**系统接口：** 此接口为系统接口。
