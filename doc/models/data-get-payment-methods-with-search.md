
# Data Get Payment Methods with Search

*This model accepts additional fields of type array.*

## Structure

`DataGetPaymentMethodsWithSearch`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `isCcBrand` | `int` | Required | - | getIsCcBrand(): int | setIsCcBrand(int isCcBrand): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 1,
  "name": "ali_pay",
  "description": "AliPay",
  "is_cc_brand": 0,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

