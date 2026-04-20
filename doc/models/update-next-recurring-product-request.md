
# Update Next Recurring Product Request

*This model accepts additional fields of type array.*

## Structure

`UpdateNextRecurringProductRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `orderId` | `int` | Required | - | getOrderId(): int | setOrderId(int orderId): void |
| `nextRecurringProduct` | `int` | Required | - | getNextRecurringProduct(): int | setNextRecurringProduct(int nextRecurringProduct): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "order_id": 29229,
  "next_recurring_product": 5,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

