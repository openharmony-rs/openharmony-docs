# AbilityResult
<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @zhu-feimo-->
<!--Designer: @ccllee1-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=a25f23f63f302873dc43f20e41915285e52f064b translatedAt=2026-12-07T04:16:16.286Z pushedAt=2026-12-07T07:22:09.521Z nl=1 -->

The module defines the result code and data returned to the caller when a started UIAbility is terminated.

> **NOTE**
>
> The initial APIs of this module are supported since API version 7. Newly added APIs will be marked with a superscript to indicate their earliest API version.

## Modules to Import

[Stage model](../../application-models/ability-terminology.md#stage-model):
```ts
import { common } from '@kit.AbilityKit';
```

[FA model](../../application-models/ability-terminology.md#fa-model):
```ts
import ability from '@ohos.ability.ability';
```

## How to Use

In the stage model, you can use [startAbilityForResult](js-apis-inner-application-uiAbilityContext.md#startabilityforresult) to obtain the AbilityResult object returned when the started UIAbility is terminated by calling [terminateSelfWithResult](js-apis-inner-application-uiAbilityContext.md#terminateselfwithresult).

In the FA model, you can use [startAbilityForResult](js-apis-ability-featureAbility.md#featureabilitystartabilityforresult7) to obtain the AbilityResult object returned after the started UIAbility is terminated by calling [terminateSelfWithResult](js-apis-ability-featureAbility.md#featureabilityterminateselfwithresult7).

## Attributes

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.Ability.AbilityBase

| Name       |  Type                | Read-only| Optional| Description                                                        |
| ----------- | -------------------- | ---- | ---- | ------------------------------------------------------------ |
| resultCode  | number               | No  | No  | Result code returned by the target party to the caller after the UIAbility of the target party is started and then terminated.<br>- In normal cases, the result code sent by the target party is returned.<br>- In abnormal cases, the value **-1** is returned.                               |
| want  | [Want](js-apis-app-ability-want.md) | No  | Yes  | Data returned after the started UIAbility is terminated.|
