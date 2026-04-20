
# Replace Subscription Credit

*This model accepts additional fields of type array.*

## Structure

`ReplaceSubscriptionCredit`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataReplaceSubscriptionCredit`](../../doc/models/data-replace-subscription-credit.md) | Required | - | getData(): DataReplaceSubscriptionCredit | setData(DataReplaceSubscriptionCredit data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "item_id": "66df563e89dfb6dd5b58be77db025158",
    "amount": "100",
    "created_at": "2019-10-07 13:54:37",
    "updated_at": "2019-10-08 07:19:51",
    "type": {
      "id": 1,
      "name": "Susbcription",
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

