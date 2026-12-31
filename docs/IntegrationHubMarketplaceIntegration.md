
# IntegrationHubMarketplaceIntegration


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`description` | string
`category` | string
`avatarUrl` | string
`allowMultipleInstances` | boolean
`versionSequenceId` | string
`instances` | [Array&lt;IntegrationHubMarketplaceInstance&gt;](IntegrationHubMarketplaceInstance.md)

## Example

```typescript
import type { IntegrationHubMarketplaceIntegration } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "id": SW50ZWdyYXRpb246MTIz,
  "name": Klaviyo,
  "description": Sync customer profiles and coupons with Klaviyo.,
  "category": Marketing,
  "avatarUrl": /media/integration/avatar.png,
  "allowMultipleInstances": false,
  "versionSequenceId": 4f1c2b0e-6a5d-4c8e-9b1f-1d2e3f4a5b6c,
  "instances": null,
} satisfies IntegrationHubMarketplaceIntegration

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as IntegrationHubMarketplaceIntegration
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


