
# OfTypeCheckEventBlock

A variant of `CheckEventBlock` for the `ofType` operator, which checks the type of the event.

## Properties

Name | Type
------------ | -------------
`operator` | string
`eventType` | string
`matchers` | [Array&lt;Block&gt;](Block.md)

## Example

```typescript
import type { OfTypeCheckEventBlock } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "operator": ofType,
  "eventType": profileCreated,
  "matchers": null,
} satisfies OfTypeCheckEventBlock

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as OfTypeCheckEventBlock
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


