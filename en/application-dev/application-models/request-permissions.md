# Requesting Permissions

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @lidongrui-->
<!--Designer: @ccllee1-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=79e2b0709a488b07e5881d61578e00850aa4f234 translatedAt=2026-12-01T03:50:18.601Z pushedAt=2026-12-03T02:44:18.870Z nl=1 -->

If an application needs to obtain user privacy information or use system capabilities, for example, obtaining location information or using the camera to take photos or record videos, it must request the respective permission from users.


During development, the developer must first identify the sensitive permissions involved and declare these permissions in config.json. Then, at runtime, request authorization from the user through the requestPermissionsFromUser API by displaying a dynamic dialog.


To declare a permission in **config.json**, add **reqPermissions** under **module** and list the permission.

For example, to request the permission to access the calendar, perform the following steps:

1. Declare the ohos.permission.DISTRIBUTED_DATASYNC permission. For details, see [Declaring Permissions](../security/AccessToken/declare-permissions.md).
2. Display a dialog box to ask for authorization from the user when the application is started for the first time. For details, see [Requesting User Authorization](../security/AccessToken/request-user-authorization.md).
