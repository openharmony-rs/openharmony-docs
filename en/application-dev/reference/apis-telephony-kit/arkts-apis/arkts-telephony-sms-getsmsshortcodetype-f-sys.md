# getSmsShortCodeType (System API)

## Modules to Import

```TypeScript
import { sms } from '@kit.TelephonyKit';
```

## getSmsShortCodeType

```TypeScript
function getSmsShortCodeType(slotId: number, destAddr: string): Promise<SmsShortCodeType>
```

Get the SMS short code type of the destination address.

**Since:** 23

**Required permissions:** ohos.permission.SEND_MESSAGES

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-sms-function getSmsShortCodeType(slotId: int, destAddr: string): Promise<SmsShortCodeType>--><!--Device-sms-function getSmsShortCodeType(slotId: int, destAddr: string): Promise<SmsShortCodeType>-End-->

**System capability:** SystemCapability.Telephony.SmsMms

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| slotId | number | Yes | Indicates the ID of the slot holding the SIM card for sending SMS messages. The value `0` indicates card slot 1, and the value `1` indicates card slot 2. |
| destAddr | string | Yes | Indicates the destination address of the sending SMS. <br>Value range:[0,+∞) @returns { Promise<SmsShortCodeType> } Returns the SMS short code type of the sending destination address. @throws { BusinessError } 201 - Permission denied. @throws { BusinessError } 202 - Nonsystem applications use system APIs. @throws { BusinessError } 8300001 - Invalid parameter value. @throws { BusinessError } 8300002 - Operation failed. Cannot connect to service. @throws { BusinessError } 8300003 - System internal error. @throws { BusinessError } 8300004 - Do not have sim card. @throws { BusinessError } 8300999 - Unknown error code. @syscap SystemCapability.Telephony.SmsMms @systemapi Hide this for inner system use. @FaAndStageModel @since 23 dynamic&static |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) |  |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) |  |
| [8300001](../errorcode-telephony.md#8300001-input-parameter-value-out-of-range) |  |
| [8300002](../errorcode-telephony.md#8300002-service-connection-error) |  |
| [8300003](../errorcode-telephony.md#8300003-system-internal-error) |  |
| [8300004](../errorcode-telephony.md#8300004-sim-card-not-detected) |  |
| [8300999](../errorcode-telephony.md#8300999-internal-error) |  |
