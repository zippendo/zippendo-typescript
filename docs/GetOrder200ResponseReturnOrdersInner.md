
# GetOrder200ResponseReturnOrdersInner


## Properties

Name | Type
------------ | -------------
`orderId` | string
`orderNumber` | string
`stage` | string
`sendYourself` | boolean
`originalOrder` | [GetOrder200ResponseReturnInfoOriginalOrder](GetOrder200ResponseReturnInfoOriginalOrder.md)
`customerName` | string
`customerEmail` | string
`itemCount` | number
`reasons` | Array&lt;string&gt;
`totalAmount` | number
`currency` | string
`shipmentStatus` | string
`createdAt` | string
`receivedAt` | string
`status` | string

## Example

```typescript
import type { GetOrder200ResponseReturnOrdersInner } from '@zippendo/sdk'

// TODO: Update the object below with actual values
const example = {
  "orderId": clz9k2f0a0030abcdreturn01,
  "orderNumber": #1042-R1,
  "stage": needs_approval,
  "sendYourself": false,
  "originalOrder": null,
  "customerName": Mette Nielsen,
  "customerEmail": mette@example.dk,
  "itemCount": 2,
  "reasons": ["Wrong size"],
  "totalAmount": 1298,
  "currency": DKK,
  "shipmentStatus": dispatched,
  "createdAt": 2026-06-22T14:30:00.000Z,
  "receivedAt": 2026-06-25T09:12:00.000Z,
  "status": fulfilled,
} satisfies GetOrder200ResponseReturnOrdersInner

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetOrder200ResponseReturnOrdersInner
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


