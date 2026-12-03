# Overview of Concurrency in Continuous Tasks
<!--Kit: ArkTS-->
<!--Subsystem: CommonLibrary-->
<!--Owner: @huanghello-->
<!--Designer: @weng-changcheng-->
<!--Tester: @kirl75; @zsw_zhushiwei-->
<!--Adviser: @k1ngqaquuu-->
<!-- md-trans-meta sourceCommit=568280b719969ec222a813f9d3858458ed2f1e04 translatedAt=2026-12-01T04:15:45.395Z pushedAt=2026-12-03T06:38:10.596Z nl=1 -->

During the implementation of application service logic, tasks that require extended and irregular execution periods are known as continuous tasks. Executing continuous tasks in the UI main thread may block the thread's normal operations, leading to performance issues such as freezing and frame loss, which degrade user experience. Therefore, it is common practice to run these independent continuous tasks in separate child threads.

The following describes typical service scenarios for continuous tasks.


| Service Scenario| Description| 
| -------- | -------- |
| Periodic sensor data collection| Regularly collecting data of sensors (such as location and speed) that run continuously throughout the application's operation without interruption.| 
| Listening for socket port information| Continuously monitoring socket data and responding to it at irregular intervals.| 

The above business scenarios are all independent long-time tasks with long execution cycles and simple interaction with the outside. After dispatching these tasks to background threads, the execution results can be obtained as needed. Using [TaskPool](taskpool-introduction.md) can simplify development workload, avoid an excessive number of threads and managing complex lifecycles. Developers only need to place the above independent long-time tasks into the [TaskPool](taskpool-introduction.md) queue and wait for the results.
