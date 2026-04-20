
# Delete Line Item Custom Option Request

*This model accepts additional fields of type array.*

## Structure

`DeleteLineItemCustomOptionRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `orderId` | `int` | Required | - | getOrderId(): int | setOrderId(int orderId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "order_id": 26393,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

