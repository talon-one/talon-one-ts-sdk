
# WithinCheckAttributeBlock1Start

The start of the range for `within` and `not(within)`. A time (RFC3339 timestamp, attribute reference, or relative or rounded time object) or a `MaskedTime` object. The values for `start` and `end` must both be times, or both be `MaskedTime` objects with the same `components`, either `[\"month\", \"day\"]` or `[\"hour\", \"minute\"]`. With `[\"hour\", \"minute\"]`, `time` must be an RFC3339 timestamp.

## Properties

Name | Type
------------ | -------------
`time` | any
`components` | Array&lt;string&gt;

## Example

```typescript
import type { WithinCheckAttributeBlock1Start } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "time": 2024-05-01T00:00:00Z,
  "components": [year, month, day],
} satisfies WithinCheckAttributeBlock1Start

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WithinCheckAttributeBlock1Start
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


