
# Change Recurring Product Request

*This model accepts additional fields of type array.*

## Structure

`ChangeRecurringProductRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `productId` | `int` | Required | - | getProductId(): int | setProductId(int productId): void |
| `children` | [`Child[]`](../../doc/models/child.md) | Required | - | getChildren(): array | setChildren(array children): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "product_id": 9,
  "children": [
    {
      "product_id": 12,
      "quantity": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "product_id": 13,
      "quantity": 2,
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

