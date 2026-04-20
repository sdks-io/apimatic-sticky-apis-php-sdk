
# Bundle Child

*This model accepts additional fields of type array.*

## Structure

`BundleChild`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `quantity` | `int` | Required | - | getQuantity(): int | setQuantity(int quantity): void |
| `productId` | `int` | Required | - | getProductId(): int | setProductId(int productId): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "quantity": 2,
  "product_id": 1,
  "name": "Movie Ticket",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

