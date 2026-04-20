
# Bill by Schedule

*This model accepts additional fields of type array.*

## Structure

`BillBySchedule`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataBillBySchedule`](../../doc/models/data-bill-by-schedule.md) | Required | - | getData(): DataBillBySchedule | setData(DataBillBySchedule data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "id": 62,
    "name": "Bill By Schedule",
    "expire_cycles": 0,
    "buffer_days": 0,
    "created_at": {
      "date": "2019-10-25 15:12:08.000000",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "updated_at": {
      "date": "2019-10-25 15:12:08.000000",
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
    "dates": [
      {
        "billing_model_id": 62,
        "month": 1,
        "day": 1,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "billing_model_id": 62,
        "month": 3,
        "day": 24,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "billing_model_id": 62,
        "month": 11,
        "day": 15,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "billing_model_id": 62,
        "month": 12,
        "day": 12,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "billing_model_id": 62,
        "month": 12,
        "day": 25,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "description": "Bills on the scheduled month and day",
    "type": {
      "id": 4,
      "name": "Bill by schedule",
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

