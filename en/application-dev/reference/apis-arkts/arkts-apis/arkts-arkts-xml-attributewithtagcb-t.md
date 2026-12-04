# AttributeWithTagCb

```TypeScript
type AttributeWithTagCb = (tagName: string, key: string, value: string) => boolean
```

The type of ParseOptions attributeWithTagCallbackFunction.All three string parameters are automatically extracted by the XML parser during parsing and cannot be directly customized by developers. Developers can only determine how to handle these existing attributes through the return value of the callback function.

**Since:** 20

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-xml-type AttributeWithTagCb = (tagName: string, key: string, value: string) => boolean--><!--Device-xml-type AttributeWithTagCb = (tagName: string, key: string, value: string) => boolean-End-->

**System capability:** SystemCapability.Utils.Lang

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| tagName | string | Yes | The tag in xml parse node |
| key | string | Yes | The key in xml parse node |
| value | string | Yes | The value in xml parse node |

**Return value:**

| Type | Description |
| --- | --- |
| boolean | whether continue to parse xml data |
