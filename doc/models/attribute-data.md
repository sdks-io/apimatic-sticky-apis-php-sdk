
# Attribute Data

*This model accepts additional fields of type array.*

## Structure

`AttributeData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `attribute` | [`AttributeAttribute`](../../doc/models/attribute-attribute.md) | Required | - | getAttribute(): AttributeAttribute | setAttribute(AttributeAttribute attribute): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 55,
  "attribute": {
    "id": 25,
    "name": "Size",
    "option": {
      "id": 26,
      "name": "Small",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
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

