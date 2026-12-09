---
kits: ["Connectivity Kit"]
description: "Introduces NearLink's low-power, high-speed short-range communication capabilities, explains the roles of central and peripheral devices and how devices can switch roles, and describes typical scenarios for connecting peripherals such as mouse devices and styluses."
keywords: ["NearLink", "central devices", "peripheral devices", "NearLink pairing and connection"]
doctype: guide
status: active
---

# NearLink Overview
<!--Kit: Connectivity Kit-->
<!--Subsystem: Communication-->
<!--Owner: @CCCZKing-->
<!--Designer: @lilong32; @CCCZKing-->
<!--Tester: @zhangjiaji111-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=2a27a7bd8bdf9a6e8e808a59a7362c8d6aa8dd16 translatedAt=2026-11-30T08:56:54.610Z nl=1 -->

NearLink provides a low-power, high-rate short-range communication service, supporting connections and data exchange between NearLink devices.

In NearLink communication, devices are classified into two roles: central devices and peripheral devices. A central device actively initiates scanning to discover and connect to peripheral devices that are advertising. A peripheral device announces itself by sending advertisements; after being discovered and connected by a central device, it can perform corresponding data transmission. Device roles are not fixed, and the same device can assume different roles depending on the service scenario.

Possible use cases include:

- After a central device and a peripheral device (mouse) are paired and connected over NearLink, the mouse is used as an input device to control the central device.
- After a central device and a peripheral device (stylus) are paired and connected over NearLink, the stylus is used as an input device to control the central device.

<!--RP1-->

<!--RP1End-->
