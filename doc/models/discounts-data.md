
# Discounts Data

*This model accepts additional fields of type array.*

## Structure

`DiscountsData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | `string` | Required | - | getType(): string | setType(string type): void |
| `code` | `string` | Required | - | getCode(): string | setCode(string code): void |
| `valid` | `bool` | Required | - | getValid(): bool | setValid(bool valid): void |
| `error` | `string` | Required | - | getError(): string | setError(string error): void |
| `total` | `string` | Required | - | getTotal(): string | setTotal(string total): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "type": "promo",
  "code": "CODE100",
  "valid": false,
  "error": "Invalid Promo Code",
  "total": "0.00",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

