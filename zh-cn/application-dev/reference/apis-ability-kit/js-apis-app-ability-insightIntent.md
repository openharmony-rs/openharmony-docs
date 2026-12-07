# @ohos.app.ability.insightIntent (意图框架基础定义)

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @linjunjie6-->
<!--Designer: @li-weifeng2024-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->

本模块提供[意图框架](../../application-models/insight-intent-overview.md)基础定义。

> **说明：**
>
> - 本模块同时支持ArkTS-Dyn、ArkTS-Sta。
>
> - 本模块首批接口从API version 11开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
>
> - 本模块接口仅可在Stage模型下使用。

## 导入模块

```ts
import { insightIntent } from '@kit.AbilityKit';
```

## ExecuteMode

意图执行模式。表示系统入口触发意图执行时传递的执行模式，每个意图支持的执行模式在意图开发时定义。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS-Dyn起始版本：** 11

**ArkTS-Sta起始版本：** 23

| 名称 | 值 | 说明 |
| -------- | -------- | -------- |
| UI_ABILITY_FOREGROUND | 0 | 将UIAbility在前台显示。<br>**原子化服务API（仅ArkTS-Dyn）**：从API version 11开始，该接口支持在原子化服务中使用。 |
| UI_ABILITY_BACKGROUND | 1 | 将UIAbility在后台拉起。<br>**原子化服务API（仅ArkTS-Dyn）**：从API version 11开始，该接口支持在原子化服务中使用。 |
| UI_EXTENSION_ABILITY | 2 | 拉起UIExtensionAbility。 |

## ExecuteResult

