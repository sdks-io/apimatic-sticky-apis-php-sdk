
# Update Recurring Price Preservation Request

*This model accepts additional fields of type array.*

## Structure

`UpdateRecurringPricePreservationRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `orderId` | `int` | Required | - | getOrderId(): int | setOrderId(int orderId): void |
| `isPreserve` | `int` | Required | - | getIsPreserve(): int | setIsPreserve(int isPreserve): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "order_id": 29229,
  "is_preserve": 1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

