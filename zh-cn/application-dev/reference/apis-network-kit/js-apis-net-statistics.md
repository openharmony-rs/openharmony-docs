# @ohos.net.statistics (流量管理)

<!--Kit: Network Kit-->
<!--Subsystem: Communication-->
<!--Owner: @wmyao_mm-->
<!--Designer: @guo-min_net-->
<!--Tester: @tongxilin-->
<!--Adviser: @zhang_yixin13-->

流量管理模块提供获取指定网卡实时上行、下行流量等能力。

> **说明：**
>
> - 本模块同时支持ArkTS-Dyn、ArkTS-Sta。
>
>
> - 本模块首批接口从 API version 10 开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

```js
import { statistics } from '@kit.NetworkKit';
```

## statistics.getIfaceRxBytes

ArkTS-Dyn: getIfaceRxBytes(nic: string, callback: AsyncCallback\<number>): void

ArkTS-Sta: getIfaceRxBytes(nic: string, callback: AsyncCallback\<long>): void

获取指定网卡实时下行流量。使用callback异步回调。

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 10

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名   | 类型                                                         | 必填 | 说明                                                         |
| -------- | ------------------------------------------------------------ | ---- | ------------------------------------------------------------ |
| nic      | string                                                       | 是   | 指定查询的网卡名。                                           |
| callback | ArkTS-Dyn: AsyncCallback\<number><br />ArkTS-Sta: AsyncCallback\<long> | 是   | 回调函数。当成功获取网卡实时下行流量时，error为undefined，stats 为获取到的网卡实时下行流量(单位:字节)；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 401       | Parameter error.                             |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |
| 2103005   | Failed to read the system map.               |
| 2103011   | Failed to create a system map.               |
| 2103012   | Failed to obtain the NIC name.               |

**示例：**

ArkTS-Dyn示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

statistics.getIfaceRxBytes("wlan0", (error: BusinessError, stats: number) => {
  console.error(JSON.stringify(error));
  console.info(JSON.stringify(stats));
});
```

ArkTS-Sta示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

statistics.getIfaceRxBytes("wlan0", (error: BusinessError|null, stats: long|undefined) => {
  console.error(JSON.stringify(error));
  console.info(JSON.stringify(stats));
});
```

## statistics.getIfaceRxBytes

ArkTS-Dyn: getIfaceRxBytes(nic: string): Promise\<number>

ArkTS-Sta: getIfaceRxBytes(nic: string): Promise\<long>

获取指定网卡实时下行流量，使用Promise异步回调。

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 10

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型   | 必填 | 说明               |
| ------ | ------ | ---- | ------------------ |
| nic    | string | 是   | 指定查询的网卡名。 |

**返回值：**
| 类型 | 说明 |
| -------- | -------- |
| ArkTS-Dyn: Promise\<number><br />ArkTS-Sta: Promise\<long> | Promise对象，返回网卡实时下行流量(单位:字节)。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 401       | Parameter error.                             |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |
| 2103005   | Failed to read the system map.               |
| 2103011   | Failed to create a system map.               |
| 2103012   | Failed to obtain the NIC name.               |

**示例：**

ArkTS-Dyn示例：
```js
import { statistics } from '@kit.NetworkKit';

statistics.getIfaceRxBytes("wlan0").then((stats: number) => {
  console.info(JSON.stringify(stats));
});
```

ArkTS-Sta示例：
```js
import { statistics } from '@kit.NetworkKit';

statistics.getIfaceRxBytes("wlan0").then((stats: long) => {
  console.info(JSON.stringify(stats));
});
```

## statistics.getIfaceTxBytes

ArkTS-Dyn: getIfaceTxBytes(nic: string, callback: AsyncCallback\<number>): void

ArkTS-Sta: getIfaceTxBytes(nic: string, callback: AsyncCallback\<long>): void

获取指定网卡实时上行流量。使用callback异步回调。

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 10

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名   | 类型                                                         | 必填 | 说明                                                         |
| -------- | ------------------------------------------------------------ | ---- | ------------------------------------------------------------ |
| nic      | string                                                       | 是   | 指定查询的网卡名。                                           |
| callback | ArkTS-Dyn: AsyncCallback\<number><br />ArkTS-Sta: AsyncCallback\<long> | 是   | 回调函数。当成功获取网卡实时上行流量时，error为undefined，stats 为获取到的网卡实时上行流量(单位:字节)；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 401       | Parameter error.                             |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |
| 2103005   | Failed to read the system map.               |
| 2103011   | Failed to create a system map.               |
| 2103012   | Failed to obtain the NIC name.               |

**示例：**

ArkTS-Dyn示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

statistics.getIfaceTxBytes("wlan0", (error: BusinessError, stats: number) => {
  console.error(JSON.stringify(error));
  console.info(JSON.stringify(stats));
});
```

ArkTS-Sta示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

statistics.getIfaceTxBytes("wlan0", (error: BusinessError|null, stats: long|undefined) => {
  console.error(JSON.stringify(error));
  console.info(JSON.stringify(stats));
});
```

## statistics.getIfaceTxBytes

ArkTS-Dyn: getIfaceTxBytes(nic: string): Promise\<number>

ArkTS-Sta: getIfaceTxBytes(nic: string): Promise\<long>

获取指定网卡实时上行流量。使用Promise异步回调。

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 10

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型   | 必填 | 说明               |
| ------ | ------ | ---- | ------------------ |
| nic    | string | 是   | 指定查询的网卡名。 |

