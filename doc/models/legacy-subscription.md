
# Legacy Subscription

*This model accepts additional fields of type array.*

## Structure

`LegacySubscription`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `nextProductId` | `int` | Required | - | getNextProductId(): int | setNextProductId(int nextProductId): void |
| `type` | `int` | Required | - | getType(): int | setType(int type): void |
| `typeName` | `?string` | Required | - | getTypeName(): ?string | setTypeName(?string typeName): void |
| `cycle` | `int` | Required | - | getCycle(): int | setCycle(int cycle): void |
| `week` | `?string` | Required | - | getWeek(): ?string | setWeek(?string week): void |
| `weekName` | `?string` | Required | - | getWeekName(): ?string | setWeekName(?string weekName): void |
| `day` | `?string` | Required | - | getDay(): ?string | setDay(?string day): void |
| `dayName` | `?string` | Required | - | getDayName(): ?string | setDayName(?string dayName): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "next_product_id": 0,
  "type": 0,
  "type_name": "type_name6",
  "cycle": 0,
  "week": "week2",
  "week_name": "week_name4",
  "day": "day6",
  "day_name": "day_name6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

