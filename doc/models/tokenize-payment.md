
# Tokenize Payment

*This model accepts additional fields of type array.*

## Structure

`TokenizePayment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataTokenizePayment`](../../doc/models/data-tokenize-payment.md) | Required | - | getData(): DataTokenizePayment | setData(DataTokenizePayment data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "token": "4ac679e4-f955-11e8-a7e3-12f0b4779fbe",
    "expires_at": "2018-12-06 08:03:55",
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

