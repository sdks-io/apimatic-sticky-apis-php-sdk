
# Product Data 1

*This model accepts additional fields of type array.*

## Structure

`ProductData1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `variantId` | `int` | Required | - | getVariantId(): int | setVariantId(int variantId): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `quantity` | `int` | Required | - | getQuantity(): int | setQuantity(int quantity): void |
| `children` | `string[]` | Required | - | getChildren(): array | setChildren(array children): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 12,
  "variant_id": 0,
  "name": "Lipstick",
  "quantity": 1,
  "children": [],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

