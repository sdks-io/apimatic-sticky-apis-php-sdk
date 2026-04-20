
# Update Subscription Request

*This model accepts additional fields of type array.*

## Structure

`UpdateSubscriptionRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `recurringDate` | `string` | Required | - | getRecurringDate(): string | setRecurringDate(string recurringDate): void |
| `billingModelId` | `int` | Required | - | getBillingModelId(): int | setBillingModelId(int billingModelId): void |
| `useNewDay` | `bool` | Required | - | getUseNewDay(): bool | setUseNewDay(bool useNewDay): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "recurring_date": "2023-04-18",
  "billing_model_id": 3,
  "use_new_day": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

