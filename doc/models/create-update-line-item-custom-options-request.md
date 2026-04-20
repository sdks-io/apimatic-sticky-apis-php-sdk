
# Create Update Line Item Custom Options Request

*This model accepts additional fields of type array.*

## Structure

`CreateUpdateLineItemCustomOptionsRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `orderId` | `int` | Required | - | getOrderId(): int | setOrderId(int orderId): void |
| `options` | [`OptionCreateUpdateLineItemCustomOptionsRequest[]`](../../doc/models/option-create-update-line-item-custom-options-request.md) | Required | - | getOptions(): array | setOptions(array options): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "order_id": 26393,
  "options": [
    {
      "name": "x_key",
      "value": "3hdgcte83jdhac",
      "id": 74,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 1,
      "name": "y_key",
      "value": "dwsds7987dsfd",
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

