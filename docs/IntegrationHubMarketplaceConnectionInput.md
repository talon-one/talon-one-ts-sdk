
# IntegrationHubMarketplaceConnectionInput


## Properties

Name | Type
------------ | -------------
`key` | string
`label` | string
`type` | string
`required` | boolean
`_default` | string
`placeholder` | string
`comments` | string

## Example

```typescript
import type { IntegrationHubMarketplaceConnectionInput } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "key": apiKey,
  "label": API key,
  "type": password,
  "required": true,
  "_default": https://a.klaviyo.com,
  "placeholder": pk_live_...,
  "comments": Create a private API key in your Klaviyo account settings.,
} satisfies IntegrationHubMarketplaceConnectionInput

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as IntegrationHubMarketplaceConnectionInput
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


