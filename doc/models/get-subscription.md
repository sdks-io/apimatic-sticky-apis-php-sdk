
# Get Subscription

*This model accepts additional fields of type array.*

## Structure

`GetSubscription`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataGetSubscription`](../../doc/models/data-get-subscription.md) | Required | - | getData(): DataGetSubscription | setData(DataGetSubscription data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "id": "b98daa0331cf5c5857fffd2324041988",
    "created_at": "2020-01-06 14:28:26",
    "is_recurring": 0,
    "recur_at": "2020-01-13",
    "depth": 1,
    "forecasted_revenue": "99.99",
    "credit": "0.00",
    "product": {
      "id": 22,
      "variant_id": 0,
      "name": "Consent Product",
      "quantity": 1,
      "children": [],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "next_product": {
      "id": 22,
      "name": "Consent Product",
      "quantity": 1,
      "children": [],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "shipping": {
      "first_name": "Wade",
      "last_name": "Test",
      "address": "123 Main St",
      "address2": "",
      "city": "Tampa",
      "state": "FL",
      "zip": "33607",
      "country": "United States",
      "country_iso2": "US",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "discounts": {
      "flat_amount": "0.00",
      "percent": 0,
      "prepaid": "0.00",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "status": "cancelled",
    "billing_model": {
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
      "is_archived": 0,
      "is_preserve_quantity": 1,
      "is_default": "is_default6",
      "week": 0,
      "day": 0,
      "days": 7,
      "date": 7,
      "dates": [],
      "description": "Bills every 7 days",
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
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

