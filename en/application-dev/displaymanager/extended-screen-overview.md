---
kits: ["ArkUI"]
description: "Introduces extended screen development, covering the basic concepts of display modes, coordinate conversion, and display scaling factors (density) to help applications adapt to multi-screen scenarios."
keywords: [extended screen, multi-screen, Display, display mode, coordinate conversion, density]
doctype: guide
status: active
---

# Extended Screen Development Overview
<!--Kit: ArkUI-->
<!--Subsystem: Window-->
<!--Owner: @oh_wangxk-->
<!--Designer: @wulong158-->
<!--Tester: @LiTongguan2026-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=29fe405eb0852bd211030908da17409255f4ae4b translatedAt=2026-12-02T07:56:07.055Z nl=1 -->

## When to Use

After an extended screen is connected to a device, the mouse and windows can move between the [main screen](display-terminology.md#main-screen) and the [extended screen](display-terminology.md#extended-screen). Applications can use multiple screens to display content simultaneously. In a multi-screen environment, applications need to identify display modes, convert coordinates across screens, and adapt to display scaling factors (density).

Extended screen development mainly involves the following:

- **Display modes**: In a multi-screen environment, screens can operate in different display modes, such as main screen or extended screen. Applications can query each screen's current display mode and listen for changes to determine which screens to create windows and display content on.
- **Coordinate conversion**: In a multi-screen environment, the mouse and windows can move between the main screen and extended screens. Applications need to convert between global and relative coordinates to handle mouse events and window layouts correctly.
- **Display scaling factor adaptation**: The main screen and extended screens can have independent density settings. After a window moves to another screen, its density changes to match that screen. Applications need to adapt to this change to prevent UI elements from becoming too large or too small.

For detailed development steps, see the following:

- [Obtaining the Display Mode](extended-coordinate-transformation-guideline.md#obtaining-the-display-mode)
- [Using Coordinate Systems on Extended Screens](extended-coordinate-transformation-guideline.md#using-coordinate-systems-on-extended-screens)
- [Adapting to Display Density](extended-screen-density.md)

## Constraints

The extended screen capabilities and guidance mainly apply to scenarios where an external monitor is connected to a PC or 2-in-1 device.
