# getSmsShortCodeType（系统接口）

## 导入模块

```TypeScript
import { sms } from '@kit.TelephonyKit';
```

## getSmsShortCodeType

```TypeScript
function getSmsShortCodeType(slotId: number, destAddr: string): Promise<SmsShortCodeType>
```

获取拟发送短信的目标地址短码类型

**起始版本：** 23

**需要权限：** ohos.permission.SEND_MESSAGES

**模型约束：** 此接口可在Stage模型和FA模型下使用。

<!--Device-sms-function getSmsShortCodeType(slotId: int, destAddr: string): Promise<SmsShortCodeType>--><!--Device-sms-function getSmsShortCodeType(slotId: int, destAddr: string): Promise<SmsShortCodeType>-End-->

**系统能力：** SystemCapability.Telephony.SmsMms

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| slotId | number | 是 | Indicates the ID of the slot holding the SIM card for sending SMS messages. The value `0` indicates card slot 1, and the value `1` indicates card slot 2. |
| destAddr | string | 是 | Indicates the destination address of the sending SMS. <br>取值范围:[0,+∞) @returns { Promise<SmsShortCodeType> } 返回发送目标地址的短信短码类型 @throws { BusinessError } 201 - Permission denied. @throws { BusinessError } 202 - Nonsystem applications use system APIs. @throws { BusinessError } 8300001 - Invalid parameter value. @throws { BusinessError } 8300002 - Operation failed. Cannot connect to service. @throws { BusinessError } 8300003 - System internal error. @throws { BusinessError } 8300004 - Do not have sim card. @throws { BusinessError } 8300999 - Unknown error code. @syscap SystemCapability.Telephony.SmsMms @systemapi Hide this for inner system use. @FaAndStageModel @since 23 dynamic&static |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) |  |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) |  |
| [8300001](../errorcode-telephony.md#8300001-输入参数不在处理范围内) |  |
| [8300002](../errorcode-telephony.md#8300002-服务连接失败) |  |
| [8300003](../errorcode-telephony.md#8300003-系统内部错误) |  |
| [8300004](../errorcode-telephony.md#8300004-未识别sim卡) |  |
| [8300999](../errorcode-telephony.md#8300999-内部错误) |  |

<!--Del-->
**示例**

```TypeScript
import { sms } from '@kit.TelephonyKit';
import { BusinessError } from '@kit.BasicServicesKit';

let slotId: number = 0;
let destAddr: string = '10086';

sms.getSmsShortCodeType(slotId, destAddr)
    .then((type: sms.SmsShortCodeType) => {
        console.info('getSmsShortCodeType succeed, type: ${type}');
    }).catch((err: BusinessError) => {
        console.error('getSmsShortCodeType failed, code: ${err.code}, message: ${err.message}');
    });
```

<!--DelEnd-->
