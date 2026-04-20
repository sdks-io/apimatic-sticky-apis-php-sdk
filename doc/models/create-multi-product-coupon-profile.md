
# Create Multi Product Coupon Profile

*This model accepts additional fields of type array.*

## Structure

`CreateMultiProductCouponProfile`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataCreateMultiProductCouponProfile`](../../doc/models/data-create-multi-product-coupon-profile.md) | Required | - | getData(): DataCreateMultiProductCouponProfile | setData(DataCreateMultiProductCouponProfile data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "id": 29,
    "type_id": 2,
    "name": "Example Product Coupon Profile",
    "description": "The is an example coupon profile",
    "use_count": 0,
    "discount_amt": "3.43",
    "discount_pct": "0.00",
    "minimum_purchase": "0.00",
    "is_lifetime": 0,
    "product_id": "product_id6",
    "variant_id": "variant_id4",
    "min_qty": 1,
    "max_qty": 2,
    "is_bogo": 0,
    "discount_amount": "3.43",
    "discount_percent": "0.00",
    "minimum_quantity": 1,
    "maximum_quantity": 2,
    "is_active": 1,
    "created_at": {
      "date": "2020-09-21 09:01:57",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "updated_at": {
      "date": "2020-09-21 09:01:57",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "expires_at": {
      "date": "2021-09-21 00:00:00",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "is_free_shipping": 1,
    "promo_code_count": 1,
    "limits": {
      "total": 5,
      "per_customer": 7,
      "per_code": 8,
      "per_code_per_customer": 9,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "creator": {
      "department_id": 3,
      "timezone": "America/New_York",
      "id": 2,
      "is_active": 1,
      "name": "Primary Admin",
      "username": "primary_admin",
      "email": "developers@sticky.io",
      "call_center_provider_id": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "updator": {
      "department_id": 3,
      "timezone": "America/New_York",
      "id": 2,
      "is_active": 1,
      "name": "Primary Admin",
      "username": "primary_admin",
      "email": "developers@sticky.io",
      "call_center_provider_id": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "products": [
      {
        "id": 7,
        "coupon_id": 4,
        "product_id": 4,
        "variant_id": 1,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "id": 8,
        "coupon_id": 4,
        "product_id": 4,
        "variant_id": 2,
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

