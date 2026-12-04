# AI Image Analyzer Error Codes
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @liyujie43-->
<!--Designer: @weixin_52725220-->
<!--Tester: @xiong0104-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=75f118e373697ce8f2c40c65ebe999f48d2befba translatedAt=2026-12-01T01:41:37.041Z pushedAt=2026-12-04T08:49:48.872Z nl=1 -->

> **NOTE**
>
> This topic describes only module-specific error codes. For details about universal error codes, see [Universal Error Codes](../../errorcode-universal.md).

## 110001 AI Image Analysis Not Supported

**Error Message**

Image analysis feature is unsupported.

**Description**

When the developer calls the **startImageAnalyzer()** API, this error code is thrown if the AI image analysis feature is not supported.

**Possible Causes**

An unsupported API is called.

**Solution**

N/A

## 110002 AI Image Analysis Already in Progress

**Error Message**

Image analysis is currently being executed.

**Description**

This error code is reported when **startImageAnalyzer()** is called while the previous analysis session is still ongoing.

**Possible Causes**

The API is called at an incorrect time.

**Solution**

N/A

## 110003 AI Image Analysis Terminated

**Error Message**

Image analysis is stopped.

**Description**

This error code is reported when the developer calls [stopImageAnalyzer()](ts-basic-components-xcomponent.md#stopimageanalyzer12) while an AI image analysis is in progress (the promise of **startImageAnalyzer** has not yet returned). The current analysis is stopped, and 110003 is thrown to the promise to indicate that the analysis has been stopped.

**Possible Causes**

[stopImageAnalyzer()](ts-basic-components-xcomponent.md#stopimageanalyzer12) is called while the AI image analysis is in progress (the promise of **startImageAnalyzer** has not yet returned), which stops the current analysis and throws 110003 to the promise of **startImageAnalyzer**.

**Solution**

1. Ensure that the [startImageAnalyzer()](ts-basic-components-xcomponent.md#startimageanalyzer12) API has returned a result (that is, the previous analysis has returned a result through the promise, whether successful or failed) before calling the [stopImageAnalyzer()](ts-basic-components-xcomponent.md#stopimageanalyzer12) API.
2. Check the API call sequence to avoid calling the stop API before the analysis is complete.
