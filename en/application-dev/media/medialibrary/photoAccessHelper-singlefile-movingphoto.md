---
kits: ["Media Library Kit"]
description: "Describes how to identify, load, unpack, and pack single-file moving photos and obtain the video offset for transfer, backup, playback, and editing."
keywords: [single-file moving photos, Single File Moving Photo, packing moving photos, unpacking moving photos, isSingleFileMovingPhoto, loadSingleFileMovingPhoto, getVideoOffset, video offset, moving photo transfer]
doctype: guide
status: active
---

# Using Single-File Moving Photos
<!--Kit: Media Library Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @yixiaoff-->
<!--Designer: @liweilu1-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=6ce2d36b3098492133b63f4da789a5d2634f0737 translatedAt=2026-12-08T03:52:52.830Z nl=1 -->

Starting from API version 26.1.0, you can identify, load, unpack, and pack single-file moving photos and obtain the video offset.

A moving photo combines an image and a video to capture a short clip with sound. The media library stores the image and video as separate files linked by an asset URI. This is known as a two-file moving photo.

A single-file moving photo stores both the image and the video in one file. The video data follows the image data. If you know the length of the image data, which is also the starting offset of the video data, you can read the image and video separately from the file.

Compared with two-file moving photos, single-file moving photos offer the following benefits:

- **Single-file storage**: Transfer the image and video in one read or write operation without separating or mismatching them.
- **Easy transfer and sharing**: Use general-purpose file channels or network requests to upload, download, and forward the file without separately tracking the relationship between the image and video.
- **Unpacking and packing**: Unpack the image and video to process them separately, or pack them back into a single-file moving photo.
- **Playback**: Load the file as a [MovingPhoto](../../reference/apis-media-library-kit/arkts-apis-photoAccessHelper-MovingPhoto.md) object to play it or read its image and video content.

Single-file moving photos support JPEG (jpg/jpeg) or HEIF (heic/heif) images and MP4 videos.

## When to Use

- **Sharing and transferring moving photos**: Social and messaging apps can upload or forward a moving photo as a regular file, avoiding synchronization issues when transferring the image and video separately.
- **Backing up and migrating moving photos**: Export a moving photo as one file to the application sandbox or external storage for backup, migration, and restoration.
- **Playing moving photos**: Load a local single-file moving photo as a MovingPhoto object and play it with [MovingPhotoView](movingphotoview-guidelines.md).
- **Editing and recombining moving photos**: Unpack the file, edit the image or video separately (for example, by cropping, transcoding, or adding a watermark), and then pack them into a new single-file moving photo.
- **Parsing files directly**: Use the video offset to locate the start of the video data when reading that data directly.

## Available APIs

