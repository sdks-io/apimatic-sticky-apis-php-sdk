
# Data Get Prospect Custom Fields

*This model accepts additional fields of type array.*

## Structure

`DataGetProspectCustomFields`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `fieldTypeId` | `int` | Required | - | getFieldTypeId(): int | setFieldTypeId(int fieldTypeId): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `tokenKey` | `string` | Required | - | getTokenKey(): string | setTokenKey(string tokenKey): void |
| `isMulti` | `int` | Required | - | getIsMulti(): int | setIsMulti(int isMulti): void |
| `options` | array<[[Option](../../doc/models/option.md)OneOf0]($m/[Option](../../doc/models/option.md)_OneOf0)\|[Option](../../doc/models/option.md)> | Required | This is Array of a container for one-of cases. | getOptions(): array | setOptions(array options): void |
| `typeId` | `int` | Required | - | getTypeId(): int | setTypeId(int typeId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 313,
  "field_type_id": 1,
  "name": "Contact-Text",
  "token_key": "contact-text",
  "is_multi": 0,
  "options": [],
  "type_id": 13,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

