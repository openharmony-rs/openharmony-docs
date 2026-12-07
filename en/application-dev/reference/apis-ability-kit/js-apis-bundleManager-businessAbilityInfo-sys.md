# BusinessAbilityInfo (System API)

<!--Kit: Ability Kit-->
<!--Subsystem: BundleManager-->
<!--Owner: @wanghang904-->
<!--Designer: @hanfeng6-->
<!--Tester: @memghaiyang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=5b5c8c53025a3325cca30785dd91b54558d445fc translatedAt=2026-12-07T04:04:11.381Z pushedAt=2026-12-07T07:19:44.452Z nl=1 -->

The module provides basic information about a business ability.

> **NOTE**
>
> The initial APIs of this module are supported since API version 10. Newly added APIs will be marked with a superscript to indicate their earliest API version.
>
> The APIs provided by this module are system APIs.

## BusinessAbilityInfo

**System API**: This is a system API.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

| Name                             | Type                                                        | Read-Only| Optional| Description                |
| --------------------------------- | ------------------------------------------------------------ | ---- | ---- | -------------------- |
| bundleName                        | string                                                       | Yes  | No  | Bundle name.|
| moduleName                        | string                                                       | Yes  | No  | Module name.|
| name                              | string                                                       | Yes  | No  | Name of the business ability.|
| labelId                           | number                                                       | Yes  | No  | Label ID of the module.      |
| descriptionId                     | number                                                       | Yes  | No  | Description ID of the module.      |
| iconId                            | number                                                       | Yes  | No  | ID of the icon that describes the ability information.|
| businessType | [businessAbilityRouter.BusinessType](js-apis-businessAbilityRouter-sys.md#businesstype) | Yes| No| Type of the business ability.|
| applicationInfo | Array\<[ApplicationInfo](js-apis-bundleManager-applicationInfo.md)> | Yes  | No  | Application information. |
