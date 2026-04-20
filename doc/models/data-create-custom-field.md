
# Data Create Custom Field

*This model accepts additional fields of type array.*

## Structure

`DataCreateCustomField`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `fieldTypeId` | `int` | Required | - | getFieldTypeId(): int | setFieldTypeId(int fieldTypeId): void |
| `isMulti` | `int` | Required | - | getIsMulti(): int | setIsMulti(int isMulti): void |
| `tokenKey` | `string` | Required | - | getTokenKey(): string | setTokenKey(string tokenKey): void |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `options` | [`Option[]`](../../doc/models/option.md) | Required | - | getOptions(): array | setOptions(array options): void |
| `typeId` | `int` | Required | - | getTypeId(): int | setTypeId(int typeId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "Favorite Color",
  "field_type_id": 5,
  "is_multi": 1,
  "token_key": "my_custom_token_key",
  "id": 350,
  "options": [
    {
      "id": 244,
      "value": "Blue",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 245,
      "value": "Green",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 246,
      "value": "Red",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "type_id": 3,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

