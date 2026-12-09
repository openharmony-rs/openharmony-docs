# @system.package (Bundle Management)
<!--Kit: Ability Kit-->
<!--Subsystem: BundleManager-->
<!--Owner: @wanghang904-->
<!--Designer: @hanfeng6-->
<!--Tester: @memghaiyang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=9840113cf802d7731c7388bba6c22dc95619e9fb translatedAt=2026-12-07T05:10:12.420Z pushedAt=2026-12-08T03:31:49.830Z nl=1 -->


> **NOTE**
>
> - The APIs of this module have been deprecated since API version 9. You are advised to use [@ohos.bundle.bundleManager](js-apis-bundleManager.md) instead.
>
> - The initial APIs of this module are supported since API version 3. Newly added APIs will be marked with a superscript to indicate their earliest API version.


## Modules to Import


```ts
import Package from '@system.package';
```


## package.hasInstalled<sup>(deprecated)</sup>

hasInstalled(options: CheckPackageHasInstalledOptions): void

Checks whether a specified application exists, or whether an application has been installed.

> **NOTE**
>
> This API has been supported since API version 3 and deprecated since API version 9. You are advised to use [getBundleInfo](js-apis-bundleManager.md#bundlemanagergetbundleinfo14) instead.

**System capability**: SystemCapability.BundleManager.BundleFramework

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
|options | [CheckPackageHasInstalledOptions](#checkpackagehasinstalledoptions) | Yes| Options.|

**Example**

``` ts
import Package from '@system.package';

@Entry
@Component
struct MainPage {
  hasInstalled() {
    Package.hasInstalled({
      bundleName: 'com.example.bundlename',
      success: (data) => {
        console.info('package has installed: ' + data);
      },
      fail: (msg:string, code) => {
        console.error('query package fail, code: ' + code + ', data: ' + msg);
      },
    });
  }
  build() {
  }
}
```

## CheckPackageHasInstalledResponse

> **NOTE**
>
> This API has been supported since API version 3 and deprecated since API version 9.

Checks whether a bundle has been installed.

**System capability**: SystemCapability.BundleManager.BundleFramework

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
|result | boolean | Yes| Check result for whether the bundle has been installed. **true** if installed, **false** otherwise.|

## CheckPackageHasInstalledOptions

> **NOTE**
>
> This API has been supported since API version 3 and deprecated since API version 9.

Defines the options used for checking whether a bundle has been installed.

**System capability**: SystemCapability.BundleManager.BundleFramework

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| bundleName | string | Yes| Bundle name.|
| success | Function | No| Called when API call is successful.|
| fail | Function | No| Called when API call has failed.|
| complete | Function | No| Called when API call is complete.|