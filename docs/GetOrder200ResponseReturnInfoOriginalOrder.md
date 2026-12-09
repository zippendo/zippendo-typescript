
# GetOrder200ResponseReturnInfoOriginalOrder

The sale this order returns; null once that sale is deleted.

## Properties

Name | Type
------------ | -------------
`orderId` | string
`orderNumber` | string

## Example

```typescript
import type { GetOrder200ResponseReturnInfoOriginalOrder } from '@zippendo/sdk'

// TODO: Update the object below with actual values
const example = {
  "orderId": clz9k2f0a0003abcd9012mnop,
  "orderNumber": #1042,
} satisfies GetOrder200ResponseReturnInfoOriginalOrder

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetOrder200ResponseReturnInfoOriginalOrder
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


