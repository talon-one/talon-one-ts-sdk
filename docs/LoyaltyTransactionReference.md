
# LoyaltyTransactionReference

An addition transaction referenced by a deduction, with the points taken from it.

## Properties

Name | Type
------------ | -------------
`transactionUUID` | string
`amount` | number
`created` | Date
`expiryDate` | Date

## Example

```typescript
import type { LoyaltyTransactionReference } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "transactionUUID": 1a6a7599-2622-4489-9034-5a62da3944e0,
  "amount": 50,
  "created": 2026-01-10T09:00:00Z,
  "expiryDate": 2026-12-31T23:59:59Z,
} satisfies LoyaltyTransactionReference

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as LoyaltyTransactionReference
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


