
# Tokenize Api Credentials

*This model accepts additional fields of type array.*

## Structure

`TokenizeApiCredentials`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataTokenizeApiCredentials`](../../doc/models/data-tokenize-api-credentials.md) | Required | - | getData(): DataTokenizeApiCredentials | setData(DataTokenizeApiCredentials data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "token": "3365a176-fed9-11e8-a7e3-12f0b4779fbe",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

