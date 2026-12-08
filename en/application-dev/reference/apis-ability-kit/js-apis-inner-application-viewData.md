# ViewData

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @hanchen45; @Luobniz21-->
<!--Designer: @ccllee1-->
<!--Tester: @lixueqing513-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=27415df324fbfef3fba7ae1b59fc2bc2dafaaa17 translatedAt=2026-12-07T04:53:14.748Z pushedAt=2026-12-07T08:29:53.262Z nl=1 -->

View data information for autofill.

**Since**: 26.0.0

## Modules to Import

```ts
import { autoFillManager } from '@kit.AbilityKit';
```

## ViewData

**Since**: 26.0.0

**Atomic service API**: This API can be used in atomic services since API version 26.0.0.

**System capability:** SystemCapability.Ability.AbilityRuntime.AbilityCore

**Model restriction:** This API can be used only in the stage model.

| Name          | Type   | Read-Only | Optional | Description       |
| ------------- | ------ | ---- | ---- | --------- |
| bundleName    | string | No   | No   | App name. |
| pageUrl       | string | No   | No   | URL of the page. |
| pageNodeInfos | Array\<[PageNodeInfo](js-apis-inner-application-pageNodeInfo.md)> | No   | No   | Information about the page nodes. |
| pageRect      | [AutoFillRect](js-apis-inner-application-autoFillRect.md)         | No   | No   | Position coordinates and width and height information of the page. On PC/2-in-1 devices, Password Vault is displayed as a dialog box. To ensure that the dialog box position follows the input box, set both left and top to 0. |
