
# Coupon Profile One of 0

*This model accepts additional fields of type array.*

## Structure

`CouponProfileOneOf0`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `?int` | Optional | - | getId(): ?int | setId(?int id): void |
| `name` | `?string` | Optional | - | getName(): ?string | setName(?string name): void |
| `description` | `?string` | Optional | - | getDescription(): ?string | setDescription(?string description): void |
| `useCount` | `?int` | Optional | - | getUseCount(): ?int | setUseCount(?int useCount): void |
| `discountAmt` | `?string` | Optional | - | getDiscountAmt(): ?string | setDiscountAmt(?string discountAmt): void |
| `discountPct` | `?string` | Optional | - | getDiscountPct(): ?string | setDiscountPct(?string discountPct): void |
| `minimumPurchase` | `?string` | Optional | - | getMinimumPurchase(): ?string | setMinimumPurchase(?string minimumPurchase): void |
| `isLifetime` | `?int` | Optional | - | getIsLifetime(): ?int | setIsLifetime(?int isLifetime): void |
| `isActive` | `?int` | Optional | - | getIsActive(): ?int | setIsActive(?int isActive): void |
| `createdAt` | [`?CreatedAt`](../../doc/models/created-at.md) | Optional | - | getCreatedAt(): ?CreatedAt | setCreatedAt(?CreatedAt createdAt): void |
| `updatedAt` | [`?UpdatedAtCouponProfile`](../../doc/models/updated-at-coupon-profile.md) | Optional | - | getUpdatedAt(): ?UpdatedAtCouponProfile | setUpdatedAt(?UpdatedAtCouponProfile updatedAt): void |
| `expiresAt` | `?string` | Optional | - | getExpiresAt(): ?string | setExpiresAt(?string expiresAt): void |
| `isFreeShipping` | `?int` | Optional | - | getIsFreeShipping(): ?int | setIsFreeShipping(?int isFreeShipping): void |
| `promoCodeCount` | `?int` | Optional | - | getPromoCodeCount(): ?int | setPromoCodeCount(?int promoCodeCount): void |
| `limits` | [`?Limits`](../../doc/models/limits.md) | Optional | - | getLimits(): ?Limits | setLimits(?Limits limits): void |
| `creator` | [`?Creator`](../../doc/models/creator.md) | Optional | - | getCreator(): ?Creator | setCreator(?Creator creator): void |
| `updator` | [`?UpdatorCouponProfile`](../../doc/models/updator-coupon-profile.md) | Optional | - | getUpdator(): ?UpdatorCouponProfile | setUpdator(?UpdatorCouponProfile updator): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 1,
  "name": "Five Off",
  "description": "Coupon",
  "use_count": 1,
  "discount_amt": "5.00",
  "discount_pct": "0.00",
  "minimum_purchase": "0.00",
  "is_lifetime": 0,
  "is_active": 1,
  "created_at": {
    "date": "2019-04-29 15:03:05.000000",
    "timezone_type": 3,
    "timezone": "America/New_York"
  },
  "updated_at": {
    "date": "2019-05-15 08:30:30.000000",
    "timezone_type": 3,
    "timezone": "America/New_York"
  },
  "expires_at": null,
  "is_free_shipping": 0,
  "promo_code_count": 2,
  "limits": null,
  "creator": {
    "department_id": 3,
    "id": 2,
    "is_active": 1,
    "name": "Primary Admin",
    "email": "developers@limelightcrm.com",
    "call_center_provider_id": 0
  },
  "updator": {
    "department_id": 0,
    "id": 1,
    "is_active": 1,
    "name": "Lime Light CRM",
    "email": "admin@limelightcrm.com",
    "call_center_provider_id": 0
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

