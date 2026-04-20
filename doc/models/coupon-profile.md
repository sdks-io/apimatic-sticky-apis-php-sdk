
# Coupon Profile

*This model accepts additional fields of type array.*

## Structure

`CouponProfile`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `useCount` | `int` | Required | - | getUseCount(): int | setUseCount(int useCount): void |
| `discountAmt` | `string` | Required | - | getDiscountAmt(): string | setDiscountAmt(string discountAmt): void |
| `discountPct` | `string` | Required | - | getDiscountPct(): string | setDiscountPct(string discountPct): void |
| `minimumPurchase` | `string` | Required | - | getMinimumPurchase(): string | setMinimumPurchase(string minimumPurchase): void |
| `isLifetime` | `int` | Required | - | getIsLifetime(): int | setIsLifetime(int isLifetime): void |
| `isActive` | `int` | Required | - | getIsActive(): int | setIsActive(int isActive): void |
| `createdAt` | [`CreatedAt`](../../doc/models/created-at.md) | Required | - | getCreatedAt(): CreatedAt | setCreatedAt(CreatedAt createdAt): void |
| `updatedAt` | [`UpdatedAtCouponProfile`](../../doc/models/updated-at-coupon-profile.md) | Required | - | getUpdatedAt(): UpdatedAtCouponProfile | setUpdatedAt(UpdatedAtCouponProfile updatedAt): void |
| `expiresAt` | `?string` | Required | - | getExpiresAt(): ?string | setExpiresAt(?string expiresAt): void |
| `isFreeShipping` | `int` | Required | - | getIsFreeShipping(): int | setIsFreeShipping(int isFreeShipping): void |
| `promoCodeCount` | `int` | Required | - | getPromoCodeCount(): int | setPromoCodeCount(int promoCodeCount): void |
| `limits` | `?string` | Required | - | getLimits(): ?string | setLimits(?string limits): void |
| `creator` | [`Creator`](../../doc/models/creator.md) | Required | - | getCreator(): Creator | setCreator(Creator creator): void |
| `updator` | [`UpdatorCouponProfile`](../../doc/models/updator-coupon-profile.md) | Required | - | getUpdator(): UpdatorCouponProfile | setUpdator(UpdatorCouponProfile updator): void |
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
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updated_at": {
    "date": "2019-05-15 08:30:30.000000",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "expires_at": "expires_at6",
  "is_free_shipping": 0,
  "promo_code_count": 2,
  "limits": "limits8",
  "creator": {
    "department_id": 3,
    "id": 2,
    "is_active": 1,
    "name": "Primary Admin",
    "email": "developers@limelightcrm.com",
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
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

