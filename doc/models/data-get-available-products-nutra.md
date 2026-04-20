
# Data Get Available Products Nutra

*This model accepts additional fields of type array.*

## Structure

`DataGetAvailableProductsNutra`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `isBundle` | `int` | Required | - | getIsBundle(): int | setIsBundle(int isBundle): void |
| `isCustomBundle` | `int` | Required | - | getIsCustomBundle(): int | setIsCustomBundle(int isCustomBundle): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 1,
  "name": "Movie Ticket",
  "is_bundle": 0,
  "is_custom_bundle": 0,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

