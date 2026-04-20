
# Product Data

*This model accepts additional fields of type array.*

## Structure

`ProductData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `couponId` | `int` | Required | - | getCouponId(): int | setCouponId(int couponId): void |
| `productId` | `int` | Required | - | getProductId(): int | setProductId(int productId): void |
| `variantId` | `int` | Required | - | getVariantId(): int | setVariantId(int variantId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 7,
  "coupon_id": 4,
  "product_id": 4,
  "variant_id": 1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

