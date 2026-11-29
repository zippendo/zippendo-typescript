
# ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf


## Properties

Name | Type
------------ | -------------
`type` | string
`match` | string
`skus` | Array&lt;string&gt;

## Example

```typescript
import type { ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf } from '@zippendo/sdk'

// TODO: Update the object below with actual values
const example = {
  "type": products,
  "match": containsNone,
  "skus": ["SOFA-*","TABLE-140"],
} satisfies ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


