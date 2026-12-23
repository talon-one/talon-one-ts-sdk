
# IntegrationHubExpiringPointsJobParams

The parameters of an `expiring_points` job. The job processes the events in the window `(after, before]`: `after` is exclusive and `before` is inclusive. 

## Properties

Name | Type
------------ | -------------
`loyaltyProgramId` | number
`subledgerId` | string
`minimumPoints` | number
`after` | Date
`before` | Date

## Example

```typescript
import type { IntegrationHubExpiringPointsJobParams } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "loyaltyProgramId": 12,
  "subledgerId": subledger1,
  "minimumPoints": 100,
  "after": 2026-12-01T00:00:00Z,
  "before": 2026-12-31T23:59:59Z,
} satisfies IntegrationHubExpiringPointsJobParams

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as IntegrationHubExpiringPointsJobParams
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


