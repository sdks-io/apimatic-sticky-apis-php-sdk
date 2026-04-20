
# Expiration

*This model accepts additional fields of type array.*

## Structure

`Expiration`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `date` | `string` | Required | - | getDate(): string | setDate(string date): void |
| `timezone` | `string` | Required | - | getTimezone(): string | setTimezone(string timezone): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "date": "2021-09-21",
  "timezone": "America/New_York",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

