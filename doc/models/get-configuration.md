
# Get Configuration

*This model accepts additional fields of type array.*

## Structure

`GetConfiguration`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataGetConfiguration`](../../doc/models/data-get-configuration.md) | Required | - | getData(): DataGetConfiguration | setData(DataGetConfiguration data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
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
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

