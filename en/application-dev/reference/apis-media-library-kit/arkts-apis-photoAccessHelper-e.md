# Enums
<!--Kit: Media Library Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @zhaochang14-->
<!--Designer: @liweilu1-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=3b5da3183d9f75f570e68d7edfb88dbee5123f0a translatedAt=2026-11-26T12:34:16.508Z pushedAt=2026-11-27T10:40:49.610Z nl=1 -->

> **NOTE**
>
> The initial APIs of this module are supported since API version 10. Newly added APIs will be marked with a superscript to indicate their earliest API version.

## Modules to Import

```ts
import { photoAccessHelper } from '@kit.MediaLibraryKit';
```

## PhotoType

Enumerates the media file types.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name |  Value|  Description|
| ----- |  ---- |  ---- |
| IMAGE |  1 |  Image.|
| VIDEO |  2 |  Video.|

## PhotoSubtype<sup>12+</sup>

Enumerates the [PhotoAsset](arkts-apis-photoAccessHelper-PhotoAsset.md) types.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name |  Value|  Description|
| ----- |  ---- |  ---- |
| DEFAULT |  0 |  Default photo.|
| MOVING_PHOTO |  3 |  Moving photo.|
| BURST |  4 |  Burst photo.|

## DynamicRangeType<sup>12+</sup>

Enumerates the dynamic range types of media assets.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name |  Value|  Description|
| ----- |  ---- |  ---- |
| SDR |  0 |  Standard dynamic range (SDR).|
| HDR |  1 |  High dynamic range (HDR). |

## AlbumType

Enumerates the album types, for example, user albums, system albums, or albums created by an application.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name| Value   | Description     |
| --------| ---- | ------------|
| USER                | 0    | User album.  |
| SYSTEM              | 1024 | System album.|
| SOURCE<sup>23+</sup>| 2048 | Album created by an application.|

## AlbumSubtype

Enumerate the album subtypes.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name    | Value         | Description  |
| ----- | ---------- | --- |
| USER\_GENERIC   | 1          | User album.|
| FAVORITE        | 1025       | Favorites.|
| VIDEO  | 1026       | Video album.|
| IMAGE<sup>12+</sup>               | 1031       | Photo album.|
| SOURCE\_GENERIC<sup>23+</sup>     | 2049       | Source album.|
| SOURCE_GENERIC_FROM_FILE_MANAGER     | 2050       | Source album from the file manager.<br>**Model restriction**: This API can be used only in the stage model.<br>**Since**: 26.0.0|
| ANY    | 2147483647 | Any album.|

## PositionType<sup>16+</sup>

Enumerates the file locations.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name |  Value|  Description|
| ----- |  ---- |  ---- |
| LOCAL |  1  |  Stored only on a local device.|
| CLOUD |  2  |  Stored only on the cloud.|
| LOCAL_AND_CLOUD |  3  |  Stored both on a local device and cloud.|

## PhotoKeys

