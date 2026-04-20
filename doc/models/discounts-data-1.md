
# Discounts Data 1

*This model accepts additional fields of type array.*

## Structure

`DiscountsData1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | `string` | Required | - | getType(): string | setType(string type): void |
| `productId` | `?string` | Optional | - | getProductId(): ?string | setProductId(?string productId): void |
| `total` | `float` | Required | - | getTotal(): float | setTotal(float total): void |
| `code` | `?string` | Optional | - | getCode(): ?string | setCode(?string code): void |
| `valid` | `?bool` | Optional | - | getValid(): ?bool | setValid(?bool valid): void |
| `error` | `?string` | Optional | - | getError(): ?string | setError(?string error): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "type": "subscription",
  "product_id": "4",
  "total": 9.399999999999999,
  "code": "code4",
  "valid": false,
  "error": "error0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

