
# Data Add Product Variant

*This model accepts additional fields of type array.*

## Structure

`DataAddProductVariant`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `price` | `string` | Required | - | getPrice(): string | setPrice(string price): void |
| `quantity` | `string` | Required | - | getQuantity(): string | setQuantity(string quantity): void |
| `weight` | `string` | Required | - | getWeight(): string | setWeight(string weight): void |
| `skuNum` | `string` | Required | - | getSkuNum(): string | setSkuNum(string skuNum): void |
| `attributes` | [`AttributeData1[]`](../../doc/models/attribute-data-1.md) | Required | - | getAttributes(): array | setAttributes(array attributes): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 24,
  "price": "15",
  "quantity": "5",
  "weight": "15.25",
  "sku_num": "testSKU",
  "attributes": [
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

