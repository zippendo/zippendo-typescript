
# ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf


## Properties

Name | Type
------------ | -------------
`type` | string
`match` | string
`skus` | Array&lt;string&gt;
`shippingPrice` | number
`currency` | string

## Example

```typescript
import type { ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf } from '@zippendo/sdk'

// TODO: Update the object below with actual values
const example = {
  "type": products,
  "match": containsNone,
  "skus": ["SOFA-*","TABLE-140"],
  "shippingPrice": 300,
  "currency": DKK,
} satisfies ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


