
# IntegrationHubMarketplaceContent


## Properties

Name | Type
------------ | -------------
`content` | any
`configVariables` | [Array&lt;IntegrationHubMarketplaceConfigVariable&gt;](IntegrationHubMarketplaceConfigVariable.md)

## Example

```typescript
import type { IntegrationHubMarketplaceContent } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "content": [{"key":"list-1","label":"Newsletter"}],
  "configVariables": null,
} satisfies IntegrationHubMarketplaceContent

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as IntegrationHubMarketplaceContent
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


