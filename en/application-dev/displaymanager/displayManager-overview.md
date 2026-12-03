---
kits: ["ArkUI"]
description: "Display management provides unified management of physical, virtual, and foldable displays, supports queries of properties such as resolution and pixel density, and listens for changes such as rotation and folding to broadcast them to subscribed services. It also supports querying extended screen display modes, converting coordinates, and adapting to display scaling factors (density). Virtual screen capabilities are available only to system applications."
keywords: [display property query, display status monitoring, display rotation, virtual screen, physical screen, extended screen, display mode, coordinate conversion, density]
doctype: guide
status: active
---

# Display Management Overview
<!--Kit: ArkUI-->
<!--Subsystem: Window-->
<!--Owner: @oh_wangxk-->
<!--Designer: @wulong158-->
<!--Tester: @LiTongguan2026-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=29fe405eb0852bd211030908da17409255f4ae4b translatedAt=2026-12-02T07:56:07.055Z nl=1 -->

Display management is responsible for managing various types of displays on a device, including physical, virtual, and foldable displays. It manages their properties and acts as a publisher, broadcasting display-related events and information to subscribed services that require display information.

Display management includes the following capabilities:

- Obtaining the display properties, such as resolution, physical pixel density, and dimensions.
- Listening for various display events, including rotation, resolution changes, refresh rate changes, and folding state changes.
- Providing extended screen capabilities, including querying display modes (main screen or extended screen), obtaining a screen's position in the global coordinate system, converting between global and relative coordinates, and adapting to the extended screen's display scaling factor (density).
- Creating and using virtual screens. This capability is available only for system applications.

For development guidance on these capabilities, see the following:

- **Display property queries and monitoring**: See [Obtaining Display Properties and Listening for Status Changes (C/C++)](native-display-manager.md) and [Obtaining Display Properties and Listening for Status Changes (ArkTS)](screenProperty-guideline.md).
- **Extended screen display modes and coordinate conversion**: See [Coordinate Conversion for Extended Screens](extended-coordinate-transformation-guideline.md).
- **Extended screen density adaptation**: See [Adapting to Display Density](extended-screen-density.md).
<!--Del-->
- **Virtual screens**: See [Creating and Using a Virtual Screen (ArkTS) (for System Applications Only)](virtualScreen-guideline-sys.md).
<!--DelEnd-->

## Constraints

- The Display and Screen APIs must be used in the system that supports the SystemCapability.Window.SessionManager capability. For details, see <!--RP1-->[SystemCapability](../reference/syscap.md).<!--RP1End-->
- In multi-display implementation, the Screen API is available only for system applications, and certain APIs require the ohos.permission.CAPTURE_SCREEN permission.