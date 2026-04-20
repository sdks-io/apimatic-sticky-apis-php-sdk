
# Reschedule Subscription Request

*This model accepts additional fields of type array.*

## Structure

`RescheduleSubscriptionRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `recurringDate` | `string` | Required | - | getRecurringDate(): string | setRecurringDate(string recurringDate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "recurring_date": "2023-04-18",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

