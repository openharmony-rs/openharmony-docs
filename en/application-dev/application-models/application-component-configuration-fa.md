# Application- or Component-Level Configuration (FA Model)
<!--Kit: Ability Kit-->
<!--Subsystem: BundleManager-->
<!--Owner: @wanghang904-->
<!--Designer: @hanfeng6-->
<!--Tester: @memghaiyang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=eb20b7ff435396b55331bb9ebecd46664f4d40d4 translatedAt=2026-12-01T03:28:09.618Z pushedAt=2026-12-02T08:07:19.477Z nl=1 -->


During application development, you must configure tags to identify an application, such as the bundle name and application icon. This topic describes some key tags.


## Configuring the Bundle Name

The bundle name is specified by the **bundleName** field under **app** in the **config.json** file. This field identifies an application and must be globally unique. The bundle name can contain only letters, digits, underscores (_), and periods (.). It must start with a letter. It is a string with 7 to 127 bytes of a reverse domain name, for example, **com.example.myapplication**. It is recommended that the first part is the top-level domain **"com"**, and the second part is the vendor or individual name, which can be of multiple levels. For details about the configuration, see [app](../quick-start/app-structure.md).

## Configuring Icons and Labels

Icons and labels are usually configured together. There are four types: application icon, application label, entry icon, and entry label.

The application icon and application label are used to identify an application, and they are usually displayed on the application screen. Example scenarios are as follows:
* Application list in Settings
* Applications with permissions granted in the privacy management screen
* Notification messages displayed in the status bar


The entry icon and entry label are displayed on the device's home screen after an application is installed. The entry icon is specific to a PageAbility. Only one entry icon and entry label can be configured for an application. If there are multiple entry abilities, only the entry icon and entry label configured for the mainAbility in the entry HAP take effect. After you touch the entry icon, the corresponding PageAbility page is displayed. Example scenarios are as follows:
* Applications displayed on the device's home screen
* Applications displayed in the recent task list

### Configuring the Application Icon and Application Label
The [FA model](ability-terminology.md#fa-model) does not support direct configuration of application icons and application labels. Instead, the icon and label of a PageAbility that meet the rules are used as the application icon and application label. If multiple PageAbilities address this condition, the icon and label of the first candidate PageAbility is used as the application icon and application label.

### Configuring the Entry Icon and Entry Label

1. Configuring the Entry Icon and Entry Label

   The entry icon and entry label of the FA model are the icon and label configured for a Page-type Ability.

   For the icon and label configuration of PageAbility, refer to [PageAbility Component Configuration](pageability-configuration.md). Configure the following under the abilities tag in the config.json file:
     * Configure the icon field, whose value is the index of the resource file. The icon must be placed in the resource file configured in DevEco Studio, with the path /resources/base/media. Example value: $media:ability_icon.
     * Configure the label field, whose value is the index of the resource file and identifies the name displayed to the user for the Ability. The value can be the Ability name or the resource index of the name to support multiple languages.

   If, in the skills attribute of this PageAbility, the value of actions contains "action.system.home" and the value of entities contains "entity.system.home", the icon and label of this Ability are also used as the icon and label of the application. If multiple Abilities comply with the condition, the icon and label of the Ability that appears first are used as the icon and label of the application. For the icon and label configuration, refer to [abilities label description](../quick-start/module-structure.md).

   ```json
   {
     "module": {
       "abilities": [
         {
           "skills": [
             {
               "entities": [
                 "entity.system.home"
               ],
               "actions": [
                 "action.system.home"
               ]
             }
           ],
           "orientation": "unspecified",
           "formsEnabled": false,
           "name": ".MainAbility",
           "srcLanguage": "ets",
           "srcPath": "MainAbility",
           "icon": "$media:icon",
           "description": "$string:MainAbility_desc",
           "label": "$string:MainAbility_label",
           "type": "page",
           "visible": true,
           "launchType": "singleton"
         }
       ]
     }
   }
   ```

2. Entry Icon and Label Control Rules

   The system strictly controls applications without icons to prevent malicious applications from deliberately configuring no entry icon, which would make it impossible for users to find the location of the software and uninstall the application, thereby ensuring the security of user terminal devices to a certain extent.

   If an application does need to hide its entry icon, configure the AllowAppDesktopIconHide application privilege<!--Del-->. For the specific configuration method, refer to [Application Privilege Configuration Guide](../../device-dev/subsystems/subsys-app-privilege-config-guide.md)<!--DelEnd-->. The detailed display rules for the entry icon and entry label are as follows.

   * The HAP contains a PageAbility.
    * The entry icon is set in the abilities tag of the config.json configuration file.
      * The application does not have the privilege to hide icon.
        * The system uses the icon configured for the PageAbility as the entry icon and displays it on the home screen. When the user clicks the icon, the page navigates to the home page of the PageAbility.
        * The system uses the label configured for the PageAbility as the entry label and displays it on the home screen. If no label is configured, the system uses the bundleName of the application as the entry label and displays it on the home screen.
      * The application has the privilege to hide icon.
        * The application information is not returned during the home screen application query, and the corresponding entry icon and label are not displayed on the home screen.
    * The entry icon is not set in the abilities tag of the config.json configuration file.
      * The application does not have the privilege to hide icon.
        * The system uses the icon in the system resource as the entry icon and displays it on the home screen. When the user clicks the icon, the page navigates to the corresponding application details page in application management.
        * The system uses the label configured for the PageAbility as the entry label and displays it on the home screen. If no label is configured, the system uses the bundleName of the application as the entry label and displays it on the home screen.
      * The application has the privilege to hide icon.
        * The application information is not returned when the home screen queries the information, and the entry icon and entry label of the application are not displayed on the home screen.

   * The HAP does not contain PageAbility.
    * The application does not have the privilege to hide the icon.
      * The system uses the icon in the system resource as the entry icon and displays it on the home screen. When the user clicks the icon, the page jumps to the corresponding application details page in application management.
      * The system uses the application's bundleName as the entry label and displays it on the home screen.
    * The application has the privilege to hide its icon.
      * The home screen application query does not return the application information, and the corresponding entry icon and label are not displayed on the home screen.

## Configuring Application Version Declaration

To declare the application version, set the **version** field under **app** in the **config.json** file to specify the version number, version name, and earliest compatible version number. For details, see [Internal Structure of the version Attribute](../quick-start/app-structure.md#internal-structure-of-the-version-attribute).

## Configuring Device Types Supported by the Module

To configure the device types supported by the module, set the **deviceType** field in the **config.json** file. If a certain device type is added to **deviceType**, the module can run on that device. For details, see [deviceType Attribute](../quick-start/module-structure.md#devicetype-attribute).

## Configuring the Component Permission

To request component permissions, set the **reqPermissions** field under **module** in the **config.json** file. This field declares the name of the permission to request, the reason for requesting the permission, and the scenario where the permission is used. For details, see [Internal Structure of the reqPermissions Attribute](../quick-start/module-structure.md#internal-structure-of-the-reqpermissions-attribute).