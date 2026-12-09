
# GetOrder200ResponseReturnInfoRefund

The refund\'s details.

## Properties

Name | Type
------------ | -------------
`amount` | number
`currency` | string
`externalId` | string
`refundedAt` | string
`error` | string

## Example

```typescript
import type { GetOrder200ResponseReturnInfoRefund } from '@zippendo/sdk'

// TODO: Update the object below with actual values
const example = {
  "amount": 759,
  "currency": DKK,
  "externalId": 952271012,
  "refundedAt": 2026-06-26T10:00:00.000Z,
  "error": shop_unreachable,
} satisfies GetOrder200ResponseReturnInfoRefund

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetOrder200ResponseReturnInfoRefund
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


