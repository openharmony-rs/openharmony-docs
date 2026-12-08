# ChildProcess
<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @SKY2001-->
<!--Designer: @jsjzju-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=b33c416f2dabc1fc4149b71a7ef553e301b3c3cc translatedAt=2026-12-07T02:22:45.064Z pushedAt=2026-12-07T03:35:38.748Z nl=1 -->

## Overview

The module provides APIs to manage child processes. You can call the APIs to create a native child process and establish an IPC channel between the parent and child processes to implement multi-process application development.

The created child process does not support the UI or the calling of context-related APIs. A maximum of 512 child processes can be started through this module and [childProcessManager](js-apis-app-ability-childProcessManager.md), and the child processes started by childProcessManager in SELF_FORK mode are not counted toward the total.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Since**: 12

## Files

| Name| Description|
| -- | -- |
| [native_child_process.h](capi-native-child-process-h.md) | Declares the APIs used to create a native child process and establish an IPC channel between the main process and child process.<br>File to include: <AbilityKit/native_child_process.h><br>Library: libchild_process.so|
