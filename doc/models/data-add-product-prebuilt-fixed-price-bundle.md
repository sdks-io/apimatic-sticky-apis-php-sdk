
# Data Add Product Prebuilt Fixed Price Bundle

*This model accepts additional fields of type array.*

## Structure

`DataAddProductPrebuiltFixedPriceBundle`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isShippable` | `int` | Required | - | getIsShippable(): int | setIsShippable(int isShippable): void |
| `taxCode` | `?string` | Required | - | getTaxCode(): ?string | setTaxCode(?string taxCode): void |
| `isLicensed` | `int` | Required | - | getIsLicensed(): int | setIsLicensed(int isLicensed): void |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `sku` | `string` | Required | - | getSku(): string | setSku(string sku): void |
| `price` | `string` | Required | - | getPrice(): string | setPrice(string price): void |
| `weight` | `int` | Required | - | getWeight(): int | setWeight(int weight): void |
| `declaredValue` | `string` | Required | - | getDeclaredValue(): string | setDeclaredValue(string declaredValue): void |
| `restockingFee` | `string` | Required | - | getRestockingFee(): string | setRestockingFee(string restockingFee): void |
| `costOfGoods` | `string` | Required | - | getCostOfGoods(): string | setCostOfGoods(string costOfGoods): void |
| `maxQuantity` | `int` | Required | - | getMaxQuantity(): int | setMaxQuantity(int maxQuantity): void |
| `createdAt` | [`CreatedAt`](../../doc/models/created-at.md) | Required | - | getCreatedAt(): CreatedAt | setCreatedAt(CreatedAt createdAt): void |
| `updatedAt` | [`UpdatedAtData`](../../doc/models/updated-at-data.md) | Required | - | getUpdatedAt(): UpdatedAtData | setUpdatedAt(UpdatedAtData updatedAt): void |
| `customFields` | `string[]` | Required | - | getCustomFields(): array | setCustomFields(array customFields): void |
| `vertical` | `string[]` | Required | - | getVertical(): array | setVertical(array vertical): void |
| `categoryId` | `int` | Required | - | getCategoryId(): int | setCategoryId(int categoryId): void |
| `isBundle` | `int` | Required | - | getIsBundle(): int | setIsBundle(int isBundle): void |
| `isCustomBundle` | `int` | Required | - | getIsCustomBundle(): int | setIsCustomBundle(int isCustomBundle): void |
| `shippingRestrictions` | `string[]` | Required | - | getShippingRestrictions(): array | setShippingRestrictions(array shippingRestrictions): void |
| `weightUnit` | [`WeightUnit`](../../doc/models/weight-unit.md) | Required | - | getWeightUnit(): WeightUnit | setWeightUnit(WeightUnit weightUnit): void |
| `bundleType` | [`BundleType`](../../doc/models/bundle-type.md) | Required | - | getBundleType(): BundleType | setBundleType(BundleType bundleType): void |
| `priceType` | [`PriceType`](../../doc/models/price-type.md) | Required | - | getPriceType(): PriceType | setPriceType(PriceType priceType): void |
| `bundleChildren` | [`BundleChild[]`](../../doc/models/bundle-child.md) | Required | - | getBundleChildren(): array | setBundleChildren(array bundleChildren): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "is_shippable": 1,
  "tax_code": "tax_code2",
  "is_licensed": 0,
  "id": 45,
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
    "date": "2020-02-11 09:42:35.000000",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updated_at": {
    "date": "2020-02-11 09:42:37.000000",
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
  "is_bundle": 1,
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
      "product_id": 1,
      "name": "Movie Ticket",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "quantity": 3,
      "product_id": 2,
      "name": "Hat",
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

