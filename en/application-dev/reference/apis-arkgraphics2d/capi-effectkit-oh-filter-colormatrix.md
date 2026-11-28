# OH_Filter_ColorMatrix

<!--Kit: ArkGraphics 2D-->
<!--Subsystem: Multimedia-->
<!--Owner: @hanamaru-->
<!--Designer: @chensiyi_CE-->
<!--Tester: @zhaoxiaoguang2-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=0853dd4fd5c2263a593c14f5c3c05e8d4a42ae68 translatedAt=2026-11-25T12:41:06.509Z pushedAt=2026-11-27T02:51:05.715Z nl=1 -->

```c
struct OH_Filter_ColorMatrix {
    // ...
};
```

## Overview

Describes a matrix used to create an effect filter.

**Since**: 12

**Related module**: [effectKit](capi-effectkit.md)

**Header file**: [effect_types.h](capi-effect-types-h.md)

## Summary

### Member Variables

| Name         | Description                              |
| ------------- | ---------------------------------- |
| float val[20] | Custom color matrix, which is a 5*4 array. |

