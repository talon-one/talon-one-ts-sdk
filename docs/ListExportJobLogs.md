
# ListExportJobLogs


## Properties

Name | Type
------------ | -------------
`totalResultSize` | number
`hasMore` | boolean
`data` | [Array&lt;ExportJobLog&gt;](ExportJobLog.md)

## Example

```typescript
import type { ListExportJobLogs } from 'talon_one_sdk'

// TODO: Update the object below with actual values
const example = {
  "totalResultSize": 1,
  "hasMore": null,
  "data": null,
} satisfies ListExportJobLogs

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ListExportJobLogs
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


