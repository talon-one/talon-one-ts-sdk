
# IntegrationHubMarketplaceConfigVariableValue


## Properties

Name | Type
------------ | -------------
`key` | string
`value` | string
`connectionInputs` | [Array&lt;IntegrationHubMarketplaceInput&gt;](IntegrationHubMarketplaceInput.md)
`customerConnectionId` | string

## Example

```typescript
import type { IntegrationHubMarketplaceConfigVariableValue } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "key": Sync frequency,
  "value": daily,
  "connectionInputs": null,
  "customerConnectionId": Q3VzdG9tZXJDb25maWdWYXJpYWJsZToxMjM=,
} satisfies IntegrationHubMarketplaceConfigVariableValue

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as IntegrationHubMarketplaceConfigVariableValue
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


