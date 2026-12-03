# @ohos.security.securityGuard(This module provides the capabilities to security guard.)

Provides security event management and security model management. Based on event information, you will be able to analyze the running status of devices.

**Since:** 12

<!--Device-unnamed-declare namespace securityGuard--><!--Device-unnamed-declare namespace securityGuard-End-->

**System capability:** SystemCapability.Security.SecurityGuard

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { securityGuard } from '@ohos.security.securityGuard';
```

## Summary

<!--Del-->
### Functions(System API)

| Name | Description |
| --- | --- |
| [createAuthProvider](arkts-securityguardsystem-securityguard-createauthprovider-f-sys.md#createauthprovider-1) | Creates an **AuthProvider** session. A maximum of one **AuthProvider** instance is allowed in a process, and a maximum of 16 instances are allowed globally. After the creation succeeds, the **onClientStatusChanged** callback will be used to receive information about existing clients. |
| [destroyAuthProvider](arkts-securityguardsystem-securityguard-destroyauthprovider-f-sys.md#destroyauthprovider-1) | Destroys an **AuthProvider** session. |
| [getModelResult](arkts-securityguardsystem-securityguard-getmodelresult-f-sys.md#getmodelresult-1) | Request security model result from security guard. |
| [off('securityEventOccur')](arkts-securityguardsystem-securityguard-off-f-sys.md#offsecurityeventoccur) | Unsubscribe the security event. |
| [on('securityEventOccur')](arkts-securityguardsystem-securityguard-on-f-sys.md#onsecurityeventoccur) | Subscribe the security event. |
| [querySecurityEvent](arkts-securityguardsystem-securityguard-querysecurityevent-f-sys.md#querysecurityevent-1) | Query security event information from security guard. |
| [reportSecurityEvent](arkts-securityguardsystem-securityguard-reportsecurityevent-f-sys.md#reportsecurityevent-1) | Report security information to the security guard. |
| [startSecurityEventCollector](arkts-securityguardsystem-securityguard-startsecurityeventcollector-f-sys.md#startsecurityeventcollector-1) | start the collector to collect data |
| [stopSecurityEventCollector](arkts-securityguardsystem-securityguard-stopsecurityeventcollector-f-sys.md#stopsecurityeventcollector-1) | stop the collector. |
| [updatePolicyFile](arkts-securityguardsystem-securityguard-updatepolicyfile-f-sys.md#updatepolicyfile-1) | Update the policy file. |
<!--DelEnd-->

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [AuthClientInfo](arkts-securityguardsystem-securityguard-authclientinfo-i-sys.md) | Defines the client session information. |
| [AuthClientStatus](arkts-securityguardsystem-securityguard-authclientstatus-i-sys.md) | Defines the client session status. |
| [AuthEventInfo](arkts-securityguardsystem-securityguard-autheventinfo-i-sys.md) | Defines the authorization event information. |
| [AuthProvider](arkts-securityguardsystem-securityguard-authprovider-i-sys.md) | Authorization service provider class, which is created by the **createAuthProvider** factory function. |
| [AuthProviderCallback](arkts-securityguardsystem-securityguard-authprovidercallback-i-sys.md) | Represents the **AuthProvider** callback, which is passed when **createAuthProvider** is called. |
| [AuthResult](arkts-securityguardsystem-securityguard-authresult-i-sys.md) | Represents the authorization results of all clients. |
| [ClientAuthResult](arkts-securityguardsystem-securityguard-clientauthresult-i-sys.md) | Represents the authorization result of a single client. |
| [CollectorRule](arkts-securityguardsystem-securityguard-collectorrule-i-sys.md) | Provides the conditions of Collector. |
| [ModelResult](arkts-securityguardsystem-securityguard-modelresult-i-sys.md) | Provides the ModelResult type. |
| [ModelRule](arkts-securityguardsystem-securityguard-modelrule-i-sys.md) | Provides the ModelRule type. |
| [PolicyFile](arkts-securityguardsystem-securityguard-policyfile-i-sys.md) | Provides policy file information. |
| [Querier](arkts-securityguardsystem-securityguard-querier-i-sys.md) | Definition callback of receiving the query data. |
| [SecurityEvent](arkts-securityguardsystem-securityguard-securityevent-i-sys.md) | Provides the SecurityEvent type, including the event id, version info, report content. |
| [SecurityEventInfo](arkts-securityguardsystem-securityguard-securityeventinfo-i-sys.md) | Provides the conditions of on/off. |
| [SecurityEventRule](arkts-securityguardsystem-securityguard-securityeventrule-i-sys.md) | Provides the conditions of querySecurityEvent. |
<!--DelEnd-->

<!--Del-->
### Enums(System API)

| Name | Description |
| --- | --- |
| [AuthStrategy](arkts-securityguardsystem-securityguard-authstrategy-e-sys.md) | Enumerates authorization policies. |
<!--DelEnd-->
