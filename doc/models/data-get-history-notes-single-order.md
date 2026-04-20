
# Data Get History Notes Single Order

*This model accepts additional fields of type array.*

## Structure

`DataGetHistoryNotesSingleOrder`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `orderId` | `int` | Required | - | getOrderId(): int | setOrderId(int orderId): void |
| `message` | `string` | Required | - | getMessage(): string | setMessage(string message): void |
| `createdAt` | [`CreatedAt`](../../doc/models/created-at.md) | Required | - | getCreatedAt(): CreatedAt | setCreatedAt(CreatedAt createdAt): void |
| `author` | [`Author`](../../doc/models/author.md) | Required | - | getAuthor(): Author | setAuthor(Author author): void |
| `typeName` | `string` | Required | - | getTypeName(): string | setTypeName(string typeName): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "order_id": 23811,
  "message": "Adding a new note to this order via order_update method - Testing if API Company Name is populated",
  "created_at": {
    "date": "2018-11-19 17:20:09.000000",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "author": {
    "id": 999998,
    "is_active": 1,
    "name": "Lime Light CRM API",
    "email": "admin@limelightcrm.com",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "type_name": "Added Notes",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

