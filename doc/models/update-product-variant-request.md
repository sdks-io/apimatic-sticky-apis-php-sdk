
# Update Product Variant Request

*This model accepts additional fields of type array.*

## Structure

`UpdateProductVariantRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `price` | `float` | Required | - | getPrice(): float | setPrice(float price): void |
| `quantity` | `float` | Required | - | getQuantity(): float | setQuantity(float quantity): void |
| `weight` | `float` | Required | - | getWeight(): float | setWeight(float weight): void |
| `skuNum` | `string` | Required | - | getSkuNum(): string | setSkuNum(string skuNum): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "price": 5.0,
  "quantity": 20.0,
  "weight": 10.25,
  "sku_num": "newskunumber",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

