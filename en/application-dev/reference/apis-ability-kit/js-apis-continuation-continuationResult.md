# ContinuationResult
<!--Kit: Ability Kit-->
<!--Subsystem: DistributedAbilityManager-->
<!--Owner: @hobbycao-->
<!--Designer: @gsxiaowen-->
<!--Tester: @hanjiawei-->
<!--Adviser: @hu-zhiqiong-->
<!-- md-trans-meta sourceCommit=8ab8316aa6e54b3f5df2f1d8d1125daaa6395ec3 translatedAt=2026-12-07T04:11:40.262Z pushedAt=2026-12-07T07:22:03.698Z nl=1 -->

The ContinuationResult module describes the device information returned by the continuation management entry.

> **NOTE**
> The initial APIs of this module are supported since API version 8 and deprecated since API version 22. You are advised to use [Distributed Device Management](../apis-distributedservice-kit/js-apis-distributedDeviceManager.md) instead.
>
> The APIs of this module can be used only in the stage model.

## ContinuationResult<sup>(deprecated)</sup>

Describes the device information returned by the continuation management entry after [on](js-apis-continuation-continuationManager.md#continuationmanagerondeviceselecteddeprecated) is called.

> **NOTE**
> 
> Deprecated since API version 22. You are advised to use [DeviceBasicInfo](../apis-distributedservice-kit/js-apis-distributedDeviceManager.md#devicebasicinfo) instead.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

| Name| Type| Read Only| Optional| Description|
| -------- | -------- | -------- | -------- | -------- |
| id | string | No| No| Device ID.|
| type | string | No| No| Device type.|
| name | string | No| No| Device name.|