
# ListShipments200ResponseDataInnerDestination

The receiver\'s city and country, or null when the shipment has no receiver.

## Properties

Name | Type
------------ | -------------
`city` | string
`countryCode` | string

## Example

```typescript
import type { ListShipments200ResponseDataInnerDestination } from '@zippendo/sdk'

// TODO: Update the object below with actual values
const example = {
  "city": København,
  "countryCode": DK,
} satisfies ListShipments200ResponseDataInnerDestination

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ListShipments200ResponseDataInnerDestination
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


