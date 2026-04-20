
# Delete Product Variant

*This model accepts additional fields of type array.*

## Structure

`DeleteProductVariant`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataDeleteProductVariant[]`](../../doc/models/data-delete-product-variant.md) | Required | - | getData(): array | setData(array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "status8",
  "data": [
    {
      "id": 18,
      "price": "15.0000",
      "quantity": 1300,
      "weight": 10.25,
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

