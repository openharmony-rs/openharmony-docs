# OH_AVSamplesBuffer
<!--Kit: Media Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @wang-haizhou6-->
<!--Designer: @HmQQQ-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=9a1fef0e227e533c9fc7f1d7af66decbf28819cc translatedAt=2026-11-25T13:40:11.338Z pushedAt=2026-11-26T12:24:23.403Z nl=1 -->

```c
typedef struct OH_AVSamplesBuffer OH_AVSamplesBuffer
```

## Overview

Describes the input data of the LowPowerAVSink. After receiving the **DataNeeded** callback, the app must pack data into an **OH_AVSamplesBuffer** instance and pass it to the corresponding LowPowerAVSink.

**Since**: 20

**Related module**: [AVSinkBase](capi-avsinkbase.md)

**Header file**: [lowpower_avsink_base.h](capi-lowpower-avsink-base-h.md)

