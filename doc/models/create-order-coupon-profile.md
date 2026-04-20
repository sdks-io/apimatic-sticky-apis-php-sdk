
# Create Order Coupon Profile

*This model accepts additional fields of type array.*

## Structure

`CreateOrderCouponProfile`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataCreateOrderCouponProfile`](../../doc/models/data-create-order-coupon-profile.md) | Required | - | getData(): DataCreateOrderCouponProfile | setData(DataCreateOrderCouponProfile data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "id": 30,
    "type_id": 1,
    "name": "Order Coupon Example",
    "description": "This is an order coupon example",
    "use_count": 0,
    "discount_amt": "0.00",
    "discount_pct": "99.00",
    "minimum_purchase": "0.00",
    "is_lifetime": 0,
    "product_id": "product_id6",
    "variant_id": "variant_id4",
    "min_qty": 0,
    "max_qty": 0,
    "is_bogo": 0,
    "discount_amount": "0.00",
    "discount_percent": "99.00",
    "minimum_quantity": 0,
    "maximum_quantity": 0,
    "is_active": 1,
    "created_at": {
      "date": "2020-09-21 09:02:52",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "updated_at": {
      "date": "2020-09-21 09:02:52",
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
      "total": 10,
      "per_customer": 0,
      "per_code": 4,
      "per_code_per_customer": 5,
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

