# offTopSessionChangeForAudioZone

## Modules to Import

```TypeScript
import { avSession } from '@kit.AVSessionKit';
```

## offTopSessionChangeForAudioZone

```TypeScript
function offTopSessionChangeForAudioZone(userId: number, callback?: Callback<AVSessionDescriptor>): void
```

Unregister top session changed callback for a specific audio zone.

**Since:** 26.0.1

**Required permissions:** ohos.permission.MANAGE_MEDIA_RESOURCES

**Model restriction:** This API can be used only in the stage model.

<!--Device-avSession-function offTopSessionChangeForAudioZone(userId: int, callback?: Callback<AVSessionDescriptor>): void--><!--Device-avSession-function offTopSessionChangeForAudioZone(userId: int, callback?: Callback<AVSessionDescriptor>): void-End-->

**System capability:** SystemCapability.Multimedia.AVSession.Manager

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| userId | number | Yes | The userid which belongs to an audio zone. <br>The value should be an integer. |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[AVSessionDescriptor](arkts-avsession-avsession-avsessiondescriptor-i.md)&gt; | No | Used to unregister listener for ('topSessionChange') command. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | permission denied. |
| [6700101](../errorcode-avsession.md#6700101-session-service-not-running) | Session service is not running. |
