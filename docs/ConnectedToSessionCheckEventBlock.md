
# ConnectedToSessionCheckEventBlock


## Properties

Name | Type
------------ | -------------
`id` | string
`type` | string
`tags` | Array&lt;string&gt;
`operator` | string
`eventType` | string
`matchers` | [Array&lt;Block&gt;](Block.md)
`onFailure` | [Array&lt;Block&gt;](Block.md)

## Example

```typescript
import type { ConnectedToSessionCheckEventBlock } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "id": a1b2c3d4-e5f6-7890-abcd-ef1234567890,
  "type": checkEvent,
  "tags": null,
  "operator": connectedToSession,
  "eventType": profileCreated,
  "matchers": null,
  "onFailure": null,
} satisfies ConnectedToSessionCheckEventBlock

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ConnectedToSessionCheckEventBlock
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


