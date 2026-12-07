# @ohos.resourceschedule.backgroundLoader (后台加载任务)

<!--Kit: Background Tasks Kit-->
<!--Subsystem: ResourceSchedule-->
<!--Owner: @loleo-->
<!--Designer: @yangjia-->
<!--Tester: @leetestnady-->
<!--Adviser: @HelloCrease-->

本模块支持后台加载任务的注册、取消、查询及完成通知操作。在开发过程中，如果需要通过预先加载应用数据来提升应用启动速度，可调用本模块提供的接口来注册后台加载任务。系统将在空闲时段，综合当前内存占用、剩余电量及设备温度等因素进行智能调度与执行。开发指导请参考[后台加载任务开发指南](../../task-management/background-loader.md)。

> **说明：** 
>
> 本模块同时支持ArkTs-Dyn、ArkTS-Sta。
>

## 导入模块

```ts
import { backgroundLoader } from '@kit.BackgroundTasksKit';
```
## 常量

**ArkTs-Dyn起始版本：** 26.1.0

**ArkTs-Sta起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.ResourceSchedule.WorkScheduler

| 名称 | 类型 | 值 | 说明 |
| -------- | -------- | -------- | -------- |
| ON_START | string | 'onStart' | 应用需通过[Callee](../apis-ability-kit/js-apis-app-ability-uiAbility.md#callee)将回调方法（名称为ON_START）注册至系统，后续由系统通过[Caller](../apis-ability-kit/js-apis-app-ability-uiAbility.md#caller)触发该回调。代码示例参考[finishTask](#backgroundloaderfinishtask)函数的完整实例。 |
| ON_STOP | string | 'onStop' | 应用需要实现后台加载任务onStop的回调方法，处理后台加载任务被异常终止的情况。代码示例参考[finishTask](#backgroundloaderfinishtask)函数的完整实例。|

## backgroundLoader.registerTask

registerTask(taskInfo: TaskInfo): void

注册后台加载任务，成功后会将任务添加到后台加载任务队列，满足触发条件后系统调度执行该任务。多次注册会覆盖原有任务，仅最后一次生效。建议在`UIAbility.onCreate`生命周期中通过`Callee`注册`ON_START`和`ON_STOP`之后再注册后台加载任务。应用如果持有用户可感知的敏感权限，则不允许注册。

**ArkTs-Dyn起始版本：** 26.1.0

**ArkTs-Sta起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限**：ohos.permission.KEEP_BACKGROUND_RUNNING

**系统能力**：SystemCapability.ResourceSchedule.WorkScheduler

**参数**：
| 参数名  | 类型                    | 必填   | 说明             |
| ----   | --------------------- | ---- | -------------- |
| taskInfo | [TaskInfo](#taskinfo) | 是    | 指定后台加载任务具体信息，包括任务ID和目标AbilityName。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[backgroundLoader错误码](errorcode-backgroundLoader.md)。

| 错误码ID  | 错误信息             |
| ---- | --------------------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 9710001 | Memory operation failed. |
| 9710002 | Parcel operation failed. |
| 9710003 | Background loader service operation failed. |
| 9710004 | Parameter error. |
| 9710005 | Background load failed. |
| 9710006 | Background load prohibited. |

**示例**：

> **说明：**
>
> 以下示例为骨架代码，仅示意接口调用方式；完整可编译版本请参见[完整示例代码](#完整示例代码)。

ArkTS-Dyn示例：

```ts
import { UIAbility, AbilityConstant, Want } from '@kit.AbilityKit';
import { backgroundLoader } from '@kit.BackgroundTasksKit';
import { rpc } from '@kit.IPCKit';
import { BusinessError } from '@kit.BasicServicesKit';

export default class TestAppMainUIAbility extends UIAbility {
  // 01.定义后台加载的onStart回调方法
  private handleOnStart(data: rpc.MessageSequence): rpc.Parcelable {
    // 执行后台加载任务
  }

  // 02.定义后台加载的onStop回调方法
  private handleOnStop(data: rpc.MessageSequence): rpc.Parcelable {
    // 停止后台加载任务并做善后处理
  }

  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
    console.info('Callee onCreate is called');
    try {
      // 03.注册后台加载回调方法
      this.callee.on(backgroundLoader.ON_START, (data: rpc.MessageSequence): rpc.Parcelable => {
        return this.handleOnStart(data);
      });
      this.callee.on(backgroundLoader.ON_STOP, (data: rpc.MessageSequence): rpc.Parcelable => {
        return this.handleOnStop(data);
      });

      // 04.定义后台加载任务的参数
      let taskInfo: backgroundLoader.TaskInfo = {
        taskId: 1,
        abilityName: 'TestAppMainUIAbility'
      };

      // 05.注册启动后台加载任务，系统将任务记录持久化保存，用于后续调度
      backgroundLoader.registerTask(taskInfo);
      console.info('registerTask success');
    } catch (error) {
      console.error(`backgroundLoader.registerTask catch error, code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
      // 如果是注册后台加载任务失败，则需要取消注册ON_START和ON_STOP回调
      this.callee.off(backgroundLoader.ON_START);
      this.callee.off(backgroundLoader.ON_STOP);
    }
  }
}
```

ArkTS-Sta示例：

```ts
'use static'
import { UIAbility, AbilityConstant, Want } from '@kit.AbilityKit';
import { backgroundLoader } from '@ohos.resourceschedule.backgroundLoader';
import { rpc } from '@kit.IPCKit';
import { BusinessError } from '@kit.BasicServicesKit';

export default class TestAppMainUIAbility extends UIAbility {
  // 01.定义后台加载的onStart回调方法
  private handleOnStart(data: rpc.MessageSequence): rpc.Parcelable {
    // 执行后台加载任务
  }

  // 02.定义后台加载的onStop回调方法
  private handleOnStop(data: rpc.MessageSequence): rpc.Parcelable {
    // 停止后台加载任务并做善后处理
  }

  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
    console.info('Callee onCreate is called');
    try {
      // 03.注册后台加载回调方法
      this.callee.on(backgroundLoader.ON_START, (data: rpc.MessageSequence): rpc.Parcelable => {
        return this.handleOnStart(data);
      });
      this.callee.on(backgroundLoader.ON_STOP, (data: rpc.MessageSequence): rpc.Parcelable => {
        return this.handleOnStop(data);
      });

      // 04.定义后台加载任务的参数
      let taskInfo: backgroundLoader.TaskInfo = {
        taskId: 1,
        abilityName: 'TestAppMainUIAbility'
      };

      // 05.注册启动后台加载任务，系统将任务记录持久化保存，用于后续调度
      backgroundLoader.registerTask(taskInfo);
      console.info('registerTask success');
    } catch (error) {
      console.error(`backgroundLoader.registerTask catch error, code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
      // 如果是注册后台加载任务失败，则需要取消注册ON_START和ON_STOP回调
      this.callee.off(backgroundLoader.ON_START);
      this.callee.off(backgroundLoader.ON_STOP);
    }
  }
}
```

## backgroundLoader.unregisterTask

unregisterTask(taskInfo: TaskInfo): void

取消注册后台加载任务。当不再需要后台加载任务（例如任务处理逻辑异常）时，可调用此接口停用该功能。应用版本升级或重新安装后，系统会自动清除已注册的后台加载任务，此时应用无须手动取消注册，但需重新注册。后台加载任务正在执行期间不允许取消注册；且在调用unregisterTask前，请先调用[Callee.off](../apis-ability-kit/js-apis-app-ability-uiAbility.md#off)取消注册ON_START和ON_STOP回调。

**ArkTs-Dyn起始版本：** 26.1.0

**ArkTs-Sta起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限**：ohos.permission.KEEP_BACKGROUND_RUNNING

**系统能力**：SystemCapability.ResourceSchedule.WorkScheduler

**参数**：
| 参数名  | 类型                    | 必填   | 说明             |
| ----   | --------------------- | ---- | -------------- |
| taskInfo | [TaskInfo](#taskinfo) | 是    | 指定后台加载任务具体信息，包括任务ID和目标AbilityName。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[backgroundLoader错误码](errorcode-backgroundLoader.md)。

| 错误码ID  | 错误信息             |
| ---- | --------------------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 9710001 | Memory operation failed. |
| 9710002 | Parcel operation failed. |
| 9710003 | Background loader service operation failed. |
| 9710004 | Parameter error. |
| 9710005 | Background load failed. |
| 9710006 | Background load prohibited. |

**示例**：

> **说明：**
>
> 以下示例为骨架代码，仅示意接口调用方式；完整可编译版本请参见[完整示例代码](#完整示例代码)。

ArkTS-Dyn示例：

```ts
import { UIAbility, AbilityConstant, Want } from '@kit.AbilityKit';
import { backgroundLoader } from '@kit.BackgroundTasksKit';
import { rpc } from '@kit.IPCKit';
import { BusinessError } from '@kit.BasicServicesKit';

export default class TestAppMainUIAbility extends UIAbility {
  private loadLogic() {
    // 应用后台加载逻辑，如刷新资讯、获取消息和视频缓存
    // 处理如果失败，则抛出异常
  }

  private handleOnStart(data: rpc.MessageSequence): rpc.Parcelable {
    console.info(`background loader Task OnStart`);

    let taskInfo: backgroundLoader.TaskInfo = {
      taskId: 1,
      abilityName: 'TestAppMainUIAbility'
    };

    try {
      // 执行应用后台加载的业务逻辑
      this.loadLogic();
    } catch (error) {
      console.error(`Load task catch error, code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
      // 01. 如果是应用后台处理逻辑抛出异常且是严重错误，先通告系统加载任务完成
      backgroundLoader.finishTask(taskInfo);
      // 02. 再取消注册ON_START和ON_STOP回调
      this.callee.off(backgroundLoader.ON_START);
      this.callee.off(backgroundLoader.ON_STOP);
      // 03. 最后取消注册后台加载任务
      backgroundLoader.unregisterTask(taskInfo);
      return new ReplyParcelable();
    }

    // 后台加载任务完成后，通知系统任务完成
  }
  // 其他代码...
}
```

ArkTS-Sta示例：

```ts
'use static'
import { UIAbility, AbilityConstant, Want } from '@kit.AbilityKit';
import { backgroundLoader } from '@ohos.resourceschedule.backgroundLoader';
import { rpc } from '@kit.IPCKit';
import { BusinessError } from '@kit.BasicServicesKit';

export default class TestAppMainUIAbility extends UIAbility {
  private loadLogic() {
    // 应用后台加载逻辑，如刷新资讯、获取消息和视频缓存
    // 处理如果失败，则抛出异常
  }

  private handleOnStart(data: rpc.MessageSequence): rpc.Parcelable {
    console.info(`background loader Task OnStart`);

    let taskInfo: backgroundLoader.TaskInfo = {
      taskId: 1,
      abilityName: 'TestAppMainUIAbility'
    };

    try {
      // 执行应用后台加载的业务逻辑
      this.loadLogic();
    } catch (error) {
      console.error(`Load task catch error, code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
      // 01. 如果是应用后台处理逻辑抛出异常且是严重错误，先通告系统加载任务完成
      backgroundLoader.finishTask(taskInfo);
      // 02. 再取消注册ON_START和ON_STOP回调
      this.callee.off(backgroundLoader.ON_START);
      this.callee.off(backgroundLoader.ON_STOP);
      // 03. 最后取消注册后台加载任务
      backgroundLoader.unregisterTask(taskInfo);
      return new ReplyParcelable();
    }

    // 后台加载任务完成后，通知系统任务完成
  }
  // 其他代码...
}
```

## backgroundLoader.getTaskInfo

ArkTs-Dyn: getTaskInfo(taskId: number): Promise\<TaskInfo>

ArkTs-Sta: getTaskInfo(taskId: int): Promise\<TaskInfo>


查询已经注册的后台加载任务，使用Promise形式返回。

**ArkTs-Dyn起始版本：** 26.1.0

**ArkTs-Sta起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限**：ohos.permission.KEEP_BACKGROUND_RUNNING

**系统能力**：SystemCapability.ResourceSchedule.WorkScheduler


**参数**：

| 参数名    | 类型     | 必填   | 说明       |
| ------ | ------ | ---- | -------- |
| taskId | ArkTs-Dyn: number <br> ArkTs-Sta: int  | 是    | 需要查询的后台加载任务ID，取值范围为整数。 |

**返回值**： 

| 类型                              | 说明                                       |
| ------------------------------- | ---------------------------------------- |
| Promise\<[TaskInfo](#taskinfo)> | Promise对象，如果传入的taskId是已经注册过的taskId，则返回从WorkSchedulerService获取的任务，否则抛出异常。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[backgroundLoader错误码](errorcode-backgroundLoader.md)。

| 错误码ID  | 错误信息             |
| ---- | --------------------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 9710001 | Memory operation failed. |
| 9710002 | Parcel operation failed. |
| 9710003 | Background loader service operation failed. |
| 9710004 | Parameter error. |
| 9710006 | Background load prohibited. |

**示例**：

> **说明：**
>
> 以下示例为骨架代码，仅示意接口调用方式；完整可编译版本请参见[完整示例代码](#完整示例代码)。

ArkTS-Dyn示例：

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { backgroundLoader } from '@kit.BackgroundTasksKit';

let taskId: number = 1;
backgroundLoader.getTaskInfo(taskId).then((taskInfo: backgroundLoader.TaskInfo) => {
  console.info(`backgroundLoaderLog getTaskInfo success, ${JSON.stringify(taskInfo)}`);
}).catch((error: BusinessError) => {
  console.error(`backgroundLoaderLog getTaskInfo failed. code is ${error.code} message is ${error.message}`);
});
``` 

ArkTS-Sta示例：

```ts
'use static'
import { BusinessError } from '@kit.BasicServicesKit';
import { backgroundLoader } from '@ohos.resourceschedule.backgroundLoader';

let taskId: number = 1;
backgroundLoader.getTaskInfo(taskId).then((taskInfo: backgroundLoader.TaskInfo) => {
  console.info(`backgroundLoaderLog getTaskInfo success, ${JSON.stringify(taskInfo)}`);
}).catch((error: BusinessError) => {
  console.error(`backgroundLoaderLog getTaskInfo failed. code is ${error.code} message is ${error.message}`);
});
``` 

## backgroundLoader.finishTask

finishTask(taskInfo: TaskInfo): void
 
后台加载完成后，应用必须通过异步回调后独立线程执行finishTask，以实现任务结束状态的系统通知。

**超时时间限制**：应用需要确保后台加载任务在30秒内执行完成。 如果应用在执行后台加载任务时出现多次超时，系统将禁用后续的后台加载任务调度。

**ArkTs-Dyn起始版本：** 26.1.0

**ArkTs-Sta起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限**：ohos.permission.KEEP_BACKGROUND_RUNNING

**系统能力**：SystemCapability.ResourceSchedule.WorkScheduler

**参数**：
| 参数名  | 类型                    | 必填   | 说明             |
| ----   | --------------------- | ---- | -------------- |
| taskInfo | [TaskInfo](#taskinfo) | 是    | 指定后台加载任务具体信息，包括任务ID和目标AbilityName。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[backgroundLoader错误码](errorcode-backgroundLoader.md)。

| 错误码ID  | 错误信息             |
| ---- | --------------------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 9710001 | Memory operation failed. |
| 9710002 | Parcel operation failed. |
| 9710003 | Background loader service operation failed. |
| 9710004 | Parameter error. |
| 9710005 | Background load failed. |

**示例**：

> **说明：**
>
> 以下示例为骨架代码，仅示意接口调用方式；完整可编译版本请参见[完整示例代码](#完整示例代码)。

ArkTS-Dyn示例：

```ts
import { UIAbility, AbilityConstant, Want } from '@kit.AbilityKit';
import { backgroundLoader } from '@kit.BackgroundTasksKit';
import { rpc } from '@kit.IPCKit';
import { BusinessError } from '@kit.BasicServicesKit';

export default class TestAppMainUIAbility extends UIAbility {
  private handleOnStart(data: rpc.MessageSequence): rpc.Parcelable {
    console.info(`background loader Task OnStart`);

    let taskInfo: backgroundLoader.TaskInfo = {
      taskId: 1,
      abilityName: 'TestAppMainUIAbility'
    };

    try {
      // 执行应用后台加载的业务逻辑
    } catch (error) {
      // 如果是应用后台处理逻辑抛出异常且是严重错误，则应用取消注册ON_START和ON_STOP回调，再取消注册后台加载任务
    }

    // 01. 通知系统后台加载任务处理完成，taskId和abilityName是注册时的值
    backgroundLoader.finishTask(taskInfo);
    return new ReplyParcelable();
  }
}
```

ArkTS-Sta示例：

```ts
'use static'
import { UIAbility, AbilityConstant, Want } from '@kit.AbilityKit';
import { backgroundLoader } from '@ohos.resourceschedule.backgroundLoader';
import { rpc } from '@kit.IPCKit';
import { BusinessError } from '@kit.BasicServicesKit';

export default class TestAppMainUIAbility extends UIAbility {
  private handleOnStart(data: rpc.MessageSequence): rpc.Parcelable {
    console.info(`background loader Task OnStart`);

    let taskInfo: backgroundLoader.TaskInfo = {
      taskId: 1,
      abilityName: 'TestAppMainUIAbility'
    };

    try {
      // 执行应用后台加载的业务逻辑
    } catch (error) {
      // 如果是应用后台处理逻辑抛出异常且是严重错误，则应用取消注册ON_START和ON_STOP回调，再取消注册后台加载任务
    }

    // 01. 通知系统后台加载任务处理完成，taskId和abilityName是注册时的值
    backgroundLoader.finishTask(taskInfo);
    return new ReplyParcelable();
  }
}
```

## TaskInfo

应用定义和指定的后台加载任务信息。

**ArkTs-Dyn起始版本：** 26.1.0

**ArkTs-Sta起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.ResourceSchedule.WorkScheduler

| 名称             | 类型                                | 只读   | 可选   | 说明               |
| --------------- | --------------------------------- | ---- | ---- | ---------------- |
| taskId          | ArkTs-Dyn: number <br> ArkTs-Sta: int        | 否    | 否    |应用指定标识任务ID。          |
| abilityName     | string                            | 否    | 否    |应用需要实现后台加载主UIAbility名称，当前每个应用仅支持自身的主UIAbility。 |


## TaskStopInfo

当系统回调应用的ON_STOP时，若应用需要处理具体的任务停止原因，则需要从参数进行反序列化获得结构TaskStopInfo。具体示例参考[finishTask](#backgroundloaderfinishtask)函数的完整实例。

**ArkTs-Dyn起始版本：** 26.1.0

**ArkTs-Sta起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.ResourceSchedule.WorkScheduler

| 名称             | 类型                                | 只读   | 可选   | 说明               |
| --------------- | --------------------------------- | ---- | ---- | ---------------- |
| taskId          | ArkTs-Dyn: number <br> ArkTs-Sta: int                             | 否    | 否    |应用指定标识任务ID。          |
| abilityName     | string                            | 否    | 否    |应用需要实现后台加载主UIAbility名称，当前每个应用仅支持自身的主UIAbility。 |
| stopCode        | [StopCode](#stopcode)                            | 否    | 否    |任务停止的错误码。          |
| stopMessage     | string                            | 否    | 否    |任务停止的错误码描述。 |

## StopCode

TaskStopInfo结构体中的错误码枚举定义。

**ArkTs-Dyn起始版本：** 26.1.0

**ArkTs-Sta起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.ResourceSchedule.WorkScheduler

| 名称                     | 值  | 说明                      |
| ---------------------- | ---- | ----------------------- |
| SUCCESS       | 0    | 任务执行成功。     |
| SYSTEM_ERROR    | 1    | 任务执行中发生系统错误。    |
| PERCEPTIBLE_ERROR  | 2    | 任务执行中发生可感知任务错误。   |
| TIMEOUT_ERROR | 3    | 任务执行超时。 |
| EXECUTE_ERROR  | 4    | 任务执行异常。  |


<a id="完整示例代码">完整示例代码</a>

ArkTS-Dyn示例：

```ts
import { UIAbility, AbilityConstant, Want } from '@kit.AbilityKit';
import { backgroundLoader } from '@kit.BackgroundTasksKit';
import { rpc } from '@kit.IPCKit';
import { BusinessError } from '@kit.BasicServicesKit';

// 定义ReplyParcelable返回类型
class ReplyParcelable implements rpc.Parcelable {
  marshalling(dataOut: rpc.MessageSequence): boolean {
    return true;
  }
  unmarshalling(dataIn: rpc.MessageSequence): boolean {
    return true;
  }
}

export default class TestAppMainUIAbility extends UIAbility {
  private loadLogic() {
    // 应用后台加载逻辑，如刷新资讯、获取消息和视频缓存
    // 处理如果失败，则抛出异常
  }

  // 01.定义后台加载的onStart回调方法
  private handleOnStart(data: rpc.MessageSequence): rpc.Parcelable {
    console.info(`background loader Task OnStart`);

    let taskInfo: backgroundLoader.TaskInfo = {
      taskId: 1,
      abilityName: 'TestAppMainUIAbility'
    };

    try {
      // 执行应用后台加载的业务逻辑
      this.loadLogic();
    } catch (error) {
      // 如果是应用后台处理逻辑抛出异常且是严重错误，则应用取消注册ON_START和ON_STOP回调，再取消注册后台加载任务
      console.error(`Load task catch error, code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
      backgroundLoader.finishTask(taskInfo);
      this.callee.off(backgroundLoader.ON_START);
      this.callee.off(backgroundLoader.ON_STOP);
      backgroundLoader.unregisterTask(taskInfo);
      return new ReplyParcelable();
    }

    // 通知系统后台加载任务处理完成，taskId和abilityName是注册时的值
    backgroundLoader.finishTask(taskInfo);
    return new ReplyParcelable();
  }

  // 02.定义后台加载的onStop回调方法
  // 系统触发onStop回调后给予应用一小段时间做停止操作，然后会管控应用进程。
  // 应用须在收到onStop回调后快速响应停止相关操作，避免继续执行耗时长的任务导致应用停止操作未完成而导致功能问题或异常。
  private handleOnStop(data: rpc.MessageSequence): rpc.Parcelable {
    let taskId: number = data.readInt();
    let abilityName: string = data.readString();
    let stopCode: number = data.readInt();
    let stopMessage: string = data.readString();

    console.info(`background loader Task OnStop, taskId ${taskId}`);
    return new ReplyParcelable();
  }

  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
    console.info('Callee onCreate is called');
    try {
      // 03.注册后台加载回调方法
      this.callee.on(backgroundLoader.ON_START, (data: rpc.MessageSequence): rpc.Parcelable => {
        return this.handleOnStart(data);
      });
      this.callee.on(backgroundLoader.ON_STOP, (data: rpc.MessageSequence): rpc.Parcelable => {
        return this.handleOnStop(data);
      });

      let taskInfo: backgroundLoader.TaskInfo = {
        taskId: 1,
        abilityName: 'TestAppMainUIAbility'
      };

      // 04.注册启动后台加载任务，系统将任务记录持久化保存，用于后续调度
      backgroundLoader.registerTask(taskInfo);
      console.info('registerTask success');
    } catch (error) {
      console.error(`backgroundLoader.registerTask catch error, code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
      // 如果是注册后台加载任务失败，则需要取消注册ON_START和ON_STOP回调
      this.callee.off(backgroundLoader.ON_START);
      this.callee.off(backgroundLoader.ON_STOP);
    }
  }
}
```

ArkTS-Sta示例：

```ts
'use static'
import { UIAbility, AbilityConstant, Want } from '@kit.AbilityKit';
import { backgroundLoader } from '@ohos.resourceschedule.backgroundLoader';
import { rpc } from '@kit.IPCKit';
import { BusinessError } from '@kit.BasicServicesKit';

// 定义ReplyParcelable返回类型
class ReplyParcelable implements rpc.Parcelable {
  marshalling(dataOut: rpc.MessageSequence): boolean {
    return true;
  }
  unmarshalling(dataIn: rpc.MessageSequence): boolean {
    return true;
  }
}

export default class TestAppMainUIAbility extends UIAbility {
  private loadLogic() {
    // 应用后台加载逻辑，如刷新资讯、获取消息和视频缓存
    // 处理如果失败，则抛出异常
  }

  // 01.定义后台加载的onStart回调方法
  private handleOnStart(data: rpc.MessageSequence): rpc.Parcelable {
    console.info(`background loader Task OnStart`);

    let taskInfo: backgroundLoader.TaskInfo = {
      taskId: 1,
      abilityName: 'TestAppMainUIAbility'
    };

    try {
      // 执行应用后台加载的业务逻辑
      this.loadLogic();
    } catch (error) {
      // 如果是应用后台处理逻辑抛出异常且是严重错误，则应用取消注册ON_START和ON_STOP回调，再取消注册后台加载任务
      console.error(`Load task catch error, code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
      backgroundLoader.finishTask(taskInfo);
      this.callee.off(backgroundLoader.ON_START);
      this.callee.off(backgroundLoader.ON_STOP);
      backgroundLoader.unregisterTask(taskInfo);
      return new ReplyParcelable();
    }

    // 通知系统后台加载任务处理完成，taskId和abilityName是注册时的值
    backgroundLoader.finishTask(taskInfo);
    return new ReplyParcelable();
  }

  // 02.定义后台加载的onStop回调方法
  // 系统触发onStop回调后给予应用一小段时间做停止操作，然后会管控应用进程。
  // 应用须在收到onStop回调后快速响应停止相关操作，避免继续执行耗时长的任务导致应用停止操作未完成而导致功能问题或异常。
  private handleOnStop(data: rpc.MessageSequence): rpc.Parcelable {
    let taskId: number = data.readInt();
    let abilityName: string = data.readString();
    let stopCode: number = data.readInt();
    let stopMessage: string = data.readString();

    console.info(`background loader Task OnStop, taskId ${taskId}`);
    return new ReplyParcelable();
  }

  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
    console.info('Callee onCreate is called');
    try {
      // 03.注册后台加载回调方法
      this.callee.on(backgroundLoader.ON_START, (data: rpc.MessageSequence): rpc.Parcelable => {
        return this.handleOnStart(data);
      });
      this.callee.on(backgroundLoader.ON_STOP, (data: rpc.MessageSequence): rpc.Parcelable => {
        return this.handleOnStop(data);
      });

      let taskInfo: backgroundLoader.TaskInfo = {
        taskId: 1,
        abilityName: 'TestAppMainUIAbility'
      };

      // 04.注册启动后台加载任务，系统将任务记录持久化保存，用于后续调度
      backgroundLoader.registerTask(taskInfo);
      console.info('registerTask success');
    } catch (error) {
      console.error(`backgroundLoader.registerTask catch error, code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
      // 如果是注册后台加载任务失败，则需要取消注册ON_START和ON_STOP回调
      this.callee.off(backgroundLoader.ON_START);
      this.callee.off(backgroundLoader.ON_STOP);
    }
  }
}
```
