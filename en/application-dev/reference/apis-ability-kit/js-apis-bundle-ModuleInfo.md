# ModuleInfo
<!--Kit: Ability Kit-->
<!--Subsystem: BundleManager-->
<!--Owner: @wanghang904-->
<!--Designer: @hanfeng6-->
<!--Tester: @memghaiyang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=5b5c8c53025a3325cca30785dd91b54558d445fc translatedAt=2026-12-07T03:57:58.217Z pushedAt=2026-12-07T06:40:12.987Z nl=1 -->

The ModuleInfo module provides module information of an application.

> **NOTE**
> 
> The initial APIs of this module are supported since API version 7. Newly added APIs will be marked with the superscript to indicate their earliest API version.
>
> This module is no longer maintained since API version 9. You are advised to use [bundleManager-HapModuleInfo](js-apis-bundleManager-hapModuleInfo.md) instead.

## ModuleInfo<sup>(deprecated)</sup>

> **NOTE**
>
> This API has been supported since API version 7 and deprecated since API version 9. You are advised to use [bundleManager-HapModuleInfo](js-apis-bundleManager-hapModuleInfo.md#hapmoduleinfo-1) instead.

**System capability**: SystemCapability.BundleManager.BundleFramework
| Name           | Type  | Read-Only| Optional| Description    |
| --------------- | ------ | ---- | ---- | -------- |
| moduleName      | string | Yes  | No  | Module name.|
| moduleSourceDir | string | Yes | No | Installation directory. Do not concatenate paths to access resource files. Use [@ohos.resourceManager (Resource Management)](../apis-localization-kit/js-apis-resource-manager.md) to access resources. |