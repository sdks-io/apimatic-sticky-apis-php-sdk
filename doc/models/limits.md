
# Limits

*This model accepts additional fields of type array.*

## Structure

`Limits`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `total` | `?int` | Optional | - | getTotal(): ?int | setTotal(?int total): void |
| `perCustomer` | `?int` | Optional | - | getPerCustomer(): ?int | setPerCustomer(?int perCustomer): void |
| `perCode` | `?int` | Optional | - | getPerCode(): ?int | setPerCode(?int perCode): void |
| `perCodePerCustomer` | `?int` | Optional | - | getPerCodePerCustomer(): ?int | setPerCodePerCustomer(?int perCodePerCustomer): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "total": 136,
  "per_customer": 28,
  "per_code": 244,
  "per_code_per_customer": 62,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

