
# Create Seasonal Offer with Billing Model Discounts

*This model accepts additional fields of type array.*

## Structure

`CreateSeasonalOfferWithBillingModelDiscounts`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataCreateSeasonalOfferWithBillingModelDiscounts`](../../doc/models/data-create-seasonal-offer-with-billing-model-discounts.md) | Required | - | getData(): DataCreateSeasonalOfferWithBillingModelDiscounts | setData(DataCreateSeasonalOfferWithBillingModelDiscounts data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "status8",
  "data": {
    "id": 138,
    "name": "name0",
    "cycle_type_id": 88,
    "expire_cycles": 78,
    "is_seasonal": 114,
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
    "is_archived": 204,
    "products": [
      "products8"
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
          "percent": 0,
          "amount": "10.00",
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
    "is_prepaid": 238,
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
    "prepaid_profile": "prepaid_profile8",
    "trial": [
      "trial6"
    ],
    "cycle_products": "cycle_products2",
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
    "is_trial": 88,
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

