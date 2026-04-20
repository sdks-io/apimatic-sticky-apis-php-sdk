
# Data Update Category

*This model accepts additional fields of type array.*

## Structure

`DataUpdateCategory`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `productCount` | `int` | Required | - | getProductCount(): int | setProductCount(int productCount): void |
| `createdBy` | `string` | Required | - | getCreatedBy(): string | setCreatedBy(string createdBy): void |
| `updatedBy` | `string` | Required | - | getUpdatedBy(): string | setUpdatedBy(string updatedBy): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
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
}
```

