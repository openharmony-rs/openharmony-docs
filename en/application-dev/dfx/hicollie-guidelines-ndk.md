# Using HiCollie to Detect Service Thread Stuck and Jank Events (C/C++)
<!--Kit: Performance Analysis Kit-->
<!--Subsystem: HiviewDFX-->
<!--Owner: @Chenyufan466765692-->
<!--Designer: @peterhuangyu-->
<!--Tester: @gcw_KuLfPSbe-->
<!--Adviser: @jinqiuheng-->
<!-- md-trans-meta sourceCommit=9fe598f38881c8f27b5e7f28116a9c254c9a6b11 translatedAt=2026-12-02T02:19:33.675Z nl=1 -->

## Overview

[Application freeze (AppFreeze)](appfreeze-guidelines.md) means that an application does not respond to user operations (for example, clicking) for a specified period of time. This topic describes the capabilities provided by the HiCollie module for detecting service thread stuck and jank events and reporting stuck events.

## Availability APIs

| API| Description|
| -------- | -------- |
| OH_HiCollie_Init_StuckDetection | Registers a periodic detection task for app service thread hang. You need to implement a callback function for timed detection of service thread hang.<br/>Default detection time: reports the BUSSINESS_THREAD_BLOCK_3S alarm event at 3s, and reports the BUSSINESS_THREAD_BLOCK_6S hang event at 6s.<br/>**Note:** Use this API in a non-main thread. |
| OH_HiCollie_Init_StuckDetectionWithTimeout | Registers a periodic detection task for app service thread hang. You need to implement a callback function for timed detection of service thread hang.<br/>You can set the hang detection time. The configurable range is [3, 15], in seconds.<br/>**Note:**<br/>- Use this API in a non-main thread.<br/>- This API is supported since API version 18. |
| OH_HiCollie_Init_JankDetection | Registers a callback function for app service thread jank detection.<br/>The thread jank monitoring feature requires you to implement two jank detection callback functions, which are placed before and after the service thread processes events. They serve as instrumentation functions to monitor the execution of service thread event processing.<br/>**Note:** Use this API in a non-main thread. |
| OH_HiCollie_Report | Reports an app service thread hang event, generates a hang fault log, and helps locate app hang issues.<br/>First, call OH_HiCollie_Init_StuckDetection or OH_HiCollie_Init_StuckDetectionWithTimeout to initialize the detection task.<br/>If the task times out, call OH_HiCollie_Report based on the business logic to report the hang event.<br/>**Note:**<br/>- Use this API in a non-main thread.<br/>- This API takes effect only for [release version apps](performance-analysis-kit-terminology.md#applications-of-the-release-version), not for [debug version apps](performance-analysis-kit-terminology.md#applications-of-the-debug-version). |
| OH_HiCollie_ReportInputBlock | Reports an app input unresponsive event, generates a hang fault log, and helps locate app hang issues. On PC or tablet devices, a dialog box also appears, prompting the user to continue waiting or close the app. On other devices, no dialog box appears. The following two approaches are recommended for using this API.<br/>Approach 1 (recommended): Use it together with OH_HiCollie_Report, OH_HiCollie_Init_StuckDetection, or OH_HiCollie_Init_StuckDetectionWithTimeout. The service thread periodically detects its own hang status through the above APIs. When the service thread is hung and an input event (such as a screen tap, mouse click, or keyboard input) occurs, call OH_HiCollie_ReportInputBlock.<br/>Approach 2: If the service thread can detect its own hang status without using OH_HiCollie_Report, OH_HiCollie_Init_StuckDetection, or OH_HiCollie_Init_StuckDetectionWithTimeout, call OH_HiCollie_ReportInputBlock based on the combination of the service thread hang status and input events.<br/>**Note:**<br/>- This API can be used in the main thread. For example, when an input event needs to pass through the main thread before being encapsulated and forwarded to the service thread for processing, you can maintain a status flag when the service thread is hung. The main thread then calls this API based on the service thread hang status flag and the input event.<br/>- This API takes effect only for [release version apps](performance-analysis-kit-terminology.md#applications-of-the-release-version), not for [debug version apps](performance-analysis-kit-terminology.md#applications-of-the-debug-version).<br/>- This API is supported since API version 24. |
| OH_HiCollie_SetFreezeCallback | Sets the freeze callback into the system. The system calls this function when a freeze event occurs.<br/>**Note:** This API is supported since API version 24. |
| OH_HiCollie_AssociateProcessReport | Actively reports a process freeze event. This generates an [app execution timeout event](hiappevent-watcher-apphicollie-events.md).<br/>**Note:** This API is supported since API version 24. |

For details about how to use the APIs (such as parameter usage restrictions and value ranges), see [HiCollie](../reference/apis-performance-analysis-kit/capi-hicollie-h.md).

## Detection Principles

1. For details about the fault specifications of service thread jank events detected by **OH_HiCollie_Init_JankDetection**, see [Main Thread Jank Event Detection Principles](hiappevent-watcher-mainthreadjank-events.md#detection-principles).

2. Service thread stuck events:

   (1) Principles of **OH_HiCollie_Init_StuckDetection**: The watchdog thread of the app periodically performs activation detection on service threads. If the activation detection is not executed for more than 3 seconds, a BUSSINESS_THREAD_BLOCK_3S thread alarm event is reported. If it remains unexecuted for more than 6 seconds, a BUSSINESS_THREAD_BLOCK_6S thread hang event is reported. The two events are matched according to system rules to generate an appfreeze fault log.

   (2) Principles of **OH_HiCollie_Init_StuckDetectionWithTimeout**: The watchdog thread of the app periodically performs activation detection on service threads. If the activation detection is not executed for more than the **stuckTimeout** duration, a BUSSINESS_THREAD_BLOCK_3S alarm event is reported. If it remains unexecuted for more than **stuckTimeout \* 2**, a BUSSINESS_THREAD_BLOCK_6S thread hang event is reported. The two events are matched to generate an appfreeze fault log.

> **NOTE**
>
> When you install and start an app by clicking the **Debug** button in DevEco Studio, the timeout detection mechanism of the current project is automatically disabled. This prevents timeout detection from interfering with your debugging process.

## Log Specifications

1. The fault log file of the service thread stuck event starts with **appfreeze-** and is generated in **Device/data/log/faultlog/faultlogger/**. The log files are named in the format of **appfreeze-application bundle name-application UID-time (milliseconds)**. For details, see [AppFreeze Log Specifications](appfreeze-guidelines.md#log-specifications).

2. For details about the log specifications of **OH_HiCollie_Init_StuckDetection**, see [main thread jank event log specifications](apptask-timeout-guidelines.md#log-specifications).

## How to Develop

The following demonstrates how to add a button to an app and click the button to call HiCollie NDK APIs.

1. Create a native C++ project in DevEco Studio. The directory structure is as follows:

   ```yml
   entry:
     src:
       main:
         cpp:
           types:
             libentry:
               - Index.d.ts
           - CMakeLists.txt
           - napi_init.cpp
         ets:
           entryability:
             - EntryAbility.ets
           pages:
             - Index.ets
   ```

2. Edit the **entry > src > main > cpp > CMakeLists.txt** file in the project to add source files and dynamic libraries:

   <!-- @[hicollie_cmake_code](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/CMakeLists.txt) -->
   
   ``` Text
   # Link the dynamic libraries required for NAPI, log output, and jank detection.
   target_link_libraries(entry PUBLIC libace_napi.z.so libhilog_ndk.z.so libohhicollie.so)
   ```

3. Edit the **entry > src > main > cpp > napi_init.cpp** file in the project, import the dependent files, and define **LOG_TAG**. The following code steps are used to simulate stuck and jank scenarios. Use the code based on your service requirements. The sample code is as follows:

   - Starting from API version 12, **app thread jank detection** is supported: **OH_HiCollie_Init_JankDetection**. The sample code is as follows:

     1. Import the required files and define **LOG_TAG**.

        <!-- @[hicollie_NapiInit_JankDetection_Inc](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        #include <thread>
        #include <string>
        #include <unistd.h>
        #include "napi/native_api.h"
        #include "hilog/log.h"
        #include "hicollie/hicollie.h"
        // ...
        #undef LOG_TAG
        #define LOG_TAG "JankTest"
        ```

     2. Define the callback function objects.

        <!-- @[hicollie_NapiInit_JankDetection_BeginEnd_Func](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        // Define two callback function objects.
        static OH_HiCollie_BeginFunc beginFunc_;
        static OH_HiCollie_EndFunc endFunc_;
        ```

     3. Define callback functions for monitoring app display start and end.

        <!-- @[hicollie_NapiInit_JankDetection_Init_BeginEnd_Func](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        // Delay after thread startup, in seconds.
        constexpr int INIT_DELAY_SECONDS = 1;
        // Define callback functions for monitoring app display start and end.
        void InitBeginFunc(const char* eventName)
        {
            std::string str(eventName);
            OH_LOG_INFO(LogType::LOG_APP, "InitBeginFunc eventName: %{public}s", str.c_str());
        }
        void InitEndFunc(const char* eventName)
        {
            std::string str(eventName);
            OH_LOG_INFO(LogType::LOG_APP, "OH_HiCollie_EndFunc eventName: %{public}s", str.c_str());
        }
        
        void StartDelayTimer()
        {
            // Wait for 1s.
            std::chrono::seconds delay(INIT_DELAY_SECONDS);
            OH_LOG_INFO(LogType::LOG_APP, "OH_HiCollie_Init_JankDetection delay before");
            std::this_thread::sleep_for(delay);
            OH_LOG_INFO(LogType::LOG_APP, "OH_HiCollie_Init_JankDetection delay after");
        }
        ```

     4. Define the callback function for the child thread.

        <!-- @[hicollie_NapiInit_JankDetection_Test](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        // Number of jank detection iterations.
        constexpr int JANK_DETECTION_LOOP_COUNT = 3;
        // Execution duration of each simulated task, in milliseconds.
        constexpr int JANK_TASK_DURATION_MS = 350;
        // Conversion factor from milliseconds to microseconds (1 ms = 1000 us).
        constexpr int MICROSECONDS_PER_MILLISECOND = 1000;
        // Define the sub-thread callback function.
        void TestJankDetection()
        {
            // Initialize the callback parameters.
            beginFunc_ = InitBeginFunc;
            endFunc_ = InitEndFunc;
            HiCollie_DetectionParam param {0};
            // Initialize the thread jank detection function.
            int initResult = OH_HiCollie_Init_JankDetection(&beginFunc_, &endFunc_, param);
            // Set the thread to be not detected within 1s after being started.
            StartDelayTimer();
            // Success result: 0
            OH_LOG_INFO(LogType::LOG_APP, "OH_HiCollie_Init_JankDetection: %{public}d", initResult);
            int count = 0;
            while (count < JANK_DETECTION_LOOP_COUNT) {
                // Set the callback used to record the start time of the processing event.
                beginFunc_("TestBegin");
                // Simulate a thread jank event by putting the thread to sleep for 350 ms.
                usleep(JANK_TASK_DURATION_MS * MICROSECONDS_PER_MILLISECOND);
                // Set the callback used to record the end time of the processing event.
                endFunc_("TestEnd");
                count++;
            }
        }
        
        static napi_value TestHiCollieJankNdk(napi_env env, napi_callback_info info)
        {
            // Create a subthread.
            std::thread threadObj(TestJankDetection);
            // Execute the TestJankDetection task.
            threadObj.join();
            return 0;
        }
        ```

     5. Define the initialization function.

        <!-- @[hicollie_NapiInit_JankDetection_Init](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        EXTERN_C_START
        static napi_value Init(napi_env env, napi_value exports)
        {
            napi_property_descriptor desc[] = {
                { "testHiCollieJankNdk", nullptr, TestHiCollieJankNdk, nullptr, nullptr, nullptr, napi_default, nullptr },
                // ...
            };
            napi_define_properties(env, exports, sizeof(desc) / sizeof(desc[0]), desc);
            return exports;
        }
        EXTERN_C_END
        ```

     6. Define **demoModule**.

        <!-- @[hicollie_NapiInit_demoModule](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        static napi_module demoModule = {
            .nm_version = 1,
            .nm_flags = 0,
            .nm_filename = nullptr,
            .nm_register_func = Init,
            .nm_modname = "entry",
            .nm_priv = ((void*)0),
            .reserved = { 0 },
        };
        
        extern "C" __attribute__((constructor)) void RegisterEntryModule(void)
        {
            napi_module_register(&demoModule);
        }
        ```

   - Starting from API version 12, **app thread hang detection** is supported: **OH_HiCollie_Init_StuckDetection**. The sample code is as follows:

     1. Import the required files and define **LOG_TAG**.

        <!-- @[hicollie_NapiInit_StuckDetection_Inc](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        #include <thread>
        #include <string>
        #include <unistd.h>
        #include "napi/native_api.h"
        #include "hilog/log.h"
        #include "hicollie/hicollie.h"
        #include <atomic>
        // ...
        #undef LOG_TAG
        #define LOG_TAG "StuckTest"
        ```

     2. Define the blocking duration and set flags for the app thread task execution status and hang event reporting.

        <!-- @[hicollie_NapiInit_StuckDetection_BlockTime_Flag](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        // Customize the blocking time (unit: s) to simulate a stuck scenario.
        const int64_t BLOCK_TIME = 3;
        // ...
        // Set the task execution status flag of the application thread. The value true indicates the thread is normal and the value false indicates the thread is stuck.
        std::shared_ptr<std::atomic<bool>> appThreadIsAlive_ = std::make_shared<std::atomic<bool>>(true);
        // Set the flag for reporting the application thread stuck event.
        std::shared_ptr<std::atomic<bool>> isSixSecondEvent_ = std::make_shared<std::atomic<bool>>(false);
        ```

     3. Define the event reporting function, timeout setting function, and periodic detection task.

        <!-- @[hicollie_NapiInit_StuckDetection_Report_Set_Timer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        void ReportEvent()
        {
            bool temp = isSixSecondEvent_->load();
            int reportResult = OH_HiCollie_Report(&temp);
            // Success result: 0
            OH_LOG_INFO(LogType::LOG_APP, "OH_HiCollie_Report: %{public}d, isSixSecondEvent: %{public}d",
                reportResult, isSixSecondEvent_->load());
            isSixSecondEvent_->store(temp);
        }
        
        void SetTimeout()
        {
            int64_t now = std::chrono::duration_cast<std::chrono::milliseconds>(
                std::chrono::system_clock::now().time_since_epoch()).count();
            sleep(BLOCK_TIME);
            int64_t currentTime = std::chrono::duration_cast<std::chrono::milliseconds>(
                std::chrono::system_clock::now().time_since_epoch()).count();
            if (currentTime - now < BLOCK_TIME) {
                appThreadIsAlive_->store(true);
                return;
            }
            appThreadIsAlive_->store(false);
        }
        
        // You can customize periodic detection tasks.
        void Timer()
        {
            // Check whether the application thread runs properly every 3 seconds.
            if (appThreadIsAlive_->load()) {
                OH_LOG_INFO(LogType::LOG_APP, "Check appThread isAlive.");
                // Update appThreadIsAlive_. The value true indicates that the application thread runs properly.
                appThreadIsAlive_->store(false);
                // Simulate a timeout scenario.
                SetTimeout();
                return;
            }
            ReportEvent();
        }
        ```

     4. Define the callback function for the child thread.

        <!-- @[hicollie_NapiInit_StuckDetection_Test](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        // Define the sub-thread callback function.
        void InitStuckDetection()
        {
            // Initialize the thread stuck detection function.
            int initResult = OH_HiCollie_Init_StuckDetection(Timer);
            // Success result: 0
            OH_LOG_INFO(LogType::LOG_APP, "OH_HiCollie_Init_StuckDetection: %{public}d", initResult);
        }
        
        static napi_value TestHiCollieStuckNdk(napi_env env, napi_callback_info info)
        {
            // Create a subthread.
            std::thread threadObj(InitStuckDetection);
            // Execute a task.
            threadObj.join();
            return 0;
        }
        ```

     5. Define the initialization function.

        <!-- @[hicollie_NapiInit_StuckDetection_Init](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        EXTERN_C_START
        static napi_value Init(napi_env env, napi_value exports)
        {
            napi_property_descriptor desc[] = {
                // ...
                { "testHiCollieStuckNdk", nullptr, TestHiCollieStuckNdk, nullptr, nullptr, nullptr, napi_default, nullptr },
                // ...
                // ...
            };
            napi_define_properties(env, exports, sizeof(desc) / sizeof(desc[0]), desc);
            return exports;
        }
        EXTERN_C_END
        ```

     6. Define **demoModule**.

        <!-- @[hicollie_NapiInit_demoModule](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        static napi_module demoModule = {
            .nm_version = 1,
            .nm_flags = 0,
            .nm_filename = nullptr,
            .nm_register_func = Init,
            .nm_modname = "entry",
            .nm_priv = ((void*)0),
            .reserved = { 0 },
        };
        
        extern "C" __attribute__((constructor)) void RegisterEntryModule(void)
        {
            napi_module_register(&demoModule);
        }
        ```

   - Starting from API version 18, **app thread hang detection with a custom detection duration** is supported: **OH_HiCollie_Init_StuckDetectionWithTimeout**. The sample code is as follows:

     1. Import the required files and define **LOG_TAG**.

        <!-- @[hicollie_NapiInit_StuckDetectionWithTimeout_Inc](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        #include <thread>
        #include <string>
        #include <unistd.h>
        #include "napi/native_api.h"
        #include "hilog/log.h"
        #include "hicollie/hicollie.h"
        // ...
        #undef LOG_TAG
        #define LOG_TAG "StuckTest"
        ```

     2. Define the blocking duration and set flags for the app thread task execution status and hang event reporting.

        <!-- @[hicollie_NapiInit_StuckDetectionWithTimeout_BlockTime_Flag](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        // Customize the blocking time (unit: s) to simulate a stuck scenario.
        // ...
        const int64_t BLOCK_TIME2 = 5;
        // Set the task execution status flag of the application thread. The value true indicates the thread is normal and the value false indicates the thread is stuck.
        std::shared_ptr<std::atomic<bool>> appThreadIsAlive_ = std::make_shared<std::atomic<bool>>(true);
        // Set the flag for reporting the application thread stuck event.
        std::shared_ptr<std::atomic<bool>> isSixSecondEvent_ = std::make_shared<std::atomic<bool>>(false);
        ```

     3. Define the event reporting function, timeout setting function, and periodic detection task.

        <!-- @[hicollie_NapiInit_StuckDetectionWithTimeout_Report_Set_Timer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        void ReportEvent2()
        {
            bool temp = isSixSecondEvent_->load();
            int reportResult = OH_HiCollie_Report(&temp);
            // Success result: 0
            OH_LOG_INFO(LogType::LOG_APP, "OH_HiCollie_Report: %{public}d, isSixSecondEvent: %{public}d",
                reportResult, isSixSecondEvent_->load());
            isSixSecondEvent_->store(temp);
        }
        
        void SetTimeout2()
        {
            int64_t now = std::chrono::duration_cast<std::chrono::milliseconds>(
                std::chrono::system_clock::now().time_since_epoch()).count();
            sleep(BLOCK_TIME2);
            int64_t currentTime = std::chrono::duration_cast<std::chrono::milliseconds>(
                std::chrono::system_clock::now().time_since_epoch()).count();
            if (currentTime - now < BLOCK_TIME2) {
                appThreadIsAlive_->store(true);
                return;
            }
            appThreadIsAlive_->store(false);
        }
        
        // You can customize periodic detection tasks.
        void Timer2()
        {
            // Check whether the app is executing tasks normally every 5s.
            if (appThreadIsAlive_->load()) {
                OH_LOG_INFO(LogType::LOG_APP, "Check appThread isAlive.");
                // Update appThreadIsAlive_. The value true indicates that the application thread runs properly.
                appThreadIsAlive_->store(false);
                // Simulate a timeout scenario.
                SetTimeout2();
                return;
            }
            ReportEvent2();
        }
        ```

     4. Define the callback function for the child thread.

        <!-- @[hicollie_NapiInit_StuckDetectionWithTimeout_Test](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        // Hang detection threshold, in seconds. Value range: [3, 15].
        constexpr int STUCK_DETECTION_TIMEOUT_SECONDS = 5;
        // Define the sub-thread callback function.
        void InitStuckDetectionWithTimeout()
        {
            // Initialize the thread stuck detection function.
            int initResult = OH_HiCollie_Init_StuckDetectionWithTimeout(Timer2, STUCK_DETECTION_TIMEOUT_SECONDS);
            // Success result: 0
            OH_LOG_INFO(LogType::LOG_APP, "OH_HiCollie_Init_StuckDetectionWithTimeout: %{public}d", initResult);
        }
        
        static napi_value TestHiCollieStuckWithTimeoutNdk(napi_env env, napi_callback_info info)
        {
            // Create a subthread.
            std::thread threadObj(InitStuckDetectionWithTimeout);
            // Execute a task.
            threadObj.join();
            return 0;
        }
        ```

     5. Define the initialization function.

        <!-- @[hicollie_NapiInit_StuckDetectionWithTimeout_Init](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        EXTERN_C_START
        static napi_value Init(napi_env env, napi_value exports)
        {
            napi_property_descriptor desc[] = {
                // ...
                { "testHiCollieStuckWithTimeoutNdk", nullptr, TestHiCollieStuckWithTimeoutNdk, nullptr, nullptr, nullptr,
                    napi_default, nullptr },
                // ...
            };
            napi_define_properties(env, exports, sizeof(desc) / sizeof(desc[0]), desc);
            return exports;
        }
        EXTERN_C_END
        ```

     6. Define **demoModule**.

        <!-- @[hicollie_NapiInit_demoModule](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        static napi_module demoModule = {
            .nm_version = 1,
            .nm_flags = 0,
            .nm_filename = nullptr,
            .nm_register_func = Init,
            .nm_modname = "entry",
            .nm_priv = ((void*)0),
            .reserved = { 0 },
        };
        
        extern "C" __attribute__((constructor)) void RegisterEntryModule(void)
        {
            napi_module_register(&demoModule);
        }
        ```

   - Starting from API version 24, **app thread hang detection with proactive reporting of input unresponsiveness faults** is supported: **OH_HiCollie_ReportInputBlock**. The sample code is as follows:

     1. Import the required files and define **LOG_TAG**.

        <!-- @[hicollie_NapiInit_InputBlock_Inc](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        #include <thread>
        #include <string>
        #include <unistd.h>
        #include "napi/native_api.h"
        #include "hilog/log.h"
        #include "hicollie/hicollie.h"
        #include <atomic>
        // ...
        #undef LOG_TAG
        #define LOG_TAG "StuckTest"
        ```

     2. Define the blocking duration and set flags for the app thread task execution status and hang event reporting.

        <!-- @[hicollie_NapiInit_InputBlock_BlockTime_Flag](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        // Customize the blocking time (unit: s) to simulate a stuck scenario.
        const int64_t BLOCK_TIME = 3;
        // ...
        // Set the task execution status flag of the application thread. The value true indicates the thread is normal and the value false indicates the thread is stuck.
        std::shared_ptr<std::atomic<bool>> appThreadIsAlive_ = std::make_shared<std::atomic<bool>>(true);
        // Set the flag for reporting the application thread stuck event.
        std::shared_ptr<std::atomic<bool>> isSixSecondEvent_ = std::make_shared<std::atomic<bool>>(false);
        ```

     3. Define the event reporting function, timeout setting function, and periodic detection task.

        <!-- @[hicollie_NapiInit_InputBlock_Report_Set_Timer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        void ReportEvent()
        {
            bool temp = isSixSecondEvent_->load();
            int reportResult = OH_HiCollie_Report(&temp);
            // Success result: 0
            OH_LOG_INFO(LogType::LOG_APP, "OH_HiCollie_Report: %{public}d, isSixSecondEvent: %{public}d",
                reportResult, isSixSecondEvent_->load());
            isSixSecondEvent_->store(temp);
        }
        
        void SetTimeout()
        {
            int64_t now = std::chrono::duration_cast<std::chrono::milliseconds>(
                std::chrono::system_clock::now().time_since_epoch()).count();
            sleep(BLOCK_TIME);
            int64_t currentTime = std::chrono::duration_cast<std::chrono::milliseconds>(
                std::chrono::system_clock::now().time_since_epoch()).count();
            if (currentTime - now < BLOCK_TIME) {
                appThreadIsAlive_->store(true);
                return;
            }
            appThreadIsAlive_->store(false);
        }
        
        // You can customize periodic detection tasks.
        void Timer()
        {
            // Check whether the application thread runs properly every 3 seconds.
            if (appThreadIsAlive_->load()) {
                OH_LOG_INFO(LogType::LOG_APP, "Check appThread isAlive.");
                // Update appThreadIsAlive_. The value true indicates that the application thread runs properly.
                appThreadIsAlive_->store(false);
                // Simulate a timeout scenario.
                SetTimeout();
                return;
            }
            ReportEvent();
        }
        
        ```

     4. Define the callback function for the child thread.

        <!-- @[hicollie_NapiInit_InputBlock_Test](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        // Define the sub-thread callback function.
        void InitStuckDetection()
        {
            // Initialize the thread stuck detection function.
            int initResult = OH_HiCollie_Init_StuckDetection(Timer);
            // Success result: 0
            OH_LOG_INFO(LogType::LOG_APP, "OH_HiCollie_Init_StuckDetection: %{public}d", initResult);
        }
        
        static napi_value TestHiCollieStuckNdk(napi_env env, napi_callback_info info)
        {
            // Create a subthread.
            std::thread threadObj(InitStuckDetection);
            // Execute a task.
            threadObj.join();
            return 0;
        }
        
        static napi_value TestHiCollieInputBlock(napi_env env, napi_callback_info info)
        {
            // The sub-thread is not hung, and no report is made.
            if (appThreadIsAlive_->load()) {
                return 0;
            }
            OH_HiCollie_ReportInputBlock();
            return 0;
        }
        ```

     5. Define the initialization function.

        <!-- @[hicollie_NapiInit_InputBlock_Init](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        EXTERN_C_START
        static napi_value Init(napi_env env, napi_value exports)
        {
            napi_property_descriptor desc[] = {
                // ...
                { "testHiCollieStuckNdk", nullptr, TestHiCollieStuckNdk, nullptr, nullptr, nullptr, napi_default, nullptr },
                { "testHiCollieInputBlock", nullptr, TestHiCollieInputBlock, nullptr, nullptr, nullptr, napi_default, nullptr },
                // ...
            };
            napi_define_properties(env, exports, sizeof(desc) / sizeof(desc[0]), desc);
            return exports;
        }
        EXTERN_C_END
        ```

     6. Define **demoModule**.

        <!-- @[hicollie_NapiInit_demoModule](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        static napi_module demoModule = {
            .nm_version = 1,
            .nm_flags = 0,
            .nm_filename = nullptr,
            .nm_register_func = Init,
            .nm_modname = "entry",
            .nm_priv = ((void*)0),
            .reserved = { 0 },
        };
        
        extern "C" __attribute__((constructor)) void RegisterEntryModule(void)
        {
            napi_module_register(&demoModule);
        }
        ```

   - Starting from API version 24, **app thread hang detection with custom log generation by third-party frameworks** is supported: **OH_HiCollie_SetFreezeCallback** and **OH_HiCollie_AssociateProcessReport**. The sample code is as follows:

     1. Import the required files and define **LOG_TAG**.

        <!-- @[hicollie_NapiInit_Callback_Inc](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        #include <thread>
        #include <string>
        #include <unistd.h>
        #include "napi/native_api.h"
        #include "hilog/log.h"
        #include "hicollie/hicollie.h"
        // ...
        #undef LOG_TAG
        #define LOG_TAG "StuckTest"
        ```

     2. Define the user callback, freeze callback, and event reporting function.

        <!-- @[hicollie_NapiInit_Callback_Test](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        static size_t UserCall(OH_HiCollie_Freeze_Type type, void* buffer, size_t size)
        {
            std::string source("Freeze is happened");
            if (type == OH_THREAD_BLOCK_3S) {
                source += ":block 3s";
            } else if (type == OH_THREAD_BLOCK_6S) {
                source += ":block 6s";
            } else {
                source += ":other block";
            }
            if (buffer == nullptr || size == 0) {
                return 0;
            }
            std::string info = "UserCallback" + source;
            char* dest = static_cast<char*>(buffer);
            // Reserve one byte at the end for the terminator '\0' to prevent buffer overflow.
            size_t maxCopyLen = size - 1;
            size_t copyLen = info.size() < maxCopyLen ? info.size() : maxCopyLen;
            info.copy(dest, copyLen);
            dest[copyLen] = '\0';
            return copyLen;
        }
        
        static napi_value TestHiCollieSetFreezeCallback(napi_env env, napi_callback_info info)
        {
            // Set the user callback.
            OH_HiCollie_SetFreezeCallback(UserCall);
            return 0;
        }
        
        // Simulated thread blocking duration, in seconds, used to trigger a BUSINESS_THREAD_BLOCK_3S event.
        constexpr int THREAD_BLOCK_3S_SECONDS = 3;
        
        static napi_value TestHiCollieAssociateProcessReport(napi_env env, napi_callback_info info)
        {
            // Report a BUSINESS_THREAD_BLOCK_3S event.
            OH_HiCollie_AssociateProcessReport(false);
            sleep(THREAD_BLOCK_3S_SECONDS);
            // Report a BUSINESS_THREAD_BLOCK_6S event.
            OH_HiCollie_AssociateProcessReport(true);
            return 0;
        }
        ```

     3. Define the initialization function.

        <!-- @[hicollie_NapiInit_Callback_Init](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        EXTERN_C_START
        static napi_value Init(napi_env env, napi_value exports)
        {
            napi_property_descriptor desc[] = {
                // ...
                { "testHiCollieSetFreezeCallback", nullptr, TestHiCollieSetFreezeCallback, nullptr, nullptr, nullptr,
                    napi_default, nullptr },
                { "testHiCollieAssociateProcessReport", nullptr, TestHiCollieAssociateProcessReport, nullptr, nullptr,
                    nullptr, napi_default, nullptr }
            };
            napi_define_properties(env, exports, sizeof(desc) / sizeof(desc[0]), desc);
            return exports;
        }
        EXTERN_C_END
        ```

     4. Define **demoModule**.

        <!-- @[hicollie_NapiInit_demoModule](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/napi_init.cpp) -->
        
        ``` C++
        static napi_module demoModule = {
            .nm_version = 1,
            .nm_flags = 0,
            .nm_filename = nullptr,
            .nm_register_func = Init,
            .nm_modname = "entry",
            .nm_priv = ((void*)0),
            .reserved = { 0 },
        };
        
        extern "C" __attribute__((constructor)) void RegisterEntryModule(void)
        {
            napi_module_register(&demoModule);
        }
        ```

4. Edit the **entry > src > main > cpp > types > libentry > Index.d.ts** file in the project to define the ArkTS APIs.

   - Example for **OH_HiCollie_Init_JankDetection**:

     <!-- @[hicollie_Index_d_ts_JankDetection](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/types/libentry/Index.d.ts) -->
     
     ``` TypeScript
     export const testHiCollieJankNdk: () => void;
     ```

   - Example for **OH_HiCollie_Init_StuckDetection**:

     <!-- @[hicollie_Index_d_ts_StuckDetection](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/types/libentry/Index.d.ts) -->
     
     ``` TypeScript
     export const testHiCollieStuckNdk: () => void;
     ```

   - Example for **OH_HiCollie_Init_StuckDetectionWithTimeout**:

     <!-- @[hicollie_Index_d_ts_StuckDetectionWithTimeout](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/types/libentry/Index.d.ts) -->
     
     ``` TypeScript
     export const testHiCollieStuckWithTimeoutNdk: () => void;
     ```

   - Example for **OH_HiCollie_ReportInputBlock**:

     <!-- @[hicollie_Index_d_ts_InputBlock](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/types/libentry/Index.d.ts) -->
     
     ``` TypeScript
     export const testHiCollieStuckNdk: () => void;
     export const testHiCollieInputBlock: () => void;
     ```

   - Example for **OH_HiCollie_SetFreezeCallback** and **OH_HiCollie_AssociateProcessReport**:

     <!-- @[hicollie_Index_d_ts_Callback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/cpp/types/libentry/Index.d.ts) -->
     
     ``` TypeScript
     export const testHiCollieSetFreezeCallback: () => void;
     export const testHiCollieAssociateProcessReport: () => void;
     ```

5. Edit the **entry > src > main > ets > pages > Index.ets** file in the project:

   <!-- @[hicollie_Index_ets_IndexStruct](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
   import testNapi from 'libentry.so';
   
   @Entry
   @Component
   struct Index {
     build() {
       RelativeContainer() {
         Column() {
           // Select the corresponding function below, and add different tap events here.
           // ...
         }
         .width('100%')
       }
       .height('100%')
       .width('100%')
     }
   }
   ```

   - Add a click event to trigger the **OH_HiCollie_Init_JankDetection** method.

     <!-- @[hicollie_Index_ets_JankDetection](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/ets/pages/Index.ets) -->
     
     ``` TypeScript
     Column() {
       Button('testHiCollieJankNdk', { stateEffect: true, type: ButtonType.Capsule })
         .width('75%')
         .height(50)
         .margin(15)
         .fontSize(20)
         .fontWeight(FontWeight.Bold)
         .onClick(testNapi.testHiCollieJankNdk);
     }
     ```

   - Add a click event to trigger the **OH_HiCollie_Init_StuckDetection** method.

     <!-- @[hicollie_Index_ets_StuckDetection](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/ets/pages/Index.ets) -->
     
     ``` TypeScript
     Column() {
       Button('testHiCollieStuckNdk', { stateEffect: true, type: ButtonType.Capsule })
         .width('75%')
         .height(50)
         .margin(15)
         .fontSize(20)
         .fontWeight(FontWeight.Bold)
         .onClick(testNapi.testHiCollieStuckNdk);
     }
     ```

   - Add a click event to trigger the **OH_HiCollie_Init_StuckDetectionWithTimeout** method.

     <!-- @[hicollie_Index_ets_StuckDetectionWithTimeout](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/ets/pages/Index.ets) -->
     
     ``` TypeScript
     Column() {
       Button('testHiCollieStuckWithTimeoutNdk', { stateEffect: true, type: ButtonType.Capsule })
         .width('75%')
         .height(50)
         .margin(15)
         .fontSize(20)
         .fontWeight(FontWeight.Bold)
         .onClick(testNapi.testHiCollieStuckWithTimeoutNdk);
     }
     ```

   - Add click events to trigger **OH_HiCollie_Init_StuckDetection** and **OH_HiCollie_ReportInputBlock**.

     <!-- @[hicollie_Index_ets_InputBlock](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/ets/pages/Index.ets) -->
     
     ``` TypeScript
     Column() {
       Button('testHiCollieStuckNdk', { stateEffect: true, type: ButtonType.Capsule })
         .width('75%')
         .height(50)
         .margin(15)
         .fontSize(20)
         .fontWeight(FontWeight.Bold)
         .onClick(testNapi.testHiCollieStuckNdk);
       Button('testHiCollieInputBlock', { stateEffect: true, type: ButtonType.Capsule })
         .width('75%')
         .height(50)
         .margin(15)
         .fontSize(20)
         .fontWeight(FontWeight.Bold)
         .onClick(testNapi.testHiCollieInputBlock);
     }
     ```

   - Add a click event to trigger the **OH_HiCollie_SetFreezeCallback** method and the **OH_HiCollie_AssociateProcessReport** method.

     <!-- @[hicollie_Index_ets_Callback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/PerformanceAnalysisKit/Hicollie/entry/src/main/ets/pages/Index.ets) -->
     
     ``` TypeScript
     Column() {
       Button('testHiCollieSetFreezeCallback', { stateEffect: true, type: ButtonType.Capsule })
         .width('75%')
         .height(50)
         .margin(15)
         .fontSize(20)
         .fontWeight(FontWeight.Bold)
         .onClick(testNapi.testHiCollieSetFreezeCallback);
       Button('testHiCollieAssociateProcessReport', { stateEffect: true, type: ButtonType.Capsule })
         .width('75%')
         .height(50)
         .margin(15)
         .fontSize(20)
         .fontWeight(FontWeight.Bold)
         .onClick(testNapi.testHiCollieAssociateProcessReport);
     }
     ```

6. Click the **Run** button in DevEco Studio to run the project.

7. At the bottom of DevEco Studio, switch to the **Log** tab and filter the custom **LOG_TAG**.

   - Click the **testHiCollieJankNdk** button.

   The thread timeout information of the sampling stack obtained through **OH_HiCollie_Init_JankDetection()** is displayed. You can obtain the corresponding event by [subscribing to the main thread jank event](hiappevent-watcher-mainthreadjank-events-arkts.md).

   - Click the **testHiCollieStuckNdk** button.

   The callback used for detecting stuck events is initialized through **OH_HiCollie_Init_StuckDetection()**. You can define the detection function for stuck events as required.

   - Click the **testHiCollieStuckWithTimeoutNdk** button.

   The callback used for detecting stuck events is initialized through **OH_HiCollie_Init_StuckDetectionWithTimeout**. You can define the detection function and time for stuck events as required.

   - First click the **testHiCollieStuckNdk** button, and then repeatedly click the **testHiCollieInputBlock** button.

   At this point, the window displays that the hang detection callback function is initialized through the **OH_HiCollie_Init_StuckDetection** API. On a PC or tablet device, clicking the **testHiCollieInputBlock** button within the first 6 seconds does not trigger a dialog box, but subsequent clicks on the button will trigger one. You can define the hang detection function or the conditions for input event judgment based on your actual service scenarios.

   - First click the **testHiCollieSetFreezeCallback** button, and then click the **testHiCollieAssociateProcessReport** button.

   At this point, the window displays that a custom log function is set through the **OH_HiCollie_SetFreezeCallback** API, and then a thread timeout event is reported through the **OH_HiCollie_AssociateProcessReport** API. Subsequently, an [APP_HICOLLIE](hiappevent-watcher-apphicollie-events.md) event is generated, which contains the callback log field.