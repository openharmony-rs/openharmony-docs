# ApplicationInfo
<!--Kit: Ability Kit-->
<!--Subsystem: BundleManager-->
<!--Owner: @wanghang904-->
<!--Designer: @hanfeng6-->
<!--Tester: @memghaiyang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=e614db0ed9ef9e65ff9f340640f4a0fd5317e78d translatedAt=2026-12-07T03:51:53.869Z pushedAt=2026-12-07T06:36:48.972Z nl=1 -->

The module provides application information. Unless otherwise specified, the information is obtained through [bundle.getApplicationInfo](js-apis-Bundle.md#bundlegetapplicationinfodeprecated).

> **NOTE**
> 
> The initial APIs of this module are supported since API version 7. Newly added APIs will be marked with a superscript to indicate their earliest API version.
> 
> The APIs of this module have been deprecated since API version 9. You are advised to use [bundleManager-ApplicationInfo](js-apis-bundleManager-applicationInfo.md) instead.

## ApplicationInfo<sup>(deprecated)</sup>

> **NOTE**
>
> This API has been supported since API version 7 and deprecated since API version 9. You are advised to use [bundleManager-ApplicationInfo](js-apis-bundleManager-applicationInfo.md#applicationinfo-1) instead.

**System capability**: SystemCapability.BundleManager.BundleFramework



| Name                      | Type                                                        | Read-Only| Optional| Description                                                        |
| -------------------------- | ------------------------------------------------------------ | ---- | ---- | ------------------------------------------------------------ |
| name                       | string                                                       | Yes  | No  | Application name.                                            |
| description                | string                                                       | Yes  | No  | Application description.                                        |
| descriptionId              | number                                                       | Yes   | No   | Resource ID of the application description.                                 |
| systemApp                  | boolean                                                      | Yes  | No  | Whether the application is a system application. **true** if yes, **false** otherwise.                       |
| enabled                    | boolean                                                      | Yes  | No  | Whether the application is enabled. **true** if enabled, **false** otherwise.                      |
| label                      | string                                                       | Yes  | No  | Application label.                                        |
| labelId                    | string                                                       | Yes   | No   | Resource ID value of the application label.                                   |
| icon                       | string                                                       | Yes  | No  | Application icon.                                            |
| iconId                     | string                                                       | Yes   | No   | Resource ID value of the application icon.                                     |
| process                    | string                                                       | Yes  | No  | Process name.                |
| supportedModes             | number                                                       | Yes  | No  | Modes supported by the application. Currently, only the **drive** mode is defined. This attribute applies only to telematics devices.|
| moduleSourceDirs           | Array\<string>                                               | Yes   | No   | Relative path for storing application resources. The path cannot be concatenated to access resource files. Please use [@ohos.resourceManager (resource management)](../apis-localization-kit/js-apis-resource-manager.md) to access resources.                               |
| permissions                | Array\<string>                                               | Yes  | No  | Permissions required for accessing the application.<br>The value is obtained by passing in GET_APPLICATION_INFO_WITH_PERMISSION to [bundle.getApplicationInfo](js-apis-Bundle.md#bundlegetapplicationinfodeprecated).|
| moduleInfos                | Array\<[ModuleInfo](js-apis-bundle-ModuleInfo.md)>           | Yes  | No  | Application module information.                                        |
| entryDir                   | string                                                       | Yes   | No   | File storage path of the application. The path cannot be concatenated to access resource files. Please use [@ohos.resourceManager (resource management)](../apis-localization-kit/js-apis-resource-manager.md) to access resources.                                     |
| codePath<sup>8+</sup>      | string                                                       | Yes   | No   | Installation directory of the application. The path cannot be concatenated to access resource files. Please use [@ohos.resourceManager (resource management)](../apis-localization-kit/js-apis-resource-manager.md) to access resources.                                         |
| metaData<sup>8+</sup>      | Map\<string, Array\<[CustomizeData](js-apis-bundle-CustomizeData.md)>> | Yes  | No  | Custom metadata of the application.<br>The value is obtained by passing in GET_APPLICATION_INFO_WITH_METADATA to [bundle.getApplicationInfo](js-apis-Bundle.md#bundlegetapplicationinfodeprecated).|
| removable<sup>8+</sup>     | boolean                                                      | Yes  | No  | Whether the application is removable. **true** if removable, **false** otherwise.                                    |
| accessTokenId<sup>8+</sup> | number                                                       | Yes  | No  | Access token ID of the application.                                   |
| uid<sup>8+</sup>           | number                                                       | Yes  | No  | UID of the application.                                             |
| entityType                 | string                                                       | Yes  | No  | Type of the application, for example, gaming, social networking, movies, and news.|