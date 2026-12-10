# Media Kit FAQs
<!--Kit: Media Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @chennotfound-->
<!--Designer: @chennotfound-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=478297bcd3b056fb38afb18f7abe3b0a08a99cd3 translatedAt=2026-12-08T03:52:52.830Z nl=1 -->

## Frequently Asked Questions

### The Screen Goes Black After Changing the RTSP Playback URL and Recreating the Surface

**Symptom**

When AVPlayer plays a Real Time Streaming Protocol (RTSP) video stream and is in the INITIALIZED state, changing the playback URL and recreating the surface causes a black screen.

**Possible Cause**

If AVPlayer is already in the PLAYING state, switching pages does not return it to the INITIALIZED state. The surfaceId for page B does not take effect, so the video is rendered to an invalid surface and the screen goes black.

**Solution**

Update surfaceId when switching pages. When you switch to a page with a video, obtain the surfaceId of the XComponent on that page and set it on AVPlayer. Call setSurface() after the player enters the initialized state and before it enters the prepared state.

To obtain the surface ID, see [getXComponentSurfaceId](../../reference/apis-arkui/arkui-ts/ts-basic-components-xcomponent.md#getxcomponentsurfaceid9). Call it only after the surface has been created to obtain a valid ID.

### AVPlayer Behaves Differently When Running With and Without the Debugger

**Symptom**

Setting surfaceId often fails when running the app without the debugger, but consistently succeeds when running it with breakpoints.

**Possible Cause**

When you debug the app, a breakpoint pauses execution. This delay gives the surface enough time to finish being created.

If you run the app without the debugger, getXComponentSurfaceId returns a valid ID only after the surface has been created. The onLoad callback may run before the surface is ready, resulting in an empty or invalid surface ID.

**Solution**

Update surfaceId when switching pages. When you switch to a page with a video, obtain the surfaceId of the XComponent on that page and set it on AVPlayer. Call setSurface() after the player enters the initialized state and before it enters the prepared state.

To obtain the surface ID, see [getXComponentSurfaceId](../../reference/apis-arkui/arkui-ts/ts-basic-components-xcomponent.md#getxcomponentsurfaceid9). Call it only after the surface has been created to obtain a valid ID.
