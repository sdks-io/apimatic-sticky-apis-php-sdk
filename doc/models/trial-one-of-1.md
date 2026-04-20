
# Trial One of 1

*This model accepts additional fields of type array.*

## Structure

`TrialOneOf1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isCustomDuration` | `int` | Required | - | getIsCustomDuration(): int | setIsCustomDuration(int isCustomDuration): void |
| `days` | `int` | Required | - | getDays(): int | setDays(int days): void |
| `isCustomPrice` | `int` | Required | - | getIsCustomPrice(): int | setIsCustomPrice(int isCustomPrice): void |
| `price` | `?string` | Required | - | getPrice(): ?string | setPrice(?string price): void |
| `isDelayedBilling` | `int` | Required | - | getIsDelayedBilling(): int | setIsDelayedBilling(int isDelayedBilling): void |
| `delayedBilling` | `string[]` | Required | - | getDelayedBilling(): array | setDelayedBilling(array delayedBilling): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "is_custom_duration": 1,
  "days": 30,
  "is_custom_price": 0,
  "price": "price4",
  "is_delayed_billing": 0,
  "delayed_billing": [],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

