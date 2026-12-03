# @ohos.app.ability.InsightIntentExecutor (意图执行基类)

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @linjunjie6-->
<!--Designer: @li-weifeng2024-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->

本模块提供意图执行基类，开发者通过本模块对接端侧[意图框架](../../application-models/insight-intent-overview.md)，[通过配置文件开发意图](../../application-models/insight-intent-config-development.md)实现意图的业务逻辑。

除了可以通过配置文件开发意图，还可以通过装饰器开发意图。对于API version 20及以后的版本，推荐使用[通过装饰器开发意图](../../application-models/insight-intent-decorator-development.md)。

> **说明：**
>
> - 本模块同时支持ArkTS-Dyn、ArkTS-Sta。
>
> - 本模块首批接口从API version 11开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
>
> - 本模块接口仅可在Stage模型下使用。

## 导入模块

```ts
import { InsightIntentExecutor } from '@kit.AbilityKit';
```

## InsightIntentExecutor

表示意图执行基类。

### 属性

**原子化服务API（仅ArkTS-Dyn）**：从API version 11开始，该接口支持在原子化服务中使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS-Dyn起始版本：** 11

**ArkTS-Sta起始版本：** 23

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | -------- | -------- | -------- |
| context | [InsightIntentContext](./js-apis-app-ability-insightIntentContext.md) | 否 | 否 | 意图执行上下文。 |

### onExecuteInUIAbilityForegroundMode

onExecuteInUIAbilityForegroundMode(name: string, param: Record\<string, Object>, pageLoader: window.WindowStage): insightIntent.ExecuteResult | Promise\<insightIntent.ExecuteResult>

当意图执行依赖[UIAbility](./js-apis-app-ability-uiAbility.md)组件前台启动时，会在UIAbility组件生命周期执行中触发本意图执行接口。支持同步返回和使用Promise异步返回。

