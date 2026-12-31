
# IntegrationHubMarketplaceConfigVariable


## Properties

Name | Type
------------ | -------------
`id` | string
`key` | string
`dataType` | string
`description` | string
`header` | string
`defaultValue` | string
`collectionType` | string
`orgOnly` | boolean
`pickList` | Array&lt;string&gt;
`meta` | any
`value` | string
`status` | string
`authorizeUrl` | string
`inputs` | [Array&lt;IntegrationHubMarketplaceInput&gt;](IntegrationHubMarketplaceInput.md)
`connection` | [IntegrationHubMarketplaceConnection](IntegrationHubMarketplaceConnection.md)
`customerConnectionId` | string
`dataSourceId` | string
`dataSourceType` | string

## Example

```typescript
import type { IntegrationHubMarketplaceConfigVariable } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "id": SW5zdGFuY2VDb25maWdWYXJpYWJsZToxMjM=,
  "key": Klaviyo Connection,
  "dataType": CONNECTION,
  "description": The Klaviyo account to sync with.,
  "header": Klaviyo account,
  "defaultValue": daily,
  "collectionType": VALUELIST,
  "orgOnly": false,
  "pickList": [hourly, daily],
  "meta": {visibleToCustomerDeployer=true},
  "value": daily,
  "status": PENDING,
  "authorizeUrl": https://hub.talon.farm/oauth2/authorize?state=abc,
  "inputs": null,
  "connection": null,
  "customerConnectionId": Q3VzdG9tZXJDb25maWdWYXJpYWJsZToxMjM=,
  "dataSourceId": QWN0aW9uOjEyMw==,
  "dataSourceType": picklist,
} satisfies IntegrationHubMarketplaceConfigVariable

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as IntegrationHubMarketplaceConfigVariable
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


