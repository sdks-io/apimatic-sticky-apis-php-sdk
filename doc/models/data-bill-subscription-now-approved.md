
# Data Bill Subscription Now Approved

*This model accepts additional fields of type array.*

## Structure

`DataBillSubscriptionNowApproved`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `errorFound` | `int` | Required | - | getErrorFound(): int | setErrorFound(int errorFound): void |
| `transactionId` | `string` | Required | - | getTransactionId(): string | setTransactionId(string transactionId): void |
| `authId` | `string` | Required | - | getAuthId(): string | setAuthId(string authId): void |
| `responseCode` | `int` | Required | - | getResponseCode(): int | setResponseCode(int responseCode): void |
| `responseMessage` | `string` | Required | - | getResponseMessage(): string | setResponseMessage(string responseMessage): void |
| `orderId` | `int` | Required | - | getOrderId(): int | setOrderId(int orderId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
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
}
```

