
# Get Product Variants

*This model accepts additional fields of type array.*

## Structure

`GetProductVariants`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataGetProductVariants[]`](../../doc/models/data-get-product-variants.md) | Required | - | getData(): array | setData(array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "status8",
  "data": [
    {
      "id": 18,
      "price": "14.0000",
      "quantity": 1100,
      "weight": 5,
      "sku_num": "T-SHIRT-BASE-1",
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

