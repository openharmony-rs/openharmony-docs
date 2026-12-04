# suspendManager Error Codes

<!--Kit: Background Tasks Kit-->
<!--Subsystem: ResourceSchedule-->
<!--Owner: @xufu7-->
<!--Designer: @zhouben25-->
<!--Tester: @leetestnady-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=8afa78b100287e1c7d6ab43a89bda8e36f32f8fb translatedAt=2026-12-03T10:49:42.938Z pushedAt=2026-12-04T02:17:23.878Z nl=1 -->

> **NOTE**
>
> This topic describes only module-specific error codes. For details about universal error codes, see [Universal Error Codes](../errorcode-universal.md).

## 31800005 Invalid Parameter

**Error Message**

Parameter error.

**Description**

The passed-in parameter is invalid.

**Possible Causes**

1. The unregistering API is called directly without registering an observer first.
2. The **stateList** passed in during registration is an empty array or is undefined (does not exist).
3. The **pidList** passed in during the query contains a process ID (**pid**) that does not exist.

**Solution**

1. Before calling [unregisterSuspendStateObserver](js-apis-resourceschedule-suspendManager-sys.md#suspendmanagerunregistersuspendstateobserver) to unregister the listener, ensure that registration has been completed using [registerSuspendStateObserver](js-apis-resourceschedule-suspendManager-sys.md#suspendmanagerregistersuspendstateobserver).
2. When calling the registering API, ensure that the **stateList** parameter is not null and that all array elements are valid enumerated values in [FreezeState](js-apis-resourceschedule-suspendManager-sys.md#freezestate).
3. Before calling [getSuspendStateByPidList](js-apis-resourceschedule-suspendManager-sys.md#suspendmanagergetsuspendstatebypidlist) to query the state, verify that all PIDs in **pidList** correspond to valid processes that actually exist in the current system.

## 31800006 Failed to Obtain the Frozen Management Service

**Error Message**

Failed to get suspend manager service.

**Description**

Failed to obtain the frozen management service.

**Possible Causes**

An internal system service error occurs, and the background frozen system service is unavailable.

**Solution**

Try again later or restart the device.
