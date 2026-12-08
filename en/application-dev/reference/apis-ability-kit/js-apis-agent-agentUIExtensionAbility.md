# @ohos.app.agent.AgentUIExtensionAbility (UI-based Agent Extension Component)

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @zexin_c-->
<!--Designer: @li-weifeng2024-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=74f3464c7ef1e27ca2f01f452c50ecb77790f261 translatedAt=2026-12-07T02:53:18.386Z pushedAt=2026-12-08T09:13:41.421Z nl=1 -->

AgentUIExtensionAbility inherits from [ohos.app.ability.UIExtensionAbility (UI-based ExtensionAbility Component)](js-apis-app-ability-uiExtensionAbility.md) and provides developers with access to the device side Agent UI display capability.

[ohos.app.agent.AgentExtensionAbility (Agent Extension Component)](./js-apis-app-agent-agentExtensionAbility.md) provides the agent extension capability. AgentUIExtensionAbility must run in the same process as AgentExtensionAbility and does not support running independently.

For details about the inheritance relationship of each ability, see [Inheritance Relationship of Ability](./js-apis-app-ability-ability.md#ability-inheritance-relationship).

> **NOTE**
>
> The initial APIs of this module are supported since API version 24. Newly added APIs will be marked with a superscript to indicate their earliest API version.
>
> The APIs of this module can be used only in the stage model.
>
> The APIs of this module are not supported in [HAR](../../quick-start/har-package.md) packages.

## Constraints

- A caller can start a maximum of five AgentUIExtensionAbility instances from the same provider at the same time.
- Neither the windows nor the ArkUI components in AgentUIExtensionAbility are allowed to create subwindows, nor are they supported for display in subwindows.

## Modules to Import

```ts
import { AgentUIExtensionAbility } from '@kit.AbilityKit';
```

## AgentUIExtensionAbility

AgentUIExtensionAbility inherits from [ohos.app.ability.UIExtensionAbility (UI-based ExtensionAbility Component)](js-apis-app-ability-uiExtensionAbility.md) and provides developers with access to the device side Agent UI display capability. For example, when an Agent developer wants to display the result returned by the Agent in another app, they can integrate AgentUIExtensionAbility to provide the capability of displaying an embedded pop-up window.

**System capability:** SystemCapability.Ability.AgentRuntime.Core

**Atomic service API**: This API can be used in atomic services since API version 24.
