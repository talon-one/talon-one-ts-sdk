
# LoyaltyPointsAddedDeductedNotification


## Properties

Name | Type
------------ | -------------
`employeeName` | string
`loyaltyProgramID` | number
`notificationType` | string
`profileIntegrationID` | string
`sessionIntegrationID` | string
`subledgerID` | string
`typeOfChange` | string
`userID` | number
`amount` | number
`expiryDate` | Date
`operation` | string
`reason` | string
`startDate` | Date
`transactionUUID` | string
`created` | Date
`awaitsActivation` | boolean
`validityDuration` | string
`referenceTransactions` | [Array&lt;LoyaltyTransactionReference&gt;](LoyaltyTransactionReference.md)
`negativeAmount` | number

## Example

```typescript
import type { LoyaltyPointsAddedDeductedNotification } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "employeeName": Franziska Schneider,
  "loyaltyProgramID": 5,
  "notificationType": null,
  "profileIntegrationID": URNGV8294NV,
  "sessionIntegrationID": cc53e4fa-547f-4f5e-8333-76e05c381f67,
  "subledgerID": sub-123,
  "typeOfChange": null,
  "userID": 25,
  "amount": 10.99,
  "expiryDate": 2024-01-24T14:15:22Z,
  "operation": null,
  "reason": Compensation,
  "startDate": 2023-01-24T14:15:22Z,
  "transactionUUID": null,
  "created": 2023-01-24T14:15:22Z,
  "awaitsActivation": false,
  "validityDuration": 30D,
  "referenceTransactions": null,
  "negativeAmount": 50,
} satisfies LoyaltyPointsAddedDeductedNotification

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as LoyaltyPointsAddedDeductedNotification
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


