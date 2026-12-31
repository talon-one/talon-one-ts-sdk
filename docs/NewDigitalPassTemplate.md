
# NewDigitalPassTemplate


## Properties

Name | Type
------------ | -------------
`name` | string
`platform` | string
`body` | { [key: string]: any | null; }

## Example

```typescript
import type { NewDigitalPassTemplate } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "name": Gold membership card,
  "platform": apple,
  "body": {"version":1,"variables":[{"key":"points","source":"internal","path":"Loyalty.Ledger.CurrentBalance","required":false}],"assets":{"icon":{"url":"https://example.com/icon.png"}},"payload":{"passJson":{"description":"Gold membership card","organizationName":"Example Company","storeCard":{"primaryFields":[{"key":"balance","label":"Points","value":"{{ points }}"}]}}}},
} satisfies NewDigitalPassTemplate

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as NewDigitalPassTemplate
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


