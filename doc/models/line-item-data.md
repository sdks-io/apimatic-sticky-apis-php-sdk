
# Line Item Data

*This model accepts additional fields of type array.*

## Structure

`LineItemData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `qty` | `int` | Required | - | getQty(): int | setQty(int qty): void |
| `basePrice` | `string` | Required | - | getBasePrice(): string | setBasePrice(string basePrice): void |
| `unitPrice` | `string` | Required | - | getUnitPrice(): string | setUnitPrice(string unitPrice): void |
| `productPrice` | `string` | Required | - | getProductPrice(): string | setProductPrice(string productPrice): void |
| `variantPrice` | `string` | Required | - | getVariantPrice(): string | setVariantPrice(string variantPrice): void |
| `total` | `string` | Required | - | getTotal(): string | setTotal(string total): void |
| `isTaxable` | `bool` | Required | - | getIsTaxable(): bool | setIsTaxable(bool isTaxable): void |
| `isShippable` | `bool` | Required | - | getIsShippable(): bool | setIsShippable(bool isShippable): void |
| `isPrepaid` | `bool` | Required | - | getIsPrepaid(): bool | setIsPrepaid(bool isPrepaid): void |
| `variantId` | `int` | Required | - | getVariantId(): int | setVariantId(int variantId): void |
| `discount` | [`DiscountLineItem`](../../doc/models/discount-line-item.md) | Required | - | getDiscount(): DiscountLineItem | setDiscount(DiscountLineItem discount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": "4",
  "name": "Adding Example Product",
  "qty": 1,
  "base_price": "40.00",
  "unit_price": "30.60",
  "product_price": "40.00",
  "variant_price": "40.00",
  "total": "30.60",
  "is_taxable": true,
  "is_shippable": true,
  "is_prepaid": false,
  "variant_id": 0,
  "discount": {
    "percent": 15,
    "total": 9.399999999999999,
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

