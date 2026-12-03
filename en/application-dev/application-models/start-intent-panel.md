# Overview of Starting an Application of the Specified Type

<!--Kit: Ability Kit-->
<!--Subsystem: AGC-->
<!--Owner: @liusu23-->
<!--Designer: @xukeke-->
<!--Tester: @lusq-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=163c0089d720b70381fe8f1246a00002090340f4 translatedAt=2026-12-01T03:55:17.719Z pushedAt=2026-12-03T03:01:09.048Z nl=1 -->

This topic describes how to implement application redirection by specifying an application type instead of a specific application. The following methods are available:

- [Launching a Vertical Application Selection Box Through the startAbilityByType API](#launching-a-vertical-application-selection-box-through-the-startabilitybytype-api): Call the startAbilityByType API to launch the corresponding vertical application selection box (currently supporting navigation, finance, email, flight, and express delivery applications). The selection box displays the integrated vertical applications, and the user selects the target application to open.
- [Using mailto to Redirect to an Email Application](#using-mailto-to-redirect-to-an-email-application): The mailto protocol allows for the creation of hyperlinks linked to email addresses, enabling users to swiftly navigate to their email applications from hyperlinks present within websites or applications.
- [Using startAbility to Open a File](#using-startability-to-open-a-file): You can call the **startAbility** API to open a file of a specific type.

## Launching a Vertical Application Selection Box Through the startAbilityByType API

### Working Principles
You can call the **startAbilityByType** API with a specific service type, such as navigation, finance, or email, to launch the corresponding vertical application selection box.

- If a matching application exists among the applications installed on the current device, the selection box displays the integrated vertical applications. The user can select one to open the specified application and fulfill the corresponding intent.

    ![](./figures/process-start-intent-panel.png)

- If no matching application exists among the applications installed on the current device, the system automatically displays a dialog box to notify the user that no related application is available (the following figure uses a navigation application match failure as an example). No adaptation is required from the developer.

    ![](./figures/process-start-navigation-panel-no-apps.png)

This method provides the caller with unified, secure, and trusted target applications while reducing the integration cost for the caller.

### Matching Rules

The [UIAbilityContext.startAbilityByType](../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md#startabilitybytype11) and [UIExtensionContentSession.startAbilityByType](../reference/apis-ability-kit/js-apis-app-ability-uiExtensionContentSession.md#startabilitybytype11) APIs support launching a vertical application selection box based on the service type. The caller can launch the corresponding vertical application selection box by specifying the service type. The selection box displays the integrated vertical applications.


Based on the **type** and **wantParams.sceneType** values passed in the **startAbilityByType** API, the system matches the target application that declares the corresponding [linkFeature](../quick-start/module-configuration-file.md#skills) in the **module.json5** file based on the following mappings.


| Function| Caller Application (Input Parameter of startAbilityByType) |  Target Application (Value of linkFeature in the Configuration File)|
| ------------ | ------------ |   ------------ |
| Route planning|- type: navigation<br> - wantParams.sceneType: 1| RoutePlan |
|Navigation|- type: navigation<br> - wantParams.sceneType: 2| Navigation|
|Place search|- type: navigation<br> - wantParams.sceneType: 3| PlaceSearch|
| Location details feature |- type: navigation <br/> - wantParams.sceneType: 4 | DetailLocation |
|Transfer|- type: finance<br> - wantParams.sceneType: 1|Transfer|
|Credit card repayment|- type: finance<br> - wantParams.sceneType: 2|CreditCardRepayment|
|Email writing|- type: mail<br> - wantParams.sceneType: 1|ComposeMail|
|Query flights by flight number|- type: flight<br> - wantParams.sceneType: 1|QueryByFlightNo|
|Query flights based on origin and destination|- type: flight<br> - wantParams.sceneType: 2|QueryByLocation|
|Express delivery query|- type: express<br> - wantParams.sceneType: 1|QueryExpress|

## Using mailto to Redirect to an Email Application

You can create hyperlinks that link to email addresses through mailto, so that users can easily access email clients by touching the hyperlinks present within websites or applications. For details, see [Using mailto to Start an Email Application](start-email-apps-by-mailto.md).

## Using startAbility to Open a File

You can call the **startAbility** API to search for an installed application that meets the requirements to open a specific type of file. For details, see [Using startAbility to Start a File Application](file-processing-apps-startup.md).










