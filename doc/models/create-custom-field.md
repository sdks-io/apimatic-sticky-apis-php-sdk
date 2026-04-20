
# Create Custom Field

*This model accepts additional fields of type array.*

## Structure

`CreateCustomField`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataCreateCustomField`](../../doc/models/data-create-custom-field.md) | Required | - | getData(): DataCreateCustomField | setData(DataCreateCustomField data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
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
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