| Name | Description |
| ---- | ---- |
| [isSingleFileMovingPhoto](../../reference/apis-media-library-kit/arkts-apis-photoAccessHelper-SingleFileMovingPhotoUtil.md#issinglefilemovingphoto) | Checks whether the asset at the specified URI is a single-file moving photo. |
| [loadSingleFileMovingPhoto](../../reference/apis-media-library-kit/arkts-apis-photoAccessHelper-MediaAssetManager.md#loadsinglefilemovingphoto) | Loads a single-file moving photo as a MovingPhoto object. |
| [unpackingSingleFileMovingPhoto](../../reference/apis-media-library-kit/arkts-apis-photoAccessHelper-SingleFileMovingPhotoUtil.md#unpackingsinglefilemovingphoto) | Unpacks a single-file moving photo into an image and a video. |
| [packingSingleFileMovingPhoto](../../reference/apis-media-library-kit/arkts-apis-photoAccessHelper-SingleFileMovingPhotoUtil.md#packingsinglefilemovingphoto) | Packs an image and a video into a single-file moving photo. |
| [getVideoOffset](../../reference/apis-media-library-kit/arkts-apis-photoAccessHelper-SingleFileMovingPhotoUtil.md#getvideooffset) | Obtains the video offset in a single-file moving photo. |

## How to Develop

For files whose origin is unknown, such as downloads or files received from another app, call `isSingleFileMovingPhoto` before loading, unpacking, or getting the video offset. If it returns `false`, treat the file as a regular image. Do not call the three APIs for these operations. Otherwise, they may return error 23800109 (Incorrect file format) or another error.

The following table lists the prerequisites for each operation:

| Operation | Prerequisite |
| ---- | -------- |
| Identify a single-file moving photo | None |
| Load a single-file moving photo | Identify the file as a single-file moving photo. |
| Unpack a single-file moving photo | Identify the file as a single-file moving photo. |
| Pack a single-file moving photo | None. The inputs are separate image and video files. |
| Obtain the video offset | Identify the file as a single-file moving photo. |

The examples below for loading, unpacking, and obtaining the video offset call `isSingleFileMovingPhoto` at the start of each function.

### Identifying a Single-File Moving Photo

For a file whose origin is unknown, such as a download or a file received from another app, call `isSingleFileMovingPhoto` to check whether the asset at the specified URI is a single-file moving photo before deciding how to process it. Perform this check before loading or unpacking the file or obtaining the video offset.

``` TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';

function checkSingleFileMovingPhoto(uri: string): boolean {
  try {
    let isSingleFileMovingPhoto: boolean =
      photoAccessHelper.SingleFileMovingPhotoUtil.isSingleFileMovingPhoto(uri);
    console.info(`isSingleFileMovingPhoto: ${isSingleFileMovingPhoto}`);
    return isSingleFileMovingPhoto;
  } catch (err) {
    console.error(`Failed to judge single file moving photo. Code: ${err.code}, message: ${err.message}`);
    return false;
  }
}
```

### Loading a Single-File Moving Photo

Call `isSingleFileMovingPhoto` first to confirm that the URI identifies a single-file moving photo. If it returns `true`, call `loadSingleFileMovingPhoto` to load the file as a MovingPhoto object.

Use the MovingPhoto object for playback or call `MovingPhoto.requestContent` to read its image and video content. For details, see [Reading Moving Photo Assets](photoAccessHelper-movingphoto.md#reading-moving-photo-assets) and [Playing Moving Photos with MovingPhotoView](movingphotoview-guidelines.md).

``` TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';

function loadSingleFileMovingPhoto(uri: string): photoAccessHelper.MovingPhoto | undefined {
  try {
    // Check whether the URI identifies a single-file moving photo before loading it.
    if (!photoAccessHelper.SingleFileMovingPhotoUtil.isSingleFileMovingPhoto(uri)) {
      console.error('The uri is not a single file moving photo, skip loading.');
      return undefined;
    }
    let movingPhoto: photoAccessHelper.MovingPhoto =
      photoAccessHelper.MediaAssetManager.loadSingleFileMovingPhoto(uri);
    console.info(`Succeeded in loading single file moving photo, uri: ${movingPhoto.getUri()}`);
    return movingPhoto;
  } catch (err) {
    console.error(`Failed to load single file moving photo. Code: ${err.code}, message: ${err.message}`);
    return undefined;
  }
}
```

### Unpacking a Single-File Moving Photo

Call `isSingleFileMovingPhoto` first. If it returns `true`, call `unpackingSingleFileMovingPhoto` to split the file into an image and a video. The API returns an array containing their paths, so you can process either file separately.

``` TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';
import { common } from '@kit.AbilityKit';
import { fileUri } from '@kit.CoreFileKit';

function unpackingSingleFileMovingPhoto(context: common.UIAbilityContext, uri: string): string[] {
  try {
    // Check whether the URI identifies a single-file moving photo before unpacking it.
    if (!photoAccessHelper.SingleFileMovingPhotoUtil.isSingleFileMovingPhoto(uri)) {
      console.error('The uri is not a single file moving photo, skip unpacking.');
      return [];
    }
    // Create the output directory in advance and ensure it is writable.
    let imageFolder: string = fileUri.getUriFromPath(context.filesDir + '/unpack/images');
    let videoFolder: string = fileUri.getUriFromPath(context.filesDir + '/unpack/videos');
    let result: string[] =
      photoAccessHelper.SingleFileMovingPhotoUtil.unpackingSingleFileMovingPhoto(uri, imageFolder, videoFolder);
    console.info(`Succeeded in unpacking single file moving photo: ${JSON.stringify(result)}`);
    return result;
  } catch (err) {
    console.error(`Failed to unpack single file moving photo. Code: ${err.code}, message: ${err.message}`);
    return [];
  }
}
```

### Packing a Single-File Moving Photo

Call `packingSingleFileMovingPhoto` to pack an image and a video into a single-file moving photo. The API returns the generated file's path. Use this operation to repack edited content or create a file for sharing. The inputs are separate image and video files, so no `isSingleFileMovingPhoto` check is required.

``` TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';
import { common } from '@kit.AbilityKit';
import { fileUri } from '@kit.CoreFileKit';

function packingSingleFileMovingPhoto(context: common.UIAbilityContext, imageUri: string, videoUri: string): string {
  try {
    // Create the output directory in advance and ensure it is writable.
    let outParentFolder: string = fileUri.getUriFromPath(context.filesDir + '/pack');
    let result: string =
      photoAccessHelper.SingleFileMovingPhotoUtil.packingSingleFileMovingPhoto(imageUri, videoUri, outParentFolder);
    console.info(`Succeeded in packing single file moving photo, path: ${result}`);
    return result;
  } catch (err) {
    console.error(`Failed to pack single file moving photo. Code: ${err.code}, message: ${err.message}`);
    return '';
  }
}
```

### Obtaining the Video Offset

Call `isSingleFileMovingPhoto` first. If it returns `true`, call `getVideoOffset` to obtain the video's offset in bytes. If your app parses the file directly, it can start reading the video at that offset.

``` TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';
import { fileIo as fs, fileUri } from '@kit.CoreFileKit';

function readVideoData(uri: string): ArrayBuffer | undefined {
  try {
    // Check whether the URI identifies a single-file moving photo before reading video data.
    if (!photoAccessHelper.SingleFileMovingPhotoUtil.isSingleFileMovingPhoto(uri)) {
      console.error('The uri is not a single file moving photo, skip reading video data.');
      return undefined;
    }
    let offset: number = photoAccessHelper.SingleFileMovingPhotoUtil.getVideoOffset(uri);
    let path: string = fileUri.getPathFromUri(uri);
    let file: fs.File = fs.openSync(path, fs.OpenMode.READ_ONLY);
    let fileSize: number = fs.statSync(file.fd).size;
    let videoData: ArrayBuffer = new ArrayBuffer(fileSize - offset);
    fs.readSync(file.fd, videoData, { offset: offset });
    fs.closeSync(file);
    console.info(`Succeeded in reading video data, offset: ${offset}, size: ${videoData.byteLength}`);
    return videoData;
  } catch (err) {
    console.error(`Failed to read video data. Code: ${err.code}, message: ${err.message}`);
    return undefined;
  }
}
```
