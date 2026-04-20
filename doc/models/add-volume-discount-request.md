
# Add Volume Discount Request

*This model accepts additional fields of type array.*

## Structure

`AddVolumeDiscountRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `quantities` | [`QuantityAddVolumeDiscountRequest[]`](../../doc/models/quantity-add-volume-discount-request.md) | Required | - | getQuantities(): array | setQuantities(array quantities): void |
| `products` | `int[]` | Required | - | getProducts(): array | setProducts(array products): void |
| `isExcludeNonRecurring` | `bool` | Required | - | getIsExcludeNonRecurring(): bool | setIsExcludeNonRecurring(bool isExcludeNonRecurring): void |
| `applyToTypeId` | `int` | Required | - | getApplyToTypeId(): int | setApplyToTypeId(int applyToTypeId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "Test 3",
  "description": "This is optional description",
  "quantities": [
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
    },
    {
      "tier_id": 2,
      "lower_bound": 6,
      "upper_bound": 10,
      "discount_type_id": 1,
      "amount": 10,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "products": [
    1,
    2
  ],
  "is_exclude_non_recurring": true,
  "apply_to_type_id": 3,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

