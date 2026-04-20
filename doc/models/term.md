
# Term

*This model accepts additional fields of type array.*

## Structure

`Term`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `cycles` | `int` | Required | - | getCycles(): int | setCycles(int cycles): void |
| `discountValue` | `string` | Required | - | getDiscountValue(): string | setDiscountValue(string discountValue): void |
| `discountType` | [`DiscountType`](../../doc/models/discount-type.md) | Required | - | getDiscountType(): DiscountType | setDiscountType(DiscountType discountType): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "cycles": 12,
  "discount_value": "10.00",
  "discount_type": {
    "id": 1,
    "name": "Percent",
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

