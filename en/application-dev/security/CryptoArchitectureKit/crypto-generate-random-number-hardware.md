# Generating Secure Random Numbers with Hardware Entropy Sources (ArkTS)

<!--Kit: Crypto Architecture Kit-->
<!--Subsystem: Security-->
<!--Owner: @zxz--3-->
<!--Designer: @lanming-->
<!--Tester: @PAFT-->
<!--Adviser: @zengyawen-->
<!-- md-trans-meta sourceCommit=231a496090a72dd35dfe91945f0007ed07d9eb1e translatedAt=2026-11-28T00:57:21.928Z pushedAt=2026-11-28T01:24:33.866Z nl=1 -->

Starting from API version 21, a hardware entropy source can be used to generate secure random numbers.

Random numbers are used to generate temporary session keys and asymmetric encryption algorithm keys. In encryption and decryption, a secure random number generator must feature randomness, unrepeatability, and unpredictability.

Using a more secure entropy source, for random numbers, means "results are difficult to guess or reproduce," which is the quantitative embodiment of "true randomness."
<!--Del-->You need to use HUKS for generating random numbers with hardware entropy sources. For systems or devices with a secure environment (such as TEE and secure chip), after the hardware entropy source is enabled, the secure random number (with hardware entropy source) is obtained from the TEE through HUKS as the entropy source of the algorithm library. The secure environment depends on the hardware. The implementation in the open source repository is simulated, and subject to adaptation by OEM vendors.<!--DelEnd-->

You need to call the [HUKS](../../../application-dev/security/UniversalKeystoreKit/huks-overview.md) APIs to implement the hardware entropy source.

You can call APIs to:

- Generate a secure random number of the specified length and use it to generate a key.

- Enable the hardware entropy source.

- Specify a random seed to generate a series of random sequences.

It will be helpful if you have basic knowledge of encryption and decryption and understand the following basic concepts:

- **Internal state**

  A value in the random number generator memory. The same internal state produces a random number of the same sequence.

- **Random seed**

  A number used to initialize the internal state of a pseudorandom number generator. The random number generator generates a series of random sequences based on the seeds.

  In the OpenSSL implementation, the internal state of the random number generator changes continuously. Therefore, the generated random number sequences are different even if the same seed is used.

## Supported Algorithms and Specifications

After the hardware entropy source is set, use the **RAND_priv_bytes** API of OpenSSL to generate secure random numbers.

| Algorithm| Length (Byte)|
| -------- | -------- |
| CTR_DRBG | [1, INT_MAX] |

## How to Develop

1. Call [cryptoFramework.createRandom](../../reference/apis-crypto-architecture-kit/js-apis-cryptoFramework.md#cryptoframeworkcreaterandom) to create a **Random** instance.

2. Call [rand.enableHardwareEntropy](../../reference/apis-crypto-architecture-kit/js-apis-cryptoFramework.md#enablehardwareentropy21) to enable the hardware entropy source.

3. (Optional) Call [Random.setSeed](../../reference/apis-crypto-architecture-kit/js-apis-cryptoFramework.md#setseed) to set a seed for the random number generator.

4. Call [Random.generateRandom](../../reference/apis-crypto-architecture-kit/js-apis-cryptoFramework.md#generaterandom) or [Random.generateRandomSync](../../reference/apis-crypto-architecture-kit/js-apis-cryptoFramework.md#generaterandomsync10) to generate a secure random number.

   The length of the random number to generate ranges from **1** to **INT_MAX**, in bytes.

- Return the result using **await**:
  <!-- @[secure_hard_ware_random_number_generation_await](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Security/CryptoArchitectureKit/SecureHardWareRandomNumberGeneration/entry/src/main/ets/pages/Await.ets) -->
  
  ``` TypeScript
  
  import { cryptoFramework } from '@kit.CryptoArchitectureKit';
  import { BusinessError } from '@kit.BasicServicesKit';
  
  async function doRand() {
    try {
      let rand = cryptoFramework.createRandom();
      rand.enableHardwareEntropy();
      let seed = new Uint8Array([1, 2, 3]);
      rand.setSeed({ data: seed });
      let len = 12;
      let randOutput = await rand.generateRandom(len);
      console.info('rand output: ' + randOutput.data);
    } catch (err) {
      let e: BusinessError = err as BusinessError;
      console.error(`call failed: errCode: ${e.code}, errMsg: ${e.message}`);
      // ...
    }
  }
  ```


- Return the result synchronously:
  <!-- @[secure_hard_ware_random_number_generation_sync](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Security/CryptoArchitectureKit/SecureHardWareRandomNumberGeneration/entry/src/main/ets/pages/Sync.ets) -->
  
  ``` TypeScript
  
  import { cryptoFramework } from '@kit.CryptoArchitectureKit';
  import { BusinessError } from '@kit.BasicServicesKit';
  
  function doRandBySync() {
    let rand = cryptoFramework.createRandom();
    rand.enableHardwareEntropy();
    let len = 24; // Generate a 24-byte random number.
    try {
      let randData = rand.generateRandomSync(len);
      if (randData.data.length !== 0) {
        console.info('[Sync]: rand result: ' + randData.data);
      } else {
        console.error('[Sync]: get rand result: fail!');
        // ...
      }
    } catch (error) {
      let e: BusinessError = error as BusinessError;
      console.error(`do rand failed: errCode: ${e.code}, message: ${e.message}`);
      // ...
    }
  }
  ```

