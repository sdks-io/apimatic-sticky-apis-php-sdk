
# Offer Data 1

*This model accepts additional fields of type array.*

## Structure

`OfferData1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `cycleTypeId` | `int` | Required | - | getCycleTypeId(): int | setCycleTypeId(int cycleTypeId): void |
| `expireCycles` | `int` | Required | - | getExpireCycles(): int | setExpireCycles(int expireCycles): void |
| `isSeasonal` | `int` | Required | - | getIsSeasonal(): int | setIsSeasonal(int isSeasonal): void |
| `createdAt` | [`CreatedAt`](../../doc/models/created-at.md) | Required | - | getCreatedAt(): CreatedAt | setCreatedAt(CreatedAt createdAt): void |
| `updatedAt` | [UpdatedAt](../../doc/models/updated-at.md)\|null\|string | Required | This is a container for one-of cases. | getUpdatedAt(): | setUpdatedAt( updatedAt): void |
| `isArchived` | `int` | Required | - | getIsArchived(): int | setIsArchived(int isArchived): void |
| `products` | array<[ProductOneOf0](../../doc/models/product-one-of-0.md)\|string> | Required | This is Array of a container for one-of cases. | getProducts(): array | setProducts(array products): void |
| `billingModels` | [`BillingModelOffer[]`](../../doc/models/billing-model-offer.md) | Required | - | getBillingModels(): array | setBillingModels(array billingModels): void |
| `isPrepaid` | `int` | Required | - | getIsPrepaid(): int | setIsPrepaid(int isPrepaid): void |
| `type` | [`TypeOffer`](../../doc/models/type-offer.md) | Required | - | getType(): TypeOffer | setType(TypeOffer type): void |
| `cycleType` | [`CycleType`](../../doc/models/cycle-type.md) | Required | - | getCycleType(): CycleType | setCycleType(CycleType cycleType): void |
| `terminatingCycleType` | [`TerminatingCycleType`](../../doc/models/terminating-cycle-type.md) | Required | - | getTerminatingCycleType(): TerminatingCycleType | setTerminatingCycleType(TerminatingCycleType terminatingCycleType): void |
| `prepaidProfile` | [PrepaidProfile](../../doc/models/prepaid-profile.md)\|null\|[PrepaidProfile](../../doc/models/prepaid-profile.md)OneOf1 | Required | This is a container for one-of cases. | getPrepaidProfile(): | setPrepaidProfile( prepaidProfile): void |
| `trial` | [Trial](../../doc/models/trial.md)\|[Trial](../../doc/models/trial.md)OneOf1 | Required | This is a container for one-of cases. | getTrial(): | setTrial( trial): void |
| `cycleProducts` | [CycleProduct](../../doc/models/cycle-product.md)[]\|null | Required | This is a container for one-of cases. | getCycleProducts(): ?array | setCycleProducts(?array cycleProducts): void |
| `seasonalProducts` | [SeasonalProduct](../../doc/models/seasonal-product.md)[]\|null | Required | This is a container for one-of cases. | getSeasonalProducts(): ?array | setSeasonalProducts(?array seasonalProducts): void |
| `isTrial` | `int` | Required | - | getIsTrial(): int | setIsTrial(int isTrial): void |
| `pivot` | [`Pivot`](../../doc/models/pivot.md) | Required | - | getPivot(): Pivot | setPivot(Pivot pivot): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 98,
  "name": "name6",
  "cycle_type_id": 208,
  "expire_cycles": 38,
  "is_seasonal": 74,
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
    "date": "2019-05-14 14:43:10.000000",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "is_archived": 164,
  "products": [
    {
      "is_trial_allowed": 252,
      "id": 110,
      "name": "name2",
      "is_bundle": 186,
      "is_custom_bundle": 250,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "is_trial_allowed": 252,
      "id": 110,
      "name": "name2",
      "is_bundle": 186,
      "is_custom_bundle": 250,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "is_trial_allowed": 252,
      "id": 110,
      "name": "name2",
      "is_bundle": 186,
      "is_custom_bundle": 250,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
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
      "discount": {
        "percent": 166,
        "amount": "amount2",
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
  "is_prepaid": 198,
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
  "prepaid_profile": {
    "is_subscription": 1,
    "is_cancel_immediate": 0,
    "is_refund_allowed": 1,
    "is_initial_shipping_on_restart": 0,
    "created_at": "2019-04-29 15:17:45",
    "updated_at": null,
    "terms": [
      {
        "cycles": 12,
        "discount_value": "10.00",
        "discount_type": {
          "id": 1,
          "name": "Percent"
        }
      }
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "trial": {
    "is_custom_duration": 1,
    "days": 30,
    "is_custom_price": 0,
    "price": "price4",
    "is_delayed_billing": 0,
    "delayed_billing": [],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "cycle_products": [
    {
      "cycle_depth": 0,
      "product_id": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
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
  "is_trial": 48,
  "pivot": {
    "campaign_id": 36,
    "offer_id": 1,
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

