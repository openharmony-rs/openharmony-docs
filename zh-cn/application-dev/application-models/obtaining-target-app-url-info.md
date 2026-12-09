---
kits: ["Ability Kit / 程序框架服务"]
description: "介绍在使用openLink拉起目标应用前，如何通过hdc、bm、aa等工具获取目标应用的bundleName和URL配置信息并拼接完整链接，提供Deep Linking拉起的完整调试验证流程。"
keywords: [目标应用URL, Deep Linking, openLink, skills配置, uri拼接]
doctype: guide
status: active
---
# 获取目标应用的URL信息

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @hanchen45; @Luobniz21-->
<!--Designer: @ccllee1-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->

## 场景介绍

开发者在使用[UIAbilityContext.openLink()](../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md#openlink12)接口拉起目标应用时，需要传入目标应用的URL信息。本章节主要介绍如何获取目标应用的URL信息。

假设目标应用的UIAbility的[module.json5](../quick-start/module-configuration-file.md)配置信息如下：

```json5
{
  "name": "EntryAbility",
  "srcEntry": "./ets/entryability/EntryAbility.ets",
  "icon": "$media:layered_image",
  "label": "$string:EntryAbility_label",
  // ···
  "skills": [
    {
      "uris": [
        {
          "scheme": "appurl",
          "host": "www.example.com",
          "path": "path1"
          // ...
        }
      ],
      "domainVerify": false,
    }
    // ...
  ]
}
```

## 环境要求

开发者需要先获取[hdc工具](../dfx/hdc.md)。

## 操作步骤

1. 使用[bm工具](../tools/bm-tool.md)获取目标应用的bundleName。

    1. 获取当前设备上所有已安装应用的bundleName，保存结果。

        ```bash
        hdc shell bm dump -a
        ```

    2. 安装目标应用。

    3. 再次获取当前设备上所有已安装应用的bundleName，并与之前保存的结果进行对比。

        新增的bundleName即为目标应用包名，本例中假设为`com.example.myapplication`。

2. 根据bundleName获取目标应用的`Mission ID`。

    1. 使用[aa工具](../tools/aa-tool.md)，获取目标应用的abilityName。

        ```bash
        hdc shell "aa dump -l | grep com.example.myapplication"
        ```

    2. 通过查看输出中的`Mission ID`部分，获取abilityName即为`EntryAbility`。

        ```bash
        # 执行结果
        Mission ID #48  mission name #[#com.example.myapplication:entry:EntryAbility] lockedStat#0 mission affinity #[]
              app name [com.example.myapplication]
              bundle name [com.example.myapplication]
        ```

3. 根据bundleName获取应用的uris信息。

    1. 使用bm工具，获取应用的完整配置信息，包括abilities、skills、uris等配置。
    
        ```bash
        hdc shell bm dump -n com.example.myapplication
        ```

    2. 通过查看输出中`name`为`EntryAbility`下方的`skills`部分，获取应用支持的URL Scheme配置。

        ```json5
        // 输出示例（skills部分）：
        // ...
        {
          "name": "EntryAbility",
          // ...
          "skills": [
            {
              "actions": [
                "ohos.want.action.viewData"
              ],
              "domainVerify": false,
              "entities": [
                "entity.system.browsable"
              ],
              "permissions": [],
              "uris": [
                {
                  "host": "www.example.com",
                  "linkFeature": "",
                  "maxFileSupported": 0,
                  "path": "path1",
                  "pathRegex": "",
                  "pathStartWith": "",
                  "port": "",
                  "scheme": "appurl",
                  "type": "",
                  "utd": ""
                }
              ]
            }
          ]
        }
        ```

4. 根据获取到的配置信息拼接生成URL信息。

    URL格式如下：

    ```txt
    scheme://host:port/path
    ```

    以目标应用为例，其URL构成如下：

    | 配置项 | 值 |
    |--------|---|
    | scheme | `appurl` |
    | host | `www.example.com` |
    | port | 未指定（可选） |
    | path | `path1` |

    根据上述参数，拼接得到的完整URL为：

    ```txt
    appurl://www.example.com/path1
    ```

    > **说明：**
    >
    > - 不同应用的bundleName和URL配置可能因版本不同而有所变化。
    > - 建议在实际使用前，通过hdc命令确认目标应用的最新配置信息。
    > - 如果应用未配置skills中的uris字段，则不支持通过Deep Linking方式拉起。

5. 使用Deep Linking方式拉起目标应用。

    以下为通过[UIAbilityContext.openLink()](../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md#openlink12)接口拉起目标应用的完整示例。

    > **说明：**
    >
    > - URL配置验证：在使用目标应用的URL之前，务必验证其正确性，避免因URL错误导致拉起失败。
    >
    > - 应用安装检测：在拉起目标应用前，建议先检测应用是否已安装。

   <!-- @[Deep_Linking](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/ObtainingTargetAppUrlInfo/entry/src/main/ets/pages/Index.ets) --> 
    
    ``` TypeScript
    import { common } from '@kit.AbilityKit'
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    
    @Entry
    @Component
    struct SpecifiedPage {
    
      build() {
        Row() {
          Column() {
            Button("拉起目标应用")
              .onClick(() => {
                let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
                let link: string = 'appurl://www.example.com/path1';
    
                context.openLink(link, { appLinkingOnly: false })
                  .then(() => {
                    hilog.info(0x0000, 'testTag', `Succeeded in opening link.`);
                  })
                  .catch((error: BusinessError) => {
                    hilog.error(0x0000, 'testTag', `Failed to open link, code: ${error.code}, message: ${error.message}`);
                  });
              })
          }
          .width('100%')
        }
        .height('100%')
      }
    }
    ```

6. 调试验证。

    安装并启动拉起方应用后，点击"拉起目标应用"按钮即可拉起目标应用，演示效果如下：

    **图1** 拉起目标应用演示

    ![obtaining-target-app-url-info](figures/obtaining-target-app-url-info.gif) 

