# SubCommandInfo（系统接口）

```TypeScript
export interface SubCommandInfo
```

描述CLI工具子命令的信息。

**起始版本：** 26.1.0

<!--Device-unnamed-export interface SubCommandInfo--><!--Device-unnamed-export interface SubCommandInfo-End-->

**系统能力：** SystemCapability.Ability.AgentRuntime.Core

## cancelable

```TypeScript
readonly cancelable?: boolean
```

标识当前子命令是否支持通过cancelSession进行协作式取消，默认为false。true表示可接收取消信号，false表示不支持接收取消信号。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-SubCommandInfo-readonly cancelable?: boolean--><!--Device-SubCommandInfo-readonly cancelable?: boolean-End-->

**系统能力：** SystemCapability.Ability.AgentRuntime.Core

**系统接口：** 此接口为系统接口。

## isLongRunningHint

```TypeScript
readonly isLongRunningHint?: boolean
```

标识当前子命令是否为长时命令，默认为false。注意：本字段仅作为状态声明，不会改变execTool的超时行为。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-SubCommandInfo-readonly isLongRunningHint?: boolean--><!--Device-SubCommandInfo-readonly isLongRunningHint?: boolean-End-->

**系统能力：** SystemCapability.Ability.AgentRuntime.Core

**系统接口：** 此接口为系统接口。
