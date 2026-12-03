# enterKioskModeWithExitPolicy

## Modules to Import

```TypeScript
import { kioskManager } from '@kit.AbilityKit';
```

## enterKioskModeWithExitPolicy

```TypeScript
function enterKioskModeWithExitPolicy(context: UIAbilityContext, exitPolicy: KioskExitPolicy): Promise<void>
```

Enters kiosk mode with a specified exit policy. This API uses a promise to return the result. When exitPolicy is DEFAULT, the behavior of entering kiosk mode is identical to enterKioskMode. When exitPolicy is CALLER_ONLY, kiosk mode exits only when the calling process exits.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-kioskManager-function enterKioskModeWithExitPolicy(context: UIAbilityContext, exitPolicy: KioskExitPolicy): Promise<void>--><!--Device-kioskManager-function enterKioskModeWithExitPolicy(context: UIAbilityContext, exitPolicy: KioskExitPolicy): Promise<void>-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| context | [UIAbilityContext](arkts-ability-uiabilitycontext-c.md) | Yes | Context of the UIAbility that needs to enter kiosk mode. |
| exitPolicy | [KioskExitPolicy](arkts-ability-kioskmanager-kioskexitpolicy-e.md) | Yes | Exit policy for kiosk mode. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [16000050](../errorcode-ability.md#16000050-internal-error) | Failed to connect to the system service. |
| [16000110](../errorcode-ability.md#16000110-application-is-not-in-the-kiosk-mode-list) | The current application is not in Kiosk app list and cannot enter Kiosk mode. |
| [16000111](../errorcode-ability.md#16000111-application-is-already-in-kiosk-mode) | The system is already in Kiosk mode and cannot enter Kiosk mode again. |
