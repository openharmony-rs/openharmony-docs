# Interface (ManualExposure)
<!--Kit: Camera Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @qano-->
<!--Designer: @leoqsl-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=e4c9e80c217af10a171415a8ab7e6913b7cf1df0 translatedAt=2026-12-03T11:08:28.661Z pushedAt=2026-12-04T04:50:37.960Z nl=1 -->

**ManualExposure** inherits from [ManualExposureQuery](arkts-apis-camera-ManualExposureQuery.md).

Describes a manual exposure object.

> **NOTE**
>
> - The initial APIs of this module are supported since API version 10. Newly added APIs will be marked with a superscript to indicate their earliest API version.
> - The initial APIs of this interface are supported since API version 24.

## Modules to Import

```ts
import { camera } from '@kit.CameraKit';
```

## getExposureDuration<sup>24+</sup>

getExposureDuration(): number

Obtains the exposure duration.

**Atomic service API**: This API can be used in atomic services since API version 24.

**System capability**: SystemCapability.Multimedia.Camera.Core

**Return value**

| Type        | Description                          |
| ---------- | ----------------------------- |
| number    | Exposure duration, in microseconds. |

**Error codes**

For details about the error codes, see [Camera Error Codes](errorcode-camera.md).

| ID         | Error Message        |
| --------------- | --------------- |
| 7400102                |  Operation not allowed, session or inputdevice maybe abnormal.                                   |
| 7400103                |  Session not config.                                   |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

function getExposureDuration(photoSession: camera.PhotoSession): number {
  let exposureDuration: number = 0;
  try {
    exposureDuration = photoSession.getExposureDuration();
  } catch (error) {
    // Return the error code error.code on failure and handle it.
    let err = error as BusinessError;
    console.error(`The getExposureDuration call failed. error code: ${err.code}`);
  }
  return exposureDuration;
}
```

## setExposureDuration<sup>24+</sup>

setExposureDuration(exposureDuration: number): void

Sets the exposure duration.

The setting takes effect only when [ExposureMode](arkts-apis-camera-e.md#exposuremode) is set to **EXPOSURE_MODE_MANUAL**.

**Atomic service API**: This API can be used in atomic services since API version 24.

**System capability**: SystemCapability.Multimedia.Camera.Core

**Parameters**

| Name      | Type                           | Mandatory  | Description                           |
| -------- | -------------------------------| ---- | ----------------------------- |
| exposureDuration   | number  | Yes   | Exposure duration, in μs. Obtain the supported exposure duration range using the [getSupportedExposureDurationRange](arkts-apis-camera-ManualExposureQuery.md#getsupportedexposuredurationrange24) API.                 |

**Error codes**

For details about the error codes, see [Camera Error Codes](errorcode-camera.md).

| ID         | Error Message        |
| --------------- | --------------- |
| 7400103                |  Session not config.                                   |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

function setExposureDuration(photoSession: camera.PhotoSession, exposureDuration: number): void {
  try {
    let durationRange = photoSession.getSupportedExposureDurationRange();
    if (!durationRange.includes(exposureDuration)) {
      console.error(`invalid exposureDuration.`);
      return;
    }
    photoSession.setExposureDuration(exposureDuration);
  } catch (error) {
    // If the operation fails, an error code is returned. Obtain error.code and process it.
    let err = error as BusinessError;
    console.error(`The setExposureDuration call failed. error code: ${err.code}`);
  }
}
```
