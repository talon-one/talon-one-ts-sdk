
# IntegrationHubMarketplaceInput


## Properties

Name | Type
------------ | -------------
`name` | string
`value` | string
`hasValue` | boolean

## Example

```typescript
import type { IntegrationHubMarketplaceInput } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "name": apiKey,
  "value": pk_live_123,
  "hasValue": true,
} satisfies IntegrationHubMarketplaceInput

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as IntegrationHubMarketplaceInput
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


