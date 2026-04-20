
# Data Reset

*This model accepts additional fields of type array.*

## Structure

`DataReset`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `recurringDate` | [`RecurringDate`](../../doc/models/recurring-date.md) | Required | - | getRecurringDate(): RecurringDate | setRecurringDate(RecurringDate recurringDate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "recurring_date": {
    "date": "2019-11-22 00:00:00.000000",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

