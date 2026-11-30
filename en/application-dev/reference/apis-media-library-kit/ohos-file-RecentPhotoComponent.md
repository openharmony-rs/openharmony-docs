# @ohos.file.RecentPhotoComponent (RecentPhotoComponent)
<!--Kit: Media Library Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @xuchangda-->
<!--Designer: @guxinggang-->
<!--Tester: @wangbeibei-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=b6ef7708cdb79980acdffbe0c222000fbd67c35a translatedAt=2026-11-26T12:53:30.504Z pushedAt=2026-11-27T10:41:32.808Z nl=1 -->

**RecentPhotoComponent** is the Recent photos component. The application can embed the Recent photos component in the layout. Through this component, the application does not need to request permission and can then specify a configuration to access the latest photo or video file in the public directory. The granted permission includes only read-only permission. This component is suitable for scenarios where a recent photo or video needs to be quickly displayed or selected, such as sending a photo in a chat application or quickly sharing in a social application.

The recent photos component does not support nesting, and the overlay attribute or a higher-level component should not be set on this component, to avoid invalidating gesture events.

> **NOTE**
>
> - This component is supported since API version 12. For new APIs added in later versions, a superscript is used to mark the starting version of each API.
> - This component does not support [same-layer rendering](../../../application-dev/web/web-same-layer.md).

## Modules to Import

```ts
// In earlier versions, the "import { api1, api2, ... } from '@ohos.file.RecentPhotoComponent'" import method needs to be used.
import {
  RecentPhotoComponent, RecentPhotoOptions, RecentPhotoCheckResultCallback, RecentPhotoInfo, RecentPhotoCheckInfoCallback,
  RecentPhotoClickCallback, PhotoSource
} from '@kit.MediaLibraryKit';
```

## Properties

The [universal properties](../apis-arkui/arkui-ts/ts-component-general-attributes.md) are supported.

## RecentPhotoComponent

RecentPhotoComponent({ recentPhotoOptions?: RecentPhotoOptions, onRecentPhotoCheckResult?: RecentPhotoCheckResultCallback, onRecentPhotoClick: RecentPhotoClickCallback, onRecentPhotoCheckInfo?: RecentPhotoCheckInfoCallback, })

The application can embed the Recent photos component in the layout to access the latest photo or video file in the public directory, sorted by creation time. The application does not need to request media access permission and can then access the file based on the configuration.

**Decorator**: @Component

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

**Parameters**

