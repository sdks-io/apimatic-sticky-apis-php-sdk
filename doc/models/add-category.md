
# Add Category

*This model accepts additional fields of type array.*

## Structure

`AddCategory`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataAddCategory`](../../doc/models/data-add-category.md) | Required | - | getData(): DataAddCategory | setData(DataAddCategory data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "id": 22,
    "name": "Category Name",
    "description": "This is where the description goes",
    "product_count": 0,
    "created_by": "sticky.io",
    "updated_by": "updated_by4",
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

