
# Data Create Multi Product Coupon Profile

*This model accepts additional fields of type array.*

## Structure

`DataCreateMultiProductCouponProfile`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `typeId` | `int` | Required | - | getTypeId(): int | setTypeId(int typeId): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `useCount` | `int` | Required | - | getUseCount(): int | setUseCount(int useCount): void |
| `discountAmt` | `string` | Required | - | getDiscountAmt(): string | setDiscountAmt(string discountAmt): void |
| `discountPct` | `string` | Required | - | getDiscountPct(): string | setDiscountPct(string discountPct): void |
| `minimumPurchase` | `string` | Required | - | getMinimumPurchase(): string | setMinimumPurchase(string minimumPurchase): void |
| `isLifetime` | `int` | Required | - | getIsLifetime(): int | setIsLifetime(int isLifetime): void |
| `productId` | `?string` | Required | - | getProductId(): ?string | setProductId(?string productId): void |
| `variantId` | `?string` | Required | - | getVariantId(): ?string | setVariantId(?string variantId): void |
| `minQty` | `int` | Required | - | getMinQty(): int | setMinQty(int minQty): void |
| `maxQty` | `int` | Required | - | getMaxQty(): int | setMaxQty(int maxQty): void |
| `isBogo` | `int` | Required | - | getIsBogo(): int | setIsBogo(int isBogo): void |
| `discountAmount` | `string` | Required | - | getDiscountAmount(): string | setDiscountAmount(string discountAmount): void |
| `discountPercent` | `string` | Required | - | getDiscountPercent(): string | setDiscountPercent(string discountPercent): void |
| `minimumQuantity` | `int` | Required | - | getMinimumQuantity(): int | setMinimumQuantity(int minimumQuantity): void |
| `maximumQuantity` | `int` | Required | - | getMaximumQuantity(): int | setMaximumQuantity(int maximumQuantity): void |
| `isActive` | `int` | Required | - | getIsActive(): int | setIsActive(int isActive): void |
| `createdAt` | [`CreatedAt`](../../doc/models/created-at.md) | Required | - | getCreatedAt(): CreatedAt | setCreatedAt(CreatedAt createdAt): void |
| `updatedAt` | [`UpdatedAtData`](../../doc/models/updated-at-data.md) | Required | - | getUpdatedAt(): UpdatedAtData | setUpdatedAt(UpdatedAtData updatedAt): void |
| `expiresAt` | [`ExpiresAt`](../../doc/models/expires-at.md) | Required | - | getExpiresAt(): ExpiresAt | setExpiresAt(ExpiresAt expiresAt): void |
| `isFreeShipping` | `int` | Required | - | getIsFreeShipping(): int | setIsFreeShipping(int isFreeShipping): void |
| `promoCodeCount` | `int` | Required | - | getPromoCodeCount(): int | setPromoCodeCount(int promoCodeCount): void |
| `limits` | [`LimitsData`](../../doc/models/limits-data.md) | Required | - | getLimits(): LimitsData | setLimits(LimitsData limits): void |
| `creator` | [`CreatorData1`](../../doc/models/creator-data-1.md) | Required | - | getCreator(): CreatorData1 | setCreator(CreatorData1 creator): void |
| `updator` | [`UpdatorData2`](../../doc/models/updator-data-2.md) | Required | - | getUpdator(): UpdatorData2 | setUpdator(UpdatorData2 updator): void |
| `products` | [`ProductData[]`](../../doc/models/product-data.md) | Required | - | getProducts(): array | setProducts(array products): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 29,
  "type_id": 2,
  "name": "Example Product Coupon Profile",
  "description": "The is an example coupon profile",
  "use_count": 0,
  "discount_amt": "3.43",
  "discount_pct": "0.00",
  "minimum_purchase": "0.00",
  "is_lifetime": 0,
  "product_id": "product_id8",
  "variant_id": "variant_id0",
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
}
```

