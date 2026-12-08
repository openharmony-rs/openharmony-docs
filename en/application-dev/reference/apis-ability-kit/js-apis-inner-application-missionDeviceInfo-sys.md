# MissionDeviceInfo (System API)
<!--Kit: Ability Kit-->
<!--Subsystem: DistributedAbilityManager-->
<!--Owner: @hobbycao-->
<!--Designer: @gsxiaowen-->
<!--Tester: @zhaodengqi-->
<!--Adviser: @hu-zhiqiong-->
<!-- md-trans-meta sourceCommit=44b27c94394f6a9dd41b96479ddd8acdc7040a82 translatedAt=2026-12-07T04:33:50.078Z pushedAt=2026-12-07T08:14:13.648Z nl=1 -->

The module defines the parameters required for registering a listener. It can be used as an input parameter in [registerMissionListener](js-apis-distributedMissionManager-sys.md#distributedmissionmanagerregistermissionlistener).

> **NOTE**
>
> The initial APIs of this module are supported since API version 9. Newly added APIs will be marked with a superscript to indicate their earliest API version.
>
> The APIs provided by this module are system APIs.
>
> The APIs of this module can be used only in the stage model.

## Modules to Import

```ts
import { distributedMissionManager } from '@kit.AbilityKit';
```

## Attributes

**Device behavior difference:** This API does not take effect on Wearable devices that do not support distributed services.

**Required permissions**: ohos.permission.MANAGE_MISSIONS

**System API**: This is a system API.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.AbilityRuntime.Mission

| Name      | Type  | Read-Only  | Optional  | Description     |
| -------- | ------ | ---- | ---- | ------- |
| deviceId | string | No   | No   | Device ID.|
