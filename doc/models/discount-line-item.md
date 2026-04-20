
# Discount Line Item

*This model accepts additional fields of type array.*

## Structure

`DiscountLineItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `percent` | `int` | Required | - | getPercent(): int | setPercent(int percent): void |
| `total` | `float` | Required | - | getTotal(): float | setTotal(float total): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "percent": 15,
  "total": 9.399999999999999,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

