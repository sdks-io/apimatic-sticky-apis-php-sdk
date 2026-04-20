
# Update Custom Field Values Request Update Custom Field Values

*This model accepts additional fields of type array.*

## Structure

`UpdateCustomFieldValuesRequestUpdateCustomFieldValues`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `customFields` | [`CustomFieldUpdateCustomFieldValuesRequest1[]`](../../doc/models/custom-field-update-custom-field-values-request-1.md) | Required | - | getCustomFields(): array | setCustomFields(array customFields): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "custom_fields": [
    {
      "id": 67,
      "value": [
        195,
        163
      ],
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

