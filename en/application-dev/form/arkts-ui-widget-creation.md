# Creating an ArkTS Widget
<!--Kit: Form Kit-->
<!--Subsystem: Ability-->
<!--Owner: @Qian-Win-->
<!--Designer: @cx983299475-->
<!--Tester: @mahailong123456-->
<!--Adviser: @HelloShuo-->
<!-- md-trans-meta sourceCommit=a08d450b4f575e3d4749ddeef9dd32275ec0a19e translatedAt=2026-08-26T04:44:21.363Z pushedAt=2026-08-28T08:39:20.507Z -->

You can create an ArkTS widget package in three ways. Choose a method based on the target API version.

Method 1: Create a shared package. For details, see [Creating a Shared Package](./arkts-ui-widget-creation.md#method-1-creating-a-shared-package). The widget UI and application code are in the same module, and the final compilation product is in the same HAP.

Method 2: Create a standalone package. For details, see [Creating a Standalone Package](./arkts-ui-widget-creation.md#method-2-creating-a-standalone-package). The widget UI and application code are in different modules, and the final compilation products are in separate widget and application packages. This method is supported since API version 20.

Method 3: Create a HAR package. For details, see [Creating a HAR Package](./arkts-ui-widget-creation.md#method-3-creating-a-har-package). The widget UI and backend (FormExtensionAbility) are both encapsulated in a HAR (Harmony Archive, a static shared package). The host application only depends on the HAR and does not declare the widget. The final widget build artifacts are merged into the host HAP. This method is suitable for encapsulating widget capabilities in an SDK for reuse by multiple applications and is supported since API version 26.1.0.

After an ArkTS widget is created, you can preview the widget in real time during development. For details, see [Previewing a Service Widget](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/ide-service-widget#section18171652015).
## Method 1: Creating a Shared Package
**1. Create a project.**<br>
In DevEco Studio, create an application or atomic service project. Both types of projects support widget creation. For details about how to create a project, see [Creating a Project](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/ide-create-new-project).<br>

![WidgetCreateProject](figures/creating-an-application-project.png)
>**NOTE**
>
> The UI may be different in DevEco Studio of a different version.

**2. Create a widget.**<br>
In an existing application project, right-click to create an ArkTS widget. The procedure is as follows:

- Right-click the **entry** directory and choose **New** > **Service Widget** > **Dynamic Widget** from the shortcut menu. In a project using the stage model of API version 10 or later, you can directly create dynamic widgets or static widgets through the **Service Widget** menu. After a widget is created, you can modify the widget type by setting the **isDynamic** parameter in the [form_config.json file](arkts-ui-widget-configuration.md#fields-in-configuration-file) of the widget. If **isDynamic** is left empty or set to **true**, the widget is a [dynamic widget](./arkts-form-overview.md#dynamic-widget). If **isDynamic** is set to **false**, the widget is a [static widget](./arkts-form-overview.md#static-widget). After the static widget and dynamic widget are switched, the user interaction implementation needs to be modified. For details, see [Dynamic Widget](./arkts-form-overview.md#dynamic-widget) and [Static Widget](./arkts-form-overview.md#static-widget) in ArkTS widget overview.<br>
   ![WidgetProjectCreate1](figures/creating-a-widget-in-a-shared-hap_1.png)

- Select a template and click **Next**.<br>
   ![WidgetProjectCreate2](figures/creating-a-widget-in-a-shared-hap_2.png)

- Set **Language** to **ArkTS**, **Support dimension** to the desired widget size, and **Default dimension** to the default widget dimension. Then click **Finish** to create an ArkTS widget. You can refer to or modify the widget dimension in the [form_config.json](arkts-ui-widget-configuration.md#fields-in-configuration-file) file.<br>
   ![WidgetProjectCreate3](figures/creating-a-widget-in-a-shared-hap_3.png)

   You are advised to name the widget based on the actual scenario. After an ArkTS widget is created, the following widget-related files are automatically added to the project directory: **EntryFormAbility.ets** (widget lifecycle management file), **WidgetCard.ets** (widget page file), and **form_config.json** (widget configuration file). You can enter the widget configuration information and click **Finish**.<br>
   ![WidgetProjectView](figures/widget-directory-structure-in-the-same-hap.png)
## Method 2: Creating a Standalone Package
**1. Create a project.**<br>
The procedure is the same as that in [Method 1](#method-1-creating-a-shared-package). Follow step 1 for creating a shared package.<br>

**2. Create a widget.**<br>
- Right-click the **entry** directory and choose **New** > **Service Widget** > **Dynamic Widget(Standalone)** from the shortcut menu. On the **Service Widget** menu, you can directly select **Dynamic Widget(standalone)** or **Static Widget(standalone)** to create a standalone package. After a widget is created, you can modify the widget type by setting the **isDynamic** parameter in the [form_config.json file](arkts-ui-widget-configuration.md#fields-in-configuration-file) of the widget. If **isDynamic** is left empty or set to **true**, the widget is a [dynamic widget](./arkts-form-overview.md#dynamic-widget). If **isDynamic** is set to **false**, the widget is a [static widget](./arkts-form-overview.md#static-widget). After the static widget and dynamic widget are switched, the user interaction implementation needs to be modified. For details, see [Dynamic Widget](./arkts-form-overview.md#dynamic-widget) and [Static Widget](./arkts-form-overview.md#static-widget) in ArkTS widget overview.<br>
![WidgetProjectCreate2](figures/creating-a-widget-in-a-standalone-package_1.png)
- Select a template and click **Next**.<br>
![WidgetProjectCreate2](figures/creating-a-widget-in-a-shared-hap_2.png)
- You can enter the widget configuration information and click **Finish**. After the widget is created, the entry package contains the application and widget backend capabilities, and the library package contains the widget UI capabilities. In the `module.json5` configuration file of the entry module, the `formWidgetModule` field must be associated with the library module; conversely, the `formExtensionModule` field in the `module.json5` of the library module must be linked to the entry module. This mutual association ensures the widget package and application bundle are properly connected. After the creation is complete, the configuration file is automatically generated and configured. You can also configure the file according to [widget configuration files](./arkts-ui-widget-configuration.md).<br>
![WidgetProjectCreate2](figures/creating-a-widget-in-a-standalone-package_3.png)
## Method 3: Creating a HAR Package
>**NOTE**
>
> Compared with creating a shared package, creating a HAR package requires additional steps to create a HAR module, copy the build artifact, and configure the host application's dependency. There are five steps in total.

**1. Create a project.**<br>
The procedure is the same as that in [Method 1](#method-1-creating-a-shared-package). Follow step 1 for creating a shared package.<br>

**2. Create a HAR module.**<br>
Create a **library** directory in the project root directory. Right-click the directory and choose **New** > **Module** > **Static Library**. Enter a **Module name** (for example, **formhar**) and click **Finish** to create the HAR module in the **library** directory. For details about how to create a HAR module, see [Developing a Static Shared Package](https://developer.huawei.com/consumer/en/doc/doccenter-deveco-studio/ide-har).<br>

![WidgetCreateProject](figures/creating-a-widget-in-a-har-package_1.png)

![WidgetCreateProject](figures/creating-a-widget-in-a-har-package_2.png)

![WidgetCreateProject](figures/creating-a-widget-in-a-har-package_3.png)

**3. Create a widget.**<br>
Right-click the HAR module directory and choose **New** > **Service Widget** > **Dynamic Widget** or **Static Widget**. After a widget is created, you can modify the widget type by setting the **isDynamic** parameter in the [form_config.json file](arkts-ui-widget-configuration.md#fields-in-configuration-file) of the widget. For details, see [Dynamic Widget](./arkts-form-overview.md#dynamic-widget) and [Static Widget](./arkts-form-overview.md#static-widget). Follow [Method 1](#method-1-creating-a-shared-package) to select a template, **Language**, and **Support dimension**, and enter the widget configuration information.<br>

![WidgetCreateProject](figures/creating-a-widget-in-a-har-package_4.png)

![WidgetCreateProject](figures/creating-a-widget-in-a-har-package_5.png)

**4. Build the HAR and copy the build artifact.**<br>
Select the HAR module and choose **Build** > **Make Module 'formhar'** to build it. Here, **formhar** is the HAR module name specified in **Module name** in step 2. The build artifact is the **formhar.har** file in the HAR module's **build/default/outputs/default/** directory. Copy it to the **library** directory in the project root directory, alongside the **formhar** module, so that its path is **library/formhar.har**.<br>

![WidgetCreateProject](figures/creating-a-widget-in-a-har-package_6.png)

**5. Use the HAR in the host application.**<br>
In the host module's **oh-package.json5** file, add the HAR as a dependency using the **dependencies** field, as shown below.<br>

```json5
{
  "name": "entry",
  "version": "1.0.0",
  "dependencies": {
    "formhar": "file:../library/formhar.har"
  }
}
```

Here, **formhar** is the HAR module name, and **file:../library/formhar.har** is the path of the copied HAR file relative to the host module.<br>

In the host module's **build-profile.json5** file, specify the HAR name in the **dependenciesFormHar** field, as shown below.<br>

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

You do not need to declare **extensionAbilities** of type **form** or **form_config.json** in the host's **module.json5** file. The HAR provides all widget-related configurations.<br>
## Project Structure
### Shared Package Project Structure
**Figure 1** ArkTS widget project directory and related modules<br>
![WidgetModules](figures/WidgetModules.png)
- [FormExtensionAbility](../reference/apis-form-kit/js-apis-app-form-formExtensionAbility.md): provides lifecycle callbacks invoked when a widget is created, destroyed, or updated.

- [FormExtensionContext](../reference/apis-form-kit/js-apis-inner-application-formExtensionContext.md): provides context for FormExtensionAbilities. You can use the APIs of this module to start FormExtensionAbilities.

- [formProvider](../reference/apis-form-kit/js-apis-app-form-formProvider.md): provides capabilities such as obtaining widget information, updating widgets, and setting the widget update time.

- [formInfo](../reference/apis-form-kit/js-apis-app-form-formInfo.md): provides types and enums related to the widget information and state.

- [formBindingData](../reference/apis-form-kit/js-apis-app-form-formBindingData.md): provides APIs for widget data binding. You can use the APIs to create a **FormBindingData** object and obtain related information.

- [Page layout (WidgetCard.ets)](arkts-ui-widget-page-overview.md): provides the widget UI development capability based on ArkUI.
   - [General capabilities of ArkTS widgets](arkts-ui-widget-page-overview.md#page-capabilities-supported-by-arkts-widgets): provide components, attributes, and APIs that can be used in ArkTS widgets.
   - [Capabilities exclusive to ArkTS widgets](arkts-ui-widget-event-overview.md): include the **postCardAction** API used for interaction between the widget internal and the provider application and can be called only in the widget.

- [Widget configuration](arkts-ui-widget-configuration.md): includes FormExtensionAbility configuration and widget configuration.
   - Configure the FormExtensionAbility information under **extensionAbilities** in the [module.json5 file](../quick-start/module-configuration-file.md).
   - Configure **WidgetCard.ets** in the [form_config.json](arkts-ui-widget-configuration.md#fields-in-configuration-file) file under the **resources/base/profile/** directory.

### Standalone Package Project Structure
If a widget is created using a standalone widget package or a shared widget package, the project structure is different but the generated files are the same.<br>
**Figure 2** Project directory of a standalone widget package<br>
![WidgetModules](figures/directory-of-a-standalone-widget-package.png)<br>
>**NOTE**
>
> The application package and widget package in a standalone widget package are two independent modules. Therefore, you need to ensure that the application package and widget package installed at the same time have the same version number.

### HAR Package Project Structure
Widgets created using a HAR package have the same files as those created using a shared package; only the module containing the files differs. The widget lifecycle management file (**EntryFormAbility.ets**), widget page file (**WidgetCard.ets**), and widget configuration file (**form_config.json**) are all in the HAR module (for example, **formhar**). After the build, the copied **formhar.har** file is stored in the **library** directory alongside the HAR module.<br>
**Figure 3** Project directory of a HAR widget package<br>
![HAR widget package directory structure](figures/directory-of-a-har-widget-package.png)<br>
>**NOTE**
>
> When a HAR package is used, the host application only depends on the HAR and does not create or declare widgets. During compilation, the toolchain merges the widget code, resources, and configurations in the HAR into the host HAP.
