
# Create Trial Workflow Request

*This model accepts additional fields of type array.*

## Structure

`CreateTrialWorkflowRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `isActive` | `int` | Required | - | getIsActive(): int | setIsActive(int isActive): void |
| `units` | [`Unit[]`](../../doc/models/unit.md) | Required | - | getUnits(): array | setUnits(array units): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "Basic Trial Workflow",
  "is_active": 1,
  "units": [
    {
      "step_number": 1,
      "name": "Reservation Charge",
      "duration": 2,
      "price": 2.5,
      "is_parent_cancellable": 0,
      "product_id": 4,
      "is_shippable": 0,
      "is_notifiable": 0,
      "is_one_time_pairable": 0,
      "shipping_price_type_id": 4,
      "shipping_price": 0.0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "step_number": 2,
      "name": "Remaining Charge",
      "duration": 28,
      "price": 17.5,
      "is_parent_cancellable": 1,
      "is_shippable": 1,
      "is_notifiable": 1,
      "is_one_time_pairable": 1,
      "shipping_price_type_id": 2,
      "product_id": 196,
      "shipping_price": 219.6,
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

