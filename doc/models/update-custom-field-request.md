
# Update Custom Field Request

*This model accepts additional fields of type array.*

## Structure

`UpdateCustomFieldRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `options` | `string[]` | Required | - | getOptions(): array | setOptions(array options): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "Updated Name",
  "options": [
    "Green",
    "Blue",
    "Red"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