**返回值：**
| 类型 | 说明 |
| -------- | -------- |
| ArkTS-Dyn: Promise\<number><br />ArkTS-Sta: Promise\<long> | Promise对象，返回网卡实时上行流量(单位:字节)。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 401       | Parameter error.                             |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |
| 2103005   | Failed to read the system map.               |
| 2103011   | Failed to create a system map.               |
| 2103012   | Failed to obtain the NIC name.               |

**示例：**

ArkTS-Dyn示例：
```js
import { statistics } from '@kit.NetworkKit';

statistics.getIfaceTxBytes("wlan0").then((stats: number) => {
  console.info(JSON.stringify(stats));
});
```

ArkTS-Sta示例：
```js
import { statistics } from '@kit.NetworkKit';

statistics.getIfaceTxBytes("wlan0").then((stats: long) => {
  console.info(JSON.stringify(stats));
});
```

## statistics.getCellularRxBytes

ArkTS-Dyn: getCellularRxBytes(callback: AsyncCallback\<number>): void

ArkTS-Sta: getCellularRxBytes(callback: AsyncCallback\<long>): void

获取当前已处于连接状态的蜂窝网络对应的网卡从最近一次开机开始至接口调用时刻的下行流量总和（单位：字节）。使用callback异步回调。

> **说明：**
>
> - 在API版本26.1.0之前，请在蜂窝网络处于连接状态时调用本接口，否则将抛出错误码2103012。
> - 从API版本26.1.0开始，蜂窝网络未连接时也可调用本接口，查询已消耗的下行蜂窝网络流量数据。

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 10

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名   | 类型                   | 必填 | 说明                                                                                                                    |
| -------- | ---------------------- | ---- | ---------------------------------------------------------------------------------------------------------------------- |
| callback | ArkTS-Dyn: AsyncCallback\<number><br>ArkTS-Sta: AsyncCallback\<long> | 是   | 回调函数。当成功获取蜂窝实时下行流量时，error为undefined，stats 为获取到的蜂窝实时下行流量(单位:字节)；否则为错误对象。    |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |
| 2103005   | Failed to read the system map.               |
| 2103011   | Failed to create a system map.               |
| 2103012   | Failed to obtain the NIC name. </br>适用版本：10-26.0.1              |

**示例：**

ArkTS-Dyn示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

statistics.getCellularRxBytes((error: BusinessError, stats: number) => {
  console.error(JSON.stringify(error));
  console.info(JSON.stringify(stats));
});
```

ArkTS-Sta示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

statistics.getCellularRxBytes((error: BusinessError|null, stats: long|undefined) => {
  console.error(JSON.stringify(error));
  console.info(JSON.stringify(stats));
});
```

## statistics.getCellularRxBytes

ArkTS-Dyn: getCellularRxBytes(): Promise\<number>

ArkTS-Sta: getCellularRxBytes(): Promise\<long>

获取当前已处于连接状态的蜂窝网络对应的网卡从最近一次开机开始至接口调用时刻的下行流量总和（单位：字节）。使用Promise异步回调。

> **说明：**
>
> - 在API版本26.1.0之前，请在蜂窝网络处于连接状态时调用本接口，否则将抛出错误码2103012。
> - 从API版本26.1.0开始，蜂窝网络未连接时也可调用本接口，查询已消耗的下行蜂窝网络流量数据。

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 10

**ArkTS-Sta起始版本：** 23

**返回值：**
| 类型 | 说明 |
| -------- | -------- |
| ArkTS-Dyn: Promise\<number><br>ArkTS-Sta: Promise\<long> | Promise对象，返回蜂窝实时下行流量(单位:字节)。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |
| 2103005   | Failed to read the system map.               |
| 2103011   | Failed to create a system map.               |
| 2103012   | Failed to obtain the NIC name. </br>适用版本：10-26.0.1              |

**示例：**

ArkTS-Dyn示例：
```js
import { statistics } from '@kit.NetworkKit';

statistics.getCellularRxBytes().then((stats: number) => {
  console.info(JSON.stringify(stats));
});
```

ArkTS-Sta示例：
```js
import { statistics } from '@kit.NetworkKit';

statistics.getCellularRxBytes().then((stats: long) => {
  console.info(JSON.stringify(stats));
});
```

## statistics.getCellularTxBytes

ArkTS-Dyn: getCellularTxBytes(callback: AsyncCallback\<number>): void

ArkTS-Sta: getCellularTxBytes(callback: AsyncCallback\<long>): void

获取当前已处于连接状态的蜂窝网络对应的网卡从最近一次开机开始至接口调用时刻的上行流量总和（单位：字节）。使用callback异步回调。

> **说明：**
>
> - 在API版本26.1.0之前，请在蜂窝网络处于连接状态时调用本接口，否则将抛出错误码2103012。
> - 从API版本26.1.0开始，蜂窝网络未连接时也可调用本接口，查询已消耗的上行蜂窝网络流量数据。

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 10

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名   | 类型                   | 必填 | 说明                                                                                                                    |
| -------- | ---------------------- | ---- | ---------------------------------------------------------------------------------------------------------------------- |
| callback | ArkTS-Dyn: AsyncCallback\<number><br>ArkTS-Sta: AsyncCallback\<long> | 是   | 回调函数。当成功获取蜂窝实时上行流量时，error为undefined，stats 为获取到的蜂窝实时上行流量(单位:字节)；否则为错误对象。    |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |
| 2103005   | Failed to read the system map.               |
| 2103011   | Failed to create a system map.               |
| 2103012   | Failed to obtain the NIC name. </br>适用版本：10-26.0.1             |

