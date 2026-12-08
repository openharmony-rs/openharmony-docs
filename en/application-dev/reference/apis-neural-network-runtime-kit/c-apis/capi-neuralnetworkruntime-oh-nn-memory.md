# OH_NN_Memory

```c
typedef struct OH_NN_Memory {...} OH_NN_Memory
```

## Overview

Defines the memory structure.

<!--Device-struct OH_NN_Memory {...}--><!--Device-struct OH_NN_Memory {...}-End-->

**System capability**: SystemCapability.AI.NeuralNetworkRuntime

**Since**: 9

**Deprecated**: 11

**Replaced by**: [NN_Tensor](capi-neuralnetworkruntime-nn-tensor.md)

**Related module**: [NeuralNetworkRuntime](capi-neural-network-runtime-kit-neuralnetworkruntime.md)

**Header file**: [neural_network_runtime_type.h](capi-neural-network-runtime-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| void \* const data | Pointer to the shared memory. The shared memory is usually allocated by the underlying hardware driver.<br><!--Device-void * const data--><!--Device-void * const data-End--> |
| const size_t length | Records the length of the shared memory, in bytes.<br><!--Device-const size_t length--><!--Device-const size_t length-End--> |


