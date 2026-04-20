
# Get Subscription Get Subscription

*This model accepts additional fields of type array.*

## Structure

`GetSubscriptionGetSubscription`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataGetSubscription1`](../../doc/models/data-get-subscription-1.md) | Required | - | getData(): DataGetSubscription1 | setData(DataGetSubscription1 data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "id": 149,
    "contact_id": 168,
    "offer_type_id": 5,
    "created_at": "2022-11-22T17:19:31.000000Z",
    "updated_at": "2023-02-14T11:53:47.000000Z",
    "deleted_at": "deleted_at8",
    "offer_id": 16,
    "billing_model_id": 3,
    "is_completed": true,
    "is_active": false,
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