**示例：**

ArkTS-Dyn示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

statistics.getCellularTxBytes((error: BusinessError, stats: number) => {
  console.error(JSON.stringify(error));
  console.info(JSON.stringify(stats));
});
```

ArkTS-Sta示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

statistics.getCellularTxBytes((error: BusinessError|null, stats: long|undefined) => {
  console.error(JSON.stringify(error));
  console.info(JSON.stringify(stats));
});
```

## statistics.getCellularTxBytes

ArkTS-Dyn: getCellularTxBytes(): Promise\<number>

ArkTS-Sta: getCellularTxBytes(): Promise\<long>

获取当前已处于连接状态的蜂窝网络对应的网卡从最近一次开机开始至接口调用时刻的上行流量总和（单位：字节）。使用Promise异步回调。

> **说明：**
>
> - 在API版本26.1.0之前，请在蜂窝网络处于连接状态时调用本接口，否则将抛出错误码2103012。
> - 从API版本26.1.0开始，蜂窝网络未连接时也可调用本接口，查询已消耗的上行蜂窝网络流量数据。

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 10

**ArkTS-Sta起始版本：** 23

**返回值：**
| 类型 | 说明 |
| -------- | -------- |
| ArkTS-Dyn: Promise\<number><br>ArkTS-Sta: Promise\<long> | Promise对象，返回蜂窝实时上行流量(单位:字节)。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |
| 2103005   | Failed to read the system map.               |
| 2103011   | Failed to create a system map.               |
| 2103012   | Failed to obtain the NIC name. </br>适用版本：10-26.0.1              |

**示例：**

ArkTS-Dyn示例：
```js
import { statistics } from '@kit.NetworkKit';

statistics.getCellularTxBytes().then((stats: number) => {
  console.info(JSON.stringify(stats));
});
```

ArkTS-Sta示例：
```js
import { statistics } from '@kit.NetworkKit';

statistics.getCellularTxBytes().then((stats: long) => {
  console.info(JSON.stringify(stats));
});
```

## statistics.getAllRxBytes

ArkTS-Dyn: getAllRxBytes(callback: AsyncCallback\<number>): void

ArkTS-Sta: getAllRxBytes(callback: AsyncCallback\<long>): void

获取所有网卡实时下行流量。使用callback异步回调。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 15开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 10

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名   | 类型                                                         | 必填 | 说明                                                         |
| -------- | ------------------------------------------------------------ | ---- | ------------------------------------------------------------ |
| callback | ArkTS-Dyn: AsyncCallback\<number><br />ArkTS-Sta: AsyncCallback\<long> | 是   | 回调函数。当成功获取所有网卡实时下行流量，error为undefined，stats 为获取到的所有网卡实时下行流量(单位:字节)；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 2100002   | Failed to connect to the service. |
| 2100003   | System internal error.                       |
| 2103005   | Failed to read the system map.               |
| 2103011   | Failed to create a system map.               |

**示例：**

ArkTS-Dyn示例：
```js
import { statistics } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

statistics.getAllRxBytes((error: BusinessError, stats: number) => {
  console.error(JSON.stringify(error));
  console.info(JSON.stringify(stats));
});
```

ArkTS-Sta示例：
```js
import { statistics } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

statistics.getAllRxBytes((error: BusinessError|null, stats: long|undefined) => {
  console.error(JSON.stringify(error));
  console.info(JSON.stringify(stats));
});
```

## statistics.getAllRxBytes

ArkTS-Dyn: getAllRxBytes(): Promise\<number>

ArkTS-Sta: getAllRxBytes(): Promise\<long>

获取所有网卡实时下行流量。使用Promise异步回调。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 15开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 10

**ArkTS-Sta起始版本：** 23

**返回值：**
| 类型 | 说明 |
| -------- | -------- |
| ArkTS-Dyn: Promise\<number><br />ArkTS-Sta: Promise\<long> | Promise对象，返回所有网卡实时下行流量(单位:字节)。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |
| 2103005   | Failed to read the system map.               |
| 2103011   | Failed to create a system map.               |

**示例：**

ArkTS-Dyn示例：
```js
import { statistics } from '@kit.NetworkKit';

statistics.getAllRxBytes().then((stats: number) => {
  console.info(JSON.stringify(stats));
});
```

ArkTS-Sta示例：
```js
import { statistics } from '@kit.NetworkKit';

statistics.getAllRxBytes().then((stats: long) => {
  console.info(JSON.stringify(stats));
});
```

## statistics.getAllTxBytes

ArkTS-Dyn: getAllTxBytes(callback: AsyncCallback\<number>): void

ArkTS-Sta: getAllTxBytes(callback: AsyncCallback\<long>): void

获取所有网卡实时上行流量。使用callback异步回调。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 15开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 10

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名   | 类型                                                         | 必填 | 说明                                                         |
| -------- | ------------------------------------------------------------ | ---- | ------------------------------------------------------------ |
| callback | ArkTS-Dyn: AsyncCallback\<number><br />ArkTS-Sta: AsyncCallback\<long> | 是   | 回调函数。当成功获取所有网卡实时上行流量，error为undefined，stats 为获取到的所有网卡实时上行流量(单位:字节)；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |
| 2103005   | Failed to read the system map.               |
| 2103011   | Failed to create a system map.               |

**示例：**

ArkTS-Dyn示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

