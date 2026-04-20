
# Data Get Configuration

*This model accepts additional fields of type array.*

## Structure

`DataGetConfiguration`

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
| `updatedBy` | `?string` | Required | - | getUpdatedBy(): ?string | setUpdatedBy(?string updatedBy): void |
| `createdAt` | [`CreatedAt`](../../doc/models/created-at.md) | Required | - | getCreatedAt(): CreatedAt | setCreatedAt(CreatedAt createdAt): void |
| `updatedAt` | [`UpdatedAtData`](../../doc/models/updated-at-data.md) | Required | - | getUpdatedAt(): UpdatedAtData | setUpdatedAt(UpdatedAtData updatedAt): void |
| `billingModel` | [`BillingModelData3`](../../doc/models/billing-model-data-3.md) | Required | - | getBillingModel(): BillingModelData3 | setBillingModel(BillingModelData3 billingModel): void |
| `product` | [`ProductData2`](../../doc/models/product-data-2.md) | Required | - | getProduct(): ProductData2 | setProduct(ProductData2 product): void |
| `trialProduct` | [`TrialProduct`](../../doc/models/trial-product.md) | Required | - | getTrialProduct(): TrialProduct | setTrialProduct(TrialProduct trialProduct): void |
| `creator` | [`Creator`](../../doc/models/creator.md) | Required | - | getCreator(): Creator | setCreator(Creator creator): void |
| `updator` | `?string` | Required | - | getUpdator(): ?string | setUpdator(?string updator): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 39,
  "name": "name",
  "default_quantity": 1,
  "price": "9.9900",
  "is_upsell": 1,
  "step_number": 3,
  "created_by": 2,
  "updated_by": "updated_by4",
  "created_at": {
    "date": "2019-05-20 12:04:45.000000",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updated_at": {
    "date": "2019-05-20 12:04:45.000000",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "billing_model": {
    "id": 4,
    "name": "Every 15 Days",
    "expire_cycles": 0,
    "bill_by_type_id": 1,
    "bill_by_days": 15,
    "interval_day": 1,
    "interval_week": 1,
    "type_id": 0,
    "updated_by": 0,
    "created_by": 1,
    "buffer_days": 0,
    "created_at": {
      "date": "2018-04-16 07:21:03.000000",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "updated_at": "updated_at4",
    "is_archived": 0,
    "is_preserve_quantity": 0,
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
  "creator": {
    "department_id": 3,
    "id": 2,
    "is_active": 1,
    "name": "Senior Developer",
    "email": "developers@limelightcrm.com",
    "call_center_provider_id": 0,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updator": "updator6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

