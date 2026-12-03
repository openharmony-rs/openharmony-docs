# ProgressCode

```TypeScript
enum ProgressCode
```

表示端云同步过程的状态码。请使用枚举名称而非枚举值。

**起始版本：** 10

<!--Device-relationalStore-enum ProgressCode--><!--Device-relationalStore-enum ProgressCode-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

## BLOCKED_BY_NETWORK_STRATEGY

```TypeScript
BLOCKED_BY_NETWORK_STRATEGY = 7
```

表示端云同步被网络策略限制。

**起始版本：** 12

<!--Device-ProgressCode-BLOCKED_BY_NETWORK_STRATEGY = 7--><!--Device-ProgressCode-BLOCKED_BY_NETWORK_STRATEGY = 7-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

## CLOUD_DISABLED

```TypeScript
CLOUD_DISABLED = 3
```

表示云端不可用。

**起始版本：** 10

<!--Device-ProgressCode-CLOUD_DISABLED = 3--><!--Device-ProgressCode-CLOUD_DISABLED = 3-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

## DEVICE_TEMPERATURE_TOO_HIGH

```TypeScript
DEVICE_TEMPERATURE_TOO_HIGH = 10
```

表示设备温度超出资产操作的安全阈值。当设备处于可能损害数据完整性或设备安全的高温状态时尝试资产操作，返回此错误码。请在设备温度恢复至正常范围后重试。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ProgressCode-DEVICE_TEMPERATURE_TOO_HIGH = 10--><!--Device-ProgressCode-DEVICE_TEMPERATURE_TOO_HIGH = 10-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

## LOCKED_BY_OTHERS

```TypeScript
LOCKED_BY_OTHERS = 4
```

表示有其他设备正在端云同步，本设备无法进行端云同步。

请确保无其他设备占用云端资源后，再使用本设备进行端云同步任务。

**起始版本：** 10

<!--Device-ProgressCode-LOCKED_BY_OTHERS = 4--><!--Device-ProgressCode-LOCKED_BY_OTHERS = 4-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

## NETWORK_ERROR

```TypeScript
NETWORK_ERROR = 2
```

表示端云同步过程遇到网络错误。

**起始版本：** 10

<!--Device-ProgressCode-NETWORK_ERROR = 2--><!--Device-ProgressCode-NETWORK_ERROR = 2-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

## NO_LOCAL_SPACE_FOR_ASSET

```TypeScript
NO_LOCAL_SPACE_FOR_ASSET = 9
```

表示本地存储空间不足，无法完成所请求的资产操作。当尝试下载或写入资产且可用本地存储空间不足时，返回此错误码。请检查本地存储空间并清理后重试。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ProgressCode-NO_LOCAL_SPACE_FOR_ASSET = 9--><!--Device-ProgressCode-NO_LOCAL_SPACE_FOR_ASSET = 9-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

## NO_SPACE_FOR_ASSET

```TypeScript
NO_SPACE_FOR_ASSET = 6
```

表示云空间剩余空间小于待同步的资产大小。

**起始版本：** 10

<!--Device-ProgressCode-NO_SPACE_FOR_ASSET = 6--><!--Device-ProgressCode-NO_SPACE_FOR_ASSET = 6-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

## RECORD_LIMIT_EXCEEDED

```TypeScript
RECORD_LIMIT_EXCEEDED = 5
```

表示本次端云同步需要同步的条目或大小超出最大值。由云端配置最大值。

**起始版本：** 10

<!--Device-ProgressCode-RECORD_LIMIT_EXCEEDED = 5--><!--Device-ProgressCode-RECORD_LIMIT_EXCEEDED = 5-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

## STOP_CLOUD_SYNC

```TypeScript
STOP_CLOUD_SYNC = 8
```

表示端云同步被停止。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ProgressCode-STOP_CLOUD_SYNC = 8--><!--Device-ProgressCode-STOP_CLOUD_SYNC = 8-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

## SUCCESS

```TypeScript
SUCCESS = 0
```

表示端云同步过程成功。

**起始版本：** 10

<!--Device-ProgressCode-SUCCESS = 0--><!--Device-ProgressCode-SUCCESS = 0-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

## UNKNOWN_ERROR

```TypeScript
UNKNOWN_ERROR = 1
```

表示端云同步过程遇到未知错误。

**起始版本：** 10

<!--Device-ProgressCode-UNKNOWN_ERROR = 1--><!--Device-ProgressCode-UNKNOWN_ERROR = 1-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core
