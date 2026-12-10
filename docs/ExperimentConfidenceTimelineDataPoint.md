
# ExperimentConfidenceTimelineDataPoint


## Properties

Name | Type
------------ | -------------
`date` | Date
`confidence` | [ExperimentVariantResultConfidence](ExperimentVariantResultConfidence.md)
`variantConfidences` | [Array&lt;ExperimentVariantConfidence&gt;](ExperimentVariantConfidence.md)

## Example

```typescript
import type { ExperimentConfidenceTimelineDataPoint } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "date": 2024-01-15T00:00:00+07:00,
  "confidence": null,
  "variantConfidences": null,
} satisfies ExperimentConfidenceTimelineDataPoint

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ExperimentConfidenceTimelineDataPoint
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


