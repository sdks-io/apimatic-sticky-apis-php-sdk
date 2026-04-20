
# Header

*This model accepts additional fields of type array.*

## Structure

`Header`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `postbackId` | `int` | Required | - | getPostbackId(): int | setPostbackId(int postbackId): void |
| `key` | `string` | Required | - | getKey(): string | setKey(string key): void |
| `value` | `string` | Required | - | getValue(): string | setValue(string value): void |
| `createdBy` | `int` | Required | - | getCreatedBy(): int | setCreatedBy(int createdBy): void |
| `updatedBy` | `int` | Required | - | getUpdatedBy(): int | setUpdatedBy(int updatedBy): void |
| `createdAt` | `string` | Required | - | getCreatedAt(): string | setCreatedAt(string createdAt): void |
| `updatedAt` | `string` | Required | - | getUpdatedAt(): string | setUpdatedAt(string updatedAt): void |
| `deletedAt` | `?string` | Required | - | getDeletedAt(): ?string | setDeletedAt(?string deletedAt): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 1,
  "postback_id": 1,
  "key": "Header",
  "value": "Value",
  "created_by": 2,
  "updated_by": 0,
  "created_at": "2019-04-29 15:35:38",
  "updated_at": "2019-04-29 15:35:38",
  "deleted_at": "deleted_at0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

