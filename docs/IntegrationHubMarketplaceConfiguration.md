
# IntegrationHubMarketplaceConfiguration


## Properties

Name | Type
------------ | -------------
`instanceId` | string
`instanceName` | string
`integrationId` | string
`integrationName` | string
`pages` | [Array&lt;IntegrationHubMarketplaceConfigPage&gt;](IntegrationHubMarketplaceConfigPage.md)
`configVariables` | [Array&lt;IntegrationHubMarketplaceConfigVariable&gt;](IntegrationHubMarketplaceConfigVariable.md)

## Example

```typescript
import type { IntegrationHubMarketplaceConfiguration } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "instanceId": SW5zdGFuY2U6MTIz,
  "instanceName": Klaviyo,
  "integrationId": SW50ZWdyYXRpb246MTIz,
  "integrationName": Klaviyo,
  "pages": null,
  "configVariables": null,
} satisfies IntegrationHubMarketplaceConfiguration

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as IntegrationHubMarketplaceConfiguration
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


