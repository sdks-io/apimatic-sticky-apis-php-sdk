
# Get Offer

*This model accepts additional fields of type array.*

## Structure

`GetOffer`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataGetOffer`](../../doc/models/data-get-offer.md) | Required | - | getData(): DataGetOffer | setData(DataGetOffer data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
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
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

