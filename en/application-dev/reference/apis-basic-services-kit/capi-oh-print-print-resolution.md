# Print_Resolution
 <!--Kit: Basic Services Kit-->
 <!--Subsystem: Print-->
 <!--Owner: @Zouhaifeng1-->
 <!--Designer: @baozewei-->
 <!--Tester: @baozewei-->
 <!--Adviser: @fang-jinxu-->
<!-- md-trans-meta sourceCommit=8ee0eefda2c8f7c51afc8d61427d4e7289d6c89f translatedAt=2026-12-03T11:02:14.749Z pushedAt=2026-12-08T12:09:06.610Z nl=1 -->

```cpp
typedef struct {...} Print_Resolution
```

## Overview

Represents the printing resolution, in dpi. This API can be used to control the fineness and quality of the print output.

**Since**: 12

**Related module**: [Print](capi-oh-print.md)

**Header file**: [ohprint.h](capi-ohprint-h.md)

## Summary

### Member Variables

| Name | Description |
| -- | -- |
| uint32_t horizontalDpi | Horizontal print resolution, in dpi. |
| uint32_t verticalDpi | Vertical print resolution, in dpi. |
