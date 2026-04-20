
# Data Get Products

*This model accepts additional fields of type array.*

## Structure

`DataGetProducts`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isTrialProduct` | `int` | Required | - | getIsTrialProduct(): int | setIsTrialProduct(int isTrialProduct): void |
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
| `updatedAt` | [UpdatedAt](../../doc/models/updated-at.md)\|null\|[UpdatedAt](../../doc/models/updated-at.md)OneOf1 | Required | This is a container for one-of cases. | getUpdatedAt(): | setUpdatedAt( updatedAt): void |
| `customFields` | `string[]` | Required | - | getCustomFields(): array | setCustomFields(array customFields): void |
| `vertical` | [`Vertical`](../../doc/models/vertical.md) | Required | - | getVertical(): Vertical | setVertical(Vertical vertical): void |
| `categoryId` | `int` | Required | - | getCategoryId(): int | setCategoryId(int categoryId): void |
| `category` | [`Category`](../../doc/models/category.md) | Required | - | getCategory(): Category | setCategory(Category category): void |
| `isBundle` | `int` | Required | - | getIsBundle(): int | setIsBundle(int isBundle): void |
| `isCustomBundle` | `int` | Required | - | getIsCustomBundle(): int | setIsCustomBundle(int isCustomBundle): void |
| `isVariantEnabled` | `int` | Required | - | getIsVariantEnabled(): int | setIsVariantEnabled(int isVariantEnabled): void |
| `legacySubscription` | [`LegacySubscription`](../../doc/models/legacy-subscription.md) | Required | - | getLegacySubscription(): LegacySubscription | setLegacySubscription(LegacySubscription legacySubscription): void |
| `images` | `string[]` | Required | - | getImages(): array | setImages(array images): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "is_trial_product": 0,
  "is_shippable": 1,
  "tax_code": "tax_code2",
  "is_licensed": 0,
  "id": 1,
  "name": "Cuban Blend 1",
  "description": "TEST",
  "sku": "CUBAN1",
  "price": "24.9900",
  "weight": 16,
  "declared_value": "0.00",
  "restocking_fee": "2.00",
  "cost_of_goods": "1.00",
  "max_quantity": 100,
  "created_at": {
    "date": "2021-01-22 11:46:20",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updated_at": {
    "date": "date8",
    "timezone_type": 26,
    "timezone": "timezone4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "custom_fields": [],
  "vertical": {
    "id": 7,
    "name": "Diet",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "category_id": 5,
  "category": {
    "id": 5,
    "name": "Cuban Coffee",
    "description": "All of our cuban coffee products",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "is_bundle": 0,
  "is_custom_bundle": 0,
  "is_variant_enabled": 0,
  "legacy_subscription": {
    "next_product_id": 0,
    "type": 0,
    "type_name": "type_name2",
    "cycle": 0,
    "week": "week8",
    "week_name": "week_name2",
    "day": "day0",
    "day_name": "day_name2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "images": [],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

