# @ohos.net.webSocket (WebSocket连接)

<!--Kit: Network Kit-->
<!--Subsystem: Communication-->
<!--Owner: @wmyao_mm-->
<!--Designer: @guo-min_net-->
<!--Tester: @tongxilin-->
<!--Adviser: @zhang_yixin13-->

给第三方应用提供webSocket客户端和服务端服务器，实现客户端与服务端的双向连接。

客户端：使用WebSocket建立服务器与客户端的双向连接，需要先通过[createWebSocket](#websocketcreatewebsocket)方法创建[WebSocket](#websocket)对象，然后通过[connect](#connect)方法连接到服务器。当连接成功后，客户端会收到[open](#onopen)事件的回调，之后客户端就可以通过[send](#send)方法与服务器进行通信。当服务器发信息给客户端时，客户端会收到[message](#onmessage)事件的回调。当客户端想要取消此连接时，通过调用[close](#close)方法主动断开连接后，客户端会收到[close](#onclose)事件的回调。若在上述任一过程中发生错误，客户端会收到[error](#onerror)事件的回调。

服务端：（从API version 23开始支持全设备使用，之前仅支持TV设备使用）使用WebSocket建立服务器与客户端的双向连接，需要先通过[createWebSocketServer](#websocketcreatewebsocketserver19)方法创建[WebSocketServer](#websocketserver19)对象，然后通过[start](#start19)方法启动服务器，监听客户端的申请建链的消息。当连接成功后，服务端会收到[connect](#onconnect19)事件的回调，之后服务端可以通过[send](#send19)方法与客户端进行通信，或者通过[listAllConnections](#listallconnections19)方法列举出当前与服务端建链的所有客户端信息。当客户端给服务端发消息时，服务端会收到[messageReceive](#onmessagereceive19)事件回调。当服务端想断开与某个客户端的连接时，可以通过调用[close](#close19)方法主动断开与某个客户端的连接，之后服务端会收到[close](#onclose19)事件的回调。当服务端想停止service时，可以调用[stop](#stop19)方法。若在上述任一过程中发生错误，服务端会收到[error](#onerror19)事件的回调。


> **说明：**
>
> - 本模块同时支持ArkTS-Dyn、ArkTS-Sta。
>
>
> - 本模块首批接口从API version 6开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。


## 导入模块

```ts
import { webSocket } from '@kit.NetworkKit';
```

## webSocket.createWebSocket

createWebSocket(): WebSocket

创建一个WebSocket对象，里面包括建立连接、关闭连接、发送数据和订阅/取消订阅WebSocket连接的打开事件、接收到服务器消息事件、关闭事件和错误事件。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 6

**ArkTS-Sta起始版本：** 23

**返回值：**

| 类型                                | 说明                                                         |
| ---------------------------------- | ----------------------------------------------------------- |
| [WebSocket](#websocket) | 返回一个WebSocket对象，里面包括connect、send、close、on和off方法。 |

**示例：**

```ts
let ws: webSocket.WebSocket = webSocket.createWebSocket();
```

## WebSocket

在调用WebSocket的方法前，需要先通过[webSocket.createWebSocket](#websocketcreatewebsocket)创建一个WebSocket。

### connect

connect(url: string, callback: AsyncCallback\<boolean\>): void

根据URL地址，建立一个WebSocket连接。使用callback异步回调。

> **说明：**
>
>
>callback中返回的boolean值仅表示连接请求创建是否成功。如需感知WebSocket是否连接成功，需要在调用该接口前调用[on('open')](#onopen)订阅open事件。

**需要权限：** ohos.permission.INTERNET

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 6

**ArkTS-Sta起始版本：** 23

>**注意：**
>
>URL地址长度不能超过1024个字符，否则会连接失败。从API version 15开始，URL地址长度限制由1024修改为2048。从API version 26开始，URL地址长度限制由2048修改为8196。

**参数：**

| 参数名   | 类型                     | 必填 | 说明                         |
| -------- | ------------------------ | ---- | ---------------------------- |
| url      | string                   | 是   | 建立WebSocket连接的URL地址。 |
| callback | AsyncCallback\<boolean\> | 是   | 回调函数。true:连接请求创建成功；false:连接请求创建失败。                   |

**错误码：**

以下错误码的详细介绍参见[webSocket错误码](errorcode-net-webSocket.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID              | 错误信息                                   |
| --------------------- | ------------------------------------------ |
| 401                   | Parameter error.                           |
| 201                   | Permission denied.                         |
| 2302001               | Websocket url error. <br>适用版本：12+                       |
| 2302002               | Websocket certificate file does not exist. <br>适用版本：12+ |
| 2302003               | Websocket connection already exists. <br>适用版本：12+       |
| 2302998               | It is not allowed to access this domain. <br>适用版本：12+   |
| 2302999               | Websocket other unknown error. <br>适用版本：10+             |

**示例：**

ArkTS-Dyn示例：

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let ws = webSocket.createWebSocket();
let url = "ws://";
ws.connect(url, (err: BusinessError, value: boolean) => {
  if (!err) {
    console.info("connect success")
  } else {
    console.error(`connect fail. Code: ${err.code}, message: ${err.message}`)
  }
});
```

ArkTS-Sta示例：

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let ws = webSocket.createWebSocket();
let url = "ws://";
ws.connect(url, (err: BusinessError | null, value: boolean) => {
  if (!err?.code) {
    console.info("connect success")
  } else {
    console.error(`connect fail. Code: ${err.code}, message: ${err.message}`)
  }
});
```

### connect

connect(url: string, options: WebSocketRequestOptions, callback: AsyncCallback\<boolean\>): void

根据URL地址，建立一个WebSocket连接。使用callback异步回调。

> **说明：**
>
>callback中返回的boolean值仅表示连接请求创建是否成功。如需感知WebSocket是否连接成功，需要在调用该接口前调用[on('open')](#onopen)订阅open事件。

**需要权限：** ohos.permission.INTERNET

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 6

**ArkTS-Sta起始版本：** 23

>**注意：**
>
>URL地址长度不能超过1024个字符，否则会连接失败。从API version 15开始，URL地址长度限制由1024修改为2048。从API version 26开始，URL地址长度限制由2048修改为8196。

**参数：**

| 参数名   | 类型                     | 必填 | 说明                                                    |
| -------- | ------------------------ | ---- | ------------------------------------------------------- |
| url      | string                   | 是   | 建立WebSocket连接的URL地址。                            |
| options  | WebSocketRequestOptions  | 是   | 参考[WebSocketRequestOptions](#websocketrequestoptions)。 |
| callback | AsyncCallback\<boolean\> | 是   | 回调函数。true:连接请求创建成功；false:连接请求创建失败。                                              |

**错误码：**

以下错误码的详细介绍参见[webSocket错误码](errorcode-net-webSocket.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID              | 错误信息                                   |
| --------------------- | ------------------------------------------ |
| 401                   | Parameter error.                           |
| 201                   | Permission denied.                         |
| 2302001               | Websocket url error. <br>适用版本：12+                       |
| 2302002               | Websocket certificate file does not exist. <br>适用版本：12+ |
| 2302003               | Websocket connection already exists. <br>适用版本：12+       |
| 2302998               | It is not allowed to access this domain. <br>适用版本：12+   |
| 2302999               | Websocket other unknown error. <br>适用版本：10+             |

**示例：**

ArkTS-Dyn示例：

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

// 示例1：
let ws = webSocket.createWebSocket();
let options: webSocket.WebSocketRequestOptions | undefined;
if (options !=undefined) {
  options.header = {
     name1: "value1",
     name2: "value2",
     name3: "value3"
  };
  options.caPath = "";
}
let url = "ws://"
ws.connect(url, options, (err: BusinessError, value: Object) => {
  if (!err) {
    console.info("connect success")
  } else {
    console.error(`connect fail. Code: ${err.code}, message: ${err.message}`)
  }
});

// 示例2：
let url = "ws://"
let ws = webSocket.createWebSocket();
let options: webSocket.WebSocketRequestOptions = {
  minSupportTlsProtocol: webSocket.TlsProtocol.TLS_V_1_1
};
ws.connect(url, options, (err: BusinessError, value: Object) => {
  if (!err) {
    console.info("connect success")
  } else {
    console.error(`connect fail. Code: ${err.code}, message: ${err.message}`)
  }
});
```

ArkTS-Sta示例：

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let ws = webSocket.createWebSocket();
let options: webSocket.WebSocketRequestOptions | undefined;
if (options !=undefined) {
  options.header = {
     name1: "value1",
     name2: "value2",
     name3: "value3"
  };
  options.caPath = "";
}
let url = "ws://"
ws.connect(url, options, (err: BusinessError | null, value: Object) => {
  if (!err?.code) {
    console.info("connect success")
  } else {
    console.error(`connect fail. Code: ${err.code}, message: ${err.message}`)
  }
});
```

### connect

connect(url: string, options?: WebSocketRequestOptions): Promise\<boolean\>

根据URL地址和header，建立一个WebSocket连接。使用Promise异步回调。

> **说明：**
>
>callback中返回的boolean值仅表示连接请求创建是否成功。如需感知WebSocket是否连接成功，需要在调用该接口前调用[on('open')](#onopen)订阅open事件。

**需要权限：** ohos.permission.INTERNET

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 6

**ArkTS-Sta起始版本：** 23

> **注意：** 
>
>URL地址长度不能超过1024个字符，否则会连接失败。从API version 15开始，URL地址长度限制由1024修改为2048。从API version 26开始，URL地址长度限制由2048修改为8196。

**参数：**

| 参数名  | 类型                    | 必填 | 说明                                                    |
| ------- | ----------------------- | ---- | ------------------------------------------------------- |
| url     | string                  | 是   | 建立WebSocket连接的URL地址。                            |
| options | WebSocketRequestOptions | 否   | 参考[WebSocketRequestOptions](#websocketrequestoptions)。 |

**返回值：**

| 类型               | 说明                              |
| ----------------- | -------------------------------- |
| Promise\<boolean\> | 回调函数。true:连接请求创建成功；false:连接请求创建失败。 |

**错误码：**

以下错误码的详细介绍参见[webSocket错误码](errorcode-net-webSocket.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID              | 错误信息                                   |
| --------------------- | ------------------------------------------ |
| 401                   | Parameter error.                           |
| 201                   | Permission denied.                         |
| 2302001               | Websocket url error. <br>适用版本：12+                       |
| 2302002               | Websocket certificate file does not exist. <br>适用版本：12+ |
| 2302003               | Websocket connection already exists. <br>适用版本：12+       |
| 2302998               | It is not allowed to access this domain. <br>适用版本：12+   |
| 2302999               | Websocket other unknown error. <br>适用版本：10+             |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let ws = webSocket.createWebSocket();
let url = "ws://"
let promise = ws.connect(url);
promise.then((value: boolean) => {
  console.info("connect success")
}).catch((err:string) => {
  console.error("connect fail, error:" + JSON.stringify(err))
});
```

### send

send(data: string | ArrayBuffer, callback: AsyncCallback\<boolean\>): void

通过WebSocket连接发送数据。使用callback异步回调。

**需要权限：** ohos.permission.INTERNET

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 6

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名   | 类型                     | 必填 | 说明         |
| -------- | ------------------------ | ---- | ------------ |
| data     | string \| ArrayBuffer | 是   | 发送的数据。<br>API 6及更早版本仅支持string类型。API 8起同时支持string和ArrayBuffer类型。最大支持发送5242864字节数据(即5 * 1024 * 1024 - 16)，超过该大小会返回401错误码。 |
| callback | AsyncCallback\<boolean\> | 是   | 回调函数。true:发送请求创建成功；false:发送请求创建失败。   |

**错误码：**

以下错误码的详细介绍参见[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                 |
| ------- | ----------------------- |
| 401     | Parameter error.        |
| 201     | Permission denied.      |

**示例：**

ArkTS-Dyn示例：

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let ws = webSocket.createWebSocket();
let url = "ws://"
class OutValue {
  status: number = 0
  message: string = ""
}
ws.connect(url, (err: BusinessError, value: boolean) => {
    if (!err) {
      console.info("connect success")
    } else {
      console.error(`connect fail. Code: ${err.code}, message: ${err.message}`)
    }
});
ws.on('open', (err: BusinessError, value: Object) => {
  console.info("on open, status:" + (value as OutValue).status + ", message:" + (value as OutValue).message)
    ws.send("Hello, server!", (err: BusinessError, value: boolean) => {
    if (!err) {
      console.info("send success")
    } else {
      console.error(`send fail. Code: ${err.code}, message: ${err.message}`)
    }
  });
});
```

ArkTS-Sta示例：

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let url = "ws://";
const ws : webSocket.WebSocket = webSocket.createWebSocket();

ws.onOpen((data: webSocket.OpenResult | undefined) => {
  console.info(`onopen value is ${data?.status}`);
  ws.send('Hello, server!', (err: BusinessError<void>|null, value: boolean|undefined) => {
    if (err?.code) {
      console.error(`send fail: ${err?.code} ${err?.message}`);
    } else {
      console.info(`send success and value is ${value}`);
    }
  })
});
ws.connect(url, (err: BusinessError<void>|null, value: boolean|undefined) => {
  if (err?.code) {
    console.error(`test connect fail ${err?.code} ${err?.message}`);
  } else {
    console.info(`test connect success and value is ${value}`);
  }
});
```

> **说明：**
>
> send接口必须在监听到open事件后才可以调用。

### send

send(data: string | ArrayBuffer): Promise\<boolean\>

通过WebSocket连接发送数据。使用Promise异步回调。

**需要权限：** ohos.permission.INTERNET

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 6

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型   | 必填 | 说明         |
| ------ | ------ | ---- | ------------ |
| data     | string \| ArrayBuffer | 是   | 发送的数据。<br>API 6及更早版本仅支持string类型。API 8起同时支持string和ArrayBuffer类型。最大支持发送5242864字节数据(即5 * 1024 * 1024 - 16)，超过该大小会返回401错误码。 |

**返回值：**

| 类型               | 说明                              |
| ----------------- | -------------------------------- |
| Promise\<boolean\> | 以Promise形式返回发送数据的结果。true:发送请求创建成功；false:发送请求创建失败。 |

**错误码：**

以下错误码的详细介绍参见[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                 |
| ------- | ----------------------- |
| 401     | Parameter error.        |
| 201     | Permission denied.      |

**示例：**

ArkTS-Dyn示例：

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let ws = webSocket.createWebSocket();
let url = "ws://";
class OutValue {
  status: number = 0
  message: string = ""
}
ws.connect(url, (err: BusinessError, value: boolean) => {
    if (!err) {
      console.info("connect success");
    } else {
      console.error(`connect fail. Code: ${err.code}, message: ${err.message}`);
    }
});

ws.on('open', (err: BusinessError, value: Object) => {
  console.info("on open, status:" + (value as OutValue).status + ", message:" + (value as OutValue).message);
  let promise = ws.send("Hello, server!");
  promise.then((value: boolean) => {
    console.info("send success");
  }).catch((err:string) => {
    console.error("send fail, error:" + JSON.stringify(err));
  });
});
```

ArkTS-Sta示例：

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';
import hilog from '@ohos.hilog';

let domain: int = 0x0000;
let tag: string = ' WebsocketTestTag';
let url = "ws://";

const ws : webSocket.WebSocket = webSocket.createWebSocket();
ws.onOpen((data: webSocket.OpenResult | undefined) => {
  hilog.info(domain, tag, `onopen value is ${data?.status}`);
  ws.send('Hello, server!').then((value: boolean) => {
    hilog.info(domain, tag, `send success and value is ${value}`);
  }).catch((err: Error) => {
    hilog.info(domain, tag, `send fail ${err}`);
  })
});
ws.connect(url, (err: BusinessError<void>|null, value: boolean|undefined) => {
  if (err?.code) {
    hilog.info(domain, tag, `test connect fail ${err}`);
  } else {
    hilog.info(domain, tag, `test connect success and value is ${value}`);
  }
});
```

> **说明：**
>
> send接口必须在监听到open事件后才可以调用。

### close

close(callback: AsyncCallback\<boolean\>): void

关闭WebSocket连接。使用callback异步回调。

**需要权限：** ohos.permission.INTERNET

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 6

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名   | 类型                     | 必填 | 说明       |
| -------- | ------------------------ | ---- | ---------- |
| callback | AsyncCallback\<boolean\> | 是   | 回调函数。true:关闭请求创建成功；false:关闭请求创建失败。 |

**错误码：**

以下错误码的详细介绍参见[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                 |
| ------- | ----------------------- |
| 401     | Parameter error.        |
| 201     | Permission denied.      |

**示例：**

ArkTS-Dyn示例：

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let ws = webSocket.createWebSocket();
ws.close((err: BusinessError) => {
  if (!err) {
    console.info("close success");
  } else {
    console.error(`close fail. Code: ${err.code}, message: ${err.message}`);
  }
});
```

ArkTS-Sta示例：

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let ws = webSocket.createWebSocket();
ws.close((err: BusinessError<void>|null, value: Boolean|undefined) => {
  if (!err) {
    console.info("close success");
  } else {
    console.error(`close fail. Code: ${err.code}, message: ${err.message}`);
  }
});
```

### close

close(options: WebSocketCloseOptions, callback: AsyncCallback\<boolean\>): void

根据参数options，关闭WebSocket连接。使用callback异步回调。

**需要权限：** ohos.permission.INTERNET

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 6

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名   | 类型                     | 必填 | 说明                                                  |
| -------- | ------------------------ | ---- | ----------------------------------------------------- |
| options  | WebSocketCloseOptions    | 是   | 参考[WebSocketCloseOptions](#websocketcloseoptions)。 |
| callback | AsyncCallback\<boolean\> | 是   | 回调函数。true:关闭请求创建成功；false:关闭请求创建失败。                                            |

**错误码：**

以下错误码的详细介绍参见[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                 |
| ------- | ----------------------- |
| 401     | Parameter error.        |
| 201     | Permission denied.      |

**示例：**

ArkTS-Dyn示例：

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let ws = webSocket.createWebSocket();

let options: webSocket.WebSocketCloseOptions | undefined;
if (options != undefined) {
    options.code = 1000;
    options.reason = "your reason";
}
ws.close(options, (err: BusinessError) => {
    if (!err) {
        console.info("close success");
    } else {
        console.error(`close fail. Code: ${err.code}, message: ${err.message}`);
    }
});
```

ArkTS-Sta示例：

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let ws = webSocket.createWebSocket();

let options: webSocket.WebSocketCloseOptions;
if (options != undefined) {
    options.code = 1000;
    options.reason = "your reason";
}
ws.close(options, (err: BusinessError<void>|null, value: Boolean|undefined) => {
    if (!err) {
        console.info("close success");
    } else {
        console.error(`close fail. Code: ${err.code}, message: ${err.message}`);
    }
});
```

### close

close(options?: WebSocketCloseOptions): Promise\<boolean\>

根据可选参数code和reason，关闭WebSocket连接。使用Promise异步回调。

**需要权限：** ohos.permission.INTERNET

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 6

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名  | 类型                  | 必填 | 说明                                                  |
| ------- | --------------------- | ---- | ----------------------------------------------------- |
| options | WebSocketCloseOptions | 否   | 参考[WebSocketCloseOptions](#websocketcloseoptions)。 |

**返回值：**

| 类型               | 说明                              |
| ----------------- | -------------------------------- |
| Promise\<boolean\> | 以Promise形式返回关闭连接的结果。true:关闭请求创建成功；false:关闭请求创建失败。 |

**错误码：**

以下错误码的详细介绍参见[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                 |
| ------- | ----------------------- |
| 401     | Parameter error.        |
| 201     | Permission denied.      |

**示例：**

ArkTS-Dyn示例：

```ts
import { webSocket } from '@kit.NetworkKit';

let ws = webSocket.createWebSocket();
let options: webSocket.WebSocketCloseOptions | undefined;
if (options != undefined) {
    options.code = 1000;
    options.reason = "your reason";
}
let promise = ws.close();
promise.then((value: boolean) => {
    console.info("close success");
}).catch((err:string) => {
    console.error("close fail, error:" + JSON.stringify(err));
});
```

ArkTS-Sta示例：

```ts
import { webSocket } from '@kit.NetworkKit';

let ws = webSocket.createWebSocket();
let options: webSocket.WebSocketCloseOptions;
if (options != undefined) {
    options.code = 1000;
    options.reason = "your reason";
}
let promise = ws.close();
promise.then((value: boolean) => {
    console.info("close success");
}).catch((err: Error) => {
    console.error(`close fail, error: ${err}`);
});
```

### on('open')

on(type: 'open', callback: AsyncCallback\<Object\>): void

订阅WebSocket的打开事件。使用callback异步回调。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**参数：**

| 参数名   | 类型                    | 必填 | 说明                          |
| -------- | ----------------------- | ---- | ----------------------------- |
| type     | string                  | 是   | 订阅的事件类型。'open'：WebSocket的打开事件。 |
| callback | AsyncCallback\<Object\> | 是   | 回调函数。                    |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError, Callback } from '@kit.BasicServicesKit';

let ws= webSocket.createWebSocket();
class OutValue {
  status: number = 0
  message: string = ""
}
ws.on('open', (err: BusinessError, value: Object) => {
  console.info("on open, status:" + (value as OutValue).status + ", message:" + (value as OutValue).message);
});
```

### onOpen()<sup>23+</sup>

onOpen(callback: Callback\<OpenResult\>): void

订阅WebSocket的打开事件。使用callback异步回调。


**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Sta。

**参数：**

| 参数名   | 类型                    | 必填 | 说明                          |
| -------- | ----------------------- | ---- | ----------------------------- |
| callback | Callback\<OpenResult\> | 是   | 回调函数，返回WebSocket连接结果。<br>status: 连接状态码，message: 状态码说明。     |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let ws= webSocket.createWebSocket();
ws.onOpen((value: webSocket.OpenResult|undefined) => {
  console.info("onOpen, status:" + value?.status + ", message:" + value?.message);
});
```

### off('open')

off(type: 'open', callback?: AsyncCallback\<Object\>): void

取消订阅WebSocket的打开事件。使用callback异步回调。

> **说明：**
>
> 可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**参数：**

| 参数名   | 类型                    | 必填 | 说明                          |
| -------- | ----------------------- | ---- | ----------------------------- |
| type     | string                  | 是   | 取消订阅的事件类型。'open'：WebSocket的打开事件。 |
| callback | AsyncCallback\<Object\> | 否   | 回调函数。                    |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let ws = webSocket.createWebSocket();
class OutValue {
  status: number = 0
  message: string = ""
}
let callback1 = (err: BusinessError, value: Object) => {
 console.info("on open, status:" + ((value as OutValue).status + ", message:" + (value as OutValue).message));
}
ws.on('open', callback1);
// 可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。
ws.off('open', callback1);
```

### offOpen()<sup>23+</sup>

offOpen(callback?: Callback\<OpenResult\>): void

取消订阅WebSocket的打开事件。使用callback异步回调。

> **说明：**
>
> 可以指定传入offOpen中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Sta。

**参数：**

| 参数名   | 类型                    | 必填 | 说明                          |
| -------- | ----------------------- | ---- | ----------------------------- |
| callback | Callback\<OpenResult\> | 否   | 回调函数，用于指定需要移除的回调。 |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let ws = webSocket.createWebSocket();
let callback1 = (value: webSocket.OpenResult) => {
 console.info("onOpen, status:" + (value?.status + ", message:" + value?.message));
}
ws.onOpen(callback1);
// 可以指定传入onOpen中的callback取消一个订阅，也可以不指定callback清空所有订阅。
ws.offOpen(callback1);
```
### on('openInfo')

on(type: 'openInfo', callback: AsyncCallback\<WebSocketOpenInfo\>): void

订阅WebSocket的打开信息事件，使用callback异步回调。该事件用于获取WebSocket连接成功后的详细信息。该接口需要在调用[connect](#connect)发起连接请求前调用。
 
 **系统能力：** SystemCapability.Communication.NetStack
 
 **ArkTS-Dyn起始版本：** 26.0.0
 
**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。
 
 **模型约束：** 此接口仅可在Stage模型下使用。
 
 **参数：**

 | 参数名   | 类型                    | 必填 | 说明                          |
 | -------- | ----------------------- | ---- | ----------------------------- |
 | type     | string                  | 是   | 订阅的事件类型。'openInfo'：WebSocket的打开信息事件。 |
 | callback | AsyncCallback\<[WebSocketOpenInfo](#websocketopeninfo)\> | 是   | 回调函数。返回WebSocket连接的详细信息。 |

 **示例：**
```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let ws = webSocket.createWebSocket();
ws.on('openInfo', (err: BusinessError, value: webSocket.WebSocketOpenInfo) => {
  if (value?.protocol != undefined) {
    console.info(`on openInfo exists protocol: status: ${value.status}, message: ${value.message}, protocol: ${value.protocol}`);
  } else {
    console.info(`on openInfo, status: ${value.status}, message: ${value.message}, protocol: ${value.protocol}`);
  }
});
```

 ### off('openInfo')

 off(type: 'openInfo', callback?: AsyncCallback\<WebSocketOpenInfo\>): void

 取消订阅WebSocket的打开信息事件，使用callback异步回调。

 > **说明：**
 >
 > 可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。

 **系统能力：** SystemCapability.Communication.NetStack
 
 **ArkTS-Dyn起始版本：** 26.0.0
 
**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

 **模型约束：** 此接口仅可在Stage模型下使用。

 **参数：**

 | 参数名   | 类型                    | 必填 | 说明                          |
 | -------- | ----------------------- | ---- | ----------------------------- |
 | type     | string                  | 是   | 取消订阅的事件类型。'openInfo'：WebSocket的打开信息事件。 |
 | callback | AsyncCallback\<[WebSocketOpenInfo](#websocketopeninfo)\> | 否   | 回调函数。 |

 **示例：**
 
```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let ws = webSocket.createWebSocket();
let callback1 = (err: BusinessError, value: webSocket.WebSocketOpenInfo) => {
  if (value?.protocol != undefined) {
    console.info(`on openInfo exists protocol: status: ${value.status}, message: ${value.message}, protocol: ${value.protocol}`);
  } else {
    console.info(`on openInfo, status: ${value.status}, message: ${value.message}, protocol: ${value.protocol}`);
  }
};
ws.on('openInfo', callback1);
// 可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。
ws.off('openInfo', callback1);
```

### on('message')
on(type: 'message', callback: AsyncCallback\<string | ArrayBuffer\>): void

订阅WebSocket的接收服务器消息事件。使用callback异步回调。

> **说明：**
>
> AsyncCallback中的数据可以是字符串（API version 6开始支持）或ArrayBuffer（API version 8开始支持）。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。 

**参数：**

| 参数名   | 类型                    | 必填 | 说明                                         |
| -------- | ----------------------- | ---- | -------------------------------------------- |
| type     | string                  | 是   | 订阅的事件类型。'message'：WebSocket的接收服务器消息事件。 |
| callback | AsyncCallback\<string \| ArrayBuffer <sup>8+</sup>\> | 是   | 回调函数。                                   |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let ws = webSocket.createWebSocket();
ws.on('message', (err: BusinessError<void>, value: string | ArrayBuffer) => {
  console.info("on message, message:" + value)
});
```

### onMessage()<sup>23+</sup>

onMessage(callback: AsyncCallback\<string | ArrayBuffer\>): void

订阅WebSocket的接收服务器消息事件。使用callback异步回调。

> **说明：**
>
> AsyncCallback中的数据可以是字符串或ArrayBuffer。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Sta。

**参数：**

| 参数名   | 类型                    | 必填 | 说明                                         |
| -------- | ----------------------- | ---- | -------------------------------------------- |
| callback | AsyncCallback\<string \| ArrayBuffer\> | 是   | 回调函数，返回接收数据。          |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let ws = webSocket.createWebSocket();
ws.onMessage((err: BusinessError<void> | null, value: string | ArrayBuffer | undefined) => {
  console.info("onMessage, message:" + value);
});
```

### off('message')

off(type: 'message', callback?: AsyncCallback\<string | ArrayBuffer\>): void

取消订阅WebSocket的接收服务器消息事件。使用callback异步回调。

> **说明：**
>
> AsyncCallback中的数据可以是字符串(API 6)或ArrayBuffer(API 8)。
>
> 可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**参数：**

| 参数名   | 类型                                                | 必填 | 说明                                         |
| -------- | --------------------------------------------------- | ---- | -------------------------------------------- |
| type     | string                                              | 是   | 取消订阅的事件类型。'message'：WebSocket的接收到服务器消息事件。 |
| callback | AsyncCallback\<string \|ArrayBuffer <sup>8+</sup>\> | 否   | 回调函数。                                   |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let ws = webSocket.createWebSocket();
ws.off('message');
```

### offMessage()<sup>23+</sup>

offMessage(callback?: AsyncCallback\<string | ArrayBuffer\>): void

取消订阅WebSocket的接收服务器消息事件。

> **说明：**
>
> AsyncCallback中的数据可以是字符串或ArrayBuffer。
>
> 可以指定传入onMessage中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Sta。

**参数：**

| 参数名   | 类型                                                | 必填 | 说明                                         |
| -------- | --------------------------------------------------- | ---- | -------------------------------------------- |
| callback | AsyncCallback\<string \| ArrayBuffer\> | 否   | 回调函数，用于指定需要移除的回调。    |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let onMessageCallback = (err: BusinessError<void>|null, value: undefined|String|ArrayBuffer) => {
  console.info(`onMessageCallback，err：${JSON.stringify(err)}，value：${value}`);
}
let ws = webSocket.createWebSocket();

ws.onMessage(onMessageCallback);
ws.offMessage(onMessageCallback);
```

### on('close')

on(type: 'close', callback: AsyncCallback\<CloseResult\>): void

订阅WebSocket的关闭事件。使用callback异步回调。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**参数：**

| 参数名   | 类型                                            | 必填 | 说明                           |
| -------- | ----------------------------------------------- | ---- | ------------------------------ |
| type     | string                                          | 是   | 订阅的事件类型。'close'：WebSocket的关闭事件。 |
| callback | AsyncCallback\<CloseResult\> | 是   | 回调函数。<br>close：close错误码，reason：错误码说明 |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let ws = webSocket.createWebSocket();
ws.on('close', (err: BusinessError, value: webSocket.CloseResult) => {
  console.info("on close, code is " + value.code + ", reason is " + value.reason)
});
```

### onWebSocketClose()<sup>23+</sup>

onWebSocketClose(callback: AsyncCallback\<CloseResult\>): void

订阅WebSocket的关闭事件。使用callback异步回调。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Sta。

**参数：**

| 参数名   | 类型                                            | 必填 | 说明                           |
| -------- | ----------------------------------------------- | ---- | ------------------------------ |
| callback | AsyncCallback\<CloseResult\> | 是   | 回调函数。<br>close：close错误码，reason：错误码说明。 |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let ws = webSocket.createWebSocket();
ws.onWebSocketClose((err: BusinessError<void>|null, value: webSocket.CloseResult|undefined) => {
  console.info("on close, code is " + value?.code + ", reason is " + value?.reason);
});
```

### off('close')

off(type: 'close', callback?: AsyncCallback\<CloseResult\>): void

取消订阅WebSocket的关闭事件。使用callback异步回调。

> **说明：**
>
> 可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**参数：**

| 参数名   | 类型                                            | 必填 | 说明                           |
| -------- | ----------------------------------------------- | ---- | ------------------------------ |
| type     | string                                          | 是   | 取消订阅的事件类型。'close'：WebSocket的关闭事件。 |
| callback | AsyncCallback\<CloseResult\> | 否   | 回调函数。<br>close：close错误码，reason：错误码说明 |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let ws = webSocket.createWebSocket();
ws.off('close');
```

### offWebSocketClose()<sup>23+</sup>

offWebSocketClose(callback?: AsyncCallback\<CloseResult\>): void

取消订阅WebSocket的关闭事件。

> **说明：**
>
> 可以指定传入onWebSocketClose中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Sta。

**参数：**

| 参数名   | 类型                                            | 必填 | 说明                           |
| -------- | ----------------------------------------------- | ---- | ------------------------------ |
| callback | AsyncCallback\<CloseResult\> | 否   | 回调函数，用于指定需要移除的回调。 |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let onCloseCallback = (err: BusinessError<void>|null, data: webSocket.CloseResult|undefined) => {
  console.info(`onCloseCallback，closeResult：${data}`);
}
let ws = webSocket.createWebSocket();

ws.onWebSocketClose(onCloseCallback);
ws.offWebSocketClose(onCloseCallback);
```

### on('error')

on(type: 'error', callback: ErrorCallback): void

订阅WebSocket的Error事件。使用callback异步回调。

关于[error](#onerror)事件回调的错误码说明：WebSocket的本质是HTTP协议升级，若服务器同意升级，服务器会返回101。状态码表示协议从HTTP切换为WebSocket协议（触发open回调），而如果服务器拒绝了升级或出现其他异常，则返回200，表示服务器只是将请求当作普通的HTTP请求来处理。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**参数：**

| 参数名   | 类型          | 必填 | 说明                            |
| -------- | ------------- | ---- | ------------------------------- |
| type     | string        | 是   | 订阅的事件类型。'error'：WebSocket的Error事件。 |
| callback | ErrorCallback | 是   | 回调函数。 |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let ws = webSocket.createWebSocket();
ws.on('error', (err: BusinessError) => {
  console.error(`on error. Code: ${err.code}, message: ${err.message}`)
});
```

### onWebSocketError()<sup>23+</sup>

onWebSocketError(callback: ErrorCallback): void

订阅WebSocket的Error事件。使用callback异步回调。

**系统能力：** SystemCapability.Communication.NetStack

**参数：**

| 参数名   | 类型          | 必填 | 说明                            |
| -------- | ------------- | ---- | ------------------------------- |
| callback | ErrorCallback | 是   | 回调函数，返回Error事件结果。 |

**ArkTS模式：** 该接口仅适用于ArkTS-Sta。

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let ws = webSocket.createWebSocket();
ws.onWebSocketError((err: BusinessError) => {
  console.error(`onWebSocketError. Code: ${err.code}, message: ${err.message}`);
});
```

### off('error')

off(type: 'error', callback?: ErrorCallback): void

取消订阅WebSocket的Error事件。使用callback异步回调。

> **说明：**
>
> 可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**参数：**

| 参数名   | 类型          | 必填 | 说明                            |
| -------- | ------------- | ---- | ------------------------------- |
| type     | string        | 是   | 取消订阅的事件类型。'error'：WebSocket的Error事件。 |
| callback | ErrorCallback | 否   | 回调函数。                      |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let ws = webSocket.createWebSocket();
ws.off('error');
```

### offWebSocketError()<sup>23+</sup>

offWebSocketError(callback?: ErrorCallback): void

取消订阅WebSocket的Error事件。使用callback异步回调。

> **说明：**
>
> 可以指定传入onWebSocketError中的callback取消一个订阅，也可以不指定callback清空所有订阅。


**系统能力：** SystemCapability.Communication.NetStack

**参数：**

| 参数名   | 类型          | 必填 | 说明                            |
| -------- | ------------- | ---- | ------------------------------- |
| callback | ErrorCallback | 否   | 回调函数，用于指定需要移除的回调。      |

**ArkTS模式：** 该接口仅适用于ArkTS-Sta。

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let ws = webSocket.createWebSocket();
ws.offWebSocketError();
```

### on('dataEnd')<sup>11+</sup>

on(type: 'dataEnd', callback: Callback\<void\>): void

订阅WebSocket的数据接收结束事件。使用callback异步回调。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**参数：**

| 参数名   |       类型        | 必填 |                  说明                   |
| -------- | ---------------- | ---- | --------------------------------------- |
| type     | string           | 是   | 订阅的事件类型。'dataEnd'：WebSocket的数据接收结束事件。 |
| callback | Callback\<void\> | 是   | 回调函数。                              |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let ws = webSocket.createWebSocket();
ws.on('dataEnd', () => {
  console.info("on dataEnd");
});
```

### onDataEnd()<sup>23+</sup>

onDataEnd(callback: Callback\<void\>): void

订阅WebSocket的数据接收结束事件。使用callback异步回调。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Sta。

**参数：**

| 参数名   |       类型        | 必填 |                  说明                   |
| -------- | ---------------- | ---- | --------------------------------------- |
| callback | Callback\<void\> | 是   | 回调函数，在数据接收结束时被调用，不返回任何值。 |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let ws = webSocket.createWebSocket();
ws.onDataEnd(() => {
  console.info("onDataEnd");
});
```

### off('dataEnd')<sup>11+</sup>

off(type: 'dataEnd', callback?: Callback\<void\>): void

取消订阅WebSocket的数据接收结束事件。使用callback异步回调。

> **说明：**
>
> 可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**参数：**

| 参数名   |        类型       | 必填 |                说明                    |
| -------- | ---------------- | ---- | -------------------------------------- |
| type     | string           | 是   | 取消订阅的事件类型。'dataEnd'：WebSocket的数据接收结束事件。|
| callback | Callback\<void\> | 否   | 回调函数。                             |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let ws = webSocket.createWebSocket();
ws.off('dataEnd');
```

### offDataEnd()<sup>23+</sup>

offDataEnd(callback?: Callback\<void\>): void

取消订阅WebSocket的数据接收结束事件。使用callback异步回调。

> **说明：**
>
> 可以指定传入onDataEnd中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Sta。

**参数：**

| 参数名   |        类型       | 必填 |                说明                    |
| -------- | ---------------- | ---- | -------------------------------------- |
| callback | Callback\<void\> | 否   | 回调函数，用于指定需要移除的回调。                |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let onDataEndCallback = () => {
  console.info(`dataEnd callback`);
}
let ws = webSocket.createWebSocket();

ws.onDataEnd(onDataEndCallback);
ws.offDataEnd(onDataEndCallback);
```

### on('headerReceive')<sup>12+</sup>

on(type: 'headerReceive', callback: Callback\<ResponseHeaders\>): void

订阅HTTP Response Header事件。使用callback异步回调。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**参数：**

| 参数名   |        类型       | 必填 |                说明                    |
| -------- | ---------------- | ---- | -------------------------------------- |
| type     | string           | 是   | 订阅的事件类型。'headerReceive'：WebSocket的headerReceive事件。|
| callback | Callback\<ResponseHeaders\> | 是   | 回调函数，返回订阅事件。                             |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let ws = webSocket.createWebSocket();
ws.on('headerReceive', (data) => {
  console.info("on headerReceive " + JSON.stringify(data))
});
```

### onHeaderReceive()<sup>23+</sup>

onHeaderReceive(callback: Callback\<ResponseHeaders\>): void

订阅HTTP响应头事件。使用callback异步回调。

**ArkTS模式：** 该接口仅适用于ArkTS-Sta。

**系统能力：** SystemCapability.Communication.NetStack

**参数：**

| 参数名   |        类型       | 必填 |                说明                    |
| -------- | ---------------- | ---- | -------------------------------------- |
| callback | Callback\<ResponseHeaders\> | 是   | 回调函数，返回订阅事件。                             |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let ws = webSocket.createWebSocket();
ws.onHeaderReceive((data) => {
  console.info(`onHeaderReceive ${data}`);
});
```

### off('headerReceive')<sup>12+</sup>

off(type: 'headerReceive', callback?: Callback\<ResponseHeaders\>): void

取消订阅HTTP Response Header事件。使用callback异步回调。

> **说明：**
>
> 可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**参数：**

| 参数名   |        类型       | 必填 |                说明                    |
| -------- | ---------------- | ---- | -------------------------------------- |
| type     | string           | 是   | 取消订阅的事件类型。'headerReceive'：WebSocket的headerReceive事件。|
| callback | Callback\<ResponseHeaders\> | 否   | 回调函数，返回订阅事件。                           |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let ws = webSocket.createWebSocket();
ws.off('headerReceive');
```

### offHeaderReceive()<sup>23+</sup>

offHeaderReceive(callback?: Callback\<ResponseHeaders\>): void

取消订阅HTTP响应头事件。使用callback异步回调。

> **说明：**
>
> 可以指定传入onHeaderReceive中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**ArkTS模式：** 该接口仅适用于ArkTS-Sta。

**系统能力：** SystemCapability.Communication.NetStack

**参数：**

| 参数名   |        类型       | 必填 |                说明                    |
| -------- | ---------------- | ---- | -------------------------------------- |
| callback | Callback\<ResponseHeaders\> | 否   | 回调函数，用于指定需要移除的回调。  |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let ws = webSocket.createWebSocket();
ws.offHeaderReceive();
```

## webSocket.createWebSocketServer<sup>19+</sup>

createWebSocketServer(): WebSocketServer

创建一个WebSocketServer对象，包括启动服务、发送数据、关闭连接、列出客户端信息、停止服务，订阅/取消订阅webSocket连接的连接事件、接收到客户端消息事件、关闭事件和错误事件。

> **说明：**
>
> 从API version 23开始支持全设备使用，之前仅支持TV设备使用。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 19

**ArkTS-Sta起始版本：** 23

**返回值：**

| 类型                                | 说明                                                         |
| ---------------------------------- | ----------------------------------------------------------- |
| [WebSocketServer](#websocketserver19) | 返回一个WebSocketServer对象，里面包括start、listAllConnections、send、close、stop、on和off方法。 |

**示例：**

```ts
let ws: webSocket.WebSocketServer = webSocket.createWebSocketServer();
```

## WebSocketServer<sup>19+</sup>

在调用WebSocketServer方法前，需要先通过[webSocket.createWebSocketServer](#websocketcreatewebsocketserver19)创建一个WebSocketServer。

### start<sup>19+</sup>

start(config: WebSocketServerConfig): Promise\<boolean\>

配置config参数，启动服务端service。使用Promise异步回调。

> **说明：**
>
> 在多次调用该接口时，应避免监听同一端口。

**需要权限：** ohos.permission.INTERNET

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 19

**ArkTS-Sta起始版本：** 24

**参数：**

| 参数名  | 类型                    | 必填 | 说明                                                     |
| ------- | ----------------------- | ---- | ------------------------------------------------------ |
| config  | [WebSocketServerConfig](#websocketserverconfig19)   | 是   | 启动websocketServer服务器。 |

**返回值：**

| 类型               | 说明                              |
| ----------------- | -------------------------------- |
| Promise\<boolean\> | promise对象。返回true表示服务器启动成功；返回false表示服务启动失败。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[webSocket错误码](errorcode-net-webSocket.md)。

| 错误码ID   | 错误信息                                   |
| -------   | ------------------------------------------ |
| 201       | Permission denied.                         |
| 2302002   | Websocket certificate file does not exist. |
| 2302004   | Can't listen on the given NIC.            |
| 2302005   | Can't listen on the given Port.           |
| 2302007   | Websocket port already occupied. <br>适用版本：24+ |
| 2302999   | Websocket other unknown error.             |

**示例：**

ArkTS-Dyn示例：

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let localServer: webSocket.WebSocketServer;
let config: webSocket.WebSocketServerConfig = {
  serverPort: 8080, // 监听端口
  maxConcurrentClientsNumber: 10,
  maxConnectionsForOneClient: 10,
}

localServer = webSocket.createWebSocketServer();
localServer.start(config).then((success: boolean) => {
  if (success) {
    console.info('webSocket server start success');
  } else {
    console.error('websocket server start failed');
  }
}).catch((error: BusinessError) => {
  console.error(`Failed to start. Code: ${error.code}, message: ${error.message}`);
});
```

ArkTS-Sta示例：

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let localServer: webSocket.WebSocketServer;
let config: webSocket.WebSocketServerConfig = {
  serverPort: 8080, // 监听端口
  maxConcurrentClientsNumber: 10,
  maxConnectionsForOneClient: 10,
}

localServer = webSocket.createWebSocketServer();
localServer.start(config).then((success: boolean) => {
  if (success) {
    console.info('webSocket server start success');
  } else {
    console.error('websocket server start failed');
  }
}).catch((err: Error) => {
  let error = err as BusinessError;
  console.error(`Failed to start. Code: ${error.code}, message: ${error.message}`);
});
```

### send<sup>19+</sup>

send(data: string \| ArrayBuffer, connection: WebSocketConnection): Promise\<boolean\>

通过WebSocket连接发送数据。使用Promise异步回调。

> **说明：**
>
> send接口必须在监听到connect事件后才可以调用。

**需要权限：** ohos.permission.INTERNET

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 19

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名  | 类型                    | 必填 | 说明                                                     |
| ---------- | ---------------------- | --------------------- | ------------------------------------------------ |
| data       | string \| ArrayBuffer                       | 是  | 服务端发送消息的数据，同时支持string（字符串）和ArrayBuffer（二进制）类型。最大支持发送5242864字节数据(即5 * 1024 * 1024 - 16)，超过该大小会返回401错误码。 |
| connection | [WebSocketConnection](#websocketconnection19) | 是  | 发送的客户端信息。                              |

**返回值：**

| 类型               | 说明                              |
| ----------------- | -------------------------------- |
| Promise\<boolean\> | promise对象。返回true表示发送请求创建成功；返回false表示发送请求创建失败。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[webSocket错误码](errorcode-net-webSocket.md)。

| 错误码ID | 错误信息                 |
| ------- | ----------------------- |
| 201     | Permission denied.      |
| 2302006 | websocket connection does not exist.        |

**示例：**

ArkTS-Dyn示例：

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let localServer: webSocket.WebSocketServer;
let config: webSocket.WebSocketServerConfig = {
  serverPort: 8080, // 监听端口
  maxConcurrentClientsNumber: 10,
  maxConnectionsForOneClient: 10,
}

localServer = webSocket.createWebSocketServer();
localServer.start(config).then((success: boolean) => {
  if (success) {
    console.info('webSocket server start success');
  } else {
    console.error('websocket server start failed');
  }
}).catch((error: BusinessError) => {
  console.error(`Failed to start. Code: ${error.code}, message: ${error.message}`);
});

localServer.on('connect', async (connection: webSocket.WebSocketConnection) => {
  console.info(`New client connected! Client ip: ${connection.clientIP}, Client port: ${connection.clientPort}`);
  // 当收到on('connect')事件时，可以通过send()方法与客户端进行通信
  localServer.send("Hello, I'm server!", connection).then((success: boolean) => {
    if (success) {
      console.info('message send successfully');
    } else {
      console.error('message send failed');
    }
  }).catch((error: BusinessError) => {
    console.error(`message send failed, Code: ${error.code}, message: ${error.message}`);
  });
});
```

ArkTS-Sta示例：

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let localServer: webSocket.WebSocketServer;
let config: webSocket.WebSocketServerConfig = {
  serverPort: 8080, // 监听端口
  maxConcurrentClientsNumber: 10,
  maxConnectionsForOneClient: 10,
}

localServer = webSocket.createWebSocketServer();
localServer.start(config).then((success: boolean) => {
  if (success) {
    console.info('webSocket server start success');
  } else {
    console.error('websocket server start failed');
  }
}).catch((err: Error) => {
  let error = err as BusinessError;
  console.error(`Failed to start. Code: ${error?.code}, message: ${error?.message}`);
});

localServer.onConnect((connection: webSocket.WebSocketConnection) => {
  console.info(`New client connected! Client ip: ${connection.clientIP}, Client port: ${connection.clientPort}`);
  // 当收到onConnect事件时，可以通过send()方法与客户端进行通信
  localServer.send("Hello, I'm server!", connection).then((success: boolean) => {
    if (success) {
      console.info('message send successfully');
    } else {
      console.error('message send failed');
    }
  }).catch((err: Error) => {
    let error = err as BusinessError;
    console.error(`message send failed, Code: ${error?.code}, message: ${error?.message}`);
  });
});
```

### listAllConnections<sup>19+</sup>

listAllConnections(): WebSocketConnection[]

获取与服务端连接的所有客户端信息。

**需要权限：** ohos.permission.INTERNET

**系统能力：** SystemCapability.Communication.NetStack

>**说明：**
>
>该接口为异步调用，返回结果需通过await关键字等待异步操作完成，以确保正确获取到所有客户端连接信息。

**ArkTS-Dyn起始版本：** 19

**ArkTS-Sta起始版本：** 23

**返回值：**
| 类型                                        | 说明                         |
| ------------------------------------------- | ---------------------------- |
| [WebSocketConnection](#websocketconnection19)[] | 以字符串数组形式返回所有客户端的信息。|

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                 |
| ------- | ----------------------- |
| 201     | Permission denied.      |

**示例：**

ArkTS-Dyn示例：

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let connections: webSocket.WebSocketConnection[] = [];
let localServer: webSocket.WebSocketServer;
let config: webSocket.WebSocketServerConfig = {
  serverPort: 8080, // 监听端口
  maxConcurrentClientsNumber: 10,
  maxConnectionsForOneClient: 10,
}

localServer = webSocket.createWebSocketServer();
localServer.start(config).then((success: boolean) => {
  if (success) {
    console.info('webSocket server start success');
  } else {
    console.error('websocket server start failed');
  }
}).catch((error: BusinessError) => {
  console.error(`Failed to start. Code: ${error.code}, message: ${error.message}`);
});

localServer.on('connect', async (connection: webSocket.WebSocketConnection) => {
  console.info(`New client connected! Client ip: ${connection.clientIP}, Client port: ${connection.clientPort}`);
  try {
    connections = await localServer.listAllConnections();
    if (connections.length === 0) {
      console.info('client list is empty');
    } else {
      console.info(`client list cnt: ${connections.length}, client connections list is: ${connections}`);
    }
  } catch (error) {
    console.error(`Failed to listAllConnections. Code: ${error.code}, message: ${error.message}`);
  }
});
```

ArkTS-Sta示例：

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let connections: webSocket.WebSocketConnection[] = [];
let localServer: webSocket.WebSocketServer;
let config: webSocket.WebSocketServerConfig = {
  serverPort: 8080, // 监听端口
  maxConcurrentClientsNumber: 10,
  maxConnectionsForOneClient: 10,
}

localServer = webSocket.createWebSocketServer();
localServer.start(config).then((success: boolean) => {
  if (success) {
    console.info('webSocket server start success');
  } else {
    console.error('websocket server start failed');
  }
}).catch((err: Error) => {
  let error = err as BusinessError;
  console.error(`Failed to start. Code: ${error.code}, message: ${error.message}`);
});

localServer.onConnect((connection: webSocket.WebSocketConnection) => {
  console.info(`New client connected! Client ip: ${connection.clientIP}, Client port: ${connection.clientPort}`);
  try {
    connections = localServer.listAllConnections();
    if (connections.length === 0) {
      console.info('client list is empty');
    } else {
      console.info(`client list cnt: ${connections.length}, client connections list is: ${connections}`);
    }
  } catch (error) {
    console.error(`Failed to listAllConnections. Code: ${error.code}, message: ${error.message}`);
  }
});
```

### close<sup>19+</sup>

close(connection: WebSocketConnection, options?: webSocket.WebSocketCloseOptions): Promise\<boolean\>

关闭指定websocket连接。使用Promise异步回调。

**需要权限：** ohos.permission.INTERNET

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 19

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名  | 类型                    | 必填 | 说明                                                     |
| ---------- | --------------------- | ---- | ----------------------------------------------------- |
| connection | [WebSocketConnection](#websocketconnection19) | 是  | 客户端信息，包括客户端的ip地址和端口号port。                   |
| options    | [webSocket.WebSocketCloseOptions](#websocketcloseoptions) | 否  | 关闭WebSocket连接时，可选参数的类型和说明。<br>- 错误码默认：200。原因值默认：Websocket connect failed。 |

**返回值：**

| 类型               | 说明                                                                       |
| ----------------- | ------------------------------------------------------------------------- |
| Promise\<boolean\> | promise对象。返回true表示关闭请求创建成功；返回false表示关闭请求创建失败。      |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[webSocket错误码](errorcode-net-webSocket.md)。

| 错误码ID | 错误信息                 |
| ------- | ----------------------- |
| 201     | Permission denied.      |
| 2302006 | websocket connection does not exist.|

**示例：**

ArkTS-Dyn示例：

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let localServer: webSocket.WebSocketServer;
let config: webSocket.WebSocketServerConfig = {
  serverPort: 8080, // 监听端口
  maxConcurrentClientsNumber: 10,
  maxConnectionsForOneClient: 10,
}

localServer = webSocket.createWebSocketServer();
localServer.start(config).then((success: boolean) => {
  if (success) {
    console.info('webSocket server start success');
  } else {
    console.error('websocket server start failed');
  }
}).catch((error: BusinessError) => {
  console.error(`Failed to start. Code: ${error.code}, message: ${error.message}`);
});

localServer.on('connect', (connection: webSocket.WebSocketConnection) => {
  console.info(`New client connected! Client ip: ${connection.clientIP}, Client port: ${connection.clientPort}`);
  localServer.close(connection).then((success: boolean) => {
    if (success) {
      console.info('close client successfully');
    } else {
      console.error('close client failed');
    }
  });
});
```

ArkTS-Sta示例：

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let localServer: webSocket.WebSocketServer;
let config: webSocket.WebSocketServerConfig = {
  serverPort: 8080, // 监听端口
  maxConcurrentClientsNumber: 10,
  maxConnectionsForOneClient: 10,
}

localServer = webSocket.createWebSocketServer();
localServer.start(config).then((success: boolean) => {
  if (success) {
    console.info('webSocket server start success');
  } else {
    console.error('websocket server start failed');
  }
}).catch((err: Error) => {
  let error = err as BusinessError;
  console.error(`Failed to start. Code: ${error.code}, message: ${error.message}`);
});

localServer.onConnect((connection: webSocket.WebSocketConnection) => {
  console.info(`New client connected! Client ip: ${connection.clientIP}, Client port: ${connection.clientPort}`);
  localServer.close(connection).then((success: boolean) => {
    if (success) {
      console.info('close client successfully');
    } else {
      console.error('close client failed');
    }
  });
});
```

### stop<sup>19+</sup>

stop(): Promise\<boolean\>

停止服务端服务。使用Promise异步回调。

**需要权限：** ohos.permission.INTERNET

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 19

**ArkTS-Sta起始版本：** 23

**返回值：**

| 类型               | 说明                                                                       |
| ----------------- | ------------------------------------------------------------------------- |
| Promise\<boolean\> | promise对象。返回true表示停止服务端service请求创建成功；返回false表示停止服务端service请求创建失败。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                 |
| ------- | ----------------------- |
| 201     | Permission denied.      |

**示例：**

ArkTS-Dyn示例：

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let localServer: webSocket.WebSocketServer;
let config: webSocket.WebSocketServerConfig = {
  serverPort: 8080, // 监听端口
  maxConcurrentClientsNumber: 10,
  maxConnectionsForOneClient: 10,
}

localServer = webSocket.createWebSocketServer();
localServer.start(config).then((success: boolean) => {
  if (success) {
    console.info('webSocket server start success');
  } else {
    console.error('websocket server start failed');
  }
}).catch((error: BusinessError) => {
  console.error(`Failed to start. Code: ${error.code}, message: ${error.message}`);
});

localServer.stop().then((success: boolean) => {
  if (success) {
    console.info('server stop service successfully');
  } else {
    console.error('server stop service failed');
  }
});
```

ArkTS-Sta示例：

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let localServer: webSocket.WebSocketServer;
let config: webSocket.WebSocketServerConfig = {
  serverPort: 8080, // 监听端口
  maxConcurrentClientsNumber: 10,
  maxConnectionsForOneClient: 10,
}

localServer = webSocket.createWebSocketServer();
localServer.start(config).then((success: boolean) => {
  if (success) {
    console.info('webSocket server start success');
  } else {
    console.error('websocket server start failed');
  }
}).catch((err: Error) => {
  let error = err as BusinessError;
  console.error(`Failed to start. Code: ${error.code}, message: ${error.message}`);
});

localServer.stop().then((success: boolean) => {
  if (success) {
    console.info('server stop service successfully');
  } else {
    console.error('server stop service failed');
  }
});
```

### on('connect')<sup>19+</sup>

on(type: 'connect', callback: Callback\<WebSocketConnection\>): void

订阅WebSocketServer的连接事件（客户端与服务端建链成功）。使用callback异步回调。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**参数：**

| 参数名  | 类型                    | 必填 | 说明                                                     |
| -------- | ----------------------- | ---- | ------------------------------------------------------- |
| type     | string                  | 是  | 事件回调类型，支持的事件为'connect'，当onconnect()调用完成，客户端与服务端建链成功。 |
| callback | Callback\<[WebSocketConnection](#websocketconnection19)\> | 是 | 回调函数。连接的客户端信息。|

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError, Callback } from '@kit.BasicServicesKit';

let localServer = webSocket.createWebSocketServer();
localServer.on('connect', (connection: webSocket.WebSocketConnection) => {
  console.info(`New client connected! Client ip: ${connection.clientIP}, Client port: ${connection.clientPort}`);
});
```

### onConnect()<sup>23+</sup>

onConnect(callback: Callback\<WebSocketConnection\>): void

订阅WebSocketServer的连接事件（客户端与服务端建链成功）。使用callback异步回调。

**ArkTS模式：** 该接口仅适用于ArkTS-Sta。

**系统能力：** SystemCapability.Communication.NetStack

**参数：**

| 参数名  | 类型                    | 必填 | 说明                                                     |
| -------- | ----------------------- | ---- | ------------------------------------------------------- |
| callback | Callback\<[WebSocketConnection](#websocketconnection19)\> | 是 | 回调函数。连接的客户端信息。|

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError, Callback } from '@kit.BasicServicesKit';

let localServer = webSocket.createWebSocketServer();
localServer.onConnect((connection: webSocket.WebSocketConnection) => {
  console.info(`New client connected! Client ip: ${connection.clientIP}, Client port: ${connection.clientPort}`);
});
```

### off('connect')<sup>19+</sup>

off(type: 'connect', callback?: Callback\<WebSocketConnection\>): void

取消订阅WebSocketServer的连接事件（客户端与服务端建链成功）。使用callback异步回调。

> **说明：**
>
> 可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**参数：**

| 参数名  | 类型                    | 必填 | 说明                                                     |
| -------- | ----------------------- | ---- | ------------------------------------------- |
| type     | string                  | 是  | 事件回调类型，支持的事件为'connect'，当offconnect()调用完成，取消监听连接事件成功。 |
| callback | Callback\<[WebSocketConnection](#websocketconnection19)\> | 否  | 回调函数。连接的客户端信息。 |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let localServer = webSocket.createWebSocketServer();
localServer.off('connect');
```

### offConnect()<sup>23+</sup>

offConnect(callback?: Callback\<WebSocketConnection\>): void

取消订阅WebSocketServer的连接事件（客户端与服务端建链成功）。

> **说明：**
>
> 可以指定传入onConnect中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**ArkTS模式：** 该接口仅适用于ArkTS-Sta。

**系统能力：** SystemCapability.Communication.NetStack

**参数：**

| 参数名  | 类型                    | 必填 | 说明                                                     |
| -------- | ----------------------- | ---- | ------------------------------------------- |
| callback | Callback\<[WebSocketConnection](#websocketconnection19)\> | 否  | 回调函数，用于指定需要移除的回调。|

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let localServer = webSocket.createWebSocketServer();
let callback = (connection: webSocket.WebSocketConnection) => {
  console.info(`connections: ${JSON.stringify(connection)}`);
}
localServer.onConnect(callback);
localServer.offConnect(callback);
```

### on('messageReceive')<sup>19+</sup>

on(type: 'messageReceive', callback: Callback\<WebSocketMessage\>): void

订阅WebSocketServer的接收客户端消息的事件。使用callback异步回调。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**参数：**

| 参数名  | 类型                    | 必填 | 说明                                                     |
| -------- | ----------------------- | ---- | -------------------------------- |
| type     | string                  | 是  | 事件回调类型，支持的事件为'messageReceive'，当onmessageReceive()调用完成，接收到客户端消息成功。 |
| callback | Callback\<[WebSocketMessage](#websocketmessage19)\> | 是  | 回调函数。<br>clientconnection:客户端信息，data:客户端发送的数据消息。|

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let localServer = webSocket.createWebSocketServer();
localServer.on('messageReceive', (message: webSocket.WebSocketMessage) => {
  console.info(`on message received, client: ${message.clientConnection}, data: ${message.data}`);
});
```

### onMessageReceive()<sup>23+</sup>

onMessageReceive(callback: Callback\<WebSocketMessage\>): void

订阅WebSocketServer的接收客户端消息的事件。使用callback异步回调。

**ArkTS模式：** 该接口仅适用于ArkTS-Sta。

**系统能力：** SystemCapability.Communication.NetStack

**参数：**

| 参数名  | 类型                    | 必填 | 说明                                                     |
| -------- | ----------------------- | ---- | -------------------------------- |
| callback | Callback\<[WebSocketMessage](#websocketmessage19)\> | 是  | 回调函数。<br>clientconnection:客户端信息，data:客户端发送的数据消息。|

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let localServer = webSocket.createWebSocketServer();
localServer.onMessageReceive((message: webSocket.WebSocketMessage) => {
  console.info(`on message received, client: ${message.clientConnection}, data: ${message.data}`);
});
```

### off('messageReceive')<sup>19+</sup>

off(type: 'messageReceive', callback?: Callback\<WebSocketMessage\>): void

取消订阅WebSocketServer的接收到客户端消息事件。使用callback异步回调。

> **说明：**
>
> 可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**参数：**

| 参数名  | 类型                    | 必填 | 说明                                                     |
| -------- | --------------------------------------------------- | ---- | -------------------------------------------- |
| type     | string                  | 是  | 事件回调类型，支持的事件为'messageReceive'，当offmessageReceive()调用完成，取消订阅接收客户端消息成功。 |
| callback | Callback\<[WebSocketMessage](#websocketmessage19)\> |  否 | 从指定客户端接收到的消息，包括客户端的信息和数据。<br>- clientconnection：客户端信息。<br>- data：客户端发送的消息。|

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let localServer = webSocket.createWebSocketServer();
localServer.off('messageReceive');
```

### offMessageReceive()<sup>23+</sup>

offMessageReceive(callback?: Callback\<WebSocketMessage\>): void

取消订阅WebSocketServer的接收到客户端消息事件。

> **说明：**
>
> 可以指定传入onMessageReceive中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**ArkTS模式：** 该接口仅适用于ArkTS-Sta。

**系统能力：** SystemCapability.Communication.NetStack

**参数：**

| 参数名  | 类型                    | 必填 | 说明                                                     |
| -------- | --------------------------------------------------- | ---- | -------------------------------------------- |
| callback | Callback\<[WebSocketMessage](#websocketmessage19)\> |  否 | 回调函数，用于指定需要移除的回调。 |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let localServer = webSocket.createWebSocketServer();
let callback = (message: webSocket.WebSocketMessage) => {
  console.info(`message: ${JSON.stringify(message)}}`);
}
localServer.onMessageReceive(callback);
localServer.offMessageReceive(callback);
```

### on('close')<sup>19+</sup>

on(type: 'close', callback: ClientConnectionCloseCallback): void

订阅WebSocketServer的关闭事件。使用callback异步回调。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**参数：**

| 参数名  | 类型                    | 必填 | 说明                                                     |
| -------- | ----------------------------------------------- | ---- | ----------------------------------- |
| type     | string                                          | 是  | 事件回调类型，支持的事件为'close'，当onclose()调用完成，连接关闭成功。 |
| callback | [ClientConnectionCloseCallback](#clientconnectionclosecallback19) | 是  | 回调函数。<br>close：close错误码；reason：错误码说明。 |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let localServer = webSocket.createWebSocketServer();
localServer.on('close', (clientConnection: webSocket.WebSocketConnection, closeReason: webSocket.CloseResult) => {
  console.info(`client close, client: ${clientConnection}, closeReason: Code: ${closeReason.code}, reason: ${closeReason.reason}`);
});
```

### onWebSocketServerClose()<sup>23+</sup>

onWebSocketServerClose(callback: ClientConnectionCloseCallback): void

订阅WebSocketServer的关闭事件。使用callback异步回调。

**ArkTS模式：** 该接口仅适用于ArkTS-Sta。

**系统能力：** SystemCapability.Communication.NetStack

**参数：**

| 参数名  | 类型                    | 必填 | 说明                                                     |
| -------- | ----------------------------------------------- | ---- | ----------------------------------- |
| callback | [ClientConnectionCloseCallback](#clientconnectionclosecallback19) | 是  | 回调函数。<br>close：close错误码；reason：错误码说明。 |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let localServer = webSocket.createWebSocketServer();
localServer.onWebSocketServerClose((clientConnection: webSocket.WebSocketConnection, closeReason: webSocket.CloseResult) => {
  console.info(`client close, client: ${clientConnection}, closeReason: Code: ${closeReason.code}, reason: ${closeReason.reason}`);
});
```

### off('close')<sup>19+</sup>

off(type: 'close', callback?: ClientConnectionCloseCallback): void

取消订阅WebSocketServer的关闭事件。使用callback异步回调。

> **说明：**
>
> 可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**参数：**

| 参数名  | 类型                    | 必填 | 说明                                                     |
| -------- | ----------------------------------------------- | ---- | ---------------------------------- |
| type     | string                                          | 是  | 事件回调类型，支持的事件为'close'，当offclose()调用完成，取消订阅连接关闭事件成功。 |
| callback | [ClientConnectionCloseCallback](#clientconnectionclosecallback19) | 否  | 回调函数。<br>close：close错误码；reason：错误码说明。 |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let localServer = webSocket.createWebSocketServer();
localServer.off('close');
```

### offWebSocketServerClose()<sup>23+</sup>

offWebSocketServerClose(callback?: ClientConnectionCloseCallback): void

取消订阅WebSocketServer的关闭事件。

> **说明：**
>
> 可以指定传入onWebSocketServerClose中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**ArkTS模式：** 该接口仅适用于ArkTS-Sta。

**系统能力：** SystemCapability.Communication.NetStack

**参数：**

| 参数名  | 类型                    | 必填 | 说明                                                     |
| -------- | ----------------------------------------------- | ---- | ---------------------------------- |
| callback | [ClientConnectionCloseCallback](#clientconnectionclosecallback19) | 否  | 回调函数，用于指定需要移除的回调。 |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let localServer = webSocket.createWebSocketServer();
let closeCallback = (clientConnection: webSocket.WebSocketConnection, closeReason: webSocket.CloseResult) => {
  console.info(`connection: ${JSON.stringify(clientConnection)}, closeReason: ${JSON.stringify(closeReason)}`);
}
localServer.onWebSocketServerClose(closeCallback);
localServer.offWebSocketServerClose(closeCallback);
```

### on('error')<sup>19+</sup>

on(type: 'error', callback: ErrorCallback): void

订阅WebSocketServer的Error事件。使用callback异步回调。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**参数：**

| 参数名  | 类型                    | 必填 | 说明                                                     |
| -------- | ------------- | ---- | ------------------------------------ |
| type     | string        | 是  | 事件回调类型，支持的事件为'error'，当onerror()调用完成，error事件发生。 |
| callback | [ErrorCallback](../apis-basic-services-kit/js-apis-base.md#errorcallback) | 是  | 回调函数。|

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let localServer = webSocket.createWebSocketServer();
localServer.on('error', (err: BusinessError) => {
  console.error(`error. Code: ${error.code}, message: ${error.message}`);
});
```

### onWebSocketServerError()<sup>23+</sup>

onWebSocketServerError(callback: ErrorCallback): void

订阅WebSocketServer的Error事件。使用callback异步回调。

**ArkTS模式：** 该接口仅适用于ArkTS-Sta。

**系统能力：** SystemCapability.Communication.NetStack

**参数：**

| 参数名  | 类型                    | 必填 | 说明                                                     |
| -------- | ------------- | ---- | ------------------------------------ |
| callback | [ErrorCallback](../apis-basic-services-kit/js-apis-base.md#errorcallback) | 是  | 回调函数，返回Error事件结果。 |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let localServer = webSocket.createWebSocketServer();
localServer.onWebSocketServerError((err: BusinessError) => {
  console.error(`error. Code: ${err.code}, message: ${err.message}`);
});
```

### off('error')<sup>19+</sup>

off(type: 'error', callback?: ErrorCallback): void

取消订阅WebSocketServer的Error事件。使用callback异步回调。

> **说明：**
>
> 可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Dyn。

**参数：**

| 参数名  | 类型                    | 必填 | 说明                           |
| -------- | ------------- | ---- | --------------------------------- |
| type     | string        | 是 |  事件回调类型，支持的事件为'error'，当offerror()调用完成，取消订阅error事件成功。 |
| callback | [ErrorCallback](../apis-basic-services-kit/js-apis-base.md#errorcallback) | 否 | 回调函数。默认值：200。                         |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let localServer = webSocket.createWebSocketServer();
localServer.off('error');
```

### offWebSocketServerError()<sup>23+</sup>

offWebSocketServerError(callback?: ErrorCallback): void

取消订阅WebSocketServer的Error事件。

> **说明：**
>
> 可以指定传入onWebSocketServerError中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**ArkTS模式：** 该接口仅适用于ArkTS-Sta。

**系统能力：** SystemCapability.Communication.NetStack

**参数：**

| 参数名  | 类型                    | 必填 | 说明                           |
| -------- | ------------- | ---- | --------------------------------- |
| callback | [ErrorCallback](../apis-basic-services-kit/js-apis-base.md#errorcallback) | 否 | 回调函数，用于指定需要移除的回调。  |

**示例：**

```ts
import { webSocket } from '@kit.NetworkKit';

let localServer = webSocket.createWebSocketServer();
let callback = (err: Error) => {
  console.info(`error. Code: ${err.code}, message: ${err.message}`);
}
localServer.onWebSocketServerError(callback);
localServer.offWebSocketServerError(callback);
localServer.offWebSocketServerError();
```

## WebSocketRequestOptions

建立WebSocket连接时，可选参数的类型和说明。

**系统能力：** SystemCapability.Communication.NetStack

| 名称 | 类型 |  只读  | 可选 | 说明                                                         |
| ------ | --------- |------ | ---- | ------------------------------------------------------------ |
| header | ArkTS-Dyn: Object<br>ArkTS-Sta: Record\<string, string> |  否  |  是   | 建立WebSocket连接可选参数，代表建立连接时携带的HTTP头信息。参数内容自定义，也可以不指定。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本：** 6 <br>**ArkTS-Sta起始版本：** 23|
| caPath<sup>11+</sup> | string |  否  |  是  | 如果设置了此参数，系统将使用用户指定路径的CA证书，(开发者需保证该路径下CA证书的可访问性)，否则将使用系统预设CA证书，系统预设CA证书位置：/etc/ssl/certs/cacert.pem。证书路径为沙箱映射路径（开发者可通过UIAbilityContext提供的能力获取应用沙箱路径）。目前仅支持格式为pem的文本证书。<br>**ArkTS-Dyn起始版本：** 11 <br>**ArkTS-Sta起始版本：** 23 |
| clientCert<sup>11+</sup> | [ClientCert](#clientcert11) |   否  |  是   | 支持传输客户端证书。<br>**ArkTS-Dyn起始版本：** 11 <br>**ArkTS-Sta起始版本：** 23 |
| proxy<sup>12+</sup> | [ProxyConfiguration](#proxyconfiguration12) |  否  | 是 | 通信过程中的代理信息，默认使用系统网络代理。<br>**ArkTS-Dyn起始版本：** 12 <br>**ArkTS-Sta起始版本：** 23 |
| protocol<sup>12+</sup> | string |  否  | 是 | 自定义Sec-WebSocket-Protocol字段，默认为空字符串。    <br>**ArkTS-Dyn起始版本：** 12 <br>**ArkTS-Sta起始版本：** 23          |
| skipServerCertVerification<sup>20+</sup> | boolean | 否 | 是 | 是否跳过服务器证书验证。true表示跳过服务器证书验证，false表示不跳过服务器证书验证。默认为false。<br>**ArkTS-Dyn起始版本：** 20 <br>**ArkTS-Sta起始版本：** 26.0.0     |
| pingInterval<sup>21+</sup> | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 是 | 自定义[心跳检测](../../network/websocket-connection.md#场景介绍)时间，默认为30s。每pingInterval周期会发起心跳检测，设置为0则表示关闭心跳检测。最大值：30000s，最小值：0s。<br>**ArkTS-Dyn起始版本：** 21  <br>**ArkTS-Sta起始版本：** 26.0.0 |
| pongTimeout<sup>21+</sup> | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 是 | 自定义发起心跳检测后，超时断开时间，默认为30s。发起心跳检测后若pongTimeout时间未响应则断开连接。最大值：30000s，最小值：0s。pongTimeout须小于等于pingInterval。<br>**ArkTS-Dyn起始版本：** 21  <br>**ArkTS-Sta起始版本：** 26.0.0|
| minSupportTlsProtocol | [TlsProtocol](#tlsprotocol) | 否 | 是 | 自定义支持的最低TLS协议版本。例如：设置该参数为TLS_V_1_1，则客户端可支持TLS协议版本有TLS1.1、TLS1.2、TLS1.3。<br>**ArkTS-Dyn起始版本：** 26.0.0 <br>**ArkTS-Sta起始版本：** 26.0.0 <br>**模型约束：** 此接口仅可在Stage模型下使用。|
| supportOriginPort | boolean | 否 | 是 | Origin是WebSocket握手请求中的HTTP请求头字段，用于标识请求来源，服务端可据此进行来源校验。该参数用于控制Origin字段是否携带自定义端口号。默认值为false。设置为true时：<br/>- 调用[connect](#connect)接口后，若其第一个参数url中指定的协议为ws，且显式指定的端口号不是80，则Origin字段中会携带对应的端口；其他情况不携带端口号。<br/>- 调用[connect](#connect)接口后，若其第一个参数url中指定的协议为wss，且显式指定的端口号不是443，则Origin字段中会携带对应的端口号；其他情况不携带端口号。<br/>设置为false时，Origin字段不会携带端口号。<br>**ArkTS-Dyn起始版本：** 26.0.0 <br>**ArkTS-Sta起始版本：** 26.0.0 <br>**模型约束：** 此接口仅可在Stage模型下使用。 |
| serverName | string | 否 | 是 | WSS（通过TLS加密的WebSocket连接）建连场景下，TLS握手时的SNI（Server Name Indication）服务名称，仅支持域名，用于IP直连场景下显式指定SNI，供服务端选择相应的证书。<br/>- 设置后，TLS握手使用该参数作为SNI，握手请求Host头的主机名也使用该域名。Host头沿用原有端口规则。header中自定义的Host头将被删除，其他请求头保留。<br/>- 未设置时，SNI与Host头均使用[url](#connect-2)中的主机名（即域名或IP的部分，不含端口）。<br/>- 本参数在调用[WebSocket.connect()](#connect-2)时读取并生效。连接建立后修改该参数不影响当前连接。若要使修改生效，需关闭当前连接后重新调用WebSocket.connect()。<br/>- 仅对加密的WSS连接生效，明文WebSocket连接忽略该参数。<br/>- 取值非法（如IP地址、非法域名、超过127字节）时忽略该参数，按未设置处理。最大长度为127字节。默认值为undefined。<br/>**ArkTS-Dyn起始版本：** 26.1.0<br/>**ArkTS-Sta起始版本：** 26.1.0<br/>**模型约束：** 此接口仅可在Stage模型下使用。 |

## ClientCert<sup>11+</sup>

客户端证书类型。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 11

**ArkTS-Sta起始版本：** 23

| 名称 | 类型   | 只读 |可选| 说明                |
| ------ | ------ | ---- |---|----------------|
| certPath   | string  | 否   |否 |证书路径。             |
| keyPath | string | 否   |否| 证书密钥的路径。          |
| keyPassword | string | 否   |是| 证书密钥的密码。缺省为空字符串。 |

## ProxyConfiguration<sup>12+</sup>
type ProxyConfiguration = 'system' | 'no-proxy' | HttpProxy

网络代理配置信息

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 12

**ArkTS-Sta起始版本：** 23

|  类型   | 说明                      |
| ------  |------------------------- |
| 'system'   |  使用系统默认网络代理。 |
| 'no-proxy' |  不使用网络代理。 |
| [HttpProxy](js-apis-net-connection.md#httpproxy10)  | 使用指定的网络代理。 |

## WebSocketCloseOptions

关闭WebSocket连接时，可选参数的类型和说明。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 6

**ArkTS-Sta起始版本：** 23

| 名称 | 类型   | 只读 | 可选  | 说明                                                         |
| ------ | ------ | ---- | ---------|--------------------------------------------------- |
| code   | ArkTS-Dyn: number<br/>ArkTS-Sta: int | 否 | 是  | 错误码，关闭WebSocket连接时的可选参数，可根据实际情况来填。传入值必须为正整数，取值范围为[1000,1015]。如果未指定错误码或传入值不在上述范围内，code将会被设置为默认值1000。。 |
| reason | string | 否 | 是    | 原因值，关闭WebSocket连接时的可选参数，可根据实际情况来填。如果未指定原因值，则原因值将会被设置为默认值`CLOSE_NORMAL`。 |

## CloseResult<sup>10+</sup>

关闭WebSocket连接时，订阅close事件得到的关闭结果。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 10

**ArkTS-Sta起始版本：** 23

| 名称 | 类型   | 只读 | 可选  | 说明                                                         |
| ------ | ------ | ---- | -----|------------------------------------------------------- |
| code   | ArkTS-Dyn: number<br/>ArkTS-Sta: int |  否 | 否   | 错误码，订阅close事件得到的关闭连接的错误码。 |
| reason | string |  否 | 否   | 原因值，订阅close事件得到的关闭连接的错误原因。 |

## OpenResult

打开WebSocket连接时，订阅onOpen事件得到的打开结果。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS模式：** 该接口仅适用于ArkTS-Sta。

| 名称 | 类型   | 只读 | 可选  | 说明                                                         |
| ------ | ------ | ---- | -----| ------------------------------------------------------------ |
| status   | int |  否 | 否   | 结果状态，订阅onOpen事件得到的打开连接的状态码。<br>**ArkTS-Sta起始版本：** 23 |
| message | string |  否 | 否   | 结果信息，订阅onOpen事件得到的打开连接的结果信息。<br>**ArkTS-Sta起始版本：** 23 |

## ResponseHeaders<sup>12+</sup>

ArkTS-Dyn: type ResponseHeaders = { [k: string]: string | string[] | undefined; }

ArkTS-Sta: type ResponseHeaders = Record\<string, string | string[] | undefined\>

服务器发送的响应头。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 12

**ArkTS-Sta起始版本：** 23

| 名称   |类型|必填| 说明                                                         |
| ------ | ------ | ---------- | ----------------------------------------------- |
|[k:string] | ArkTS-Dyn: {[k:string]:string \| string[] \| undefined}<br>ArkTS-Sta: Record\<string, string \| string[] \| undefined\> | 否 | ArkTS-Dyn: header数据类型为键值对、字符串或者undefined。<br>ArkTS-Sta: header数据类型为键值对，键为字符串，值为字符串、字符串数组或者undefined。 |

## close错误码说明

发送给服务端的错误码必须为正整数，取值范围为[1000,1015],可以自行定义，如果未指定错误码或传入值不在上述范围内，错误码将会被设置为默认值1000。下面的列表仅供参考。

**系统能力：** SystemCapability.Communication.NetStack

| 值        | 说明               |
| -------- | ----------------- |
| 1000      | 正常关闭。           |
| 1001      | 服务器主动关闭。     |
| 1002      | 协议错误。           |
| 1003      | 无法处理的数据类型。 |
| 1004~1015 | 保留值。             |

## HttpProxy<sup>12+</sup>

type HttpProxy = connection.HttpProxy

网络全局代理配置信息。

**系统能力：** SystemCapability.Communication.NetManager.Core

**ArkTS-Dyn起始版本：** 12

**ArkTS-Sta起始版本：** 23

|       类型       |            说明             |
| ---------------- | --------------------------- |
| connection.HttpProxy | 使用指定的网络代理。    |

## WebSocketServerConfig<sup>19+</sup>

启动服务端的service时，需要输入的配置信息和说明。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 19

**ArkTS-Sta起始版本：** 23

| 名称 | 类型   | 只读 | 可选 | 说明                                                         |
| ---------- | ------ | ---- | ---- | ----------------------------------------------------- |
| serverIP   | string | 否   | 是   |  服务端监听特定ip地址，默认是`0.0.0.0`。 |
| serverPort | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否   | 否   | 服务端监听的端口号。                   |
| serverCert | [ServerCert](#servercert19) | 否  | 是   | 指定服务端证书的信息，包括服务端证书文件路径和服务端证书的私钥文件路径。 |
| protocol   | string | 否   | 是   | 自定义协议。 |
| maxConcurrentClientsNumber | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 否   | 最大并发客户端数量，当达到最大数时，服务端拒绝新连接。默认最大数量为10。 |
| maxConnectionsForOneClient | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 否   | 单个客户端的最大连接数。默认最大数量为10。 |

## ServerCert<sup>19+</sup>

指定服务端证书的信息，包括服务端证书文件路径和服务端证书的私钥文件路径。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 19

**ArkTS-Sta起始版本：** 23

| 名称 | 类型   | 只读 | 可选 | 说明                            |
| ------ | ------ | ---- | --- | ----------------------- |
| certPath   | string |  否    | 否   | 服务端证书文件路径。      |
| keyPath    | string |  否    | 否   | 服务端证书的私钥文件路径。|

## WebSocketMessage<sup>19+</sup>

从指定客户端接收到的消息，包括客户端的信息和数据。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 19

**ArkTS-Sta起始版本：** 23

| 名称 | 类型   | 只读 | 可选 | 说明                                      |
| ------ | ------ | ---- | ---- | ------------------------------------------------------- |
| data   | string \|ArrayBuffer  | 否  | 否   | 接收到的客户端发的消息数据。 |
| clientConnection | [WebSocketConnection](#websocketconnection19) | 否  | 否   | 客户端信息，包括客户端的ip地址和端口号port。|

## WebSocketConnection<sup>19+</sup>

客户端信息，包括客户端的ip地址和端口号port。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 19

**ArkTS-Sta起始版本：** 23

| 名称 | 类型   | 只读 | 可选 | 说明                            |
| ------ | ------ | ---- | --- |------------------ |
| clientIP   | string | 否   | 否   | 客户端的ip地址。     |
| clientPort | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否   | 否   | 客户端的端口号port。 |

## ClientConnectionCloseCallback<sup>19+</sup>

type ClientConnectionCloseCallback = (clientConnection: WebSocketConnection, closeReason: CloseResult) => void

关闭WebSocketServer连接时，订阅close事件得到的指定客户端的关闭结果。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 19

**ArkTS-Sta起始版本：** 23

**参数：**
| 参数名 | 类型   | 必填 | 说明                            |
| ---------------- | ------------------- | ----  | --------------------------------------------- |
| clientConnection | [WebSocketConnection](#websocketconnection19) | 是 | 客户端信息，包括客户端的IP地址和端口号port。             |
| closeReason | [CloseResult](#closeresult10) | 是 | 关闭WebSocket连接时，订阅close事件得到的关闭结果。 |

## TlsProtocol

TLS协议类型。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 26.0.0

**ArkTS-Sta起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

|            名称         | 值   | 说明        |
| ----------------------- | ---- | ---------- |
| TLS_V_1_0 | 0    | TLS版本号1.0。  |
| TLS_V_1_1  | 1    | TLS版本号1.1。 |
| TLS_V_1_2 | 2    | TLS版本号1.2。 |
| TLS_V_1_3 | 3    | TLS版本号1.3。 |

## WebSocketOpenInfo

WebSocket连接成功后的详细信息。

**系统能力：** SystemCapability.Communication.NetStack

**ArkTS-Dyn起始版本：** 26.0.0

**ArkTS-Sta起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称 | 类型   | 只读 | 可选 | 说明                                                         |
| ------ | ------ | ---- | ---- | ------------------------------------------------------------ |
| status | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 否 | 服务器返回的状态码。例如：101表示建链成功并升级为WebSocket协议。 |
| message | string | 否 | 否 | 服务器返回的状态信息。与status字段对应，例如：status=101时，该字段返回`Switching Protocols`。 |
| protocol | string | 否 | 是 | 服务器返回的协商后的协议。 |