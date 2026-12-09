---
kits: ["AVCodec Kit / Audio and Video Codec Services"]
description: "Describes demuxing audio, video, subtitle samples, and DRM information from media files such as mp4, mkv, and mpeg-ts or network streams. Supports fd and HTTP input for playback, audio/video editing, and remuxing."
keywords: [media data demuxing, demuxer, OH_AVSource, OH_AVDemuxer, sample, DRM, fd, track information]
doctype: guide
status: active
---

# Media Data Demultiplexing

<!--Kit: AVCodec Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @yangjunhui10; @hanzhengshi-->
<!--Designer: @dpy2650--->
<!--Tester: @cyakee-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=150d7e33cd8e7bb108a0b188751c21df7401fcea translatedAt=2026-12-07T07:44:47.104Z nl=1 -->

You can call native APIs to demultiplex media data. The demultiplexing involves extracting media samples such as audio, video, and subtitles from bit stream data, and obtaining information related to Digital Rights Management (DRM).

Currently, two data input types are supported: remote connection (over HTTP) and File Descriptor (FD).

For the currently supported demultiplexing formats, see [AVCodec Supported Formats](avcodec-support-formats.md#media-data-demultiplexing).

**When to Use**

- Audio and video playback
  
  Demultiplex media streams, decode the samples obtained through demultiplexing, and play the samples.

- Audio and video editing
  
  Demultiplex media streams, and edit the specified samples.

- Media file format conversion

  Demultiplex media streams, and encapsulate them into a new file format.

## Development Guidelines

Read [AVDemuxer](../../reference/apis-avcodec-kit/capi-avdemuxer.md) and [AVSource](../../reference/apis-avcodec-kit/capi-avsource.md) for the API reference.

> **NOTE**
>
> - To use the demultiplexing capability to parse a network playback path, you need to [declare the permission](../../security/AccessToken/declare-permissions.md): `ohos.permission.INTERNET`.
> - To obtain the FD of a media library resource, see [Selecting Media Library Resources Using Picker](../medialibrary/photoAccessHelper-photoviewpicker.md).
> - If you use `ResourceManager.getRawFd` to open the HAP resource file descriptor, see [getRawFd](../../reference/apis-localization-kit/js-apis-resource-manager.md#getrawfd9).

### Linking the Dynamic Libraries in the CMake Script

``` cmake
target_link_libraries(sample PUBLIC libnative_media_codecbase.so)
target_link_libraries(sample PUBLIC libnative_media_avdemuxer.so)
target_link_libraries(sample PUBLIC libnative_media_avsource.so)
target_link_libraries(sample PUBLIC libnative_media_core.so)
```

> **NOTE**
>
> The word **sample** in the preceding code snippet is only an example. Use the actual project directory name.
>

The sample code uses custom utility macros and data structures defined in the sample project (such as `CHECK_AND_RETURN_RET_LOG`, `AVCODEC_SAMPLE_ERR_*`, `AVCODEC_SAMPLE_LOG*`, and `SampleInfo`). These are not SDK APIs. For their complete definitions, see the sample project. Implement or replace them when porting the code.

### How to Develop

1. Add the header files.

   <!-- @[Demuxer::IncludeHeaders](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/demuxer.cpp) -->

   ``` C++
   #include <multimedia/player_framework/native_avdemuxer.h>
   #include <multimedia/player_framework/native_avsource.h>
   #include <multimedia/player_framework/native_avcodec_base.h>
   #include <multimedia/player_framework/native_avformat.h>
   #include <multimedia/player_framework/native_avbuffer.h>
   #include <multimedia/drm_framework/native_drm_common.h>
   #include <sys/stat.h>
   #include <fstream>
   #include <string>
   ```

2. Create a resource instance.

   The sample supports three input methods, selected in the following order of priority: URI (network or local path), custom data source (sandbox file path), and FD.

   For FD input, **offset** (starting file offset) and **fileSize** (file size) must match the file to demux:
   - If the FD points to a single resource file, set **offset** to 0 and **fileSize** to the resource file size.
   - If the FD points to multiple concatenated resource files (such as concatenated MP3 binaries), set **offset** and **fileSize** to the actual offset and size of the file to demux.

   <!-- @[Demuxer::CreateSourceWithURI](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/demuxer.cpp) -->

   ``` C++
   // Create a source instance for a URI resource file (optional). Request the Internet permission in module.json5 before using a network URI.
   source_ = OH_AVSource_CreateWithURI(const_cast<char *>(info.source.inputUri.c_str()));
   CHECK_AND_RETURN_RET_LOG(source_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR,
       "Create demuxer source failed, uri: %{public}s", info.source.inputUri.c_str());
   ```

   <!-- @[Demuxer::CreateSourceWithDataSource](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/demuxer.cpp) -->

   ``` C++
   // Create a source instance for a custom data source (optional). Implement AVSourceReadAt before using this method.
   g_filePath = info.source.inputFilePath;
   struct stat fileStatus {};
   CHECK_AND_RETURN_RET_LOG(stat(g_filePath.c_str(), &fileStatus) == 0, AVCODEC_SAMPLE_ERR_ERROR,
       "Get file status failed, path: %{public}s", g_filePath.c_str());
   OH_AVDataSource dataSource = {fileStatus.st_size, AVSourceReadAt};
   source_ = OH_AVSource_CreateWithDataSource(&dataSource);
   CHECK_AND_RETURN_RET_LOG(source_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR,
       "Create demuxer source with data source failed, path: %{public}s", g_filePath.c_str());
   ```

   <!-- @[Demuxer::CreateSourceWithFD](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/demuxer.cpp) -->

   ``` C++
   // Pass in an fd opened by the application. The offset (starting file offset) and fileSize (file size) must match the file to demux:
   // If fd points to a single resource file, set offset to 0 and fileSize to the resource file size.
   // If fd points to multiple concatenated resource files (such as concatenated MP3 binaries), set offset and fileSize to the actual offset and size.
   source_ = OH_AVSource_CreateWithFD(info.source.inputFd, info.source.inputFileOffset,
       info.source.inputFileSize);
   CHECK_AND_RETURN_RET_LOG(source_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR,
       "Create demuxer source failed, fd: %{public}d, offset: %{public}" PRId64", file size: %{public}" PRId64,
       info.source.inputFd, info.source.inputFileOffset, info.source.inputFileSize);
   ```

   When using **open** to obtain the FD, convert the value of **filepath** to a [sandbox path](../../file-management/app-sandbox-directory.md#mappings-between-application-sandbox-paths-and-physical-paths) to obtain sandbox resources.

   For a custom data source, implement **AVSourceReadAt** before creating the resource instance.

   <!-- @[Demuxer::AVSourceReadAt](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/demuxer.cpp) -->

   ``` C++
   // Custom data source read callback: read data from the file specified by g_filePath using pos and length, and fill data.
   // Implement this function and set g_filePath to the path of the file to demux before creating a source with OH_AVSource_CreateWithDataSource.
   // Assign g_filePath in Demuxer::Create before starting the demuxing thread. The current playback pipeline holds only one Demuxer instance at a time.
   static std::string g_filePath;

   enum MediaDataSourceError : int32_t {
       SOURCE_ERROR_IO = -2,
       SOURCE_ERROR_EOF = -1
   };

   static int32_t AVSourceReadAt(OH_AVBuffer *data, int32_t length, int64_t pos)
   {
       // The callback may be triggered by multiple internal demuxer threads. Open the file independently for each read to ensure thread safety.
       if (data == nullptr) {
           AVCODEC_SAMPLE_LOGW("AVSourceReadAt: data is nullptr");
           return MediaDataSourceError::SOURCE_ERROR_IO;
       }
       char *addr = reinterpret_cast<char *>(OH_AVBuffer_GetAddr(data));
       if (addr == nullptr) {
           AVCODEC_SAMPLE_LOGW("AVSourceReadAt: buffer address is nullptr");
           return MediaDataSourceError::SOURCE_ERROR_IO;
       }
       std::ifstream infile(g_filePath, std::ifstream::binary);
       if (!infile.is_open()) {
           AVCODEC_SAMPLE_LOGW("AVSourceReadAt: open file failed, file: %{public}s", g_filePath.c_str());
           return MediaDataSourceError::SOURCE_ERROR_IO;  // Failed to open the file.
       }
       infile.seekg(0, std::ios::end);
       int64_t fileSize = infile.tellg();
       if (pos >= fileSize) {
           AVCODEC_SAMPLE_LOGW("AVSourceReadAt: pos is over or equals file size");
           return MediaDataSourceError::SOURCE_ERROR_EOF;  // pos is already at the end of the file and cannot be read.
       }
       if (pos + length > fileSize) {
           length = static_cast<int32_t>(fileSize - pos);  // If pos+length exceeds the file size, read data from pos to the end of the file.
       }
       infile.seekg(pos, std::ios::beg);
       if (length <= 0) {
           AVCODEC_SAMPLE_LOGW("AVSourceReadAt: read length is less than zero");
           return MediaDataSourceError::SOURCE_ERROR_IO;
       }
       infile.read(addr, length);
       return length;
   }
   ```

3. Create a demuxer instance.

   <!-- @[Demuxer::CreateDemuxer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/demuxer.cpp) -->

   ``` C++
   // Create a demuxer for the resource instance.
   demuxer_ = OH_AVDemuxer_CreateWithSource(source_);
   CHECK_AND_RETURN_RET_LOG(demuxer_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Create demuxer failed");
   ```

4. (Optional) Register a DRM information listener. For the API reference, see [Demuxer_MediaKeySystemInfoCallback()](../../reference/apis-avcodec-kit/capi-native-avdemuxer-h.md#demuxer_mediakeysysteminfocallback). If the bitstream is not DRM-protected or the DRM information has already been obtained, you can skip this step. For details about DRM information, see [DRM_MediaKeySystemInfo](../../reference/apis-drm-kit/capi-drm-drm-mediakeysysteminfo.md).

   In the API for setting DRM information listeners, the callback function can return a demuxer instance. It is suitable for the scenario where multiple demuxer instances are used.

   <!-- @[Demuxer::OnDrmInfoChangedWithObj](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/demuxer.cpp) -->

   ``` C++
   // Implement the OnDrmInfoChangedWithObj callback.
   static void OnDrmInfoChangedWithObj(OH_AVDemuxer *demuxer, DRM_MediaKeySystemInfo *drmInfo)
   {
       // Parse the DRM information, including the count, DRM type, and corresponding pssh, to create MediaKeySystem and MediaKeySession and set the decoder decryption configuration later.
       if (drmInfo == nullptr) {
           return;
       }
       AVCODEC_SAMPLE_LOGI("Demuxer DRM info changed, demuxer: %{public}p, pssh count: %{public}u",
           static_cast<void *>(demuxer), drmInfo->psshCount);
       for (uint32_t index = 0; index < drmInfo->psshCount && index < MAX_PSSH_INFO_COUNT; index++) {
           const DRM_PsshInfo &pssh = drmInfo->psshInfo[index];
           // Convert each byte of uuid to two hexadecimal characters.
           char uuid[UUID_TEXT_LEN] = {0};
           for (uint32_t uuidIndex = 0; uuidIndex < DRM_UUID_LEN; uuidIndex++) {
               const uint8_t byte = pssh.uuid[uuidIndex];
               uuid[uuidIndex * UUID_HEX_LEN_PER_BYTE] = HEX_DIGITS[byte >> BITS_PER_HEX_DIGIT];
               uuid[uuidIndex * UUID_HEX_LEN_PER_BYTE + LOW_NIBBLE_OFFSET] = HEX_DIGITS[byte & HEX_DIGIT_MASK];
           }
           AVCODEC_SAMPLE_LOGI("Demuxer DRM pssh[%{public}u] uuid: %{public}s, dataLen: %{public}d", index, uuid,
               pssh.dataLen);
       }
   }
   ```

   <!-- @[Demuxer::SetDemuxerMediaKeySystemInfoCallback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/demuxer.cpp) -->

   ``` C++
   // Register a DRM information callback (optional; not triggered for non-DRM streams). The callback returns the demuxer instance and supports scenarios with multiple demuxers.
   Demuxer_MediaKeySystemInfoCallback callback = &OnDrmInfoChangedWithObj;
   OH_AVErrCode drmRet = OH_AVDemuxer_SetDemuxerMediaKeySystemInfoCallback(demuxer_, callback);
   if (drmRet != AV_ERR_OK) {
       AVCODEC_SAMPLE_LOGW("Set demuxer media key system info callback failed, ret: %{public}d", drmRet);
   }
   ```

   After the callback is invoked, you can call the API to proactively obtain the media key system information (UUID and corresponding PSSH).

   <!-- @[Demuxer::GetMediaKeySystemInfo](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/demuxer.cpp) -->

   ``` C++
   int32_t Demuxer::GetMediaKeySystemInfo(DRM_MediaKeySystemInfo &mediaKeySystemInfo)
   {
       std::lock_guard<std::mutex> lock(demuxerMutex_);
       CHECK_AND_RETURN_RET_LOG(demuxer_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Demuxer is null");
       // After receiving a DRM information notification, call this API to obtain the DRM information (uuid and corresponding pssh).
       OH_AVErrCode ret = OH_AVDemuxer_GetMediaKeySystemInfo(demuxer_, &mediaKeySystemInfo);
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR,
           "Get media key system info failed, ret: %{public}d", ret);
       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

   After obtaining and parsing DRM information, create [MediaKeySystem and MediaKeySession](../drm/drm-c-dev-guide.md) instances of the corresponding DRM scheme to obtain DRM licenses. If required, set the audio decryption configuration by following step 4 in [Audio Decoding](audio-decoding.md#how-to-develop), and set the video decryption configuration by following step 5 in [Surface Mode in Video Decoding](video-decoding.md#surface-mode) or step 4 in [Buffer Mode in Video Decoding](video-decoding.md#buffer-mode).

5. Obtain file information.

   Obtain custom file metadata (optional; skip this step if you do not need custom metadata).

   > **NOTE**
   > - **customKey** must exactly match the key written during muxing, including the full naming hierarchy. For example, if the key written during muxing is "com.openharmony.custom.meta.abc.efg", use the full key when retrieving it. Using the truncated key "com.openharmony.custom.meta.abc" fails.
   > - The value type must match the data type used during muxing. The example uses the string type. For other types, call the corresponding APIs. The int and float types are supported, and the buffer type is supported starting from API version 20.

   <!-- @[Demuxer::GetCustomMetadataFormat](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/demuxer.cpp) -->

   ``` C++
   // Obtain custom file metadata (optional; returns a non-null value only if custom metadata was written during muxing).
   // customKey must exactly match the key written during muxing, including the full naming hierarchy. The value type must match the data type used during muxing.
   std::shared_ptr<OH_AVFormat> customMetadataFormat(OH_AVSource_GetCustomMetadataFormat(source_),
       OH_AVFormat_Destroy);
   if (customMetadataFormat != nullptr) {
       info.source.customMetadataDump = CopyFormatDump(customMetadataFormat.get());
       AVCODEC_SAMPLE_LOGI("Custom metadata: %{public}s", info.source.customMetadataDump.c_str());
   }
   ```

   Obtain file-level properties such as the track count (optional; skip this step if you know the track information). For details, see [Supported File-Level Attributes](#supported-file-level-attributes). A **trackCount** of 0 indicates that the file contains no tracks. Handle this case as required by your application.

   <!-- @[Demuxer::GetSourceFormat](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/demuxer.cpp) -->

   ``` C++
   // Obtain file-level properties (sourceFormat), from which the track count, duration, and other information are read.
   auto sourceFormat = std::shared_ptr<OH_AVFormat>(OH_AVSource_GetSourceFormat(source_), OH_AVFormat_Destroy);
   CHECK_AND_RETURN_RET_LOG(sourceFormat != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Get source format failed");
   ```

   <!-- @[Demuxer::GetTrackCount](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/demuxer.cpp) -->

   ``` C++
   // Obtain file-level properties such as the track count (optional; skip this step if the track information is already known).
   // A trackCount of 0 indicates that the file contains no tracks. Handle this case as required by your application.
   OH_AVFormat_GetLongValue(sourceFormat.get(), OH_MD_KEY_DURATION, &info.source.durationUs);
   OH_AVFormat_GetIntValue(sourceFormat.get(), OH_MD_KEY_TRACK_COUNT, &info.source.trackCount);
   info.source.sourceFormatDump = CopyFormatDump(sourceFormat.get());
   ```

6. (Optional) Obtain the track index and format. If you know the track information, skip this step.

   Traverse the tracks to obtain track-level properties. For details, see [Supported Track-Level Attributes](#supported-track-level-attributes). Unsupported types do not change **trackType**. Initialize **trackType** to an invalid value (such as -1) to avoid misuse.

   <!-- @[Demuxer::GetTrackInfo](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/demuxer.cpp) -->

   ``` C++
   // Traverse the tracks to obtain track-level properties. Unsupported types do not change trackType.
   // Initialize trackType to an invalid value (such as -1) to avoid misuse.
   info.source.trackFormats.clear();
   for (int32_t index = 0; index < info.source.trackCount; index++) {
       auto trackFormat = GetTrackFormat(index);
       if (trackFormat == nullptr) {
           AVCODEC_SAMPLE_LOGW("Get track format failed, index: %{public}d", index);
           continue;
       }
       int trackType = GetTrackType(trackFormat);
       SaveTrackFormat(trackFormat, index, trackType, info);
       if (trackType == MEDIA_TYPE_VID) {
           ProcessVideoTrack(trackFormat, index, info);
       } else if (trackType == MEDIA_TYPE_AUD) {
           ProcessAudioTrack(trackFormat, index, info);
       }
   }
   return AVCODEC_SAMPLE_ERR_OK;
   ```

   Obtain auxiliary track references: **referenceType** is the auxiliary track type, and **referenceIds** contains the referenced track IDs. Handle track references based on the auxiliary track type.

   <!-- @[Demuxer::SaveTrackFormat](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/demuxer.cpp) -->

   ``` C++
   void Demuxer::SaveTrackFormat(std::shared_ptr<OH_AVFormat> trackFormat, int32_t index, int32_t trackType,
       SampleInfo &info)
   {
       MediaTrackFormatInfo trackInfo;
       trackInfo.trackIndex = index;
       trackInfo.trackType = trackType;
       char *codecMime = nullptr;
       OH_AVFormat_GetStringValue(trackFormat.get(), OH_MD_KEY_CODEC_MIME, const_cast<char const **>(&codecMime));
       trackInfo.codecMime = codecMime == nullptr ? "" : codecMime;
       // Auxiliary track: handle track references based on the auxiliary track type.
       // referenceType is the auxiliary track type, and referenceIds contains the referenced track IDs.
       if (trackType == MEDIA_TYPE_AUXILIARY) {
           const char *referenceType = nullptr;
           if (OH_AVFormat_GetStringValue(trackFormat.get(), OH_MD_KEY_TRACK_REFERENCE_TYPE, &referenceType) &&
               referenceType != nullptr) {
               trackInfo.referenceType = referenceType;
           }
           int32_t *referenceIds = nullptr;
           size_t referenceIdsCount = 0;
           if (OH_AVFormat_GetIntBuffer(trackFormat.get(), OH_MD_KEY_REFERENCE_TRACK_IDS, &referenceIds,
               &referenceIdsCount) && referenceIds != nullptr) {
               trackInfo.referenceTrackIds.assign(referenceIds, referenceIds + referenceIdsCount);
           }
           AVCODEC_SAMPLE_LOGI("Auxiliary track, index: %{public}d, reference type: %{public}s, reference track count: "
               "%{public}zu", index, trackInfo.referenceType.c_str(), trackInfo.referenceTrackIds.size());
       }
       if (trackType == MEDIA_TYPE_AUD) {
           OH_AVFormat_GetIntValue(trackFormat.get(), OH_MD_KEY_AUD_SAMPLE_RATE, &trackInfo.audioSampleRate);
           OH_AVFormat_GetIntValue(trackFormat.get(), OH_MD_KEY_AUD_CHANNEL_COUNT, &trackInfo.audioChannelCount);
       }
       OH_AVFormat_GetLongValue(trackFormat.get(), OH_MD_KEY_BITRATE, &trackInfo.bitrate);
       trackInfo.formatDump = CopyFormatDump(trackFormat.get());
       info.source.trackFormats.push_back(std::move(trackInfo));
   }
   ```

   Obtain video track properties such as width, height, bit rate, frame rate, mimetype, and codecConfig.

   <!-- @[Demuxer::ProcessVideoTrack](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/demuxer.cpp) -->

   ``` C++
   void Demuxer::ProcessVideoTrack(std::shared_ptr<OH_AVFormat> trackFormat, int32_t index, SampleInfo &info)
   {
       OH_AVDemuxer_SelectTrackByID(demuxer_, index);

       char *videoCodecMime = nullptr;
       OH_AVFormat_GetStringValue(trackFormat.get(), OH_MD_KEY_CODEC_MIME, const_cast<char const **>(&videoCodecMime));
       if (videoCodecMime == nullptr || strncmp(videoCodecMime, "video/", strlen("video/")) != 0) {
           AVCODEC_SAMPLE_LOGW("Not a video track, mime: %{public}s", videoCodecMime);
           return;
       }

       OH_AVFormat_GetIntValue(trackFormat.get(), OH_MD_KEY_WIDTH, &info.video.videoWidth);
       OH_AVFormat_GetIntValue(trackFormat.get(), OH_MD_KEY_HEIGHT, &info.video.videoHeight);
       OH_AVFormat_GetDoubleValue(trackFormat.get(), OH_MD_KEY_FRAME_RATE, &info.video.frameRate);
       OH_AVFormat_GetLongValue(trackFormat.get(), OH_MD_KEY_BITRATE, &info.video.bitrate);
       OH_AVFormat_GetIntValue(trackFormat.get(), OH_MD_KEY_ROTATION, &info.video.rotation);
       int32_t colorPrimary = static_cast<int32_t>(info.video.primary);
       if (OH_AVFormat_GetIntValue(trackFormat.get(), OH_MD_KEY_COLOR_PRIMARIES, &colorPrimary)) {
           info.video.primary = static_cast<OH_ColorPrimary>(colorPrimary);
       }
       int32_t transfer = static_cast<int32_t>(info.video.transfer);
       if (OH_AVFormat_GetIntValue(trackFormat.get(), OH_MD_KEY_TRANSFER_CHARACTERISTICS, &transfer)) {
           info.video.transfer = static_cast<OH_TransferCharacteristic>(transfer);
       }
       int32_t matrix = static_cast<int32_t>(info.video.matrix);
       if (OH_AVFormat_GetIntValue(trackFormat.get(), OH_MD_KEY_MATRIX_COEFFICIENTS, &matrix)) {
           info.video.matrix = static_cast<OH_MatrixCoefficient>(matrix);
       }
       OH_AVFormat_GetIntValue(trackFormat.get(), OH_MD_KEY_RANGE_FLAG, &info.video.rangFlag);
       int32_t hdrVividContainerSignaled = 0;
       if (OH_AVFormat_GetIntValue(trackFormat.get(), OH_MD_KEY_VIDEO_IS_HDR_VIVID,
           &hdrVividContainerSignaled)) {
           info.video.hdrVividContainerSignaled = hdrVividContainerSignaled == 1;
       }

       info.video.videoCodecMime = videoCodecMime;
       OH_AVFormat_GetIntValue(trackFormat.get(), OH_MD_KEY_PROFILE, &info.video.hevcProfile);
       videoTrackId_ = index;

       LogVideoConfig(info, videoCodecMime);
   }
   ```

7. Select a track, from which the demuxer reads data.

   In the sample, the video track and default audio track are selected during creation (see steps 2 and 3). To switch audio tracks, call **SelectAudioTrack** below. It first calls **OH_AVDemuxer_UnselectTrackByID** to unselect the old audio track, then calls **OH_AVDemuxer_SelectTrackByID** to select the new one. If selection fails, it rolls back by reselecting the old audio track.

   <!-- @[Demuxer::SelectAudioTrack](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/demuxer.cpp) -->

   ``` C++
   int32_t Demuxer::SelectAudioTrack(int32_t trackIndex, SampleInfo &info)
   {
       std::lock_guard<std::mutex> lock(demuxerMutex_);
       CHECK_AND_RETURN_RET_LOG(demuxer_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Demuxer is null");
       auto trackFormat = GetTrackFormat(trackIndex);
       CHECK_AND_RETURN_RET_LOG(trackFormat != nullptr, AVCODEC_SAMPLE_ERR_ERROR,
           "Get audio track format failed, index: %{public}d", trackIndex);
       CHECK_AND_RETURN_RET_LOG(GetTrackType(trackFormat) == MEDIA_TYPE_AUD, AVCODEC_SAMPLE_ERR_ERROR,
           "Selected track is not an audio track, index: %{public}d", trackIndex);
       // Parse into a temporary object first. If switching fails, the current metadata and the set of selected Demuxer tracks must remain unchanged.
       SampleInfo candidateInfo = info;
       CHECK_AND_RETURN_RET_LOG(PopulateAudioTrackInfo(trackFormat, trackIndex, candidateInfo) == AVCODEC_SAMPLE_ERR_OK,
           AVCODEC_SAMPLE_ERR_ERROR, "Parse audio track failed, index: %{public}d", trackIndex);

       // Seek and ReadSample require the track to be selected. Unselect the old audio track first; otherwise, Demuxer continues advancing the old stream.
       const int32_t previousTrackId = audioTrackId_;
       if (previousTrackId >= 0 && previousTrackId != trackIndex) {
           OH_AVDemuxer_UnselectTrackByID(demuxer_, static_cast<uint32_t>(previousTrackId));
       }
       if (OH_AVDemuxer_SelectTrackByID(demuxer_, static_cast<uint32_t>(trackIndex)) != AV_ERR_OK) {
           if (previousTrackId >= 0) {
               OH_AVDemuxer_SelectTrackByID(demuxer_, static_cast<uint32_t>(previousTrackId));
           }
           AVCODEC_SAMPLE_LOGE("Select audio track failed, index: %{public}d", trackIndex);
           return AVCODEC_SAMPLE_ERR_ERROR;
       }

       info.audio = candidateInfo.audio;
       // This container track ID is used to read audio samples and must remain synchronized with the metadata selected above.
       audioTrackId_ = trackIndex;
       LogAudioConfig(info, info.audio.audioCodecMime.c_str());
       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

8. (Optional) Seek to the specified time for the selected track.

   <!-- @[Demuxer::Seek](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/demuxer.cpp) -->

   ``` C++
   int32_t Demuxer::Seek(int64_t positionMs, OH_AVSeekMode mode)
   {
       std::lock_guard<std::mutex> lock(demuxerMutex_);
       CHECK_AND_RETURN_RET_LOG(demuxer_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Demuxer is null");
       int32_t ret = OH_AVDemuxer_SeekToTime(demuxer_, positionMs, mode);
       if (ret == AV_ERR_OK) {
           AVCODEC_SAMPLE_LOGI("Demuxer seek succeeded: position=%{public}lld ms, mode=%{public}d, "
               "video track=%{public}d, audio track=%{public}d", static_cast<long long>(positionMs),
               static_cast<int32_t>(mode), videoTrackId_, audioTrackId_);
           return AVCODEC_SAMPLE_ERR_OK;
       }
       AVCODEC_SAMPLE_LOGW("Demuxer seek failed: position=%{public}lld ms, mode=%{public}d, ret=%{public}d, "
           "video track=%{public}d, audio track=%{public}d", static_cast<long long>(positionMs),
           static_cast<int32_t>(mode), ret, videoTrackId_, audioTrackId_);
       // Accurate seeking usually starts from the previous sync frame. Some MP4 indexes cannot provide that frame but can still provide the closest or next sync frame.
       // Retry only if the request for the previous sync frame fails. Normal Seek operations still prefer the previous sync frame.
       if (mode != SEEK_MODE_PREVIOUS_SYNC) {
           return AVCODEC_SAMPLE_ERR_ERROR;
       }
       ret = OH_AVDemuxer_SeekToTime(demuxer_, positionMs, SEEK_MODE_CLOSEST_SYNC);
       if (ret == AV_ERR_OK) {
           AVCODEC_SAMPLE_LOGW("Demuxer seek recovered with closest sync sample: position=%{public}lld ms",
               static_cast<long long>(positionMs));
           return AVCODEC_SAMPLE_ERR_OK;
       }
       ret = OH_AVDemuxer_SeekToTime(demuxer_, positionMs, SEEK_MODE_NEXT_SYNC);
       if (ret == AV_ERR_OK) {
           AVCODEC_SAMPLE_LOGW("Demuxer seek recovered with following sync sample: position=%{public}lld ms",
               static_cast<long long>(positionMs));
           return AVCODEC_SAMPLE_ERR_OK;
       }
       AVCODEC_SAMPLE_LOGE("Demuxer seek fallback failed: position=%{public}lld ms, ret=%{public}d",
           static_cast<long long>(positionMs), ret);
       return AVCODEC_SAMPLE_ERR_ERROR;
   }
   ```

   > **NOTE**
   >
   > 1. For MPEG-TS and MPG files, **OH_AVDemuxer_SeekToTime** may seek to a non-key frame. After seeking, call **OH_AVDemuxer_ReadSampleBuffer** and check **OH_AVCodecBufferAttr** to determine whether the current frame is a key frame. If a non-key frame affects functions such as display, continue reading until the first subsequent key frame is obtained before decoding or further processing.
   >
   > 2. For OGG files, **OH_AVDemuxer_SeekToTime** seeks to the start of the one-second interval containing the specified **millisecond** value. This may cause an error of several frames.
   >
   > 3. Demuxer seeking applies only to bitstreams with consistent decoding behavior. If the decoder needs to be reconfigured or parameter sets need to be submitted again for correct decoding after seeking, artifacts or decoder freezes may occur.

9. Start demultiplexing and cyclically obtain samples. The code snippet below uses a file that contains audio and video tracks as an example.

   A BufferAttr object contains the following attributes.
   - **size**: sample size.
   - **offset**: offset of the data in the AVBuffer. The value is generally 0.
   - **pts**: timestamp when the file is multiplexed.
   - **flags**: sample attributes.

   | flag | Description|
   | -------- | -------- |
   | AVCODEC_BUFFER_FLAGS_NONE | Default value.|
   | AVCODEC_BUFFER_FLAGS_EOS | End of Stream (EOS). The data is empty.|
   | AVCODEC_BUFFER_FLAGS_SYNC_FRAME | IDR frame or I-frame.|
   | AVCODEC_BUFFER_FLAGS_INCOMPLETE_FRAME | Incomplete sample. Generally, a complete sample fails to be copied because the buffer is too small.|
   | AVCODEC_BUFFER_FLAGS_CODEC_DATA | Frame containing parameter set information.|
   | AVCODEC_BUFFER_FLAGS_DISCARD  | Frames that can be discarded.|

   The **OH_AVDemuxer_ReadSampleBuffer** function can be time-consuming, particularly due to file I/O operations. You are advised to call this function in asynchronous mode.

   The sample reads samples in the input threads of the audio and video decoders, respectively (select the tracks before reading):

   <!-- @[Demuxer::ReadSample](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/demuxer.cpp) -->

   ``` C++
   int32_t Demuxer::ReadSample(int32_t trackId, OH_AVBuffer *buffer, OH_AVCodecBufferAttr &attr)
   {
       // Before calling OH_AVDemuxer_ReadSampleBuffer, call OH_AVDemuxer_SelectTrackByID to select the track from which the demuxer reads data.
       // Note: For AVI, MPG, and WMV formats, the container standards do not support muxing timestamp information.
       // Demuxed frames contain no pts information. The caller must calculate presentation timestamps based on the frame rate and display order of decoded frames.
       std::lock_guard<std::mutex> lock(demuxerMutex_);
       CHECK_AND_RETURN_RET_LOG(demuxer_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Demuxer is null");
       int32_t ret = OH_AVDemuxer_ReadSampleBuffer(demuxer_, trackId, buffer);
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "Read sample failed");
       ret = OH_AVBuffer_GetBufferAttr(buffer, &attr);
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "GetBufferAttr failed");
       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

   <!-- @[Player::AudioDecInputThread](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/sample/player/output/audio/PlayerAudioOutput.cpp) -->

   ``` C++
   void Player::AudioDecInputThread()
   {
       while (isStarted_ && audioWorkerRunning_) {
           WaitIfPaused(true);
           CHECK_AND_BREAK_LOG(isStarted_ && audioWorkerRunning_, "Decoder input thread out");
           std::shared_ptr<CodecBufferInfo> bufferInfo = audioDecContext_->inputBufferQueue.Dequeue();
           std::shared_lock<std::shared_mutex> codecLock(audioDecContext_->codecMutex);
           CHECK_AND_BREAK_LOG(isStarted_ && audioWorkerRunning_, "Work done, thread out");
           CHECK_AND_CONTINUE_LOG(bufferInfo != nullptr, "Buffer queue is empty, continue");
           audioDecContext_->inputFrameCount++;
           int32_t ret = demuxer_->ReadSample(demuxer_->GetAudioTrackId(), bufferInfo->buffer, bufferInfo->attr);
           if (ret != AVCODEC_SAMPLE_ERR_OK) {
               AVCODEC_SAMPLE_LOGE("Read audio sample failed");
               playbackFailed_ = true;
               isStarted_ = false;
               break;
           }
           ret = audioDecoder_->PushInputBuffer(*bufferInfo);
           if (ret != AVCODEC_SAMPLE_ERR_OK) {
               playbackFailed_ = true;
               isStarted_ = false;
               break;
           }
           CHECK_AND_BREAK_LOG(!(bufferInfo->attr.flags & AVCODEC_BUFFER_FLAGS_EOS), "Catch EOS, thread out");
       }
   }
   ```

10. Destroy the demuxer instance.

    <!-- @[Demuxer::Release](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/demuxer.cpp) -->

    ``` C++
    int32_t Demuxer::Release()
    {
        std::lock_guard<std::mutex> lock(demuxerMutex_);
        // After OH_AVDemuxer_Destroy succeeds, manually set the instance to nullptr. Repeated calls on the same instance cause program errors.
        // Destroy Demuxer before Source. The application manages fd; the demuxing module does not close it.
        if (demuxer_ != nullptr) {
            OH_AVDemuxer_Destroy(demuxer_);
            demuxer_ = nullptr;
        }
        if (source_ != nullptr) {
            OH_AVSource_Destroy(source_);
            source_ = nullptr;
        }
        return AVCODEC_SAMPLE_ERR_OK;
    }
    ```

    > **NOTE**
    >
    > - After **OH_AVSource_Destroy** or **OH_AVDemuxer_Destroy** succeeds, manually set the instance to **nullptr**.
    >
    > - Repeated calls on the same instance cause program errors.
    >
    > - Destroy Demuxer before Source.
    >
    > - The application manages the FD; the demuxing module does not close it.

## Appendix
### Supported File-Level Attributes

> **NOTE**
>
> - Attribute data can be obtained only during normal demuxing. If the file information is incorrect or missing, demuxing will be abnormal and data cannot be obtained.
> - Data in the GBK character set is converted to UTF-8 before being provided. To convert data in other character sets to UTF-8, you need to perform the conversion yourself. For details, see [icu4c](../../reference/native-lib/icu4c.md).
> - Since API version 23, for some OGG resources, attributes such as OH_MD_KEY_TITLE, OH_MD_KEY_ARTIST, and OH_MD_KEY_ALBUM are stored in track attributes and can be obtained from track-level attributes.
> - For data types and detailed value ranges, see [Media Data Key-Value Pairs](../../reference/apis-avcodec-kit/capi-codecbase.md#media-data-key-value-pairs).

**Table 1** Supported file-level attributes
| Name| Description|
| -- | -- |
|OH_MD_KEY_TITLE|Title.|
|OH_MD_KEY_ARTIST|Artist.|
|OH_MD_KEY_ALBUM|Album.|
|OH_MD_KEY_ALBUM_ARTIST|Album artist.|
|OH_MD_KEY_DATE|Date.|
|OH_MD_KEY_COMMENT|Comment.|
|OH_MD_KEY_GENRE|Genre.|
|OH_MD_KEY_COPYRIGHT|Copyright.|
|OH_MD_KEY_LANGUAGE|Language.|
|OH_MD_KEY_DESCRIPTION|Description.|
|OH_MD_KEY_LYRICS|Lyrics.|
|OH_MD_KEY_TRACK_COUNT|Track count.|
|OH_MD_KEY_DURATION|Duration.|
|OH_MD_KEY_START_TIME|Start time.|

### Supported Track-Level Attributes

> **NOTE**
>
> Attribute data can be obtained only during normal demuxing. If the file information is incorrect or missing, demuxing will be abnormal and data cannot be obtained.
> The attribute range of auxiliary tracks is consistent with the actual media type (audio or video).
> 
> For data types and detailed value ranges, see [Media Data Key-Value Pairs](../../reference/apis-avcodec-kit/capi-codecbase.md#media-data-key-value-pairs).

**Table 2** Supported track-level attributes
| Name| Description| Supported by Video Tracks| Supported by Audio Tracks| Supported by Subtitle Tracks| Supported by Auxiliary Tracks|
| -- | -- | -- | -- | -- | -- |
|OH_MD_KEY_CODEC_MIME|Stream codec type.|Supported|Supported|Supported|Supported|
|OH_MD_KEY_TRACK_TYPE|Stream track type.|Supported|Supported|Supported|Supported|
|OH_MD_KEY_TRACK_START_TIME|Start time of the stream.|Supported|Supported|Supported|Supported|
|OH_MD_KEY_BITRATE|Stream bit rate.|Supported|Supported|Not supported|Supported|
|OH_MD_KEY_LANGUAGE|Stream language type.|Supported|Supported|Not supported|Supported|
|OH_MD_KEY_CODEC_CONFIG|Codec-specific data. In the case of video, a parameter set is transferred. In the case of audio, parameter configuration information of the decoder is transferred.|Supported|Supported|Not supported|Supported|
|OH_MD_KEY_WIDTH|Video stream width.|Supported|Not supported|Not supported|Supported|
|OH_MD_KEY_HEIGHT|Video stream height.|Supported|Not supported|Not supported|Supported|
|OH_MD_KEY_FRAME_RATE|Video stream frame rate.|Supported|Not supported|Not supported|Supported|
|OH_MD_KEY_ROTATION|Rotation angle of the video stream.|Supported|Not supported|Not supported|Supported|
|OH_MD_KEY_VIDEO_SAR|Aspect ratio of the video stream sample.|Supported|Not supported|Not supported|Supported|
|OH_MD_KEY_PROFILE|Encoding profile of the video stream. This key is valid only for H.265 streams.|Supported|Not supported|Not supported|Supported|
|OH_MD_KEY_RANGE_FLAG|Video YUV value range flag of the video stream. This key is valid only for H.265 streams.|Supported|Not supported|Not supported|Supported|
|OH_MD_KEY_COLOR_PRIMARIES|Video primary color of the video stream. This key is valid only for H.265 streams.|Supported|Not supported|Not supported|Supported|
|OH_MD_KEY_TRANSFER_CHARACTERISTICS|Video transfer characteristics of the video stream. This key is valid only for H.265 streams.|Supported|Not supported|Not supported|Supported|
|OH_MD_KEY_MATRIX_COEFFICIENTS|Video matrix coefficient. This key is valid only for H.265 streams.|Supported|Not supported|Not supported|Supported|
|OH_MD_KEY_VIDEO_IS_HDR_VIVID|Flag indicating whether the video stream is HDR Vivid. This key is valid only for HDR Vivid streams.|Supported|Not supported|Not supported|Supported|
|OH_MD_KEY_AUD_SAMPLE_RATE|Audio stream sample rate.|Not supported|Supported|Not supported|Supported|
|OH_MD_KEY_AUD_CHANNEL_COUNT|Number of audio stream channels.|Not supported|Supported|Not supported|Supported|
|OH_MD_KEY_CHANNEL_LAYOUT|Encoding channel layout required by the audio stream.|Not supported|Supported|Not supported|Supported|
|OH_MD_KEY_AUDIO_SAMPLE_FORMAT|Audio stream sample format.|Not supported|Supported|Not supported|Supported|
|OH_MD_KEY_AAC_IS_ADTS|AAC format. This key is valid only for AAC streams.|Not supported|Supported|Not supported|Supported|
|OH_MD_KEY_BITS_PER_CODED_SAMPLE|Number of bits per coded sample in the audio stream.|Not supported|Supported|Not supported|Supported|
|OH_MD_KEY_REFERENCE_TRACK_IDS|Reference relationship between media file tracks.|Supported|Supported|Supported|Supported|
|OH_MD_KEY_TRACK_REFERENCE_TYPE|Auxiliary track type of the media file.|Not supported|Not supported|Not supported|Supported|
|OH_MD_KEY_TRACK_DESCRIPTION|Description of the auxiliary track of the media file.|Not supported|Not supported|Not supported|Supported|
