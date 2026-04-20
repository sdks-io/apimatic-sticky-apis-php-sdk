
# Data Update Offer

*This model accepts additional fields of type array.*

## Structure

`DataUpdateOffer`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `templateId` | `int` | Required | - | getTemplateId(): int | setTemplateId(int templateId): void |
| `cycleTypeId` | `int` | Required | - | getCycleTypeId(): int | setCycleTypeId(int cycleTypeId): void |
| `expireCycles` | `int` | Required | - | getExpireCycles(): int | setExpireCycles(int expireCycles): void |
| `isSeasonal` | `int` | Required | - | getIsSeasonal(): int | setIsSeasonal(int isSeasonal): void |
| `createdAt` | [`CreatedAt`](../../doc/models/created-at.md) | Required | - | getCreatedAt(): CreatedAt | setCreatedAt(CreatedAt createdAt): void |
| `updatedAt` | [`UpdatedAtData`](../../doc/models/updated-at-data.md) | Required | - | getUpdatedAt(): UpdatedAtData | setUpdatedAt(UpdatedAtData updatedAt): void |
| `isArchived` | `int` | Required | - | getIsArchived(): int | setIsArchived(int isArchived): void |
| `products` | [`Product[]`](../../doc/models/product.md) | Required | - | getProducts(): array | setProducts(array products): void |
| `billingModels` | [`BillingModelData4[]`](../../doc/models/billing-model-data-4.md) | Required | - | getBillingModels(): array | setBillingModels(array billingModels): void |
| `isPrepaid` | `int` | Required | - | getIsPrepaid(): int | setIsPrepaid(int isPrepaid): void |
| `type` | [`TypeData`](../../doc/models/type-data.md) | Required | - | getType(): TypeData | setType(TypeData type): void |
| `cycleType` | [`CycleType`](../../doc/models/cycle-type.md) | Required | - | getCycleType(): CycleType | setCycleType(CycleType cycleType): void |
| `terminatingCycleType` | [`TerminatingCycleType`](../../doc/models/terminating-cycle-type.md) | Required | - | getTerminatingCycleType(): TerminatingCycleType | setTerminatingCycleType(TerminatingCycleType terminatingCycleType): void |
| `prepaidProfile` | [`PrepaidProfileData`](../../doc/models/prepaid-profile-data.md) | Required | - | getPrepaidProfile(): PrepaidProfileData | setPrepaidProfile(PrepaidProfileData prepaidProfile): void |
| `trial` | `string[]` | Required | - | getTrial(): array | setTrial(array trial): void |
| `cycleProducts` | `?string` | Required | - | getCycleProducts(): ?string | setCycleProducts(?string cycleProducts): void |
| `seasonalProducts` | `?string` | Required | - | getSeasonalProducts(): ?string | setSeasonalProducts(?string seasonalProducts): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 21,
  "name": "Updated Prepaid 168998151",
  "template_id": 21,
  "cycle_type_id": 1,
  "expire_cycles": 0,
  "is_seasonal": 0,
  "created_at": {
    "date": "2019-10-17 09:34:42.000000",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updated_at": {
    "date": "2019-10-17 12:28:23.000000",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "is_archived": 0,
  "products": [
    {
      "is_trial_allowed": 1,
      "id": 11,
      "name": "Beauty Box 6",
      "is_bundle": 1,
      "is_custom_bundle": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "billing_models": [
    {
      "id": 3,
      "name": "Every 7 Days",
      "expire_cycles": 0,
      "buffer_days": 0,
      "created_at": {
        "date": "2019-04-29 15:14:41.000000",
        "timezone_type": 3,
        "timezone": "America/New_York",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "updated_at": {
        "date": "2019-05-14 14:30:09.000000",
        "timezone_type": 3,
        "timezone": "America/New_York",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "type": {
        "id": 1,
        "name": "Bill by cycle",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "creator": {
        "department_id": 3,
        "id": 2,
        "is_active": 1,
        "name": "Primary Admin",
        "email": "developers@limelightcrm.com",
        "call_center_provider_id": 0,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "updator": {
        "department_id": 0,
        "id": 1,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com",
        "call_center_provider_id": 0,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "discount": "discount8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "is_prepaid": 1,
  "type": {
    "id": 2,
    "name": "Prepaid",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "cycle_type": {
    "id": 1,
    "name": "Self Recurring",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "terminating_cycle_type": {
    "id": 2,
    "name": "Self recur",
    "description": "On the last cycle continue to recur to the most recent product on the subscription",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "prepaid_profile": {
    "is_subscription": 0,
    "is_cancel_immediate": 0,
    "is_refund_allowed": 1,
    "is_initial_shipping_on_restart": 0,
    "created_at": "2019-10-17 09:34:42",
    "updated_at": "2019-10-17 12:34:55",
    "terms": [
      {
        "cycles": 3,
        "discount_value": "10.00",
        "discount_type": {
          "id": 2,
          "name": "Amount",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "cycles": 5,
        "discount_value": "15.00",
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
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "trial": [],
  "cycle_products": "cycle_products8",
  "seasonal_products": "seasonal_products4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

