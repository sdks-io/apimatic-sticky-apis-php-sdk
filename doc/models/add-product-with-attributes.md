
# Add Product with Attributes

*This model accepts additional fields of type array.*

## Structure

`AddProductWithAttributes`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataAddProductWithAttributes`](../../doc/models/data-add-product-with-attributes.md) | Required | - | getData(): DataAddProductWithAttributes | setData(DataAddProductWithAttributes data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "is_shippable": 1,
    "tax_code": "tax_code8",
    "is_licensed": 0,
    "id": 49,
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
      "date": "2020-02-11 12:27:54.000000",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "updated_at": {
      "date": "2020-02-11 12:27:54.000000",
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
    "is_bundle": 0,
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
    "bundle_type": "bundle_type6",
    "price_type": "price_type6",
    "bundle_children": [],
    "attributes": [
      {
        "id": 131,
        "name": "Brand",
        "options": [
          {
            "id": 132,
            "name": "NIKE",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "id": 133,
            "name": "ReeBok",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "id": 134,
            "name": "PuMa",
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
      {
        "id": 135,
        "name": "Color",
        "options": [
          {
            "id": 136,
            "name": "ReD",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "id": 137,
            "name": "GrEeN",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "id": 138,
            "name": "bLuE",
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
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

