
# Attribute Variant

*This model accepts additional fields of type array.*

## Structure

`AttributeVariant`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `attribute` | [`AttributeAttribute1`](../../doc/models/attribute-attribute-1.md) | Required | - | getAttribute(): AttributeAttribute1 | setAttribute(AttributeAttribute1 attribute): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "attribute": {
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
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

