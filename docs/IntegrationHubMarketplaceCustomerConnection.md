
# IntegrationHubMarketplaceCustomerConnection


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`scopedConfigVariableId` | string
`scopedConfigVariableKey` | string
`status` | string
`authorizeUrl` | string
`inputs` | [Array&lt;IntegrationHubMarketplaceInput&gt;](IntegrationHubMarketplaceInput.md)

## Example

```typescript
import type { IntegrationHubMarketplaceCustomerConnection } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "id": Q3VzdG9tZXJDb25maWdWYXJpYWJsZToxMjM=,
  "name": Klaviyo production,
  "scopedConfigVariableId": U2NvcGVkQ29uZmlnVmFyaWFibGU6MTIz,
  "scopedConfigVariableKey": Klaviyo Connection,
  "status": PENDING,
  "authorizeUrl": https://hub.talon.farm/oauth2/authorize?state=abc,
  "inputs": null,
} satisfies IntegrationHubMarketplaceCustomerConnection

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as IntegrationHubMarketplaceCustomerConnection
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


