
# IntegrationHubMarketplaceInstance


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`enabled` | boolean
`configState` | string
`createdAt` | Date
`lastDeployedAt` | Date
`integrationId` | string
`integrationVersionNumber` | number

## Example

```typescript
import type { IntegrationHubMarketplaceInstance } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "id": SW5zdGFuY2U6MTIz,
  "name": Klaviyo,
  "enabled": true,
  "configState": FULLY_CONFIGURED,
  "createdAt": 2026-12-01T10:00:00Z,
  "lastDeployedAt": 2026-12-01T10:05:00Z,
  "integrationId": SW50ZWdyYXRpb246MTIz,
  "integrationVersionNumber": 3,
} satisfies IntegrationHubMarketplaceInstance

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as IntegrationHubMarketplaceInstance
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


