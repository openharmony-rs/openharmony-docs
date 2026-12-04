# MissionCallback (System API)

```TypeScript
export interface MissionCallback
```

MissionCallback registered by app.

**Since:** 9

<!--Device-unnamed-export interface MissionCallback--><!--Device-unnamed-export interface MissionCallback-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Mission

**System API:** This is a system API.

## notifyMissionsChanged

```TypeScript
notifyMissionsChanged: NotifyMissionsChangedCallback
```

Called by system when mission changed.

**Type:** [NotifyMissionsChangedCallback](arkts-ability-notifymissionschangedcallback-t-sys.md)

**Since:** 9

**Required permissions:** ohos.permission.MANAGE_MISSIONS

**Model restriction:** This API can be used only in the stage model.

<!--Device-MissionCallback-notifyMissionsChanged: NotifyMissionsChangedCallback--><!--Device-MissionCallback-notifyMissionsChanged: NotifyMissionsChangedCallback-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Mission

**System API:** This is a system API.

## notifyNetDisconnect

```TypeScript
notifyNetDisconnect: NotifyNetDisconnectCallback
```

Called by system when network disconnect.

**Type:** [NotifyNetDisconnectCallback](arkts-ability-notifynetdisconnectcallback-t-sys.md)

**Since:** 9

**Required permissions:** ohos.permission.MANAGE_MISSIONS

**Model restriction:** This API can be used only in the stage model.

<!--Device-MissionCallback-notifyNetDisconnect: NotifyNetDisconnectCallback--><!--Device-MissionCallback-notifyNetDisconnect: NotifyNetDisconnectCallback-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Mission

**System API:** This is a system API.

## notifySnapshot

```TypeScript
notifySnapshot: NotifySnapshotCallback
```

Called by the system when a snapshot changes. The snapshot refers to a snapshot of the current UI state of the task. This is used in multi-device collaboration scenarios to listen for remote device task UI state changes, such as task switching, task recovery, and multi-screen collaboration UI synchronization.

**Type:** [NotifySnapshotCallback](arkts-ability-notifysnapshotcallback-t-sys.md)

**Since:** 9

**Required permissions:** ohos.permission.MANAGE_MISSIONS

**Model restriction:** This API can be used only in the stage model.

<!--Device-MissionCallback-notifySnapshot: NotifySnapshotCallback--><!--Device-MissionCallback-notifySnapshot: NotifySnapshotCallback-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Mission

**System API:** This is a system API.