statistics.getAllTxBytes((error: BusinessError, stats: number) => {
  console.error(JSON.stringify(error));
  console.info(JSON.stringify(stats));
});
```

ArkTS-Sta示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

statistics.getAllTxBytes((error: BusinessError|null, stats: long|undefined) => {
  console.error(JSON.stringify(error));
  console.info(JSON.stringify(stats));
});
```

## statistics.getAllTxBytes

ArkTS-Dyn: getAllTxBytes(): Promise\<number>

ArkTS-Sta: getAllTxBytes(): Promise\<long>

获取所有网卡实时上行流量。使用Promise异步回调。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 15开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 10

**ArkTS-Sta起始版本：** 23

**返回值：**
| 类型 | 说明 |
| -------- | -------- |
| ArkTS-Dyn: Promise\<number><br />ArkTS-Sta: Promise\<long> | Promise对象，返回所有网卡实时上行流量(单位:字节)。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |
| 2103005   | Failed to read the system map.               |
| 2103011   | Failed to create a system map.               |

**示例：**

ArkTS-Dyn示例：
```js
import { statistics } from '@kit.NetworkKit';

statistics.getAllTxBytes().then((stats: number) => {
  console.info(JSON.stringify(stats));
});
```

ArkTS-Sta示例：
```js
import { statistics } from '@kit.NetworkKit';

statistics.getAllTxBytes().then((stats: long) => {
  console.info(JSON.stringify(stats));
});
```

## statistics.getUidRxBytes

ArkTS-Dyn: getUidRxBytes(uid: number, callback: AsyncCallback\<number>): void

ArkTS-Sta: getUidRxBytes(uid: int, callback: AsyncCallback\<long>): void

获取指定应用实时下行流量。使用callback异步回调。

**需要权限：**

- API版本26.0.0之前：N/A
- API版本26.0.0+：ohos.permission.GET_NETWORK_STATS（仅当参数uid数值与接口调用方uid不同时需要申请，即查询非自身应用流量数据时需要申请）

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 10

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名   | 类型                   | 必填 | 说明                                                                                                                    |
| -------- | ---------------------- | ---- | ---------------------------------------------------------------------------------------------------------------------- |
| uid      | ArkTS-Dyn: number<br>ArkTS-Sta: int | 是   | 指定查询的应用 uid。                                                                                                    |
| callback | ArkTS-Dyn: AsyncCallback\<number><br>ArkTS-Sta: AsyncCallback\<long> | 是   | 回调函数。当成功获取应用实时下行流量时，error为undefined，stats 为获取到的应用实时下行流量(单位:字节)；否则为错误对象。    |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 201       | Permission denied. <br>  适用版本：26.0.0+    |
| 401       | Parameter error.                             |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |
| 2103005   | Failed to read the system map.               |
| 2103011   | Failed to create a system map.               |

**示例：**

ArkTS-Dyn示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

statistics.getUidRxBytes(20010038, (error: BusinessError, stats: number) => {
  console.error(JSON.stringify(error));
  console.info(JSON.stringify(stats));
});
```

ArkTS-Sta示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

statistics.getUidRxBytes(20010038, (error: BusinessError|null, stats: long|undefined) => {
  console.error(JSON.stringify(error));
  console.info(JSON.stringify(stats));
});
```

## statistics.getUidRxBytes

ArkTS-Dyn: getUidRxBytes(uid: number): Promise\<number>

ArkTS-Sta: getUidRxBytes(uid: int): Promise\<long>

获取指定应用实时下行流量。使用Promise异步回调。

**需要权限：**

- API版本26.0.0之前：N/A
- API版本26.0.0+：ohos.permission.GET_NETWORK_STATS（仅当参数uid数值与接口调用方uid不同时需要申请，即查询非自身应用流量数据时需要申请）

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 10

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型   | 必填 | 说明                 |
| ------ | ------ | ---- | -------------------- |
| uid    | ArkTS-Dyn: number<br>ArkTS-Sta: int | 是   | 指定查询的应用 uid。 |

**返回值：**
| 类型 | 说明 |
| -------- | -------- |
| ArkTS-Dyn: Promise\<number><br>ArkTS-Sta: Promise\<long> | Promise对象，返回指定应用实时下行流量(单位:字节)。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 201       | Permission denied. <br>  适用版本：26.0.0+    |
| 401       | Parameter error.                             |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |
| 2103005   | Failed to read the system map.               |
| 2103011   | Failed to create a system map.               |

**示例：**

ArkTS-Dyn示例：
```js
import { statistics } from '@kit.NetworkKit';

statistics.getUidRxBytes(20010038).then((stats: number) => {
  console.info(JSON.stringify(stats));
});
```

ArkTS-Sta示例：
```js
import { statistics } from '@kit.NetworkKit';

statistics.getUidRxBytes(20010038).then((stats: long) => {
  console.info(JSON.stringify(stats));
});
```

## statistics.getUidTxBytes

ArkTS-Dyn: getUidTxBytes(uid: number, callback: AsyncCallback\<number>): void

ArkTS-Sta: getUidTxBytes(uid: int, callback: AsyncCallback\<long>): void

获取指定应用实时上行流量。使用callback异步回调。

**需要权限：**

