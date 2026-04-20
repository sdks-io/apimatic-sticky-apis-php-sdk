
# Date

*This model accepts additional fields of type array.*

## Structure

`Date`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `billingModelId` | `?int` | Optional | - | getBillingModelId(): ?int | setBillingModelId(?int billingModelId): void |
| `month` | `?int` | Optional | - | getMonth(): ?int | setMonth(?int month): void |
| `day` | `?int` | Optional | - | getDay(): ?int | setDay(?int day): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "billing_model_id": 38,
  "month": 112,
  "day": 180,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

