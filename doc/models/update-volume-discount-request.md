
# Update Volume Discount Request

*This model accepts additional fields of type array.*

## Structure

`UpdateVolumeDiscountRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `quantities` | [`QuantityUpdateVolumeDiscountRequest[]`](../../doc/models/quantity-update-volume-discount-request.md) | Required | - | getQuantities(): array | setQuantities(array quantities): void |
| `products` | `int[]` | Required | - | getProducts(): array | setProducts(array products): void |
| `isExcludeNonRecurring` | `bool` | Required | - | getIsExcludeNonRecurring(): bool | setIsExcludeNonRecurring(bool isExcludeNonRecurring): void |
| `applyToTypeId` | `int` | Required | - | getApplyToTypeId(): int | setApplyToTypeId(int applyToTypeId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "Test 3 -update",
  "description": "This is optional description",
  "quantities": [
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
    },
    {
      "id": 546,
      "lower_bound": 6,
      "upper_bound": 10,
      "discount_type_id": 1,
      "amount": 11,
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

