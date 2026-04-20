
# Variant Data

*This model accepts additional fields of type array.*

## Structure

`VariantData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `price` | `?string` | Required | - | getPrice(): ?string | setPrice(?string price): void |
| `quantity` | `?string` | Required | - | getQuantity(): ?string | setQuantity(?string quantity): void |
| `weight` | `?string` | Required | - | getWeight(): ?string | setWeight(?string weight): void |
| `skuNum` | `string` | Required | - | getSkuNum(): string | setSkuNum(string skuNum): void |
| `attributes` | [`AttributeVariant1[]`](../../doc/models/attribute-variant-1.md) | Required | - | getAttributes(): array | setAttributes(array attributes): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 151,
  "price": "price0",
  "quantity": "quantity8",
  "weight": "weight8",
  "sku_num": "ABC1234343433-1",
  "attributes": [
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
    },
    {
      "attribute": {
        "id": 143,
        "name": "Color",
        "option": {
          "id": 144,
          "name": "ReD",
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