| Name                      | Type                                                               | Mandatory| Description                      |
|--------------------------|-------------------------------------------------------------------|------|----------------------------|
| recentPhotoOptions       | [RecentPhotoOptions](#recentphotooptions)                         | No  | Recent photos configuration parameter information. Configure this parameter when the display configuration of the recent photos component (such as time range, file type, and source) needs to be customized. If it is not set, the default configuration is used to display recent photos.<br> **Atomic service API:** This API can be used in atomic services since API version 12.                |
| onRecentPhotoCheckResult | [RecentPhotoCheckResultCallback](#recentphotocheckresultcallback) | No  | Recent photos query result callback. Configure this callback when the application needs to know whether recent photos exist. If it is not set, the normal display of the component is not affected, but the application cannot obtain the existence status of recent photos.<br> **Atomic service API:** This API can be used in atomic services since API version 12.              |
| onRecentPhotoClick       | [RecentPhotoClickCallback](#recentphotoclickcallback)             | Yes  | Callback to be invoked when the recent image or video is selected.<br> **Atomic service API:** This API can be used in atomic services since API version 12.                |
| onRecentPhotoCheckInfo<sup>13+</sup>   | [RecentPhotoCheckInfoCallback](#recentphotocheckinfocallback13)   | No  | Recent photos query result callback, which also returns related information about the photo. Configure this callback when the application needs to obtain whether recent photos exist and the detailed information of the photo. If it is not set, the normal display of the component is not affected, but the application cannot obtain the detailed information of the photo.<br> **Atomic service API:** This API can be used in atomic services since API version 13. |
| onError | [ErrorCallback](ohos-file-PhotoPickerComponent.md#errorcallback23) | No | Callback invoked when an error occurs while using the RecentPhotoComponent component.<br> **Since:** 26.0.1<br> **Model constraints:** This API can be used only in the Stage model.<br> **Atomic service API:** This API can be used in atomic services since API version 26.0.1. |

## RecentPhotoOptions

Represents the configuration of the recent image or video.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name                   | Type                                                                                     | Read-Only| Optional | Description  |
|-------------------------|-----------------------------------------------------------------------------------------|-------|-------|--------|
| period                  | number                                                                                  | No  | Yes    | Configures the time range within which the latest photo or video sorted by creation time is displayed. The unit is second (s), and the value range is (0, 86400]. The maximum configurable duration is 1 day (86400s).<br>If the value is less than or equal to 0, greater than 86400, or not set, the recent photo or video within 1 day is displayed by default. If no photo or video meets the requirements within the configured time range, the component is not displayed.<br> **Note:**<br>When **isAutoRefreshSupported** is set to **true**, the **period** field becomes invalid.<br> **Atomic service API:** This API can be used in atomic services since API version 12.|
| MIMEType                | [photoAccessHelper.PhotoViewMIMETypes](arkts-apis-photoAccessHelper-e.md#photoviewmimetypes) | No    | Yes | File type displayed by the recent photos control. It can be set to IMAGE_TYPE (display images only), VIDEO_TYPE (display videos only), or IMAGE_VIDEO_TYPE (display images and videos). The default value is IMAGE_VIDEO_TYPE.<br> **Atomic service API:** This API can be used in atomic services since API version 12.                         |
| photoSource             | [PhotoSource](#photosource)                                                             | No    | Yes | Configures the source of the displayed recent photo or video content, such as camera and screenshot. By default, the source is not restricted.<br>**Note:** When **isAutoRefreshSupported** is set to **true**, this field still takes effect.<br> **Atomic service API:** This API can be used in atomic services since API version 12.                               |
| isAutoRefreshSupported<sup>20+</sup>  | boolean                                                                                 | No    | Yes| Configures whether the recent photos component refreshes when the recent photo or video that meets the requirements changes (including addition, deletion, and modification).<br>When the originally displayed recent photo or video is deleted and no photo or video meets the requirements, a placeholder is displayed (the placeholder color mode can be configured through **colorMode**), and the component does not exit automatically.<br>The default value is **false**, which means automatic refresh is not supported.<br>When set to **true**, all photos or videos that meet the filter conditions are displayed (not restricted by **period**, but still restricted by **photoSource** and **MIMEType**).<br>The **period** field becomes invalid.<br> **Note**: Enabling automatic refresh listens for media library changes. It is recommended to use it in scenarios that require real-time updates to avoid frequent refresh affecting performance.<br> **Atomic service API:** This API can be used in atomic services since API version 20.|
| colorMode<sup>20+</sup>               | [PickerColorMode](ohos-file-PhotoPickerComponent.md#pickercolormode)                                                      | No    | Yes | Supports the application in configuring the color mode of the placeholder.<br>When **isAutoRefreshSupported** is set to **true** and no recent photo or video meets the requirements, a placeholder is displayed and the **colorMode** field takes effect.<br>By default, it follows the system's dark/light color mode.<br> **Atomic service API:** This API can be used in atomic services since API version 20.|
| isPersistAfterClick | boolean | No | Yes | Configures whether to keep the component after recent photos are tapped. The value **true** means the component is not destroyed after being tapped, and **false** means the component is destroyed after being tapped. The default value is **false**.<br> **Since:** 26.0.1<br> **Model restriction:** This API can be used only in the stage model.<br> **Atomic service API:** This API can be used in atomic services since API version 26.0.1.|
| assetFilter | Array\<[photoAccessHelper.OperationItem](arkts-apis-photoAccessHelper-class.md#operationitem22)\> | No | Yes | Media asset filter, with a maximum length of 50 items. If the limit is exceeded, only the first 50 items are used.<br>**Note:**<br>1. When this filter is applied, other filters become invalid.<br>2. When setting multiple conditions, enclose the filter conditions in parentheses to prevent conflicts with internal filter items.<br> **Since:** 26.0.1<br> **Model restriction:** This API can be used only in the stage model.<br> **Atomic service API:** This API can be used in atomic services since API version 26.0.1.|
| isShowBadge | boolean | No | Yes | Configures whether to display a badge on recent photos. The value **true** means badge information is displayed, such as the moving photo badge and video duration; **false** means no badge is displayed and only the photo thumbnail is shown. The default value is **true**.<br> **Since:** 26.0.1<br> **Model restriction:** This API can be used only in the stage model.<br> **Atomic service API:** This API can be used in atomic services since API version 26.0.1.|

## RecentPhotoInfo<sup>13+</sup>

Represents information about the recent image or video.

**Atomic service API**: This API can be used in atomic services since API version 13.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name        | Type    | Read-Only| Optional | Description                                                       |
|------------|--------|-------|-------|-----------------------------------------------------------|
| dateTaken  | number | No | Yes    | Shooting time of the recent photo/video, in milliseconds (ms) (millisecond value since January 1, 1970).                     |
| identifier | string | No | Yes    | Hash value of the name of the recent photo/video, which is used to help the application determine whether the photo/video to be displayed by the latest Photos component is the same as the one displayed before. |

## RecentPhotoCheckResultCallback

type RecentPhotoCheckResultCallback = (recentPhotoExists: boolean) => void

Called to return the query result of the recent image or video.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

**Parameters** 

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| recentPhotoExists | boolean | Yes | Whether recent photos exist. true indicates that they are present, and false indicates that they are not present. |

## RecentPhotoClickCallback

type RecentPhotoClickCallback = (recentPhotoInfo: BaseItemInfo) => boolean

Callback event triggered when the user taps the Recent photos component. The return value has no actual effect and can be true or false.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

**Parameters** 

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| recentPhotoInfo | [BaseItemInfo](ohos-file-PhotoPickerComponent.md#baseiteminfo) | Yes| Information about the recent image or video.|

**Return value** 

| Type   | Description                                                        |
| ------- | ------------------------------------------------------------ |
| boolean | Processing result of the recent image or video. The value **true** means that the processing is complete.|

## RecentPhotoCheckInfoCallback<sup>13+</sup>

type RecentPhotoCheckInfoCallback = (recentPhotoExists: boolean, info: RecentPhotoInfo) => void

Called to return whether the recent image or video exists and the information about it.

**Atomic service API**: This API can be used in atomic services since API version 13.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

**Parameters**

| Name              | Type                                   | Mandatory| Description         |
|-------------------|---------------------------------------| -------- |-------------|
| recentPhotoExists | boolean                               | Yes | Whether recent photos exist. The value true indicates that they are present, and false indicates that they are not present. |
| info              | [RecentPhotoInfo](#recentphotoinfo13) | Yes| Information about the recent image or video.  |

## PhotoSource

Enumerates the sources of the image or video data.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name               | Value  | Description                                                                                                                |
|-------------------|-----|--------------------------------------------------------------------------------------------------------------------|
| ALL | 0   | Image or video from all sources.|
| CAMERA | 1   | Image or video taken by the camera.|
| SCREENSHOT | 2   | Screenshot or screen capture video.|

## Example

```ts
// xxx.ets
// Since API version 23, it is recommended to use the unified import method to import the required modules from '@kit.MediaLibraryKit'.
// In versions before API version 23, the modules need to be imported separately.
// import { RecentPhotoComponent, RecentPhotoOptions, PhotoSource, RecentPhotoInfo, RecentPhotoCheckResultCallback, RecentPhotoClickCallback, RecentPhotoCheckInfoCallback } from '@ohos.file.RecentPhotoComponent';
// import { BaseItemInfo } from '@ohos.file.PhotoPickerComponent';
// import { photoAccessHelper } from '@ohos.file.photoAccessHelper';
import {
  photoAccessHelper,
  RecentPhotoComponent, 
  RecentPhotoOptions, 
  PhotoSource, 
  RecentPhotoInfo, 
  RecentPhotoCheckResultCallback, 
  RecentPhotoClickCallback, 
  RecentPhotoCheckInfoCallback,
  BaseItemInfo
} from '@kit.MediaLibraryKit';

@Entry
@Component
struct PickerDemo {
  private recentPhotoOptions: RecentPhotoOptions = new RecentPhotoOptions();
  private recentPhotoCheckResultCallback: RecentPhotoCheckResultCallback = (recentPhotoExists: boolean) => this.onRecentPhotoCheckResult(recentPhotoExists);
  private recentPhotoClickCallback: RecentPhotoClickCallback = (recentPhotoInfo: BaseItemInfo): boolean => this.onRecentPhotoClick(recentPhotoInfo);
  private recentPhotoCheckInfoCallback: RecentPhotoCheckInfoCallback = (recentPhotoExists: boolean, info: RecentPhotoInfo) => this.onRecentPhotoCheckInfo(recentPhotoExists, info);

  aboutToAppear() {
    this.recentPhotoOptions.MIMEType = photoAccessHelper.PhotoViewMIMETypes.IMAGE_VIDEO_TYPE;
    this.recentPhotoOptions.period = 30;
    this.recentPhotoOptions.photoSource = PhotoSource.ALL;
  }

  private onRecentPhotoCheckResult(recentPhotoExists: boolean): void {
    // Image or video that meets the conditions exists.
    if (recentPhotoExists) {
      console.info('The photo exists.');
    }
  }

  private onRecentPhotoClick(recentPhotoInfo: BaseItemInfo): boolean {
    // Return the image or video.
    if (recentPhotoInfo) {
      console.info('The photo uri is ' + recentPhotoInfo.uri);
      return true;
    }
    return true;
  }

  private onRecentPhotoCheckInfo(recentPhotoExists: boolean, info: RecentPhotoInfo): void {
    // Check whether an image or video that meets the conditions exists. If yes, obtain information about the image or video.
  }

  build() {
    Stack() {
      RecentPhotoComponent({
        recentPhotoOptions: this.recentPhotoOptions,
        onRecentPhotoCheckResult: this.recentPhotoCheckResultCallback,
        onRecentPhotoClick: this.recentPhotoClickCallback,
        onRecentPhotoCheckInfo: this.recentPhotoCheckInfoCallback,
      }).height('100%').width('100%')
    }
  }
}
```
