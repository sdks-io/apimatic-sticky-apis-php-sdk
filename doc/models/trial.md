
# Trial

*This model accepts additional fields of type array.*

## Structure

`Trial`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isCustomDuration` | `?int` | Optional | - | getIsCustomDuration(): ?int | setIsCustomDuration(?int isCustomDuration): void |
| `days` | `?int` | Optional | - | getDays(): ?int | setDays(?int days): void |
| `isCustomPrice` | `?int` | Optional | - | getIsCustomPrice(): ?int | setIsCustomPrice(?int isCustomPrice): void |
| `price` | `?string` | Optional | - | getPrice(): ?string | setPrice(?string price): void |
| `isDelayedBilling` | `?int` | Optional | - | getIsDelayedBilling(): ?int | setIsDelayedBilling(?int isDelayedBilling): void |
| `delayedBilling` | `?(string[])` | Optional | - | getDelayedBilling(): ?array | setDelayedBilling(?array delayedBilling): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "is_custom_duration": 82,
  "days": 190,
  "is_custom_price": 156,
  "price": "price4",
  "is_delayed_billing": 202,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

