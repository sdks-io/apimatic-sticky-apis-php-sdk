
# Data Update Recurring Date Invalid Format

*This model accepts additional fields of type array.*

## Structure

`DataUpdateRecurringDateInvalidFormat`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `recurAt` | `string[]` | Required | - | getRecurAt(): array | setRecurAt(array recurAt): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "recur_at": [
    "The recur at does not match the format Y-m-d.",
    "The recur at must be a date after yesterday."
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

