
# Add Product Request

*This model accepts additional fields of type array.*

## Structure

`AddProductRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `sku` | `string` | Required | - | getSku(): string | setSku(string sku): void |
| `categoryId` | `int` | Required | - | getCategoryId(): int | setCategoryId(int categoryId): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `price` | `float` | Required | - | getPrice(): float | setPrice(float price): void |
| `maxQuantity` | `int` | Required | - | getMaxQuantity(): int | setMaxQuantity(int maxQuantity): void |
| `autoCreateVariants` | `int` | Required | - | getAutoCreateVariants(): int | setAutoCreateVariants(int autoCreateVariants): void |
| `attributes` | [`Attribute[]`](../../doc/models/attribute.md) | Required | - | getAttributes(): array | setAttributes(array attributes): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "Adding Example Product",
  "sku": "ABC1234343433",
  "category_id": 1,
  "description": "Describe me in just a few words please.",
  "price": 999.99,
  "max_quantity": 10,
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

