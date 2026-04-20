
# Start

*This model accepts additional fields of type array.*

## Structure

`Start`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataStart`](../../doc/models/data-start.md) | Required | - | getData(): DataStart | setData(DataStart data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "errorFound": 0,
    "transactionID": "Not Available",
    "authId": "Not Available",
    "responseCode": 100,
    "responseMessage": "The order was billed successfully. The original order #10215 was archived and recurring was stopped.  New order ID#10216 was created.",
    "orderId": 10216,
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

