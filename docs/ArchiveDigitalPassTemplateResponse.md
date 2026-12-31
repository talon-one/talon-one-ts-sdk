
# ArchiveDigitalPassTemplateResponse


## Properties

Name | Type
------------ | -------------
`templateId` | string
`status` | string

## Example

```typescript
import type { ArchiveDigitalPassTemplateResponse } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "templateId": 3fa85f64-5717-4562-b3fc-2c963f66afa6,
  "status": archived,
} satisfies ArchiveDigitalPassTemplateResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ArchiveDigitalPassTemplateResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


