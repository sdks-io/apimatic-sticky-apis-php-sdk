
# Bill Subscription Now Approved

*This model accepts additional fields of type array.*

## Structure

`BillSubscriptionNowApproved`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataBillSubscriptionNowApproved`](../../doc/models/data-bill-subscription-now-approved.md) | Required | - | getData(): DataBillSubscriptionNowApproved | setData(DataBillSubscriptionNowApproved data): void |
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
    "responseMessage": "The order was billed successfully. The original order #10180 was archived and recurring was stopped.  New order ID#10181 was created.",
    "orderId": 10181,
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

