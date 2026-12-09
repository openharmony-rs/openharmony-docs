# Adding C2PA Content Credentials to Captured Photos (ArkTS)
<!--Kit: Camera Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @qano-->
<!--Designer: @leo_ysl-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=0f7111398eaa2e982065663193a944ebec26b8aa translatedAt=2026-12-08T02:45:57.498Z nl=1 -->

Starting from API version 26.0.1, you can add Content Credentials to captured photos to verify their origin and integrity. Use the signing APIs to sign a photo and optionally include an author name and ID. You can view the signing information in Gallery. Content Credentials are an industry standard for securely communicating the origin and history of media files. The standard was developed by the Coalition for Content Provenance and Authenticity (C2PA) and is supported by many leading companies.

## When to Use

Enable Content Credentials signing when your application needs to show that a photo was captured by a specific device, application, and user and has not been altered since capture. The photo is signed as it is generated, and the resulting file includes the credentials.

After signing:

- The photo file includes C2PA Content Credentials with the signing information and, if provided, the author name and ID.

- You can view the photo's signing information in the system Gallery.

- Tools or platforms that support C2PA verification can read the credentials and verify the photo's origin and integrity. Verification fails if the content has been altered.

## Constraints

- This feature requires a network connection. Keep the device online when calling the relevant APIs. The feature may not work offline.

- The author name and ID are optional. If omitted, the signing information does not include author information. If provided, the signing information includes these values. Make sure they are accurate and traceable.

- Content Credentials only verify origin and integrity. They do not encrypt the photo or interfere with opening or sharing it.

> **NOTE**
>
> - Enabling Content Credentials increases the time it takes to generate the photo. Use them in scenarios that do not involve continuous capture.
>
> - Your application supplies the author name and ID. The system does not validate their authenticity.
>
> - Editing the photo may invalidate the original credentials. Sign the photo again if needed.

## How to Develop

For details about the APIs, see [@ohos.multimedia.camera (Camera Management)](../../reference/apis-camera-kit/arkts-apis-camera.md).

1. Import the camera module, which provides camera-related properties and methods.

   ```ts
   import { camera } from '@kit.CameraKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   ```

2. Configure the signing information.

   ```ts
   private signature: camera.C2PASignatureConfig = {
     // These values are examples. Replace them with actual signing information.
     authorName: 'wang',
     authorID: '1234'
   };
   ```

3. Use the following APIs to configure C2PA signing:

   - [isC2PASignatureSupported](../../reference/apis-camera-kit/arkts-apis-camera-PhotoOutput.md#isc2pasignaturesupported) checks whether the device supports C2PA signing.
   - [configureC2PASignature](../../reference/apis-camera-kit/arkts-apis-camera-PhotoOutput.md#configurec2pasignature) enables or disables C2PA signing. To include the author name and ID, supply them in the signing configuration.

   <!-- @[enable_c2pa](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoAndVideoCamera/camera/src/main/ets/cameramanagers/PhotoManager.ets) -->

   ``` TypeScript
   public configC2PA() {
     if (this.output && this.output.isC2PASignatureSupported()) {
       this.output.configureC2PASignature(true, this.signature);
     }
   }
   ```
