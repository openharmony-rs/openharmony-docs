# AdInteractionListener

```TypeScript
export interface AdInteractionListener
```

Defines the ad status change callback.

**Since:** 11

<!--Device-advertising-export interface AdInteractionListener--><!--Device-advertising-export interface AdInteractionListener-End-->

**System capability:** SystemCapability.Advertising.Ads

## Modules to Import

```TypeScript
import { advertising } from '@kit.AdsKit';
```

## onStatusChanged

```TypeScript
onStatusChanged(status: string, ad: Advertisement, data: string)
```

Called when the ad display status changes.

**Since:** 11

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-AdInteractionListener-onStatusChanged(status: string, ad: Advertisement, data: string)--><!--Device-AdInteractionListener-onStatusChanged(status: string, ad: Advertisement, data: string)-End-->

**System capability:** SystemCapability.Advertising.Ads

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| status | string | Yes | Ad show status.<br>           - onAdLoad: Ad loaded successfully.<br>           - onAdFail: Ad failed to load.<br>           - onAdOpen: Ad opened.<br>           - onAdClick: Ad clicked.<br>           - onAdClose: Ad closed.<br>           - onMediaProgress: Ad playback progress.<br>           - onMediaStart: Ad playback started.<br>           - onMediaPause: Ad playback paused.<br>           - onMediaStop: Ad playback stopped.<br>           - onMediaComplete: Ad playback completed.<br>           - onMediaCountdown: Ad countdown.<br>           - onMediaError: Ad playback failed.<br>           - onLandscape: Full-screen button clicked in portrait mode.<br>           - onPortrait: Back button clicked in full-screen mode.<br>           - onBackClicked: Back button clicked.<br>           - onAdSubWindow: Sheet opened.<br> |
| ad | [Advertisement](arkts-ads-advertising-advertisement-t.md) | Yes | Content of the ad. |
| data | string | Yes | Extended information. When **status** is **onAdClose**, the data value is the close reason, described as follows:<br>           - adShowEnded: Ad show ended.<br>           - adCloseBtnClicked: Close button clicked.<br>           - adSkipBtnClicked: Skip button clicked.<br>           - adFeedbackClosed: The ad is closed due to negative feedback.<br>           - adBackgroundClosed: The splash ad is closed when the app switches to the background.<br> |

**Examples**

```TypeScript
import { advertising } from '@kit.AdsKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const adInteractionListener: advertising.AdInteractionListener = {
  onStatusChanged: (status: string, ad: advertising.Advertisement, data: string) => {
    switch (status) {
      case 'onAdLoad':
        hilog.info(0x0000, 'testTag', 'Status is onAdLoad');
        break;
      case 'onAdFail':
        hilog.error(0x0000, 'testTag', 'Status is onAdFail');
        break;
      case 'onAdOpen':
        hilog.info(0x0000, 'testTag', 'Status is onAdOpen');
        break;
      case 'onAdClick':
        hilog.info(0x0000, 'testTag', 'Status is onAdClick');
        break;
      case 'onAdClose':
        // The data value is the close reason.
        hilog.info(0x0000, 'testTag', `Status is onAdClose, Close Reason is ${data}`);
        if (data === 'adShowEnded') {
          // The close reason is that the ad show has ended. You can add processing logic based on the actual scenario.
        }
        break;
      case 'onMediaProgress':
        hilog.info(0x0000, 'testTag', 'Status is onMediaProgress');
        break;
      case 'onMediaStart':
        hilog.info(0x0000, 'testTag', 'Status is onMediaStart');
        break;
      case 'onMediaPause':
        hilog.info(0x0000, 'testTag', 'Status is onMediaPause');
        break;
      case 'onMediaStop':
        hilog.info(0x0000, 'testTag', 'Status is onMediaStop');
        break;
      case 'onMediaComplete':
        hilog.info(0x0000, 'testTag', 'Status is onMediaComplete');
        break;
      case 'onMediaCountDown':
        hilog.info(0x0000, 'testTag', 'Status is onMediaCountDown');
        break;
      case 'onMediaError':
        hilog.info(0x0000, 'testTag', 'Status is onMediaError');
        break;
      case 'onLandscape':
        hilog.info(0x0000, 'testTag', 'Status is onLandscape');
        break;
      case 'onPortrait':
        hilog.info(0x0000, 'testTag', 'Status is onPortrait');
        break;
      case 'onBackClicked':
        hilog.info(0x0000, 'testTag', 'Status is onBackClicked');
        break;
      default:
        break;
    }
  }
}
```
