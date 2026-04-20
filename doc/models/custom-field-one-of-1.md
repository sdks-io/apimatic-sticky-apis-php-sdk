
# Custom Field One of 1

*This model accepts additional fields of type array.*

## Structure

`CustomFieldOneOf1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `fieldTypeId` | `int` | Required | - | getFieldTypeId(): int | setFieldTypeId(int fieldTypeId): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `tokenKey` | `string` | Required | - | getTokenKey(): string | setTokenKey(string tokenKey): void |
| `isMulti` | `int` | Required | - | getIsMulti(): int | setIsMulti(int isMulti): void |
| `typeId` | `int` | Required | - | getTypeId(): int | setTypeId(int typeId): void |
| `values` | [`Value[]`](../../doc/models/value.md) | Required | - | getValues(): array | setValues(array values): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 11,
  "field_type_id": 4,
  "name": "Test 4f6640ae-fefc-11e9-bd0e-12f0b4779fbe",
  "token_key": "test_4f6640ae-fefc-11e9-bd0e-12f0b4779fbe",
  "is_multi": 0,
  "type_id": 13,
  "values": [
    {
      "option_id": 0,
      "value": "0",
      "name": "Test 4f6640ae-fefc-11e9-bd0e-12f0b4779fbe",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

