
# Updated at Coupon Profile

*This model accepts additional fields of type array.*

## Structure

`UpdatedAtCouponProfile`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `date` | `string` | Required | - | getDate(): string | setDate(string date): void |
| `timezoneType` | `int` | Required | - | getTimezoneType(): int | setTimezoneType(int timezoneType): void |
| `timezone` | `string` | Required | - | getTimezone(): string | setTimezone(string timezone): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "date": "2019-05-14 14:30:09.000000",
  "timezone_type": 3,
  "timezone": "America/New_York",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

