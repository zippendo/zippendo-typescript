
# ListShippingRules200ResponseDataInnerReturnShippingRule


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`internalName` | string

## Example

```typescript
import type { ListShippingRules200ResponseDataInnerReturnShippingRule } from '@zippendo/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": rule_01HZX9K2QF,
  "name": Retur DK,
  "internalName": GLS retur DK,
} satisfies ListShippingRules200ResponseDataInnerReturnShippingRule

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ListShippingRules200ResponseDataInnerReturnShippingRule
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


