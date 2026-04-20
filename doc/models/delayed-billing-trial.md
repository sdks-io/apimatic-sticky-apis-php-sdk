
# Delayed Billing Trial

*This model accepts additional fields of type array.*

## Structure

`DelayedBillingTrial`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isDelayedEmailSuppressed` | `int` | Required | - | getIsDelayedEmailSuppressed(): int | setIsDelayedEmailSuppressed(int isDelayedEmailSuppressed): void |
| `isCustomPrice` | `int` | Required | - | getIsCustomPrice(): int | setIsCustomPrice(int isCustomPrice): void |
| `price` | `string` | Required | - | getPrice(): string | setPrice(string price): void |
| `days` | `int` | Required | - | getDays(): int | setDays(int days): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "is_delayed_email_suppressed": 0,
  "is_custom_price": 1,
  "price": "99.99",
  "days": 2,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

