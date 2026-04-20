
# Update Recurring Date Invalid Format Exception

*This model accepts additional fields of type array.*

## Structure

`UpdateRecurringDateInvalidFormatException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `message` | `string` | Required | - | getMessage(): string | setMessage(string message): void |
| `data` | [`DataUpdateRecurringDateInvalidFormat`](../../doc/models/data-update-recurring-date-invalid-format.md) | Required | - | getData(): DataUpdateRecurringDateInvalidFormat | setData(DataUpdateRecurringDateInvalidFormat data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "FAILURE",
  "message": "Invalid Request",
  "data": {
    "recur_at": [
      "The recur at does not match the format Y-m-d.",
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