- 若UIAbility组件冷启动，意图执行时UIAbility组件生命周期触发顺序：[onCreate](./js-apis-app-ability-uiAbility.md#oncreate)、[onWindowStageCreate](./js-apis-app-ability-uiAbility.md#onwindowstagecreate)、onExecuteInUIAbilityForegroundMode、[onForeground](./js-apis-app-ability-uiAbility.md#onforeground)。
- 若UIAbility组件热启动，且启动时UIAbility组件处于后台，意图执行时UIAbility组件生命周期触发顺序：[onNewWant](./js-apis-app-ability-uiAbility.md#onnewwant)、onExecuteInUIAbilityForegroundMode、[onForeground](./js-apis-app-ability-uiAbility.md#onforeground)。
- 若UIAbility组件热启动，且启动时UIAbility组件处于前台，意图执行时UIAbility组件生命周期触发顺序：onExecuteInUIAbilityForegroundMode。

**原子化服务API（仅ArkTS-Dyn）**：从API version 11开始，该接口支持在原子化服务中使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.AbilityCore

**ArkTS模式：** 此接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 11

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| name | string | 是 | 意图名称。 |
| param | Record\<string, Object> | 是 | 意图参数，表示本次意图执行由系统入口传递给应用的数据。 |
| pageLoader | [window.WindowStage](../apis-arkui/arkts-apis-window-WindowStage.md) | 是 | 表示windowStage实例对象，和[onWindowStageCreate](./js-apis-app-ability-uiAbility.md#onwindowstagecreate)接口的windowStage实例是同一个，通过调用其loadContent方法加载意图执行的页面，参数为页面路径字符串。 |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| [insightIntent.ExecuteResult](./js-apis-app-ability-insightIntent.md#executeresult) \| Promise\<[insightIntent.ExecuteResult](./js-apis-app-ability-insightIntent.md#executeresult)> | 返回意图执行结果或返回带有意图执行结果的Promise对象，表示本次意图执行返回给系统入口的数据。 |

**示例：**

同步返回意图执行结果的示例如下：
  ```ts
  import { InsightIntentExecutor, insightIntent } from '@kit.AbilityKit';
  import { window } from '@kit.ArkUI';
  import { hilog } from '@kit.PerformanceAnalysisKit';

  export default class IntentExecutorImpl extends InsightIntentExecutor {
    onExecuteInUIAbilityForegroundMode(name: string, param: Record<string, Object>,
      pageLoader: window.WindowStage): insightIntent.ExecuteResult {
      let result: insightIntent.ExecuteResult;
      if (name !== 'SupportedInsightIntentName') {
        hilog.warn(0x0000, 'testTag', 'Unsupported insight intent %{public}s', name);
        result = {
          // 由开发者定义
          code: 404,
          result: {
            message: 'Unsupported insight intent.',
          }
        };
        return result;
      }

      // 若开发者需要加载意图内容，pages/IntentPage即为意图页面
      pageLoader.loadContent('pages/IntentPage', (err, data) => {
        if (err.code) {
          hilog.error(0x0000, 'testTag', `Failed to load the content. Code: ${err.code}, message: ${err.message}`);
        } else {
          hilog.info(0x0000, 'testTag', '%{public}s', 'Succeeded in loading the content');
        }
      });

      result = {
        code: 0,
        result: {
          message: 'Execute insight intent succeed.',
        }
      };
      return result;
    }
  }
  ```

使用Promise异步返回意图执行结果的示例如下：
  ```ts
  import { InsightIntentExecutor, insightIntent } from '@kit.AbilityKit';
  import { window } from '@kit.ArkUI';
  import { hilog } from '@kit.PerformanceAnalysisKit';

  async function executeInsightIntent(param: Record<string, Object>): Promise<insightIntent.ExecuteResult> {
    return new Promise((resolve, reject) => {
      let result: insightIntent.ExecuteResult = {
        code: 0,
        result: {
          message: 'Execute insight intent succeed.',
        }
      };
      resolve(result);
    })
  }

  export default class IntentExecutorImpl extends InsightIntentExecutor {
    // 实现异步接口需要使用async/await语法糖，通过async声明该接口是一个异步函数
    async onExecuteInUIAbilityForegroundMode(name: string, param: Record<string, Object>,
      pageLoader: window.WindowStage): Promise<insightIntent.ExecuteResult> {
      let result: insightIntent.ExecuteResult;
      if (name !== 'SupportedInsightIntentName') {
        hilog.warn(0x0000, 'testTag', 'Unsupported insight intent %{public}s', name);
        result = {
          // 由开发者定义
          code: 404,
          result: {
            message: 'Unsupported insight intent.',
          }
        };
        return result;
      }

      result = await executeInsightIntent(param);
      return result;
    }
  }
  ```

### onExecuteInUIAbilityForegroundMode

onExecuteInUIAbilityForegroundMode(name: string, param: Record\<string, Object>, pageLoader: window.WindowStage, executionContext: InsightIntentExecutionContext): insightIntent.ExecuteResult | Promise\<insightIntent.ExecuteResult>

当意图执行依赖[UIAbility](./js-apis-app-ability-uiAbility.md)组件前台启动时，系统会在UIAbility生命周期执行过程中触发本接口，并传入按次隔离的执行上下文。本接口支持同步返回以及通过Promise异步返回。建议实现方在方法内部通过该上下文注册取消监听器（可利用闭包捕获当前执行的业务上下文）。

仅当意图声明了可取消能力（即配置文件意图中的cancellable字段，或装饰器意图[EntryIntentDecoratorInfo](./js-apis-app-ability-InsightIntentDecorator.md#entryintentdecoratorinfo)/[FunctionIntentDecoratorInfo](./js-apis-app-ability-InsightIntentDecorator.md#functionintentdecoratorinfo)中的cancellable字段为true）时，系统才会在实现方进程重建并注入executionContext，从而将意图纳入取消链路；此时，该上下文中的cancellationSignal将实时反映当前执行的取消状态。

**原子化服务API（仅ArkTS-Dyn）**：从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.AbilityCore

**ArkTS模式：** 此接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| name | string | 是 | 意图名称。 |
| param | Record\<string, Object> | 是 | 意图参数，表示本次意图执行由系统入口传递给应用的数据。 |
| pageLoader | [window.WindowStage](../apis-arkui/arkts-apis-window-WindowStage.md) | 是 | 表示windowStage实例对象，和[onWindowStageCreate](./js-apis-app-ability-uiAbility.md#onwindowstagecreate)接口的windowStage实例是同一个，可用于加载意图执行的页面。 |
| executionContext | [InsightIntentExecutionContext](#insightintentexecutioncontext) | 是 | 系统在实现方进程重建的按次执行上下文，仅当意图声明了可取消能力时注入。通过[setOnCancelListener](#setoncancellistener)注册取消监听器，接收取消通知（调用方/用户/超时/系统）；在同步循环中轮询[isCancelled](#iscancelled)。 |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| [insightIntent.ExecuteResult](./js-apis-app-ability-insightIntent.md#executeresult) \| Promise\<[insightIntent.ExecuteResult](./js-apis-app-ability-insightIntent.md#executeresult)> | 返回意图执行结果或返回带有意图执行结果的Promise对象，表示本次意图执行返回给系统入口的数据。 |

### onExecuteInUIAbilityForegroundMode<sup>23+</sup>

onExecuteInUIAbilityForegroundMode(name: string, param: Record\<string, RecordData>, pageLoader: window.WindowStage): insightIntent.ExecuteResult | Promise\<insightIntent.ExecuteResult>

当意图调用的目的是将UIAbility显示在前台时，触发该回调。支持同步返回和使用Promise异步返回。

- 若UIAbility冷启动，意图调用时UIAbility生命周期触发顺序：onCreate、onWindowStageCreate、onExecuteInUIAbilityForegroundMode、onForeground。
- 若UIAbility热启动，且启动时UIAbility处于后台，意图调用时UIAbility生命周期触发顺序：onNewWant、onExecuteInUIAbilityForegroundMode、onForeground。
- 若UIAbility热启动，且启动时UIAbility处于前台，意图调用时UIAbility生命周期触发顺序：onExecuteInUIAbilityForegroundMode。

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.AbilityCore

**ArkTS模式：** 此接口仅适用于ArkTS-Sta。

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名     | 类型                                                         | 必填 | 说明           |
| ---------- | ------------------------------------------------------------ | ---- | -------------- |
| name       | string                                                       | 是   | 意图调用名称。 |
| param      | Record\<string, RecordData>                                  | 是   | 意图调用参数。 |
| pageLoader | [window.WindowStage](../apis-arkui/arkts-apis-window-WindowStage.md) | 是   | 页面加载器。   |

**返回值：**

| 类型                                                         | 说明                                |
| ------------------------------------------------------------ | ----------------------------------- |
| [insightIntent.ExecuteResult](js-apis-app-ability-insightIntent.md#executeresult) | 意图调用执行结果。                  |
| Promise\<[insightIntent.ExecuteResult](js-apis-app-ability-insightIntent.md#executeresult)> | Promise对象，返回意图调用执行结果。 |

**示例：**

ArkTS-Sta示例：

直接返回意图调用的结果，示例如下：

  ```ts
  'use static'
  import { InsightIntentExecutor, insightIntent } from '@kit.AbilityKit';
  import { window } from '@kit.ArkUI';
  import { hilog } from '@kit.PerformanceAnalysisKit';
  import { RecordData } from '@kit.BasicServicesKit';
  
  export default class IntentExecutorImpl extends InsightIntentExecutor {
    onExecuteInUIAbilityForegroundMode(name: string, param: Record<string, RecordData>,
      pageLoader: window.WindowStage): insightIntent.ExecuteResult {
      let result: insightIntent.ExecuteResult;
      if (name !== 'SupportedInsightIntentName') {
        hilog.warn(0x0000, 'testTag', 'Unsupported insight intent %{public}s', name);
        result = {
          // 由开发人员决定
          code: 404,
          result: {
            'message': 'Unsupported insight intent.',
          } as Record<string, RecordData>
        };
        return result;
      }
  
      // 若开发者需加载内容
      pageLoader.loadContent('pages/Index', (err, data) => {
        if (err?.code) {
          hilog.error(0x0000, 'testTag', 'Failed to load the content. Cause: %{public}s', JSON.stringify(err));
        } else {
          hilog.info(0x0000, 'testTag', '%{public}s', 'Succeeded in loading the content');
        }
      });
  
      result = {
        code: 0,
        result: {
          'message': 'Execute insight intent succeed.',
        } as Record<string, RecordData>
      };
      return result;
    }
  }
  ```

ArkTS-Sta示例：

使用Promise异步返回意图调用的结果，示例如下：

  ```ts
  'use static'
  import { InsightIntentExecutor, insightIntent } from '@kit.AbilityKit';
  import { window } from '@kit.ArkUI';
  import { hilog } from '@kit.PerformanceAnalysisKit';
  import { RecordData } from '@kit.BasicServicesKit';
  
  async function executeInsightIntent(param: Record<string, RecordData>): Promise<insightIntent.ExecuteResult> {
    return new Promise<insightIntent.ExecuteResult>((resolve, reject) => { // 添加泛型类型
      let result: insightIntent.ExecuteResult = {
        code: 0,
        result: {
          'message': 'Execute insight intent succeed.',
        } as Record<string, RecordData>
      };
      resolve(result);
    });
  }
  
  export default class IntentExecutorImpl extends InsightIntentExecutor {
    async onExecuteInUIAbilityForegroundMode(
      name: string,
      param: Record<string, RecordData>,
      pageLoader: window.WindowStage
    ): Promise<insightIntent.ExecuteResult> {
      let result: insightIntent.ExecuteResult;
  
      if (name !== 'SupportedInsightIntentName') {
        hilog.warn(0x0000, 'testTag', 'Unsupported insight intent %{public}s', name);
        result = {
          code: 404,
          result: {
            'message': 'Unsupported insight intent.',
          } as Record<string, RecordData>
        };
        return result;
      }
  
      result = await executeInsightIntent(param);
      return result;
    }
  }
  ```

### onExecuteInUIAbilityForegroundMode<sup>26+</sup>

onExecuteInUIAbilityForegroundMode(name: string, param: Record\<string, RecordData>, pageLoader: window.WindowStage, executionContext: InsightIntentExecutionContext): insightIntent.ExecuteResult | Promise\<insightIntent.ExecuteResult>

当意图执行依赖[UIAbility](./js-apis-app-ability-uiAbility.md)组件前台启动时，系统会在UIAbility生命周期执行过程中触发本接口，并传入按次隔离的执行上下文。本接口支持同步返回以及通过Promise异步返回。建议实现方在方法内部通过该上下文注册取消监听器（可利用闭包捕获当前执行的业务上下文）。

仅当意图声明了可取消能力（即配置文件意图中的cancellable字段，或装饰器意图[EntryIntentDecoratorInfo](./js-apis-app-ability-InsightIntentDecorator.md#entryintentdecoratorinfo)/[FunctionIntentDecoratorInfo](./js-apis-app-ability-InsightIntentDecorator.md#functionintentdecoratorinfo)中的cancellable字段为true）时，系统才会在实现方进程重建并注入executionContext，从而将意图纳入取消链路；此时，该上下文中的cancellationSignal将实时反映当前执行的取消状态。

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.AbilityCore

**ArkTS模式：** 此接口仅适用于ArkTS-Sta。

**ArkTS-Sta起始版本：** 26.1.0

**参数：**

| 参数名     | 类型                                                         | 必填 | 说明                                                         |
| ---------- | ------------------------------------------------------------ | ---- | ------------------------------------------------------------ |
| name       | string                                                       | 是   | 意图调用名称。                                               |
| param      | Record\<string, RecordData>                                  | 是   | 意图调用参数。                                               |
| pageLoader | [window.WindowStage](../apis-arkui/arkts-apis-window-WindowStage.md) | 是   | 页面加载器。                                                 |
| executionContext | [InsightIntentExecutionContext](#insightintentexecutioncontext) | 是   | 系统在实现方进程重建的按次执行上下文，仅当意图声明了可取消能力时注入。通过[setOnCancelListener](#setoncancellistener)注册取消监听器，接收取消通知（调用方/用户/超时/系统）；在同步循环中轮询[isCancelled](#iscancelled)。 |

**返回值：**

| 类型                                                         | 说明                                |
| ------------------------------------------------------------ | ----------------------------------- |
| [insightIntent.ExecuteResult](js-apis-app-ability-insightIntent.md#executeresult) | 意图调用执行结果。                  |
| Promise\<[insightIntent.ExecuteResult](js-apis-app-ability-insightIntent.md#executeresult)> | Promise对象，返回意图调用执行结果。 |

### onExecuteInUIAbilityBackgroundMode

onExecuteInUIAbilityBackgroundMode(name: string, param: Record\<string, Object>): insightIntent.ExecuteResult | Promise\<insightIntent.ExecuteResult>

当意图执行依赖[UIAbility](./js-apis-app-ability-uiAbility.md)组件后台启动时，会在UIAbility组件生命周期执行中触发本意图执行接口。支持同步返回和使用Promise异步返回。

- 若UIAbility组件冷启动，意图执行时UIAbility组件生命周期触发顺序：[onCreate](./js-apis-app-ability-uiAbility.md#oncreate)、onExecuteInUIAbilityBackgroundMode、[onBackground](./js-apis-app-ability-uiAbility.md#onbackground)。
- 若UIAbility组件热启动，意图执行时UIAbility组件生命周期触发顺序：onExecuteInUIAbilityBackgroundMode。

**原子化服务API（仅ArkTS-Dyn）**：从API version 11开始，该接口支持在原子化服务中使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.AbilityCore

**ArkTS模式：** 此接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 11

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| name | string | 是 | 意图名称。 |
| param | Record\<string, Object> | 是 | 意图参数，表示本次意图执行由系统入口传递给应用的数据。 |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| [insightIntent.ExecuteResult](js-apis-app-ability-insightIntent.md#executeresult) \| Promise\<[insightIntent.ExecuteResult](js-apis-app-ability-insightIntent.md#executeresult)> | 返回意图执行结果或返回带有意图执行结果的Promise对象，表示本次意图执行返回给系统入口的数据。 |

**示例：**

同步返回意图执行结果的示例如下：
  ```ts
  import { InsightIntentExecutor, insightIntent } from '@kit.AbilityKit';

  export default class IntentExecutorImpl extends InsightIntentExecutor {
    onExecuteInUIAbilityBackgroundMode(name: string, param: Record<string, Object>): insightIntent.ExecuteResult {
      let result: insightIntent.ExecuteResult = {
        code: 0,
        result: {
          message: 'Execute insight intent succeed.',
        }
      };
      return result;
    }
  }
  ```

使用Promise异步返回意图执行结果的示例如下：
  ```ts
  import { InsightIntentExecutor, insightIntent } from '@kit.AbilityKit';
  import { hilog } from '@kit.PerformanceAnalysisKit';

  async function executeInsightIntent(param: Record<string, Object>): Promise<insightIntent.ExecuteResult> {
    return new Promise((resolve, reject) => {
      let result: insightIntent.ExecuteResult = {
        code: 0,
        result: {
          message: 'Execute insight intent succeed.',
        }
      };
      resolve(result);
    })
  }

  export default class IntentExecutorImpl extends InsightIntentExecutor {
    // 实现异步接口需要使用async/await语法糖，通过async声明该接口是一个异步函数
    async onExecuteInUIAbilityBackgroundMode(name: string,
      param: Record<string, Object>): Promise<insightIntent.ExecuteResult> {
      let result: insightIntent.ExecuteResult;
      if (name !== 'SupportedInsightIntentName') {
        hilog.warn(0x0000, 'testTag', 'Unsupported insight intent %{public}s', name);
        result = {
          code: 404,
          result: {
            message: 'Unsupported insight intent.',
          }
        };
        return result;
      }
      result = await executeInsightIntent(param);
      return result;
    }
  }
  ```

### onExecuteInUIAbilityBackgroundMode

onExecuteInUIAbilityBackgroundMode(name: string, param: Record\<string, Object>, executionContext: InsightIntentExecutionContext): insightIntent.ExecuteResult | Promise\<insightIntent.ExecuteResult>

当意图执行依赖[UIAbility](./js-apis-app-ability-uiAbility.md)组件后台启动时，系统会在该组件生命周期执行中触发本接口，并接入按次隔离的执行上下文。支持同步返回或使用Promise异步返回。建议实现方在方法内部通过该上下文注册取消监听器（利用闭包捕获本次执行的业务上下文）；若清理操作需要异步完成，可在监听器内部启动清理任务并回传结果。

仅当意图声明了可取消能力（即配置文件意图中的cancellable字段，或装饰器意图[EntryIntentDecoratorInfo](./js-apis-app-ability-InsightIntentDecorator.md#entryintentdecoratorinfo)/[FunctionIntentDecoratorInfo](./js-apis-app-ability-InsightIntentDecorator.md#functionintentdecoratorinfo)中的cancellable字段为true）时，系统才会在实现方进程重建并注入executionContext，从而将意图纳入取消链路；此时，该上下文中的cancellationSignal将实时反映当前执行的取消状态。

**原子化服务API（仅ArkTS-Dyn）**：从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS模式：** 此接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| name | string | 是 | 意图名称。 |
| param | Record\<string, Object> | 是 | 意图参数，表示本次意图执行由系统入口传递给应用的数据。 |
| executionContext | [InsightIntentExecutionContext](#insightintentexecutioncontext) | 是 | 系统在实现方进程重建的按次执行上下文，仅当意图声明了可取消能力时注入。通过[setOnCancelListener](#setoncancellistener)注册取消监听器，接收取消通知（调用方/用户/超时/系统）；在同步循环中轮询[isCancelled](#iscancelled)。 |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| [insightIntent.ExecuteResult](./js-apis-app-ability-insightIntent.md#executeresult) \| Promise\<[insightIntent.ExecuteResult](./js-apis-app-ability-insightIntent.md#executeresult)> | 返回意图执行结果或返回带有意图执行结果的Promise对象，表示本次意图执行返回给系统入口的数据。 |

### onExecuteInUIAbilityBackgroundMode<sup>23+</sup>

onExecuteInUIAbilityBackgroundMode(name: string, param: Record\<string, RecordData>): insightIntent.ExecuteResult | Promise\<insightIntent.ExecuteResult>

当意图调用的目的是将UIAbility从后台拉起时，触发该回调。支持同步返回和使用Promise异步返回。

- 若UIAbility冷启动，意图调用时UIAbility生命周期触发顺序：onCreate、onExecuteInUIAbilityBackgroundMode、onBackground。
- 若UIAbility热启动，意图调用时UIAbility生命周期触发顺序：onExecuteInUIAbilityBackgroundMode。

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.AbilityCore

**ArkTS模式：** 此接口仅适用于ArkTS-Sta。

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型                        | 必填 | 说明           |
| ------ | --------------------------- | ---- | -------------- |
| name   | string                      | 是   | 意图调用名称。 |
| param  | Record\<string, RecordData> | 是   | 意图调用参数。 |

**返回值：**

| 类型                                                         | 说明                                |
| ------------------------------------------------------------ | ----------------------------------- |
| [insightIntent.ExecuteResult](js-apis-app-ability-insightIntent.md#executeresult) | 意图调用执行结果。                  |
| Promise\<[insightIntent.ExecuteResult](js-apis-app-ability-insightIntent.md#executeresult)> | Promise对象，返回意图调用执行结果。 |

**示例：**

ArkTS-Sta示例：

直接返回意图调用的结果，示例如下：

  ```ts
  'use static'
  import { InsightIntentExecutor, insightIntent } from '@kit.AbilityKit';
  import { RecordData } from '@kit.BasicServicesKit';
  
  export default class IntentExecutorImpl extends InsightIntentExecutor {
    onExecuteInUIAbilityBackgroundMode(name: string, param: Record<string, RecordData>): insightIntent.ExecuteResult {
      let result: insightIntent.ExecuteResult = {
        code: 0,
        result: {
          'message': 'Execute insight intent succeed.',
        } as Record<string, RecordData>
      };
      return result;
    }
  }
  ```

ArkTS-Sta示例：

使用Promise异步返回意图调用的结果，示例如下：

  ```ts
  'use static'
  import { InsightIntentExecutor, insightIntent } from '@kit.AbilityKit';
  import { RecordData } from '@kit.BasicServicesKit';
  
  async function executeInsightIntent(param: Record<string, RecordData>): Promise<insightIntent.ExecuteResult> {
    return new Promise<insightIntent.ExecuteResult>((resolve, reject) => {
      let result: insightIntent.ExecuteResult = {
        code: 0,
        result: {
          'message': 'Execute insight intent succeed.',
        } as Record<string, RecordData>
      };
      resolve(result);
    })
  }
  
  export default class IntentExecutorImpl extends InsightIntentExecutor {
    async onExecuteInUIAbilityBackgroundMode(name: string,
      param: Record<string, RecordData>): Promise<insightIntent.ExecuteResult> {
      let result: insightIntent.ExecuteResult = await executeInsightIntent(param);
      return result;
    }
  }
  ```

### onExecuteInUIAbilityBackgroundMode<sup>26+</sup>

onExecuteInUIAbilityBackgroundMode(name: string, param: Record\<string, RecordData>, executionContext: InsightIntentExecutionContext): insightIntent.ExecuteResult | Promise\<insightIntent.ExecuteResult>

当意图执行依赖[UIAbility](./js-apis-app-ability-uiAbility.md)组件后台启动时，系统会在该组件生命周期执行中触发本接口，并接入按次隔离的执行上下文。支持同步返回或使用Promise异步返回。建议实现方在方法内部通过该上下文注册取消监听器（利用闭包捕获本次执行的业务上下文）；若清理操作需要异步完成，可在监听器内部启动清理任务并回传结果。

仅当意图声明了可取消能力（即配置文件意图中的cancellable字段，或装饰器意图[EntryIntentDecoratorInfo](./js-apis-app-ability-InsightIntentDecorator.md#entryintentdecoratorinfo)/[FunctionIntentDecoratorInfo](./js-apis-app-ability-InsightIntentDecorator.md#functionintentdecoratorinfo)中的cancellable字段为true）时，系统才会在实现方进程重建并注入executionContext，从而将意图纳入取消链路；此时，该上下文中的cancellationSignal将实时反映当前执行的取消状态。

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS模式：** 此接口仅适用于ArkTS-Sta。

**ArkTS-Sta起始版本：** 26.1.0

**参数：**

| 参数名     | 类型                                                         | 必填 | 说明                                                         |
| ---------- | ------------------------------------------------------------ | ---- | ------------------------------------------------------------ |
| name       | string                                                       | 是   | 意图调用名称。                                               |
| param      | Record\<string, RecordData>                                  | 是   | 意图调用参数。                                               |
| executionContext | [InsightIntentExecutionContext](#insightintentexecutioncontext) | 是   | 系统在实现方进程重建的按次执行上下文，仅当意图声明了可取消能力时注入。通过[setOnCancelListener](#setoncancellistener)注册取消监听器，接收取消通知（调用方/用户/超时/系统）；在同步循环中轮询[isCancelled](#iscancelled)。 |

**返回值：**

| 类型                                                         | 说明                                |
| ------------------------------------------------------------ | ----------------------------------- |
| [insightIntent.ExecuteResult](js-apis-app-ability-insightIntent.md#executeresult) | 意图调用执行结果。                  |
| Promise\<[insightIntent.ExecuteResult](js-apis-app-ability-insightIntent.md#executeresult)> | Promise对象，返回意图调用执行结果。 |

### onExecuteInUIExtensionAbility

onExecuteInUIExtensionAbility(name: string, param: Record\<string, Object>, pageLoader: UIExtensionContentSession): insightIntent.ExecuteResult | Promise\<insightIntent.ExecuteResult>

当意图执行依赖[UIExtensionAbility](./js-apis-app-ability-uiExtensionAbility.md)启动时，会在UIExtensionAbility组件生命周期执行中触发本意图执行接口。支持同步返回和使用Promise异步返回。

- 意图执行时UIExtensionAbility生命周期触发顺序：[onCreate](./js-apis-app-ability-uiExtensionAbility.md#oncreate)、[onSessionCreate](./js-apis-app-ability-uiExtensionAbility.md#onsessioncreate)、onExecuteInUIExtensionAbility、[onForeground](./js-apis-app-ability-uiExtensionAbility.md#onforeground)。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS模式：** 此接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 11

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| name | string | 是 | 意图名称。 |
| param | Record\<string, Object> | 是 | 意图参数，表示本次意图执行由系统入口传递给应用的数据。 |
| pageLoader | [UIExtensionContentSession](js-apis-app-ability-uiExtensionContentSession.md) | 是 | 表示UIExtensionContentSession实例对象，和[onSessionCreate](./js-apis-app-ability-uiExtensionAbility.md#onsessioncreate)接口的UIExtensionContentSession实例是同一个，可用于加载意图执行的页面。 |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| [insightIntent.ExecuteResult](js-apis-app-ability-insightIntent.md#executeresult) \| Promise\<[insightIntent.ExecuteResult](js-apis-app-ability-insightIntent.md#executeresult)> | 返回意图执行结果或返回带有意图执行结果的Promise对象，表示本次意图执行返回给系统入口的数据。 |

**示例：**

同步返回意图执行结果的示例如下：
  ```ts
  import { InsightIntentExecutor, insightIntent, UIExtensionContentSession } from '@kit.AbilityKit';
  import { hilog } from '@kit.PerformanceAnalysisKit';

  export default class IntentExecutorImpl extends InsightIntentExecutor {
    onExecuteInUIExtensionAbility(name: string, param: Record<string, Object>,
      pageLoader: UIExtensionContentSession): insightIntent.ExecuteResult {
      let result: insightIntent.ExecuteResult;
      if (name !== 'SupportedInsightIntentName') {
        hilog.warn(0x0000, 'testTag', 'Unsupported insight intent %{public}s', name);
        result = {
          // 由开发者定义
          code: 404,
          result: {
            message: 'Unsupported insight intent.',
          }
        };
        return result;
      }

      // 若开发者需要加载意图内容，pages/Index即为意图页面
      pageLoader.loadContent('pages/Index');

      result = {
        code: 0,
        result: {
          message: 'Execute insight intent succeed.',
        }
      };
      return result;
    }
  }
  ```

使用Promise异步返回意图执行结果的示例如下：
  ```ts
  import { InsightIntentExecutor, insightIntent, UIExtensionContentSession } from '@kit.AbilityKit';
  import { hilog } from '@kit.PerformanceAnalysisKit';

  async function executeInsightIntent(param: Record<string, Object>): Promise<insightIntent.ExecuteResult> {
    return new Promise((resolve, reject) => {
      let result: insightIntent.ExecuteResult = {
        code: 0,
        result: {
          message: 'Execute insight intent succeed.',
        }
      };
      resolve(result);
    })
  }

  export default class IntentExecutorImpl extends InsightIntentExecutor {
    // 实现异步接口需要使用async/await语法糖，通过async声明该接口是一个异步函数
    async onExecuteInUIExtensionAbility(name: string, param: Record<string, Object>,
      pageLoader: UIExtensionContentSession): Promise<insightIntent.ExecuteResult> {
      let result: insightIntent.ExecuteResult;
      if (name !== 'SupportedInsightIntentName') {
        hilog.warn(0x0000, 'testTag', 'Unsupported insight intent %{public}s', name);
        result = {
          // 由开发者定义
          code: 404,
          result: {
            message: 'Unsupported insight intent.',
          }
        };
        return result;
      }

      result = await executeInsightIntent(param);
      return result;
    }
  }
  ```

### onExecuteInUIExtensionAbility<sup>23</sup>

onExecuteInUIExtensionAbility(name: string, param: Record\<string, RecordData>, pageLoader: UIExtensionContentSession): insightIntent.ExecuteResult | Promise\<insightIntent.ExecuteResult\>

当意图调用是拉起UIExtensionAbility时，触发该回调。支持同步返回和使用Promise异步返回。

意图调用时UIExtensionAbility生命周期触发顺序：onCreate、onSessionCreate、onExecuteInUIExtensionAbility、onForeground。

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS模式：** 此接口仅适用于ArkTS-Sta。

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名     | 类型                                                         | 必填 | 说明           |
| ---------- | ------------------------------------------------------------ | ---- | -------------- |
| name       | string                                                       | 是   | 意图调用名称。 |
| param      | Record\<string, RecordData>                                  | 是   | 意图调用参数。 |
| pageLoader | [UIExtensionContentSession](js-apis-app-ability-uiExtensionContentSession.md) | 是   | 页面加载器。   |

**返回值：**

| 类型                                                         | 说明                                |
| ------------------------------------------------------------ | ----------------------------------- |
| [insightIntent.ExecuteResult](js-apis-app-ability-insightIntent.md#executeresult) | 意图调用执行结果。                  |
| Promise\<[insightIntent.ExecuteResult](js-apis-app-ability-insightIntent.md#executeresult)> | Promise对象，返回意图调用执行结果。 |

**示例：**

ArkTS-Sta示例：

直接返回意图调用的结果，示例如下：

  ```ts
  'use static'
  import { InsightIntentExecutor, insightIntent, UIExtensionContentSession } from '@kit.AbilityKit';
  import { hilog } from '@kit.PerformanceAnalysisKit';
  import { RecordData } from '@kit.BasicServicesKit';
  
  export default class IntentExecutorImpl extends InsightIntentExecutor {
    onExecuteInUIExtensionAbility(name: string, param: Record<string, RecordData>,
      pageLoader: UIExtensionContentSession): insightIntent.ExecuteResult {
      let result: insightIntent.ExecuteResult;
      if (name !== 'SupportedInsightIntentName') {
        hilog.warn(0x0000, 'testTag', 'Unsupported insight intent %{public}s', name);
        result = {
          // 由开发人员决定
          code: 404,
          result: {
            'message': 'Unsupported insight intent.',
          } as Record<string, RecordData>
        };
        return result;
      }
  
      // 若开发者需加载内容
      pageLoader.loadContent('pages/Index');
  
      result = {
        code: 0,
        result: {
          'message': 'Execute insight intent succeed.',
        } as Record<string, RecordData>
      };
      return result;
    }
  }
  ```

ArkTS-Sta示例：

使用Promise异步返回意图调用的结果，示例如下：

  ```ts
  'use static'
  import { InsightIntentExecutor, insightIntent, UIExtensionContentSession } from '@kit.AbilityKit';
  import { hilog } from '@kit.PerformanceAnalysisKit';
  import { RecordData } from '@kit.BasicServicesKit';
  
  async function executeInsightIntent(param: Record<string, RecordData>): Promise<insightIntent.ExecuteResult> {
    return new Promise<insightIntent.ExecuteResult>((resolve, reject) => {
      let result: insightIntent.ExecuteResult = {
        code: 0,
        result: {
          'message': 'Execute insight intent succeed.',
        } as Record<string, RecordData>
      };
      resolve(result);
    })
  }
  
  export default class IntentExecutorImpl extends InsightIntentExecutor {
    async onExecuteInUIExtensionAbility(name: string, param: Record<string, RecordData>,
      pageLoader: UIExtensionContentSession): Promise<insightIntent.ExecuteResult> {
      let result: insightIntent.ExecuteResult;
      if (name !== 'SupportedInsightIntentName') {
        hilog.warn(0x0000, 'testTag', 'Unsupported insight intent %{public}s', name);
        result = {
          // 由开发人员决定
          code: 404,
          result: {
            'message': 'Unsupported insight intent.',
          } as Record<string, RecordData>
        };
        return result;
      }

      result = await executeInsightIntent(param);
      return result;
    }
  }
  ```

### onExecuteInServiceExtensionAbility

onExecuteInServiceExtensionAbility(name: string, param: Record\<string, Object>): insightIntent.ExecuteResult | Promise\<insightIntent.ExecuteResult>

当意图执行依赖ServiceExtensionAbility组件启动时，会在ServiceExtensionAbility组件生命周期执行中触发本意图执行接口。支持同步返回和使用Promise异步返回。

意图执行时ServiceExtensionAbility生命周期触发顺序：onCreate、onRequest、onExecuteInServiceExtensionAbility。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS模式：** 此接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 11

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| name | string | 是 | 意图名称。 |
| param | Record\<string, Object> | 是 | 意图参数，表示本次意图执行由系统入口传递给应用的数据。 |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| [insightIntent.ExecuteResult](./js-apis-app-ability-insightIntent.md#executeresult) \| Promise\<[insightIntent.ExecuteResult](./js-apis-app-ability-insightIntent.md#executeresult)> | 返回意图执行结果或返回带有意图执行结果的Promise对象，表示本次意图执行返回给系统入口的数据。 |

**示例：**

同步返回意图执行结果的示例如下：
  ```ts
  import { InsightIntentExecutor, insightIntent } from '@kit.AbilityKit';
  import { hilog } from '@kit.PerformanceAnalysisKit';

  export default class IntentExecutorImpl extends InsightIntentExecutor {
    onExecuteInServiceExtensionAbility(name: string, param: Record<string, Object>): insightIntent.ExecuteResult {
      let result: insightIntent.ExecuteResult;
      if (name !== 'SupportedInsightIntentName') {
        hilog.warn(0x0000, 'testTag', 'Unsupported insight intent %{public}s', name);
        result = {
          // 由开发者定义
          code: 404,
          result: {
            message: 'Unsupported insight intent.',
          }
        };
        return result;
      }

      result = {
        code: 0,
        result: {
          message: 'Execute insight intent succeed.',
        }
      };
      return result;
    }
  }
  ```

使用Promise异步返回意图执行结果的示例如下：
  ```ts
  import { InsightIntentExecutor, insightIntent } from '@kit.AbilityKit';
  import { hilog } from '@kit.PerformanceAnalysisKit';

  async function executeInsightIntent(param: Record<string, Object>): Promise<insightIntent.ExecuteResult> {
    return new Promise((resolve, reject) => {
      let result: insightIntent.ExecuteResult = {
        code: 0,
        result: {
          message: 'Execute insight intent succeed.',
        }
      };
      resolve(result);
    })
  }

  export default class IntentExecutorImpl extends InsightIntentExecutor {
    // 实现异步接口需要使用async/await语法糖，通过async声明该接口是一个异步函数
    async onExecuteInServiceExtensionAbility(name: string,
      param: Record<string, Object>): Promise<insightIntent.ExecuteResult> {
      let result: insightIntent.ExecuteResult;
      if (name !== 'SupportedInsightIntentName') {
        hilog.warn(0x0000, 'testTag', 'Unsupported insight intent %{public}s', name);
        result = {
          // 由开发者定义
          code: 404,
          result: {
            message: 'Unsupported insight intent.',
          }
        };
        return result;
      }

      result = await executeInsightIntent(param);
      return result;
    }
  }
  ```

### onExecuteInServiceExtensionAbility

onExecuteInServiceExtensionAbility(name: string, param: Record\<string, Object>, executionContext: InsightIntentExecutionContext): insightIntent.ExecuteResult | Promise\<insightIntent.ExecuteResult>

当意图执行依赖ServiceExtensionAbility组件启动时，系统会在该组件生命周期执行中触发本接口，并接入按次隔离的执行上下文。支持同步返回或使用Promise异步返回。建议实现方在方法内部通过该上下文注册取消监听器（利用闭包捕获本次执行的业务上下文）；若清理操作需要异步完成，可在监听器内部启动清理任务并回传结果。

仅当意图声明了可取消能力（即配置文件意图中的cancellable字段，或装饰器意图[EntryIntentDecoratorInfo](./js-apis-app-ability-InsightIntentDecorator.md#entryintentdecoratorinfo)/[FunctionIntentDecoratorInfo](./js-apis-app-ability-InsightIntentDecorator.md#functionintentdecoratorinfo)中的cancellable字段为true）时，系统才会在实现方进程重建并注入executionContext，从而将意图纳入取消链路；此时，该上下文中的cancellationSignal将实时反映当前执行的取消状态。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS模式：** 此接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| name | string | 是 | 意图名称。 |
| param | Record\<string, Object> | 是 | 意图参数，表示本次意图执行由系统入口传递给应用的数据。 |
| executionContext | [InsightIntentExecutionContext](#insightintentexecutioncontext) | 是 | 系统在实现方进程重建的按次执行上下文，仅当意图声明了可取消能力时注入。通过[setOnCancelListener](#setoncancellistener)注册取消监听器，接收取消通知（调用方/用户/超时/系统）；在同步循环中轮询[isCancelled](#iscancelled)。 |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| [insightIntent.ExecuteResult](./js-apis-app-ability-insightIntent.md#executeresult) \| Promise\<[insightIntent.ExecuteResult](./js-apis-app-ability-insightIntent.md#executeresult)> | 返回意图执行结果或返回带有意图执行结果的Promise对象，表示本次意图执行返回给系统入口的数据。 |

### onExecuteInServiceExtensionAbility<sup>26+</sup>

onExecuteInServiceExtensionAbility(name: string, param: Record\<string, RecordData>, executionContext: InsightIntentExecutionContext): insightIntent.ExecuteResult | Promise\<insightIntent.ExecuteResult>

当意图执行依赖ServiceExtensionAbility组件启动时，系统会在该组件生命周期执行中触发本接口，并接入按次隔离的执行上下文。支持同步返回或使用Promise异步返回。建议实现方在方法内部通过该上下文注册取消监听器（利用闭包捕获本次执行的业务上下文）；若清理操作需要异步完成，可在监听器内部启动清理任务并回传结果。

仅当意图声明了可取消能力（即配置文件意图中的cancellable字段，或装饰器意图[EntryIntentDecoratorInfo](./js-apis-app-ability-InsightIntentDecorator.md#entryintentdecoratorinfo)/[FunctionIntentDecoratorInfo](./js-apis-app-ability-InsightIntentDecorator.md#functionintentdecoratorinfo)中的cancellable字段为true）时，系统才会在实现方进程重建并注入executionContext，从而将意图纳入取消链路；此时，该上下文中的cancellationSignal将实时反映当前执行的取消状态。

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS模式：** 此接口仅适用于ArkTS-Sta。

**ArkTS-Sta起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| name | string | 是 | 意图调用名称。 |
| param | Record\<string, RecordData> | 是 | 意图调用参数。 |
| executionContext | [InsightIntentExecutionContext](#insightintentexecutioncontext) | 是 | 系统在实现方进程重建的按次执行上下文，仅当意图声明了可取消能力时注入。通过[setOnCancelListener](#setoncancellistener)注册取消监听器，接收取消通知（调用方/用户/超时/系统）；在同步循环中轮询[isCancelled](#iscancelled)。 |

**返回值：**

| 类型                                                         | 说明                                |
| ------------------------------------------------------------ | ----------------------------------- |
| [insightIntent.ExecuteResult](js-apis-app-ability-insightIntent.md#executeresult) | 意图调用执行结果。                  |
| Promise\<[insightIntent.ExecuteResult](js-apis-app-ability-insightIntent.md#executeresult)> | Promise对象，返回意图调用执行结果。 |

### onExecuteInServiceExtensionAbility<sup>23+</sup>

onExecuteInServiceExtensionAbility(name: string, param: Record\<string, RecordData>): insightIntent.ExecuteResult | Promise\<insightIntent.ExecuteResult>

当意图调用是拉起ServiceExtensionAbility时，触发该回调。支持同步返回和使用Promise异步返回。

意图调用时ServiceExtensionAbility生命周期触发顺序：onCreate、onRequest、onExecuteInServiceExtensionAbility。

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS模式：** 此接口仅适用于ArkTS-Sta。

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型                        | 必填 | 说明           |
| ------ | --------------------------- | ---- | -------------- |
| name   | string                      | 是   | 意图调用名称。 |
| param  | Record\<string, RecordData> | 是   | 意图调用参数。 |

**返回值：**

| 类型                                                         | 说明                                |
| ------------------------------------------------------------ | ----------------------------------- |
| [insightIntent.ExecuteResult](js-apis-app-ability-insightIntent.md#executeresult) | 意图调用执行结果。                  |
| Promise\<[insightIntent.ExecuteResult](js-apis-app-ability-insightIntent.md#executeresult)> | Promise对象，返回意图调用执行结果。 |

**示例：**

ArkTS-Sta示例：

直接返回意图调用的结果，示例如下：

  ```ts
  'use static'
  import { InsightIntentExecutor, insightIntent } from '@kit.AbilityKit';
  import { hilog } from '@kit.PerformanceAnalysisKit';
  import { RecordData } from '@kit.BasicServicesKit';
  
  
  export default class IntentExecutorImpl extends InsightIntentExecutor {
    onExecuteInServiceExtensionAbility(name: string, param: Record<string, RecordData>): insightIntent.ExecuteResult {
      let result: insightIntent.ExecuteResult;
      if (name !== 'SupportedInsightIntentName') {
        hilog.warn(0x0000, 'testTag', 'Unsupported insight intent %{public}s', name);
        result = {
          // 由开发人员决定
          code: 404,
          result: {
            'message': 'Unsupported insight intent.',
          } as Record<string, RecordData>
  
        };
        return result;
      }
  
      result = {
        code: 0,
        result: {
          'message': 'Execute insight intent succeed.',
        } as Record<string, RecordData>
      };
      return result;
    }
  }
  ```

ArkTS-Sta示例：

使用Promise异步返回意图调用的结果，示例如下：

  ```ts
  'use static'
   import { InsightIntentExecutor, insightIntent } from '@kit.AbilityKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   import { RecordData } from '@kit.BasicServicesKit';
   
   async function executeInsightIntent(param: Record<string, RecordData>): Promise<insightIntent.ExecuteResult> {
     return new Promise<insightIntent.ExecuteResult>((resolve, reject) => {
       let result: insightIntent.ExecuteResult = {
         code: 0,
         result: {
           'message': 'Execute insight intent succeed.',
         } as Record<string, RecordData>
       };
       resolve(result);
     });
   }
   
   export default class IntentExecutorImpl extends InsightIntentExecutor {
     async onExecuteInServiceExtensionAbility(name: string,
       param: Record<string, RecordData>): Promise<insightIntent.ExecuteResult> {
       let result: insightIntent.ExecuteResult;
       if (name !== 'SupportedInsightIntentName') {
         hilog.warn(0x0000, 'testTag', 'Unsupported insight intent %{public}s', name);
         result = {
           // 由开发人员决定
           code: 404,
           result: {
             'message': 'Unsupported insight intent.',
           } as Record<string, RecordData>
         };
         return result;
       }

       result = await executeInsightIntent(param);
       return result;
     }
   }
  ```

## InsightIntentCancellationSignal

系统在实现方进程中重建的取消信号代理，通过[InsightIntentExecutor](#insightintentexecutor)的执行接口传入。该代理仅对声明了可取消能力（即cancellable为true）的意图生效，其中的signal实时反映当前执行的取消状态。实现方只需在执行接口内就地注册取消监听器，直接通过闭包捕获当前执行的业务上下文，无需在执行器实例上按执行维度自行维护状态映射表。

若取消通知先于[setOnCancelListener](#setoncancellistener)注册到达，框架会在注册时立刻补调一次监听器。监听器在本次执行期间保持注册状态，待执行结束收敛时由框架自动注销。监听器返回void；若资源清理需要异步完成，请在监听器内部启动异步清理任务，并在完成后通过[insightIntentProvider.sendExecuteResult](./js-apis-app-ability-insightIntentProvider.md#insightintentprovidersendexecuteresult)回传执行结果（需在系统宽限期内完成）。

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API版本26.1.0开始，该接口支持在原子化服务中使用。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

### isCancelled

isCancelled(): boolean

检查本次执行是否已被取消。标志由系统侧取消链路置位。在监听器无法及时送达的同步循环中轮询本接口。

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API版本26.1.0开始，该接口支持在原子化服务中使用。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| boolean | 若本次执行已被取消或收到取消请求则为true。 |

### setOnCancelListener

setOnCancelListener(listener: insightIntent.CancelListenerCallback): void

为本次执行注册取消监听器。应在执行接口内注册；闭包捕获本次执行的业务上下文（订单ID、任务句柄等）。若取消先于本调用到达，则注册时立即补调监听器。监听器在执行收敛前保持注册状态。

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API版本26.1.0开始，该接口支持在原子化服务中使用。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| listener | [insightIntent.CancelListenerCallback](./js-apis-app-ability-insightIntent.md#cancellistenercallback) | 是 | 取消监听器。**reason**用于差异化清理（如USER_CANCELLED回滚未完成的工作、SYSTEM释放占用的资源）。 |

## InsightIntentExecutionContext

框架在单次执行维度上注入的执行上下文，适用于[InsightIntentExecutor](#insightintentexecutor)的执行接口、[InsightIntentEntryExecutor](./js-apis-app-ability-InsightIntentEntryExecutor.md)的onExecute重载方法，以及声明了尾参的[@InsightIntentFunctionMethod](./js-apis-app-ability-InsightIntentDecorator.md#insightintentfunctionmethod)静态方法。仅当意图声明了可取消能力（即cancellable为true）时，框架才会创建并注入此上下文（未声明该能力的意图不会获取该实例）。声明可取消能力是开启整条按次执行上下文链路的唯一开关。

该类是[InsightIntentContext](./js-apis-app-ability-insightIntentContext.md)在按执行维度的对应物（后者绑定在执行器实例上、跨执行共享）：提供执行器实例本身不暴露的按次执行能力，尤其是取消能力。

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API版本26.1.0开始，该接口支持在原子化服务中使用。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**属性：**

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | -------- | -------- | -------- |
| cancellationSignal | [InsightIntentCancellationSignal](#insightintentcancellationsignal) | 是 | 否 | 系统在实现方进程重建的取消信号代理。通过[setOnCancelListener](#setoncancellistener)注册取消监听器，接收取消通知（调用方/用户/超时/系统）；在同步循环中轮询[isCancelled](#iscancelled)。 |