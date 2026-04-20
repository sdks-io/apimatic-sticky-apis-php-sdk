
# Data Update Product

*This model accepts additional fields of type array.*

## Structure

`DataUpdateProduct`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isTrialProduct` | `int` | Required | - | getIsTrialProduct(): int | setIsTrialProduct(int isTrialProduct): void |
| `isShippable` | `int` | Required | - | getIsShippable(): int | setIsShippable(int isShippable): void |
| `taxCode` | `string` | Required | - | getTaxCode(): string | setTaxCode(string taxCode): void |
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
| `category` | [`Category`](../../doc/models/category.md) | Required | - | getCategory(): Category | setCategory(Category category): void |
| `isBundle` | `int` | Required | - | getIsBundle(): int | setIsBundle(int isBundle): void |
| `isCustomBundle` | `int` | Required | - | getIsCustomBundle(): int | setIsCustomBundle(int isCustomBundle): void |
| `shippingRestrictions` | `string[]` | Required | - | getShippingRestrictions(): array | setShippingRestrictions(array shippingRestrictions): void |
| `pairedProductIds` | `int[]` | Required | - | getPairedProductIds(): array | setPairedProductIds(array pairedProductIds): void |
| `isVariantEnabled` | `int` | Required | - | getIsVariantEnabled(): int | setIsVariantEnabled(int isVariantEnabled): void |
| `weightUnit` | [`WeightUnit`](../../doc/models/weight-unit.md) | Required | - | getWeightUnit(): WeightUnit | setWeightUnit(WeightUnit weightUnit): void |
| `bundleType` | [`BundleType`](../../doc/models/bundle-type.md) | Required | - | getBundleType(): BundleType | setBundleType(BundleType bundleType): void |
| `priceType` | [`PriceType`](../../doc/models/price-type.md) | Required | - | getPriceType(): PriceType | setPriceType(PriceType priceType): void |
| `bundleChildren` | [`BundleChildData[]`](../../doc/models/bundle-child-data.md) | Required | - | getBundleChildren(): array | setBundleChildren(array bundleChildren): void |
| `attributes` | `string[]` | Required | - | getAttributes(): array | setAttributes(array attributes): void |
| `variants` | `string[]` | Required | - | getVariants(): array | setVariants(array variants): void |
| `images` | `string[]` | Required | - | getImages(): array | setImages(array images): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "is_trial_product": 0,
  "is_shippable": 0,
  "tax_code": "28675679",
  "is_licensed": 0,
  "id": 45,
  "name": "Test Product Bundle",
  "description": "Test product",
  "sku": "SKU01",
  "price": "27.0000",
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
    "date": "2021-09-14 09:10:57",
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
}
```

