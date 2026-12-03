# writeSync

## Modules to Import

```TypeScript
import { fileIo, ConflictFiles, FileFilter, Filter, Options, ReaderIteratorResult, WatchEvent, WatchEventListener, Watcher, ReadOptions, ReadTextOptions, WriteOptions, ListFileExtOptions, ListFileOptions, DfsListeners, TaskSignal } from '@kit.CoreFileKit';
```

## writeSync

```TypeScript
declare function writeSync(
  fd: number,
  buffer: ArrayBuffer | string,
  options?: WriteOptions
): number
```

Writes data to a file. This API returns the result synchronously.

**Since:** 9

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-unnamed-declare function writeSync(  fd: number,  buffer: ArrayBuffer | string,  options?: WriteOptions): number--><!--Device-unnamed-declare function writeSync(  fd: number,  buffer: ArrayBuffer | string,  options?: WriteOptions): number-End-->

**System capability:** SystemCapability.FileManagement.File.FileIO

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| fd | number | Yes | FD of the file. |
| buffer | ArrayBuffer &#124; string | Yes | Data to write. It can be a string or data from a buffer. |
| options | object | No | The options are as follows:<br>           - **offset** (number): start position to write the data in the file, in bytes. This parameter is optional.   By default, data is written from the current position.<br>           - **length** (number): length of the data to write, in bytes. This parameter is optional. The default value is   the buffer length.<br>           - **encoding** (string): format of the data to be encoded when the data is a string. The   default value is **'utf-8'**, which is the only value supported currently.<br>**Since:** 9 - 10 |
| options | [WriteOptions](arkts-corefile-file-fs-writeoptions-i.md) | No | The options are as follows:<br>           - **offset** (number): start position to write the data in the file, in bytes. This parameter is optional.   By default, data is written from the current position.<br>           - **length** (number): length of the data to write, in bytes. This parameter is optional. The default   value is the buffer length.<br>           - **encoding** (string): format of the data to be encoded when the data is a string. The   default value is **'utf-8'**, which is the only value supported currently.<br>**Since:** 11 |

**Return value:**

| Type | Description |
| --- | --- |
| number | Length of the data written, in bytes. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| 13900001 | Operation not permitted |
| 13900004 | Interrupted system call |
| 13900005 | I/O error |
| 13900008 | Bad file descriptor |
| 13900010 | Try again |
| 13900013 | Bad address |
| 13900020 | Invalid argument |
| 13900024 | File too large |
| 13900025 | No space left on device |
| 13900034 | Operation would block |
| 13900041 | Quota exceeded |
| 13900042 | Unknown error |
