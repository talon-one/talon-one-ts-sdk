
# NewIntegrationHubJob

The parameters of an asynchronous integration hub delivery job. The `type` field picks the job type and the shape of `params`. 

## Properties

Name | Type
------------ | -------------
`type` | string
`batchSize` | number
`params` | [IntegrationHubExpiringPointsJobParams](IntegrationHubExpiringPointsJobParams.md)

## Example

```typescript
import type { NewIntegrationHubJob } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "type": expiring_points,
  "batchSize": 1000,
  "params": null,
} satisfies NewIntegrationHubJob

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as NewIntegrationHubJob
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


