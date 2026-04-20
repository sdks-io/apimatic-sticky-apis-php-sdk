
# Trial Create Offer Request

*This model accepts additional fields of type array.*

## Structure

`TrialCreateOfferRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isCustomDuration` | `int` | Required | - | getIsCustomDuration(): int | setIsCustomDuration(int isCustomDuration): void |
| `days` | `int` | Required | - | getDays(): int | setDays(int days): void |
| `isCustomPrice` | `int` | Required | - | getIsCustomPrice(): int | setIsCustomPrice(int isCustomPrice): void |
| `price` | `int` | Required | - | getPrice(): int | setPrice(int price): void |
| `isDelayedBilling` | `int` | Required | - | getIsDelayedBilling(): int | setIsDelayedBilling(int isDelayedBilling): void |
| `delayedBilling` | [`DelayedBilling`](../../doc/models/delayed-billing.md) | Required | - | getDelayedBilling(): DelayedBilling | setDelayedBilling(DelayedBilling delayedBilling): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "is_custom_duration": 1,
  "days": 5,
  "is_custom_price": 1,
  "price": 0,
  "is_delayed_billing": 1,
  "delayed_billing": {
    "days": 2,
    "is_custom_price": 1,
    "price": 99.99,
    "default_days": 1,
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

