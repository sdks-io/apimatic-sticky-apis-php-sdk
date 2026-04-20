
# Delayed Billing

*This model accepts additional fields of type array.*

## Structure

`DelayedBilling`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `days` | `int` | Required | - | getDays(): int | setDays(int days): void |
| `isCustomPrice` | `int` | Required | - | getIsCustomPrice(): int | setIsCustomPrice(int isCustomPrice): void |
| `price` | `float` | Required | - | getPrice(): float | setPrice(float price): void |
| `defaultDays` | `int` | Required | - | getDefaultDays(): int | setDefaultDays(int defaultDays): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "days": 2,
  "is_custom_price": 1,
  "price": 99.99,
  "default_days": 1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

