
# Update Next Recurring Quantity Request

*This model accepts additional fields of type array.*

## Structure

`UpdateNextRecurringQuantityRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `orderId` | `int` | Required | - | getOrderId(): int | setOrderId(int orderId): void |
| `nextRecurringQuantity` | `int` | Required | - | getNextRecurringQuantity(): int | setNextRecurringQuantity(int nextRecurringQuantity): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "order_id": 29242,
  "next_recurring_quantity": 2,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

