# @ohos.app.ability.InsightIntentDecorator (意图装饰器定义)

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @linjunjie6-->
<!--Designer: @li-weifeng2024-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->

InsightIntentDecorator模块提供了几类意图装饰器，用于装饰类或方法。开发者可以[使用装饰器开发意图](../../application-models/insight-intent-decorator-development.md)，将应用的功能定义为意图，并集成到智能问答、智能搜索、智能推荐等AI入口。

- [@InsightIntentLink](#insightintentlink)装饰器：使用该装饰器装饰当前应用的URI，可将该URI定义为意图，便于AI入口跳转到当前应用。该装饰器支持的参数参见[LinkIntentDecoratorInfo](#linkintentdecoratorinfo)。
- [@InsightIntentPage](#insightintentpage)装饰器：使用该装饰器装饰当前应用的Page页面，可以将该Page页面定义为意图，便于AI入口通过意图快速跳转到当前Page页面。该装饰器支持的参数参见[PageIntentDecoratorInfo](#pageintentdecoratorinfo)。
- [@InsightIntentFunction](#insightintentfunction)装饰器与[@InsightIntentFunctionMethod](#insightintentfunctionmethod)装饰器：两者必须组合使用。使用[@InsightIntentFunction](#insightintentfunction)装饰类，同时使用[@InsightIntentFunctionMethod](#insightintentfunctionmethod)装饰类中的静态函数，即可将静态函数定义为意图，便于AI入口快速执行该函数。
- [@InsightIntentEntry](#insightintententry)装饰器：使用该装饰器装饰一个继承自[InsightIntentEntryExecutor](./js-apis-app-ability-InsightIntentEntryExecutor.md)的类，实现意图操作并配置意图依赖的Ability组件，便于AI入口拉起依赖的Ability组件时，执行对应的意图操作。该装饰器支持的参数参见[EntryIntentDecoratorInfo](#entryintentdecoratorinfo)。
- [@InsightIntentForm](#insightintentform)装饰器：使用该装饰器装饰[FormExtensionAbility](../apis-form-kit/js-apis-app-form-formExtensionAbility.md)并配置FormExtensionAbility绑定的卡片名称，便于AI入口通过意图添加卡片。该装饰器支持的参数参见[FormIntentDecoratorInfo](#formintentdecoratorinfo)。
- [@InsightIntentEntity](#insightintententity)装饰器：使用该装饰器装饰一个继承自[IntentEntity](./js-apis-app-ability-insightIntent.md#intententity20)的类，可将该类定义为意图实体，用于传递意图调用时所需的参数。该装饰器支持的参数参见[IntentEntityDecoratorInfo](#intententitydecoratorinfo)。

> **说明：**
>
> 本模块从API version 20开始支持ArkTS-Dyn通过装饰器定义意图，从API version 26.0.0开始支持ArkTS-Sta。
>
> ArkTS-Dyn通过装饰器定义意图，ArkTS-Sta通过注解定义意图。装饰器和注解存在语法差异，所以意图的名称虽然相同，但实现字段和实现规则存在差异。例如:1、注解不支持多个相同注解修饰同一个class或者struct。2、意图的icon、parameters、result、paramMappings字段类型存在差异，详细见意图的字段说明。

## 基本概念

意图可以分为标准意图和自定义意图。

系统会根据[IntentDecoratorInfo](#intentdecoratorinfo)中的schema与intentVersion字段，在标准意图列表查询是否存在匹配的意图。

- 如果存在匹配的意图，则对应的意图为标准意图。
- 如果不存在匹配的意图，则对应的意图为自定义意图。

## 导入模块

```ts
import { InsightIntentLink, InsightIntentPage, InsightIntentFunctionMethod, InsightIntentFunction, InsightIntentEntry } from '@kit.AbilityKit';
```

## @InsightIntentLink

使用该装饰器装饰当前应用的URI链接，可以将该URI链接定义为意图，便于AI入口通过定义的意图快速跳转到当前应用。该装饰器支持的参数参见[LinkIntentDecoratorInfo](#linkintentdecoratorinfo)。

该装饰器仅支持ArkTS-Dyn模式，对应ArkTS-Sta模式接口见[@InsightIntentLink](#insightintentlink-1)。

> **说明**
>
> URI格式需要符合[应用链接说明](../../application-models/app-uri-config.md)中的要求。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API version 20开始，该接口支持在原子化服务中使用。

**ArkTS模式：** 此接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 20

**示例：**

以自定义意图为例：自定义意图的parameters需要传入标准的JSON Schema数据结构。

```ts
import { InsightIntentLink, LinkParamCategory } from '@kit.AbilityKit';

@InsightIntentLink({
  intentName: 'PlayMusic',
  domain: 'MusicDomain',
  intentVersion: '1.0.1',
  displayName: '播放歌曲',
  displayDescription: '播放音乐意图',
  icon: $r('app.media.app_icon'), // $r表示本地图标，需要在资源目录中定义
  llmDescription: '支持传递歌曲名称，播放音乐',
  keywords: ['音乐播放', '播放歌曲', 'PlayMusic'],
  uri: 'https://www.example.com/music/',
  paramMappings: [{
    paramName: 'songName',
    paramMappingName: 'music',
    paramCategory: LinkParamCategory.LINK
  }],
  parameters: {
    '$schema': 'http://json-schema.org/draft-07/schema#',
    'type': 'object',
    'title': 'Song Schema',
    'description': 'A schema for describing songs and their artists',
    'properties': {
      'songName': {
        'type': 'string',
        'description': 'The name of the song',
        'minLength': 1
      }
    },
    'required': ['songName'],
    'additionalProperties': false
  },
  result: {
    'type': 'object',
    'propertyNames': {
      'enum': [
        'code',
        'result'
      ]
    },
    'required': [
      'code',
      'result'
    ],
    'properties': {
      'code': {
        'description': '执行结果码',
        'type': 'number'
      },
      'result': {}
    }
  }
})
export class ClassForLink {
  private _playback: string = 'intention_test';

  public set playback(value: string) {
    this._playback = value;
  }

  public get playback(): string {
    return this._playback;
  }

  constructor(playback: string) {
    this._playback = playback;
  }

  static updatePlaybackStatus(playbackProgress: number, playback?: number): void {
    console.info(`Function1, playbackProgress: ${playbackProgress}.`);
  }
}
```

## IntentDecoratorInfo

意图装饰器的通用属性，用于定义意图的基本信息（包括意图名称、意图版本号）。适用于本模块的所有装饰器。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API version 20开始，该接口支持在原子化服务中使用。

**ArkTS模式：** 此接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 20

**属性：**

> **说明：**
>
> 如果根据schema与intentVersion字段，在标准意图列表存在匹配的标准意图，系统会将intentName、domain、llmDescription、keywords、parameters、result字段均设置为标准意图的相应字段值。

| 名称               | 类型            | 只读         | 可选 | 说明                                                         |
| ------------------ | ----------------| ---------- | ---- | ------------------------------------------------------------ |
| intentName         | string          | 否       | 否   | 表示意图名称，是意图的唯一标识。 |
| domain             | string          | 否       | 否   | 表示意图垂域，用于将意图按垂直领域分类（例如：视频、音乐、游戏），取值范围参见[各垂域的智慧分发特性列表](https://developer.huawei.com/consumer/cn/doc/doccenter-celia/intents-ai-distribution-characteristic-0000002733287140#section2656133582215)中的垂域字段。    |
| intentVersion      | string          | 否       | 否   | 表示意图版本号。当意图能力演进时，可通过版本号进行区分和管理。                        |
| displayName        | string          | 否       | 否   | 表示显示给用户的意图名称。                                       |
| displayDescription | string         | 否        | 是   | 表示显示给用户的意图描述。                                       |
| schema             | string         | 否        | 是   | 表示接入的标准意图的名称。开发者[接入标准意图](../../application-models/insight-intent-definition.md#接入标准意图)时，需要配置该字段，[创建自定义意图](../../application-models/insight-intent-definition.md#创建自定义意图)时，无需配置该字段。标准意图列表参见[附录：标准意图接入规范](../../application-models/insight-intent-access-specifications.md)。 |
| icon               | ResourceStr | 否   | 是   | 表示意图图标，用于在AI入口显示。<br>- 当取值为字符串类型时，表示图标读取网络资源。<br>- 当取值为[Resource](../../reference/apis-localization-kit/js-apis-resource-manager.md)时，表示图标读取本地资源。 |
| llmDescription     | string      | 否           | 是   | 表示意图的功能描述，用于大型语言模型理解该意图。                  |
| keywords           | string[]     | 否          | 是   | 表示意图的搜索关键字。                                       |
| parameters         | Record\<string, Object\>| 否 | 是   | 表示意图参数的数据格式声明，用于意图调用时定义入参的数据格式。取值参见[各垂域意图Schema](https://developer.huawei.com/consumer/cn/doc/doccenter-celia/intents-schema-0000002762846649)。 |
| result           | Record\<string, Object\>     | 否          | 是   | 表示意图调用返回结果的数据格式声明，用于定义意图调用返回结果的数据格式。                                       |

## LinkIntentDecoratorInfo

LinkIntentDecoratorInfo继承自[IntentDecoratorInfo](#intentdecoratorinfo)，用于描述[@InsightIntentLink](#insightintentlink)装饰器支持的参数，例如应用间跳转需要的URI信息。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API version 20开始，该接口支持在原子化服务中使用。

**ArkTS模式：** 此接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 20

**属性：**

| 名称        | 类型              | 只读 | 可选 | 说明                                                         |
| ----------- | -----------------| ------ | ---- | ------------------------------------------------------------ |
| uri                | string          | 否          | 否   | 表示意图的URI地址。                                 |
| paramMappings      | [LinkIntentParamMapping](#linkintentparammapping)[] | 否 | 是   | 意图参数和URI信息的映射。    |

## LinkIntentParamMapping

LinkIntentParamMapping是[@InsightIntentLink](#insightintentlink)装饰器的意图参数和URI信息的映射。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API version 20开始，该接口支持在原子化服务中使用。

**ArkTS-Dyn起始版本：** 20

**ArkTS-Sta起始版本：** 26.0.0

**属性：**

| 名称             | 类型   | 只读 | 可选 | 说明                                   |
| ---------------- | ------ | ----| ---- | -------------------------------------- |
| paramName        | string | 否 | 否   | 表示意图参数的名称。                       |
| paramMappingName | string | 否 | 是   | 表示意图参数映射名称。                     |
| paramCategory    | [LinkParamCategory](#linkparamcategory) | 否 | 是   | 表示意图参数类别。若取值为[LINK](#linkparamcategory)，系统获取paramName对应的映射名称，并以键值对形式拼接到URI末尾。若取值为[WANT](#linkparamcategory)，系统获取paramName对应的映射名称及其取值，通过[Want](./js-apis-app-ability-want.md)的parameters字段传递。  |

## LinkParamCategory

[@InsightIntentLink](#insightintentlink)装饰器的意图参数类别，用于定义意图参数的传递形式。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API version 20开始，该接口支持在原子化服务中使用。

**ArkTS-Dyn起始版本：** 20

**ArkTS-Sta起始版本：** 26.0.0

| 名称 | 值 | 说明 |
| -------- | -------- | -------- |
| LINK  | 'link' | 表示意图参数类别为'link'。系统获取paramName字段对应的意图参数映射名称，并将该意图参数映射名称拼接到URI链接的末尾。 |
| WANT  | 'want' | 表示意图参数类别为'want'。系统获取paramName字段对应的意图参数映射名称，并将该意图参数映射名称及取值通过[Want](./js-apis-app-ability-want.md)的parameters字段进行传递。 |

## @InsightIntentLink

用于描述ArkTS-Sta中[@InsightIntentLink](#insightintentlink)支持的参数，用于定义意图的所有信息（包括意图名称、意图版本号）。使用该注解装饰当前应用的uri链接，可以将该uri链接定义为意图，便于AI入口通过定义的意图快速跳转到当前应用。

该注解仅支持ArkTS-Sta模式，对应ArkTS-Dyn模式接口见[@InsightIntentLink](#insightintentlink)。

> **说明**
>
> uri链接格式需要符合[应用链接说明](../../application-models/app-uri-config.md)中的要求。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS模式：** 此接口仅适用于ArkTS-Sta。

**ArkTS-Sta起始版本：** 26.0.0

**属性：**

> **说明：**
>
> 如果根据schema与intentVersion字段，在标准意图列表存在匹配的标准意图，系统会将intentName、domain、llmDescription、keywords、parameters、result字段均设置为标准意图的相应字段值。

| 名称               | 类型     | 只读 | 可选 | 说明                                                         |
| ------------------ | -------- | ---- | ---- | ------------------------------------------------------------ |
| intentName         | string   | 否   | 否   | 表示意图名称，是意图的唯一标识。                             |
| domain             | string   | 否   | 否   | 表示意图垂域，用于将意图按垂直领域分类（例如：视频、音乐、游戏），取值范围参见[各垂域的智慧分发特性列表](https://developer.huawei.com/consumer/cn/doc/service/intents-ai-distribution-characteristic-0000001901922213#section2656133582215)中的垂域字段。 |
| intentVersion      | string   | 否   | 否   | 表示意图版本号。当意图能力演进时，可通过版本号进行区分和管理。 |
| displayName        | string   | 否   | 否   | 表示显示给用户的意图名称。                                   |
| displayDescription | string   | 否   | 是   | 表示显示给用户的意图描述。                                   |
| schema             | string   | 否   | 是   | 表示接入的标准意图的名称。开发者[接入标准意图](../../application-models/insight-intent-definition.md#接入标准意图)时，需要配置该字段，[创建自定义意图](../../application-models/insight-intent-definition.md#创建自定义意图)时，无需配置该字段。标准意图列表参见[附录：标准意图接入规范](../../application-models/insight-intent-access-specifications.md)。 |
| icon               | string   | 否   | 是   | 表示意图图标，用于在AI入口显示。ArkTS-Sta为字符串类型，所以与ArkTS-Dyn写法存在部分差异：<br/>- 当表示图标读取网络资源时，赋值无差异，例如`https://www.example.com/music/`。<br/>- 当表示图标读取本地资源时，ArkTS-Dyn写法为`$r("app.media.app_icon")`、ArkTS-Sta写法为`'$r("app.media.app_icon")'`。 |
| llmDescription     | string   | 否   | 是   | 表示意图的功能，用于大型语言模型理解该意图。                 |
| keywords           | string[] | 否   | 是   | 表示意图的搜索关键字。                                       |
| parameters         | string   | 否   | 是   | 表示意图参数的数据格式声明，用于意图调用时定义入参的数据格式。取值参见[各垂域意图Schema](https://developer.huawei.com/consumer/cn/doc/service/intents-schema-0000001901962713)。与ArkTS-Dyn不同，ArkTS-Sta场景下的parameters字段为字符串类型，需赋值`Record<string, RecordData>`类型变量的名称。 |
| result             | string   | 否   | 是   | 表示意图调用返回结果的数据格式声明，用于定义意图调用返回结果的数据格式。与ArkTS-Dyn不同，ArkTS-Sta场景下的result字段为字符串类型，需赋值`Record<string, RecordData>`类型变量的名称。 |
| uri                | string   | 否   | 否   | 表示意图的uri信息。                                          |
| paramMappings      | string   | 否   | 是   | 意图参数和uri信息的映射。与ArkTS-Dyn不同，ArkTS-Sta场景下的paramMappings字段为字符串类型，需赋值 [LinkIntentParamMapping](#linkintentparammapping)[]类型变量的名称。 |

示例：

```typescript
'use static'
import { RecordData } from '@ohos.base';
import { InsightIntentLink, LinkIntentParamMapping, LinkParamCategory } from '@kit.AbilityKit';

const playMusicParameters: Record<string, RecordData> = {
  'schema': 'http://json-schema.org/draft-07/schema#',
  'type': 'object',
  'title': 'Song Schema',
  'description': 'A schema for describing songs and their artists',
  'properties': {
    'songName': {
      'type': 'string',
      'description': 'The name of the song',
      'minLength': 1
    } as Record<string, RecordData>,
  } as Record<string, RecordData>,
  'required': ['songName'],
  'additionalProperties': false
};

const playMusicResult: Record<string, RecordData> = {
  'type': 'object',
  'propertyNames': {
    'enum': [
      'code',
      'result'
    ]
  } as Record<string, RecordData>,
  'required': [
    'code',
    'result'
  ],
  'properties': {
    'code': {
      'description': '执行结果码',
      'type': 'number'
    } as Record<string, RecordData>,
    'result': {}
  } as Record<string, RecordData>
};
const playMusicParamMappings: LinkIntentParamMapping[] = [
  {
    paramName: 'songName',
    paramMappingName: 'music',
    paramCategory: LinkParamCategory.LINK
  }
];
@InsightIntentLink({
  intentName: 'PlayMusic',
  domain: 'MusicDomain',
  intentVersion: '1.0.1',
  displayName: '播放歌曲',
  displayDescription: '播放音乐意图',
  icon: '$r("app.media.app_icon")', // $r表示本地图标，需要在资源目录中定义
  llmDescription: '支持传递歌曲名称，播放音乐',
  keywords: ['音乐播放', '播放歌曲', 'PlayMusic'],
  uri: 'https://www.example.com/music/',
  paramMappings: "playMusicParamMappings",
  parameters: "playMusicParameters",
  result: "playMusicResult"
})
export class ClassForLink {
  private _playback: string = 'intention_test';

  public set playback(value: string) {
    this._playback = value;
  }

  public get playback(): string {
    return this._playback;
  }

  constructor(playback: string) {
    this._playback = playback;
  }

  static Function1(playbackProgress: number, playback?: number): void {
    console.info(`Function1, playbackProgress: ${playbackProgress}.`);
  }
}
```



## @InsightIntentPage

使用该装饰器装饰当前应用的页面，可以将页面定义为意图，便于AI入口通过意图快速跳转到指定页面。

该装饰器仅支持ArkTS-Dyn模式，对应ArkTS-Sta模式接口见[@InsightIntentPage](#insightintentpage-1)。

> **说明**
>
> 该装饰器仅支持装饰struct页面。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API version 20开始，该接口支持在原子化服务中使用。

**ArkTS模式：** 此接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 20

**示例：**

```ts
import { InsightIntentPage } from '@kit.AbilityKit';

@Entry
@Component
@InsightIntentPage({
  intentName: 'SearchMusic',
  domain: 'MusicDomain',
  intentVersion: '1.0.1',
  displayName: '搜索歌曲',
  displayDescription: '搜索歌曲意图',
  schema: 'SearchMusic',
  uiAbility: 'Entry',
  pagePath: './ets/pages/Index',
  navigationId: '1',
  navDestinationName: 'PageOne',
})
struct Index {
  @State message: string = 'Hello World';

  build() {
    RelativeContainer() {
      Text(this.message)
        .id('HelloWorld')
        .fontSize(50)
        .fontWeight(FontWeight.Bold)
        .alignRules({
          center: { anchor: '__container__', align: VerticalAlign.Center },
          middle: { anchor: '__container__', align: HorizontalAlign.Center }
        })
    }
    .height('100%')
    .width('100%')
  }
}
```

## PageIntentDecoratorInfo

PageIntentDecoratorInfo继承自[IntentDecoratorInfo](#intentdecoratorinfo)，用于描述[@InsightIntentPage](#insightintentpage)装饰器支持的参数，例如目标页面的[navDestination](../apis-arkui/arkui-ts/ts-basic-components-navigation.md#navdestination10)名称。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API version 20开始，该接口支持在原子化服务中使用。

**ArkTS模式：** 此接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 20

**属性：**

| 名称               | 类型         | 只读       | 可选 | 说明                                                         |
| ------------------ | -------------| --------- | ---- | ------------------------------------------------------------ |
| uiAbility          | string       | 否           | 是   | 表示与意图绑定的UIAbility名称。                                  |
| pagePath           | string        | 否          | 否   | 表示与意图绑定的页面路径，该页面需要是一个实际存在的文件。 |
| navigationId       | string        | 否        | 是   | 表示与意图绑定的[Navigation](../apis-arkui/arkui-ts/ts-basic-components-navigation.md#navigation24)的id属性。 |
| navDestinationName | string         | 否       | 是   | 表示与意图绑定[navDestination](../apis-arkui/arkui-ts/ts-basic-components-navigation.md#navdestination10)的名称。 |
| permissions        | string[]       | 否       | 是   | 调用该意图所需的权限列表，为可选字段。该字段仅用于调用方查询或参考。系统不会自动校验这些权限。权限校验必须由意图提供方（服务端）实现。<br>**ArkTS-Dyn起始版本：** 26.1.0<br>**原子化服务API（仅ArkTS-Dyn）**：从API版本26.1.0开始，该接口支持在原子化服务中使用。 |

## @InsightIntentPage

使用该注解装饰当前应用的页面，可以将页面定义为意图，便于AI入口通过意图快速跳转到指定页面。

该注解仅支持ArkTS-Sta模式，对应ArkTS-Dyn模式接口见[@InsightIntentPage](#insightintentpage)。

> **说明**
>
> 该注解仅支持装饰struct页面。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS模式：** 此接口仅适用于ArkTS-Sta。

**ArkTS-Sta起始版本：** 26.0.0

**属性：**

> **说明：**
>
> 如果根据schema与intentVersion字段，在标准意图列表存在匹配的标准意图，系统会将intentName、domain、llmDescription、keywords、parameters、result字段均设置为标准意图的相应字段值。

| 名称               | 类型     | 只读 | 可选 | 说明                                                         |
| ------------------ | -------- | ---- | ---- | ------------------------------------------------------------ |
| intentName         | string   | 否   | 否   | 表示意图名称，是意图的唯一标识。                             |
| domain             | string   | 否   | 否   | 表示意图垂域，用于将意图按垂直领域分类（例如：视频、音乐、游戏），取值范围参见[各垂域的智慧分发特性列表](https://developer.huawei.com/consumer/cn/doc/service/intents-ai-distribution-characteristic-0000001901922213#section2656133582215)中的垂域字段。 |
| intentVersion      | string   | 否   | 否   | 表示意图版本号。当意图能力演进时，可通过版本号进行区分和管理。 |
| displayName        | string   | 否   | 否   | 表示显示给用户的意图名称。                                   |
| displayDescription | string   | 否   | 是   | 表示显示给用户的意图描述。                                   |
| schema             | string   | 否   | 是   | 表示接入的标准意图的名称。开发者[接入标准意图](../../application-models/insight-intent-definition.md#接入标准意图)时，需要配置该字段，[创建自定义意图](../../application-models/insight-intent-definition.md#创建自定义意图)时，无需配置该字段。标准意图列表参见[附录：标准意图接入规范](../../application-models/insight-intent-access-specifications.md)。 |
| icon               | string   | 否   | 是   | 表示意图图标，用于在AI入口显示。ArkTS-Sta为字符串类型，所以与ArkTS-Dyn写法存在部分差异：<br/>- 当表示图标读取网络资源时，赋值无差异，例如`https://www.example.com/music/`。<br/>- 当表示图标读取本地资源时，ArkTS-Dyn写法为`$r("app.media.app_icon")`、ArkTS-Sta写法为`'$r("app.media.app_icon")'`。 |
| llmDescription     | string   | 否   | 是   | 表示意图的功能，用于大型语言模型理解该意图。                 |
| keywords           | string[] | 否   | 是   | 表示意图的搜索关键字。                                       |
| permissions        | string[] | 否   | 是   | 调用该意图所需的权限列表，为可选字段。该字段仅用于调用方查询或参考。系统不会自动校验这些权限。权限校验必须由意图提供方（服务端）实现。<br>**ArkTS-Sta起始版本：** 26.1.0 |
| parameters         | string   | 否   | 是   | 表示意图参数的数据格式声明，用于意图调用时定义入参的数据格式。取值参见[各垂域意图Schema](https://developer.huawei.com/consumer/cn/doc/service/intents-schema-0000001901962713)。与ArkTS-Dyn不同，ArkTS-Sta场景下的parameters字段为字符串类型，需赋值`Record<string, RecordData>`类型变量的名称。 |
| result             | string   | 否   | 是   | 表示意图调用返回结果的数据格式声明，用于定义意图调用返回结果的数据格式。与ArkTS-Dyn不同，ArkTS-Sta场景下的result字段为字符串类型，需赋值`Record<string, RecordData>`类型变量的名称。 |
| uiAbility          | string   | 否   | 是   | 表示与意图绑定的UIAbility名称。                              |
| pagePath           | string   | 否   | 否   | 表示与意图绑定的页面路径，该页面需要是一个实际存在的文件。   |
| navigationId       | string   | 否   | 是   | 表示与意图绑定的[Navigation](../apis-arkui/arkui-ts/ts-basic-components-navigation.md)组件的id属性。 |
| navDestinationName | string   | 否   | 是   | 表示与意图绑定[navDestination](../apis-arkui/arkui-ts/ts-basic-components-navigation.md#navdestination10)组件的名称。 |

示例：

```typescript
'use static'
import { Entry, Text, Column, Component, Button, ClickEvent } from '@ohos.arkui.component'
import { State } from '@ohos.arkui.stateManagement'
import { RecordData } from '@ohos.base';
import { InsightIntentPage } from '@kit.AbilityKit'

@InsightIntentPage({
  intentName: 'SearchMusic',
  domain: 'MusicDomain',
  intentVersion: '1.0.1',
  displayName: '搜索歌曲',
  displayDescription: '搜索歌曲意图',
  schema: 'SearchMusic',
  uiAbility: 'Entry',
  pagePath: './ets/pages/Index',
  navigationId: '1',
  navDestinationName: 'PageOne'
})
@Entry
@Component
struct Index {
  @State message: string = 'Hello World';

  build() {
    Column(undefined) {
      Text('Hello World').fontSize(20)
      Button("sendExecuteResult").backgroundColor('#FFFF00FF')
        .onClick((e: ClickEvent) => {}).margin(5)
    }.height("100%")
    .width("100%")
  }
}
```

## @InsightIntentFunction

该装饰器与[@InsightIntentFunctionMethod](#insightintentfunctionmethod)装饰器必须组合使用。

使用该装饰器来装饰类，同时使用[@InsightIntentFunctionMethod](#insightintentfunctionmethod)装饰器来装饰类中的静态函数，可以将对应的静态函数定义为意图，便于AI入口能够快速执行此函数。

该装饰器仅支持ArkTS-Dyn模式，对应ArkTS-Sta模式接口见[@InsightIntentFunction](#insightintentfunction-1)。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API version 20开始，该接口支持在原子化服务中使用。

**ArkTS模式：** 此接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 20

## @InsightIntentFunctionMethod

该装饰器与[@InsightIntentFunction](#insightintentfunction)装饰器必须组合使用。

使用该装饰器来装饰类中的静态函数，同时使用[@InsightIntentFunction](#insightintentfunction)装饰器来装饰静态函数所属的类，可以将对应的静态函数定义为意图，便于AI入口能够快速执行此函数。

该装饰器仅支持ArkTS-Dyn模式，对应ArkTS-Sta模式接口见[@InsightIntentFunctionMethod](#insightintentfunctionmethod-1)。

> **说明**
>
> 静态方法所在的类需要通过export导出。
>
> 函数的参数名称、参数类型需要与意图定义的参数名称、参数类型保持一致。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API version 20开始，该接口支持在原子化服务中使用。

**ArkTS模式：** 此接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 20

**示例：**

```ts
import { InsightIntentFunction, InsightIntentFunctionMethod } from '@kit.AbilityKit';

@InsightIntentFunction()
export class ClassForFuncDemo {
  @InsightIntentFunctionMethod({
  intentName: 'GetWeather',
  domain: 'LifeDomain',
  intentVersion: '1.0.1',
  displayName: '查询天气',
  displayDescription: '显示天气信息',
  icon: $r('app.media.app_icon'), // $r表示本地图标，需要在资源目录中定义
  llmDescription: 'Get weather of a location',
  parameters: {
    '$schema': 'http://json-schema.org/draft-07/schema#',
    'type': 'object',
    'title': 'Weather Schema',
    'description': 'A schema for getting weather of a location',
    'properties': {
      'location': {
        'type': 'string',
        'description': 'The city and state, e.g. Hangzhou',
        'minLength': 1
      }
    },
    'required': ['location'],
    'additionalProperties': false
  }
})
  static getWeather(location: string): string {
    console.info(`location: ${location}`);
    return 'The current temperature in Hangzhou is 24℃';
  }
}
```

## FunctionIntentDecoratorInfo

[@InsightIntentFunctionMethod](#insightintentfunctionmethod)装饰器的参数类型，继承自[IntentDecoratorInfo](#intentdecoratorinfo)。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API version 20开始，该接口支持在原子化服务中使用。

| 名称               | 类型         | 只读       | 可选 | 说明                                                         |
| ------------------ | -------------| --------- | ---- | ------------------------------------------------------------ |
| permissions        | string[]       | 否       | 是   | 调用该意图所需的权限列表，为可选字段。该字段仅用于调用方查询或参考。系统不会自动校验这些权限。权限校验必须由意图提供方（服务端）实现。<br>**ArkTS-Dyn起始版本：** 26.1.0<br>**原子化服务API（仅ArkTS-Dyn）**：从API版本26.1.0开始，该接口支持在原子化服务中使用。 |
| cancellable        | boolean        | 否       | 是   | 声明当前意图是否支持取消执行，默认值为false。设置为true时，意图接入系统取消机制，支持由调用方主动取消，或因超时、资源受限由系统触发取消。此时，若目标静态方法的最后一个参数为[InsightIntentExecutionContext](./js-apis-app-ability-insightIntentExecutor.md#insightintentexecutioncontext)类型，框架会自动将其识别为可取消感知方法：该尾参不纳入意图参数Schema，框架在每次执行时自动注入上下文实例，方法内可通过注册[setOnCancelListener](./js-apis-app-ability-insightIntentExecutor.md#setoncancellistener)或轮询[isCancelled](./js-apis-app-ability-insightIntentExecutor.md#iscancelled)获取取消状态。未设置或设置为false时，意图不支持取消，框架也不会注入上下文实例。<br>**ArkTS-Dyn起始版本：** 26.1.0<br>**原子化服务API（仅ArkTS-Dyn）**：从API版本26.1.0开始，该接口支持在原子化服务中使用。 |

## @InsightIntentFunction

该注解与@InsightIntentFunctionMethod注解必须组合使用。

使用该注解来装饰类，同时使用@InsightIntentFunctionMethod注解来装饰类中的静态函数，可以将对应的静态函数定义为意图，便于AI入口能够快速执行此函数。

该注解仅支持ArkTS-Sta模式，对应ArkTS-Dyn模式接口见[@InsightIntentFunction](#insightintentfunction)。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS模式：** 此接口仅适用于ArkTS-Sta。

**ArkTS-Sta起始版本：** 26.0.0

## @InsightIntentFunctionMethod

该注解与@InsightIntentFunction注解必须组合使用。

使用该注解来装饰类中的静态函数，同时使用@InsightIntentFunction注解来装饰静态函数所属的类，可以将对应的静态函数定义为意图，便于AI入口能够快速执行此函数。

该注解仅支持ArkTS-Sta模式，对应ArkTS-Dyn模式接口见[@InsightIntentFunctionMethod](#insightintentfunction)。

> **说明**
>
> 静态方法所在的类需要通过export导出。
>
> 函数的参数名称、参数类型需要与意图定义的参数名称、参数类型保持一致。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS模式：** 此接口仅适用于ArkTS-Sta。

**ArkTS-Sta起始版本：** 26.0.0

**属性：**

> **说明：**
>
> 如果根据schema与intentVersion字段，在标准意图列表存在匹配的标准意图，系统会将intentName、domain、llmDescription、keywords、parameters、result字段均设置为标准意图的相应字段值。

| 名称               | 类型     | 只读 | 可选 | 说明                                                         |
| ------------------ | -------- | ---- | ---- | ------------------------------------------------------------ |
| intentName         | string   | 否   | 否   | 表示意图名称，是意图的唯一标识。                             |
| domain             | string   | 否   | 否   | 表示意图垂域，用于将意图按垂直领域分类（例如：视频、音乐、游戏），取值范围参见[各垂域的智慧分发特性列表](https://developer.huawei.com/consumer/cn/doc/service/intents-ai-distribution-characteristic-0000001901922213#section2656133582215)中的垂域字段。 |
| intentVersion      | string   | 否   | 否   | 表示意图版本号。当意图能力演进时，可通过版本号进行区分和管理。 |
| displayName        | string   | 否   | 否   | 表示显示给用户的意图名称。                                   |
| displayDescription | string   | 否   | 是   | 表示显示给用户的意图描述。                                   |
| schema             | string   | 否   | 是   | 表示接入的标准意图的名称。开发者[接入标准意图](../../application-models/insight-intent-definition.md#接入标准意图)时，需要配置该字段，[创建自定义意图](../../application-models/insight-intent-definition.md#创建自定义意图)时，无需配置该字段。标准意图列表参见[附录：标准意图接入规范](../../application-models/insight-intent-access-specifications.md)。 |
| icon               | string   | 否   | 是   | 表示意图图标，用于在AI入口显示。ArkTS-Sta为字符串类型，所以与ArkTS-Dyn写法存在部分差异：<br/>- 当表示图标读取网络资源时，赋值无差异，例如`https://www.example.com/music/`。<br/>- 当表示图标读取本地资源时，ArkTS-Dyn写法为`$r("app.media.app_icon")`、ArkTS-Sta写法为`'$r("app.media.app_icon")'`。 |
| llmDescription     | string   | 否   | 是   | 表示意图的功能，用于大型语言模型理解该意图。                 |
| keywords           | string[] | 否   | 是   | 表示意图的搜索关键字。                                       |
| permissions        | string[] | 否   | 是   | 调用该意图所需的权限列表，为可选字段。该字段仅用于调用方查询或参考。系统不会自动校验这些权限。权限校验必须由意图提供方（服务端）实现。<br>**ArkTS-Sta起始版本：** 26.1.0 |
| cancellable        | boolean  | 否   | 是   | 声明当前意图是否支持取消执行。设置为**true**时，意图接入系统取消机制，支持由调用方（通过insightIntentDriver的CancellationSignal）或系统（如超时、资源受限）触发取消。根据方法签名不同，框架提供以下两种处理方式：**方法可感知取消**：如果静态方法的最后一个参数声明为[InsightIntentExecutionContext](./js-apis-app-ability-insightIntentExecutor.md#insightintentexecutioncontext)类型，工具链不会将其纳入意图参数schema，而是在每次执行时自动注入上下文实例。开发者可以通过该实例监听取消事件（注册[setOnCancelListener](./js-apis-app-ability-insightIntentExecutor.md#setoncancellistener)）或主动查询取消状态（轮询[isCancelled](./js-apis-app-ability-insightIntentExecutor.md#iscancelled)），从而及时中断业务。**方法不感知取消**：如果未声明上述上下文参数，外部取消请求依然有效（取消完成后，execute()返回Promise会以错误码16000139拒绝），但方法内部不会收到通知，仍会继续执行直至结束（与入口意图的无参onExecute回退行为一致）。设置为**false**（默认值）时，意图不支持取消，框架也不会注入上下文实例。<br>**ArkTS-Sta起始版本：** 26.1.0 |
| parameters         | string   | 否   | 是   | 表示意图参数的数据格式声明，用于意图调用时定义入参的数据格式。取值参见[各垂域意图Schema](https://developer.huawei.com/consumer/cn/doc/service/intents-schema-0000001901962713)。与ArkTS-Dyn不同，ArkTS-Sta场景下的parameters字段为字符串类型，需赋值`Record<string, RecordData>`类型变量的名称。 |
| result             | string   | 否   | 是   | 表示意图调用返回结果的数据格式声明，用于定义意图调用返回结果的数据格式。与ArkTS-Dyn不同，ArkTS-Sta场景下的result字段为字符串类型，需赋值`Record<string, RecordData>`类型变量的名称。 |

示例：

```typescript
'use static'
import { RecordData } from '@ohos.base';
import { InsightIntentFunction, InsightIntentFunctionMethod } from '@kit.AbilityKit';

const GetWeather: Record<string, RecordData> = {
  'schema': 'http://json-schema.org/draft-07/schema#',
  'type': 'object',
  'title': 'Weather Schema',
  'description': 'A schema for get weather of an location',
  'properties': {
    'location': {
      'type': 'string',
      'description': 'The city and state, e.g. Hangzhou',
      'minLength': 1
    } as Record<string, RecordData>
  } as Record<string, RecordData>,
  'required': ['location'],
  'additionalProperties': false
};

@InsightIntentFunction()
export class ClassForInsightIntentFunction {
  @InsightIntentFunctionMethod({
    intentName: 'GetWeather',
    domain: 'LifeDomain',
    intentVersion: '1.0.1',
    displayName: '查询天气',
    displayDescription: '显示天气信息',
    icon: '$r("app.media.app_icon")', // $r表示本地图标，需要在资源目录中定义
    llmDescription: 'Get weather of an location',
    parameters: 'GetWeather001'
  })
  static getWeather(location: string): string {
    console.info(`location: ${location}`);
    return 'The current temperature in Hangzhou is 24℃';
  }
}

```

## @InsightIntentEntry

使用该装饰器装饰一个继承自[InsightIntentEntryExecutor](./js-apis-app-ability-InsightIntentEntryExecutor.md)的类，实现意图操作并配置意图依赖的Ability组件，便于AI入口拉起依赖的Ability组件时，执行对应的意图操作。该装饰器支持的参数参见[EntryIntentDecoratorInfo](#entryintentdecoratorinfo)。

该装饰器仅支持ArkTS-Dyn模式，对应ArkTS-Sta模式接口见[@InsightIntentEntry](#insightintententry-1)。

> **说明**
>
> - 如果使用该装饰器接入标准意图，必须实现标准意图JSON Schema中定义的所有必选参数且类型匹配。
> - 如果创建自定义意图，必须实现parameters字段中定义的所有必选参数且类型匹配。
> - 被装饰的类需要使用export default导出。类的属性仅支持基础类型或意图实体，返回值仅支持意图实体。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API version 20开始，该接口支持在原子化服务中使用。

**ArkTS模式：** 此接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 20

**示例：**

```ts
import { insightIntent, InsightIntentEntry, InsightIntentEntryExecutor } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const LOG_TAG: string = 'testTag-EntryIntent';

// 使用@InsightIntentEntry装饰器定义意图
@InsightIntentEntry({
  intentName: 'PlayMusic',
  domain: 'MusicDomain',
  intentVersion: '1.0.1',
  displayName: '播放歌曲',
  displayDescription: '播放音乐意图',
  icon: $r('app.media.app_icon'), // $r表示本地图标，需要在资源目录中定义
  llmDescription: '支持传递歌曲名称，播放音乐',
  keywords: ['音乐播放', '播放歌曲', 'PlayMusic'],
  abilityName: 'EntryAbility',
  executeMode: [insightIntent.ExecuteMode.UI_ABILITY_FOREGROUND],
  parameters: {
    '$schema': 'http://json-schema.org/draft-07/schema#',
    'type': 'object',
    'title': 'Song Schema',
    'description': 'A schema for describing songs and their artists',
    'properties': {
      'songName': {
        'type': 'string',
        'description': 'The name of the song',
        'minLength': 1
      }
    },
    'required': ['songName']
  }
})
export default class PlayMusicDemo extends InsightIntentEntryExecutor<string> {
  songName: string = '';

  onExecute(): Promise<insightIntent.IntentResult<string>> {
    hilog.info(0x0000, LOG_TAG, 'PlayMusicDemo executeMode %{public}s', JSON.stringify(this.executeMode));
    hilog.info(0x0000, LOG_TAG, '%{public}s', JSON.stringify(this));
    // 创建LocalStorage实例，用于在页面间传递参数
    let storage = new LocalStorage();
    // 将歌曲名称保存到LocalStorage中，供目标页面读取
    storage.setOrCreate('songName', this.songName);
    // 根据executeMode参数的不同情况，提供不同拉起PlayMusicPage页面的方式。
    if (this.executeMode == insightIntent.ExecuteMode.UI_ABILITY_FOREGROUND) {
      this.windowStage?.loadContent('pages/PlayMusicPage', storage);
    } else if (this.executeMode == insightIntent.ExecuteMode.UI_EXTENSION_ABILITY) {
      this.uiExtensionSession?.loadContent('pages/PlayMusicPage', storage);
    }
    // 定义意图的执行结果
    let result: insightIntent.IntentResult<string> = {
      code: 123,
      result: 'result'
    }
    hilog.error(0x0000, LOG_TAG, `Failed to execute PlayMusicDemo. Code: ${result.code}, message: ${result.result}`);
    // 以Promise.reject的方式返回意图执行失败结果
    return Promise.reject(result);
  }
}
```

## EntryIntentDecoratorInfo

EntryIntentDecoratorInfo继承自[IntentDecoratorInfo](#intentdecoratorinfo)，用于描述[@InsightIntentEntry](#insightintententry)装饰器支持的参数。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API version 20开始，该接口支持在原子化服务中使用。

**ArkTS模式：** 此接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 20

**属性：**

| 名称               | 类型         | 只读       | 可选 | 说明                                                         |
| ------------------ | -------------| --------- | ---- | ------------------------------------------------------------ |
| abilityName        | string       | 否        | 否   | 表示与意图绑定的Ability名称。                                  |
| executeMode        | [insightIntent.ExecuteMode](./js-apis-app-ability-insightIntent.md#executemode)[]| 否        | 否   | 表示意图调用执行模式。即拉起绑定的Ability时支持的执行模式。 |
| permissions        | string[]       | 否       | 是   | 调用该意图所需的权限列表，为可选字段。该字段仅用于调用方查询或参考。系统不会自动校验这些权限。权限校验必须由意图提供方（服务端）实现。<br>**ArkTS-Dyn起始版本：** 26.1.0<br>**原子化服务API（仅ArkTS-Dyn）**：从API版本26.1.0开始，该接口支持在原子化服务中使用。 |
| cancellable        | boolean        | 否       | 是   | 声明当前意图是否支持取消执行，默认值为false。设置为**true**时，意图接入系统取消机制，支持由调用方（通过CancellationSignal）或系统（如超时、资源受限）触发取消。框架在每次执行时，会调用子类带[InsightIntentExecutionContext](./js-apis-app-ability-insightIntentExecutor.md#insightintentexecutioncontext)参数的onExecute重载方法并传入上下文实例。未设置或设置为**false**时，意图不支持取消，框架直接调用无参的onExecute入口方法。<br>**ArkTS-Dyn起始版本：** 26.1.0<br>**原子化服务API（仅ArkTS-Dyn）**：从API版本26.1.0开始，该接口支持在原子化服务中使用。 |

## @InsightIntentEntry

使用该注解装饰一个继承自[InsightIntentEntryExecutor](./js-apis-app-ability-InsightIntentEntryExecutor.md)的类，实现意图操作并配置意图依赖的Ability组件，便于AI入口拉起依赖的Ability组件时，执行对应的意图操作。

该注解仅支持ArkTS-Sta模式，对应ArkTS-Dyn模式接口见[@InsightIntentEntry](#insightintententry)。

> **说明**
>
> - 如果使用该装饰器接入标准意图，必须实现标准意图Json Schema中定义的所有必选参数且类型匹配。
> - 如果创建自定义意图，必须实现parameters字段中定义的所有必选参数且类型匹配。
> - 被装饰的类需要使用export default导出。类的属性仅支持基础类型或意图实体，返回值仅支持意图实体。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS模式：** 此接口仅适用于ArkTS-Sta。

**ArkTS-Sta起始版本：** 26.0.0

**属性：**

> **说明：**
>
> 如果根据schema与intentVersion字段，在标准意图列表存在匹配的标准意图，系统会将intentName、domain、llmDescription、keywords、parameters、result字段均设置为标准意图的相应字段值。

| 名称               | 类型                                                         | 只读 | 可选 | 说明                                                         |
| ------------------ | ------------------------------------------------------------ | ---- | ---- | ------------------------------------------------------------ |
| intentName         | string                                                       | 否   | 否   | 表示意图名称，是意图的唯一标识。                             |
| domain             | string                                                       | 否   | 否   | 表示意图垂域，用于将意图按垂直领域分类（例如：视频、音乐、游戏），取值范围参见[各垂域的智慧分发特性列表](https://developer.huawei.com/consumer/cn/doc/service/intents-ai-distribution-characteristic-0000001901922213#section2656133582215)中的垂域字段。 |
| intentVersion      | string                                                       | 否   | 否   | 表示意图版本号。当意图能力演进时，可通过版本号进行区分和管理。 |
| displayName        | string                                                       | 否   | 否   | 表示显示给用户的意图名称。                                   |
| displayDescription | string                                                       | 否   | 是   | 表示显示给用户的意图描述。                                   |
| schema             | string                                                       | 否   | 是   | 表示接入的标准意图的名称。开发者[接入标准意图](../../application-models/insight-intent-definition.md#接入标准意图)时，需要配置该字段，[创建自定义意图](../../application-models/insight-intent-definition.md#创建自定义意图)时，无需配置该字段。标准意图列表参见[附录：标准意图接入规范](../../application-models/insight-intent-access-specifications.md)。 |
| icon               | string                                                       | 否   | 是   | 表示意图图标，用于在AI入口显示。ArkTS-Sta为字符串类型，所以与ArkTS-Dyn写法存在部分差异：<br/>- 当表示图标读取网络资源时，赋值无差异，例如`https://www.example.com/music/`。<br/>- 当表示图标读取本地资源时，ArkTS-Dyn写法为`$r("app.media.app_icon")`、ArkTS-Sta写法为`'$r("app.media.app_icon")'`。 |
| llmDescription     | string                                                       | 否   | 是   | 表示意图的功能，用于大型语言模型理解该意图。                 |
| keywords           | string[]                                                     | 否   | 是   | 表示意图的搜索关键字。                                       |
| permissions        | string[] | 否   | 是   | 调用该意图所需的权限列表，为可选字段。该字段仅用于调用方查询或参考。系统不会自动校验这些权限。权限校验必须由意图提供方（服务端）实现。<br>**ArkTS-Sta起始版本：** 26.1.0 |
| cancellable        | boolean  | 否   | 是   | 声明当前意图是否支持取消执行。设置为**true**时，意图接入系统取消机制，支持由调用方（通过InsightIntentDriver的CancellationSignal）或系统（如超时、资源受限）触发取消。框架在每次执行时，会调用子类中带有[InsightIntentExecutionContext](./js-apis-app-ability-insightIntentExecutor.md#insightintentexecutioncontext)参数的onExecute重载方法，并传入执行上下文实例。设置为**false**（默认值）时，意图不支持取消，框架会直接调用无参的onExecute入口方法。<br>**ArkTS-Sta起始版本：** 26.1.0 |
| parameters         | string                                                       | 否   | 是   | 表示意图参数的数据格式声明，用于意图调用时定义入参的数据格式。取值参见[各垂域意图Schema](https://developer.huawei.com/consumer/cn/doc/service/intents-schema-0000001901962713)。与ArkTS-Dyn不同，ArkTS-Sta场景下的parameters字段为字符串类型，需赋值`Record<string, RecordData>`类型变量的名称。 |
| result             | string                                                       | 否   | 是   | 表示意图调用返回结果的数据格式声明，用于定义意图调用返回结果的数据格式。与ArkTS-Dyn不同，ArkTS-Sta场景下的result字段为字符串类型，需赋值`Record<string, RecordData>`类型变量的名称。 |
| abilityName        | string                                                       | 否   | 否   | 表示与意图绑定的Ability名称。                                |
| executeMode        | [insightIntent.ExecuteMode](./js-apis-app-ability-insightIntent.md#executemode)[] | 否   | 否   | 表示意图调用执行模式。即拉起绑定的Ability时支持的执行模式。  |

示例：

```typescript
'use static'

import { insightIntent, InsightIntentEntry, InsightIntentEntryExecutor } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { RecordData } from '@kit.BasicServicesKit';
import { BusinessError } from '@ohos.base';

const LOG_TAG: string = 'testTag-EntryIntent';

const parametersValue: Record<string, RecordData> = {
  'schema': 'http://json-schema.org/draft-07/schema#',
  'type': 'object',
  'title': 'Song Schema',
  'description': 'A schema for describing songs and their artists',
  'properties': {
    'songName': {
      'type': 'string',
      'description': 'The name of the song',
      'minLength': 1
    } as Record<string, RecordData>,
  } as Record<string, RecordData>,
  'required': ['songName']
}

// 使用@InsightIntentEntry装饰器定义意图
@InsightIntentEntry({
  intentName: 'PlayMusicEntry',
  domain: 'MusicDomain',
  intentVersion: '1.0.1',
  displayName: '播放歌曲',
  displayDescription: '播放音乐意图-entry',
  icon: '$r("app.media.app_icon")', // $r表示本地图标，需要在资源目录中定义
  llmDescription: '支持传递歌曲名称，播放音乐',
  keywords: ['音乐播放', '播放歌曲', 'PlayMusic'],
  abilityName: 'EntryAbility',
  executeMode: [insightIntent.ExecuteMode.UI_ABILITY_FOREGROUND],
  parameters: "parametersValue"
})
export default class PlayMusicDemo extends InsightIntentEntryExecutor<string> {
  songName: string = '';

  onExecute(): Promise<insightIntent.IntentResult<string>> {
     hilog.info(0x0000, LOG_TAG, 'PlayMusicDemo executeMode %{public}s', JSON.stringify(this.executeMode));
     hilog.info(0x0000, LOG_TAG, '%{public}s', JSON.stringify(this));
     let storage = new LocalStorage();
     storage.setOrCreate('songName', this.songName);
     // 根据executeMode参数的不同情况，提供不同拉起PlayMusicPage页面的方式。
     if (this.executeMode == insightIntent.ExecuteMode.UI_ABILITY_FOREGROUND) {
       this.windowStage?.loadContent('pages/PlayMusicPage', storage);
     } else if (this.executeMode == insightIntent.ExecuteMode.UI_EXTENSION_ABILITY) {
       this.uiExtensionSession?.loadContent('pages/PlayMusicPage', storage);
     }
     // 定义意图的执行结果
     let result: insightIntent.IntentResult<string> = {
       code: 123,
       result: 'result'
     }
     hilog.info(0x0000, LOG_TAG, 'PlayMusicDemo return %{public}s', JSON.stringify(result));
     // 以Promise的方式返回意图执行结果
     return Promise.reject(result);
   }
}
```

## @InsightIntentForm

使用该装饰器装饰[FormExtensionAbility](../apis-form-kit/js-apis-app-form-formExtensionAbility.md)并配置FormExtensionAbility绑定的卡片名称，便于AI入口通过意图添加卡片。该装饰器支持的参数参见[FormIntentDecoratorInfo](#formintentdecoratorinfo)。

该装饰器仅支持ArkTS-Dyn模式，对应ArkTS-Sta模式接口见[@InsightIntentForm](#insightintentform-1)。

> **说明**
>
> 卡片名称定义的要求参见[卡片配置](../../form/arkts-ui-widget-configuration.md#卡片配置)。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API version 20开始，该接口支持在原子化服务中使用。

**ArkTS模式：** 此接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 20

**示例：**

```ts
import { formBindingData, FormExtensionAbility } from '@kit.FormKit';
import { Want, InsightIntentForm } from '@kit.AbilityKit';

// 使用@InsightIntentForm装饰器将该FormExtensionAbility名为widget的卡片定义为意图
@InsightIntentForm({
  intentName: 'PlayMusic',
  domain: 'MusicDomain',
  intentVersion: '1.0.1',
  displayName: '播放歌曲',
  displayDescription: '播放音乐意图',
  icon: $r('app.media.app_icon'), // $r表示本地图标，需要在资源目录中定义
  llmDescription: '支持传递歌曲名称，播放音乐',
  keywords: ['音乐播放', '播放歌曲', 'PlayMusic'],
  parameters: {
    '$schema': 'http://json-schema.org/draft-07/schema#',
    'type': 'object',
    'title': 'Song Schema',
    'description': 'A schema for describing songs and their artists',
    'properties': {
      'songName': {
        'type': 'string',
        'description': 'The name of the song',
        'minLength': 1
      },
      'artist': {
        'type': 'object',
        'description': 'Information about the artist',
        'properties': {
          'country': {
            'type': 'string',
            'description': 'The artist\'s country of origin',
            'default': 'zh'
          },
          'city': {
            'type': 'object',
            'description': 'The artist\'s city of origin'
          },
          'name': {
            'type': 'string',
            'description': 'The name of the artist',
            'minLength': 1
          }
        },
        'required': ['name']
      }
    },
    'required': ['songName']
  },
  formName: 'widget'
})
export default class EntryFormAbility extends FormExtensionAbility {
  songName: string = '';

  onAddForm(want: Want) {
    // 该方法被调用时，将返回FormBindingData对象
    let formData = '';
    return formBindingData.createFormBindingData(formData);
  }
}
```

## FormIntentDecoratorInfo

FormIntentDecoratorInfo继承自[IntentDecoratorInfo](#intentdecoratorinfo)，用于描述[@InsightIntentForm](#insightintentform)装饰器支持的参数。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API version 20开始，该接口支持在原子化服务中使用。

**ArkTS模式：** 此接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 20

**属性：**

| 名称               | 类型         | 只读       | 可选 | 说明                                                         |
| ------------------ | -------------| --------- | ---- | ------------------------------------------------------------ |
| formName        | string       | 否        | 否   | 表示FormExtensionAbility绑定的卡片名称。                                  |

## @InsightIntentForm

使用该注解装饰[FormExtensionAbility](../apis-form-kit/js-apis-app-form-formExtensionAbility.md)并配置FormExtensionAbility绑定的卡片名称，便于AI入口通过意图添加卡片。

该注解仅支持ArkTS-Sta模式，对应ArkTS-Dyn模式接口见[@InsightIntentForm](#insightintentform)。

> **说明**
>
> 卡片名称定义的要求参见[卡片配置](../../form/arkts-ui-widget-configuration.md#卡片配置)。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS模式：** 此接口仅适用于ArkTS-Sta。

**ArkTS-Sta起始版本：** 26.0.0

**属性：**

> **说明：**
>
> 如果根据schema与intentVersion字段，在标准意图列表存在匹配的标准意图，系统会将intentName、domain、llmDescription、keywords、parameters、result字段均设置为标准意图的相应字段值。

| 名称               | 类型     | 只读 | 可选 | 说明                                                         |
| ------------------ | -------- | ---- | ---- | ------------------------------------------------------------ |
| intentName         | string   | 否   | 否   | 表示意图名称，是意图的唯一标识。                             |
| domain             | string   | 否   | 否   | 表示意图垂域，用于将意图按垂直领域分类（例如：视频、音乐、游戏），取值范围参见[各垂域的智慧分发特性列表](https://developer.huawei.com/consumer/cn/doc/service/intents-ai-distribution-characteristic-0000001901922213#section2656133582215)中的垂域字段。 |
| intentVersion      | string   | 否   | 否   | 表示意图版本号。当意图能力演进时，可通过版本号进行区分和管理。 |
| displayName        | string   | 否   | 否   | 表示显示给用户的意图名称。                                   |
| displayDescription | string   | 否   | 是   | 表示显示给用户的意图描述。                                   |
| schema             | string   | 否   | 是   | 表示接入的标准意图的名称。开发者[接入标准意图](../../application-models/insight-intent-definition.md#接入标准意图)时，需要配置该字段，[创建自定义意图](../../application-models/insight-intent-definition.md#创建自定义意图)时，无需配置该字段。标准意图列表参见[附录：标准意图接入规范](../../application-models/insight-intent-access-specifications.md)。 |
| icon               | string   | 否   | 是   | 表示意图图标，用于在AI入口显示。ArkTS-Sta为字符串类型，所以与ArkTS-Dyn写法存在部分差异：<br/>- 当表示图标读取网络资源时，赋值无差异，例如`https://www.example.com/music/`。<br/>- 当表示图标读取本地资源时，ArkTS-Dyn写法为`$r("app.media.app_icon")`、ArkTS-Sta写法为`'$r("app.media.app_icon")'`。 |
| llmDescription     | string   | 否   | 是   | 表示意图的功能，用于大型语言模型理解该意图。                 |
| keywords           | string[] | 否   | 是   | 表示意图的搜索关键字。                                       |
| parameters         | string   | 否   | 是   | 表示意图参数的数据格式声明，用于意图调用时定义入参的数据格式。取值参见[各垂域意图Schema](https://developer.huawei.com/consumer/cn/doc/service/intents-schema-0000001901962713)。与ArkTS-Dyn不同，ArkTS-Sta场景下的parameters字段为字符串类型，需赋值`Record<string, RecordData>`类型变量的名称。 |
| result             | string   | 否   | 是   | 表示意图调用返回结果的数据格式声明，用于定义意图调用返回结果的数据格式。与ArkTS-Dyn不同，ArkTS-Sta场景下的result字段为字符串类型，需赋值`Record<string, RecordData>`类型变量的名称。 |
| formName           | string   | 否   | 否   | 表示FormExtensionAbility绑定的卡片名称。                     |

示例：

```typescript
'use static'
import UIAbility from '@ohos.app.ability.UIAbility';
import { RecordData } from '@ohos.base';
import { insightIntent, Want, InsightIntentForm } from '@kit.AbilityKit';
import { formBindingData, FormExtensionAbility } from '@kit.FormKit';

const parametersValue: Record<string, RecordData> = {
  'schema': 'http://json-schema.org/draft-07/schema#',
  'type': 'object',
  'title': 'Song Schema',
  'description': 'A schema for describing songs and their artists',
  'properties': {
    'songName': {
      'type': 'string',
      'description': 'The name of the song',
      'minLength': 1
    } as Record<string, RecordData>,
     'artist': {
       'type': 'object',
       'description': 'Information about the artist',
       'properties': {
         'country': {
           'type': 'string',
           'description': 'The artist\'s country of origin',
           'default': 'zh'
         } as Record<string, RecordData>,
         'city': {
           'type': 'object',
           'description': 'The artist\' city of origin'
         } as Record<string, RecordData>,
         'name': {
           'type': 'string',
           'description': 'The name of the artist',
           'minLength': 1
         } as Record<string, RecordData>,
       }as Record<string, RecordData>,
      'required': ['name']
    }as Record<string, RecordData>,
  } as Record<string, RecordData>,
  'required': ['songName']
}

@InsightIntentForm({
  intentName: 'PlayMusicForm',
  domain: 'MusicDomain',
  intentVersion: '1.0.1',
  displayName: '播放歌曲',
  displayDescription: '播放音乐意图',
  icon: '$r("app.media.app_icon")', // $r表示本地图标，需要在资源目录中定义
  llmDescription: '支持传递歌曲名称，播放音乐',
  keywords: ['音乐播放', '播放歌曲', 'PlayMusic'],
  parameters: "parametersValue",
  formName: 'widget'
})

export default class EntryFormAbility extends FormExtensionAbility {
  songName: string = '';
  onAddForm(want: Want) {
    // 该方法被调用时，将返回FormBindingData对象
    let formData = '';
    return formBindingData.createFormBindingData(formData);
  }
}
```

## @InsightIntentEntity

使用该装饰器装饰一个继承自[IntentEntity](./js-apis-app-ability-insightIntent.md#intententity20)的类，可将该类定义为意图实体，用于传递意图调用时所需的参数。该装饰器支持的参数参见[IntentEntityDecoratorInfo](#intententitydecoratorinfo)。

该装饰器仅支持ArkTS-Dyn模式，对应ArkTS-Sta模式接口见[@InsightIntentEntity](#insightintententity-1)。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API version 20开始，该接口支持在原子化服务中使用。

**ArkTS模式：** 此接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 20

**示例：**

```ts
import { insightIntent, InsightIntentEntity } from '@kit.AbilityKit';

@InsightIntentEntity({
  entityCategory: 'artist entity category',
  parameters: {
    '$id': '/schemas/ArtistClassDef',
    'type': 'object',
    'description': 'Information about the artist',
    'properties': {
      'country': {
        'type': 'string',
        'description': 'The artist\'s country of origin',
        'default': 'zh'
      },
      'city': {
        'type': 'string',
        'description': 'The artist\'s city of origin'
      },
      'name': {
        'type': 'string',
        'description': 'The name of the artist',
        'minLength': 1
      }
    },
    'required': ['name']
  }
})
export class ArtistClassDef implements insightIntent.IntentEntity {
  entityId: string = 'id';
  name: string = '';
}
```

## IntentEntityDecoratorInfo

用于描述[@InsightIntentEntity](#insightintententity)装饰器支持的参数。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API（仅ArkTS-Dyn）**：从API version 20开始，该接口支持在原子化服务中使用。

**ArkTS模式：** 此接口仅适用于ArkTS-Dyn。

**ArkTS-Dyn起始版本：** 20

**属性：**

| 名称               | 类型         | 只读       | 可选 | 说明                                                         |
| ------------------ | -------------| --------- | ---- | ------------------------------------------------------------ |
| entityCategory        | string       | 否        | 否   | 表示意图实体类别，用于对意图实体进行归类。                   |
| parameters        | Record\<string, Object> | 否        | 是   | 表示意图实体的数据格式声明。用于定义意图实体的数据格式。 |
| supportedQueryProperties        | string[] | 否        | 是   | 表示意图实体支持查询的属性列表。列表中的属性名必须在parameters中定义。<br>**起始版本：** 26.0.0<br>**原子化服务API（仅ArkTS-Dyn）**：从API版本26.0.0开始，该接口支持在原子化服务中使用。 |

## @InsightIntentEntity

使用该注解装饰一个继承自[IntentEntity](./js-apis-app-ability-insightIntent.md#intententity20)的类，可将该类定义为意图实体，用于传递意图调用时所需的参数。

该注解仅支持ArkTS-Sta模式，对应ArkTS-Dyn模式接口见[@InsightIntentEntity](#insightintententity)。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS模式：** 此接口仅适用于ArkTS-Sta。

**ArkTS-Sta起始版本：** 26.0.0

**属性：**

| 名称                     | 类型                   | 只读 | 可选 | 说明                                                         |
| ------------------------ | ---------------------- | ---- | ---- | ------------------------------------------------------------ |
| entityCategory           | string                 | 否   | 否   | 表示意图实体类别。可以基于意图实体类别对意图实体进行归类     |
| parameters               | string | 否   | 是   | 表示意图参数的数据格式声明，用于意图调用时定义入参的数据格式。取值参见[各垂域意图Schema](https://developer.huawei.com/consumer/cn/doc/service/intents-schema-0000001901962713)。与ArkTS-Dyn不同，ArkTS-Sta场景下的parameters字段为字符串类型，需赋值`Record<string, RecordData>`类型变量的名称。 |
| supportedQueryProperties | string[]               | 否   | 是   | 表示意图实体支持查询的属性列表。列表中的属性名必须在parameters中定义。 |

ArkTS-Sta示例：

```typescript
'use static'

import { insightIntent, InsightIntentEntity } from '@kit.AbilityKit';
import { RecordData } from '@kit.BasicServicesKit';

const entityParameters = {
  '$id': '/schemas/ArtistClassDef',
  'type': 'object',
  'description': 'Information about the artist',
  'properties': {
    'country': {
      'type': 'string',
      'description': 'The artist\'s country of origin',
      'default': 'zh'
    } as Record<string, RecordData>,
    'city': {
      'type': 'string',
      'description': 'The artist\'s city of origin'
    } as Record<string, RecordData>,
    'name': {
      'type': 'string',
      'description': 'The name of the artist',
      'minLength': 1
    } as Record<string, RecordData>
  } as Record<string, RecordData>,
  'required': ['name']
} as Record<string, RecordData>

@InsightIntentEntity({
  entityCategory: 'artist entity category',
  parameters: 'entityParameters'
})
export class ArtistClassDef implements insightIntent.IntentEntity {
  entityId: string = 'id';
  name: string = '';
}
```

