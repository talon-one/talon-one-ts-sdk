
# DigitalPassTemplate


## Properties

Name | Type
------------ | -------------
`templateId` | string
`loyaltyProgramId` | number
`name` | string
`platform` | string
`status` | string
`body` | { [key: string]: any | null; }
`createdAt` | Date
`updatedAt` | Date

## Example

```typescript
import type { DigitalPassTemplate } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "templateId": 3fa85f64-5717-4562-b3fc-2c963f66afa6,
  "loyaltyProgramId": 33,
  "name": Gold membership card,
  "platform": apple,
  "status": active,
  "body": {"version":1,"variables":[],"assets":{},"payload":{"description":"Gold membership card","organizationName":"Example Company"}},
  "createdAt": 2027-01-15T10:00:00Z,
  "updatedAt": 2027-01-16T12:00:00Z,
} satisfies DigitalPassTemplate

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DigitalPassTemplate
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


