
# Custom Field

*This model accepts additional fields of type array.*

## Structure

`CustomField`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `?int` | Optional | - | getId(): ?int | setId(?int id): void |
| `fieldTypeId` | `?int` | Optional | - | getFieldTypeId(): ?int | setFieldTypeId(?int fieldTypeId): void |
| `name` | `?string` | Optional | - | getName(): ?string | setName(?string name): void |
| `tokenKey` | `?string` | Optional | - | getTokenKey(): ?string | setTokenKey(?string tokenKey): void |
| `isMulti` | `?int` | Optional | - | getIsMulti(): ?int | setIsMulti(?int isMulti): void |
| `typeId` | `?int` | Optional | - | getTypeId(): ?int | setTypeId(?int typeId): void |
| `values` | [`?(Value[])`](../../doc/models/value.md) | Optional | - | getValues(): ?array | setValues(?array values): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 88,
  "field_type_id": 36,
  "name": "name8",
  "token_key": "token_key4",
  "is_multi": 60,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

