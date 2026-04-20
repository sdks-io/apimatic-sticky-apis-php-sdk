
# Data Update Product Variant

*This model accepts additional fields of type array.*

## Structure

`DataUpdateProductVariant`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `price` | `string` | Required | - | getPrice(): string | setPrice(string price): void |
| `quantity` | `string` | Required | - | getQuantity(): string | setQuantity(string quantity): void |
| `weight` | `string` | Required | - | getWeight(): string | setWeight(string weight): void |
| `skuNum` | `string` | Required | - | getSkuNum(): string | setSkuNum(string skuNum): void |
| `attributes` | [`AttributeData[]`](../../doc/models/attribute-data.md) | Required | - | getAttributes(): array | setAttributes(array attributes): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 18,
  "price": "15",
  "quantity": "1300",
  "weight": "10.25",
  "sku_num": "SHIRT-SKU-1233",
  "attributes": [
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

