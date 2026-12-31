
# IntegrationHubMarketplaceConnection


## Properties

Name | Type
------------ | -------------
`key` | string
`label` | string
`oauth2Type` | string
`inputs` | [Array&lt;IntegrationHubMarketplaceConnectionInput&gt;](IntegrationHubMarketplaceConnectionInput.md)
`scopedConfigVariableId` | string
`scope` | string
`managedBy` | string

## Example

```typescript
import type { IntegrationHubMarketplaceConnection } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "key": klaviyo-oauth,
  "label": Klaviyo OAuth 2.0,
  "oauth2Type": AUTHORIZATION_CODE,
  "inputs": null,
  "scopedConfigVariableId": U2NvcGVkQ29uZmlnVmFyaWFibGU6MTIz,
  "scope": CUSTOMER,
  "managedBy": CUSTOMER,
} satisfies IntegrationHubMarketplaceConnection

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as IntegrationHubMarketplaceConnection
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


