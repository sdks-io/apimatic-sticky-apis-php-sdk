
# Add Custom Field Values Request Add Custom Field Values 1

*This model accepts additional fields of type array.*

## Structure

`AddCustomFieldValuesRequestAddCustomFieldValues1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `customFields` | [`CustomFieldAddCustomFieldValuesRequest2[]`](../../doc/models/custom-field-add-custom-field-values-request-2.md) | Required | - | getCustomFields(): array | setCustomFields(array customFields): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "custom_fields": [
    {
      "id": 65,
      "value": 790,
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

