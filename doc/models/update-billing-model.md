
# Update Billing Model

*This model accepts additional fields of type array.*

## Structure

`UpdateBillingModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataUpdateBillingModel`](../../doc/models/data-update-billing-model.md) | Required | - | getData(): DataUpdateBillingModel | setData(DataUpdateBillingModel data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "id": 22,
    "name": "Updated Name",
    "created_at": {
      "date": "2018-04-20 16:01:36",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "updated_at": {
      "date": "2021-08-17 10:11:59",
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
    "date": 15,
    "description": "Bills on the 15th day of the month",
    "type": {
      "id": 2,
      "name": "Bill by date",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "frequency": 1,
    "frequency_type_id": 1,
    "creator": {
      "department_id": 3,
      "timezone": "America/New_York",
      "id": 2,
      "is_active": 1,
      "name": "Senior Developer",
      "email": "developers@sticky.io",
      "call_center_provider_id": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "updator": {
      "department_id": 20,
      "timezone": "America/New_York",
      "id": 1000035,
      "is_active": 1,
      "name": "ADmin",
      "email": "admin@testing.com",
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

