
# Change Recurring Product Too Many Children Exception

*This model accepts additional fields of type array.*

## Structure

`ChangeRecurringProductTooManyChildrenException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `code` | `int` | Required | - | getCode(): int | setCode(int code): void |
| `message` | `string` | Required | - | getMessage(): string | setMessage(string message): void |
| `data` | [`DataChangeRecurringProductTooManyChildren`](../../doc/models/data-change-recurring-product-too-many-children.md) | Required | - | getData(): DataChangeRecurringProductTooManyChildren | setData(DataChangeRecurringProductTooManyChildren data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "FAILURE",
  "code": 16008,
  "message": "Invalid bundle children supplied",
  "data": {
    "error": "Total items 6 exceeds max items 5 configured with bundle product # 9",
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

