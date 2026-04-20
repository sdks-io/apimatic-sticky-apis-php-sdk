
# Data Get Customer Custom Fields

*This model accepts additional fields of type array.*

## Structure

`DataGetCustomerCustomFields`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `fieldTypeId` | `int` | Required | - | getFieldTypeId(): int | setFieldTypeId(int fieldTypeId): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `tokenKey` | `string` | Required | - | getTokenKey(): string | setTokenKey(string tokenKey): void |
| `isMulti` | `int` | Required | - | getIsMulti(): int | setIsMulti(int isMulti): void |
| `options` | array<[OptionOneOf0](../../doc/models/option-one-of-0.md)\|string> | Required | This is Array of a container for one-of cases. | getOptions(): array | setOptions(array options): void |
| `typeId` | `int` | Required | - | getTypeId(): int | setTypeId(int typeId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 7,
  "field_type_id": 5,
  "name": "Favorite Color",
  "token_key": "favorite_color",
  "is_multi": 0,
  "options": [
    {
      "id": 8,
      "value": "Red",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 9,
      "value": "Blue",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 10,
      "value": "Green",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "type_id": 13,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

