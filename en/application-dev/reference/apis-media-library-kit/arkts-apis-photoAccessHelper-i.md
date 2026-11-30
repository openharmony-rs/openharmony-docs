# Interfaces (Others)
<!--Kit: Media Library Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @yixiaoff-->
<!--Designer: @liweilu1-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=c99151be90c09adad63ed1d0a3cd1e1d934d8439 translatedAt=2026-11-26T12:35:21.790Z pushedAt=2026-11-27T10:40:51.559Z nl=1 -->

> **NOTE**
>
> The initial APIs of this module are supported since API version 10. Newly added APIs will be marked with a superscript to indicate their earliest API version.

## Modules to Import

```ts
import { photoAccessHelper } from '@kit.MediaLibraryKit';
```

## MediaChangeRequest<sup>11+</sup>

Media change request, which is the parent class of the asset change request and album change request.

> **NOTE**
>
> **MediaChangeRequest** takes effect only after [applyChanges](arkts-apis-photoAccessHelper-PhotoAccessHelper.md#applychanges11) is called.

### Attributes

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 23.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name          | Type   | Read-Only  | Optional | Description  |
| ------------ | ------ | ---- | ---- | ------- |
| comment<sup>23+</sup>    | string | Yes   | No  | Used to verify the **MediaChangeRequest** type.<br>If a class (such as [MediaAssetChangeRequest](arkts-apis-photoAccessHelper-MediaAssetChangeRequest.md) or [MediaAlbumChangeRequest](arkts-apis-photoAccessHelper-MediaAlbumChangeRequest.md)) object can be accessed, it is an implementation class of **MediaChangeRequest**.|

## CreateOptions

Defines the options for creating an image or video asset.

The title must meet the following requirements:

- It must not contain a file name extension.
- The string length of the file name ranges from 1 to 255 bytes.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name                  | Type                       | Read-Only| Optional| Description                                        |
| ---------------------- |----------------------------| ---- | ---- | ------------------------------------------- |
| title           | string | No  | Yes  | Title of the image or video.<br>**Atomic service API**: This API can be used in atomic services since API version 11.|
| subtype<sup>12+</sup>           | [PhotoSubtype](arkts-apis-photoAccessHelper-e.md#photosubtype12) | No  | Yes  | Subtype of the image or video file.<br>**Atomic service API**: This API can be used in atomic services since API version 12.|

## FetchOptions

Defines the retrieval options.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name                  | Type               | Read-Only| Optional| Description                                             |
| ---------------------- | ------------------- | ---- |---- | ------------------------------------------------ |
| fetchColumns           | Array&lt;string&gt; | No  | No  | Names of the columns specified for query.<br>If this parameter is left blank for photos, photos are fetched by **'uri'**, **'media_type'**, **'subtype'**, and **'display_name'** by default. An error will be thrown if [get](arkts-apis-photoAccessHelper-PhotoAsset.md#get) is used to obtain other attributes. <br>Example: **fetchColumns: ['uri', 'title']**.<br>If this parameter is left blank for albums, albums are fetched by **'uri'** and **'album_name'** by default.<br>**Atomic service API**: This API can be used in atomic services since API version 20.|
| predicates           | [dataSharePredicates.DataSharePredicates](../apis-arkdata/js-apis-data-dataSharePredicates.md#datasharepredicates) | No  | No  | Predicates that specify the fetch criteria.<br>**Atomic service API**: This API can be used in atomic services since API version 20.|

## RequestOptions<sup>11+</sup>

Represents request options.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name                  | Type                       | Read-Only| Optional| Description                                        |
| ---------------------- |----------------------------| ---- | ---- | ------------------------------------------- |
| deliveryMode           | [DeliveryMode](arkts-apis-photoAccessHelper-e.md#deliverymode11) | No  | No  | Delivery mode of the requested asset. The value can be **FAST_MODE**, **HIGH_QUALITY_MODE**, or **BALANCE_MODE**.                |
| compatibleMode<sup>15+</sup>      | [CompatibleMode](arkts-apis-photoAccessHelper-e.md#compatiblemode15) | No  | Yes  | HDR video transcoding policy, which can be **FAST_ORIGINAL_FORMAT_MODE** (maintaining the original HDR format) or **COMPATIBLE_FORMAT_MODE** (converting HDR content to SDR format). The default value is **FAST_ORIGINAL_FORMAT_MODE**.|
| mediaAssetProgressHandler<sup>15+</sup> | [MediaAssetProgressHandler](arkts-apis-photoAccessHelper-MediaAssetProgressHandler.md) | No  | Yes  | Callback used to return the HDR-to-SDR conversion progress.<br>Set this parameter when you need to monitor the HDR-to-SDR conversion progress. If this parameter is not set, the conversion progress cannot be obtained.|

## ChangeData

Defines the return value of the listener callback.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name   | Type                       | Read-Only| Optional| Description                                                        |
| ------- | --------------------------- | ---- | ---- | ------------------------------------------------------------ |
| type    | [NotifyType](arkts-apis-photoAccessHelper-e.md#notifytype) | No  | No  | Notification type.                                      |
| uris    | Array&lt;string&gt;         | No  | No  | All URI strings with the same [NotifyType](arkts-apis-photoAccessHelper-e.md#notifytype), which can be the URI of **PhotoAsset** or **Album**.|
| extraUris | Array&lt;string&gt;         | No  | No  | URIs of the changed files in the album. The value may be undefined. Check whether the value is undefined before using it.                          |

## TextContextInfo<sup>12+</sup>

Represents the text information about the recommended images.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name   | Type                       | Read-Only| Optional| Description                                                        |
| ---- | ------- | ---- |  ---- | ----- |
| text  | string  | No  | Yes  | If images related to the text content need to be recommended based on the text (supporting simplified Chinese within 250 characters), configure this parameter. The default value of text is an empty string.  |

**Example**

```ts
import { photoAccessHelper } from '@kit.MediaLibraryKit';
import { BusinessError } from '@kit.BasicServicesKit';

async function example() {
  try {
    let textInfo: photoAccessHelper.TextContextInfo = {
      text: 'Pandas at Shanghai Wild Zoo'
    };
    let recommendOptions: photoAccessHelper.RecommendationOptions = {
      textContextInfo: textInfo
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

## PhotoCreationConfig<sup>12+</sup>

Represents the configuration for saving a media asset (image or video) to the media library, including the file name.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name   | Type                       | Read-Only| Optional| Description                                                        |
| ---- | ------- | ---- |  ---- | ----- |
| title              | string  | No | Yes | Title of the image or video.<br>Generated by the system when not passed in. The parameter specifications are as follows:<br>- Should not contain an extension.<br>- Characters that are not allowed include: . \ / : * ? " ' ` < > \| { } [ ]<br>- The file name consists of the title + extension, and the file name string length ranges from [1, 255] bytes.  |
| fileNameExtension  | string  | No | No | File extension.<br>Value principle:<br>- The IMAGE type supports 'jpg', 'png', 'gif', and so on.<br>- The VIDEO type supports 'mp4', 'mov', and so on.<br>**Note:** The extension length affects the maximum available length of the title parameter.   |
| photoType  | [PhotoType](arkts-apis-photoAccessHelper-e.md#phototype)  | No | No | File type created [PhotoType](arkts-apis-photoAccessHelper-e.md#phototype). When set to IMAGE, an image file is created; when set to VIDEO, a video file is created. |
| subtype  | [PhotoSubtype](arkts-apis-photoAccessHelper-e.md#photosubtype12)  | No| Yes| Image or video file subtype. The default value is **DEFAULT**. See [PhotoSubtype](arkts-apis-photoAccessHelper-e.md#photosubtype12). |

## CreationSetting<sup>23+</sup>

Configuration for saving an image or video to the media library, including the saved file name and file type.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 23.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name              | Type   | Read-Only| Optional| Description                                                        |
| ------------------ | ------- | ---- | ---- | ----- |
| title              | string  | No | Yes | Title of the image or video.<br>Generated by the system when not passed in. The parameter specifications are as follows:<br>- It should not contain an extension.<br>- Characters that are not allowed include: . \ / : * ? " ' ` < > \| { } [ ]<br>- The file name consists of the title + extension, and the file name string length ranges from [1, 255] bytes.  |
| fileNameExtension  | string  | No | No | File extension.<br>Value principle:<br>- The IMAGE type supports 'jpg', 'png', 'gif', and so on.<br>- The VIDEO type supports 'mp4', 'mov', and so on.<br>**Note:** The extension length affects the maximum available length of the title parameter.   |
| photoType  | [PhotoType](arkts-apis-photoAccessHelper-e.md#phototype)  | No | No | File type created, [PhotoType](arkts-apis-photoAccessHelper-e.md#phototype). When set to IMAGE, an image file is created; when set to VIDEO, a video file is created. |

## PhotoAssetChangeInfo<sup>20+</sup>

Describes the information about a media asset.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name|   Type  | Read-Only|  Optional| Description     |
| ---- | ------- | ---- |  ---- | ----- |
| uri       | string  | No| No| URI of the media asset.|
| mediaType | [PhotoType](arkts-apis-photoAccessHelper-e.md#phototype) | No| No | Type of the media asset (image or video).|
| albumUri  | string  | No| No| URI of the album that the media asset belongs to. |
| isFavorite | boolean  | No| No| Whether the media asset is marked as a favorite. **true** if marked, and **false** otherwise.<br>**Since**: 26.0.0                         |

## PhotoAssetChangeData<sup>20+</sup>

Describes the detailed change data of a media asset.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name    | Type               | Read-Only| Optional| Description |
| ---- | ------- | ---- |  ---- | ----- |
| assetBeforeChange | [PhotoAssetChangeInfo](#photoassetchangeinfo20) \| null | No| No| Data of the media asset before change. In the case of asset addition, **assetBeforeChange** is null.|
| assetAfterChange  | [PhotoAssetChangeInfo](#photoassetchangeinfo20) \| null | No| No | Data of the media asset after change. In the case of asset deletion, **assetAfterChange** is null.|
| isContentChanged  |boolean  | No| No| Whether the content of the media asset is changed. **true** if changed, **false** otherwise. |
| isDeleted         |boolean  | No| No| Whether the media asset is deleted. **true** if deleted, **false** otherwise. |

## PhotoAssetChangeInfos<sup>20+</sup>

Describes the notification information about the change of a media asset.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name                  | Type               | Read-Only| Optional| Description   |
| ---- | ------- | ---- |  ---- | ----- |
| type       | [NotifyChangeType](arkts-apis-photoAccessHelper-e.md#notifychangetype20)  | No| No| Type of the media asset change.|
| assetChangeDatas | [PhotoAssetChangeData](#photoassetchangedata20)[] \| null | No|  No| Array of changed media assets. If all media assets need to be queried again, **assetChangeDatas** is null. |
| isForRecheck    | boolean  | No| No| Whether the application should query all media assets again. **true** if the application should query all assets again, **false** otherwise.<br>**NOTE**<br>In scenarios involving bulk asset operations or abnormal notifications, **isForRecheck** will be **true**. In this case, the application should query all assets again. |

## AlbumChangeInfo<sup>20+</sup>

Describes the album information.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name | Type               | Read-Only| Optional| Description                                             |
| ---- | ------- | ---- |  ---- | ----- |
| albumType | [AlbumType](arkts-apis-photoAccessHelper-e.md#albumtype)  | No| No| Type of the album.|
| albumSubtype  | [AlbumSubtype](arkts-apis-photoAccessHelper-e.md#albumsubtype) | No| No | Subtype of the album.|
| albumName  | string  |No|No| Album name. |
| albumUri  | string  |No|No| URI of the album. |
| imageCount  | number  |No|No| Number of images in the album. |
| videoCount  | number  |No|No| Number of videos in the album. |
| count       | number  |No|No| Total number of assets in the album, including images and videos. |
| coverUri  | string  |No|No| URI of the album cover asset. |

## AlbumChangeData<sup>20+</sup>

Describes the detailed change data of an album.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name                  | Type               | Read-Only| Optional| Description               |
| ---- | ------- | ---- |  ---- | ----- |
| albumBeforeChange | [AlbumChangeInfo](#albumchangeinfo20) \| null | No| No| Data of the album before change. If an album is added, **albumBeforeChange** is null.|
| albumAfterChange  | [AlbumChangeInfo](#albumchangeinfo20) \| null | No| No | Data of the album after change. In the case of album deletion, **albumAfterChange** is null.|

## AlbumChangeInfos<sup>20+</sup>

Describes the notification information about the change of an album.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name                  | Type               | Read-Only| Optional| Description          |
| ---- | ------- | ---- |  ---- | ----- |
| type       | [NotifyChangeType](arkts-apis-photoAccessHelper-e.md#notifychangetype20)  | No| No| Type of the album change.|
| albumChangeDatas   | [AlbumChangeData](#albumchangedata20)[] \| null | No| No| Array of changed albums. If all albums need to be queried again, **albumChangeDatas** is null. |
| isForRecheck          | boolean  | No| No| Whether the application should query all albums again. **true** if the application should query all albums again, **false** otherwise.<br>**NOTE**<br>In scenarios involving bulk album operations or abnormal notifications, **isForRecheck** will be **true**. In this case, the application should query all albums again. |

## GridPinchMode<sup>23+</sup>

Represents the pinch mode of the grid in the picker. After configuration, the grid display density can be adjusted through pinch gestures, allowing users to quickly browse or view media asset thumbnails in detail in different scenarios.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 23. 

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core
    
| Name                  | Type               | Read-Only| Optional| Description          |
| ---- | ---- | ---- | ---- | ---- |
| gridPinchModeType       | [GridPinchModeType](arkts-apis-photoAccessHelper-e.md#gridpinchmodetype23)  | No | Yes | Grid pinch mode type. Configure this parameter when pinch functionality needs to be supported. When not passed in, pinch functionality is not supported by default.|
| defaultGridLevel | [GridLevel](arkts-apis-photoAccessHelper-e.md#gridlevel23) | No| Yes| Grid level after the picker is started. The default value is **STANDARD**.|

## AssetCompatibleCapability<sup>24+</sup>

Defines the asset compatibility capability.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core
    
| Name                  | Type               | Read-Only| Optional| Description          |
| ---- | ---- | ---- | ---- | ---- |
| supportedHighResolution | boolean  | No| No| Whether the app supports obtaining high-resolution media assets. The value **true** indicates that high-resolution media assets can be requested, and the value **false** indicates that only standard-resolution media assets can be requested.<br>**Atomic service API**: This API can be used in atomic services since API version 24.|
| supportedMimeType | Array&lt;string&gt;  | No| Yes| Supported MIME type.<br>- **image/heic**: The app supports the HEIF format.<br>- **image/jpeg**: The app supports only the JPEG format.<br>**Since**: 26.0.0<br>**Atomic service API**: This API can be used in atomic services since API version 26.0.0.      |

## MediaLibraryAvailability

Defines the availability information of the media library.

**Since**: 26.0.0

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name | Type               | Read-Only| Optional| Description                                             |
| ---- | ------- | ---- |  ---- | ----- |
| availabilityStatus | [AvailabilityStatus](arkts-apis-photoAccessHelper-e.md#availabilitystatus) | No| No| Availability status of the media library.|
| unavailabilityReason | string | No| No| Reason why the media library is unavailable, for example, "Database corrupted".|