Enumerates the keys available for image or video files.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name         | Value             | Description                                                      |
| ------------- | ------------------- | ---------------------------------------------------------- |
| URI           | 'uri'                 | URI of the file.<br>**Note**:<br>Only the [DataSharePredicates.equalTo](../apis-arkdata/js-apis-data-dataSharePredicates.md#equalto) predicate can be used for this field during photo query.<br>**Atomic service API**: This API can be used in atomic services since API version 20.           |
| PHOTO_TYPE    | 'media_type'           | Type of the file.<br>**Atomic service API**: This API can be used in atomic services since API version 20. |
| DISPLAY_NAME  | 'display_name'        | File name displayed. The file name must meet the following requirements:<br>- A valid file name must include a base name and a supported image or video extension.<br>- The file name length ranges from 1 to 255.<br>- The base name must not contain any invalid characters, which are:.. \ / : * ? " ' ` < > \| { } [ ].<br>**Atomic service API**: This API can be used in atomic services since API version 20.     |
| SIZE          | 'size'                | File size, in bytes. The size of a moving photo includes the total size of the image and video.<br>**Atomic service API**: This API can be used in atomic services since API version 20.   |
| DATE_ADDED    | 'date_added'          | Unix timestamp when the file was added, in seconds.<br>**Atomic service API**: This API can be used in atomic services since API version 20.        |
| DATE_MODIFIED | 'date_modified'       | Unix timestamp when the file content (not the file name) was last modified, in seconds. This value is updated when the file content is modified, but not when the file name is modified.<br>**Atomic service API**: This API can be used in atomic services since API version 20.|
| DURATION      | 'duration'            | Duration, in milliseconds. In versions earlier than API version 23, the value of **duration** is **0** for moving photos. In API version 23 and later versions, the value of **duration** is the duration of the video clip attached to moving photos. If an exception occurs, **-1** is returned.<br>**Atomic service API**: This API can be used in atomic services since API version 20.           |
| WIDTH         | 'width'               | Image width, in pixels.<br>**Atomic service API**: This API can be used in atomic services since API version 20.                                   |
| HEIGHT        | 'height'              | Image height, in pixels.<br>**Atomic service API**: This API can be used in atomic services since API version 20.              |
| DATE_TAKEN    | 'date_taken'          | Unix timestamp when the photo was taken, in seconds.<br>**Atomic service API**: This API can be used in atomic services since API version 20.          |
| ORIENTATION   | 'orientation'         | Orientation of the file, in degrees.<br>**Atomic service API**: This API can be used in atomic services since API version 20.|
| FAVORITE      | 'is_favorite'            | Whether the file is marked as favorites.<br>**Atomic service API**: This API can be used in atomic services since API version 20.                |
| TITLE         | 'title'               | Title of the file.<br>**Atomic service API**: This API can be used in atomic services since API version 20.                |
| DATE_ADDED_MS<sup>12+</sup>  | 'date_added_ms'          | Unix timestamp when the file was created, in milliseconds.<br>**Note**:<br>The photos queried cannot be sorted based on this field.<br>**Atomic service API**: This API can be used in atomic services since API version 20.     |
| DATE_MODIFIED_MS<sup>12+</sup>  | 'date_modified_ms'    | Unix timestamp when the file was modified, in milliseconds. This value is updated when the file content is modified, but not when the file name is modified.<br>**Note**:<br>The photos queried cannot be sorted based on this field.<br>**Atomic service API**: This API can be used in atomic services since API version 20.          |
| PHOTO_SUBTYPE<sup>12+</sup>   | 'subtype'               | Subtype of the media file.<br>**Atomic service API**: This API can be used in atomic services since API version 20.    |
| DYNAMIC_RANGE_TYPE<sup>12+</sup>   | 'dynamic_range_type'               | Dynamic range type of the media asset.<br>**Atomic service API**: This API can be used in atomic services since API version 20.          |
| COVER_POSITION<sup>12+</sup>   | 'cover_position'               | Position of the moving photo cover, which is the video timestamp (in μs) corresponding to the cover frame.<br>**Atomic service API**: This API can be used in atomic services since API version 20.       |
| BURST_KEY<sup>12+</sup>   | 'burst_key'               | Unique ID of a group of burst photos.<br>**Atomic service API**: This API can be used in atomic services since API version 20.|
| LCD_SIZE<sup>12+</sup>  | 'lcd_size'  | Width and height of an LCD image, in the format of a **width:height** string.<br>**Atomic service API**: This API can be used in atomic services since API version 20.|
| THM_SIZE<sup>12+</sup>  | 'thm_size'  | Width and height of a thumbnail image, in the format of a **width:height** string.<br>**Atomic service API**: This API can be used in atomic services since API version 20.      |
| DETAIL_TIME<sup>13+</sup>  | 'detail_time'  | Detailed time. The value is a string of time when the image or video was taken in the time zone and does not change with the time zone.<br>**Atomic service API**: This API can be used in atomic services since API version 20.      |
| DATE_TAKEN_MS<sup>13+</sup>  | 'date_taken_ms'  | Unix timestamp when the image was captured, in milliseconds.<br>**Atomic service API**: This API can be used in atomic services since API version 20.  |
| POSITION<sup>16+</sup>  | 'position'            | File location type.<br>**Atomic service API**: This API can be used in atomic services since API version 20.       |
| MEDIA_SUFFIX<sup>18+</sup>  | 'media_suffix'            | File name extension.                              |
| OWNER_ALBUM_ID<sup>22+</sup>  | 'owner_album_id' | ID of the album to which the photo belongs.|
| ASPECT_RATIO<sup>22+</sup>  | 'aspect_ratio'            | Aspect ratio of the image or video.<br> **Model restriction**: This API can be used only in the stage model.|
| CHANGE_TIME<sup>23+</sup>  | 'change_time' | Time when the photo is changed, in seconds.|
| LOCAL_ASSET_SIZE | 'local_asset_size' | Actual size of the local file, in bytes.<br>- This property indicates only the size of the local file. The default value **0** indicates a cloud file or an unidentified local file.<br>- This property changes when the local file is a dynamic photo and the mode changes. For example, when a dynamic photo in Gallery is in the disabled state, this property indicates only the size of the cover frame.<br>**Since**: 26.0.0<br> **Model restriction**: This API can be used only in the stage model.|

## AlbumKeys

Enumerates the album keys.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name         | Value             | Description                                                      |
| ------------- | ------------------- | ---------------------------------------------------------- |
| URI           | 'uri'                 | URI of the album.                                                  |
| ALBUM_NAME    | 'album_name'          | Name of the album.                                                  |
| ALBUM_LPATH<sup>23+</sup>          | 'lpath'                 | Virtual path of the album.<br>Albums and their virtual path values:<br>- Camera application album: '/DCIM/Camera'<br>- Screenshot application album: '/Pictures/Screenshots'<br>- Screen recording application album: '/Pictures/Screenrecords'<br>- User-created album: '/Pictures/Users/{Custom album name}'                    |
| CHANGE_TIME<sup>23+</sup>          | 'change_time'                 | Timestamp when the album content is changed, in seconds.|

## ResourceType<sup>11+</sup>

Enumerates the types of the resources to write.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name |  Value|  Description|
| ----- |  ---- |  ---- |
| IMAGE_RESOURCE |  1 |  Image resource.|
| VIDEO_RESOURCE |  2 |  Video resource.|

## ImageFileType<sup>13+</sup>

Enumerates the types of image files to save.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name |  Value|  Description|
| ----- |  ---- |  ---- |
| JPEG  |  1 |  JPEG.|
| HEIF  |  2 |  HEIF.|

## NotifyType

Enumerates the notification event types.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name                     | Value  | Description                            |
| ------------------------- | ---- | -------------------------------- |
| NOTIFY_ADD                | 0    | A file asset or album is added.    |
| NOTIFY_UPDATE             | 1    | A file asset or album is updated.    |
| NOTIFY_REMOVE             | 2    | A file asset or album is removed.    |
| NOTIFY_ALBUM_ADD_ASSET    | 3    | A file asset is added to the album.|
| NOTIFY_ALBUM_REMOVE_ASSET | 4    | A file asset is removed from the album.|

## DefaultChangeUri

Enumerates the **DefaultChangeUri** subtypes.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name             | Value                     | Description                                                        |
| ----------------- | ----------------------- | ------------------------------------------------------------ |
| DEFAULT_PHOTO_URI | 'file://media/Photo'      | Default URI of a photo asset. To receive change notifications of all photo assets, you need to set **forSubUri** to **true**. If **forSubUri** is set to **false** or not set, change notifications will not be received.|
| DEFAULT_ALBUM_URI | 'file://media/PhotoAlbum' | Default URI of an album. To receive change notifications of all albums, you need to set **forSubUri** to **true**. If **forSubUri** is set to **false** or not set, change notifications will not be received.|

## PhotoViewMIMETypes

Enumerates the media file types.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name                                   |  Value| Description      |
|---------------------------------------|  ---- |----------|
| IMAGE_TYPE                            |  'image/*' | Image.<br>**Atomic service API**: This API can be used in atomic services since API version 11.   |
| VIDEO_TYPE                            |  'video/*' | Video.<br>**Atomic service API**: This API can be used in atomic services since API version 11.   |
| IMAGE_VIDEO_TYPE                      |  '\*/*' | Image and video.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| MOVING_PHOTO_IMAGE_TYPE<sup>12+</sup> |  'image/movingPhoto' | Moving photo.<br>**Atomic service API**: This API can be used in atomic services since API version 12. |

## RecommendationType<sup>11+</sup>

Enumerates the types of recommended images.

> **NOTE**
>
> - In code scanning applications, recommend images of QR code or barcode type.
> - In identity authentication applications, recommend ID or passport-type images.
> - In the user avatar setting scenario, recommend portrait-type images.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name |  Value|  Description|
| ----- |  ---- | ---- |
| QR_OR_BAR_CODE  |  1 | QR code or barcode. After the setting, the system gives priority to recommending images of QR code or barcode type for the user to select.<br>**Atomic service API:** Since API version 11, this API can be used in atomic services. |
| QR_CODE |  2 | QR code. After the setting, the system gives priority to recommending QR code-type images for the user to select.<br>**Atomic service API:** Since API version 11, this API can be used in atomic services. |
| BAR_CODE |  3 | Barcode. After the setting, the system gives priority to recommending barcode-type images for the user to select.<br>**Atomic service API:** Since API version 11, this API can be used in atomic services. |
| ID_CARD |  4 | ID card. After the setting, the system gives priority to recommending ID-type images for the user to select.<br>**Atomic service API:** Since API version 11, this API can be used in atomic services. |
| PROFILE_PICTURE |  5 | Avatar. After the setting, the system gives priority to recommending avatar-type images for the user to select.<br>**Atomic service API:** Since API version 11, this API can be used in atomic services. |
| PASSPORT<sup>12+</sup> |  6 | Passport. After the setting, the system gives priority to recommending passport-type images for the user to select.<br>**Atomic service API:** Since API version 12, this API can be used in atomic services. |
| BANK_CARD<sup>12+</sup> |  7 | Bank card. After the setting, the system gives priority to recommending bank card-type images for the user to select.<br>**Atomic service API:** Since API version 12, this API can be used in atomic services. |
| DRIVER_LICENSE<sup>12+</sup> |  8 | Driver's license. After the setting, the system gives priority to recommending driver's license-type images for the user to select.<br>**Atomic service API:** Since API version 12, this API can be used in atomic services. |
| DRIVING_LICENSE<sup>12+</sup> |  9 | Vehicle license. After the setting, the system gives priority to recommending vehicle license-type images for the user to select.<br>**Atomic service API:** Since API version 12, this API can be used in atomic services. |
| FEATURED_SINGLE_PORTRAIT<sup>12+</sup> |  10 | Featured portrait. After the setting, the system gives priority to recommending portrait-type images for the user to select.<br>**Atomic service API:** Since API version 12, this API can be used in atomic services. |

**Example**

```ts
import { photoAccessHelper } from '@kit.MediaLibraryKit';
import { BusinessError } from '@kit.BasicServicesKit';

async function example() {
  try {
    let recommendOptions: photoAccessHelper.RecommendationOptions = {
      recommendationType: photoAccessHelper.RecommendationType.ID_CARD
    };
    let options: photoAccessHelper.PhotoSelectOptions = {
      MIMEType: photoAccessHelper.PhotoViewMIMETypes.IMAGE_TYPE,
      maxSelectNumber: 1,
      recommendationOptions: recommendOptions
    };
    let photoPicker = new photoAccessHelper.PhotoViewPicker();
    photoPicker.select(options).then((photoSelectResult: photoAccessHelper.PhotoSelectResult) => {
      console.info('PhotoViewPicker.select successfully, photoSelectResult uri: ' + JSON.stringify(photoSelectResult));
    }).catch((err: BusinessError) => {
      console.error(`PhotoViewPicker.select failed with err: ${err.code}, ${err.message}`);
    });
  } catch (error) {
    let err: BusinessError = error as BusinessError;
    console.error(`PhotoViewPicker failed with err: ${err.code}, ${err.message}`);
  }
}
```

## SingleSelectionMode<sup>18+</sup>

Enumerates the single selection mode types.

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name                                   |  Value| Description      |
|---------------------------------------|  ---- |----------|
| BROWSER_MODE                          |  0 | Mode for previewing large images.   |
| SELECT_MODE                           |  1 | Mode for direct selection.   |
| BROWSER_AND_SELECT_MODE               |  2 | Compatibility mode. Tapping the bottom-right area enables direct selection, whereas tapping elsewhere switches to large image preview mode.|

## FilterOperator<sup>19+</sup>

Enumerates the operators that can be used for filtering.

**Atomic service API**: This API can be used in atomic services since API version 19.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name |  Value|  Description|
| ----- |  ---- |  ---- |
| EQUAL_TO |  0 |  Equal to.|
| NOT_EQUAL_TO |  1 |  Not equal to.|
| MORE_THAN |  2 |  Greater than.|
| LESS_THAN |  3 |  Less than.|
| MORE_THAN_OR_EQUAL_TO |  4 |  Greater than or equal to.|
| LESS_THAN_OR_EQUAL_TO |  5 |  Less than or equal to.|
| BETWEEN |  6 |  Within the specified range.|

## DeliveryMode<sup>11+</sup>

Enumerates the asset delivery modes.

These modes are used for segmented photo or video delivery. If the device does not support segmentation, the three delivery modes below work the same way and just return the requested image or video directly. The request result is returned through the [onDataPrepared](./arkts-apis-photoAccessHelper-MediaAssetDataHandler.md#ondataprepared11) callback.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name |  Value|  Description|
| ----- |  ---- |  ---- |
| FAST_MODE |  0 |  Fast mode, which returns the currently available resources first.<br>For segmented photo or video delivery, if a high-quality version is available, it quickly returns the callback for that high-quality version. If only a low-quality version is available, it returns the callback for the low-quality version right away.|
| HIGH_QUALITY_MODE |  1 |  High-quality mode, which ensures that high-quality resources are returned.<br>For segmented photo or video delivery, if a high-quality version is available, it quickly returns the callback for that high-quality version. If only a low-quality version is available, it starts a task to generate a high-quality version and returns the callback for the high-quality version once that version is ready.|
| BALANCE_MODE |  2 |  Balance mode, which returns resources while balancing performance and quality.<br>- For segmented photo delivery, if a high-quality version is available, it quickly returns the callback for that high-quality version. If only a low-quality version is available, it returns the callback for the low-quality version, starts a task to generate a high-quality version, and returns the callback for the high-quality version once that version is ready.<br>- For segmented video delivery, if a high-quality version is available, it quickly returns the callback for that high-quality version. If only a low-quality version is available, it returns the callback for the low-quality version right away.|

## CompatibleMode<sup>15+</sup>

Enumerates the compatible modes.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name |  Value|  Description|
| ----- | ---- | ---- |
| ORIGINAL_FORMAT_MODE |  0 |  Maintains the original video format. |
| COMPATIBLE_FORMAT_MODE    |  1 |  Converts the HDR content to SDR format.   |

## CompleteButtonText<sup>14+</sup>

Enumerates the text displayed on the complete button.

**Atomic service API**: This API can be used in atomic services since API version 14.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name |  Value|  Description|
| ----- | ---- | ---- |
| TEXT_DONE<sup>14+</sup> |  0 |  Displays "Complete". This text is displayed by default when not filled. |
| TEXT_SEND<sup>14+</sup>    |  1 |  Displays "Send". |
| TEXT_ADD<sup>14+</sup> |  2 |  Displays "Add".  |

## NotifyChangeType<sup>20+</sup>

Enumerates the types of changes that trigger the media asset or album change events.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name                     | Value  | Description                            |
| ------------------------- | ---- | -------------------------------- |
| NOTIFY_CHANGE_ADD         | 0    | Notification for the creation of a media asset (image/video) or album.    |
| NOTIFY_CHANGE_UPDATE      | 1    | Notification for the update of a media asset (image/video) or album.    |
| NOTIFY_CHANGE_REMOVE      | 2    | Notification for the removal of a media asset (image/video) or album.    |

## PhotoSource<sup>20+</sup>

Enumerates the sources of the image or video data.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name               | Value  | Description                                                                                                                |
|-------------------|-----|--------------------------------------------------------------------------------------------------------------------|
| ALL | 0   | Images and videos from all sources.<br>**Atomic service API**: This API can be used in atomic services since API version 20.|
| CAMERA | 1   | Image or video taken by the camera.<br>**Atomic service API**: This API can be used in atomic services since API version 20.|
| SCREENSHOT | 2   | Screenshot or screen capture video.<br>**Atomic service API**: This API can be used in atomic services since API version 20.|

## MovingPhotoBadgeStateType<sup>22+</sup>

Enumerates the states of moving photo badges.

**Atomic service API**: This API can be used in atomic services since API version 22.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name               | Value  | Description            |
|------------------- |--------|----------------------|
| NOT_MOVING_PHOTO   | 0      | The media file is not a moving photo.|
| MOVING_PHOTO_ENABLED | 1    | The moving photo effect is enabled.|
| MOVING_PHOTO_DISABLED | 2   | The moving photo effect is disabled.|

## SceneType<sup>23+</sup>

Enumerates the scene types of the moving photo playback.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 23.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name               | Value  | Description            |
|------------------- |--------|----------------------|
| GRID_TO_PHOTO_BROWSER   | 0      | Tap the grid icon to browse the large image.|
| PHOTO_BROWSER_SWIPE | 1    | Swipe left or right in the large image scene.|

## PlayMode<sup>23+</sup>

Enumerates whether to support automatic playback of the moving photo.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 23.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name               | Value  | Description            |
|------------------- |--------|----------------------|
| DEFAULT   | 0      | The automatic playback of the moving photo is not supported.|
| AUTO_PLAY | 1    | The automatic playback of the moving photo is supported.|

## VideoMode<sup>22+</sup>

Enumerates the log mode types of a video file.

After a video is imported to the database, the system asynchronously determines whether the video is in log mode. Before the operation is complete, the value is **DEFAULT**. After the operation is complete, the value of a video in log mode is updated to **LOG_VIDEO**. Because the value may change, you are not advised to use **VideoMode** as a search criterion.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name |  Value|  Description|
| ----- |  ---- |  ---- |
| DEFAULT |  0 | Non-log video or video for which the log mode has not been determined.|
| LOG_VIDEO |  1 | Log video.|

## OperationType<sup>22+</sup>

Enumerates the predicates.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 22.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name                   | Value| Description                         |
| -----------------------|---- | -------------------------------- |
| EQUAL_TO    | 1  | Checks for equality, using the first element of the **value** array to match the predicate. If the array is longer, only the first element is considered.|
| NOT_EQUAL_TO    | 2   | Checks for inequality, using the first element of the **value** array to match the predicate. If the array is longer, only the first element is considered.|
| GREATER_THAN    | 3   | Checks whether the value is greater than the predicate, using the first element of the **value** array to match the predicate. If the array is longer, only the first element is considered.|
| LESS_THAN    | 4   | Checks whether the value is less than the predicate, using the first element of the **value** array to match the predicate. If the array is longer, only the first element is considered.|
| GREATER_THAN_OR_EQUAL_TO    | 5   | Checks whether the value is greater than or equal to the predicate, using the first element of the **value** array to match the predicate. If the array is longer, only the first element is considered.|
| LESS_THAN_OR_EQUAL_TO    | 6   | Checks whether the value is less than or equal to the predicate, using the first element of the **value** array to match the predicate. If the array is longer, only the first element is considered.|
| AND    | 7   | Logical 'AND', similar to 'and' in database queries. No **field** or **value** is needed.|
| OR    | 8  | Logical 'OR', similar to 'or' in database queries. No **field** or **value** is needed.|
| IN    | 9   | Matches fields within the specified range. The value length cannot exceed 10. If the length is exceeded, only the first 10 elements are used to perform matching. |
| NOT_IN    | 10   | Matches fields not within the specified range. The value length cannot exceed 10. If the length is exceeded, only the first 10 elements are used to perform matching. |
| BEGIN_WRAP    | 11   | Adds a left parenthesis to the predicate, similar to "(" in database queries. It must be used with a right parenthesis. No **field** or **value** is needed.|
| END_WRAP    | 12   | Adds a right parenthesis to the predicate, similar to ")" in database queries. It must be used with a left parenthesis. No **field** or **value** is needed.|
| BETWEEN    | 13   | Matches fields within a specified range,<br>including both endpoints (closed interval). It uses the first two elements of the **value** array, where the first element is the lower boundary and the second is the upper boundary. For example, in the array [1, 2, 3, 4], the first two elements are used, with 1 as the lower boundary and 2 as the upper boundary.|
| NOT_BETWEEN    | 14   | Matches fields outside a specified range,<br>excluding both endpoints (open interval). It uses the first two elements of the **value** array, where the first element is the lower boundary and the second is the upper boundary. For example, in the array [1, 2, 3, 4], the first two elements are used, with 1 as the lower boundary and 2 as the upper boundary.|

## GridLevel<sup>23+</sup>
    
Enumerates the levels of the number of grid columns after the picker is pulled up.

> **NOTE**
>
> - In applications on large-screen devices, use the compact level to display more images.
> - In applications on small-screen devices, use the loose level to facilitate the select operation.
> - Dynamically adjust the display effect of the image picker according to the application UI layout.

**Atomic service API**: This API can be used in atomic services since API version 23.
    
**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core
    
| Name |  Value|  Description|
| ----- |  ---- |  ---- |
| SPACIOUS |  0 |  Spacious grid level. This level is the number of standard grid columns minus 1.|
| STANDARD |  1 |  Standard grid level. The number of grid columns corresponding to different device sizes varies. When the number of standard grid columns is not configured, the system uses the default number of columns. The default number of columns is automatically determined by the system according to the device size, and applies to scenarios where the developer does not actively set the number of grid columns. |
| COMPACT |  2 |  Compact grid level. This level is the number of standard grid columns plus 1.|

## GridPinchModeType<sup>23+</sup>
    
Enumerates the grid pinch mode types.

**Atomic service API**: This API can be used in atomic services since API version 23.
    
**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

> **NOTE**
>
> - In the image picker, users can adjust the grid display density with a two-finger pinch gesture.
> - After pinching in, the grid displays more images, facilitating quick browsing and selection.
> - After pinching out, the grid displays fewer but larger images, facilitating precise viewing.
    
| Name |  Value|  Description|
| ----- |  ---- |  ---- |
| FULL_FUNCTION_GRID | 0 | Users are allowed to pinch the grid, and then select it or click it to operate the large image.|

## AvailabilityStatus

Enumerates the availability status of the media library.

**Since**: 26.0.0

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name |  Value|  Description|
| ----- |  ---- |  ---- |
| AVAILABLE |  'available' |  The media library is available.|
| UNAVAILABLE |  'unavailable' |  The media library is unavailable.|

## MediaAssetPermissionState

Enumerates the permission states for reading media library assets.

**Since**: 26.0.0

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name |  Value|  Description|
| ----- |  ---- |  ---- |
| URI_FORMAT_ERROR | 0 | The URI format is incorrect or the URI is not a media library URI.|
| FILE_NOT_EXIST | 1 | The asset does not exist. The asset may be hidden, moved to the recycle bin, or permanently deleted.|
| READ_PERMISSION | 2 | The application has the read permission when obtaining the asset.|
| NO_READ_PERMISSION | 3 | The application does not have the read permission when obtaining the asset.|

## PreferredCompatibleMode

Enumerates the transcoding modes based on the configured asset compatibility.

**Since**: 26.0.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 26.0.0.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name |  Value|  Description|
| ----- |  ---- |  ---- |
| DEFAULT |  0 |  Automatically determines whether to perform transcoding according to the system's asset compatibility configuration. If the current device does not support the original format of the asset, the asset is automatically transcoded into a compatible format. This mode is used by default when not filled. |
| CURRENT |  1 |  No transcoding is performed. Assets are returned in their original format.|
| COMPATIBLE |  2 |  All assets are transcoded into the most widely compatible format (such as JPEG).|
 
## PickerColorMode
 
Enumerates the color modes of Picker.
 
**Since:** 26.0.1
 
**Model restriction**: This API can be used only in the stage model.
 
**Atomic service API**: This API can be used in atomic services since API version 26.0.1.
 
**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core
 
| Name                | Value   | Description    |
|-------------------|-----|-------|
| AUTO | 0   | The color follows the system. This mode is used by default when not filled. |
| LIGHT | 1   | Light mode. |
| DARK | 2   | Dark mode. |