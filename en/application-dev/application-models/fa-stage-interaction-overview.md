# Component Interaction Between the FA Model and Stage Model

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @wkljy-->
<!--Designer: @li-weifeng2024-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=29b612003cb21cb86e324a970110ab8056e0ba6c translatedAt=2026-12-01T03:40:54.251Z pushedAt=2026-12-02T10:47:39.241Z nl=1 -->


APIs of API version 8 and earlier are provided based on the [FA model](ability-terminology.md#fa-model). Since API version 9, the [stage model](ability-terminology.md#stage-model) is recommended. The FA model and stage model are two different application models, each with its own components. The FA model provides three types of application components: PageAbility, ServiceAbility, and DataAbility. The stage model provides two types of application components: UIAbility and ExtensionAbility.


You cannot use both models for the development of an application (see the figure below). However, a device (system) can contain applications developed on different models (scenario 3 in the figure below). In this case, their components may interact with each other.


**Figure 1** Coexistent application components of the FA model and stage model

![coexistence-of-FAandStage](figures/coexistence-of-FAandStage.png)


The following table lists the possible interaction scenarios and the concerns of each scenario.


  **Table 1** Application component interaction scenarios

| Interaction Scenario| Concerns|
| -------- | -------- |
| [Starting a Stage Model UIAbility from the FA Model](start-uiability-from-fa.md) | Only the bundleName and abilityName in Want need to be replaced with those of the Stage model UIAbility. |
| [Binding a Stage Model ServiceExtensionAbility from the FA Model](bind-serviceextensionability-from-fa.md) | Only the bundleName and abilityName in Want need to be replaced with those of the Stage model ServiceExtensionAbility. |
| [Accessing a DataShareExtensionAbility from the FA Model](access-datashareextensionability-from-fa.md)| No code modification is required. However, you need to understand the API compatibility of **DataShareHelper** and **DataAbilityHelper**.|
| [Starting an FA Model PageAbility from the Stage Model](start-pageability-from-stage.md) | Only the bundleName and abilityName in Want need to be replaced with those of the FA model PageAbility. |
| [Binding an FA Model ServiceAbility from the Stage Model](bind-serviceability-from-stage.md) | Only the bundleName and abilityName in Want need to be replaced with those of the FA model ServiceAbility. |
| Accessing a DataAbility from the Stage Model| This type of access is not supported.|
