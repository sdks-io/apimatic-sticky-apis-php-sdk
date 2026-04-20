
# Data Bill Subscription Now Decline

*This model accepts additional fields of type array.*

## Structure

`DataBillSubscriptionNowDecline`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `errorFound` | `int` | Required | - | getErrorFound(): int | setErrorFound(int errorFound): void |
| `declineReason` | `string` | Required | - | getDeclineReason(): string | setDeclineReason(string declineReason): void |
| `responseCode` | `int` | Required | - | getResponseCode(): int | setResponseCode(int responseCode): void |
| `responseMessage` | `string` | Required | - | getResponseMessage(): string | setResponseMessage(string responseMessage): void |
| `orderId` | `int` | Required | - | getOrderId(): int | setOrderId(int orderId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "errorFound": 1,
  "declineReason": "Force Bill ERROR =>: This transaction has been declined",
  "responseCode": 800,
  "responseMessage": "Force Bill ERROR =>: This transaction has been declined",
  "orderId": 10182,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

