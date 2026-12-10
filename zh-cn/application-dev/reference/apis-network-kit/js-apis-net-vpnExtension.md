# @ohos.net.vpnExtension (VPN增强管理)

<!--Kit: Network Kit-->
<!--Subsystem: Communication-->
<!--Owner: @wmyao_mm-->
<!--Designer: @guo-min_net-->
<!--Tester: @tongxilin-->
<!--Adviser: @zhang_yixin13-->

三方VPN管理模块，支持三方VPN的启动和停止功能。三方VPN是指由第三方提供的VPN服务，它们通常提供更多的功能和更广泛的网络连接选项，包括更多的安全和隐私功能，以及更全面的定制选项。当前提供三方VPN能力主要用于创建虚拟网卡及配置VPN路由信息，连接隧道过程及内部连接的协议需要应用内部自行实现。

> **说明：**
>
> 本模块部分接口支持ArkTS-Dyn/ArkTS-Sta，各接口支持形态以起始版本说明为准。
>
> 本模块首批接口从API version 11开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 约束限制

为保障系统安全性和稳定性，防止VpnExtensionAbility滥用系统资源，系统对其能力进行管控，不支持部分模块的引用，详情请参考[附录](#附录)。

## 导入模块

```js
import { vpnExtension } from '@kit.NetworkKit';
```

## LinkAddress
type LinkAddress = connection.LinkAddress

获取网络链路信息。

**系统能力**：SystemCapability.Communication.NetManager.Core

| 类型   | 说明                                                         |
| ------ | ------------------------------------------------------------ |
| [connection.LinkAddress](./js-apis-net-connection.md#linkaddress) | 网络链路信息。 |

## RouteInfo
type RouteInfo = connection.RouteInfo

获取网络路由信息。

**系统能力**：SystemCapability.Communication.NetManager.Core

| 类型   | 说明                                                         |
| ------ | ------------------------------------------------------------ |
| [connection.RouteInfo](./js-apis-net-connection.md#routeinfo) | 网络路由信息。 |

## VpnExtensionContext
type VpnExtensionContext = _VpnExtensionContext

VPN扩展的上下文。它允许访问serviceExtension特定资源。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

| 类型   | 说明                                                         |
| ------ | ------------------------------------------------------------ |
| [_VpnExtensionContext](./js-apis-inner-application-VpnExtensionContext.md) | VPN扩展的上下文。 |

## vpnExtension.startVpnExtensionAbility

startVpnExtensionAbility(want: Want): Promise\<void>

启动新的三方VPN功能。使用Promise异步回调。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**模型约束**：此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型                                | 必填 | 说明               |
| ------ | ----------------------------------- | ---- | ------------------ |
| want   | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | 是   | 指示要启动的信息。<br> **说明：** 从API version 22开始，支持在VPN首次启动时传递want中的parameters字段。 |

**返回值：**

| 类型           | 说明                    |
| -------------- | ----------------------- |
| Promise\<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[元能力子系统错误码](../apis-ability-kit/errorcode-ability.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                               |
| --------- | -------------------------------------- |
| 401       | If the input parameter is not valid parameter.|
| 16000001  | The specified ability does not exist.  |
| 16000002  | Incorrect ability type.                |
| 16000006  | Cross-user operations are not allowed. |
| 16000008  | The crowdtesting application expires.  |
| 16000011  | The context does not exist.            |
| 16000050  | Internal error.                        |
| 16200001  | The caller has been released.          |

**示例：**
Stage 模型示例：

```ts
import { Want } from '@kit.AbilityKit';
import { vpnExtension } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let want: Want = {
  deviceId: "",
  bundleName: "com.example.myvpndemo",
  abilityName: "MyVpnExtAbility",
};

@Entry
@Component
struct Index {
  @State message: string = 'Hello World'

  build() {
    Row() {
      Column() {
        Text(this.message)
          .fontSize(40)
          .fontWeight(FontWeight.Bold).onClick(() => {
          console.info("btn click")
        })
        Button('Start Extension').onClick(() => {
          vpnExtension.startVpnExtensionAbility(want).then(() => {
            console.info('startVpnExtensionAbility success');
          }).catch((err: BusinessError) => {
            console.error('startVpnExtensionAbility error: ' + JSON.stringify(err));
          })
        }).width('70%').fontSize(30).margin(16)
      }.width('100%')
    }.height('100%')
  }
}
```

## vpnExtension.startVpnExtensionAbility

startVpnExtensionAbility(want: Want, systemProxyKeepalive?: boolean): Promise\<void>

启动VPN扩展能力，可选择启用系统代理保活。使用Promise异步返回结果。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**模型约束**：此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| want | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | 是 | 指定要启动的VPN扩展能力。 |
| systemProxyKeepalive | boolean | 否 | 是否启用系统代理保活。true表示启用，false表示不启用，默认值为false。<br>- 不配置systemProxyKeepalive或配置为false时，与[vpnExtension.startVpnExtensionAbility()](#vpnextensionstartvpnextensionability)接口行为一致。<br>- systemProxyKeepalive配置为true（启用保活），当应用主进程退出时，如果VPN扩展仍有已建立的VPN连接，扩展可以继续运行。主进程退出后，如果VPN扩展已没有VPN连接，系统会停止该扩展；若主进程仍在运行时，VPN扩展的VPN连接数变为零不会触发扩展停止。 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Promise\<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[元能力子系统错误码](../apis-ability-kit/errorcode-ability.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 2200002 | Operation failed. Cannot connect to service. |
| 2200003 | System internal error. |
| 16000001 | The specified ability does not exist. |
| 16000002 | Incorrect ability type. |
| 16000006 | Cross-user operations are not allowed. |
| 16000008 | The crowdtesting application expires. |
| 16000011 | The context does not exist. |
| 16000050 | Internal error. |
| 16200001 | The caller has been released. |

**示例：**

```ts
// pages/Index.ets
import { Want } from '@kit.AbilityKit';
import { vpnExtension } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let want: Want = {
  deviceId: '',
  bundleName: 'com.example.myvpndemo',
  abilityName: 'MyVpnExtAbility'
};

@Entry
@Component
struct Index {
  @State message: string = 'Hello World';

  build() {
    Row() {
      Column() {
        Text(this.message)
          .fontSize(40)
          .fontWeight(FontWeight.Bold)
          .onClick(() => {
            console.info('Button clicked.');
          })
        Button('Start Extension')
          .onClick(() => {
            vpnExtension.startVpnExtensionAbility(want, true)
              .then(() => {
                console.info('Succeeded in starting the VPN extension.');
              })
              .catch((err: BusinessError) => {
                console.error(`Failed to start the VPN extension. Code: ${err.code}, message: ${err.message}`);
              });
          }).width('70%').fontSize(30).margin(16)
      }.width('100%')
    }.height('100%')
  }
}
```

## vpnExtension.connectToVpnExtension

connectToVpnExtension(want: Want): Promise\<[VpnConnection](#vpnconnection)>

应用主进程重启后，重新接管本应用中仍在运行的VPN扩展能力。使用Promise异步返回结果。

> **说明：**
>
> 此前启动该扩展时，必须将[vpnExtension.startVpnExtensionAbility()](#vpnextensionstartvpnextensionability-1)接口的systemProxyKeepalive参数设置为true才能调用本接口重新接管。
> <br/>接管成功后，可通过返回的[VpnConnection](#vpnconnection)实例管理已有VPN连接，例如调用[destroy()](#destroy)销毁连接。接管本身不会创建VPN连接。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**模型约束**：此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| want | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | 是 | 指定要重新接管的VPN扩展能力。 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Promise\<[VpnConnection](#vpnconnection)> | Promise对象，返回用于管理已有VPN连接的VpnConnection实例。 |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 2200002 | Operation failed. Cannot connect to service. |

**示例：**

以下示例包含VPN扩展和主进程页面两部分。VPN扩展在[onCreate](../apis-network-kit/js-apis-VpnExtensionAbility.md#vpnextensionabilityoncreate)中建立一条VPN连接；主进程页面先以保活方式启动VPN扩展，应用主进程退出并重新启动后，调用connectToVpnExtension接口接管仍在运行的VPN扩展，并销毁已有VPN连接。

VPN扩展示例：

```ts
// VPNExtensionAbility.ets
import { vpnExtension, VpnExtensionAbility } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

export default class MyVpnExtAbility extends VpnExtensionAbility {
  onCreate() {
    let vpnConnection: vpnExtension.VpnConnection = vpnExtension.createVpnConnection(this.context);
    let config: vpnExtension.VpnConfig = {
      addresses: [{
        address: {
          address: '10.x.x.x',
          family: 1
        },
        prefixLength: 24
      }],
      mtu: 1400,
      dnsAddresses: ['10.x.x.x'],
      trustedApplications: [],
      blockedApplications: ['com.example.myvpndemo']
    };
    vpnConnection.create(config)
      .then((fd: number) => {
        console.info(`Succeeded in creating the VPN connection, fd: ${fd}.`);
      })
      .catch((err: BusinessError) => {
        console.error(`Failed to create the VPN connection. Code: ${err.code}, message: ${err.message}`);
      });
  }
}
```

主进程页面示例：

```ts
// pages/Index.ets
import { Want } from '@kit.AbilityKit';
import { vpnExtension } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let want: Want = {
  deviceId: '',
  bundleName: 'com.example.myvpndemo',
  abilityName: 'MyVpnExtAbility'
};

@Entry
@Component
struct Index {
  @State message: string = 'Hello World';

  build() {
    Row() {
      Column() {
        Text(this.message)
          .fontSize(40)
          .fontWeight(FontWeight.Bold)
          .onClick(() => {
            console.info('Button clicked.');
          })
        Button('Start Extension').onClick(() => {
          // 以保活方式启动VPN扩展，VPN扩展的onCreate中会建立一条VPN连接。
          vpnExtension.startVpnExtensionAbility(want, true)
            .then(() => {
              console.info('Succeeded in starting the VPN extension.');
            })
            .catch((err: BusinessError) => {
              console.error(`Failed to start the VPN extension. Code: ${err.code}, message: ${err.message}`);
            });
        }).width('70%').fontSize(30).margin(16)
        Button('Connect Extension')
          .onClick(() => {
            // 应用主进程退出并重新启动后，接管仍在运行的VPN扩展并销毁已有VPN连接。
            vpnExtension.connectToVpnExtension(want)
              .then((connection: vpnExtension.VpnConnection) => {
                console.info('Succeeded in connecting to the VPN extension.');
                connection.destroy()
                  .then(() => {
                    console.info('Succeeded in destroying the VPN connection.');
                  })
                  .catch((err: BusinessError) => {
                    console.error(`Failed to destroy the VPN connection. Code: ${err.code}, message: ${err.message}`);
                  });
              })
              .catch((err: BusinessError) => {
                console.error(`Failed to connect to the VPN extension. Code: ${err.code}, message: ${err.message}`);
              });
          }).width('70%').fontSize(30).margin(16)
      }.width('100%')
    }.height('100%')
  }
}
```

## vpnExtension.stopVpnExtensionAbility

stopVpnExtensionAbility(want: Want): Promise\<void>

停止同一应用程序中的服务。使用Promise异步回调。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**模型约束**：此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型                                | 必填 | 说明             |
| ------ | ----------------------------------- | ---- | ---------------- |
| want   | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | 是   | 指示要停止的信息。 |

**返回值：**

| 类型           | 说明                    |
| -------------- | ----------------------- |
| Promise\<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[元能力子系统错误码](../apis-ability-kit/errorcode-ability.md)和[通用错误码](../errorcode-universal.md)。

| 错误码 ID | 错误信息                               |
| --------- | -------------------------------------- |
| 401       | If the input parameter is not valid parameter.|
| 16000001  | The specified ability does not exist.  |
| 16000002  | Incorrect ability type.                |
| 16000006  | Cross-user operations are not allowed. |
| 16000011  | The context does not exist.            |
| 16000050  | Internal error.                        |
| 16200001  | The caller has been released.          |

**示例：**
Stage 模型示例：

```ts
import { Want } from '@kit.AbilityKit';
import { vpnExtension } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let want: Want = {
  deviceId: "",
  bundleName: "com.example.myvpndemo",
  abilityName: "MyVpnExtAbility",
};

@Entry
@Component
struct Index {
  @State message: string = 'Hello World'

  build() {
    Row() {
      Column() {
        Text(this.message)
          .fontSize(50)
          .fontWeight(FontWeight.Bold).onClick(() => {
          console.info("btn click")
        })
        Button('Start Extension').onClick(() => {
          vpnExtension.startVpnExtensionAbility(want).then(() => {
            console.info('startVpnExtensionAbility success');
          }).catch((err: BusinessError) => {
            console.error('startVpnExtensionAbility error: ' + JSON.stringify(err));
          })
        }).width('70%').fontSize(30).margin(16)
        Button('Stop Extension').onClick(() => {
          console.info("btn end")
          vpnExtension.stopVpnExtensionAbility(want).then(() => {
            console.info('stopVpnExtensionAbility success');
          }).catch((err: BusinessError) => {
            console.error('stopVpnExtensionAbility error: ' + JSON.stringify(err));
          })
        }).width('70%').fontSize(30).margin(16)

      }.width('100%')
    }.height('100%')
  }
}
```

## vpnExtension.createVpnObserver

createVpnObserver(): VpnObserver

创建一个VPN观察者对象。用于监听VPN相关事件。

**起始版本：** 26.0.0

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**模型约束**：此接口仅可在Stage模型下使用。

**返回值：**

| 类型                            | 说明                    |
| :------------------------------ | :---------------------- |
| [VpnObserver](#vpnobserver) | 返回一个VPN观察者对象。 |

**示例：**

```ts
import { vpnExtension } from '@kit.NetworkKit';

let vpnObserver: vpnExtension.VpnObserver = vpnExtension.createVpnObserver();
```

## VpnObserver

VPN观察者对象。用于监听VPN相关事件。在调用VpnObserver的方法前，需要先通过[vpnExtension.createVpnObserver](#vpnextensioncreatevpnobserver)创建VPN观察者对象。

### onAuthorizationResult

onAuthorizationResult(callback: Callback\<boolean\>): void

注册用户授权结果监听器。授权结果在调用[startVpnExtensionAbility](#vpnextensionstartvpnextensionability)弹出授权弹窗，用户点击弹窗后通知，仅接收当前VPN的结果。在不需要监听授权结果时可以调用[offAuthorizationResult](#offauthorizationresult)接口取消注册。

>**注意**
>
>多次调用该接口时，仅最后一次传入的callback生效。

**起始版本：** 26.0.0

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**模型约束**：此接口仅可在Stage模型下使用。

**参数：**

| 参数名    | 类型                | 必填 | 说明                                                         |
| --------- | ------------------- | ---- | ------------------------------------------------------------ |
| callback  | Callback\<boolean\> |是   | 回调函数，用于返回用户授权结果。true表示用户同意授权，false表示用户拒绝授权。 |

**示例：**

```ts
import { vpnExtension } from '@kit.NetworkKit';

let vpnObserver: vpnExtension.VpnObserver = vpnExtension.createVpnObserver();
vpnObserver.onAuthorizationResult((result: boolean) => {
  if (result) {
    console.info('VPN authorization succeeded');
  } else {
    console.error('VPN authorization failed');
  }
});
```

### offAuthorizationResult

offAuthorizationResult(callback?: Callback\<boolean\>): void

取消注册用户授权结果监听器。

>**注意**
>
>多次调用[onAuthorizationResult](#onauthorizationresult)注册监听时，若需取消授权结果监听，需要传最后一次调用时传入的callback，或者不传入参数。

**起始版本：** 26.0.0

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**模型约束**：此接口仅可在Stage模型下使用。

**参数：**

| 参数名    | 类型                | 必填 | 说明                                                         |
| --------- | ------------------- | ---- | ------------------------------------------------------------ |
| callback  | Callback\<boolean\> | 否   | 监听器回调函数，用于返回用户授权结果。<br>传入该参数：取消注册指定的监听器。不传参数：取消注册所有已注册的监听器。 |

**示例：**

```ts
import { vpnExtension } from '@kit.NetworkKit';

let vpnObserver: vpnExtension.VpnObserver = vpnExtension.createVpnObserver();

let callback = (result: boolean) => {
  console.info('Authorization result: ' + result);
};
// 注册监听器
vpnObserver.onAuthorizationResult(callback);

// 取消注册指定监听器
vpnObserver.offAuthorizationResult(callback);

// 取消注册已注册的监听器
vpnObserver.offAuthorizationResult();
```

## vpnExtension.createVpnConnection

createVpnConnection(context: VpnExtensionContext): VpnConnection

创建一个三方VPN连接对象。

> **说明：**
>
> 调用createVpnConnection接口前，需要先调用startVpnExtensionAbility接口启用VPN功能。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**模型约束**：此接口仅可在Stage模型下使用。

**参数：**

| 参数名  | 类型                                                         | 必填 | 说明           |
| ------- | ------------------------------------------------------------ | ---- | -------------- |
| context | [VpnExtensionContext](js-apis-inner-application-VpnExtensionContext.md) | 是   | 指定 context。 |

**返回值：**

| 类型                            | 说明                    |
| :------------------------------ | :---------------------- |
| [VpnConnection](#vpnconnection) | 返回一个VPN连接对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息         |
| --------- | ---------------- |
| 401       | Parameter error. |

**示例：**
Stage 模型示例：

```ts
import { vpnExtension, VpnExtensionAbility } from '@kit.NetworkKit';
import { common, Want } from '@kit.AbilityKit';

let context: vpnExtension.VpnExtensionContext;
export default class MyVpnExtAbility extends VpnExtensionAbility {
  onCreate(want: Want) {
    let vpnConnection : vpnExtension.VpnConnection = vpnExtension.createVpnConnection(context);
    console.info("VPN createVpnConnection: " + JSON.stringify(vpnConnection));
  }
}
```

## VpnConnection

VPN连接对象。在调用VpnConnection的方法前，需要先通过vpnExtension.createVpnConnection创建VPN连接对象。

### create

create(config: VpnConfig): Promise\<number\>

使用config创建一个VPN网络。使用Promise异步回调。

> **说明：**
>
> 1. 建议在不需要VPN网络的时候配对调用[destroy()](#destroy)或[destroy(vpnId: string)](#destroy20)接口销毁启动的VPN网络，并执行资源清理等操作。<br>
> 2. 当调用该接口返回错误码2200003时，请排查是否已申请ohos.permission.INTERNET权限。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**参数：**

| 参数名 | 类型                    | 必填 | 说明                      |
| ------ | ----------------------- | ---- | ------------------------- |
| config | [VpnConfig](#vpnconfig) | 是   | 指定VPN网络的配置信息。 |

**返回值：**

| 类型              | 说明                                                           |
| ----------------- | -------------------------------------------------------------- |
| Promise\<number\> | 以 Promise 形式返回获取结果，返回指定虚拟网卡的文件描述符 fd。 |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                         |
| --------- | ------------------------------------------------ |
| 401       | Parameter error.                                 |
| 2200001   | Invalid parameter value.                         |
| 2200002   | Operation failed. Cannot connect to service.     |
| 2200003   | System internal error.                           |
| 2203001   | VPN creation denied, please check the user type. |
| 2203002   | VPN exist already, please execute destroy first. |

**示例：**

```js
import { vpnExtension, VpnExtensionAbility } from '@kit.NetworkKit';
import { common, Want } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

let context: vpnExtension.VpnExtensionContext;
export default class MyVpnExtAbility extends VpnExtensionAbility {
  private tunIp: string = '10.0.0.5';
  private blockedAppName: string = 'com.example.myvpndemo';
  onCreate(want: Want) {
    let vpnConnection : vpnExtension.VpnConnection = vpnExtension.createVpnConnection(context);
    console.info("vpn createVpnConnection: " + JSON.stringify(vpnConnection));
    this.SetupVpn();
    
    // 不需要VPN网络时，调用destroy()接口销毁启动的VPN网络，并执行资源清理等操作。
    vpnConnection.destroy().then(() => {
      console.info("destroy success.");
    }).catch((error : BusinessError) => {
      console.error(`destroy fail. Code:${error.code}, message:${error.message}`);
    });
  }
  SetupVpn() {
        class Address {
            address: string;
            family: number;

            constructor(address: string, family: number) {
                this.address = address;
                this.family = family;
            }
        }

        class AddressWithPrefix {
            address: Address;
            prefixLength: number;

            constructor(address: Address, prefixLength: number) {
                this.address = address;
                this.prefixLength = prefixLength;
            }
        }

        class Config {
            addresses: AddressWithPrefix[];
            mtu: number;
            dnsAddresses: string[];
            trustedApplications: string[];
            blockedApplications: string[];

            constructor(
                tunIp: string,
                blockedAppName: string
            ) {
                this.addresses = [
                    new AddressWithPrefix(new Address(tunIp, 1), 24)
                ];
                this.mtu = 1400;
                this.dnsAddresses = ["114.114.114.114"];
                this.trustedApplications = [];
                this.blockedApplications = [blockedAppName];
            }
        }

        let config = new Config(this.tunIp, this.blockedAppName);

        try {
            let vpnConnection : vpnExtension.VpnConnection = vpnExtension.createVpnConnection(context);
            vpnConnection.create(config).then((data) => {
                hilog.error(0x0000, 'developTag', 'tunfd: %{public}s', JSON.stringify(data) ?? '');
            })
        } catch (error) {
            hilog.error(0x0000, 'developTag', 'VPN setUp fail: %{public}s', JSON.stringify(error) ?? '');
        }
    }
}
```

### updateVpnConfig

ArkTS-Dyn: updateVpnConfig(config: VpnConfig): Promise\<number\>

ArkTS-Sta: updateVpnConfig(config: VpnConfig): Promise\<int\>

在线更新已连接的VPN网络配置。使用Promise异步回调。

> **说明：**
>
> - 本接口仅支持更新已连接且由当前调用方进程创建的VPN。VPN断开或销毁后不能继续更新；创建VPN的进程重启后，需要重新调用[create()](#create)创建VPN。
> - 可在线更新的参数包括addresses、routes、dnsAddresses、searchDomains、mtu、isIPv4Accepted、isIPv6Accepted、trustedApplications和blockedApplications，其余参数不支持在线更新。其中addresses参数至少包含一个有效地址，每次调用都会全量替换当前VPN地址。已传入的参数替换原值，未传入的参数保持原值，数组参数传入空数组表示清空对应配置。
> - 使用系统多VPN能力时，需指定vpnId参数，且需与创建目标VPN时使用的vpnId一致，用于定位需要更新的VPN；单VPN场景无需传入vpnId参数。
> - 如果接口调用失败，部分场景下可能造成VPN仅有部分配置更新，会导致VPN功能异常，此时请断开并重新连接VPN。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0
 
**系统能力**：SystemCapability.Communication.NetManager.Vpn

**模型约束：** 此接口仅可在Stage模型下使用。
 
**参数：**
 
| 参数名 | 类型                    | 必填 | 说明                         |
| ------ | ----------------------- | ---- | ---------------------------- |
| config | [VpnConfig](#vpnconfig) | 是   | 指定需要在线更新的VPN配置。 |
 
**返回值：**
 
| 类型              | 说明                                      |
| ----------------- | ----------------------------------------- |
| ArkTS-Dyn: Promise\<number\> <br /> ArkTS-Sta: Promise\<int\> | Promise对象，返回0表示配置更新成功。配置更新失败时则返回对应的错误码。      |
 
**错误码：**
 
以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                                                                 |
| --------- | ---------------------------------------------------------------------------------------- |
| 2200001   | Invalid parameter value.                                                                 |
| 2200002   | Operation failed. Cannot connect to service.                                             |
| 2200003   | System internal error.                                                                   |
 
**示例：**
 
ArkTS-Dyn示例：

```ts
import { vpnExtension, VpnExtensionAbility } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';
 
export default class MyVpnExtAbility extends VpnExtensionAbility {
  private vpnConnection: vpnExtension.VpnConnection =
    vpnExtension.createVpnConnection(this.context);
 
  async updateConfig(): Promise<void> {
    let config: vpnExtension.VpnConfig = {
      addresses: [{
        address: {
          address: '10.x.x.x',
          family: 1
        },
        prefixLength: 24
      }],
      dnsAddresses: ['10.x.x.x'],
      searchDomains: ['example.com'],
      mtu: 1280,
      isIPv4Accepted: true,
      isIPv6Accepted: false
    };
 
    try {
      let result: number = await this.vpnConnection.updateVpnConfig(config);
      console.info(`updateVpnConfig success, result: ${result}`);
    } catch (err) {
      let error = err as BusinessError;
      console.error(`updateVpnConfig failed, code: ${error.code}, message: ${error.message}`);
    }
  }
}
```

ArkTS-Sta示例：

```ts
'use static';

import { BusinessError } from '@ohos.base';
import VpnExtensionAbility from '@ohos.app.ability.VpnExtensionAbility';
import vpnExtension from '@ohos.net.vpnExtension';

export default class VpnUpdateConfigStaticExample extends VpnExtensionAbility {
  private vpnConnection: vpnExtension.VpnConnection =
    vpnExtension.createVpnConnection(this.context);

  async updateConfig(): Promise<void> {
    let config: vpnExtension.VpnConfig = {
      addresses: [{
        address: {
          address: '10.x.x.x',
          family: 1
        },
        prefixLength: 24
      }],
      dnsAddresses: ['10.x.x.x'],
      searchDomains: ['example.com'],
      mtu: 1280,
      isIPv4Accepted: true,
      isIPv6Accepted: false
    };

    try {
      let result: int = await this.vpnConnection.updateVpnConfig(config);
      console.info(`updateVpnConfig success, result: ${result}`);
    } catch (err) {
      let error: BusinessError = err as BusinessError;
      console.error(`updateVpnConfig failed, code: ${error.code}, message: ${error.message}`);
    }
  }
}
```

### protect

protect(socketFd: number): Promise\<void\>

保护套接字不受VPN连接影响，通过该套接字发送的数据将直接基于物理网络收发，因此其流量不会通过VPN转发。使用Promise方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**参数：**

| 参数名   | 类型   | 必填 | 说明                                                                                        |
| -------- | ------ | ---- | ------------------------------------------------------------------------------------------- |
| socketFd | number | 是   | 指定保护的 socketfd，该文件描述符通过[getSocketFd](js-apis-socket.md#getsocketfd10-1)获取。 |

**返回值：**

| 类型            | 说明                                                  |
| --------------- | ----------------------------------------------------- |
| Promise\<void\> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 401       | Parameter error.                             |
| 2200001   | Invalid parameter value.                     |
| 2200002   | Operation failed. Cannot connect to service. |
| 2200003   | System internal error.                       |
| 2203004   | Invalid socket file descriptor.              |

**示例：**

```js
import { vpnExtension, VpnExtensionAbility } from '@kit.NetworkKit';
import { common, Want } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

let g_tunnelFd = -1;
let context: vpnExtension.VpnExtensionContext;
export default class MyVpnExtAbility extends VpnExtensionAbility {
  private vpnServerIp: string = '192.168.31.13';
  onCreate(want: Want) {
    let vpnConnection : vpnExtension.VpnConnection = vpnExtension.createVpnConnection(context);
    console.info("VPN createVpnConnection: " + JSON.stringify(vpnConnection));
    this.CreateTunnel();
    this.Protect();
  }
  CreateTunnel() {
      g_tunnelFd = 8888;
  }
  Protect() {
        hilog.info(0x0000, 'developTag', '%{public}s', 'VPN Protect');
        let vpnConnection : vpnExtension.VpnConnection = vpnExtension.createVpnConnection(context);
        vpnConnection.protect(g_tunnelFd).then(() => {
            hilog.info(0x0000, 'developTag', '%{public}s', 'VPN Protect Success');
        }).catch((err : Error) => {
            hilog.error(0x0000, 'developTag', 'VPN Protect Failed %{public}s', JSON.stringify(err) ?? '');
        })
  }
}
```

### protectSync

ArkTS-Dyn: protectSync(socketFd: number): void

ArkTS-Sta: protectSync(socketFd: int): void

保护套接字不受VPN连接影响，通过该套接字发送的数据将直接基于物理网络收发，因此其流量不会通过VPN转发。使用同步方式返回。

> **说明：**
> 
> - 该接口为同步调用，会在当前线程完成服务校验等过程，不建议在UI主线程循环中对大量socketFd串行调用；批量场景可使用异步[protect](#protect)接口或分批处理。
> - 本接口仅对传入的socketFD生效，需在socket连接建立后调用；由该socket派生的新连接需重新调用本接口。
> - 接口抛2203004错误码时，表示fwmark（firewall mark，防火墙标记）设置失败，该socket的流量仍按VPN规则转发；请在确认socket有效后重试，或改用异步protect接口。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**模型约束**：此接口仅可在Stage模型下使用。

**参数：**

| 参数名   | 类型   | 必填 | 说明                                                                                        |
| -------- | ------ | ---- | ------------------------------------------------------------------------------------------- |
| socketFd | ArkTS-Dyn: number<br>ArkTS-Sta: int | 是   | 指定保护的socketfd，该文件描述符通过[getSocketFd](js-apis-socket.md#getsocketfd10-1)获取，取值必须为整数。 |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 2200001   | Invalid parameter value.                     |
| 2200002   | Operation failed. Cannot connect to service. |
| 2200003   | System internal error.                       |
| 2203004   | Invalid socket file descriptor.              |

**示例：**

ArkTS-Dyn示例：

```ts
import { socket, vpnExtension } from '@kit.NetworkKit';
import { common } from '@kit.AbilityKit';
import { BusinessError, SuppressWarnings, SuppressWarningsType } from '@kit.BasicServicesKit';

@SuppressWarnings({ rules: [SuppressWarningsType.PERMISSION] })
@Entry
@Component
struct Index {
  private context = this.getUIContext().getHostContext() as common.VpnExtensionContext;
  private vpnConnection: vpnExtension.VpnConnection = vpnExtension.createVpnConnection(this.context);

  async ProtectSync(): void {
    let tcp: socket.TCPSocket = socket.constructTCPSocketInstance();
    let ipAddress: socket.NetAddress = {
      address: "0.0.0.0"
    };
    await tcp.bind(ipAddress).catch((error: BusinessError) => {
      console.error(JSON.stringify(error));
    });
    let netAddress: socket.NetAddress = {
      address: "192.168.1.11",
      port: 8888
    };
    let addressConnect: socket.TCPConnectOptions = {
      address: netAddress,
      timeout: 6000
    };
    await tcp.connect(addressConnect).catch((error: BusinessError) => {
      console.error(JSON.stringify(error));
    });
    tcp.getSocketFd().then((tunnelFd: number) => {
      try {
        this.vpnConnection.protectSync(tunnelFd); // 同步保护套接字，失败时直接抛异常
        console.info("protectSync success.");
      } catch (err) {
        let error: BusinessError = err as BusinessError;
        console.error(`protectSync failed, code: ${error.code}, message: ${error.message}`);
      }
    });
  }

  build() {
    Row() {
      Column() {
        Button('protectSync').onClick(() => {
          this.ProtectSync();
        }).width('70%').fontSize(30).margin(16)
      }.width('100%')
    }.height('100%')
  }
}
```

ArkTS-Sta示例：

```ts
'use static'
import {
  Entry,
  Component,
  Row,
  Column,
  Button,
} from '@kit.ArkUI';

import { socket, vpnExtension } from '@kit.NetworkKit';
import { common } from '@kit.AbilityKit';
import { BusinessError, SuppressWarnings, SuppressWarningsType } from '@kit.BasicServicesKit';

@SuppressWarnings({ rules: [SuppressWarningsType.PERMISSION] })
@Entry
@Component
struct Index {
  private context = this.getUIContext().getHostContext() as common.VpnExtensionContext;
  private vpnConnection: vpnExtension.VpnConnection = vpnExtension.createVpnConnection(this.context);

  async ProtectSync(): void {
    let tcp: socket.TCPSocket = socket.constructTCPSocketInstance();
    let ipAddress: socket.NetAddress = {
      address: "0.0.0.0"
    };
    await tcp.bind(ipAddress).catch((error: BusinessError) => {
      console.error(JSON.stringify(error));
    });
    let netAddress: socket.NetAddress = {
      address: "192.168.1.11",
      port: 8888
    };
    let addressConnect: socket.TCPConnectOptions = {
      address: netAddress,
      timeout: 6000
    };
    await tcp.connect(addressConnect).catch((error: BusinessError) => {
      console.error(JSON.stringify(error));
    });
    tcp.getSocketFd().then((tunnelFd: int) => {
      try {
        this.vpnConnection.protectSync(tunnelFd); // 同步保护套接字，失败时直接抛异常
        console.info("protectSync success.");
      } catch (err) {
        let error: BusinessError = err as BusinessError;
        console.error(`protectSync failed, code: ${error.code}, message: ${error.message}`);
      }
    });
  }

  build() {
    Row() {
      Column() {
        Button('protectSync').onClick(() => {
          this.ProtectSync();
        }).width('70%').fontSize(30).margin(16)
      }.width('100%')
    }.height('100%')
  }
}
```

### destroy

destroy(): Promise\<void\>

销毁启动的VPN网络。使用Promise异步回调。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**返回值：**

| 类型            | 说明                                                  |
| --------------- | ----------------------------------------------------- |
| Promise\<void\> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 401       | Parameter error.                             |
| 2200002   | Operation failed. Cannot connect to service. |
| 2200003   | System internal error.                       |

**示例：**

```js
import { vpnExtension, VpnExtensionAbility } from '@kit.NetworkKit';
import { common, Want } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

let context: vpnExtension.VpnExtensionContext;
export default class MyVpnExtAbility extends VpnExtensionAbility {
  onCreate(want: Want) {
    let vpnConnection : vpnExtension.VpnConnection = vpnExtension.createVpnConnection(context);
    console.info("VPN createVpnConnection: " + JSON.stringify(vpnConnection));
    vpnConnection.destroy().then(() => {
      console.info("destroy success.");
    }).catch((error : BusinessError) => {
      console.error("destroy fail" + JSON.stringify(error));
    });
  }
}
```

### destroy<sup>20+</sup>

destroy(vpnId: string): Promise\<void\>
  
根据vpnId销毁指定的VPN网络。使用Promise异步回调。
  
**系统能力**：SystemCapability.Communication.NetManager.Vpn

**参数：**

| 参数名   | 类型   | 必填 | 说明                                                                                        |
| -------- | ------ | ---- | ------------------------------------------------------------------------------------------- |
| vpnId | string |  是  | vpn唯一标识。 |

**返回值：**

| 类型            | 说明                                                  |
| --------------- | ----------------------------------------------------- |
| Promise\<void\> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 19900001       |  Invalid parameter value.  |
| 19900002  |  System internal error.  |

**示例：**

```ts
import { vpnExtension, VpnExtensionAbility } from '@kit.NetworkKit';
import { BusinessError } from "@kit.BasicServicesKit";

export default class MyVpnExtAbility extends VpnExtensionAbility {
  onCreate() {
    let vpnConnection = vpnExtension.createVpnConnection(this.context);

    // 可通过generateVpnId()获取vpnId
    let vpnId = 'testVpnId';
    vpnConnection.destroy(vpnId).then(() => {
      console.info("destroy success");
    }).catch((error: BusinessError) => {
      console.error(`destroy fail, Code is ${error.code}, message is ${error.message}`);
    });
  }
}
```

### generateVpnId<sup>20+</sup>

generateVpnId(): Promise\<string\>

生成VPN唯一标识。使用Promise异步回调。

如需使用系统多VPN能力，需调用该接口生成vpnId，配置到VpnConfig中。

>**注意**
>
>当前系统多VPN能力仅支持IPv4。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**返回值：**

| 类型            | 说明                                                  |
| --------------- | ----------------------------------------------------- |
| Promise\<string\> | 以Promise形式返回获取结果，返回vpnId。 |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 19900001       |  Invalid parameter value.  |
| 19900002  |  System internal error.  |

**示例：**

```ts
import { vpnExtension, VpnExtensionAbility } from '@kit.NetworkKit';
import { BusinessError } from "@kit.BasicServicesKit";

export default class MyVpnExtAbility extends VpnExtensionAbility {
  onCreate() {
    let vpnConnection = vpnExtension.createVpnConnection(this.context);
    vpnConnection.generateVpnId().then((data) => {
      if (data) {
        console.info("generateVpnId success, vpnId = " + JSON.stringify(data));
      }
    }).catch((error: BusinessError) => {
      console.error(`generateVpnId fail, Code is ${error.code}, message is ${error.message}`);
    });
  }
}
```
### protectProcessNet<sup>22+</sup>

protectProcessNet(): Promise\<void\>

保护应用进程不受VPN连接影响，被保护的进程直接基于物理网络收发数据，流量不通过VPN转发。使用Promise异步回调。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**返回值：**

| 类型            | 说明                                                  |
| --------------- | ----------------------------------------------------- |
| Promise\<void\> | Promise对象，无返回结果。 |

**示例：**

```js
import { vpnExtension, VpnExtensionAbility } from '@kit.NetworkKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

let g_tunnelFd = -1;
export default class MyVpnExtAbility  extends VpnExtensionAbility {
  onCreate() {
    let vpnConnection = vpnExtension.createVpnConnection(this.context);
    console.info("VPN createVpnConnection: " + JSON.stringify(vpnConnection));
    this.ProtectNetByProcess();
  }
  CreateTunnel() {
    g_tunnelFd = 8888;
  }
  ProtectNetByProcess() {
    hilog.info(0x0000, 'developTag', '%{public}s', 'vpn ProtectNetByProcess');
    let vpnConnection = vpnExtension.createVpnConnection(this.context);
    vpnConnection.protectProcessNet().then(() => {
      hilog.info(0x0000, 'developTag', '%{public}s', 'vpn ProtectNetByProcess Success');
      this.CreateTunnel();
    }).catch((err: Error) => {
      hilog.error(0x0000, 'developTag', 'vpn ProtectNetByProcess Failed %{public}s', JSON.stringify(err) ?? '');
    })
  }
}
```

## VpnConfig

三方VPN配置参数。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

<!--Table: 19%; 20%; 8%; 8%; 45%-->
| 名称             | 类型                                      | 只读 | 可选 | 说明                                       |
| ---------------- | ----------------------------------------- | ---- | ---- | ------------------------------------------ |
| addresses           | Array\<[LinkAddress](js-apis-net-connection.md#linkaddress)\>  | 否  | 否 | VPN虚拟网卡的IP地址。API version 23之前，最多支持64个IP地址；从API version 23开始，最多支持2000个IP地址。                                  |
| vpnId<sup>20+</sup>           | string | 否 | 是 | VPN唯一标识。 | 
| routes              | Array\<[RouteInfo](js-apis-net-connection.md#routeinfo)\>      | 否  | 是 | VPN虚拟网卡的路由信息（API version 23前最多可配置1024条路由；从API version 23开始最多可配置10000条路由）。                  |
| dnsAddresses        | Array\<string\>                                                 | 否  | 是 | DNS服务器地址信息。当配置DNS服务器地址后，VPN启动状态下被代理的应用上网时，使用配置的DNS服务器做DNS查询。最多可配置64个DNS服务器地址。                                    |
| searchDomains       | Array\<string\>                                                | 否  | 是 | DNS的搜索域列表。                                     |
| mtu                 | number                                                         | 否  | 是 | 最大传输单元MTU值（单位：字节）。取值范围：[576, 1500]。               |
| isIPv4Accepted      | boolean                                                         | 否  | 是 | 是否支持IPv4。true表示支持，false表示不支持，默认值为true。<br>**注意**：若支持IPv4功能，需要在addresses中配置IPv4类型的IP地址。  |
| isIPv6Accepted      | boolean                                                         | 否  | 是 | 是否支持IPv6。true表示支持，false表示不支持，默认值为false。<br>**注意**：若支持IPv6功能，需要在addresses中配置IPv6类型的IP地址。  |
| isInternal          | boolean                                                         | 否  | 是 | 是否支持内置VPN。true表示支持，false表示不支持，默认值为false。 |
| isBlocking          | boolean                                                        | 否  | 是 | 是否阻塞模式。true表示阻塞模式，false表示非阻塞模式，默认值为false。       |
| trustedApplications | Array\<string\>                                                | 否  | 是 | 受信任的应用信息列表，string类型表示的包名。当配置该列表后，仅该列表中的应用数据才能根据routes被VPN代理。API version 23前最多可配置64个受信任的应用包名；从API version 23开始最多可配置256个受信任的应用包名。<br>**注意**：trustedApplications和blockedApplications列表不能同时配置。                         |
| blockedApplications | Array\<string\>                                                 | 否  | 是 | 被阻止的应用信息列表，string类型表示的包名。当配置该列表后，该列表中的应用数据不会被VPN代理，其他应用可以根据routes配置被VPN代理。API version 23前最多可配置64个被阻止的应用包名；从API version 23开始最多可配置256个被阻止的应用包名。<br>**注意**：trustedApplications和blockedApplications列表不能同时配置。                         |
| isLocalNetworkRouted | boolean                                      | 否  | 是 | 是否将局域网流量路由到VPN。true表示允许局域网流量通过VPN转发，false表示局域网流量绕过VPN并直接通过物理网卡发送，默认值为false。<br>**注意**：设置为true时，VPN应用需要在routes中配置覆盖局域网网段（例如10.0.0.0/8、172.16.0.0/12、192.168.0.0/16、fc00::/7）的路由，否则局域网流量仍会通过物理网络发送。<br/>**ArkTS-Dyn起始版本：** 26.1.0<br/>**ArkTS-Sta起始版本：** 26.1.0<br/>**模型约束：** 此接口仅可在Stage模型下使用。 |

**示例：**

```js
import { vpnExtension} from '@kit.NetworkKit';

let vpnConfig: vpnExtension.VpnConfig = {
  addresses: [],
  vpnId: '123',
  routes: [{
    // 网卡名称配置为空时，系统默认将路由配置到VPN虚拟网卡。
    // 如填写非虚拟网卡实际名称，可能导致路由配置异常。
    interface: "vpn-tun",
    destination: {
      address: {
        address:'',
        family:1,
        port:8080
      },
      prefixLength:1
    },
    gateway: {
      // 网关地址配置为空时，系统默认将VPN虚拟网卡地址作为网关地址。
      // 如需使用非VPN虚拟网卡地址，请确保地址可达，否则可能导致路由配置失败。
      address:'',
      family:1,
      port:8080
    },
    hasGateway: true,
    isDefaultRoute: true,
  }],
  mtu: 1400,
  dnsAddresses: ["223.5.5.5", "223.6.6.6"],
  trustedApplications: [],
  blockedApplications: [],
}
let context: vpnExtension.VpnExtensionContext;

function vpnCreate(){
  let vpnConnection: vpnExtension.VpnConnection = vpnExtension.createVpnConnection(context);
  vpnConnection.create(vpnConfig).then((data) => {
    console.info("VPN create " + JSON.stringify(data));
  })
}
```

## 附录

VpnExtensionAbility不支持以下模块的引用。

| Kit | 模块 |
|--|--|
| Contacts Kit | [@ohos.contact (联系人)](../apis-contacts-kit/js-apis-contact.md) |
| Location Kit | [@ohos.geolocation (位置服务)](../apis-location-kit/js-apis-geolocation.md) |
| Location Kit | [@ohos.geoLocationManager (位置服务)](../apis-location-kit/js-apis-geoLocationManager.md) |
| Audio Kit | [@ohos.multimedia.audio (音频管理)](../apis-audio-kit/arkts-apis-audio.md) |
| Camera Kit | [@ohos.multimedia.camera (相机管理)](../apis-camera-kit/arkts-apis-camera.md) |
| Telephony Kit | [@ohos.telephony.call (拨打电话)](../apis-telephony-kit/js-apis-call.md) |
| Telephony Kit | [@ohos.telephony.sim (SIM卡管理)](../apis-telephony-kit/js-apis-sim.md) |
| Telephony Kit | [@ohos.telephony.sms (短信服务)](../apis-telephony-kit/js-apis-sms.md) |