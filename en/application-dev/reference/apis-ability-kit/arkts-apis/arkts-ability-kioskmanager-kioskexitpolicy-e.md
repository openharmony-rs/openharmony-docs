# KioskExitPolicy

```TypeScript
export enum KioskExitPolicy
```

Defines the exit policy for kiosk mode.

**Since:** 26.1.0

<!--Device-kioskManager-export enum KioskExitPolicy--><!--Device-kioskManager-export enum KioskExitPolicy-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

## CALLER_ONLY

```TypeScript
CALLER_ONLY = 1
```

Caller-only exit policy. Kiosk mode exits only when the calling process (recorded pid) exits or crashes. Other processes of the same application do not trigger exit.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-KioskExitPolicy-CALLER_ONLY = 1--><!--Device-KioskExitPolicy-CALLER_ONLY = 1-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

## DEFAULT

```TypeScript
DEFAULT = 0
```

Default exit policy. Kiosk mode exits when any process of the same bundleName exits, identical to the behavior of enterKioskMode.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-KioskExitPolicy-DEFAULT = 0--><!--Device-KioskExitPolicy-DEFAULT = 0-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core
