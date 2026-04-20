
# Update Category

*This model accepts additional fields of type array.*

## Structure

`UpdateCategory`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataUpdateCategory`](../../doc/models/data-update-category.md) | Required | - | getData(): DataUpdateCategory | setData(DataUpdateCategory data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "id": 1,
    "name": "Updated Name",
    "description": "This is where your updated description goes",
    "product_count": 52,
    "created_by": "sticky.io",
    "updated_by": "sticky.io",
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

