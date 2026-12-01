# OHIPCParcel

<!--Kit: IPC Kit-->
<!--Subsystem: Communication-->
<!--Owner: @xdx19211@luodonghui0157-->
<!--Designer: @zhaopeng_gitee-->
<!--Tester: @maxiaorong-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=60e616eb84dc5ae1b6f10cbec743942e964e1486 translatedAt=2026-11-25T13:25:32.063Z pushedAt=2026-11-26T12:24:23.348Z nl=1 -->

```C
typedef struct OHIPCParcel OHIPCParcel
```

## Overview

IPC serialization object used to serialize and deserialize data in cross-process communication. This object must be created and destroyed through related functions. Developers must follow the lifecycle management specifications of the object to properly manage memory resources.

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Related module**: [OHIPCParcel](capi-ohipcparcel.md)

**Header file**: [ipc_cparcel.h](capi-ipc-cparcel-h.md)
