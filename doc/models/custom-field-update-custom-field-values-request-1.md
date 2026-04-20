
# Custom Field Update Custom Field Values Request 1

*This model accepts additional fields of type array.*

## Structure

`CustomFieldUpdateCustomFieldValuesRequest1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `value` | `int[]` | Required | - | getValue(): array | setValue(array value): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 67,
  "value": [
    821,
    820
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

