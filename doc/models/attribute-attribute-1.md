
# Attribute Attribute 1

*This model accepts additional fields of type array.*

## Structure

`AttributeAttribute1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `option` | [`OptionAttribute1`](../../doc/models/option-attribute-1.md) | Required | - | getOption(): OptionAttribute1 | setOption(OptionAttribute1 option): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 731,
  "option": {
    "id": 732,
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

