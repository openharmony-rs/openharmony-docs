# CustomizeData
<!--Kit: Ability Kit-->
<!--Subsystem: BundleManager-->
<!--Owner: @wanghang904-->
<!--Designer: @hanfeng6-->
<!--Tester: @memghaiyang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=5b5c8c53025a3325cca30785dd91b54558d445fc translatedAt=2026-12-07T03:55:04.402Z pushedAt=2026-12-07T06:37:15.945Z nl=1 -->

The CustomizeData module provides custom metadata.

> **NOTE**
> 
> The initial APIs of this module are supported since API version 7. Newly added APIs will be marked with the superscript to indicate their earliest API version.
> 
> This module is no longer maintained since API version 9. You are advised to use [Metadata](js-apis-bundleManager-metadata.md) instead.

## CustomizeData<sup>(deprecated)</sup>

> **NOTE**
>
> This API has been supported since API version 7 and deprecated since API version 9. You are advised to use [Metadata](js-apis-bundleManager-metadata.md#metadata-1) instead.

**System capability**: SystemCapability.BundleManager.BundleFramework



| Name              | Type  | Read-Only| Optional| Description            |
| ------------------ | ------ | ---- | ---- | ---------------- |
| name               | string | No  | No  | Key that identifies a data element.|
| value              | string | No  | No  | Value of the data element.  |
| extra<sup>8+</sup> | string | No  | No  | Custom format of the data element. The value is an index to the resource that identifies the data.      |