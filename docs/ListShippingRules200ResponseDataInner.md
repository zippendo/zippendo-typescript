
# ListShippingRules200ResponseDataInner


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`internalName` | string
`description` | string
`translations` | [{ [key: string]: ListShippingRules200ResponseDataInnerTranslationsValue; }](ListShippingRules200ResponseDataInnerTranslationsValue.md)
`direction` | string
`carrierId` | string
`productId` | string
`services` | Array&lt;string&gt;
`additionalParameters` | [{ [key: string]: ListShippingRules200ResponseDataInnerAdditionalParametersValue; }](ListShippingRules200ResponseDataInnerAdditionalParametersValue.md)
`addressId` | string
`receivingCountries` | Array&lt;string&gt;
`emailNotification` | boolean
`phoneNotification` | boolean
`minWeight` | number
`maxWeight` | number
`minOrderValue` | number
`maxOrderValue` | number
`conditions` | [Array&lt;ListShippingRules200ResponseDataInnerConditionsInner&gt;](ListShippingRules200ResponseDataInnerConditionsInner.md)
`availability` | [Array&lt;ListShippingRules200ResponseDataInnerAvailabilityInner&gt;](ListShippingRules200ResponseDataInnerAvailabilityInner.md)
`productConditions` | [Array&lt;ListShippingRules200ResponseDataInnerProductConditionsInner&gt;](ListShippingRules200ResponseDataInnerProductConditionsInner.md)
`generateProformaInvoice` | boolean
`generateCommercialInvoice` | boolean
`generatePackingList` | boolean
`autoPrintLabels` | boolean
`autoPrintDocuments` | boolean
`autoPrintTrigger` | string
`labelPrinterId` | string
`documentPrinterId` | string
`returnShippingRuleId` | string
`autoCreateReturnShipment` | boolean
`orgId` | string
`brandId` | string
`createdAt` | string
`updatedAt` | string
`carrier` | [ListShippingRules200ResponseDataInnerCarrier](ListShippingRules200ResponseDataInnerCarrier.md)
`address` | [ListAddresses200ResponseDataInner](ListAddresses200ResponseDataInner.md)
`labelPrinter` | [ListShippingRules200ResponseDataInnerLabelPrinter](ListShippingRules200ResponseDataInnerLabelPrinter.md)
`documentPrinter` | [ListShippingRules200ResponseDataInnerLabelPrinter](ListShippingRules200ResponseDataInnerLabelPrinter.md)
`returnShippingRule` | [ListShippingRules200ResponseDataInnerReturnShippingRule](ListShippingRules200ResponseDataInnerReturnShippingRule.md)

## Example

```typescript
import type { ListShippingRules200ResponseDataInner } from '@zippendo/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": rule_01HZX9K2QF,
  "name": Standard DK,
  "internalName": GLS DK under 100,
  "description": Standard levering i Danmark,
  "translations": {"da":{"name":"Levering til døren","description":"Leveres inden for 1-2 hverdage"},"de":{"name":"Lieferung bis zur Haustür"},"es":{"name":"Entrega a domicilio"}},
  "direction": outbound,
  "carrierId": carr_01HZX9K2QF,
  "productId": PNL13,
  "services": ["EMAIL_NOTIFICATION"],
  "additionalParameters": {"returnFunctionality":"LABELLESS","returnQrEmail":true},
  "addressId": addr_01HZX9K2QF,
  "receivingCountries": ["DK","SE"],
  "emailNotification": true,
  "phoneNotification": false,
  "minWeight": 0,
  "maxWeight": 20,
  "minOrderValue": 0,
  "maxOrderValue": 5000,
  "conditions": [{"type":"flatRate","shippingPrice":39,"currency":"DKK"}],
  "availability": [{"type":"products","match":"containsNone","skus":["SOFA-*"]}],
  "productConditions": [{"type":"products","match":"containsAny","skus":["SOFA-*"],"shippingPrice":300,"currency":"DKK"}],
  "generateProformaInvoice": false,
  "generateCommercialInvoice": false,
  "generatePackingList": false,
  "autoPrintLabels": false,
  "autoPrintDocuments": false,
  "autoPrintTrigger": ON_BOOKING,
  "labelPrinterId": null,
  "documentPrinterId": null,
  "returnShippingRuleId": null,
  "autoCreateReturnShipment": false,
  "orgId": org_01HZX9K2QF,
  "brandId": brnd_8f3kd92ld0,
  "createdAt": 2026-06-22T09:00:00.000Z,
  "updatedAt": 2026-06-22T09:00:00.000Z,
  "carrier": null,
  "address": null,
  "labelPrinter": null,
  "documentPrinter": null,
  "returnShippingRule": null,
} satisfies ListShippingRules200ResponseDataInner

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ListShippingRules200ResponseDataInner
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


