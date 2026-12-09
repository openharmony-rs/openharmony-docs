# CustomData (System API)

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @hanchen45; @Luobniz21-->
<!--Designer: @ccllee1-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=3a1f509b978baa6d112b8582f2ad37fb1f7fa306 translatedAt=2026-12-07T04:31:45.640Z pushedAt=2026-12-07T08:12:38.860Z nl=1 -->

When starting a modal page, you can transfer custom data to the autofill service through [reloadInModal](js-apis-inner-application-autoFillExtensionContext-sys.md#reloadinmodal13) and obtain the data through [onFillRequest](js-apis-app-ability-autoFillExtensionAbility-sys.md#onfillrequest) of the service.

> **NOTE**
> 
> The initial APIs of this module are supported since API version 13. Newly added APIs will be marked with a superscript to indicate their earliest API version.  
> The APIs of this module can be used only in the stage model.  
> The APIs provided by this module are system APIs.

## CustomData

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

| Name| Type                  | Read-Only| Optional| Description                                                |
| ---- | ---------------------- | ---- | ---- | ---------------------------------------------------- |
| data | Record<string, Object> | No  | No  | Custom data transferred for starting the modal page. The data is of the Record type.|
