# Overview of Application Redirection

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @hanchen45-->
<!--Designer: @ccllee1-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=4bad8126d6f63924da12d96cf1b3dfae2cb11cb2 translatedAt=2026-12-01T03:45:47.377Z pushedAt=2026-12-03T02:29:26.779Z nl=1 -->

Application redirection enables users to jump from one application to another to transfer data or perform a specific action. It improves the convenience and smoothness of user interactions.

## Use Cases
Application redirection is widely used in social media sharing and marketing promotions. Examples are as follows:

- **Social media sharing**: In social apps, sharing links like location details, food recommendations, shopping deals, or game invites allows for a quick redirection to the relevant navigation, food, shopping, or gaming applications through these links.
- **Marketing promotions**: On platforms like video applications, social media applications, and web browsers, embedding links to applications being promoted (presented as text, widgets, or videos) enables users to navigate directly to specific pages within the target application. Additionally, including these promotional links in SMS messages or emails allows users to access specific pages within the target application directly through the provided links.


## Two Types of Application Redirection


- [Starting a Specified Application](app-startup-overview.md): The caller application specifies the target application by specifying either an application link and an ability.

    > **NOTE**
    >
    > Starting from API version 12, it is no longer recommended that third-party applications start other applications by specifying an Ability (that is, the explicit Want mode). For details about how to switch from specifying an Ability to specifying [application links](app-startup-overview.md#application-links), see [Switching from Explicit Want Redirection to Application Linking Redirection](uiability-startup-adjust.md).

    - Specified app link (recommended): Use the [openLink()](../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md#openlink12) or [startAbility()](../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md#startability) interface to specify the [app link](app-startup-overview.md#application-links) and launch the target application page.


    - Specified ability (not recommended): Use the [startAbility()](../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md#startability) API to specify a specific ability (that is, explicit Want mode) and launch the target application page.



- [Starting an Application of the Specified Type](start-intent-panel.md): The caller application starts a vertical domain panel based on the specified application type. The panel displays all the vertical applications that can handle the intent, and users can choose to open one of them.


