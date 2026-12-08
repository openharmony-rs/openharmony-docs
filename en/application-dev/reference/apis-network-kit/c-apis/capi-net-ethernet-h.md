# net_ethernet.h

## Overview

Provides C APIs for the Ethernet NIC module.

**Library**: libnet_ethernet.so

**System capability**: SystemCapability.Communication.NetManager.Ethernet

**Since**: 26.0.0

**Related module**: [netmanager_ext](capi-network-kit-netmanager-ext.md)

## Summary

### Functions

| Name | Description |
| -- | -- |
| [int32_t OH_Ethernet_GetMacAddress(Ethernet_MacAddrInfoList \*macAddrList)](#oh_ethernet_getmacaddress) | Obtains the MAC address list of Ethernet NICs. |
| [int32_t OH_Ethernet_GetNetAddress(Ethernet_NetAddrList \*netAddrList)](#oh_ethernet_getnetaddress) | Obtains the IP address list of Ethernet NICs. |

## Function description

### OH_Ethernet_GetMacAddress()

```c
int32_t OH_Ethernet_GetMacAddress(Ethernet_MacAddrInfoList *macAddrList)
```

**Description**

Obtains the MAC address list of Ethernet NICs.

<!--Device-int32_t OH_Ethernet_GetMacAddress(Ethernet_MacAddrInfoList *macAddrList)--><!--Device-int32_t OH_Ethernet_GetMacAddress(Ethernet_MacAddrInfoList *macAddrList)-End-->

**System capability**: SystemCapability.Communication.NetManager.Ethernet

**Required permission**: ohos.permission.GET_ETHERNET_LOCAL_MAC

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Ethernet_MacAddrInfoList](capi-netethernet-ethernet-macaddrinfolist.md) \*macAddrList | Pointer to the MAC address list of NICs. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**201**: Permission denied.</li> <li>**2200001**: Parameter error.</li> <li>**2200002**: Service connection failure.</li> <li>**2201005**: Device information does not exist.</li></ul> |

### OH_Ethernet_GetNetAddress()

```c
int32_t OH_Ethernet_GetNetAddress(Ethernet_NetAddrList *netAddrList)
```

**Description**

Obtains the IP address list of Ethernet NICs.

<!--Device-int32_t OH_Ethernet_GetNetAddress(Ethernet_NetAddrList *netAddrList)--><!--Device-int32_t OH_Ethernet_GetNetAddress(Ethernet_NetAddrList *netAddrList)-End-->

**System capability**: SystemCapability.Communication.NetManager.Ethernet

**Required permission**: ohos.permission.GET_NETWORK_INFO

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Ethernet_NetAddrList](capi-netethernet-ethernet-netaddrlist.md) \*netAddrList | Pointer to the IP address list of NICs. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**201**: Permission denied.</li> <li>**2200001**: Parameter error.</li> <li>**2200002**: Service connection failure.</li> <li>**2201005**: Device information does not exist.</li></ul> |


