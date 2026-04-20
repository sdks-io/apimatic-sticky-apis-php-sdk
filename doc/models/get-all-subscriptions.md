
# Get All Subscriptions

*This model accepts additional fields of type array.*

## Structure

`GetAllSubscriptions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataGetAllSubscriptions[]`](../../doc/models/data-get-all-subscriptions.md) | Required | - | getData(): array | setData(array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": [
    {
      "id": 237,
      "contact_id": 181,
      "offer_type_id": 5,
      "created_at": "2023-03-20T16:38:28.000000Z",
      "updated_at": "2023-03-20T16:40:53.000000Z",
      "deleted_at": "deleted_at8",
      "offer_id": 16,
      "billing_model_id": 4,
      "is_completed": false,
      "is_active": false,
      "laravel_through_key": 17749,
      "is_child": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 238,
      "contact_id": 181,
      "offer_type_id": 5,
      "created_at": "2023-03-20T16:38:29.000000Z",
      "updated_at": "2023-03-20T16:40:53.000000Z",
      "deleted_at": "deleted_at8",
      "offer_id": 13,
      "billing_model_id": 3,
      "is_completed": false,
      "is_active": false,
      "laravel_through_key": 237,
      "is_child": true,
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
}
```

