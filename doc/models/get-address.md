
# Get Address

*This model accepts additional fields of type array.*

## Structure

`GetAddress`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataGetAddress`](../../doc/models/data-get-address.md) | Required | - | getData(): DataGetAddress | setData(DataGetAddress data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "id": 6,
    "first_name": "Herminia",
    "last_name": "Wilkinson",
    "email": "tpollich@example.org",
    "phone": "960-693-7552",
    "street": "9175 Corwin Expressway Fork",
    "street_2": "street_24",
    "city": "New Rosalia",
    "state": "RI",
    "zip": "92348-5904",
    "is_default": 0,
    "created_at": "2019-06-10 13:30:20",
    "updated_at": "2019-06-10 14:00:35",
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

