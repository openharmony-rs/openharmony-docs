# Class (SingleFileMovingPhotoUtil)
<!--Kit: Media Library Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @yixiaoff-->
<!--Designer: @liweilu1-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=a464899fa1d014bdd6635b1fd183ea2b9e923d5f translatedAt=2026-12-09T07:37:14.154Z pushedAt=2026-12-09T08:29:57.717Z nl=1 -->

A single-file moving photo is a moving photo that encapsulates an image and a video in the same file. The file is formed by concatenating the image data and the video data in sequence, with the video data placed after the image data. Compared with the dual-file form in which the image and video are saved separately, a single-file moving photo is easier to transfer, back up, and share.

This class provides the capabilities of checking, splitting, and merging single-file moving photos, and obtaining the video offset. For the related development guide, see [Using Single-File Moving Photos](../../media/medialibrary/photoAccessHelper-singlefile-movingphoto.md).

**Since:** 26.1.0

## Modules to Import

```ts
import { photoAccessHelper } from '@kit.MediaLibraryKit';
```

## isSingleFileMovingPhoto

static isSingleFileMovingPhoto(uri: string): boolean

Checks whether the asset corresponding to the specified URI is a single-file moving photo.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

**Parameters**

| Name  | Type    | Mandatory | Description                       |
| ------- | ------- | ---- | -------------------------- |
| uri | string | Yes   | URI of the asset to be checked. |

**Return value**

| Type                                    | Description              |
| --------------------------------------- | ----------------- |
| boolean | Check result. It indicates whether the asset corresponding to the URI is a single-file moving photo. The value **true** means yes, and **false** means no. |

**Error codes**

For details about the error codes, see [Media Library Error Codes](errorcode-medialibrary.md).

| ID | Error Message |
| -------- | ---------------------------------------- |
| 23800151 | The scenario parameter verification fails. Possible causes:<br>1. The uri is invalid.<br>2. The uri can not be opened. |

**Example**

```ts
async function example() {
  try {
    let uri: string = 'file://com.example.temptest/data/storage/el2/base/haps/EntryFile.jpg';
    let result: boolean = photoAccessHelper.SingleFileMovingPhotoUtil.isSingleFileMovingPhoto(uri);
    console.info(`isSingleFileMovingPhoto: ${result}`);
  } catch (err) {
    console.error(`isSingleFileMovingPhoto failed, error: ${err.code}, ${err.message}`);
  }
}
```

## unpackingSingleFileMovingPhoto

static unpackingSingleFileMovingPhoto(singleFileMovingPhotoUri: string, outImageParentFolder: string, outVideoParentFolder: string): string[]

Splits a single-file moving photo into an image and a video.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

**Parameters**

| Name   | Type   | Mandatory | Description                      |
| -------- | ------ | ---- | ------------------------- |
| singleFileMovingPhotoUri | string | Yes   | URI of the single-file moving photo. |
| outImageParentFolder | string | Yes   | Output parent directory of the image generated after splitting. |
| outVideoParentFolder | string | Yes   | Output parent directory of the video generated after splitting. |

**Return value**

| Type                                    | Description              |
| --------------------------------------- | ----------------- |
| string[] | Array of the image and video paths generated after splitting. |

**Error codes**

For details about the error codes, see [Media Library Error Codes](errorcode-medialibrary.md).

| ID | Error Message |
| -------- | ---------------------------------------- |
| 23800151 | The scenario parameter verification fails. Possible causes:<br>1. SingleFileMovingPhotoUri, outImageParentFolder, outVideoParentFolder are empty or can not open.<br>2. When saving generated files, a naming conflict occurs after more than 10 attempts.|
| 23800109 | Incorrect file format. |

**Example**

