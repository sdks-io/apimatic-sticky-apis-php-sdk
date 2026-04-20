
# Data Get Prospect Interests

*This model accepts additional fields of type array.*

## Structure

`DataGetProspectInterests`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `contactId` | `int` | Required | - | getContactId(): int | setContactId(int contactId): void |
| `entityTypeId` | `int` | Required | - | getEntityTypeId(): int | setEntityTypeId(int entityTypeId): void |
| `entityId` | `int` | Required | - | getEntityId(): int | setEntityId(int entityId): void |
| `typeId` | `int` | Required | - | getTypeId(): int | setTypeId(int typeId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "contact_id": 7,
  "entity_type_id": 2,
  "entity_id": 10241,
  "type_id": 1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

