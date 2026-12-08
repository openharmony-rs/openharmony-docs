# PCIE

## 概述

### 功能简介

PCIE（Peripheral Component Interconnect Express）是一种高速串行计算机扩展总线标准，主要用于连接计算机主板上的高速外设。PCIE采用点对点串行连接，每个设备都有独立的专用通道，不与其他设备共享带宽，具有传输速率高、可扩展性强、兼容性好等优点。

本模块提供PCIE设备的扫描与驱动加载能力，包括获取PCIE设备信息、加载PCIE驱动文件等。

PCIE设备通过BDF（Bus、Device、Function）标识符进行唯一标识。PCIE主机在启动时会扫描总线上的设备，并为每个设备生成对应的sysfs节点，包含厂商ID（vendorId）、设备ID（deviceId）、设备类代码（classCode）、modalias等信息，用于后续的驱动匹配。

当需要扫描PCIE总线设备并加载匹配驱动时，使用本模块接口完成设备信息获取与驱动绑定。

**起始版本：** 11.0.0

### 基本概念

- BDF（Bus、Device、Function）

    BDF是PCIE设备的唯一标识符，由总线号（Bus）、设备号（Device）和功能号（Function）三部分组成，用于在PCIE总线上唯一确定一个设备。

- sysfs

    sysfs是Linux内核提供的一种虚拟文件系统，用于将内核对象以文件的形式暴露到用户空间。PCIE设备在sysfs中以目录形式存在，包含设备的属性信息文件。

- modalias

    modalias是Linux内核用于驱动匹配的模块别名，PCIE设备的modalias由厂商ID、设备ID、类代码等信息组合而成，内核据此自动加载对应的驱动模块。

### 运作机制

在HDF框架中，PCIE HDI接口采用IPC（Inter-Process Communication）模式进行通信。PCIE HDI服务以独立服务的形式运行，上层应用通过HDI代理（Proxy）对象向PCIE HDI服务发起IPC调用，服务端（Stub）接收请求并执行具体的设备扫描和驱动加载操作，最后将结果通过IPC返回给调用方。

PCIE HDI接口的运作流程如下：

1. 上层调用`IPcieInterface::Get()`获取PCIE HDI服务的代理对象。

2. 上层通过代理对象调用`GetPcieDevices()`接口，服务端扫描sysfs中PCIE设备目录，收集设备信息并返回。

3. 上层根据获取到的设备信息，构造驱动加载请求，通过代理对象调用`LoadPcieDrivers()`接口，服务端根据请求中的驱动路径和模块名加载内核驱动模块，并返回每个请求的加载结果。

PCIE模块各分层作用：

- 接口层提供获取PCIE设备信息、加载PCIE驱动文件的接口，以HDI IDL（Interface Definition Language）形式定义。

- 核心层主要提供PCIE设备扫描、sysfs节点解析、驱动文件加载等能力，接收接口层的调用并协调底层操作。

- 适配层主要提供与具体平台相关的驱动加载实现，将核心层的请求转化为实际的内核模块加载操作。

### 约束与限制

- PCIE HDI接口目前仅支持标准系统（standard）。

- PCIE设备扫描依赖于Linux内核的sysfs文件系统，需确保`/sys/bus/pci/devices/`目录可访问。

- 驱动加载依赖于内核模块的可用性，需确保请求中指定的驱动路径和模块名在系统中存在。

## 使用指导

### 场景介绍

PCIE HDI模块主要用于以下场景：

- 系统启动后扫描总线上的PCIE设备，获取设备的基本信息（如厂商ID、设备ID、类代码等）。

- 根据扫描到的PCIE设备信息，加载匹配的内核驱动模块，完成设备与驱动的绑定。

- 在需要动态加载或切换PCIE设备驱动时，批量下发驱动加载请求并获取加载结果。

### 接口说明

