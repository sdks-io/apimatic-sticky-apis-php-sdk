
# Change Recurring Product Children Required Exception

*This model accepts additional fields of type array.*

## Structure

`ChangeRecurringProductChildrenRequiredException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `message` | `string` | Required | - | getMessage(): string | setMessage(string message): void |
| `data` | [`DataChangeRecurringProductChildrenRequired`](../../doc/models/data-change-recurring-product-children-required.md) | Required | - | getData(): DataChangeRecurringProductChildrenRequired | setData(DataChangeRecurringProductChildrenRequired data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "FAILURE",
  "message": "Invalid Request",
  "data": {
    "children": [
      "The children field is required."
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

