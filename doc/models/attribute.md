
# Attribute

*This model accepts additional fields of type array.*

## Structure

`Attribute`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `options` | `string[]` | Required | - | getOptions(): array | setOptions(array options): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "Brand",
  "options": [
    "NIKE",
    "ReeBok",
    "PuMa"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

