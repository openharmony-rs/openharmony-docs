# tee_log.h

## Overview

Provides TEE log APIs.<br> Reference of TEE log APIs and internal definitions.

**Library**: NA

**System capability**: SystemCapability.Tee.TeeClient

**Since**: 20

**Related module**: [TeeTrusted](capi-tee-kit-teetrusted.md)

## Summary

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [LOG_LEVEL](#log_level) | LOG_LEVEL | Enumerates the levels of the log. |

### Macros

| Name | Description |
| -- | -- |
| TA_LOG_LEVEL_ERROR   0 | Defines the ERROR level of the TA log.<br>**Since**: 20 |
| TA_LOG_LEVEL_WARNING 1 | Defines the WARNING level of the TA log.<br>**Since**: 20 |
| TA_LOG_LEVEL_INFO    2 | Defines the INFO level of the TA log.<br>**Since**: 20 |
| TA_LOG_LEVEL_DEBUG   3 | Defines the DEBUG level of the TA log.<br>**Since**: 20 |
| TA_LOG_LEVEL_VERBO   4 | Defines the VERBO level of the TA log.<br>**Since**: 20 |
| TA_LOG_LEVEL_DEFAULT  TA_LOG_LEVEL_INFO | Defines the default level of the TA log.<br>**Since**: 20 |
| TA_LOG_LEVEL TA_LOG_LEVEL_DEFAULT | Defines the default level of the TA log. {@code TA_LOG_LEVEL} can be redefined by TA developers<br>**Since**: 20 |
| TAG_VERB  "[verb]" | Defines the tag of the VERBO level TA log.<br>**Since**: 20 |
| TAG_DEBUG "[debug]" | Defines the tag of the DEBUG level TA log.<br>**Since**: 20 |
| TAG_INFO  "[info]" | Defines the tag of the INFO level TA log.<br>**Since**: 20 |
| TAG_WARN  "[warn]" | Defines the tag of the WARNING level TA log.<br>**Since**: 20 |
| TAG_ERROR "[error]" | Defines the tag of the ERROR level TA log.<br>**Since**: 20 |
| tlogv(fmt, args...)  tee_print_driver(LOG_LEVEL_VERBO, DRIVER_LOG_TAG, "%s %d:" fmt "", TAG_VERB, \_\_LINE\_\_, ##args) | Defines the API to print TEE log at the VERBO level.<br>**Since**: 20 |
| tlogv(fmt, args...) tee_print(LOG_LEVEL_VERBO, "%s %d:" fmt "", TAG_VERB, \_\_LINE\_\_, ##args) | Defines the API to print TEE log at the VERBO level.<br>**Since**: 20 |
| tlogv(fmt, args...)  do {                     } while (0) | Defines the API to print TEE log at the VERBO level.<br>**Since**: 20 |
| tlogd(fmt, args...)  tee_print_driver(LOG_LEVEL_DEBUG, DRIVER_LOG_TAG, "%s %d:" fmt "", TAG_DEBUG, \_\_LINE\_\_, ##args) | Defines the API to print TEE log at the DEBUG level.<br>**Since**: 20 |
| tlogd(fmt, args...) tee_print(LOG_LEVEL_DEBUG, "%s %d:" fmt "", TAG_DEBUG, \_\_LINE\_\_, ##args) | Defines the API to print TEE log at the DEBUG level.<br>**Since**: 20 |
| tlogd(fmt, args...)  do {                     } while (0) | Defines the API to print TEE log at the DEBUG level.<br>**Since**: 20 |
| tlogi(fmt, args...)  tee_print_driver(LOG_LEVEL_INFO, DRIVER_LOG_TAG, "%s %d:" fmt "", TAG_INFO, \_\_LINE\_\_, ##args) | Defines the API to print TEE log at the INFO level.<br>**Since**: 20 |
| tlogi(fmt, args...) tee_print(LOG_LEVEL_INFO, "%s %d:" fmt "", TAG_INFO, \_\_LINE\_\_, ##args) | Defines the API to print TEE log at the INFO level.<br>**Since**: 20 |
| tlogi(fmt, args...)  do {                     } while (0) | Defines the API to print TEE log at the INFO level.<br>**Since**: 20 |
| tlogw(fmt, args...)  tee_print_driver(LOG_LEVEL_WARN, DRIVER_LOG_TAG, "%s %d:" fmt "", TAG_WARN, \_\_LINE\_\_, ##args) | Defines the API to print TEE log at the WARNING level.<br>**Since**: 20 |
| tlogw(fmt, args...) tee_print(LOG_LEVEL_WARN, "%s %d:" fmt "", TAG_WARN, \_\_LINE\_\_, ##args) | Defines the API to print TEE log at the WARNING level.<br>**Since**: 20 |
| tlogw(fmt, args...)  do {                     } while (0) | Defines the API to print TEE log at the WARNING level.<br>**Since**: 20 |
| tloge(fmt, args...)  tee_print_driver(LOG_LEVEL_ERROR, DRIVER_LOG_TAG, "%s %d:" fmt " ", TAG_ERROR, \_\_LINE\_\_, ##args) | Defines the API to print TEE log at the ERROR level.<br>**Since**: 20 |
| tloge(fmt, args...) tee_print(LOG_LEVEL_ERROR, "%s %d:" fmt " ", TAG_ERROR, \_\_LINE\_\_, ##args) | Defines the API to print TEE log at the ERROR level.<br>**Since**: 20 |
| tloge(fmt, args...) printf("[%s] %s %d:" fmt " ", g_debug_prefix, TAG_ERROR, \_\_LINE\_\_, ##args) | Defines the API to print TEE log at the ERROR level.<br>**Since**: 20 |
| tloge(fmt, args...)  do {                     } while (0) | Defines the API to print TEE log at the ERROR level.<br>**Since**: 20 |

### Functions

| Name | Description |
| -- | -- |
| [void uart_cprintf(const char \*fmt, ...)](#uart_cprintf) | Provides to print UART logs. |
| [void uart_printf_func(const char \*fmt, ...)](#uart_printf_func) | Provides to print UART logs. |
| [void tee_print(LOG_LEVEL log_level, const char \*fmt, ...)](#tee_print) | Provides to print TEE logs. |
| [void tee_print_driver(LOG_LEVEL log_level, const char \*log_tag, const char \*fmt, ...)](#tee_print_driver) | Provides to print TEE driver logs. |

### Variables

| Name | Description |
| -- | -- |
| const char \*g_debug_prefix | Defines the debug prefix string.<br>**Since**: 20<br>**System capability**: SystemCapability.Tee.TeeClient<br><!--Device-const char *g_debug_prefix--><!--Device-const char *g_debug_prefix-End--> |

## Enum type description

### LOG_LEVEL

```c
enum LOG_LEVEL
```

**Description**

Enumerates the levels of the log.

<!--Device-enum LOG_LEVEL--><!--Device-enum LOG_LEVEL-End-->

**System capability**: SystemCapability.Tee.TeeClient

**Since**: 20

| Enum item | Description |
| -- | -- |
| LOG_LEVEL_ERROR = 0 | Error level log.<br><!--Device-LOG_LEVEL_ERROR = 0--><!--Device-LOG_LEVEL_ERROR = 0-End--> |
| LOG_LEVEL_WARN = 1 | Warning level log.<br><!--Device-LOG_LEVEL_WARN = 1--><!--Device-LOG_LEVEL_WARN = 1-End--> |
| LOG_LEVEL_INFO = 2 | Information level log.<br><!--Device-LOG_LEVEL_INFO = 2--><!--Device-LOG_LEVEL_INFO = 2-End--> |
| LOG_LEVEL_DEBUG = 3 | Debug level log.<br><!--Device-LOG_LEVEL_DEBUG = 3--><!--Device-LOG_LEVEL_DEBUG = 3-End--> |
| LOG_LEVEL_VERBO = 4 | Verbose level log.<br><!--Device-LOG_LEVEL_VERBO = 4--><!--Device-LOG_LEVEL_VERBO = 4-End--> |
| LOG_LEVEL_ON = 5 | On level log.<br><!--Device-LOG_LEVEL_ON = 5--><!--Device-LOG_LEVEL_ON = 5-End--> |


## Function description

### uart_cprintf()

```c
void uart_cprintf(const char *fmt, ...)
```

**Description**

Provides to print UART logs.

<!--Device-void uart_cprintf(const char *fmt, ...)--><!--Device-void uart_cprintf(const char *fmt, ...)-End-->

**System capability**: SystemCapability.Tee.TeeClient

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*fmt | [IN] The log information. |

### uart_printf_func()

```c
void uart_printf_func(const char *fmt, ...)
```

**Description**

Provides to print UART logs.

<!--Device-void uart_printf_func(const char *fmt, ...)--><!--Device-void uart_printf_func(const char *fmt, ...)-End-->

**System capability**: SystemCapability.Tee.TeeClient

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*fmt | [IN] The log information. |

### tee_print()

```c
void tee_print(LOG_LEVEL log_level, const char *fmt, ...)
```

**Description**

Provides to print TEE logs.

<!--Device-void tee_print(LOG_LEVEL log_level, const char *fmt, ...)--><!--Device-void tee_print(LOG_LEVEL log_level, const char *fmt, ...)-End-->

**System capability**: SystemCapability.Tee.TeeClient

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [LOG_LEVEL](capi-tee-log-h.md#log_level) log_level | [IN] The level of the log. |
| const char \*fmt | [IN] The log information. |

### tee_print_driver()

```c
void tee_print_driver(LOG_LEVEL log_level, const char *log_tag, const char *fmt, ...)
```

**Description**

Provides to print TEE driver logs.

<!--Device-void tee_print_driver(LOG_LEVEL log_level, const char *log_tag, const char *fmt, ...)--><!--Device-void tee_print_driver(LOG_LEVEL log_level, const char *log_tag, const char *fmt, ...)-End-->

**System capability**: SystemCapability.Tee.TeeClient

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [LOG_LEVEL](capi-tee-log-h.md#log_level) log_level | [IN] The level of the log. |
| const char \*log_tag | [IN] The tag of the log. |
| const char \*fmt | [IN] The log information. |


