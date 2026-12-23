
# ExportJobDestination

Identifies where an export job writes its output. The `type` field selects the destination.

## Properties

Name | Type
------------ | -------------
`type` | string
`compression` | [ExportJobDestinationCompression](ExportJobDestinationCompression.md)
`path` | string
`bucket` | string

## Example

```typescript
import type { ExportJobDestination } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "compression": null,
  "path": exports/loyalty,
  "bucket": client-exports,
} satisfies ExportJobDestination

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ExportJobDestination
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


