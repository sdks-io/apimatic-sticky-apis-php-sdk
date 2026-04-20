
# Add Product Attributes Request

*This model accepts additional fields of type array.*

## Structure

`AddProductAttributesRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `autoCreateVariants` | `int` | Required | - | getAutoCreateVariants(): int | setAutoCreateVariants(int autoCreateVariants): void |
| `attributes` | [`Attribute[]`](../../doc/models/attribute.md) | Required | - | getAttributes(): array | setAttributes(array attributes): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "auto_create_variants": 1,
  "attributes": [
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
    },
    {
      "name": "Color",
      "options": [
        "ReD",
        "GrEeN",
        "bLuE"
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

