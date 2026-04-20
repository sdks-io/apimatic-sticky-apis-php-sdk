
# Product Data 3

*This model accepts additional fields of type array.*

## Structure

`ProductData3`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isTrialProduct` | `int` | Required | - | getIsTrialProduct(): int | setIsTrialProduct(int isTrialProduct): void |
| `isShippable` | `int` | Required | - | getIsShippable(): int | setIsShippable(int isShippable): void |
| `taxCode` | `?string` | Required | - | getTaxCode(): ?string | setTaxCode(?string taxCode): void |
| `isLicensed` | `int` | Required | - | getIsLicensed(): int | setIsLicensed(int isLicensed): void |
| `productGroupAttributes` | `?string` | Required | - | getProductGroupAttributes(): ?string | setProductGroupAttributes(?string productGroupAttributes): void |
| `disableProductSwap` | `?string` | Required | - | getDisableProductSwap(): ?string | setDisableProductSwap(?string disableProductSwap): void |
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
| `updatedAt` | [`UpdatedAtProduct`](../../doc/models/updated-at-product.md) | Required | - | getUpdatedAt(): UpdatedAtProduct | setUpdatedAt(UpdatedAtProduct updatedAt): void |
| `customFields` | array<[CustomField](../../doc/models/custom-field.md)\|string> | Required | This is Array of a container for one-of cases. | getCustomFields(): array | setCustomFields(array customFields): void |
| `vertical` | array<[[Vertical](../../doc/models/vertical.md)OneOf0]($m/[Vertical](../../doc/models/vertical.md)_OneOf0)\|[Vertical](../../doc/models/vertical.md)> | Required | This is Array of a container for one-of cases. | getVertical(): array | setVertical(array vertical): void |
| `categoryId` | `int` | Required | - | getCategoryId(): int | setCategoryId(int categoryId): void |
| `category` | [`Category`](../../doc/models/category.md) | Required | - | getCategory(): Category | setCategory(Category category): void |
| `isBundle` | `int` | Required | - | getIsBundle(): int | setIsBundle(int isBundle): void |
| `isCustomBundle` | `int` | Required | - | getIsCustomBundle(): int | setIsCustomBundle(int isCustomBundle): void |
| `isVariantEnabled` | `int` | Required | - | getIsVariantEnabled(): int | setIsVariantEnabled(int isVariantEnabled): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "is_trial_product": 0,
  "is_shippable": 1,
  "tax_code": "tax_code0",
  "is_licensed": 0,
  "product_group_attributes": "product_group_attributes8",
  "disable_product_swap": "disable_product_swap8",
  "id": 34,
  "name": "Denys Product 13",
  "description": "Denys Product 13",
  "sku": "WWW-13",
  "price": "16.9900",
  "weight": 0,
  "declared_value": "0.00",
  "restocking_fee": "0.00",
  "cost_of_goods": "0.00",
  "max_quantity": 100,
  "created_at": {
    "date": "2021-11-04 11:59:42",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updated_at": {
    "date": "2023-03-15 09:01:11",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "custom_fields": [
    {
      "id": 9,
      "field_type_id": 1,
      "name": "BC Product ID",
      "token_key": "bc_product_id",
      "is_multi": 0,
      "type_id": 3,
      "values": [
        {
          "option_id": 0,
          "value": "113",
          "name": "BC Product ID"
        }
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "vertical": [],
  "category_id": 1,
  "category": {
    "id": 1,
    "name": "Food",
    "description": "Food Category",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "is_bundle": 0,
  "is_custom_bundle": 0,
  "is_variant_enabled": 0,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

