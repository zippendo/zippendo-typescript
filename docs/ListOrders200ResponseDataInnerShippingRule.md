
# ListOrders200ResponseDataInnerShippingRule

The shipping rule selected for the order. Null when it has none, or when the rule belongs to a brand other than the one you are viewing.

## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`internalName` | string

## Example

```typescript
import type { ListOrders200ResponseDataInnerShippingRule } from '@zippendo/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": rule_3c4d5e6f,
  "name": Domestic standard,
  "internalName": GLS DK under 100,
} satisfies ListOrders200ResponseDataInnerShippingRule

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ListOrders200ResponseDataInnerShippingRule
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


