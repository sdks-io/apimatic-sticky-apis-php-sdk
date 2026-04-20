
# Attribute Variant 1

*This model accepts additional fields of type array.*

## Structure

`AttributeVariant1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `attribute` | [`AttributeAttribute`](../../doc/models/attribute-attribute.md) | Required | - | getAttribute(): AttributeAttribute | setAttribute(AttributeAttribute attribute): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "attribute": {
    "id": 139,
    "name": "Brand",
    "option": {
      "id": 140,
      "name": "NIKE",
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

