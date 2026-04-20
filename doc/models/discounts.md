
# Discounts

*This model accepts additional fields of type array.*

## Structure

`Discounts`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `flatAmount` | `string` | Required | - | getFlatAmount(): string | setFlatAmount(string flatAmount): void |
| `percent` | `int` | Required | - | getPercent(): int | setPercent(int percent): void |
| `prepaid` | `string` | Required | - | getPrepaid(): string | setPrepaid(string prepaid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "flat_amount": "0.00",
  "percent": 0,
  "prepaid": "0.00",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

