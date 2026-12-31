
# RisksConfig

Read-only deployment configuration for the Risks dashboard, managed by Talon.One support.

## Properties

Name | Type
------------ | -------------
`retentionPeriodDays` | number

## Example

```typescript
import type { RisksConfig } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "retentionPeriodDays": 30,
} satisfies RisksConfig

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RisksConfig
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


