
# Bill Subscription Now Decline

*This model accepts additional fields of type array.*

## Structure

`BillSubscriptionNowDecline`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataBillSubscriptionNowDecline`](../../doc/models/data-bill-subscription-now-decline.md) | Required | - | getData(): DataBillSubscriptionNowDecline | setData(DataBillSubscriptionNowDecline data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "errorFound": 1,
    "declineReason": "Force Bill ERROR =>: This transaction has been declined",
    "responseCode": 800,
    "responseMessage": "Force Bill ERROR =>: This transaction has been declined",
    "orderId": 10182,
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

