
# GetOrder200ResponseReturnInfoLinesInner


## Properties

Name | Type
------------ | -------------
`orderLineId` | string
`returnOfOrderLineId` | string
`reasonId` | string
`comment` | string
`condition` | string
`photoIds` | Array&lt;string&gt;

## Example

```typescript
import type { GetOrder200ResponseReturnInfoLinesInner } from '@zippendo/sdk'

// TODO: Update the object below with actual values
const example = {
  "orderLineId": clz9k2f0a0031abcdretline1,
  "returnOfOrderLineId": clz9k2f0a0020abcdline0001,
  "reasonId": clz9k2f0a0011abcdreason1,
  "comment": Too small.,
  "condition": restock,
  "photoIds": ["clz9k2f0a0040abcdphoto001"],
} satisfies GetOrder200ResponseReturnInfoLinesInner

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetOrder200ResponseReturnInfoLinesInner
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


