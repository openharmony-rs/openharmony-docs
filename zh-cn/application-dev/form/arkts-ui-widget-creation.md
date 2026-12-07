# 创建ArkTS卡片
<!--Kit: Form Kit-->
<!--Subsystem: Ability-->
<!--Owner: @Qian-Win-->
<!--Designer: @cx983299475-->
<!--Tester: @mahailong123456-->
<!--Adviser: @HelloShuo-->
ArkTS卡片有三种创建卡片包的方式。开发者需结合目标 API 版本选择合适的方式。

方式一：卡片和应用共包方式，操作步骤请参考[共包方式创建卡片](./arkts-ui-widget-creation.md#方式一共包方式创建卡片)，此时卡片UI和应用代码在一个module内，最终编译产物也在同一个HAP包内。

方式二：独立卡片包方式，操作步骤请参考[独立包方式创建卡片](./arkts-ui-widget-creation.md#方式二独立包方式创建卡片)，此时卡片UI和应用代码在不同module内，最终编译产物分为卡片包和应用包。从API version 20开始支持。

方式三：HAR包方式，操作步骤请参考[HAR包方式创建卡片](./arkts-ui-widget-creation.md#方式三har包方式创建卡片)，此时卡片UI和卡片后端（FormExtensionAbility）均封装在HAR（Harmony Archive，静态共享包）内，宿主应用仅依赖该HAR、不声明卡片，最终卡片产物合并进宿主HAP，适用于将卡片能力封装为SDK供多个应用复用。从API版本26.1.0开始支持。

ArkTS卡片创建完成，在开发卡片过程中，支持对卡片进行[实时预览](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-service-widget#section18171652015)。
## 方式一：共包方式创建卡片
**1. 新建工程** <br>
在DevEco Studio中，选择创建Application或Atomic Service工程，这两种都支持创建卡片。工程创建指导具体请参考[创建一个新的工程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-create-new-project)。<br>

![WidgetCreateProject](figures/创建应用工程.png)
>**说明：** 
>
> 基于不同版本的DevEco Studio，请以实际界面为准。

**2. 新建卡片** <br>
在已有的应用工程中，右键新建ArkTS卡片，具体操作如下。

- 选中entry目录单击右键选择【New】->【Service Widget】->【Dynamic Widget】。在API 10及以上 Stage模型的工程中，开发者可通过Service Widget菜单直接选择创建动态卡片（Dynamic Widget）或静态卡片（Static Widget）。创建卡片后，也可在卡片的[form_config.json配置文件](arkts-ui-widget-configuration.md#配置文件字段说明)中，通过isDynamic参数修改卡片类型：isDynamic置空或赋值为"true"，则该卡片为[动态卡片](./arkts-form-overview.md#动态卡片)；isDynamic赋值为"false"，则该卡片为[静态卡片](./arkts-form-overview.md#静态卡片)。静态卡片和动态卡片切换之后用户交互实现也需要修改，具体参考ArkTS卡片概述中的[动态卡片](./arkts-form-overview.md#动态卡片)和[静态卡片](./arkts-form-overview.md#静态卡片)。<br>
   ![WidgetProjectCreate1](figures/创建共hap包卡片_1.png)

- 选择模板后，点击【Next】。<br>
   ![WidgetProjectCreate2](figures/创建共hap包卡片_2.png)

- 在选择卡片的开发语言类型（Language）时，选择ArkTS选项。选择卡片支持的外观规格（Support dimension）时，选择期望的卡片尺寸，然后选择默认的外观规格（Default dimension），最后点击"Finish"，即可完成ArkTS卡片创建。详细的卡片外观规格可参考[form_config.json](arkts-ui-widget-configuration.md#配置文件字段说明)配置文件，后续也可以在form_config.json配置文件中修改卡片规格。<br>
   ![WidgetProjectCreate3](figures/创建共hap包卡片_3.png)

   建议根据实际使用场景命名卡片名称，ArkTS卡片创建完成后，工程中会新增如下卡片相关文件：卡片生命周期管理文件（EntryFormAbility.ets）、卡片页面文件（WidgetCard.ets）和卡片配置文件（form_config.json）。填写卡片配置之后点击【Finish】。<br>
   ![WidgetProjectView](figures/共hap包卡片目录结构.png)
## 方式二：独立包方式创建卡片
**1. 新建工程**<br>
新建工程操作与[方式一](#方式一共包方式创建卡片)相同，请参考共包方式操作步骤1。<br>

**2. 新建卡片**<br>
- 选中entry目录单击右键选择【New】->【Service Widget】->【Dynamic Widget(Standalone)】。在Service Widget菜单可直接选择创建独立包的动态卡片（Dynamic Widget(standalone)）或静态卡片（Static Widget(standalone)）。创建服务卡片后，也可以在卡片的[form_config.json配置文件](arkts-ui-widget-configuration.md#配置文件字段说明)中，通过isDynamic参数修改卡片类型：isDynamic置空或赋值为"true"，则该卡片为[动态卡片](./arkts-form-overview.md#动态卡片)；isDynamic赋值为"false"，则该卡片为[静态卡片](./arkts-form-overview.md#静态卡片)。静态卡片和动态卡片切换之后用户交互实现也需要修改，具体参考ArkTS卡片概述中的[动态卡片](./arkts-form-overview.md#动态卡片)和[静态卡片](./arkts-form-overview.md#静态卡片)。<br>
![WidgetProjectCreate2](figures/独立包卡片创建_1.png)
- 选择模板后，点击【Next】。<br>
![WidgetProjectCreate2](figures/创建共hap包卡片_2.png)
- 填写卡片配置之后点击【Finish】。卡片创建成功后，entry包中包含应用和卡片后端能力；library包中包含卡片UI侧能力。entry模块下的`module.json5`配置文件中的`formWidgetModule`字段需关联library模块，library模块下的`module.json5`配置文件中的`formExtensionModule`字段需关联entry模块，以实现卡片包和应用包相互关联。创建完成后，会自动生成配置文件并配置，后续也可以按照[卡片配置文件](./arkts-ui-widget-configuration.md)修改配置。<br>
![WidgetProjectCreate2](figures/创建独立卡片包卡片_3.png)
## 方式三：HAR包方式创建卡片
>**说明：**
>
> HAR包方式相较于共包方式，需额外完成HAR模块创建、构建产物拷贝和宿主依赖配置，共5个步骤。

**1. 新建工程**<br>
新建工程操作与[方式一](#方式一共包方式创建卡片)相同，请参考共包方式操作步骤1。<br>

**2. 新建HAR模块**<br>
在工程根目录下创建library目录，右键该目录选择【New】->【Module】->【Static Library】，填写Module name（如formhar），点击【Finish】完成HAR模块创建，模块位于library目录下。HAR模块创建的详细指导请参考[开发静态共享包](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-har)。<br>

![WidgetCreateProject](figures/HAR包卡片创建_1.png)

![WidgetCreateProject](figures/HAR包卡片创建_2.png)

![WidgetCreateProject](figures/HAR包卡片创建_3.png)

**3. 新建卡片**<br>
选中HAR模块目录单击右键选择【New】->【Service Widget】->【Dynamic Widget】或【Static Widget】。创建卡片后，也可在卡片的[form_config.json配置文件](arkts-ui-widget-configuration.md#配置文件字段说明)中，通过isDynamic参数修改卡片类型，具体参考[动态卡片](./arkts-form-overview.md#动态卡片)和[静态卡片](./arkts-form-overview.md#静态卡片)。后续选择模板、开发语言类型（Language）、外观规格（Support dimension）及填写卡片配置的操作与[方式一](#方式一共包方式创建卡片)相同。<br>

![WidgetCreateProject](figures/HAR包卡片创建_4.png)

![WidgetCreateProject](figures/HAR包卡片创建_5.png)

**4. 构建HAR并拷贝产物**<br>
选中HAR模块，选择【Build】->【Make Module 'formhar'】（formhar为HAR模块名称，与步骤2中填写的Module name一致）完成构建。产物为HAR模块`build/default/outputs/default/`目录下的`formhar.har`文件，将其拷贝到工程根目录的library目录下（与formhar模块同级），即`library/formhar.har`。<br>

![WidgetCreateProject](figures/HAR包卡片创建_6.png)

**5. 宿主应用消费HAR**<br>
在宿主模块的oh-package.json5文件中，通过dependencies字段依赖该HAR，示例如下。<br>

```json5
{
  "name": "entry",
  "version": "1.0.0",
  "dependencies": {
    "formhar": "file:../library/formhar.har"
  }
}
```

其中，`formhar`为HAR模块名称，`file:../library/formhar.har`为拷贝后HAR文件相对于宿主模块的路径。<br>

在宿主模块的build-profile.json5文件中，通过`dependenciesFormHar`字段配置HAR名称，示例如下。<br>

```json5
{
  "apiType": "stageMode",
  "dependenciesFormHar": [
    "formhar"
  ],
  "targets": [
    {
      "name": "default"
    }
  ]
}
```

宿主的module.json5配置文件中无需声明form类型的extensionAbilities和form_config.json，卡片相关配置均由HAR提供。<br>
## 工程结构介绍
### 共包方式工程结构
**图1** ArkTS卡片工程目录、相关模块<br>
![WidgetModules](figures/WidgetModules.png)
- [FormExtensionAbility](../reference/apis-form-kit/js-apis-app-form-formExtensionAbility.md)：卡片扩展模块，提供卡片创建、销毁、刷新等生命周期回调。

- [FormExtensionContext](../reference/apis-form-kit/js-apis-inner-application-formExtensionContext.md)：FormExtensionAbility的上下文环境，提供FormExtensionAbility具有的接口和能力。

- [formProvider](../reference/apis-form-kit/js-apis-app-form-formProvider.md)：提供了获取卡片信息、更新卡片、设置卡片更新时间等能力。

- [formInfo](../reference/apis-form-kit/js-apis-app-form-formInfo.md)：提供了卡片信息和状态等相关类型和枚举。

- [formBindingData](../reference/apis-form-kit/js-apis-app-form-formBindingData.md)：提供卡片数据绑定的能力，包括FormBindingData对象的创建、相关信息的描述。

- [页面布局（WidgetCard.ets）](arkts-ui-widget-page-overview.md)：基于ArkUI提供卡片UI开发能力。
   - [ArkTS卡片通用能力](arkts-ui-widget-page-overview.md#arkts卡片支持的页面能力)：提供了能在ArkTS卡片中使用的组件、属性和API。
   - [ArkTS卡片特有能力](arkts-ui-widget-event-overview.md)：postCardAction用于卡片内部和提供方应用间的交互，仅在卡片中可以调用。

- [卡片配置](arkts-ui-widget-configuration.md)：包含FormExtensionAbility的配置和卡片的配置。
   - 在[module.json5配置文件](../quick-start/module-configuration-file.md)中的extensionAbilities标签下，配置FormExtensionAbility相关信息。
   - 在resources/base/profile/目录下的[form_config.json](arkts-ui-widget-configuration.md#配置文件字段说明)配置文件中，配置卡片（WidgetCard.ets）相关信息。

### 独立包方式工程结构
独立卡片包与共包方式创建卡片，仅工程结构存在差异，生成的文件是一致的。<br>
**图2** 独立卡片包工程目录。<br>
![WidgetModules](figures/独立包卡片目录结构.png)<br>
>**说明：**
>
> 独立卡片包中应用包和卡片包为2个独立模块，因此需要关注同时安装的应用包和卡片包版本号一致。

### HAR包方式工程结构
HAR包方式与共包方式创建的卡片文件一致，仅文件所在模块不同：卡片生命周期管理文件（EntryFormAbility.ets）、卡片页面文件（WidgetCard.ets）和卡片配置文件（form_config.json）均位于HAR模块（如formhar）内，构建后拷贝的`formhar.har`与HAR模块同级存放于library目录下。<br>
**图3** HAR包卡片工程目录。<br>
![HAR包卡片目录结构](figures/HAR包卡片目录结构.png)<br>
>**说明：**
>
> HAR包方式中，宿主应用仅依赖HAR，不创建、不声明卡片；编译时工具链将HAR中的卡片代码、资源与配置合并进宿主HAP。
