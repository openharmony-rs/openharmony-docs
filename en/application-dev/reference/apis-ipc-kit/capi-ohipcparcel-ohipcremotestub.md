# OHIPCRemoteStub
<!--Kit: IPC Kit-->
<!--Subsystem: Communication-->
<!--Owner: @xdx19211@luodonghui0157-->
<!--Designer: @zhaopeng_gitee-->
<!--Tester: @maxiaorong-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=60e616eb84dc5ae1b6f10cbec743942e964e1486 translatedAt=2026-11-25T13:26:35.970Z pushedAt=2026-11-26T12:24:23.351Z nl=1 -->

```c
typedef struct OHIPCRemoteStub OHIPCRemoteStub
```

## Overview

Defines an IPC remote service object. This struct is used to represent a remote service on the server. As the server entity in IPC, it processes requests from the client and implements cross-process communication. **OHIPCRemoteStub** is a core struct provided by IPC Kit. It simplifies the IPC service development process and provides a unified request processing mechanism, helping you quickly implement cross-process communication capabilities.

**System capability:** SystemCapability.Communication.IPC.Core

**Since**: 12

**Related module**: [OHIPCParcel](capi-ohipcparcel.md)

**Header file**: [ipc_cparcel.h](capi-ipc-cparcel-h.md)
