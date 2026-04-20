
# Update Address

*This model accepts additional fields of type array.*

## Structure

`UpdateAddress`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataUpdateAddress`](../../doc/models/data-update-address.md) | Required | - | getData(): DataUpdateAddress | setData(DataUpdateAddress data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "id": 6,
    "first_name": "Delphina",
    "last_name": "Conns",
    "email": "new@email.com",
    "phone": "(639)470-8510",
    "street": "7422 Dare Dale Vista Rd",
    "street_2": "Unit 123",
    "city": "Hudsonton",
    "state": "CT",
    "zip": "00502",
    "is_default": 1,
    "created_at": "2019-06-10 13:30:20",
    "updated_at": "2019-06-10 14:05:42",
    "deleted_at": "deleted_at8",
    "country": "US",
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
    "updator": {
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