意图执行的返回结果。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | -------- | -------- | -------- |
| code | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 否 | 意图执行返回的错误码，由开发者定义。<br/>**原子化服务API（仅ArkTS-Dyn）**：从API version 11开始，该接口支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本：** 11<br/>**ArkTS-Sta起始版本：** 23 |
| result | ArkTS-Dyn: Record\<string, Object><br>ArkTS-Sta: Record\<string, RecordData> | 否 | 是 | 意图执行返回的结果，通常会包含需要返回给系统入口的数据。<br/>**原子化服务API（仅ArkTS-Dyn）**：从API version 11开始，该接口支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本：** 11<br/>**ArkTS-Sta起始版本：** 23 |
| uris<sup>18+</sup> | Array&lt;string&gt; | 否 | 是 | 意图执行返回的URI列表。该字段需要与flags字段配合使用，根据URI列表将flags字段的相应权限授权给系统入口。<br/>**原子化服务API（仅ArkTS-Dyn）**：从API version 18开始，该接口支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本：** 18<br/>**ArkTS-Sta起始版本：** 23 |
| flags<sup>18+</sup> | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 是 | 意图执行返回给系统入口的URI列表的授权权限。<br/>**原子化服务API（仅ArkTS-Dyn）**：从API version 18开始，该接口支持在原子化服务中使用。 <br/>**说明：**<br/>该参数仅支持FLAG_AUTH_READ_URI_PERMISSION、FLAG_AUTH_WRITE_URI_PERMISSION、FLAG_AUTH_READ_URI_PERMISSION\|FLAG_AUTH_WRITE_URI_PERMISSION。权限介绍见[Flags](js-apis-app-ability-wantConstant.md#flags)。<br>**ArkTS-Dyn起始版本：** 18<br/>**ArkTS-Sta起始版本：** 23 |

## IntentEntity<sup>20+</sup>

意图实体结构体定义，用于定义意图执行过程中涉及的关键信息对象，包括意图参数和意图执行结果等。

开发者通过继承该类来定义意图实体，继承类需使用[@InsightIntentEntity](./js-apis-app-ability-InsightIntentDecorator.md#insightintententity)装饰。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS模式：** 此接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 20

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | -------- | -------- | -------- |
| entityId | string | 否 | 否 | 意图实体的ID。<br/>**原子化服务API（仅ArkTS-Dyn）**：从API version 20开始，该接口支持在原子化服务中使用。 |

## FileEntity

定义文件实体的结构体。表示意图执行过程中涉及的关键文件对象，包括意图参数和执行结果。

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | -------- | -------- | -------- |
| entityId | string | 否 | 否 | 文件实体标识。固定为'OHOS_FILE_ENTITY'。<br/>**原子化服务API（仅ArkTS-Dyn）**：从API版本26.1.0开始，该接口支持在原子化服务中使用。 |
| uris | Array&lt;string&gt; | 否 | 否 | 文件URI列表。<br/>**原子化服务API（仅ArkTS-Dyn）**：从API版本26.1.0开始，该接口支持在原子化服务中使用。<br/>**说明：**<br/>默认授予URI的FLAG_AUTH_READ_URI_PERMISSION权限。权限介绍见[Flags](js-apis-app-ability-wantConstant.md#flags)。 |

## IntentResult\<T><sup>20+</sup>

意图执行的返回结果，支持[泛型类型](../../quick-start/arkts-language-guide-generics.md#泛型类和泛型接口)。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | -------- | -------- | -------- |
| code | number | 否 | 否 | 意图执行返回的错误码，由开发者定义。<br/>**原子化服务API（仅ArkTS-Dyn）**：从API version 20开始，该接口支持在原子化服务中使用。 |
| result | T | 否 | 是 | 意图执行返回的结果，通常会包含需要返回给系统入口的数据。<br/>**原子化服务API（仅ArkTS-Dyn）**：从API version 20开始，该接口支持在原子化服务中使用。 |

## ReturnMode<sup>23+</sup>

意图执行结果返回给意图拉起方的返回形式。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS-Dyn起始版本：** 23

**ArkTS-Sta起始版本：** 23

| 名称 | 值 | 说明 |
| -------- | -------- | -------- |
| CALLBACK | 0 | 表示意图执行结果将由[意图执行基类](./js-apis-app-ability-insightIntentExecutor.md)中的[onExecuteInUIAbilityForegroundMode](./js-apis-app-ability-insightIntentExecutor.md#onexecuteinuiabilityforegroundmode)接口或[onExecuteInUIExtensionAbility](./js-apis-app-ability-insightIntentExecutor.md#onexecuteinuiextensionability)接口返回。<br>**原子化服务API（仅ArkTS-Dyn）**：从API version 23开始，该接口支持在原子化服务中使用。 |
| FUNCTION | 1 | 表示意图执行结果会延迟返回，直到开发者主动调用[意图提供方管理能力](./js-apis-app-ability-insightIntentProvider.md)中的[sendExecuteResult](./js-apis-app-ability-insightIntentProvider.md#insightintentprovidersendexecuteresult)接口或[sendIntentResult](./js-apis-app-ability-insightIntentProvider.md#insightintentprovidersendintentresult)接口返回意图执行结果。<br>**原子化服务API（仅ArkTS-Dyn）**：从API version 23开始，该接口支持在原子化服务中使用。 |

## InsightIntentExecutionInfo

表示意图执行信息。

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | -------- | -------- | -------- |
| intentName | string | 否 | 否 | 表示意图名称。<br>**原子化服务API（仅ArkTS-Dyn）**：从API版本26.1.0开始，该接口支持在原子化服务中使用。 |
| callerBundleName | string | 否 | 否 | 表示意图调用方的应用包名。<br>**原子化服务API（仅ArkTS-Dyn）**：从API版本26.1.0开始，该接口支持在原子化服务中使用。 |
| callerTokenId | string | 否 | 否 | 表示调用方的Token ID。<br>**原子化服务API（仅ArkTS-Dyn）**：从API版本26.1.0开始，该接口支持在原子化服务中使用。 |
| callerUid | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 否 | 表示调用方的UID。该值应为整数。<br>**原子化服务API（仅ArkTS-Dyn）**：从API版本26.1.0开始，该接口支持在原子化服务中使用。 |

## CancelReason

意图执行取消原因的枚举，由调用方与实现方共享。实现方可通过意图执行基类执行入口传入的取消信号注册监听器，以接收具体的取消原因。

**模型约束**：此枚举仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API版本26.1.0开始，该接口支持在原子化服务中使用。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

| 名称 | 值 | 说明 |
| -------- | -------- | -------- |
| USER_CANCELLED | 0 | 执行由用户取消，例如用户在系统入口UI上取消，或经调用方（如智能助手）代表用户取消。 |
| SYSTEM | 1 | 系统取消执行，例如由于超时、资源或策略约束。 |

## CancelListenerCallback

type CancelListenerCallback = (reason: CancelReason) => void

定义意图执行的取消监听器回调，通过[setOnCancelListener](./js-apis-app-ability-insightIntentExecutor.md#setoncancellistener)注册。

**模型约束**：此类型仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API版本26.1.0开始，该接口支持在原子化服务中使用。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| reason | [CancelReason](#cancelreason) | 是 | 取消执行的原因，用于差异化清理（如USER_CANCELLED回滚未完成的工作、SYSTEM释放占用的资源）。 |

## QueryType

意图实体的查询方式。

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API版本26.0.0开始，该接口支持在原子化服务中使用。

**ArkTS-Dyn起始版本：** 26.0.0

**ArkTS-Sta起始版本：** 26.0.0

| 名称 | 值 | 说明 |
| -------- | -------- | -------- |
| ALL | 'all' | 查询全量的意图实体。 |
| BY_PROPERTY | 'byProperty' | 通过[IntentEntityDecoratorInfo](./js-apis-app-ability-InsightIntentDecorator.md#intententitydecoratorinfo)中的supportedQueryProperties属性进行查询。 |

## QueryEntityParam

意图实体的查询参数。

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API版本26.0.0开始，该接口支持在原子化服务中使用。

**ArkTS-Dyn起始版本：** 26.0.0

**ArkTS-Sta起始版本：** 26.0.0

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | -------- | -------- | -------- |
| queryType | [QueryType](#querytype) | 否 | 否 | 意图实体查询方式。 |
| parameters | ArkTS-Dyn: Record\<string, Object><br/>ArkTS-Sta: Record\<string, RecordData> | 否 | 是 | 意图实体查询参数。该字段在[QueryType](#querytype)为[BY_PROPERTY](#querytype)时需要填写。 |

## AppIntentEntity

支持查询应用内数据的意图实体定义，实现了[IntentEntity](#intententity20)接口。用于定义应用需要开放的信息对象。

开发者通过继承该类来定义可查询的意图实体，继承类需使用[@InsightIntentEntity](./js-apis-app-ability-InsightIntentDecorator.md#insightintententity)装饰。

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS-Dyn起始版本：** 26.0.0

**ArkTS-Sta起始版本：** 26.0.0

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | -------- | -------- | -------- |
| displayName | string | 否 | 否 | 意图实体的显示名称。<br/>**原子化服务API（仅ArkTS-Dyn）**：从API版本26.0.0开始，该接口支持在原子化服务中使用。 |

### onQueryEntity

abstract onQueryEntity(params: QueryEntityParam): Promise\<Array\<T>>

当系统入口触发意图实体查询时，系统将会加载该类，并触发该回调，开发者可以在该回调中实现需要执行的意图实体操作，根据传入的参数[QueryEntityParam](#queryentityparam)返回符合条件的实体信息。使用Promise异步回调。<br/>推荐在[queryType](#querytype)为[ALL](#querytype)时返回意图实体全部的信息，在[queryType](#querytype)为[BY_PROPERTY](#querytype)时，根据[parameters](#queryentityparam)中的属性值返回符合条件的信息。

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API版本26.0.0开始，该接口支持在原子化服务中使用。

**ArkTS-Dyn起始版本：** 26.0.0

**ArkTS-Sta起始版本：** 26.0.0

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| params | [QueryEntityParam](#queryentityparam) | 是 | 意图实体查询参数。 |

**返回值：**

| 类型 | 说明 |
|------|-----|
| Promise\<Array\<T>>| Promise对象。返回Array\<T>对象，表示意图实体返回的符合条件的实体信息。|

**示例：**

ArkTS-Dyn示例：

```ts
import { insightIntent, InsightIntentEntity } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

@InsightIntentEntity({
  entityCategory: 'string_entity_category',
  parameters: {
    '$id': '/schemas/StringIntentEntity',
    'type': 'object',
    'description': 'String type intent entity with dynamic query',
    'properties': {
      'entityId': {
        'type': 'string',
        'description': 'Data unique identifier',
        'title': '执行场景的唯一标识'
      },
      'name': {
        'type': 'string',
        'description': 'The name of string entity',
        'title': '执行场景的名称'
      },
      'extension': {
        'type': 'string',
        'description': 'The description of string entity value',
        'title': '执行场景的扩展字段'
      },
      'displayName': {
        'type': 'string',
        'description': 'The display name of string entity',
      },
      'description': {
        'type': 'string',
        'description': 'The description of string entity value',
      }
    },
    'required': ['name', 'displayName']
  },
  supportedQueryProperties: ['entityId', 'name', 'extension'] // 表示onQueryEntity支持通过entityId、name或者extension属性来查询实体信息
})
export class AppIntentEntityImpl extends insightIntent.AppIntentEntity<AppIntentEntityImpl> {
  entityId: string = 'default';
  name: string = '';
  displayName: string = '';
  description?: string;
  extension?: string;

  async onQueryEntity(params: insightIntent.QueryEntityParam): Promise<Array<AppIntentEntityImpl>> {
    const appStringEntities: AppIntentEntityImpl[] = [
      this.createEntityInstance('id1', '名称1', '显示名称1', '描述1', '扩展字段1'),
      this.createEntityInstance('id2', '名称2', '显示名称2', '描述2', '扩展字段2'),
      this.createEntityInstance('id3', '名称3', '显示名称3', '描述3', '扩展字段3'),
    ];

    let resultEntities: AppIntentEntityImpl[] = [];
    const queryType = params.queryType;
    const parameters = params.parameters ?? {};
    switch (queryType) {
      case insightIntent.QueryType.ALL:
        resultEntities = appStringEntities;
        break;
      case insightIntent.QueryType.BY_PROPERTY:
        // 1. 校验parameters是否有有效的查询键（仅支持supportedQueryProperties中的键）
        const validQueryKeys = Object.keys(parameters).filter(key => (['entityId', 'name', 'extension'] as string[]).includes(key));
        if (validQueryKeys.length === 0) {
          hilog.error(0x0000, 'testTag', 'Query missing valid parameters, support: entityId/name/extension');
          resultEntities = [];
          break;
        }
        // 2. 对所有有效查询键做多条件 AND 过滤
        resultEntities = appStringEntities.filter(entity => {
          return validQueryKeys.every(key => {
            const queryValue = parameters[key];
            if (key === 'entityId') {
              return entity.entityId === queryValue;
            } else if (key === 'name') {
              return entity.name === queryValue;
            } else if (key === 'extension') {
              return entity.extension === queryValue;
            }
            return false;
          });
        });
        break;
      default:
        resultEntities = [];
    }
    return resultEntities;
  }

  private createEntityInstance(entityId: string, name: string, displayName: string, description?: string, extension?: string): AppIntentEntityImpl {
    const instance = new AppIntentEntityImpl();
    instance.entityId = entityId;
    instance.name = name;
    instance.displayName = displayName;
    instance.description = description;
    instance.extension = extension;
    return instance;
  }
}
```

ArkTS-Sta示例：

```ts
'use static'

import { insightIntent, InsightIntentEntity } from '@kit.AbilityKit';
import { RecordData } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const entityParam = {
  '$id': '/schemas/StringIntentEntity',
  'type': 'object',
  'description': 'String type intent entity with dynamic query',
  'properties': {
    'entityId': {
      'type': 'string',
      'description': 'Data unique identifier',
      'title': '执行场景的唯一标识'
    } as Record<string, RecordData>,
    'name': {
      'type': 'string',
      'description': 'The name of string entity',
      'title': '执行场景的名称'
    } as Record<string, RecordData>,
    'extension': {
      'type': 'string',
      'description': 'The description of string entity value',
      'title': '执行场景的扩展字段'
    } as Record<string, RecordData>,
    'displayName': {
      'type': 'string',
      'description': 'The display name of string entity',
    } as Record<string, RecordData>,
    'description': {
      'type': 'string',
      'description': 'The description of string entity value',
    } as Record<string, RecordData>
  },
  'required': ['name', 'displayName']
} as Record<string, RecordData>

@InsightIntentEntity({
  entityCategory: 'string_entity_category',
  parameters: 'entityParam',
  supportedQueryProperties: ['entityId', 'name', 'extension'] // 表示onQueryEntity支持通过entityId、name或者extension属性来查询实体信息
})
export class AppIntentEntityImpl extends insightIntent.AppIntentEntity<AppIntentEntityImpl> {
  entityId: string = "default";
  name: string = "";
  displayName: string = "";
  description?: string;
  extension?: string;

  async onQueryEntity(params: insightIntent.QueryEntityParam): Promise<Array<AppIntentEntityImpl>> {
    const appStringEntities: AppIntentEntityImpl[] = [
      this.createEntityInstance('id1', '名称1', '显示名称1', '描述1', "扩展字段1"),
      this.createEntityInstance('id2', '名称2', '显示名称2', '描述2', "扩展字段2"),
      this.createEntityInstance('id3', '名称3', '显示名称3', '描述3', "扩展字段3"),
    ];

    let resultEntities: AppIntentEntityImpl[] = [];
    const queryType = params.queryType;
    const parameters : Record<string, RecordData> = params.parameters ?? {};
    switch (queryType) {
      case insightIntent.QueryType.ALL:
        resultEntities = appStringEntities;
        break;
      case insightIntent.QueryType.BY_PROPERTY:
        // 1. 校验parameters是否有有效的查询键（仅支持supportedQueryProperties中的键）
        const validQueryKeys = Object.keys(parameters).filter(key => (['entityId', 'name', 'extension'] as string[]).includes(key));
        if (validQueryKeys.length === 0) {
          hilog.error(0x0000, 'testTag', 'Query missing valid parameters, support: entityId/name/extension');
          resultEntities = [];
          break;
        }
        // 2. 对所有有效查询键做多条件 AND 过滤
        resultEntities = appStringEntities.filter(entity => {
          return validQueryKeys.every(key => {
            const queryValue = parameters[key];
            if (key === 'entityId') {
              return entity.entityId === queryValue;
            } else if (key === 'name') {
              return entity.name === queryValue;
            } else if (key === 'extension') {
              return entity.extension === queryValue;
            }
            return false;
          });
        });
        break;
      default:
        resultEntities = [];
    }
    return resultEntities;
  }

  private createEntityInstance(entityId: string, name: string, displayName: string, description?: string, extension?: string): AppIntentEntityImpl {
    const instance = new AppIntentEntityImpl();
    instance.entityId = entityId;
    instance.name = name;
    instance.displayName = displayName;
    instance.description = description;
    instance.extension = extension;
    return instance;
  }
}
```