
# Create Coupon Profile Request

*This model accepts additional fields of type array.*

## Structure

`CreateCouponProfileRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `typeId` | `int` | Required | - | getTypeId(): int | setTypeId(int typeId): void |
| `minimumPurchase` | `int` | Required | - | getMinimumPurchase(): int | setMinimumPurchase(int minimumPurchase): void |
| `isLifetime` | `int` | Required | - | getIsLifetime(): int | setIsLifetime(int isLifetime): void |
| `isFreeShipping` | `int` | Required | - | getIsFreeShipping(): int | setIsFreeShipping(int isFreeShipping): void |
| `expiration` | [`Expiration`](../../doc/models/expiration.md) | Required | - | getExpiration(): Expiration | setExpiration(Expiration expiration): void |
| `limits` | [`LimitsCreateCouponProfileRequest`](../../doc/models/limits-create-coupon-profile-request.md) | Required | - | getLimits(): LimitsCreateCouponProfileRequest | setLimits(LimitsCreateCouponProfileRequest limits): void |
| `promoCodes` | [`PromoCode[]`](../../doc/models/promo-code.md) | Required | - | getPromoCodes(): array | setPromoCodes(array promoCodes): void |
| `discount` | [`DiscountCreateCouponProfileRequest`](../../doc/models/discount-create-coupon-profile-request.md) | Required | - | getDiscount(): DiscountCreateCouponProfileRequest | setDiscount(DiscountCreateCouponProfileRequest discount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "Order Coupon Example",
  "description": "This is an order coupon example",
  "type_id": 1,
  "minimum_purchase": 0,
  "is_lifetime": 0,
  "is_free_shipping": 1,
  "expiration": {
    "date": "2021-09-21",
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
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
  "promo_codes": [
    {
      "code": "OrderCouponABC",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "discount": {
    "type_id": 34,
    "behavior_type_id": 36,
    "percent": 99,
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

