# @ohos.app.ability.insightIntent (Basic Definitions of InsightIntent Framework) (System API)

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @linjunjie6-->
<!--Designer: @li-weifeng2024-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=e01350d88b673bbd3dab4c76e0fbd0aea5a52870 translatedAt=2026-12-07T03:14:52.846Z pushedAt=2026-12-07T03:28:05.286Z nl=1 -->

This module provides basic definitions of the [InsightIntent framework](../../application-models/insight-intent-overview.md).

> **NOTE**
>
> The initial APIs of this module are supported since API version 11. Newly added APIs will be marked with a superscript to indicate their earliest API version.
>
> The APIs of this module can be used only in the stage model.
>
> This topic describes only system APIs provided by the module. For details about its public APIs, see [@ohos.app.ability.insightIntent (Basic Definitions of InsightIntent Framework)](js-apis-app-ability-insightIntent.md).

## Modules to Import

```ts
import { insightIntent } from '@kit.AbilityKit';
```

## ExecuteMode

Intent execution mode. Indicates the mode passed when a system entry triggers intent execution. The execution modes supported by each intent are defined during intent development.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

| Name| Value| Description|
| -------- | -------- | -------- |
| SERVICE_EXTENSION_ABILITY | 3 | Starts a ServiceExtensionAbility.<br>**System API:** This API is a system API.|
