
# Get Parent Subscription

*This model accepts additional fields of type array.*

## Structure

`GetParentSubscription`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataGetParentSubscription`](../../doc/models/data-get-parent-subscription.md) | Required | - | getData(): DataGetParentSubscription | setData(DataGetParentSubscription data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "id": 237,
    "contact_id": 181,
    "offer_type_id": 5,
    "created_at": "2023-03-20T16:38:28.000000Z",
    "updated_at": "2023-03-20T16:38:28.000000Z",
    "deleted_at": "deleted_at8",
    "offer_id": 16,
    "billing_model_id": 4,
    "is_completed": false,
    "is_active": true,
    "laravel_through_key": 238,
    "is_child": false,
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

