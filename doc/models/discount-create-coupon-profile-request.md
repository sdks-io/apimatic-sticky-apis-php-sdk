
# Discount Create Coupon Profile Request

*This model accepts additional fields of type array.*

## Structure

`DiscountCreateCouponProfileRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `typeId` | `int` | Required | - | getTypeId(): int | setTypeId(int typeId): void |
| `behaviorTypeId` | `int` | Required | - | getBehaviorTypeId(): int | setBehaviorTypeId(int behaviorTypeId): void |
| `percent` | `int` | Required | - | getPercent(): int | setPercent(int percent): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "type_id": 34,
  "behavior_type_id": 36,
  "percent": 99,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

