
# Add Product Prebuilt Fixed Price Bundle

*This model accepts additional fields of type array.*

## Structure

`AddProductPrebuiltFixedPriceBundle`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataAddProductPrebuiltFixedPriceBundle`](../../doc/models/data-add-product-prebuilt-fixed-price-bundle.md) | Required | - | getData(): DataAddProductPrebuiltFixedPriceBundle | setData(DataAddProductPrebuiltFixedPriceBundle data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "is_shippable": 1,
    "tax_code": "tax_code8",
    "is_licensed": 0,
    "id": 45,
    "name": "Adding Example Product",
    "description": "Describe me in just a few words please.",
    "sku": "ABC1234343433",
    "price": "999.9900",
    "weight": 0,
    "declared_value": "0.00",
    "restocking_fee": "0.00",
    "cost_of_goods": "0.00",
    "max_quantity": 10,
    "created_at": {
      "date": "2020-02-11 09:42:35.000000",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "updated_at": {
      "date": "2020-02-11 09:42:37.000000",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "custom_fields": [],
    "vertical": [],
    "category_id": 1,
    "is_bundle": 1,
    "is_custom_bundle": 0,
    "shipping_restrictions": [],
    "weight_unit": {
      "id": 1,
      "name": "ounces",
      "abbreviation": "oz",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "bundle_type": {
      "id": 1,
      "name": "Pre-built",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "price_type": {
      "id": 1,
      "name": "Fixed",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "bundle_children": [
      {
        "quantity": 2,
        "product_id": 1,
        "name": "Movie Ticket",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "quantity": 3,
        "product_id": 2,
        "name": "Hat",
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
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

