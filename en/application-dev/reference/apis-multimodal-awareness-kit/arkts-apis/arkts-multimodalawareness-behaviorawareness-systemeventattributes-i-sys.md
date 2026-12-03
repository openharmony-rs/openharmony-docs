# SystemEventAttributes (System API)

```TypeScript
export interface SystemEventAttributes
```

System event scenario attributes.

**Since:** 26.1.0

<!--Device-behaviorAwareness-export interface SystemEventAttributes--><!--Device-behaviorAwareness-export interface SystemEventAttributes-End-->

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { behaviorAwareness } from '@kit.MultimodalAwarenessKit';
```

## appId

```TypeScript
appId?: string
```

Application ID (for app-related events). Default value: Empty.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-SystemEventAttributes-appId?: string--><!--Device-SystemEventAttributes-appId?: string-End-->

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

**System API:** This is a system API.

## appName

```TypeScript
appName?: string
```

Application name. Default value: Empty.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-SystemEventAttributes-appName?: string--><!--Device-SystemEventAttributes-appName?: string-End-->

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

**System API:** This is a system API.

## batteryThreshold

```TypeScript
batteryThreshold?: number
```

Battery threshold. Unit: %. The value must be an integer within [0,100]. Default value: Empty.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-SystemEventAttributes-batteryThreshold?: int--><!--Device-SystemEventAttributes-batteryThreshold?: int-End-->

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

**System API:** This is a system API.

## bluetoothDeviceName

```TypeScript
bluetoothDeviceName?: string
```

Bluetooth device name. Default value: Empty.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-SystemEventAttributes-bluetoothDeviceName?: string--><!--Device-SystemEventAttributes-bluetoothDeviceName?: string-End-->

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

**System API:** This is a system API.

## bluetoothDeviceType

```TypeScript
bluetoothDeviceType?: BluetoothDeviceType
```

Bluetooth device type. Default value: Empty.

**Type:** [BluetoothDeviceType](arkts-multimodalawareness-behaviorawareness-bluetoothdevicetype-e-sys.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-SystemEventAttributes-bluetoothDeviceType?: BluetoothDeviceType--><!--Device-SystemEventAttributes-bluetoothDeviceType?: BluetoothDeviceType-End-->

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

**System API:** This is a system API.

## kind

```TypeScript
kind: 'systemEvent'
```

Discriminator field, fixed as 'systemEvent'.

**Type:** 'systemEvent'

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-SystemEventAttributes-kind: 'systemEvent'--><!--Device-SystemEventAttributes-kind: 'systemEvent'-End-->

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

**System API:** This is a system API.

## level

```TypeScript
level?: number
```

Battery percentage. Unit: %. The value must be an integer within [0,100]. Default value: Empty.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-SystemEventAttributes-level?: int--><!--Device-SystemEventAttributes-level?: int-End-->

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

**System API:** This is a system API.

## packageName

```TypeScript
packageName?: string
```

Application package name. Default value: Empty.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-SystemEventAttributes-packageName?: string--><!--Device-SystemEventAttributes-packageName?: string-End-->

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

**System API:** This is a system API.
