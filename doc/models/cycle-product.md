
# Cycle Product

*This model accepts additional fields of type array.*

## Structure

`CycleProduct`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `cycleDepth` | `int` | Required | - | getCycleDepth(): int | setCycleDepth(int cycleDepth): void |
| `productId` | `int` | Required | - | getProductId(): int | setProductId(int productId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "cycle_depth": 0,
  "product_id": 1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

