
# Update Custom Field Values Request

*This model accepts additional fields of type array.*

## Structure

`UpdateCustomFieldValuesRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `customFields` | [`CustomFieldUpdateCustomFieldValuesRequest[]`](../../doc/models/custom-field-update-custom-field-values-request.md) | Required | - | getCustomFields(): array | setCustomFields(array customFields): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "custom_fields": [
    {
      "id": 161,
      "value": "Machester City FC",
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

