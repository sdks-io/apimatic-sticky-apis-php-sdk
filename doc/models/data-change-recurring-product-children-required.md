
# Data Change Recurring Product Children Required

*This model accepts additional fields of type array.*

## Structure

`DataChangeRecurringProductChildrenRequired`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `children` | `string[]` | Required | - | getChildren(): array | setChildren(array children): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "children": [
    "The children field is required."
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

