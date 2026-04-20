
# Prepaid Profile Data

*This model accepts additional fields of type array.*

## Structure

`PrepaidProfileData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isSubscription` | `int` | Required | - | getIsSubscription(): int | setIsSubscription(int isSubscription): void |
| `isCancelImmediate` | `int` | Required | - | getIsCancelImmediate(): int | setIsCancelImmediate(int isCancelImmediate): void |
| `isRefundAllowed` | `int` | Required | - | getIsRefundAllowed(): int | setIsRefundAllowed(int isRefundAllowed): void |
| `isInitialShippingOnRestart` | `int` | Required | - | getIsInitialShippingOnRestart(): int | setIsInitialShippingOnRestart(int isInitialShippingOnRestart): void |
| `createdAt` | `string` | Required | - | getCreatedAt(): string | setCreatedAt(string createdAt): void |
| `updatedAt` | `string` | Required | - | getUpdatedAt(): string | setUpdatedAt(string updatedAt): void |
| `terms` | [`Term[]`](../../doc/models/term.md) | Required | - | getTerms(): array | setTerms(array terms): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "is_subscription": 0,
  "is_cancel_immediate": 0,
  "is_refund_allowed": 1,
  "is_initial_shipping_on_restart": 0,
  "created_at": "2019-10-17 09:34:42",
  "updated_at": "2019-10-17 12:34:55",
  "terms": [
    {
      "cycles": 3,
      "discount_value": "10.00",
      "discount_type": {
        "id": 2,
        "name": "Amount",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "cycles": 5,
      "discount_value": "15.00",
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

