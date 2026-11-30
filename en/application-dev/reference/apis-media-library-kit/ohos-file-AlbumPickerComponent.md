# @ohos.file.AlbumPickerComponent (AlbumPickerComponent)
<!--Kit: Media Library Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @xuchangda-->
<!--Designer: @guxinggang-->
<!--Tester: @wangbeibei-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=c99151be90c09adad63ed1d0a3cd1e1d934d8439 translatedAt=2026-11-26T12:49:42.180Z pushedAt=2026-11-27T10:41:27.110Z nl=1 -->

**AlbumPickerComponent** is an album picker component. It is suitable for scenarios where an application needs to display an album list for users to select an album and browse images or videos, for example, allowing users to select an album for photo upload in a social media application. Through this component, applications can access the album list in the public directory without requesting the album access permission. This simplifies the permission request process, reduces development costs, and improves user experience.

The album picker component must be used together with the image picker component. When a user selects an album, the system triggers the **onAlbumClick** callback and passes **AlbumInfo** (including the album URI and name) to the application. The application needs to pass the URI to the image picker component through **PickerController** to refresh and display the images and videos in the corresponding album. For details about the collaboration mechanism, see [@ohos.file.PhotoPickerComponent (PhotoPicker Component)](ohos-file-PhotoPickerComponent.md).

The album picker component does not support nesting. Do not overlay the **overlay** attribute or a higher-level component on this component, as this may cause gesture events to become invalid.

> **NOTE**
>
> - This component is supported since API version 12. New APIs in later versions will be marked with a superscript to indicate their earliest API version.
> - This component does not support [same-layer rendering](../../../application-dev/web/web-same-layer.md).

## Modules to Import

```ts
import { AlbumPickerComponent, AlbumPickerOptions, AlbumInfo, PickerColorMode, photoAccessHelper, EmptyAreaClickCallback } from '@kit.MediaLibraryKit';
```

## Attributes

The [universal attributes](../apis-arkui/arkui-ts/ts-component-general-attributes.md) are supported.

## AlbumPickerComponent

AlbumPickerComponent({albumPickerOptions?: AlbumPickerOptions, onAlbumClick?: (albumInfo: AlbumInfo) => boolean, onEmptyAreaClick?: EmptyAreaClickCallback, albumPickerController?: AlbumPickerController })

Applications can embed the album picker component in the layout. Through this component, applications can access the album list in the public directory without requesting any permission.

**Decorator**: @Component

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

**Parameters**

