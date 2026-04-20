
# Data Create Seasonal Offer

*This model accepts additional fields of type array.*

## Structure

`DataCreateSeasonalOffer`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `cycleTypeId` | `int` | Required | - | getCycleTypeId(): int | setCycleTypeId(int cycleTypeId): void |
| `expireCycles` | `int` | Required | - | getExpireCycles(): int | setExpireCycles(int expireCycles): void |
| `isSeasonal` | `int` | Required | - | getIsSeasonal(): int | setIsSeasonal(int isSeasonal): void |
| `createdAt` | [`CreatedAt`](../../doc/models/created-at.md) | Required | - | getCreatedAt(): CreatedAt | setCreatedAt(CreatedAt createdAt): void |
| `updatedAt` | [`UpdatedAtData`](../../doc/models/updated-at-data.md) | Required | - | getUpdatedAt(): UpdatedAtData | setUpdatedAt(UpdatedAtData updatedAt): void |
| `isArchived` | `int` | Required | - | getIsArchived(): int | setIsArchived(int isArchived): void |
| `products` | `string[]` | Required | - | getProducts(): array | setProducts(array products): void |
| `billingModels` | [`BillingModelData5[]`](../../doc/models/billing-model-data-5.md) | Required | - | getBillingModels(): array | setBillingModels(array billingModels): void |
| `isPrepaid` | `int` | Required | - | getIsPrepaid(): int | setIsPrepaid(int isPrepaid): void |
| `type` | [`TypeData`](../../doc/models/type-data.md) | Required | - | getType(): TypeData | setType(TypeData type): void |
| `cycleType` | [`CycleType`](../../doc/models/cycle-type.md) | Required | - | getCycleType(): CycleType | setCycleType(CycleType cycleType): void |
| `terminatingCycleType` | [`TerminatingCycleType`](../../doc/models/terminating-cycle-type.md) | Required | - | getTerminatingCycleType(): TerminatingCycleType | setTerminatingCycleType(TerminatingCycleType terminatingCycleType): void |
| `prepaidProfile` | `?string` | Required | - | getPrepaidProfile(): ?string | setPrepaidProfile(?string prepaidProfile): void |
| `trial` | `string[]` | Required | - | getTrial(): array | setTrial(array trial): void |
| `cycleProducts` | `?string` | Required | - | getCycleProducts(): ?string | setCycleProducts(?string cycleProducts): void |
| `seasonalProducts` | [`SeasonalProduct[]`](../../doc/models/seasonal-product.md) | Required | - | getSeasonalProducts(): array | setSeasonalProducts(array seasonalProducts): void |
| `isTrial` | `int` | Required | - | getIsTrial(): int | setIsTrial(int isTrial): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 58,
  "name": "name2",
  "cycle_type_id": 248,
  "expire_cycles": 254,
  "is_seasonal": 34,
  "created_at": {
    "date": "2019-04-29 14:31:18.000000",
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
  "is_archived": 124,
  "products": [
    "products0"
  ],
  "billing_models": [
    {
      "id": 2,
      "name": "Straight Sale",
      "expire_cycles": 1,
      "buffer_days": 0,
      "created_at": {
        "date": "2019-04-29 14:31:18.000000",
        "timezone_type": 3,
        "timezone": "America/New_York",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "updated_at": {
        "date": "date8",
        "timezone_type": 26,
        "timezone": "timezone4",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "type": {
        "id": 0,
        "name": "Straight Sale",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "creator": {
        "department_id": 0,
        "id": 999998,
        "is_active": 1,
        "name": "Lime Light CRM API",
        "email": "admin@limelightcrm.com",
        "call_center_provider_id": 0,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "updator": {
        "department_id": 84,
        "id": 70,
        "is_active": 90,
        "name": "name6",
        "email": "email0",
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
  "is_prepaid": 158,
  "type": {
    "id": 1,
    "name": "Bill by cycle",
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
  "prepaid_profile": "prepaid_profile0",
  "trial": [
    "trial8"
  ],
  "cycle_products": "cycle_products4",
  "seasonal_products": [
    {
      "product_id": 12,
      "position": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "is_trial": 8,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

