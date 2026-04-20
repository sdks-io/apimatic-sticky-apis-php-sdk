
# Data Calculate Order Total

*This model accepts additional fields of type array.*

## Structure

`DataCalculateOrderTotal`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `total` | `string` | Required | - | getTotal(): string | setTotal(string total): void |
| `subtotal` | `string` | Required | - | getSubtotal(): string | setSubtotal(string subtotal): void |
| `lineItems` | [`LineItem[]`](../../doc/models/line-item.md) | Required | - | getLineItems(): array | setLineItems(array lineItems): void |
| `shipping` | `string` | Required | - | getShipping(): string | setShipping(string shipping): void |
| `discounts` | [`DiscountsData[]`](../../doc/models/discounts-data.md) | Required | - | getDiscounts(): array | setDiscounts(array discounts): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "total": "182.05",
  "subtotal": "177.10",
  "line_items": [
    {
      "id": 2,
      "name": "Product 2",
      "qty": 1,
      "base_price": "89.00",
      "unit_price": "89.00",
      "total": "89.00",
      "is_taxable": false,
      "is_shippable": false,
      "is_prepaid": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 27,
      "name": "Product 27",
      "qty": 1,
      "base_price": "88.10",
      "unit_price": "88.10",
      "total": "88.10",
      "is_taxable": false,
      "is_shippable": false,
      "is_prepaid": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "shipping": "4.95",
  "discounts": [
    {
      "type": "promo",
      "code": "CODE100",
      "valid": false,
      "error": "Invalid Promo Code",
      "total": "0.00",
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

