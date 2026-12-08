# @ohos.multimedia.cameraPicker (Camera Picker)
<!--Kit: Camera Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @qano-->
<!--Designer: @leo_ysl-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=dc7afc9d502e546adfd3b369672aebfa1b39ed38 translatedAt=2026-12-03T11:26:53.800Z pushedAt=2026-12-04T08:49:00.413Z nl=1 -->

The module provides APIs for an application to use the system camera to take photos or record videos, depending on the media type specified by the application. The application must call these APIs within a UIAbility. Otherwise, the camera picker cannot be started.

> **NOTE**
>
> The initial APIs of this module are supported since API version 11. Newly added APIs will be marked with a superscript to indicate their earliest API version.

## Modules to Import

```ts
import { cameraPicker } from '@kit.CameraKit';
```

## cameraPicker.pick

pick(context: Context, mediaTypes: Array\<PickerMediaType\>, pickerProfile: PickerProfile): Promise\<PickerResult\>

Starts the camera picker and enters the corresponding mode based on the media type. This API uses a promise to return the result.

> **NOTE**
>
> When an app is running on a widescreen foldable device and the camera picker is launched while the device is unfolded, switching the device from unfolded to folded will automatically move the camera picker to the background.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.Multimedia.Camera.Core

**Parameters**

| Name         | Type                                           | Mandatory| Description                         |
| -------------- |-------------------------------------------------| ---- | ---------------------------- |
| context        | [Context](../apis-ability-kit/js-apis-inner-application-context.md) | Yes  | Application context.                  |
| mediaTypes     | Array\<[PickerMediaType](#pickermediatype)\>    | Yes  | Media type.                   |
| pickerProfile  | [PickerProfile](#pickerprofile)                 | Yes  | Profile of the camera picker.           |

**Return value**

| Type                                            | Description                                                                                  |
| ----------------------------------------------- | -------------------------------------------------------------------------------------- |
| Promise\<PickerResult\>                         | Promise used to return the processing result ([PickerResult](#pickerresult)) of the camera picker.       |

**Example**

```ts
import { cameraPicker } from '@kit.CameraKit';
import { camera } from '@kit.CameraKit';
import { BusinessError } from '@kit.BasicServicesKit';

async function demo(context: Context) {
  try {
    let pickerProfile: cameraPicker.PickerProfile = {
      cameraPosition: camera.CameraPosition.CAMERA_POSITION_BACK
    };
    let pickerResult: cameraPicker.PickerResult = await cameraPicker.pick(context,
      [cameraPicker.PickerMediaType.PHOTO, cameraPicker.PickerMediaType.VIDEO], pickerProfile);
    console.info("the pick pickerResult is:" + JSON.stringify(pickerResult));
  } catch (error) {
    let err = error as BusinessError;
    console.error(`the pick call failed. error code: ${err.code}`);
  }
}
```

## PickerMediaType

Enumerates the media types displayed in the camera picker.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.Multimedia.Camera.Core

| Name            | Value   | Description    |
| ----------------| ----  | ---------|
| PHOTO           | 'photo' | Photo mode. |
| VIDEO           | 'video' | Video mode.|


## PickerProfile

Defines the configuration information about the camera picker.

**System capability**: SystemCapability.Multimedia.Camera.Core

| Name          | Type                              | Read-Only| Optional| Description        |
| -------------- | --------------------------------- | ----- | ----- | ------------ |
| cameraPosition       | [camera.CameraPosition](arkts-apis-camera-e.md#cameraposition) | No   | No   | Camera position.<br>**Atomic service API**: This API can be used in atomic services since API version 12.   |
| saveUri        | string                            | No   | Yes   | URI for saving the configuration information. For the default value, see [constructor](../apis-core-file-kit/js-apis-file-fileuri.md#constructor10). The **saveUri** parameter is optional. If this parameter is not configured, the captured photos and videos are saved to the media library by default. If the photos and videos are not to be saved to the media library, configure the file resource path in the application sandbox. When passing a resource path, ensure that the file exists and has the write permission; otherwise, the saving fails.<br>**Atomic service API**: This API can be used in atomic services since API version 12.|
| videoDuration  | number                            | No   | Yes   | Maximum recording duration, in seconds (s). The default value is **0**, which means no maximum recording duration is set.<br>**Atomic service API**: This API can be used in atomic services since API version 12.|
| enableC2PA  | boolean | No   | Yes   | Whether to enable the C2PA (Coalition for Content Provenance and Authenticity) signature function. The value **true** indicates that this function should be enabled, and **false** indicates the opposite.<br>**Since:** 26.1.0<br> **Model restriction:** This API can only be used in the stage model.<br>**Atomic service API**: This API can be used in atomic services since API version 26.1.0.  |
| c2PASignatureConfig  | [C2PASignatureConfig](#c2pasignatureconfig)  | No   | Yes   | C2PA signature information. If the related information is not to be added during signing, this parameter can be omitted.<br>**Since:** 26.1.0<br> **Model restriction:** This API can only be used in the stage model.<br>**Atomic service API**: This API can be used in atomic services since API version 26.1.0.|


## PickerResult

Defines the processing result of the camera picker.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.Multimedia.Camera.Core

| Name          | Type                               | Read-Only| Optional| Description                           |
| -------------- | ---------------------------------- | ----- | ----- | -------------------------------- |
| resultCode     | number                             | No  | No  | Result code. The value **0** means that the processing is successful, and **-1** means that the processing fails.|
| resultUri      | string                             | No  | No  | URI of the result. If **saveUri** is empty, **resultUri** is a public media path. If **saveUri** is not empty and the application has the write permission on the URI, the value of **resultUri** is the same as that of **saveUri**. If **saveUri** is not empty and the application does not have the write permission on the URI, **resultUri** cannot be obtained.|
| mediaType      | [PickerMediaType](#pickermediatype)| No  | No  | Media type.                 |

## cameraPicker.isC2PASignatureSupported

isC2PASignatureSupported(): boolean

Checks whether the camera picker supports the C2PA signature function.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.Multimedia.Camera.Core

**Return value**

| Type    | Description                                         |
|---------|----------------------------------------------|
| boolean | Whether to support the C2PA signature function. **true** if supported, and**false** otherwise. If the API call fails, **undefined** is returned. |

**Example**

```ts
import { cameraPicker } from '@kit.CameraKit';
import { BusinessError } from '@kit.BasicServicesKit';

function isC2PASignatureSupported(): void {
  try {
    let isSupported: boolean = cameraPicker.isC2PASignatureSupported();
    console.info(`isC2PASignatureSupported: ${isSupported}`);
  } catch (error) {
    let err = error as BusinessError;
    console.error(`The isC2PASignatureSupported call failed. error code: ${err.code}`);
  }
}
```

## C2PASignatureConfig

Describes the C2PA signature information of the camera picker, which contains the author name and author ID.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.Multimedia.Camera.Core

| Name       | Type    | Read-Only | Optional | Description                                       |
| ----------|--------| -----|----|------------------------------------------|
| authorID  | string | No   | Yes  | C2PA signature author ID. This field is optional. If it is not set, the C2PA signature will not contain the author ID. |
| authorName| string | No   | Yes  | C2PA signature author name. This field is optional. If it is not set, the C2PA signature will not contain the author name. |