- API版本26.0.0之前：N/A
- API版本26.0.0+：ohos.permission.GET_NETWORK_STATS（仅当参数uid数值与接口调用方uid不同时需要申请，即查询非自身应用流量数据时需要申请）

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 10

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名   | 类型                   | 必填 | 说明                                                                                                                    |
| -------- | ---------------------- | ---- | ---------------------------------------------------------------------------------------------------------------------- |
| uid      | ArkTS-Dyn: number<br>ArkTS-Sta: int | 是   | 指定查询的应用 uid。                                                                                                    |
| callback | ArkTS-Dyn: AsyncCallback\<number><br>ArkTS-Sta: AsyncCallback\<long> | 是   | 回调函数。当成功获取应用实时上行流量时，error为undefined，stats 为获取到的应用实时上行流量(单位:字节)；否则为错误对象。    |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 201       | Permission denied. <br>  适用版本：26.0.0+    |
| 401       | Parameter error.                             |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |
| 2103005   | Failed to read the system map.               |
| 2103011   | Failed to create a system map.               |

**示例：**

ArkTS-Dyn示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

statistics.getUidTxBytes(20010038, (error: BusinessError, stats: number) => {
  console.error(JSON.stringify(error));
  console.info(JSON.stringify(stats));
});
```

ArkTS-Sta示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

statistics.getUidTxBytes(20010038, (error: BusinessError|null, stats: long|undefined) => {
  console.error(JSON.stringify(error));
  console.info(JSON.stringify(stats));
});
```

## statistics.getUidTxBytes

ArkTS-Dyn: getUidTxBytes(uid: number): Promise\<number>

ArkTS-Sta: getUidTxBytes(uid: int): Promise\<long>

获取指定应用实时上行流量。使用Promise异步回调。

**需要权限：**

- API版本26.0.0之前：N/A
- API版本26.0.0+：ohos.permission.GET_NETWORK_STATS（仅当参数uid数值与接口调用方uid不同时需要申请，即查询非自身应用流量数据时需要申请）

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 10

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型   | 必填 | 说明                 |
| ------ | ------ | ---- | -------------------- |
| uid    | ArkTS-Dyn: number<br>ArkTS-Sta: int | 是   | 指定查询的应用 uid。 |

**返回值：**
| 类型 | 说明 |
| -------- | -------- |
| ArkTS-Dyn: Promise\<number><br>ArkTS-Sta: Promise\<long> | Promise对象，返回指定应用实时上行流量(单位:字节)。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 201       | Permission denied. <br>  适用版本：26.0.0+    |
| 401       | Parameter error.                             |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |
| 2103005   | Failed to read the system map.               |
| 2103011   | Failed to create a system map.               |

**示例：**

ArkTS-Dyn示例：
```js
import { statistics } from '@kit.NetworkKit';

statistics.getUidTxBytes(20010038).then((stats: number) => {
  console.info(JSON.stringify(stats));
});
```

ArkTS-Sta示例：
```js
import { statistics } from '@kit.NetworkKit';

statistics.getUidTxBytes(20010038).then((stats: long) => {
  console.info(JSON.stringify(stats));
});
```

## statistics.getUidRxBytesByBearType
 
ArkTS-Dyn: getUidRxBytesByBearType(uid: number): Promise\<NetBytesByBearType>

ArkTS-Sta: getUidRxBytesByBearType(uid: int): Promise\<NetBytesByBearType>
 
按网络类型获取指定应用从最近一次开机开始至接口调用时刻的下行流量总和（单位：字节）。使用Promise异步回调。
 