PCIE HDI模块提供的主要接口如表1所示，具体API[详见](https://gitcode.com/openharmony/drivers_interface/blob/master/pcie/v1_0/IPcieInterface.idl)。

**表 1** PCIE HDI接口功能介绍

| 接口名 | 接口描述 |
| -------- | -------- |
| int32_t GetPcieDevices(std::vector&lt;PcieDeviceInfo&gt;&amp; devices) | 获取PCIE设备信息 |
| int32_t LoadPcieDrivers(const std::vector&lt;PcieDriverLoadItem&gt;&amp; loadRequests, std::vector&lt;PcieDriverLoadResult&gt;&amp; loadResults) | 加载PCIE驱动文件 |

> **说明：**
>
> 本文涉及的PCIE所有接口，基于HDI IPC模式，支持用户态使用。

PCIE HDI模块涉及的数据类型如表2所示。

**表 2** PCIE HDI数据类型介绍

| 数据类型 | 描述 |
| -------- | -------- |
| struct PcieDeviceInfo | 描述PCIE主机扫描到的PCIE设备信息 |
| struct PcieDriverIdentity | 定义PCIE驱动的通用标识 |
| struct PcieDriverLoadItem | 定义PCIE设备的驱动加载请求 |
| struct PcieDriverLoadResult | 描述单个驱动的加载结果 |

### 开发步骤

使用PCIE HDI的一般流程如下图所示。

**图 1** PCIE HDI使用流程图

![PCIE HDI使用流程图](figures/PCIE使用流程图.png)

#### 获取PCIE HDI服务代理对象

在使用PCIE HDI接口前，首先要获取PCIE HDI服务的代理对象，通过该代理对象才能调用PCIE HDI接口。

```cpp
sptr<IPcieInterface> pcieInterface = IPcieInterface::Get();
```

**系统能力**：SystemCapability.Driver.PCIe

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| sptr&lt;IPcieInterface&gt; | PCIE HDI服务代理对象。返回nullptr表示获取代理对象失败。 |

**示例：**

```cpp
#include "v1_0/ipcie_interface.h"

// 获取PCIE HDI服务代理对象
sptr<IPcieInterface> pcieInterface = IPcieInterface::Get();
if (pcieInterface == nullptr) {
    HDF_LOGE("IPcieInterface::Get: get pcie service failed!");
    return HDF_FAILURE;
}
```

## GetPcieDevices()

getPcieDevices(devices: std::vector&lt;PcieDeviceInfo&gt;&): int32_t

获取系统中已扫描到的PCIE设备信息。设备信息通过sysfs文件系统读取，调用前需确保`/sys/bus/pci/devices/`目录可访问。获取PCIE HDI服务代理对象后，可调用此接口获取设备信息列表。

**起始版本：** 11.0.0

**系统能力**：SystemCapability.Driver.PCIe

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | ---- | -------- |
| devices | std::vector&lt;[PcieDeviceInfo](#pciedeviceinfo)&gt;& | 是 | PcieDeviceInfo结构体列表的引用，用于接收PCIE设备信息。 |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| int32_t | 0表示获取PCIE设备信息成功；-1表示打开PCIE设备目录失败。 |

**示例：**

```cpp
std::vector<PcieDeviceInfo> devices;

int32_t ret = pcieInterface->GetPcieDevices(devices);
if (ret != 0) {
    HDF_LOGE("GetPcieDevices: failed, ret %d", ret);
    return ret;
}

// 遍历并打印PCIE设备信息
for (const auto& device : devices) {
    HDF_LOGI("PCIE device: boardId=%s, vendorId=%s, deviceId=%s",
             device.boardId.c_str(), device.vendorId.c_str(), device.deviceId.c_str());
}
```

## LoadPcieDrivers()

loadPcieDrivers(loadRequests: const std::vector&lt;PcieDriverLoadItem&gt;&, loadResults: std::vector&lt;PcieDriverLoadResult&gt;&): int32_t

根据传入的驱动加载请求列表，批量加载对应的内核驱动模块，并将每个请求的加载结果通过loadResults返回。该接口支持批量下发驱动加载请求，调用前需确保请求中指定的驱动路径和模块名在系统中存在。

**起始版本：** 11.0.0

**系统能力**：SystemCapability.Driver.PCIe

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | ---- | -------- |
| loadRequests | const std::vector&lt;[PcieDriverLoadItem](#pciedriverloaditem)&gt;& | 是 | 待加载的驱动请求集合。 |
| loadResults | std::vector&lt;[PcieDriverLoadResult](#pciedriverloadresult)&gt;& | 是 | 用于接收每个请求的加载结果。 |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| int32_t | 0表示所有驱动加载请求均成功；-1表示存在驱动加载请求失败。 |

**示例：**

```cpp
std::vector<PcieDriverLoadItem> loadRequests;
std::vector<PcieDriverLoadResult> loadResults;

// 构造驱动加载请求
PcieDriverLoadItem loadItem;
loadItem.driverIdentity.boardId = "0000:01:00.0";
loadItem.driverIdentity.driverPath = "/system/lib/modules/example_pci.ko";
loadItem.driverIdentity.moduleName = "example_pci";
loadItem.options = "";
loadRequests.push_back(loadItem);

int32_t ret = pcieInterface->LoadPcieDrivers(loadRequests, loadResults);
if (ret != 0) {
    HDF_LOGE("LoadPcieDrivers: failed, ret %d", ret);
}

// 遍历并打印加载结果
for (const auto& result : loadResults) {
    HDF_LOGI("Load driver %s: statusCode=%d, statusMessage=%s",
             result.driverIdentity.moduleName.c_str(), result.statusCode,
             result.statusMessage.c_str());
}
```

## PcieDeviceInfo

描述PCIE主机扫描到的PCIE设备信息。该结构体由`GetPcieDevices()`接口返回，所有成员均为只读。

**起始版本：** 11.0.0

**系统能力**：SystemCapability.Driver.PCIe

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | ---- | ---- | -------- |
| boardId | String | 是 | 否 | PCIE板卡BDF标识符。 |
| sysfsPath | String | 是 | 否 | PCIE设备的sysfs路径。 |
| vendorId | String | 是 | 否 | PCIE厂商ID。 |
| deviceId | String | 是 | 否 | PCIE设备ID。 |
| classCode | String | 是 | 否 | PCIE设备类代码。 |
| modalias | String | 是 | 否 | PCIE驱动匹配使用的modalias。 |
| isModaliasValid | boolean | 是 | 否 | modalias是否有效。 |
| boundDriver | String | 是 | 否 | 当前绑定的内核驱动名称。 |

## PcieDriverIdentity

定义PCIE驱动的通用标识，用于唯一指定待加载或已加载的驱动。

**起始版本：** 11.0.0

**系统能力**：SystemCapability.Driver.PCIe

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | ---- | ---- | -------- |
| boardId | String | 是 | 否 | 目标PCIE板卡BDF标识符。 |
| driverPath | String | 是 | 否 | 驱动文件路径。 |
| moduleName | String | 是 | 否 | 内核模块名称。 |

## PcieDriverLoadItem

定义PCIE设备的驱动加载请求。由调用方构造，作为`LoadPcieDrivers()`接口的入参。

**起始版本：** 11.0.0

**系统能力**：SystemCapability.Driver.PCIe

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | ---- | ---- | -------- |
| driverIdentity | [PcieDriverIdentity](#pciedriveridentity) | 否 | 否 | 目标驱动标识。 |
| options | String | 否 | 是 | 驱动加载选项。不填则使用默认加载选项。 |

## PcieDriverLoadResult

描述单个驱动的加载结果。由`LoadPcieDrivers()`接口返回，所有成员均为只读。

**起始版本：** 11.0.0

**系统能力**：SystemCapability.Driver.PCIe

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | ---- | ---- | -------- |
| driverIdentity | [PcieDriverIdentity](#pciedriveridentity) | 是 | 否 | 已加载的驱动标识。 |
| statusCode | int | 是 | 否 | 该加载请求的PCIE业务状态码。 |
| statusMessage | String | 是 | 否 | 可读的加载状态信息。 |

## 使用实例

下面将基于标准系统展示使用PCIE HDI完整操作，步骤主要如下：

1. 获取PCIE HDI服务代理对象。

2. 调用GetPcieDevices()接口获取系统中扫描到的PCIE设备信息。

3. 遍历设备信息列表，打印每个PCIE设备的基本信息。

4. 根据设备信息构造驱动加载请求。

5. 调用LoadPcieDrivers()接口加载驱动文件，并获取加载结果。

6. 遍历加载结果列表，打印每个驱动的加载状态。

```cpp
#include "v1_0/ipcie_interface.h"
#include "hdf_log.h"

static int32_t PcieTestSample(void)
{
    int32_t ret;

    // 获取PCIE HDI服务代理对象
    sptr<IPcieInterface> pcieInterface = IPcieInterface::Get();
    if (pcieInterface == nullptr) {
        HDF_LOGE("IPcieInterface::Get: get pcie service failed!");
        return HDF_FAILURE;
    }

    // 获取PCIE设备信息
    std::vector<PcieDeviceInfo> devices;
    ret = pcieInterface->GetPcieDevices(devices);
    if (ret != 0) {
        HDF_LOGE("GetPcieDevices: failed, ret %d", ret);
        return ret;
    }

    // 遍历并打印设备信息
    for (const auto& device : devices) {
        HDF_LOGI("PCIE device: boardId=%s, sysfsPath=%s, vendorId=%s, deviceId=%s, "
                 "classCode=%s, modalias=%s, isModaliasValid=%d, boundDriver=%s",
                 device.boardId.c_str(), device.sysfsPath.c_str(), device.vendorId.c_str(),
                 device.deviceId.c_str(), device.classCode.c_str(), device.modalias.c_str(),
                 device.isModaliasValid, device.boundDriver.c_str());
    }

    // 构造驱动加载请求
    std::vector<PcieDriverLoadItem> loadRequests;
    for (const auto& device : devices) {
        PcieDriverLoadItem loadItem;
        loadItem.driverIdentity.boardId = device.boardId;
        loadItem.driverIdentity.driverPath = "/system/lib/modules/pcie_driver.ko";
        loadItem.driverIdentity.moduleName = "pcie_driver";
        loadItem.options = "";
        loadRequests.push_back(loadItem);
    }

    // 加载PCIE驱动文件
    std::vector<PcieDriverLoadResult> loadResults;
    ret = pcieInterface->LoadPcieDrivers(loadRequests, loadResults);
    if (ret != 0) {
        HDF_LOGE("LoadPcieDrivers: failed, ret %d", ret);
    }

    // 遍历并打印加载结果
    for (const auto& result : loadResults) {
        HDF_LOGI("Load driver %s: statusCode=%d, statusMessage=%s",
                 result.driverIdentity.moduleName.c_str(), result.statusCode,
                 result.statusMessage.c_str());
    }

    HDF_LOGI("%s: function tests end, %d", __func__, ret);
    return ret;
}
```
