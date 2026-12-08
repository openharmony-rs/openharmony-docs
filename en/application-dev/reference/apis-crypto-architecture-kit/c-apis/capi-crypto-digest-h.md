# crypto_digest.h

## Overview

Defines the digest algorithm interfaces.

**File to Include**: <CryptoArchitectureKit/crypto_digest.h>

**Library**: libohcrypto.so

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Related module**: [CryptoDigestApi](capi-crypto-architecture-kit-cryptodigestapi.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_CryptoDigest](capi-cryptodigestapi-oh-cryptodigest.md) | OH_CryptoDigest | Digest structure, representing a digest context. |

### Functions

| Name | Description |
| -- | -- |
| [OH_Crypto_ErrCode OH_CryptoDigest_Create(const char \*algoName, OH_CryptoDigest \*\*ctx)](#oh_cryptodigest_create) | Creates a digest context based on the given algorithm name. |
| [OH_Crypto_ErrCode OH_CryptoDigest_Update(OH_CryptoDigest \*ctx, Crypto_DataBlob \*in)](#oh_cryptodigest_update) | Updates digest data. |
| [OH_Crypto_ErrCode OH_CryptoDigest_Final(OH_CryptoDigest \*ctx, Crypto_DataBlob \*out)](#oh_cryptodigest_final) | Finishes the digest operation and outputs the result. |
| [uint32_t OH_CryptoDigest_GetLength(OH_CryptoDigest \*ctx)](#oh_cryptodigest_getlength) | Obtains the length of the digest result. |
| [const char \*OH_CryptoDigest_GetAlgoName(OH_CryptoDigest \*ctx)](#oh_cryptodigest_getalgoname) | Obtains the algorithm name of the digest context. |
| [void OH_DigestCrypto_Destroy(OH_CryptoDigest \*ctx)](#oh_digestcrypto_destroy) | Destroys the digest context. |

## Function description

### OH_CryptoDigest_Create()

```c
OH_Crypto_ErrCode OH_CryptoDigest_Create(const char *algoName, OH_CryptoDigest **ctx)
```

**Description**

Creates a digest context based on the given algorithm name.

<!--Device-OH_Crypto_ErrCode OH_CryptoDigest_Create(const char *algoName, OH_CryptoDigest **ctx)--><!--Device-OH_Crypto_ErrCode OH_CryptoDigest_Create(const char *algoName, OH_CryptoDigest **ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Resource release**: [OH_DigestCrypto_Destroy](#oh_digestcrypto_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*algoName | [in] Digest algorithm name. Cannot be NULL. Values: - "SHA1", "SHA224", "SHA256", "SHA384", "SHA512", "MD5", "SM3" supported since API version 12. - "SHA3-256", "SHA3-384", "SHA3-512" supported since API version 22. |
| [OH_CryptoDigest](capi-cryptodigestapi-oh-cryptodigest.md) \*\*ctx | [out] Pointer to the digest context pointer. ctx cannot be NULL, *ctx must be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_INVALID_PARAMS](capi-crypto-common-h.md#oh_crypto_errcode) if ctx is NULL, algoName is NULL, algoName is not a supported digest algorithm name.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory allocation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if the digest operation fails.</li> </ul> |

**Reference**:

[OH_CryptoDigest_Update](capi-crypto-digest-h.md#oh_cryptodigest_update) Updates digest data


### OH_CryptoDigest_Update()

```c
OH_Crypto_ErrCode OH_CryptoDigest_Update(OH_CryptoDigest *ctx, Crypto_DataBlob *in)
```

**Description**

Updates digest data.

<!--Device-OH_Crypto_ErrCode OH_CryptoDigest_Update(OH_CryptoDigest *ctx, Crypto_DataBlob *in)--><!--Device-OH_Crypto_ErrCode OH_CryptoDigest_Update(OH_CryptoDigest *ctx, Crypto_DataBlob *in)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoDigest](capi-cryptodigestapi-oh-cryptodigest.md) \*ctx | [in] Digest context. Cannot be NULL. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*in | [in] Data to be digested. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_INVALID_PARAMS](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or in is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if the digest update fails.</li> </ul> |

**Reference**:

[OH_CryptoDigest_Final](capi-crypto-digest-h.md#oh_cryptodigest_final) Finishes the digest operation and outputs the result


### OH_CryptoDigest_Final()

```c
OH_Crypto_ErrCode OH_CryptoDigest_Final(OH_CryptoDigest *ctx, Crypto_DataBlob *out)
```

**Description**

Finishes the digest operation and outputs the result.

<!--Device-OH_Crypto_ErrCode OH_CryptoDigest_Final(OH_CryptoDigest *ctx, Crypto_DataBlob *out)--><!--Device-OH_Crypto_ErrCode OH_CryptoDigest_Final(OH_CryptoDigest *ctx, Crypto_DataBlob *out)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Resource release**: [OH_Crypto_FreeDataBlob](capi-crypto-common-h.md#oh_crypto_freedatablob)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoDigest](capi-cryptodigestapi-oh-cryptodigest.md) \*ctx | [in] Digest context. Cannot be NULL. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*out | [out] Pointer to the Crypto_DataBlob structure for storing the digest result. Cannot be NULL. Initialize out to {0} before calling. Do not pre-allocate out->data. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_INVALID_PARAMS](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or out is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if the digest final operation fails.</li> </ul> |

### OH_CryptoDigest_GetLength()

```c
uint32_t OH_CryptoDigest_GetLength(OH_CryptoDigest *ctx)
```

**Description**

Obtains the length of the digest result.

<!--Device-uint32_t OH_CryptoDigest_GetLength(OH_CryptoDigest *ctx)--><!--Device-uint32_t OH_CryptoDigest_GetLength(OH_CryptoDigest *ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoDigest](capi-cryptodigestapi-oh-cryptodigest.md) \*ctx | [in] Digest context. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| uint32_t | Returns the byte length of the digest result. Note: If ctx is NULL, returns 401; for other failure cases, returns 0. |

### OH_CryptoDigest_GetAlgoName()

```c
const char *OH_CryptoDigest_GetAlgoName(OH_CryptoDigest *ctx)
```

**Description**

Obtains the algorithm name of the digest context.

<!--Device-const char *OH_CryptoDigest_GetAlgoName(OH_CryptoDigest *ctx)--><!--Device-const char *OH_CryptoDigest_GetAlgoName(OH_CryptoDigest *ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoDigest](capi-cryptodigestapi-oh-cryptodigest.md) \*ctx | [in] Digest context. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| const char \* | Returns the digest algorithm name. No need to free by the caller. Invalid after the context is destroyed. |

### OH_DigestCrypto_Destroy()

```c
void OH_DigestCrypto_Destroy(OH_CryptoDigest *ctx)
```

**Description**

Destroys the digest context.

<!--Device-void OH_DigestCrypto_Destroy(OH_CryptoDigest *ctx)--><!--Device-void OH_DigestCrypto_Destroy(OH_CryptoDigest *ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoDigest](capi-cryptodigestapi-oh-cryptodigest.md) \*ctx | [in] Digest context. |


