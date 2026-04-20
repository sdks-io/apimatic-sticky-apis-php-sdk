
# Update Variant Inventory Request

*This model accepts additional fields of type array.*

## Structure

`UpdateVariantInventoryRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `initialQuantity` | `int` | Required | - | getInitialQuantity(): int | setInitialQuantity(int initialQuantity): void |
| `quantity` | `int` | Required | - | getQuantity(): int | setQuantity(int quantity): void |
| `inventoryThreshold` | `int` | Required | - | getInventoryThreshold(): int | setInventoryThreshold(int inventoryThreshold): void |
| `reorderAmount` | `int` | Required | - | getReorderAmount(): int | setReorderAmount(int reorderAmount): void |
| `warehouseId` | `int` | Required | - | getWarehouseId(): int | setWarehouseId(int warehouseId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "Empty Wash JUG",
  "description": "Empty Wash JUG",
  "initial_quantity": 100,
  "quantity": 105,
  "inventory_threshold": 5,
  "reorder_amount": 99,
  "warehouse_id": 1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

