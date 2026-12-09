
# GetOrder200ResponseReturnInfo

Return facts, on a return order only.

## Properties

Name | Type
------------ | -------------
`originalOrder` | [GetOrder200ResponseReturnInfoOriginalOrder](GetOrder200ResponseReturnInfoOriginalOrder.md)
`approvalStatus` | string
`refundStatus` | string
`fee` | [GetOrder200ResponseReturnInfoFee](GetOrder200ResponseReturnInfoFee.md)
`refund` | [GetOrder200ResponseReturnInfoRefund](GetOrder200ResponseReturnInfoRefund.md)
`sendYourself` | boolean
`customerTrackingNumber` | string
`decidedAt` | string
`rejectionReason` | string
`rejectionNote` | string
`receivedAt` | string
`lines` | [Array&lt;GetOrder200ResponseReturnInfoLinesInner&gt;](GetOrder200ResponseReturnInfoLinesInner.md)

## Example

```typescript
import type { GetOrder200ResponseReturnInfo } from '@zippendo/sdk'

// TODO: Update the object below with actual values
const example = {
  "originalOrder": null,
  "approvalStatus": not_required,
  "refundStatus": not_refunded,
  "fee": null,
  "refund": null,
  "sendYourself": false,
  "customerTrackingNumber": 00370712345678901234,
  "decidedAt": 2026-06-22T14:30:00.000Z,
  "rejectionReason": used_or_worn,
  "rejectionNote": The item has been worn.,
  "receivedAt": 2026-06-25T09:12:00.000Z,
  "lines": null,
} satisfies GetOrder200ResponseReturnInfo

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetOrder200ResponseReturnInfo
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


