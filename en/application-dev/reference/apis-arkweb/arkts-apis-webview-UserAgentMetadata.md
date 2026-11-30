# Class (UserAgentMetadata)
<!--Kit: ArkWeb-->
<!--Subsystem: Web-->
<!--Owner: @aohui-->
<!--Designer: @xuefuzhang-->
<!--Tester: @ghiker-->
<!--Adviser: @HelloShuo-->
<!-- md-trans-meta sourceCommit=35acf9f6dbe1dc3bc403add82efb1e837851d947 translatedAt=2026-11-25T13:28:15.453Z pushedAt=2026-11-27T08:55:22.830Z nl=1 -->

UserAgentMetadata is a class in the ArkWeb framework used to configure the complete metadata for User-Agent Client Hints. User-Agent Client Hints is a modern HTTP request header mechanism that reports client information to the server through a set of Sec-CH-UA series headers, replacing the traditional User-Agent string to achieve more secure and more granular browser identity identification. Through UserAgentMetadata, apps can customize all client information fields reported by the Web component to the server.

> **NOTE**
>
> - The initial APIs of this module are supported since API version 24. Updates will be marked with a superscript to indicate their earliest API version.
>
> - The initial APIs of this class are supported since API version 24.
>
> - The sample effect is subject to the actual device.

## setBrandVersionList

setBrandVersionList(brandVersionList: Array\<UserAgentBrandVersion>): void

Sets the brand and version information.

**System capability**: SystemCapability.Web.Webview.Core

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name             | Type   | Mandatory  |  Description|
| ------------------ | ------- | ---- | ------------- |
| brandVersionList | Array\<[UserAgentBrandVersion](./arkts-apis-webview-UserAgentBrandVersion.md)> | Yes  | **Sec-CH-UA-Full-Version-List** of the request header. If this parameter is left empty, the default ArkWeb value is used.|

**Example**

