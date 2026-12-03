# setBluetoothScanMode

## 导入模块

```TypeScript
import { connection } from '@kit.ConnectivityKit';
```

## setBluetoothScanMode

```TypeScript
function setBluetoothScanMode(mode: ScanMode, duration: number): void
```

设置蓝牙扫描模式，决定本机设备是否可被连接，或者可被发现。搭配[onScanModeChange](arkts-connectivity-connection-onscanmodechange-f.md#onscanmodechange-1)接口使用，可实时监听蓝牙扫描模式变更事件。

**起始版本：** 10

**需要权限：** ohos.permission.ACCESS_BLUETOOTH

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-connection-function setBluetoothScanMode(mode: ScanMode, duration: int): void--><!--Device-connection-function setBluetoothScanMode(mode: ScanMode, duration: int): void-End-->

**系统能力：** SystemCapability.Communication.Bluetooth.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| mode | [ScanMode](arkts-connectivity-connection-scanmode-e.md) | 是 | 蓝牙扫描模式。当扫描模式为SCAN_MODE_GENERAL_DISCOVERABLE时，超出duration持续时间（不为0），扫描模式会重新设置为SCAN_MODE_CONNECTABLE。 |
| duration | number | 是 | 设备可被发现的持续时间，取值范围：[0, +∞)，单位：ms。设置为0则表示持续可发现。 @throws { BusinessError } 201 - Permission verification failed. The application does not have the permission required to call the API. @throws { BusinessError } 801 - Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. @throws { BusinessError } 2900001 - Service stopped. @throws { BusinessError } 2900003 - Bluetooth disabled. @throws { BusinessError } 2900099 - Operation failed. @syscap SystemCapability.Communication.Bluetooth.Core @stagemodelonly @since 10 dynamic @since 23 static |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) |  |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) |  |
| [2900001](../errorcode-bluetoothManager.md#2900001-蓝牙服务停止) |  |
| [2900003](../errorcode-bluetoothManager.md#2900003-蓝牙开关关闭) |  |
| [2900099](../errorcode-bluetoothManager.md#2900099-操作失败) |  |

**示例**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';
try {
    // 设置为可连接可发现才可被对端设备扫描到，可以连接。
    connection.setBluetoothScanMode(connection.ScanMode.SCAN_MODE_CONNECTABLE_GENERAL_DISCOVERABLE, 100);
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
