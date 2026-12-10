---
kits: ["Media Kit / Media Services"]
description: "Summarizes common AVTranscoder issues, including automatic audio codec changes and handling transcoding failures, for troubleshooting video transcoding."
keywords: [AVTranscoder, transcoding, FAQs, audio encoding formats, AAC, transcoding failure, error handling, format support]
doctype: faq
status: active
---
# Transcoding FAQs
<!--Kit: Media Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @hanzhengshi-->
<!--Designer: @yangde_dy-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=5883cfff2ee57be47dbd55df15844ec7670dbb11 translatedAt=2026-12-08T03:52:52.830Z nl=1 -->

## Why does the audio encoding format change when the application sends a video for transcoding?

If no audio encoding format is specified during transcoding, the system converts the audio to AAC by default.

<!--RP2--><!--RP2End-->

## What should I do if the transcoding capabilities provided by the system fail to be called?

1. Check whether the current transcoding system supports the video and the target video format settings.

   Topics describing the transcoding capabilities: [AVTranscoder](media-kit-intro.md#avtranscoder), [AVCodec Supported Formats](../avcodec/avcodec-support-formats.md)<!--RP1--><!--RP1End-->

2. When receiving an error event, the application should send the source video. When receiving a complete event, the application first calls **release** before performing operations such as sending or uploading the transcoded video.

## Effects of Transcoding Parameters on Output Resolution, Quality, and File Size

- If the video resolution is not set, the output resolution is the same as that of the source video.
- At the same resolution, a higher video bit rate produces clearer images and a larger output file.
- If the video bit rate is not set, the default bit rate is determined by the video resolution. For details, see [AVTranscoderConfig](../../reference/apis-media-kit/arkts-apis-media-i.md#avtranscoderconfig12).
- The encoder's output bit rate depends on the video content. It is normal for the actual output bit rate to differ from the target bit rate.