> **说明：**
>
>- 仅当参数uid数值与接口调用方uid不同时需要申请，即查询非自身应用流量数据时需要申请。
>- 当前仅支持获取蜂窝网络和Wi-Fi网络两种网络类型的下行流量。返回对象中始终包含蜂窝网络和Wi-Fi网络对应的键，对应网络类型未产生流量时其值为0。
>- 多卡设备的蜂窝流量会合并计入蜂窝网络类型。
>- 各网络类型流量之和可能与[getUidRxBytes()](#statisticsgetuidrxbytes-1)的返回值不同，因为后者统计所有网络类型（如蜂窝网络、Wi-Fi网络、以太网）的流量；同时受内核统计口径差异影响，两者可能存在少量偏差。
 
**起始版本**：26.1.0
 
**模型约束**：此接口仅可在Stage模型下使用。
 
**需要权限：** ohos.permission.GET_NETWORK_STATS
 
**系统能力**：SystemCapability.Communication.NetManager.Core
 
**参数：**
 
| 参数名 | 类型   | 必填 | 说明                 |
| ------ | ------ | ---- | -------------------- |
| uid    | number | 是   | 指定查询的应用uid。 |
 
**返回值：**
 
| 类型 | 说明 |
| -------- | -------- |
| Promise\<[NetBytesByBearType](#netbytesbybeartype)> | Promise对象，返回以网络类型为键的下行流量集合（单位：字节）。 |
 
**错误码：**
 
以下错误码的详细介绍请参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](../errorcode-universal.md)。
 
| 错误码ID | 错误信息                          |
| --------- | --------------------------------- |
| 201       | Permission denied. The application does not have the permission required to call the API.                |
| 2100002   | Failed to connect to the service. |
| 2100003   | System internal error.            |
 
**示例：**

 ArkTS-Dyn示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { connection, statistics } from '@kit.NetworkKit';
 
let uid = 123456789;  // uid示例，请传入正确的uid
statistics.getUidRxBytesByBearType(uid).then((stats: statistics.NetBytesByBearType) => {
  let statsMap: Record<string, number> = stats as Record<string, number>;
  let cellularBytes = statsMap[`${connection.NetBearType.BEARER_CELLULAR}`];
  let wifiBytes = statsMap[`${connection.NetBearType.BEARER_WIFI}`];
  console.info(`getUidRxBytesByBearType success, cellular rx: ${cellularBytes}, wifi rx: ${wifiBytes}`);
}).catch((err) => {
  let error: BusinessError = err as BusinessError;
  console.error(`getUidRxBytesByBearType error, code: ${error.code}, message: ${error.message}`);
});
```

ArkTS-Sta示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { connection, statistics } from '@kit.NetworkKit';
 
let uid = 123456789;  // uid示例，请传入正确的uid
statistics.getUidRxBytesByBearType(uid).then((stats: statistics.NetBytesByBearType) => {
  let statsMap: Record<string, long> = stats as Record<string, long>;
  let cellularBytes = statsMap[`${connection.NetBearType.BEARER_CELLULAR}`];
  let wifiBytes = statsMap[`${connection.NetBearType.BEARER_WIFI}`];
  console.info(`getUidRxBytesByBearType success, cellular rx: ${cellularBytes}, wifi rx: ${wifiBytes}`);
}).catch((err) => {
  let error: BusinessError = err as BusinessError;
  console.error(`getUidRxBytesByBearType error, code: ${error.code}, message: ${error.message}`);
});
```
 
## statistics.getUidTxBytesByBearType
 
ArkTS-Dyn: getUidTxBytesByBearType(uid: number): Promise\<NetBytesByBearType>

ArkTS-Sta: getUidTxBytesByBearType(uid: int): Promise\<NetBytesByBearType>

按网络类型获取指定应用从最近一次开机开始至接口调用时刻的上行流量总和（单位：字节）。使用Promise异步回调。
 
> **说明：**
>
>- 仅当参数uid数值与接口调用方uid不同时需要申请，即查询非自身应用流量数据时需要申请。
>- 当前仅支持获取蜂窝网络和Wi-Fi网络两种网络类型的上行流量。返回对象中始终包含蜂窝网络和Wi-Fi网络对应的键，对应网络类型未产生流量时其值为0。
>- 多卡设备的蜂窝流量会合并计入蜂窝网络类型。
>- 各网络类型流量之和可能与[getUidTxBytes()](#statisticsgetuidtxbytes-1)的返回值不同，因为后者统计所有网络类型（如蜂窝网络、Wi-Fi网络、以太网）的流量；同时受内核统计口径差异影响，两者可能存在少量偏差。
 
**起始版本**：26.1.0
 
**模型约束**：此接口仅可在Stage模型下使用。
 
**需要权限：** ohos.permission.GET_NETWORK_STATS
 
**系统能力**：SystemCapability.Communication.NetManager.Core
 
**参数：**
 
| 参数名 | 类型   | 必填 | 说明                 |
| ------ | ------ | ---- | -------------------- |
| uid    | number | 是   | 指定查询的应用 uid。 |
 
**返回值：**
 
| 类型 | 说明 |
| -------- | -------- |
| Promise\<[NetBytesByBearType](#netbytesbybeartype)> | Promise对象，返回以网络类型为键的上行流量集合（单位：字节）。 |
 
**错误码：**
 
以下错误码的详细介绍请参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](../errorcode-universal.md)。
 
| 错误码ID | 错误信息                          |
| --------- | --------------------------------- |
| 201       | Permission denied. The application does not have the permission required to call the API.               |
| 2100002   | Failed to connect to the service. |
| 2100003   | System internal error.            |
 
**示例：**
 
 ArkTS-Dyn示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { connection, statistics } from '@kit.NetworkKit';
 
let uid = 123456789;  // uid示例，请传入正确的uid
statistics.getUidTxBytesByBearType(uid).then((stats: statistics.NetBytesByBearType) => {
  let statsMap: Record<string, number> = stats as Record<string, number>;
  let cellularBytes = statsMap[`${connection.NetBearType.BEARER_CELLULAR}`];
  let wifiBytes = statsMap[`${connection.NetBearType.BEARER_WIFI}`];
  console.info(`getUidTxBytesByBearType success, cellular tx: ${cellularBytes}, wifi tx: ${wifiBytes}`);
}).catch((err: BusinessError) => {
  console.error(`getUidTxBytesByBearType error, code: ${err.code}, message: ${err.message}`);
});
```

ArkTS-Sta示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { connection, statistics } from '@kit.NetworkKit';
 
let uid = 123456789;  // uid示例，请传入正确的uid
statistics.getUidTxBytesByBearType(uid).then((stats: statistics.NetBytesByBearType) => {
  let statsMap: Record<string, long> = stats as Record<string, long>;
  let cellularBytes = statsMap[`${connection.NetBearType.BEARER_CELLULAR}`];
  let wifiBytes = statsMap[`${connection.NetBearType.BEARER_WIFI}`];
  console.info(`getUidTxBytesByBearType success, cellular tx: ${cellularBytes}, wifi tx: ${wifiBytes}`);
}).catch((err: BusinessError) => {
  console.error(`getUidTxBytesByBearType error, code: ${err.code}, message: ${err.message}`);
});
```

## statistics.getSockfdRxBytes<sup>11+</sup>

ArkTS-Dyn: getSockfdRxBytes(sockfd: number, callback: AsyncCallback\<number\>): void

ArkTS-Sta: getSockfdRxBytes(sockfd: int, callback: AsyncCallback\<long\>): void

获取指定socket的下行流量信息。使用callback异步回调。

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 11

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名   | 类型                   | 必填 | 说明                                                         |
| -------- | ---------------------- | ---- | ------------------------------------------------------------ |
| sockfd   | ArkTS-Dyn: number<br>ArkTS-Sta: int | 是   | 指定查询的socket的fd(file descriptor)。                     |
| callback | ArkTS-Dyn: AsyncCallback\<number><br>ArkTS-Sta: AsyncCallback\<long> | 是   | 回调函数。当成功获取socket的下行流量时，error为undefined，stats 为获取到的该socket的实时下行流量(单位:字节)；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 401       | Parameter error.                             |
| 2100001   | Invalid parameter value.                     |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |

**示例：**

ArkTS-Dyn示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

let sockfd = 50; // 实际开发中需要先根据自己创建的socket获取到。
statistics.getSockfdRxBytes(sockfd, (error: BusinessError, stats: number) => {
  console.error(JSON.stringify(error));
  console.info(JSON.stringify(stats));
});
```

ArkTS-Sta示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

let sockfd = 50; // 实际开发中需要先根据自己创建的socket获取到。
statistics.getSockfdRxBytes(sockfd, (error: BusinessError|null, stats: long|undefined) => {
  console.error(JSON.stringify(error));
  console.info(JSON.stringify(stats));
});
```

## statistics.getSockfdRxBytes<sup>11+</sup>

ArkTS-Dyn: getSockfdRxBytes(sockfd: number): Promise\<number\>

ArkTS-Sta: getSockfdRxBytes(sockfd: int): Promise\<long\>

获取指定socket的下行流量信息。使用Promise异步回调。

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 11

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型   | 必填 | 说明                                     |
| ------ | ------ | ---- | ---------------------------------------- |
| sockfd | ArkTS-Dyn: number<br>ArkTS-Sta: int | 是   | 指定查询的socket的fd(file descriptor)。 |

**返回值：**

| 类型             | 说明                                                         |
| ---------------- | ------------------------------------------------------------ |
| ArkTS-Dyn: Promise\<number><br>ArkTS-Sta: Promise\<long> | 以 Promise 形式返回获取结果，返回该socket的实时下行流量(单位:字节)。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 401       | Parameter error.                             |
| 2100001   | Invalid parameter value.                     |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |

**示例：**

ArkTS-Dyn示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

let sockfd = 50; // 实际开发中需要先根据自己创建的socket获取到。
statistics.getSockfdRxBytes(sockfd).then((stats: number) => {
  console.info(JSON.stringify(stats));
}).catch((err: BusinessError) => {
  console.error(JSON.stringify(err));
});
```

ArkTS-Sta示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

let sockfd = 50; // 实际开发中需要先根据自己创建的socket获取到。
statistics.getSockfdRxBytes(sockfd).then((stats: long) => {
  console.info(JSON.stringify(stats));
}).catch((err: Error) => {
  let businessError = err as BusinessError;
  console.error(JSON.stringify(businessError));
});
```

## statistics.getSockfdTxBytes<sup>11+</sup>

ArkTS-Dyn: getSockfdTxBytes(sockfd: number, callback: AsyncCallback\<number\>): void

ArkTS-Sta: getSockfdTxBytes(sockfd: int, callback: AsyncCallback\<long\>): void

获取指定socket的上行流量信息。使用callback异步回调。

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 11

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名   | 类型                   | 必填 | 说明                                                         |
| -------- | ---------------------- | ---- | ------------------------------------------------------------ |
| sockfd   | ArkTS-Dyn: number<br>ArkTS-Sta: int | 是   | 指定查询的socket的fd(file descriptor)。                     |
| callback | ArkTS-Dyn: AsyncCallback\<number><br>ArkTS-Sta: AsyncCallback\<long> | 是   | 回调函数。当成功获取socket的上行流量时，error为undefined，stats 为获取到的该socket的实时上行流量(单位:字节)；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 401       | Parameter error.                             |
| 2100001   | Invalid parameter value.                     |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |

**示例：**

ArkTS-Dyn示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

let sockfd = 50; // 实际开发中需要先根据自己创建的socket获取到。
statistics.getSockfdTxBytes(sockfd, (error: BusinessError, stats: number) => {
  console.error(JSON.stringify(error));
  console.info(JSON.stringify(stats));
});
```

ArkTS-Sta示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

let sockfd = 50; // 实际开发中需要先根据自己创建的socket获取到。
statistics.getSockfdTxBytes(sockfd, (error: BusinessError|null, stats: long|undefined) => {
  console.error(JSON.stringify(error));
  console.info(JSON.stringify(stats));
});
```

## statistics.getSockfdTxBytes<sup>11+</sup>

ArkTS-Dyn: getSockfdTxBytes(sockfd: number): Promise\<number\>

ArkTS-Sta: getSockfdTxBytes(sockfd: int): Promise\<long\>

获取指定socket的上行流量信息。使用Promise异步回调。

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 11

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型   | 必填 | 说明                                     |
| ------ | ------ | ---- | ---------------------------------------- |
| sockfd | ArkTS-Dyn: number<br>ArkTS-Sta: int | 是   | 指定查询的socket的fd(file descriptor)。 |

**返回值：**

| 类型             | 说明                                                         |
| ---------------- | ------------------------------------------------------------ |
| ArkTS-Dyn: Promise\<number><br>ArkTS-Sta: Promise\<long> | 以 Promise 形式返回获取结果，返回该socket的实时上行流量(单位:字节)。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 401       | Parameter error.                             |
| 2100001   | Invalid parameter value.                     |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |

**示例：**

ArkTS-Dyn示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

let sockfd = 50; // 实际开发中需要先根据自己创建的socket获取到。
statistics.getSockfdTxBytes(sockfd).then((stats: number) => {
  console.info(JSON.stringify(stats));
}).catch((err: BusinessError) => {
  console.error(JSON.stringify(err));
});
```

ArkTS-Sta示例：
```js
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

let sockfd = 50; // 实际开发中需要先根据自己创建的socket获取到。
statistics.getSockfdTxBytes(sockfd).then((stats: long) => {
  console.info(JSON.stringify(stats));
}).catch((err: Error) => {
  let businessError = err as BusinessError;
  console.error(JSON.stringify(err));
});
```

## statistics.getSelfTrafficStats<sup>22+</sup>

getSelfTrafficStats(networkInfo: NetworkInfo): Promise\<NetStatsInfo\>

获取指定时间段内，本应用在指定网络中的流量使用情况。使用Promise异步回调。

> **说明：**
>
>- 当前只支持获取蜂窝和Wi-Fi流量使用情况。<br>
>- 当前只支持获取31天之内的流量使用情况，如果参数中传入的时间戳早于当前系统时间31天，会返回错误码2103019。

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 22

**ArkTS-Sta起始版本：** 26.0.0

**参数：**

| 参数名 | 类型   | 必填 | 说明                                     |
| ------ | ------ | ---- | ---------------------------------------- |
| networkInfo | [NetworkInfo](#networkinfo22) | 是   | 指定查询的网络信息。 |

**返回值：**

| 类型             | 说明                                                         |
| ---------------- | ------------------------------------------------------------ |
| Promise\<[NetStatsInfo](#netstatsinfo22)> | Promise对象，返回应用历史流量统计信息。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 2100001   | Invalid parameter value.                     |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |
| 2103017   | Failed to read the database.                      |
| 2103019   | The timestamp in param is invalid.                      |

**示例：**

```js
import { BusinessError } from '@kit.BasicServicesKit';
import { connection, statistics } from '@kit.NetworkKit';

let networkInfo: statistics.NetworkInfo = {
    type: connection.NetBearType.BEARER_CELLULAR,
    startTime: Math.floor(Date.now() / 1000) - 86400 * 31,
    endTime: Math.floor(Date.now() / 1000),
    simId: 1,
}

statistics.getSelfTrafficStats(networkInfo).then((stats: statistics.NetStatsInfo) => {
    console.info('getSelfTrafficStats success : ' + JSON.stringify(stats));
}).catch((err: BusinessError) => {
    console.error('getSelfTrafficStats error. code: ' + `${err.code}` + ', message: ' + `${err.message}`);
});
```

## NetBearType<sup>12+</sup>

type NetBearType = connection.NetBearType

网络类型。

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 12

**ArkTS-Sta起始版本：** 23

|       类型       |            说明             |
| ---------------- | --------------------------- |
| [connection.NetBearType](js-apis-net-connection.md#netbeartype) | 枚举网络类型。    |

## NetworkInfo<sup>22+</sup>

网络信息。

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 22

**ArkTS-Sta起始版本：** 23

| 名称   | 类型                   | 只读 |可选 | 说明                                                         |
| -------- | ---------------------- | ---- | -------------------|----------------------------------------- |
| type      | [NetBearType](#netbeartype12) | 否  |否 |网络类型。<br>**注意：** 当type为蜂窝网络时，需指定simId字段。       |
| startTime | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否  |否 | 开始时间戳(单位：秒)。 |
| endTime   | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否  |否 |结束时间戳(单位：秒)。 |
| simId     | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否  |是 |SIM卡ID。默认值为uint32_t类型最大值。<br>**注意：** 当type为蜂窝网络时，需指定本字段。   |


## NetStatsInfo<sup>22+</sup>

获取的历史流量信息。

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 22

**ArkTS-Sta起始版本：** 23

| 名称   | 类型                   | 只读 |可选 | 说明                                                         |
| -------- | ---------------------- | ---- | --------|---------------------------------------------------- |
| rxBytes   | ArkTS-Dyn: number<br>ArkTS-Sta: long | 否  | 否 |流量下行数据(单位：字节)。 |
| txBytes   | ArkTS-Dyn: number<br>ArkTS-Sta: long | 否  | 否 |流量上行数据(单位：字节)。 |
| rxPackets | ArkTS-Dyn: number<br>ArkTS-Sta: long |否  | 否 |流量下行包个数。          |
| txPackets | ArkTS-Dyn: number<br>ArkTS-Sta: long | 否  | 否 |流量上行包个数。          |

## NetBytesByBearType
 
ArkTS-Dyn: type NetBytesByBearType = Record<NetBearType, number>

ArkTS-Sta: type NetBytesByBearType = Record<NetBearType, long>
 
以网络类型为键的流量集合。
 
> **说明：**
>
>- 集合中始终包含 BEARER_CELLULAR（蜂窝网络）和 BEARER_WIFI（Wi-Fi 网络）对应的键，对应网络类型未产生流量时其值为0。
>- 其他网络类型（如以太网）对应的键当前不会返回。
 
**起始版本**：26.1.0
 
**模型约束**：此接口仅可在Stage模型下使用。
 
**系统能力**：SystemCapability.Communication.NetManager.Core
 
|       类型       |            说明             |
| ---------------- | --------------------------- |
| [NetBearType](#netbeartype12) | 键。网络类型。 |
| ArkTS-Dyn: number<br>ArkTS-Sta: long | 值。对应网络类型的流量总和（单位：字节）。 |