
# Add Custom Field Values Request

*This model accepts additional fields of type array.*

## Structure

`AddCustomFieldValuesRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `customFields` | [`CustomFieldAddCustomFieldValuesRequest[]`](../../doc/models/custom-field-add-custom-field-values-request.md) | Required | - | getCustomFields(): array | setCustomFields(array customFields): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "custom_fields": [
    {
      "id": 161,
      "value": "Manchester City",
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

