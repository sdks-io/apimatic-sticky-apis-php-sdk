
# Quantity Update Volume Discount Request

*This model accepts additional fields of type array.*

## Structure

`QuantityUpdateVolumeDiscountRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `lowerBound` | `int` | Required | - | getLowerBound(): int | setLowerBound(int lowerBound): void |
| `upperBound` | `int` | Required | - | getUpperBound(): int | setUpperBound(int upperBound): void |
| `discountTypeId` | `int` | Required | - | getDiscountTypeId(): int | setDiscountTypeId(int discountTypeId): void |
| `amount` | `int` | Required | - | getAmount(): int | setAmount(int amount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 545,
  "lower_bound": 1,
  "upper_bound": 5,
  "discount_type_id": 1,
  "amount": 6,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

