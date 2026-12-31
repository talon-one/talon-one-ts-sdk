
# NewIntegrationHubMarketplaceCustomerConnection


## Properties

Name | Type
------------ | -------------
`scopedConfigVariableId` | string
`name` | string
`inputs` | [Array&lt;IntegrationHubMarketplaceInput&gt;](IntegrationHubMarketplaceInput.md)

## Example

```typescript
import type { NewIntegrationHubMarketplaceCustomerConnection } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "scopedConfigVariableId": U2NvcGVkQ29uZmlnVmFyaWFibGU6MTIz,
  "name": Klaviyo production,
  "inputs": null,
} satisfies NewIntegrationHubMarketplaceCustomerConnection

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as NewIntegrationHubMarketplaceCustomerConnection
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


