
# Data Update Configuration

*This model accepts additional fields of type array.*

## Structure

`DataUpdateConfiguration`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `defaultQuantity` | `int` | Required | - | getDefaultQuantity(): int | setDefaultQuantity(int defaultQuantity): void |
| `price` | `string` | Required | - | getPrice(): string | setPrice(string price): void |
| `isUpsell` | `int` | Required | - | getIsUpsell(): int | setIsUpsell(int isUpsell): void |
| `stepNumber` | `int` | Required | - | getStepNumber(): int | setStepNumber(int stepNumber): void |
| `createdBy` | `int` | Required | - | getCreatedBy(): int | setCreatedBy(int createdBy): void |
| `updatedBy` | `int` | Required | - | getUpdatedBy(): int | setUpdatedBy(int updatedBy): void |
| `createdAt` | `string` | Required | - | getCreatedAt(): string | setCreatedAt(string createdAt): void |
| `updatedAt` | `string` | Required | - | getUpdatedAt(): string | setUpdatedAt(string updatedAt): void |
| `billingModel` | [`BillingModelData2`](../../doc/models/billing-model-data-2.md) | Required | - | getBillingModel(): BillingModelData2 | setBillingModel(BillingModelData2 billingModel): void |
| `product` | [`ProductData2`](../../doc/models/product-data-2.md) | Required | - | getProduct(): ProductData2 | setProduct(ProductData2 product): void |
| `trialProduct` | [`TrialProduct`](../../doc/models/trial-product.md) | Required | - | getTrialProduct(): TrialProduct | setTrialProduct(TrialProduct trialProduct): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 3,
  "name": "updated name",
  "default_quantity": 1,
  "price": "9.9900",
  "is_upsell": 1,
  "step_number": 3,
  "created_by": 2,
  "updated_by": 2,
  "created_at": "2019-05-09 14:00:31",
  "updated_at": "2019-05-09 14:12:38",
  "billing_model": {
    "id": 4,
    "name": "Every 15 Days",
    "expire_cycles": 0,
    "bill_by_type_id": 1,
    "bill_by_days": 15,
    "interval_day": 1,
    "interval_week": 1,
    "preserve_quantity": 0,
    "type_id": 0,
    "updated_by": 0,
    "created_by": 1,
    "update_in": "update_in0",
    "date_in": "2018-04-16 07:21:03",
    "buffer_days": 0,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "product": {
    "id": 1,
    "name": "Flex Seal - Can",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "trial_product": {
    "id": 3,
    "name": "Flex Seal - 5 Gallon Bucket",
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

