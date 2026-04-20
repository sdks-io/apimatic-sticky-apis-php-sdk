
# Seasonal Product

*This model accepts additional fields of type array.*

## Structure

`SeasonalProduct`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `productId` | `int` | Required | - | getProductId(): int | setProductId(int productId): void |
| `position` | `int` | Required | - | getPosition(): int | setPosition(int position): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "product_id": 12,
  "position": 1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

