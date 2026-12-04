# alloc

## Modules to Import

```TypeScript
import { buffer } from '@kit.ArkTS';
```

## alloc

```TypeScript
function alloc(size: number, fill?: string | Buffer | number, encoding?: BufferEncoding): Buffer
```

Creates and initializes a **Buffer** object of the specified length.

**Since:** 9

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-buffer-function alloc(size: int, fill?: string | Buffer | int | double | long, encoding?: BufferEncoding): Buffer--><!--Device-buffer-function alloc(size: int, fill?: string | Buffer | int | double | long, encoding?: BufferEncoding): Buffer-End-->

**System capability:** SystemCapability.Utils.Lang

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| size | number | Yes | Size of the **Buffer** object to create, in bytes. |
| fill | string &#124; Buffer &#124; number | No | Value to be filled in the buffer. The default value is **0**.<br>**Since:** 11 |
| fill | string &#124; Buffer &#124; number | No | Value to be filled in the buffer. The default value is **0**.<br>**Since:** 9 - 10 |
| encoding | BufferEncoding | No | Encoding format (valid only when **fill** is a string). The default value is **'utf8'**. |

**Return value:**

| Type | Description |
| --- | --- |
| Buffer | **Buffer** object created. |
