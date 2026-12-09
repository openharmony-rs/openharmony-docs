# BundleStatusCallback (System API)
<!--Kit: Ability Kit-->
<!--Subsystem: BundleManager-->
<!--Owner: @wanghang904-->
<!--Designer: @hanfeng6-->
<!--Tester: @memghaiyang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=5b5c8c53025a3325cca30785dd91b54558d445fc translatedAt=2026-12-07T03:54:59.693Z pushedAt=2026-12-07T06:37:08.028Z nl=1 -->

The module provides callbacks for bundle status changes. The changes can be obtained through [innerBundleManager.on](js-apis-Bundle-InnerBundleManager-sys.md#innerbundlemanagerondeprecated).

> **NOTE**
>
> The initial APIs of this module are supported since API version 8. Newly added APIs will be marked with a superscript to indicate their earliest API version.
>
> This module is no longer maintained since API version 9, and no substitute API is available.
> 
> This is a system API.

## BundleStatusCallback<sup>(deprecated)<sup>

> **NOTE**
>
> This API has been supported since API version 8 and deprecated since API version 9. No substitute is provided.

**System API**: This is a system API.

**System capability**: SystemCapability.BundleManager.BundleFramework

| Type  | Callback                                         | Description                                  |
| ------ | --------------------------------------------- | -------------------------------------- |
| add    | (bundleName : string, userId: number) => void | Used to obtain information when a bundle is installed.|
| update | (bundleName : string, userId: number) => void | Used to obtain information when a bundle is updated.|
| remove | (bundleName : string, userId: number) => void | Used to obtain information when a bundle is uninstalled.|