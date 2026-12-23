
# UpdateTierBlock


## Properties

Name | Type
------------ | -------------
`id` | string
`type` | string
`tags` | Array&lt;string&gt;
`operator` | string
`program` | [UpdateTierBlock1Program](UpdateTierBlock1Program.md)
`subledger` | string
`tier` | [TierBlockReference](TierBlockReference.md)
`reason` | string
`expiryDate` | any

## Example

```typescript
import type { UpdateTierBlock } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "id": a1b2c3d4-e5f6-7890-abcd-ef1234567890,
  "type": null,
  "tags": null,
  "operator": boost,
  "program": null,
  "subledger": main,
  "tier": null,
  "reason": Subscription to newsletter,
  "expiryDate": 2026-12-31T00:00:00Z,
} satisfies UpdateTierBlock

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as UpdateTierBlock
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


