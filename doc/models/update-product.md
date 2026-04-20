
# Update Product

*This model accepts additional fields of type array.*

## Structure

`UpdateProduct`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataUpdateProduct`](../../doc/models/data-update-product.md) | Required | - | getData(): DataUpdateProduct | setData(DataUpdateProduct data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "is_trial_product": 0,
    "is_shippable": 0,
    "tax_code": "28675679",
    "is_licensed": 0,
    "id": 45,
    "name": "Cool Product",
    "description": "Test product",
    "sku": "SKU01099",
    "price": "27.7700",
    "weight": 12,
    "declared_value": "0.00",
    "restocking_fee": "10.00",
    "cost_of_goods": "8.00",
    "max_quantity": 100,
    "created_at": {
      "date": "2021-09-14 09:10:56",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "updated_at": {
      "date": "2021-09-14 09:48:53",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "custom_fields": [],
    "vertical": [],
    "category_id": 18,
    "category": {
      "id": 18,
      "name": "Jamaican Coffee",
      "description": "Coffee from Jamaica",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "is_bundle": 1,
    "is_custom_bundle": 0,
    "shipping_restrictions": [],
    "paired_product_ids": [
      3,
      4
    ],
    "is_variant_enabled": 0,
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
        "id": 5,
        "product_id": 5,
        "name": "FlexTape",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "quantity": 4,
        "id": 6,
        "product_id": 6,
        "name": "FlexGlue",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "attributes": [],
    "variants": [],
    "images": [],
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

