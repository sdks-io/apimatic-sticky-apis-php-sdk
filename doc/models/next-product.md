
# Next Product

*This model accepts additional fields of type array.*

## Structure

`NextProduct`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `quantity` | `int` | Required | - | getQuantity(): int | setQuantity(int quantity): void |
| `children` | `string[]` | Required | - | getChildren(): array | setChildren(array children): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 12,
  "name": "Lipstick",
  "quantity": 1,
  "children": [],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

