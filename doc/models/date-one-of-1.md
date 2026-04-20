
# Date One of 1

*This model accepts additional fields of type array.*

## Structure

`DateOneOf1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `billingModelId` | `int` | Required | - | getBillingModelId(): int | setBillingModelId(int billingModelId): void |
| `month` | `int` | Required | - | getMonth(): int | setMonth(int month): void |
| `day` | `int` | Required | - | getDay(): int | setDay(int day): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "billing_model_id": 6,
  "month": 3,
  "day": 15,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

