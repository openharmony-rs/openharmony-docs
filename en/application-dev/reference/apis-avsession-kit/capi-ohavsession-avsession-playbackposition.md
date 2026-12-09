# AVSession_PlaybackPosition
<!--Kit: AVSession Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @gcw_7KSyM10J; @devil_red-->
<!--Designer: @gcw_7KSyM10J-->
<!--Tester: @chenmingxi1_huawei-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=6db95933f92c36be892f64316b822565946ecf49 translatedAt=2026-11-30T13:04:57.231Z pushedAt=2026-12-03T09:04:18.166Z nl=1 -->

```c
typedef struct AVSession_PlaybackPosition {...} AVSession_PlaybackPosition
```

## Overview

The struct describes the information related to the playback position.

**Since**: 13

**Related module**: [OHAVSession](capi-ohavsession.md)

**Header file**: [native_avplaybackstate.h](capi-native-avplaybackstate-h.md)

## Summary

### Member Variables

| Name| Description|
| -- | -- |
| int64_t elapsedTime | Elapsed time, in milliseconds. |
| int64_t updateTime | Updated time, in milliseconds. |


