
# ExperimentVariantConfidence


## Properties

Name | Type
------------ | -------------
`variantId` | number
`order` | number
`confidence` | [ExperimentVariantResultConfidence](ExperimentVariantResultConfidence.md)

## Example

```typescript
import type { ExperimentVariantConfidence } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "variantId": 2,
  "order": 1,
  "confidence": null,
} satisfies ExperimentVariantConfidence

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ExperimentVariantConfidence
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


