# RemoteAbilityInfo (System API)
<!--Kit: Ability Kit-->
<!--Subsystem: BundleManager-->
<!--Owner: @wanghang904-->
<!--Designer: @hanfeng6-->
<!--Tester: @memghaiyang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=74dbad5c7db60e1e7acbdd97ecfcb9536c7d7b13 translatedAt=2026-12-07T03:58:37.959Z pushedAt=2026-12-07T06:40:30.964Z nl=1 -->

The module provides information about a remote ability.

> **NOTE**
>
> The initial APIs of this module are supported since API version 8. Newly added APIs will be marked with a superscript to indicate their earliest API version.
>
> This module is no longer maintained since API version 9. You are advised to use [RemoteAbilityInfo](js-apis-bundleManager-remoteAbilityInfo-sys.md) instead.
> 
> This is a system API.

## RemoteAbilityInfo<sup>(deprecated)<sup>

> **NOTE**
>
> This API has been supported since API version 8 and deprecated since API version 9. You are advised to use [bundleManager-RemoteAbilityInfo](js-apis-bundleManager-remoteAbilityInfo-sys.md#remoteabilityinfo) instead.

 **System capability**: SystemCapability.BundleManager.DistributedBundleFramework

 **System API**: This is a system API.

| Name       | Type                                        | Read-Only| Optional| Description                   |
| ----------- | -------------------------------------------- | ---- | ---- | ----------------------- |
| elementName | [ElementName](js-apis-bundle-ElementName.md) | Yes  | No  | Element name information of the ability.      |
| label       | string                                       | Yes  | No  | Ability name.  |
| icon        | string                                       | Yes   | No   | Icon information of the ability. |