```ts
async function example() {
  try {
    let singleFileMovingPhotoUri: string = 'file://com.example.temptest/data/storage/el2/base/haps/EntryFile.jpg';
    let outImageParentFolder: string = 'file://com.example.temptest/data/storage/el2/base/haps/images'; // Output parent directory of the image generated after splitting.
    let outVideoParentFolder: string = 'file://com.example.temptest/data/storage/el2/base/haps/videos'; // Output parent directory of the video generated after splitting.
    let result: string[] = photoAccessHelper.SingleFileMovingPhotoUtil.unpackingSingleFileMovingPhoto(singleFileMovingPhotoUri, outImageParentFolder, outVideoParentFolder);
    console.info(`unpackingSingleFileMovingPhoto result: ${JSON.stringify(result)}`);
  } catch (err) {
    console.error(`unpackingSingleFileMovingPhoto failed, error: ${err.code}, ${err.message}`);
  }
}
```

## packingSingleFileMovingPhoto

static packingSingleFileMovingPhoto(imageUri: string, videoUri: string, outParentFolder: string): string

Merges an image and a video into a single-file moving photo.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

**Parameters**

| Name   | Type   | Mandatory | Description                      |
| -------- | ------ | ---- | ------------------------- |
| imageUri | string | Yes   | URI of the input image. |
| videoUri | string | Yes   | URI of the input video. |
| outParentFolder | string | Yes   | Parent directory of the output single-file moving photo. |

**Return value**

| Type                                    | Description              |
| --------------------------------------- | ----------------- |
| string | Path of the generated single-file moving photo. |

**Error codes**

For details about the error codes, see [Media Library Error Codes](errorcode-medialibrary.md).

| ID | Error Message |
| -------- | ---------------------------------------- |
| 23800151 | The scenario parameter verification fails. Possible causes:<br>1. ImageUri, videoUri and outParentFolder are empty or can not open.<br>2. The image and video formats do not satisfy jpeg/jpg/heic/heif+mp4.<br>3. When saving generated files, a naming conflict occurs after more than 10 attempts. |

**Example**

```ts
async function example() {
  try {
    let imageUri: string = 'file://com.example.temptest/data/storage/el2/base/haps/ImageFile.jpg';
    let videoUri: string = 'file://com.example.temptest/data/storage/el2/base/haps/VideoFile.mp4';
    let outParentFolder: string = 'file://com.example.temptest/data/storage/el2/base/haps/output';
    let result: string = photoAccessHelper.SingleFileMovingPhotoUtil.packingSingleFileMovingPhoto(imageUri, videoUri, outParentFolder);
    console.info(`packingSingleFileMovingPhoto result: ${result}`);
  } catch (err) {
    console.error(`packingSingleFileMovingPhoto failed, error: ${err.code}, ${err.message}`);
  }
}
```

## getVideoOffset

static getVideoOffset(singleFileMovingPhotoUri: string): number

Obtains the offset of the video in the single-file moving photo.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

**Parameters**

| Name   | Type   | Mandatory | Description                      |
| -------- | ------ | ---- | ------------------------- |
| singleFileMovingPhotoUri | string | Yes   | URI of the single-file moving photo. |

**Return value**

| Type                                    | Description              |
| --------------------------------------- | ----------------- |
| number | Offset of the video in the single-file moving photo, in bytes. |

**Error codes**

For details about the error codes, see [Media Library Error Codes](errorcode-medialibrary.md).

| ID | Error Message |
| -------- | ---------------------------------------- |
| 23800151 | The scenario parameter verification fails. Possible causes:<br>1. The singleFileMovingPhotoUri is empty or can not open.<br>2. The singleFileMovingPhotoUri is belonging to MediaLibrary. |
| 23800109 | Incorrect file format. |

**Example**

```ts
async function example() {
  try {
    let singleFileMovingPhotoUri: string = 'file://com.example.temptest/data/storage/el2/base/haps/EntryFile.jpg';
    let offset: number = photoAccessHelper.SingleFileMovingPhotoUtil.getVideoOffset(singleFileMovingPhotoUri);
    console.info(`getVideoOffset: ${offset}`);
  } catch (err) {
    console.error(`getVideoOffset failed, error: ${err.code}, ${err.message}`);
  }
}
```
