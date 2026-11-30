
# ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf1


## Properties

Name | Type
------------ | -------------
`type` | string
`match` | string
`lengthCm` | number
`widthCm` | number
`heightCm` | number
`shippingPrice` | number
`currency` | string

## Example

```typescript
import type { ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf1 } from '@zippendo/sdk'

// TODO: Update the object below with actual values
const example = {
  "type": dimensions,
  "match": allItemsFit,
  "lengthCm": 100,
  "widthCm": 50,
  "heightCm": 50,
  "shippingPrice": 300,
  "currency": DKK,
} satisfies ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf1

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf1
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


