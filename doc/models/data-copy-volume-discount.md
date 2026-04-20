
# Data Copy Volume Discount

*This model accepts additional fields of type array.*

## Structure

`DataCopyVolumeDiscount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `isActive` | `int` | Required | - | getIsActive(): int | setIsActive(int isActive): void |
| `createdAt` | `string` | Required | - | getCreatedAt(): string | setCreatedAt(string createdAt): void |
| `updatedAt` | `string` | Required | - | getUpdatedAt(): string | setUpdatedAt(string updatedAt): void |
| `createdBy` | `int` | Required | - | getCreatedBy(): int | setCreatedBy(int createdBy): void |
| `updatedBy` | `?string` | Required | - | getUpdatedBy(): ?string | setUpdatedBy(?string updatedBy): void |
| `isExcludeNonRecurring` | `int` | Required | - | getIsExcludeNonRecurring(): int | setIsExcludeNonRecurring(int isExcludeNonRecurring): void |
| `applyToTypeId` | `int` | Required | - | getApplyToTypeId(): int | setApplyToTypeId(int applyToTypeId): void |
| `quantities` | [`QuantityData[]`](../../doc/models/quantity-data.md) | Required | - | getQuantities(): array | setQuantities(array quantities): void |
| `products` | `string[]` | Required | - | getProducts(): array | setProducts(array products): void |
| `campaigns` | `string[]` | Required | - | getCampaigns(): array | setCampaigns(array campaigns): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 112,
  "name": "Tristin Volume Discount1 (Copy)",
  "description": "Tristin Discount Description",
  "is_active": 1,
  "created_at": "2024-04-01T08:10:50.000000Z",
  "updated_at": "2024-04-01T08:10:50.000000Z",
  "created_by": 1000035,
  "updated_by": "updated_by2",
  "is_exclude_non_recurring": 1,
  "apply_to_type_id": 3,
  "quantities": [
    {
      "id": 770,
      "volume_discount_id": 112,
      "lower_bound": 2,
      "upper_bound": 5,
      "discount_type_id": 1,
      "amount": "5.00",
      "created_at": "2024-04-01T08:10:50.000000Z",
      "updated_at": "2024-04-01T08:10:50.000000Z",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 771,
      "volume_discount_id": 112,
      "lower_bound": 6,
      "upper_bound": 10,
      "discount_type_id": 1,
      "amount": "15.00",
      "created_at": "2024-04-01T08:10:50.000000Z",
      "updated_at": "2024-04-01T08:10:50.000000Z",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 772,
      "volume_discount_id": 112,
      "lower_bound": 11,
      "upper_bound": 15,
      "discount_type_id": 1,
      "amount": "25.00",
      "created_at": "2024-04-01T08:10:50.000000Z",
      "updated_at": "2024-04-01T08:10:50.000000Z",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "products": [],
  "campaigns": [],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

