
# Update Offer

*This model accepts additional fields of type array.*

## Structure

`UpdateOffer`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataUpdateOffer`](../../doc/models/data-update-offer.md) | Required | - | getData(): DataUpdateOffer | setData(DataUpdateOffer data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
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
    "cycle_products": "cycle_products2",
    "seasonal_products": "seasonal_products8",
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

