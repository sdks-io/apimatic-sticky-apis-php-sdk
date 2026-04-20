
# Updated At

*This model accepts additional fields of type array.*

## Structure

`UpdatedAt`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `date` | `?string` | Optional | - | getDate(): ?string | setDate(?string date): void |
| `timezoneType` | `?int` | Optional | - | getTimezoneType(): ?int | setTimezoneType(?int timezoneType): void |
| `timezone` | `?string` | Optional | - | getTimezone(): ?string | setTimezone(?string timezone): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "date": "date8",
  "timezone_type": 26,
  "timezone": "timezone4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

