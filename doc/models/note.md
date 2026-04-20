
# Note

*This model accepts additional fields of type array.*

## Structure

`Note`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `?int` | Optional | - | getId(): ?int | setId(?int id): void |
| `value` | `?string` | Optional | - | getValue(): ?string | setValue(?string value): void |
| `createdAt` | `?string` | Optional | - | getCreatedAt(): ?string | setCreatedAt(?string createdAt): void |
| `updatedAt` | `?string` | Optional | - | getUpdatedAt(): ?string | setUpdatedAt(?string updatedAt): void |
| `deletedAt` | `?string` | Optional | - | getDeletedAt(): ?string | setDeletedAt(?string deletedAt): void |
| `creator` | [`?Creator`](../../doc/models/creator.md) | Optional | - | getCreator(): ?Creator | setCreator(?Creator creator): void |
| `updator` | `?string` | Optional | - | getUpdator(): ?string | setUpdator(?string updator): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 3,
  "value": "Adding a note",
  "created_at": "2019-11-14 05:53:25",
  "updated_at": "2019-11-14 05:53:25",
  "deleted_at": "deleted_at8",
  "creator": {
    "department_id": 0,
    "id": 1,
    "is_active": 1,
    "name": "sticky.io",
    "email": "admin@sticky.io",
    "call_center_provider_id": 0
  },
  "updator": null,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

