
# Trial Data

*This model accepts additional fields of type array.*

## Structure

`TrialData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isCustomDuration` | `int` | Required | - | getIsCustomDuration(): int | setIsCustomDuration(int isCustomDuration): void |
| `days` | `int` | Required | - | getDays(): int | setDays(int days): void |
| `isCustomPrice` | `int` | Required | - | getIsCustomPrice(): int | setIsCustomPrice(int isCustomPrice): void |
| `price` | `string` | Required | - | getPrice(): string | setPrice(string price): void |
| `isDelayedBilling` | `int` | Required | - | getIsDelayedBilling(): int | setIsDelayedBilling(int isDelayedBilling): void |
| `delayedBilling` | [`DelayedBillingTrial`](../../doc/models/delayed-billing-trial.md) | Required | - | getDelayedBilling(): DelayedBillingTrial | setDelayedBilling(DelayedBillingTrial delayedBilling): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "is_custom_duration": 1,
  "days": 1,
  "is_custom_price": 1,
  "price": "0.00",
  "is_delayed_billing": 1,
  "delayed_billing": {
    "is_delayed_email_suppressed": 0,
    "is_custom_price": 1,
    "price": "99.99",
    "days": 2,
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

