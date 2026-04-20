
# Variant

*This model accepts additional fields of type array.*

## Structure

`Variant`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `price` | `float` | Required | - | getPrice(): float | setPrice(float price): void |
| `quantity` | `int` | Required | - | getQuantity(): int | setQuantity(int quantity): void |
| `weight` | `float` | Required | - | getWeight(): float | setWeight(float weight): void |
| `skuNum` | `string` | Required | - | getSkuNum(): string | setSkuNum(string skuNum): void |
| `attributes` | [`AttributeVariant[]`](../../doc/models/attribute-variant.md) | Required | - | getAttributes(): array | setAttributes(array attributes): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "price": 15.0,
  "quantity": 5,
  "weight": 15.25,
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
    },
    {
      "attribute": {
        "id": 735,
        "option": {
          "id": 736,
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

