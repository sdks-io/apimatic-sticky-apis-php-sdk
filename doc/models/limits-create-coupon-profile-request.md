
# Limits Create Coupon Profile Request

*This model accepts additional fields of type array.*

## Structure

`LimitsCreateCouponProfileRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `total` | `int` | Required | - | getTotal(): int | setTotal(int total): void |
| `perCustomer` | `int` | Required | - | getPerCustomer(): int | setPerCustomer(int perCustomer): void |
| `perCode` | `int` | Required | - | getPerCode(): int | setPerCode(int perCode): void |
| `perCodePerCustomer` | `int` | Required | - | getPerCodePerCustomer(): int | setPerCodePerCustomer(int perCodePerCustomer): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "total": 10,
  "per_customer": 0,
  "per_code": 4,
  "per_code_per_customer": 5,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

