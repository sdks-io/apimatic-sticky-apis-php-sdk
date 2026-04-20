
# Get Billing Model

*This model accepts additional fields of type array.*

## Structure

`GetBillingModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataGetBillingModel`](../../doc/models/data-get-billing-model.md) | Required | - | getData(): DataGetBillingModel | setData(DataGetBillingModel data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "id": 5,
    "name": "First Sunday",
    "expire_cycles": 0,
    "buffer_days": 0,
    "created_at": {
      "date": "2019-04-29 15:15:01.000000",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "updated_at": {
      "date": "2019-05-14 14:31:22.000000",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "is_archived": 0,
    "is_preserve_quantity": 1,
    "is_default": "is_default8",
    "week": 1,
    "day": 1,
    "days": 0,
    "date": 0,
    "dates": [],
    "description": "Bills on the First Sunday of the month",
    "type": {
      "id": 3,
      "name": "Bill by day",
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
}
```

