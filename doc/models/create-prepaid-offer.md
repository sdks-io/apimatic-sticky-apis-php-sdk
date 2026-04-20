
# Create Prepaid Offer

*This model accepts additional fields of type array.*

## Structure

`CreatePrepaidOffer`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataCreatePrepaidOffer`](../../doc/models/data-create-prepaid-offer.md) | Required | - | getData(): DataCreatePrepaidOffer | setData(DataCreatePrepaidOffer data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "status4",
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
      {
        "is_trial_allowed": 1,
        "id": 1,
        "name": "Movie Ticket",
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
    "trial": {
      "is_custom_duration": 1,
      "days": 1,
      "is_custom_price": 1,
      "price": "0.00",
      "is_delayed_billing": 1,
      "delayed_billing": {
        "is_delayed_email_suppressed": 0,
        "is_custom_price": 1,
        "price": "99.99",
        "days": 2,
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
    "cycle_products": "cycle_products2",
    "seasonal_products": "seasonal_products8",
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