| Name                | Type                                                 | Mandatory | Description                             |
|--------------------|-----------------------------------------------------|-----|---------------------------------|
| albumPickerOptions | [AlbumPickerOptions](#albumpickeroptions)           | No   | Configuration information of AlbumPicker. If this parameter is not passed in, the default configuration is used.<br> **Atomic Service API:** Since API version 12, this API supports use in atomic services.              |
| onAlbumClick       | (albumInfo: [AlbumInfo](#albuminfo)) => boolean     | No   | Callback event triggered when the user selects an album. The album information (AlbumInfo, including the URI and albumName) is passed to the application as a parameter. Applications can use this callback to notify the image picker component to refresh. If this parameter is not passed in, the album selection event is not listened for. The return value has no actual effect and can be true or false.<br> **Atomic Service API:** Since API version 12, this API supports use in atomic services.    |
| onEmptyAreaClick<sup>13+</sup>   | [EmptyAreaClickCallback](#emptyareaclickcallback13) | No   | Callback event triggered when clicking the blank area of the album picker component. The click is notified to the application. If this parameter is not passed in, the blank area click event is not listened for.<br> **Atomic Service API:** Since API version 13, this API supports use in atomic services. |
| albumPickerController<sup>20+</sup>   | [AlbumPickerController](#albumpickercontroller20) | No   | Applications can use AlbumPickerController to send data to the component. An AlbumPickerController instance must be passed in when the album picker component is created. If this parameter is not passed in, the component cannot be controlled through the controller.<br> **Atomic Service API:** Since API version 20, this API supports use in atomic services. |

## AlbumPickerOptions

Represents the **AlbumPicker** configuration.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name            | Type | Read-Only| Optional | Description                                                         |
|----------------|-------|-----|-----|-------------------------------------------------------------|
| themeColorMode | [PickerColorMode](ohos-file-PhotoPickerComponent.md#pickercolormode) | No | Yes | Theme color of the album list. The options are **AUTO**, **Light**, and **Dark**. The default value is **AUTO**.<br> **Atomic service API:** This API can be used in atomic services since API version 12. |
| filterType<sup>13+</sup> | [photoAccessHelper.PhotoViewMIMETypes](arkts-apis-photoAccessHelper-e.md#photoviewmimetypes) | No | Yes | Type of the filter. You can use it to display images, videos, or both. If this parameter is not specified, images and videos are displayed in the album picker component.<br> **Atomic service API:** This API can be used in atomic services since API version 13. |
| fontSize<sup>20+</sup> | number \| string | No | Yes | Font size. For the value range, refer to [fontSize](../apis-arkui/arkui-ts/ts-basic-components-text.md#fontsize). If this parameter is not set, the default system font size is used. The font size can also be dynamically set through [AlbumPickerController](#albumpickercontroller20).setFontSize.<br> **Atomic service API:** This API can be used in atomic services since API version 20. |

## EmptyAreaClickCallback<sup>13+</sup>

type EmptyAreaClickCallback = () => void

Called when the blank area of the **AlbumPickerComponent** is tapped.

**Atomic service API**: This API can be used in atomic services since API version 13.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

## AlbumInfo

Represents album information.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

| Name | Type |Read-Only| Optional | Description   |
|------|------|-----|-----|---------|
| uri  | string | No| Yes | Album URI.|
| albumName  | string | No| Yes | Album name.|

## AlbumPickerController<sup>20+</sup>

A controller that enables applications to send data to the **AlbumPickerComponent**.

**Decorator type**: @Observed

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

### setFontSize<sup>20+</sup>

setFontSize(fontSize: number | string): void

Applications can use this API to set the font size of the album list. The **albumPickerController** parameter must be passed in when creating the album picker component.

**Atomic service API**: This API can be used in atomic services since API version 20.

**System capability**: SystemCapability.FileManagement.PhotoAccessHelper.Core

**Parameters**

|  Name       | Type                                   | Mandatory | Description |
| ------------------------- | ------------------ | ----- | --------------- |
| fontSize | number \| string | Yes| Font size. For details about the value range, see [fontSize](../apis-arkui/arkui-ts/ts-basic-components-text.md#fontsize).|

## Example

```ts
// xxx.ets
import { AlbumPickerComponent, AlbumPickerOptions, AlbumInfo, PickerColorMode, photoAccessHelper, EmptyAreaClickCallback } from '@kit.MediaLibraryKit';

@Entry
@Component
struct PickerDemo {
  albumPickerOptions: AlbumPickerOptions = new AlbumPickerOptions();
  private emptyAreaClickCallback: EmptyAreaClickCallback = (): void => this.onEmptyAreaClick();

  aboutToAppear() {
    this.albumPickerOptions.themeColorMode = PickerColorMode.AUTO;
    this.albumPickerOptions.filterType = photoAccessHelper.PhotoViewMIMETypes.IMAGE_VIDEO_TYPE;
  }
  
  private onAlbumClick(albumInfo: AlbumInfo): boolean {
    if (albumInfo?.uri) {
      // pickerController instructs PhotoPickerComponent to refresh data.
    }
    if (albumInfo?.albumName) {
      // Perform subsequent processing based on the obtained albumName.
    }
    return true;
  }
  
  private onEmptyAreaClick(): void {
    // Callback when the blank area of the component is tapped.
  }

  build() {
    Stack() {
      AlbumPickerComponent({
        albumPickerOptions: this.albumPickerOptions,
        onAlbumClick: (albumInfo: AlbumInfo): boolean => this.onAlbumClick(albumInfo),
        onEmptyAreaClick: this.emptyAreaClickCallback,
      }).height('100%').width('100%')
    }
  }
}
```