
# Data Get Available Products with Bundles

*This model accepts additional fields of type array.*

## Structure

`DataGetAvailableProductsWithBundles`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `isBundle` | `int` | Required | - | getIsBundle(): int | setIsBundle(int isBundle): void |
| `isCustomBundle` | `int` | Required | - | getIsCustomBundle(): int | setIsCustomBundle(int isCustomBundle): void |
| `children` | array<[ChildOneOf0](../../doc/models/child-one-of-0.md)\|[ChildOneOf1](../../doc/models/child-one-of-1.md)> | Required | This is Array of a container for one-of cases. | getChildren(): array | setChildren(array children): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 1,
  "name": "Movie Ticket",
  "is_bundle": 0,
  "is_custom_bundle": 0,
  "children": [],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

