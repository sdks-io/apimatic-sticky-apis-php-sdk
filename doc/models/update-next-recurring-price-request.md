
# Update Next Recurring Price Request

*This model accepts additional fields of type array.*

## Structure

`UpdateNextRecurringPriceRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `orderId` | `int` | Required | - | getOrderId(): int | setOrderId(int orderId): void |
| `price` | `float` | Required | - | getPrice(): float | setPrice(float price): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "order_id": 29249,
  "price": 12.99,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

