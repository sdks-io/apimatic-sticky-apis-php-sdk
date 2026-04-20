
# Update Recurring Date Invalid Date Exception

*This model accepts additional fields of type array.*

## Structure

`UpdateRecurringDateInvalidDateException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `message` | `string` | Required | - | getMessage(): string | setMessage(string message): void |
| `data` | [`DataUpdateRecurringDateInvalidDate`](../../doc/models/data-update-recurring-date-invalid-date.md) | Required | - | getData(): DataUpdateRecurringDateInvalidDate | setData(DataUpdateRecurringDateInvalidDate data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "FAILURE",
  "message": "Invalid Request",
  "data": {
    "recur_at": [
      "The recur at must be a date after yesterday."
    ],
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

