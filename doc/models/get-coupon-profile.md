
# Get Coupon Profile

*This model accepts additional fields of type array.*

## Structure

`GetCouponProfile`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataGetCouponProfile`](../../doc/models/data-get-coupon-profile.md) | Required | - | getData(): DataGetCouponProfile | setData(DataGetCouponProfile data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "id": 1,
    "name": "Coupon test",
    "description": "test",
    "use_count": 6,
    "discount_amt": "2.00",
    "discount_pct": "0.00",
    "minimum_purchase": "0.00",
    "is_lifetime": 0,
    "created_by": 1,
    "created_at": {
      "date": "2018-05-11 13:13:56.000000",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "updated_by": 1,
    "updated_at": {
      "date": "2018-10-02 16:45:44.000000",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "expires_at": "expires_at4",
    "is_free_shipping": 0,
    "promo_code_count": 1,
    "limits": "limits8",
    "creator": {
      "department_id": 0,
      "id": 1,
      "is_active": 1,
      "name": "Lime Light CRM",
      "email": "admin@limelightcrm.com",
      "call_center_provider_id": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "updator": {
      "department_id": 0,
      "id": 1,
      "is_active": 1,
      "name": "Lime Light CRM",
      "email": "admin@limelightcrm.com",
      "call_center_provider_id": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "promo_codes": [
      {
        "id": 2,
        "code": "2DOLLAR",
        "use_count": 3,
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

