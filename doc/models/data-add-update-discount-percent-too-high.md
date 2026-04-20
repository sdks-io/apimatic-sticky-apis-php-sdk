
# Data Add Update Discount Percent Too High

*This model accepts additional fields of type array.*

## Structure

`DataAddUpdateDiscountPercentTooHigh`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `percent` | `string[]` | Required | - | getPercent(): array | setPercent(array percent): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "percent": [
    "The percent may not be greater than 100."
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

