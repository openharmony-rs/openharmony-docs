# ProgressCode

```TypeScript
enum ProgressCode
```

Describes the status of `Progress`.

**Since:** 10

<!--Device-relationalStore-enum ProgressCode--><!--Device-relationalStore-enum ProgressCode-End-->

**System capability:** SystemCapability.DistributedDataManager.RelationalStore.Core

## BLOCKED_BY_NETWORK_STRATEGY

```TypeScript
BLOCKED_BY_NETWORK_STRATEGY = 7
```

The device-cloud sync is blocked due to the network strategy.

**Since:** 12

<!--Device-ProgressCode-BLOCKED_BY_NETWORK_STRATEGY = 7--><!--Device-ProgressCode-BLOCKED_BY_NETWORK_STRATEGY = 7-End-->

**System capability:** SystemCapability.DistributedDataManager.RelationalStore.Core

## CLOUD_DISABLED

```TypeScript
CLOUD_DISABLED = 3
```

The cloud is unavailable.

**Since:** 10

<!--Device-ProgressCode-CLOUD_DISABLED = 3--><!--Device-ProgressCode-CLOUD_DISABLED = 3-End-->

**System capability:** SystemCapability.DistributedDataManager.RelationalStore.Core

## DEVICE_TEMPERATURE_TOO_HIGH

```TypeScript
DEVICE_TEMPERATURE_TOO_HIGH = 10
```

DEVICE_TEMPERATURE_TOO_HIGH: indicates that the device temperature has exceeded the safe threshold for performing asset operations. This error code is returned when an asset operation is attempted while the device is in a high-temperature state that may compromise data integrity or device safety. The developer should retry the operation after the device temperature returns to a normal range.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ProgressCode-DEVICE_TEMPERATURE_TOO_HIGH = 10--><!--Device-ProgressCode-DEVICE_TEMPERATURE_TOO_HIGH = 10-End-->

**System capability:** SystemCapability.DistributedDataManager.RelationalStore.Core

## LOCKED_BY_OTHERS

```TypeScript
LOCKED_BY_OTHERS = 4
```

The device-cloud sync of another device is being performed.

The sync of the local device can be performed only when the cloud resources are available.

**Since:** 10

<!--Device-ProgressCode-LOCKED_BY_OTHERS = 4--><!--Device-ProgressCode-LOCKED_BY_OTHERS = 4-End-->

**System capability:** SystemCapability.DistributedDataManager.RelationalStore.Core

## NETWORK_ERROR

```TypeScript
NETWORK_ERROR = 2
```

A network error occurs during the device-cloud sync.

**Since:** 10

<!--Device-ProgressCode-NETWORK_ERROR = 2--><!--Device-ProgressCode-NETWORK_ERROR = 2-End-->

**System capability:** SystemCapability.DistributedDataManager.RelationalStore.Core

## NO_LOCAL_SPACE_FOR_ASSET

```TypeScript
NO_LOCAL_SPACE_FOR_ASSET = 9
```

NO_LOCAL_SPACE_FOR_ASSET: indicates that the local storage space is insufficient to complete the requested asset operation. This error code is returned when an asset download or write is attempted but the available local storage is insufficient. The developer should check the available storage space and free up space before retrying the operation.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ProgressCode-NO_LOCAL_SPACE_FOR_ASSET = 9--><!--Device-ProgressCode-NO_LOCAL_SPACE_FOR_ASSET = 9-End-->

**System capability:** SystemCapability.DistributedDataManager.RelationalStore.Core

## NO_SPACE_FOR_ASSET

```TypeScript
NO_SPACE_FOR_ASSET = 6
```

The remaining cloud space is less than the size of the data to be synced.

**Since:** 10

<!--Device-ProgressCode-NO_SPACE_FOR_ASSET = 6--><!--Device-ProgressCode-NO_SPACE_FOR_ASSET = 6-End-->

**System capability:** SystemCapability.DistributedDataManager.RelationalStore.Core

## RECORD_LIMIT_EXCEEDED

```TypeScript
RECORD_LIMIT_EXCEEDED = 5
```

The number of records or size of the data to be synced exceeds the maximum. The maximum value is configured on the cloud.

**Since:** 10

<!--Device-ProgressCode-RECORD_LIMIT_EXCEEDED = 5--><!--Device-ProgressCode-RECORD_LIMIT_EXCEEDED = 5-End-->

**System capability:** SystemCapability.DistributedDataManager.RelationalStore.Core

## STOP_CLOUD_SYNC

```TypeScript
STOP_CLOUD_SYNC = 8
```

STOP_CLOUD_SYNC: means cloud synchronization has been stopped.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ProgressCode-STOP_CLOUD_SYNC = 8--><!--Device-ProgressCode-STOP_CLOUD_SYNC = 8-End-->

**System capability:** SystemCapability.DistributedDataManager.RelationalStore.Core

## SUCCESS

```TypeScript
SUCCESS = 0
```

The device-cloud sync is successful.

**Since:** 10

<!--Device-ProgressCode-SUCCESS = 0--><!--Device-ProgressCode-SUCCESS = 0-End-->

**System capability:** SystemCapability.DistributedDataManager.RelationalStore.Core

## UNKNOWN_ERROR

```TypeScript
UNKNOWN_ERROR = 1
```

An unknown error occurs during the device-cloud sync.

**Since:** 10

<!--Device-ProgressCode-UNKNOWN_ERROR = 1--><!--Device-ProgressCode-UNKNOWN_ERROR = 1-End-->

**System capability:** SystemCapability.DistributedDataManager.RelationalStore.Core
