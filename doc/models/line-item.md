
# Line Item

*This model accepts additional fields of type array.*

## Structure

`LineItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `qty` | `int` | Required | - | getQty(): int | setQty(int qty): void |
| `basePrice` | `string` | Required | - | getBasePrice(): string | setBasePrice(string basePrice): void |
| `unitPrice` | `string` | Required | - | getUnitPrice(): string | setUnitPrice(string unitPrice): void |
| `total` | `string` | Required | - | getTotal(): string | setTotal(string total): void |
| `isTaxable` | `bool` | Required | - | getIsTaxable(): bool | setIsTaxable(bool isTaxable): void |
| `isShippable` | `bool` | Required | - | getIsShippable(): bool | setIsShippable(bool isShippable): void |
| `isPrepaid` | `bool` | Required | - | getIsPrepaid(): bool | setIsPrepaid(bool isPrepaid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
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
}
```

