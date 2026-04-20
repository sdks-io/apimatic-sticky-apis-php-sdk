
# Custom Field Update Custom Field Values Request 2

*This model accepts additional fields of type array.*

## Structure

`CustomFieldUpdateCustomFieldValuesRequest2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `value` | `int` | Required | - | getValue(): int | setValue(int value): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 65,
  "value": 790,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

