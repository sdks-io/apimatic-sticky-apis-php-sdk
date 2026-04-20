
# Quantity Add Volume Discount Request

*This model accepts additional fields of type array.*

## Structure

`QuantityAddVolumeDiscountRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tierId` | `int` | Required | - | getTierId(): int | setTierId(int tierId): void |
| `lowerBound` | `int` | Required | - | getLowerBound(): int | setLowerBound(int lowerBound): void |
| `upperBound` | `int` | Required | - | getUpperBound(): int | setUpperBound(int upperBound): void |
| `discountTypeId` | `int` | Required | - | getDiscountTypeId(): int | setDiscountTypeId(int discountTypeId): void |
| `amount` | `int` | Required | - | getAmount(): int | setAmount(int amount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "tier_id": 1,
  "lower_bound": 1,
  "upper_bound": 5,
  "discount_type_id": 1,
  "amount": 5,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

