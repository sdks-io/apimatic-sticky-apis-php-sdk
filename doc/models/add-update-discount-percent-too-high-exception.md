
# Add Update Discount Percent Too High Exception

*This model accepts additional fields of type array.*

## Structure

`AddUpdateDiscountPercentTooHighException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `message` | `string` | Required | - | getMessage(): string | setMessage(string message): void |
| `data` | [`DataAddUpdateDiscountPercentTooHigh`](../../doc/models/data-add-update-discount-percent-too-high.md) | Required | - | getData(): DataAddUpdateDiscountPercentTooHigh | setData(DataAddUpdateDiscountPercentTooHigh data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "FAILURE",
  "message": "Invalid Request",
  "data": {
    "percent": [
      "The percent may not be greater than 100."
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

