
# Data Get Offer

*This model accepts additional fields of type array.*

## Structure

`DataGetOffer`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `templateId` | `int` | Required | - | getTemplateId(): int | setTemplateId(int templateId): void |
| `cycleTypeId` | `int` | Required | - | getCycleTypeId(): int | setCycleTypeId(int cycleTypeId): void |
| `createdBy` | `int` | Required | - | getCreatedBy(): int | setCreatedBy(int createdBy): void |
| `updatedBy` | `int` | Required | - | getUpdatedBy(): int | setUpdatedBy(int updatedBy): void |
| `terminatingCycleTypeId` | `int` | Required | - | getTerminatingCycleTypeId(): int | setTerminatingCycleTypeId(int terminatingCycleTypeId): void |
| `terminatingProductId` | `int` | Required | - | getTerminatingProductId(): int | setTerminatingProductId(int terminatingProductId): void |
| `expireCycles` | `int` | Required | - | getExpireCycles(): int | setExpireCycles(int expireCycles): void |
| `trialDays` | `int` | Required | - | getTrialDays(): int | setTrialDays(int trialDays): void |
| `trialPrice` | `string` | Required | - | getTrialPrice(): string | setTrialPrice(string trialPrice): void |
| `delayedBillingDays` | `int` | Required | - | getDelayedBillingDays(): int | setDelayedBillingDays(int delayedBillingDays): void |
| `isSeasonal` | `int` | Required | - | getIsSeasonal(): int | setIsSeasonal(int isSeasonal): void |
| `delayedBillingPrice` | `string` | Required | - | getDelayedBillingPrice(): string | setDelayedBillingPrice(string delayedBillingPrice): void |
| `isDelayedEmailSuppressed` | `int` | Required | - | getIsDelayedEmailSuppressed(): int | setIsDelayedEmailSuppressed(int isDelayedEmailSuppressed): void |
| `createdAt` | [`CreatedAt`](../../doc/models/created-at.md) | Required | - | getCreatedAt(): CreatedAt | setCreatedAt(CreatedAt createdAt): void |
| `updatedAt` | [`UpdatedAtData`](../../doc/models/updated-at-data.md) | Required | - | getUpdatedAt(): UpdatedAtData | setUpdatedAt(UpdatedAtData updatedAt): void |
| `isArchived` | `int` | Required | - | getIsArchived(): int | setIsArchived(int isArchived): void |
| `isTrial` | `int` | Required | - | getIsTrial(): int | setIsTrial(int isTrial): void |
| `isTrialCustomPrice` | `int` | Required | - | getIsTrialCustomPrice(): int | setIsTrialCustomPrice(int isTrialCustomPrice): void |
| `isDelayedBilling` | `int` | Required | - | getIsDelayedBilling(): int | setIsDelayedBilling(int isDelayedBilling): void |
| `isDelayedBillingCustomPrice` | `int` | Required | - | getIsDelayedBillingCustomPrice(): int | setIsDelayedBillingCustomPrice(int isDelayedBillingCustomPrice): void |
| `isTrialCustomDuration` | `int` | Required | - | getIsTrialCustomDuration(): int | setIsTrialCustomDuration(int isTrialCustomDuration): void |
| `products` | [`Product[]`](../../doc/models/product.md) | Required | - | getProducts(): array | setProducts(array products): void |
| `billingModels` | [`BillingModelData3[]`](../../doc/models/billing-model-data-3.md) | Required | - | getBillingModels(): array | setBillingModels(array billingModels): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 84,
  "name": "Custom Recur With Trial Then Stop",
  "template_id": 96,
  "cycle_type_id": 2,
  "created_by": 1,
  "updated_by": 1,
  "terminating_cycle_type_id": 1,
  "terminating_product_id": 0,
  "expire_cycles": 3,
  "trial_days": 1,
  "trial_price": "0.00",
  "delayed_billing_days": 0,
  "is_seasonal": 0,
  "delayed_billing_price": "0.00",
  "is_delayed_email_suppressed": 0,
  "created_at": {
    "date": "2019-05-02 07:02:51.000000",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updated_at": {
    "date": "2019-05-10 09:18:51.000000",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "is_archived": 0,
  "is_trial": 1,
  "is_trial_custom_price": 0,
  "is_delayed_billing": 0,
  "is_delayed_billing_custom_price": 0,
  "is_trial_custom_duration": 0,
  "products": [
    {
      "is_trial_allowed": 1,
      "id": 1,
      "name": "Flex Seal - Can",
      "is_bundle": 0,
      "is_custom_bundle": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "is_trial_allowed": 1,
      "id": 2,
      "name": "Flex Seal - Bottle",
      "is_bundle": 0,
      "is_custom_bundle": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "is_trial_allowed": 1,
      "id": 3,
      "name": "Flex Seal - 5 Gallon Bucket",
      "is_bundle": 0,
      "is_custom_bundle": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "is_trial_allowed": 1,
      "id": 4,
      "name": "Flex Seal - Bundle PRODUCT PRICE",
      "is_bundle": 1,
      "is_custom_bundle": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "is_trial_allowed": 1,
      "id": 6,
      "name": "Flex Seal - Large Bottle",
      "is_bundle": 0,
      "is_custom_bundle": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "billing_models": [
    {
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
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

