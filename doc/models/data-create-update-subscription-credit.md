
# Data Create Update Subscription Credit

*This model accepts additional fields of type array.*

## Structure

`DataCreateUpdateSubscriptionCredit`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `itemId` | `string` | Required | - | getItemId(): string | setItemId(string itemId): void |
| `amount` | `int` | Required | - | getAmount(): int | setAmount(int amount): void |
| `createdAt` | `string` | Required | - | getCreatedAt(): string | setCreatedAt(string createdAt): void |
| `updatedAt` | `string` | Required | - | getUpdatedAt(): string | setUpdatedAt(string updatedAt): void |
| `type` | [`TypeData`](../../doc/models/type-data.md) | Required | - | getType(): TypeData | setType(TypeData type): void |
| `creator` | [`Creator`](../../doc/models/creator.md) | Required | - | getCreator(): Creator | setCreator(Creator creator): void |
| `updator` | [`UpdatorData`](../../doc/models/updator-data.md) | Required | - | getUpdator(): UpdatorData | setUpdator(UpdatorData updator): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "item_id": "66df563e89dfb6dd5b58be77db025158",
  "amount": 225,
  "created_at": "2019-10-07 13:54:37",
  "updated_at": "2019-10-08 07:22:23",
  "type": {
    "id": 1,
    "name": "Susbcription",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "creator": {
    "department_id": 0,
    "id": 999999,
    "is_active": 1,
    "name": "Lime Light CRM",
    "email": "admin@limelightcrm.com",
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
}
```

