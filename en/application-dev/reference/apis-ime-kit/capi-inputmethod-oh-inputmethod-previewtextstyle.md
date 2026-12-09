# OH_InputMethod_PreviewTextStyle
<!--Kit: IME Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @codexu62-->
<!--Designer: @zhaolinglan-->
<!--Tester: @murphy84-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=7e7226389f916a0b22ad1d85f38fc3430686aa8f translatedAt=2026-12-07T04:50:22.191Z pushedAt=2026-12-08T06:37:13.377Z nl=1 -->

## Overview

Describes the style of the preview text. This type is an opaque type. Use the interface provided by [inputmethod_preview_text_style_capi.h](capi-inputmethod-preview-text-style-capi-h.md) to access its attributes. Do not define members on your own or access it by the struct field layout.

The initial style of an object created by **Create** is **NONE**, the color is **0**, and **HasUnderlineColor** outputs **false**. After **SetUnderlineColor** is called successfully, **HasUnderlineColor** outputs **true**. There is no interface for setting this flag separately.

An object created by an application must be destroyed in pairs. The object passed in through the style callback is managed by the framework. The application should read the required data within the callback and must not destroy the object or retain the pointer for access after the callback ends.

**File to include:** \<inputmethod/inputmethod_preview_text_style_capi.h>

**Related module:** [InputMethod](capi-inputmethod.md)

**Since:** 26.1.0
