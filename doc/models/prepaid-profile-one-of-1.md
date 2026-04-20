
# Prepaid Profile One of 1

*This model accepts additional fields of type array.*

## Structure

`PrepaidProfileOneOf1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isSubscription` | `int` | Required | - | getIsSubscription(): int | setIsSubscription(int isSubscription): void |
| `isCancelImmediate` | `int` | Required | - | getIsCancelImmediate(): int | setIsCancelImmediate(int isCancelImmediate): void |
| `isRefundAllowed` | `int` | Required | - | getIsRefundAllowed(): int | setIsRefundAllowed(int isRefundAllowed): void |
| `isInitialShippingOnRestart` | `int` | Required | - | getIsInitialShippingOnRestart(): int | setIsInitialShippingOnRestart(int isInitialShippingOnRestart): void |
| `createdAt` | `string` | Required | - | getCreatedAt(): string | setCreatedAt(string createdAt): void |
| `updatedAt` | `?string` | Required | - | getUpdatedAt(): ?string | setUpdatedAt(?string updatedAt): void |
| `terms` | [`Term[]`](../../doc/models/term.md) | Required | - | getTerms(): array | setTerms(array terms): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "is_subscription": 1,
  "is_cancel_immediate": 0,
  "is_refund_allowed": 1,
  "is_initial_shipping_on_restart": 0,
  "created_at": "2019-04-29 15:17:45",
  "updated_at": "updated_at4",
  "terms": [
    {
      "cycles": 12,
      "discount_value": "10.00",
      "discount_type": {
        "id": 1,
        "name": "Percent",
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

