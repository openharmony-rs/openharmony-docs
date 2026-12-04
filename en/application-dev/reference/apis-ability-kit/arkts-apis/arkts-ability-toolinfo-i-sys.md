# ToolInfo (System API)

```TypeScript
export interface ToolInfo
```

ToolInfo describes the basic information of a CLI tool, including the tool name, version, description, executable path, and input/output schema.

**Since:** 26.1.0

<!--Device-unnamed-export interface ToolInfo--><!--Device-unnamed-export interface ToolInfo-End-->

**System capability:** SystemCapability.Ability.AgentRuntime.Core

## cancelable

```TypeScript
readonly cancelable?: boolean
```

Indicates whether the current tool supports cooperative cancellation via cancelSession. The default value is **false**. **true** means the tool can receive cancellation signals; **false** means it cannot receive cancellation signals.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ToolInfo-readonly cancelable?: boolean--><!--Device-ToolInfo-readonly cancelable?: boolean-End-->

**System capability:** SystemCapability.Ability.AgentRuntime.Core

**System API:** This is a system API.

## isLongRunningHint

```TypeScript
readonly isLongRunningHint?: boolean
```

Indicates whether the current tool is a long-running tool. The default value is **false**. Note: this field is a status declaration only and does not change the timeout behavior of execTool.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ToolInfo-readonly isLongRunningHint?: boolean--><!--Device-ToolInfo-readonly isLongRunningHint?: boolean-End-->

**System capability:** SystemCapability.Ability.AgentRuntime.Core

**System API:** This is a system API.
