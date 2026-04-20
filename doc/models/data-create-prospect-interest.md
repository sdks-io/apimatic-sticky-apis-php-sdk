
# Data Create Prospect Interest

*This model accepts additional fields of type array.*

## Structure

`DataCreateProspectInterest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `typeId` | `int` | Required | - | getTypeId(): int | setTypeId(int typeId): void |
| `contactId` | `int` | Required | - | getContactId(): int | setContactId(int contactId): void |
| `entityTypeId` | `int` | Required | - | getEntityTypeId(): int | setEntityTypeId(int entityTypeId): void |
| `entityId` | `string` | Required | - | getEntityId(): string | setEntityId(string entityId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "type_id": 2,
  "contact_id": 7,
  "entity_type_id": 3,
  "entity_id": "4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

