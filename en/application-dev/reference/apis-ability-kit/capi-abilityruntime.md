# AbilityRuntime

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @linjunjie6-->
<!--Designer: @li-weifeng2024-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=43d5e77d1f5350f21a34e2eda9d75b2c11601c5c translatedAt=2026-12-07T02:21:51.048Z pushedAt=2026-12-07T03:26:11.680Z nl=1 -->

## Overview

The module provides capabilities related to the ability framework.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Since**: 13

## Files

| Name| Description|
| -- | -- |
| [ability_runtime_common.h](capi-ability-runtime-common-h.md) | Declares the error codes of the AbilityRuntime module.|
| [application_context.h](capi-application-context-h.md) | Declares the APIs related to the application-level context.|
| [context.h](capi-abilityruntime-context-h.md) | Provides the context data structure [AbilityRuntime_Context](capi-abilityruntime-abilityruntime-context.md) and related APIs for obtaining information such as the app file path, data encryption level, and process name of the current context.|
| [context_constant.h](capi-context-constant-h.md) | Declares the context constants of the AbilityRuntime module.|
| [connect_options.h](capi-connect-options-h.md) | Declares the connection options of an ExtensionAbility, including the callbacks for connection success, disconnection, and connection failure. |
| [extension_ability.h](capi-extension-ability-h.md) | Provides the type declaration of the ExtensionAbility callback function and the name declaration of the entry function. |
| [modular_object_dispatcher.h](capi-modular-object-dispatcher-h.md) | Declares the ModularObject dispatcher interfaces, providing the ability of cross-process deferred binding invocation based on type library metadata. Developers can use this module to create a main service or sub-instance dispatcher from a remote Proxy object, query the type library metadata (interfaces/methods/enums/structs) of the remote service, dynamically invoke remote methods by member ID (MemberID), and create and manipulate container types (Array/Vector/Set/Map) and structs. |
| [modular_object_extension_ability.h](capi-modular-object-extension-ability-h.md) | Declares the interfaces of the ModularObjectExtensionAbility instance, including the abilities to register lifecycle callbacks and obtain the context. |
| [modular_object_extension_context.h](capi-modular-object-extension-context-h.md) | Declares the context APIs of ModularObjectExtensionAbility, including starting a UIAbility, destroying the ModularObjectExtensionAbility itself, and creating and destroying IPC objects. |
| [modular_object_extension_manager.h](capi-modular-object-extension-manager-h.md) | Declares the APIs for managing ModularObjectExtensionAbility, including querying ModularObjectExtensionAbility information, connecting to and disconnecting from it. Developers can use the APIs provided by this module to query the information of all registered ModularObjectExtensionAbility instances in the current app (including the startup mode, process mode, thread mode, component name, and disabled state), and establish or disconnect the communication connection with ModularObjectExtensionAbility as needed. |
| [start_options.h](capi-start-options-h.md) | Declares the [AbilityRuntime_StartOptions](capi-abilityruntime-startoptions.md) struct for application startup parameters and the functions for setting and obtaining data.|
| [native_ability_wrapper.h](capi-native-ability-wrapper-h.md) | Provides the NativeAbility data information APIs for obtaining the Ability instance ID, Ability name, and napi_env. |
