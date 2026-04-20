
# Prepaid

*This model accepts additional fields of type array.*

## Structure

`Prepaid`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isSubscription` | `int` | Required | - | getIsSubscription(): int | setIsSubscription(int isSubscription): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "is_subscription": 0,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

