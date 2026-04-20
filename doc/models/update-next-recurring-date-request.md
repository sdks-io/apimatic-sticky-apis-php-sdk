
# Update Next Recurring Date Request

*This model accepts additional fields of type array.*

## Structure

`UpdateNextRecurringDateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `orderId` | `int` | Required | - | getOrderId(): int | setOrderId(int orderId): void |
| `date` | `string` | Required | - | getDate(): string | setDate(string date): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "order_id": 29229,
  "date": "2021-12-10",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