For details about the sample code, see [setUserAgentClientHintsEnabled](./arkts-apis-webview-WebviewController.md#setuseragentclienthintsenabled24).

## getBrandVersionList

getBrandVersionList(): Array\<UserAgentBrandVersion>

Obtains the brand and version information list.

> **NOTE**
>
> - If the developer does not call [setUserAgentMetadata](./arkts-apis-webview-WebviewController.md#setuseragentmetadata24) for the current User-Agent to set custom metadata, the ArkWeb default value is: [{"brand":"Chromium","version":[ChromeCompatibleVersion](../../web/web-default-userAgent.md#default-user-agent-structure)}, {"brand":"ArkWeb","version":[OSVersion](../../web/web-default-userAgent.md#default-user-agent-structure)}].
>
> - If it is a UserAgentMetadata instance manually constructed by the developer and no property is explicitly set, each field is initialized with the default value of its type (such as an empty string for the string type).

**System capability**: SystemCapability.Web.Webview.Core

**Model restriction**: This API can be used only in the stage model.

**Return value**

| Type   | Description                                    |
| ------- | --------------------------------------- |
| Array\<[UserAgentBrandVersion](./arkts-apis-webview-UserAgentBrandVersion.md)> | Brand and version information list.|

**Example**

For details about the sample code, see [setUserAgentClientHintsEnabled](./arkts-apis-webview-WebviewController.md#setuseragentclienthintsenabled24).

## setArchitecture

setArchitecture(arch: string): void

Sets the architecture type of the platform.

**System capability**: SystemCapability.Web.Webview.Core

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name             | Type   | Mandatory  |  Description|
| ------------------ | ------- | ---- | ------------- |
| arch | string | Yes  | **Sec-CH-UA-Arch** of the request header. If this parameter is left empty, the default ArkWeb value is used.|

**Example**

For details about the sample code, see [setUserAgentClientHintsEnabled](./arkts-apis-webview-WebviewController.md#setuseragentclienthintsenabled24).

## getArchitecture

getArchitecture(): string

Obtains the architecture type of the platform.

> **NOTE**
>
> - If the developer does not call [setUserAgentMetadata](./arkts-apis-webview-WebviewController.md#setuseragentmetadata24) for the current User-Agent to set custom metadata, the ArkWeb default value is: "".
>
> - If it is a UserAgentMetadata instance manually constructed by the developer and no property is explicitly set, each field is initialized with the default value of its type (such as an empty string for the string type).

**System capability**: SystemCapability.Web.Webview.Core

**Model restriction**: This API can be used only in the stage model.

**Return value**

| Type   | Description                                    |
| ------- | --------------------------------------- |
| string | Platform architecture type.|

**Example**

For details about the sample code, see [setUserAgentClientHintsEnabled](./arkts-apis-webview-WebviewController.md#setuseragentclienthintsenabled24).

## setBitness

setBitness(bitness: string): void

Sets the bitness type of the platform.

**System capability**: SystemCapability.Web.Webview.Core

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name             | Type   | Mandatory  |  Description|
| ------------------ | ------- | ---- | ------------- |
| bitness | string | Yes | Corresponds to the Sec-CH-UA-Bitness request header. If empty, the default value of ArkWeb is used. |

**Example**

For details about the sample code, see [setUserAgentClientHintsEnabled](./arkts-apis-webview-WebviewController.md#setuseragentclienthintsenabled24).

## getBitness

getBitness(): string

Obtains the bitness type of the platform.

> **NOTE**
>
> - If the developer does not call [setUserAgentMetadata](./arkts-apis-webview-WebviewController.md#setuseragentmetadata24) for the current User-Agent to set custom metadata, the ArkWeb default value is: Desktop: "64", other devices: "".
>
> - If it is a UserAgentMetadata instance manually constructed by the developer and no property is explicitly set, each field is initialized with the default value of its type (such as an empty string for the string type).

**System capability**: SystemCapability.Web.Webview.Core

**Model restriction**: This API can be used only in the stage model.

**Return value**

| Type   | Description                                    |
| ------- | --------------------------------------- |
| string | Bitness type of the platform.|

**Example**

For details about the sample code, see [setUserAgentClientHintsEnabled](./arkts-apis-webview-WebviewController.md#setuseragentclienthintsenabled24).

## setFormFactors

setFormFactors(formFactors: Array\<UserAgentFormFactor>): void

Sets the device form, such as the mobile phone or tablet.

**System capability**: SystemCapability.Web.Webview.Core

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name             | Type   | Mandatory  |  Description|
| ------------------ | ------- | ---- | ------------- |
| formFactors | Array\<[UserAgentFormFactor](./arkts-apis-webview-e.md#useragentformfactor24)> | Yes  | **Sec-CH-UA-Form-Factor** of the request header. If this parameter is left empty, the default ArkWeb value is used.|

**Example**

For details about the sample code, see [setUserAgentClientHintsEnabled](./arkts-apis-webview-WebviewController.md#setuseragentclienthintsenabled24).

## getFormFactors

getFormFactors(): Array\<UserAgentFormFactor>

Obtains the device form, such as the mobile phone or tablet.

> **NOTE**
>
> - If the developer does not call [setUserAgentMetadata](./arkts-apis-webview-WebviewController.md#setuseragentmetadata24) for the current User-Agent to set custom metadata, the ArkWeb default value is: phone: "Mobile", watch: "Watch", car: "Automotive", PC: "Desktop", tablet: "Tablet".
>
> - If it is a UserAgentMetadata instance manually constructed by the developer and no property is explicitly set, each field is initialized with the default value of its type (such as an empty string for the string type).

**System capability**: SystemCapability.Web.Webview.Core

**Model restriction**: This API can be used only in the stage model.

**Return value**

| Type   | Description                                    |
| ------- | --------------------------------------- |
| Array\<[UserAgentFormFactor](./arkts-apis-webview-e.md#useragentformfactor24)> | Device form information.|

**Example**

For details about the sample code, see [setUserAgentClientHintsEnabled](./arkts-apis-webview-WebviewController.md#setuseragentclienthintsenabled24).

## setFullVersion

setFullVersion(fullVersion: string): void

Sets the full version number.

**System capability**: SystemCapability.Web.Webview.Core

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name             | Type   | Mandatory  |  Description|
| ------------------ | ------- | ---- | ------------- |
| fullVersion | string | Yes  | **Sec-CH-UA-Full-Version** of the request header. If this parameter is left empty, the default ArkWeb value is used.|

**Example**

For details about the sample code, see [setUserAgentClientHintsEnabled](./arkts-apis-webview-WebviewController.md#setuseragentclienthintsenabled24).

## getFullVersion

getFullVersion(): string

Obtains the full version number.

> **NOTE**
>
> - If the developer does not call [setUserAgentMetadata](./arkts-apis-webview-WebviewController.md#setuseragentmetadata24) for the current User-Agent to set custom metadata, the ArkWeb default value is: "".
>
> - If it is a UserAgentMetadata instance manually constructed by the developer and no property is explicitly set, each field is initialized with the default value of its type (such as an empty string for the string type).

**System capability**: SystemCapability.Web.Webview.Core

**Model restriction**: This API can be used only in the stage model.

**Return value**

| Type   | Description                                    |
| ------- | --------------------------------------- |
| string | Full version number.|

**Example**

For details about the sample code, see [setUserAgentClientHintsEnabled](./arkts-apis-webview-WebviewController.md#setuseragentclienthintsenabled24).

## setMobile

setMobile(isMobile: boolean): void

Sets whether the device is a mobile device.

**System capability**: SystemCapability.Web.Webview.Core

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name             | Type   | Mandatory  |  Description|
| ------------------ | ------- | ---- | ------------- |
| isMobile | boolean | Yes | Whether the device is a mobile device. Corresponds to the Sec-CH-UA-Mobile request header. The value true means the device is a mobile device, and false means the opposite. |

**Example**

For details about the sample code, see [setUserAgentClientHintsEnabled](./arkts-apis-webview-WebviewController.md#setuseragentclienthintsenabled24).

## getMobile

getMobile(): boolean

Obtains whether the device is a mobile device.

> **NOTE**
>
> - If the developer does not call [setUserAgentMetadata](./arkts-apis-webview-WebviewController.md#setuseragentmetadata24) for the current User-Agent to set custom metadata, the ArkWeb default value is: phone: true, watch, car, tablet, large screen: false.
>
> - If it is a UserAgentMetadata instance manually constructed by the developer and no property is explicitly set, each field is initialized with the default value of its type (such as an empty string for the string type).

**System capability**: SystemCapability.Web.Webview.Core

**Model restriction**: This API can be used only in the stage model.

**Return value**

| Type   | Description                                    |
| ------- | --------------------------------------- |
| boolean | Whether the device is a mobile device. **true** means yes; **false** otherwise.|

**Example**

For details about the sample code, see [setUserAgentClientHintsEnabled](./arkts-apis-webview-WebviewController.md#setuseragentclienthintsenabled24).

## setModel

setModel(model: string): void

Sets the device model.

**System capability**: SystemCapability.Web.Webview.Core

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name             | Type   | Mandatory  |  Description|
| ------------------ | ------- | ---- | ------------- |
| model | string | Yes | Value of the Sec-CH-UA-Model request header. If empty, the default value of ArkWeb is used. |

**Example**

For details about the sample code, see [setUserAgentClientHintsEnabled](./arkts-apis-webview-WebviewController.md#setuseragentclienthintsenabled24).

## getModel

getModel(): string

It is used to obtain the device model.

> **NOTE**
>
> - If the developer does not call [setUserAgentMetadata](./arkts-apis-webview-WebviewController.md#setuseragentmetadata24) for the current User-Agent to set custom metadata, the ArkWeb default value is: phone: obtains the device model based on const.product.model; watch, large screen, car, PC, tablet: "".
>
> - If it is a UserAgentMetadata instance manually constructed by the developer and no property is explicitly set, each field is initialized with the default value of its type (such as an empty string for the string type).

**System capability**: SystemCapability.Web.Webview.Core

**Model restriction**: This API can be used only in the stage model.

**Return value**

| Type   | Description                                    |
| ------- | --------------------------------------- |
| string | Device model.|

**Example**

For details about the sample code, see [setUserAgentClientHintsEnabled](./arkts-apis-webview-WebviewController.md#setuseragentclienthintsenabled24).

## setPlatform

setPlatform(platform: string): void

Sets the OS name.

**System capability**: SystemCapability.Web.Webview.Core

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name             | Type   | Mandatory  |  Description|
| ------------------ | ------- | ---- | ------------- |
| platform | string | Yes  | **Sec-CH-UA-Platform** of the request header. If this parameter is left empty, the default ArkWeb value is used.|

**Example**

For details about the sample code, see [setUserAgentClientHintsEnabled](./arkts-apis-webview-WebviewController.md#setuseragentclienthintsenabled24).

## getPlatform

getPlatform(): string

Obtains the OS name.

> **NOTE**
>
> - If the developer does not call [setUserAgentMetadata](./arkts-apis-webview-WebviewController.md#setuseragentmetadata24) for the current User-Agent to set custom metadata, the ArkWeb default value is: "OpenHarmony".
>
> - If it is a UserAgentMetadata instance manually constructed by the developer and no property is explicitly set, each field is initialized with the default value of its type (such as an empty string for the string type).

**System capability**: SystemCapability.Web.Webview.Core

**Model restriction**: This API can be used only in the stage model.

**Return value**

| Type   | Description                                    |
| ------- | --------------------------------------- |
| string | OS name.|

**Example**

For details about the sample code, see [setUserAgentClientHintsEnabled](./arkts-apis-webview-WebviewController.md#setuseragentclienthintsenabled24).

## setPlatformVersion

setPlatformVersion(platformVersion: string): void

Sets the OS version.

**System capability**: SystemCapability.Web.Webview.Core

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name             | Type   | Mandatory  |  Description|
| ------------------ | ------- | ---- | ------------- |
| platformVersion | string | Yes  | **Sec-CH-UA-Platform-Version** of the request header. If this parameter is left empty, the default ArkWeb value is used.|

**Example**

For details about the sample code, see [setUserAgentClientHintsEnabled](./arkts-apis-webview-WebviewController.md#setuseragentclienthintsenabled24).

## getPlatformVersion

getPlatformVersion(): string

Obtains the OS version.

> **NOTE**
>
> - If the developer does not call [setUserAgentMetadata](./arkts-apis-webview-WebviewController.md#setuseragentmetadata24) for the current User-Agent to set custom metadata, the ArkWeb default value is: follows the OpenHarmony platform version number rule, same as const.product.os.dist.version.
>
> - If it is a UserAgentMetadata instance manually constructed by the developer and no property is explicitly set, each field is initialized with the default value of its type (such as an empty string for the string type).

**System capability**: SystemCapability.Web.Webview.Core

**Model restriction**: This API can be used only in the stage model.

**Return value**

| Type   | Description                                    |
| ------- | --------------------------------------- |
| string | OS version.|

**Example**

For details about the sample code, see [setUserAgentClientHintsEnabled](./arkts-apis-webview-WebviewController.md#setuseragentclienthintsenabled24).

## setWow64

setWow64(isWow64: boolean): void

Sets whether the binary file runs in 32-bit mode on a 64-bit Windows.

**System capability**: SystemCapability.Web.Webview.Core

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name             | Type   | Mandatory  |  Description|
| ------------------ | ------- | ---- | ------------- |
| isWow64 | boolean | Yes | Corresponds to the Sec-CH-UA-WoW64 request header. Whether the binary file is running in 32-bit mode on 64-bit Windows. The value **true** means yes, and **false** means no. |

**Example**

For details about the sample code, see [setUserAgentClientHintsEnabled](./arkts-apis-webview-WebviewController.md#setuseragentclienthintsenabled24).

## getWow64

getWow64(): boolean

Checks whether the binary file runs in 32-bit mode on a 64-bit Windows.

> **NOTE**
>
> - If the developer does not call [setUserAgentMetadata](./arkts-apis-webview-WebviewController.md#setuseragentmetadata24) for the current User-Agent to set custom metadata, the ArkWeb default value is: false.
>
> - If it is a UserAgentMetadata instance manually constructed by the developer and no property is explicitly set, each field is initialized with the default value of its type (such as an empty string for the string type).

**System capability**: SystemCapability.Web.Webview.Core

**Model restriction**: This API can be used only in the stage model.

**Return value**

| Type   | Description                                    |
| ------- | --------------------------------------- |
| boolean | Whether the binary file runs in 32-bit mode on a 64-bit Windows. **true** means yes; **false** otherwise.|

**Example**

For details about the sample code, see [setUserAgentClientHintsEnabled](./arkts-apis-webview-WebviewController.md#setuseragentclienthintsenabled24).
