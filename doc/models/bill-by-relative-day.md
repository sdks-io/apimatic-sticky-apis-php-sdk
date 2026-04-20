
# Bill by Relative Day

*This model accepts additional fields of type array.*

## Structure

`BillByRelativeDay`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`Data`](../../doc/models/data.md) | Required | - | getData(): Data | setData(Data data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "id": 63,
    "name": "Bill By Relative Day",
    "expire_cycles": 0,
    "buffer_days": 0,
    "created_at": {
      "date": "2019-10-25 15:12:27.000000",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "updated_at": {
      "date": "2019-10-25 15:12:27.000000",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "is_archived": 0,
    "is_preserve_quantity": 0,
    "is_default": "is_default8",
    "week": 0,
    "day": 0,
    "days": 0,
    "date": 0,
    "dates": [],
    "description": "Bills on an interval relative to purchase day",
    "type": {
      "id": 5,
      "name": "Bill by relative date",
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

