# SubCommandInfo (System API)

```TypeScript
export interface SubCommandInfo
```

Describes the information of a CLI tool subcommand.

**Since:** 26.1.0

<!--Device-unnamed-export interface SubCommandInfo--><!--Device-unnamed-export interface SubCommandInfo-End-->

**System capability:** SystemCapability.Ability.AgentRuntime.Core

## cancelable

```TypeScript
readonly cancelable?: boolean
```

Indicates whether this subcommand supports cooperative cancellation via cancelSession. The default value is **false**. **true** means the subcommand can receive cancellation signals; **false** means it cannot receive cancellation signals.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-SubCommandInfo-readonly cancelable?: boolean--><!--Device-SubCommandInfo-readonly cancelable?: boolean-End-->

**System capability:** SystemCapability.Ability.AgentRuntime.Core

**System API:** This is a system API.

## isLongRunningHint

```TypeScript
readonly isLongRunningHint?: boolean
```

Indicates whether this subcommand is long-running. The default value is **false**. Note: this field is a status declaration only and does not change the timeout behavior of execTool.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-SubCommandInfo-readonly isLongRunningHint?: boolean--><!--Device-SubCommandInfo-readonly isLongRunningHint?: boolean-End-->

**System capability:** SystemCapability.Ability.AgentRuntime.Core

**System API:** This is a system API.
