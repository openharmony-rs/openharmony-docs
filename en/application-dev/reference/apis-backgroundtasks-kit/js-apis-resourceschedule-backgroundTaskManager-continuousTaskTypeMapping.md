# Main Type and Subtype Mapping of Continuous Tasks

<!--Kit: Background Tasks Kit-->
<!--Subsystem: ResourceSchedule-->
<!--Owner: @xufu7-->
<!--Designer: @zhouben25-->
<!--Tester: @leetestnady-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=567c2cc4fb3dad1a769143f8a87635ebad74f77b translatedAt=2026-12-03T10:53:34.388Z pushedAt=2026-12-04T02:21:36.645Z nl=1 -->

The continuous task main type [BackgroundTaskMode](js-apis-resourceschedule-backgroundTaskManager.md#backgroundtaskmode21) indicates the service type of a continuous task running in the background. The continuous task subtype [BackgroundTaskSubmode](js-apis-resourceschedule-backgroundTaskManager.md#backgroundtasksubmode21) is used to further distinguish the notification presentation form or classify the scenario under the same main type. When requesting or updating a continuous task, the main type and subtype must be used together.

| Continuous Task Main Type | Continuous Task Subtype  |
| --------------------------------- | ----------------------------------- |
| MODE_DATA_TRANSFER                | SUBMODE_LIVE_VIEW_NOTIFICATION      |
| MODE_AUDIO_PLAYBACK               | SUBMODE_NORMAL_NOTIFICATION         |
| MODE_AUDIO_RECORDING              | SUBMODE_NORMAL_NOTIFICATION         |
| MODE_LOCATION                     | SUBMODE_NORMAL_NOTIFICATION         |
| MODE_BLUETOOTH_INTERACTION        | SUBMODE_NORMAL_NOTIFICATION <br/>SUBMODE_CAR_KEY_NORMAL_NOTIFICATION         |
| MODE_MULTI_DEVICE_CONNECTION      | SUBMODE_NORMAL_NOTIFICATION         |
| MODE_VOIP                         | SUBMODE_NORMAL_NOTIFICATION         |
| MODE_TASK_KEEPING                 | SUBMODE_NORMAL_NOTIFICATION         |
| MODE_AV_PLAYBACK_AND_RECORD  | SUBMODE_AUDIO_PLAYBACK_NORMAL_NOTIFICATION<br/>SUBMODE_AVSESSION_AUDIO_PLAYBACK<br/>SUBMODE_AUDIO_RECORD_NORMAL_NOTIFICATION<br/>SUBMODE_SCREEN_RECORD_NORMAL_NOTIFICATION<br/>SUBMODE_VOICE_CHAT_NORMAL_NOTIFICATION  |
| MODE_SPECIAL_SCENARIO_PROCESSING  | SUBMODE_MEDIA_PROCESS_NORMAL_NOTIFICATION <br/>SUBMODE_VIDEO_BROADCAST_NORMAL_NOTIFICATION  <br/>SUBMODE_WORK_OUT_NORMAL_NOTIFICATION |
| MODE_NEARLINK                   | SUBMODE_NORMAL_NOTIFICATION         |
| MODE_USB_CONNECTION             | SUBMODE_NORMAL_NOTIFICATION         |
