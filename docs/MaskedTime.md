
# MaskedTime

A time and the parts of it to compare. Use it as the `value` of `equals` or `not(equals)`, as list items with the same components for `oneOf` or `not(oneOf)`, or as both bounds of `within` or `not(within)`. For a day-of-week check, use it as the `attribute` of `oneOf` or `not(oneOf)`.

## Properties

Name | Type
------------ | -------------
`time` | any
`components` | Array&lt;string&gt;

## Example

```typescript
import type { MaskedTime } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "time": 2024-05-01T00:00:00Z,
  "components": [year, month, day],
} satisfies MaskedTime

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as MaskedTime
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


