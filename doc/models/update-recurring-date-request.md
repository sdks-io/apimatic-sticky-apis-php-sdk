
# Update Recurring Date Request

*This model accepts additional fields of type array.*

## Structure

`UpdateRecurringDateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `recurAt` | `string` | Required | - | getRecurAt(): string | setRecurAt(string recurAt): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "recur_at": "2019-10-10",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

